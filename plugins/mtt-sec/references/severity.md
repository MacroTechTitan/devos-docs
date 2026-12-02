# Ranking findings

Rank by **who can exploit it today**, not by how scary the category sounds.

| Severity | Test | Examples |
|---|---|---|
| **S1 Exploitable now** | An anonymous internet user can do it against production today, with no account and no guessing beyond what is public. | Live secret in a public repo or client bundle; table readable/writable by `anon`; admin or seed endpoint answering without auth; IDOR on an unauthenticated route; critical CVE in a reachable, internet-facing code path. |
| **S2 Needs auth** | Requires any signed-up account (self-serve signup counts as "any user"), or a leaked-but-rotated credential still being valid. | Signed-in user can read another tenant's rows (IDOR, RLS `true` for `authenticated`); admin action guarded only in the UI; session cookie missing `secure`/`httpOnly`; reset tokens that never expire. |
| **S3 Theoretical** | Needs a precondition we don't currently meet (another bug first, an insider, a specific browser, an unreachable code path), or is defense-in-depth. | CSP with `'unsafe-inline'`; missing `Permissions-Policy`; transitive CVE in code we never call; `SECURITY DEFINER` function without a pinned `search_path` but not callable by `anon`; unused secret still set. |
| **Info** | Not a weakness; context for the reader. | Tool versions, checks skipped, things verified as correct. |

## Modifiers

- **Raise one level** when the data involved is PII, payment data, credentials, or
  another customer's data.
- **Lower one level** when a compensating control is verified (not assumed), such as
  a WAF rule, network allowlist, or server-side check one layer down.
- A secret in git history counts as **live** until rotation is confirmed by the owner.
  Deleting the file does not fix it.
- A finding we could not verify (blocked connector, ambiguous code) is reported at its
  likely level with `UNVERIFIED` and what would confirm it.

## Each finding carries

`ID` (`<PRODUCT>-<CHECK>-<n>`, e.g. `DM-AUTH-3`), severity, title, evidence (file:line
or URL + header, never a secret value), why it matters in one sentence, a proposed fix
as a diff or exact config change, and the approval it needs (none / DDL / prod data /
Stripe / delete / deploy).

## Nothing is auto-fixed

Every fix is a proposal. The owner approves each one by ID in chat ("apply DM-AUTH-3").
A blanket "fix everything" still needs a per-item confirmation for anything behind an
approval gate in `rules.md`. Approval for one product or one run does not carry over.

## False positives

The first scan of a product will have them. List suspected false positives in a
separate "Suspected false positives" section with the reason, never silently drop them.
Once the owner confirms, add them to that product's **Accepted risks** in
`products.md` with an ID and date so later scans skip them.
