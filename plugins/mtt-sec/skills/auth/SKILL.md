---
name: auth
description: Read-only authentication and authorization review of one MTT product's code - session cookie flags (httpOnly, secure, sameSite), token lifetime and rotation, password reset and email verification flows, server-side admin route guards, and IDOR on handlers that take an id from the request. Use for auth reviews, access-control audits, or IDOR checks.
argument-hint: <product>
---

# mtt-sec: auth

## Rules (always)

- Read-only code review. No requests that log in, sign up, reset passwords, or use
  another user's id against a live host. IDOR is established from code, not by probing.
- Propose fixes as diffs; never apply without the owner's yes in chat.
- Never print a secret value (session secrets, JWT secrets, default fallbacks: name the
  variable and say "hard-coded fallback present", never quote it).
- Never touch the accounts hub. If the product delegates login there, review only this
  product's side of the handoff (callback validation, session creation).
- DDL, prod data writes, Stripe, and deletes need approval.
- Report to `C:\Dev\chat\security_<product>.txt`, severity-ordered summary at the top.
- Full rules: `references/rules.md`. Severity: `references/severity.md`.

## Inputs

From `references/products.md`: repo, production branch, auth mechanism, admin path
convention. Review the production branch snapshot, excluding tests, `scripts/`, and
backup folders (`.migration-backup` etc.) unless they're bundled.

## Checks

1. **Session cookies.** Find session/cookie setup (`express-session`, `cookie-session`,
   `res.cookie(`, `Set-Cookie`, `cookies().set`, Supabase SSR cookie options). For each:
   `httpOnly` true; `secure` true in production (and `app.set('trust proxy', ...)` set
   when behind Render/Vercel, or `secure` silently fails); `sameSite` `lax` or `strict`
   (`none` only with a stated cross-site reason); `maxAge`/`expires` set; session
   regenerated on login (`req.session.regenerate` / `req.login` behavior) to prevent
   fixation; session destroyed server-side on logout. Session secret must come from env
   with **no** hard-coded fallback reachable in production.

2. **Tokens.** Any JWT, API key, magic link, or bearer token the app issues: lifetime,
   signing algorithm pinned on verify (`algorithms: [...]`), rotation/refresh, revocation
   on password change, stored hashed at rest (API keys, reset tokens), compared in
   constant time.

3. **Password reset.** Token is random (crypto, ≥128 bits), single-use, expires (≤1h),
   stored hashed, invalidated after use and on password change; response doesn't reveal
   whether the email exists; reset link host is built from config, not the `Host` header.

4. **Email verification.** Unverified users can't reach paid/privileged actions; the
   verify token has the same properties as reset; changing email re-triggers verification.

5. **Admin guards server-side.** List every admin route (by path convention and by
   handlers that read `isAdmin`/`role`). For each, confirm a server middleware or in-
   handler check enforces it **before** any data access. A route the UI hides but the
   server serves is S2 (S1 if no auth at all). Watch for: guard mounted after the route,
   guard on `GET` but not `POST`, role read from the request body/query, role read from
   a client-writable profile field.

6. **IDOR.** Every handler that reads `req.params.*Id`, `req.query.*id`, or `body.*Id`
   and loads or mutates a row: confirm the query is scoped to the caller
   (`where id = ? and owner_id = req.user.id`, tenant/org membership check, or RLS with
   the user's JWT). List each unscoped one with file:line, method, path, and what an
   attacker could read or change. Prioritize: PII, billing, messages, files, exports.

7. **Brute-force and enumeration.** Login, reset, verify, and signup have rate limits;
   errors don't distinguish "no such user" from "wrong password".

## Output section

`## Auth` with findings `<P>-AUTH-n` (cookies, tokens, flows, admin) and `<P>-IDOR-n`.
Each IDOR finding includes the minimal diff that scopes the query to the caller.
Handlers where scoping is enforced one layer down (service function, RLS) and you
verified it: list under "Checked, OK" so the next scan doesn't redo them.
