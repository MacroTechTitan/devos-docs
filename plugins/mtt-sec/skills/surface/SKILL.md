---
name: surface
description: Read-only external surface check of one MTT product's live production host - security headers and CSP, CORS behavior, admin paths reachable without auth, and debug or seed endpoints live in production. Plain GET/HEAD/OPTIONS only, against hosts listed in products.md. Use for header audits, CORS checks, or "what's exposed on <product>".
argument-hint: <product>
allowed-tools: Read Grep Glob Bash(curl.exe *) WebFetch
---

# mtt-sec: surface

## Rules (always)

- Only hosts listed for the product in `references/products.md`. **Never** the accounts
  hub (macrotechtitan-accounts.replit.app / accounts.macrotechtitan.com); if a response
  redirects there, record the `Location` and stop.
- Only `GET`, `HEAD`, `OPTIONS`. No request bodies, no credentials, no cookies, no
  login. No path brute-forcing or wordlists: probe only paths found in the product's
  own route code plus the short fixed list below. Space requests (no parallel floods).
- Never print a secret value. If a response body contains one, report the URL and key
  name only and treat it as S1.
- Propose fixes as diffs; never apply. DDL, prod data writes, Stripe, deletes need approval.
- Report to `C:\Dev\chat\security_<product>.txt`, severity-ordered summary at the top.
- Full rules: `references/rules.md`. Severity: `references/severity.md`.

## Steps

1. **Headers.** For each production host (app and API):
   `curl.exe -sS -I --max-time 20 https://<host>/` and the same for one API path
   (`/api/healthz` or similar). Check: `Strict-Transport-Security` (max-age ≥ 15552000,
   includeSubDomains), `Content-Security-Policy` (flag `'unsafe-inline'`/`'unsafe-eval'`
   in `script-src`, wildcard `https:` in `script-src`, missing `frame-ancestors`/
   `object-src 'none'`/`base-uri`), `X-Content-Type-Options: nosniff`, `Referrer-Policy`,
   `X-Frame-Options` or `frame-ancestors`, `Permissions-Policy`, and absence of
   `X-Powered-By` / version-revealing `Server`. Note headers set in code that don't
   appear live (e.g. API sets CSP but the static frontend host doesn't).

2. **CORS.** Send an `Origin` header we control the meaning of, with no credentials:
   `curl.exe -sS -I --max-time 20 -H "Origin: https://cors-check.invalid" https://<api-host>/api/healthz`
   and an `OPTIONS` preflight with `Access-Control-Request-Method: GET`. Flag: the
   foreign origin reflected in `Access-Control-Allow-Origin` together with
   `Access-Control-Allow-Credentials: true` (S1 on an authenticated API); `*` with
   credentials; regex allowlists in code that match attacker-registrable hosts
   (`*.replit.dev`, `*.vercel.app`, `*.onrender.com`, unanchored patterns).

3. **Admin paths without auth.** From the route code (see `auth`), list admin GET
   endpoints. `curl.exe -sS -o NUL -w "%{http_code} %{size_download}\n" --max-time 20 https://<api-host><path>`
   for each, with **no** cookies. Expected 401/403. A 200 with data is S1. For SPAs,
   a 200 on the HTML route is normal (the catch-all), so judge the API, not the page.

4. **Debug, seed, and dev endpoints.** Grep route code for `seed`, `debug`, `test`,
   `dev`, `reset`, `fixture`, `__`, `internal`, `playground`, `graphql`, `swagger`,
   `openapi`, `metrics`, `healthz` (verbose), and env guards like
   `NODE_ENV !== 'production'`. For each that is registered in production code paths,
   one GET as in step 3. Plus this fixed list on each host: `/.env`, `/.git/config`,
   `/api/docs`, `/api/swagger.json`, `/api/openapi.json`, `/graphql`, `/metrics`,
   `/debug`. No traversal or encoded-path probes.
   Source maps: one `HEAD` on the main JS bundle URL + `.map`.

5. **Health/info leakage.** Health or status endpoints that return env names, commit,
   DB host, or stack traces: report what fields are exposed (not values if secret).

## Output section

`## Surface` with findings `<P>-SURF-n`: URL, request (method + headers sent), the
response status and relevant header lines, severity, and the fix (diff to helmet/
`vercel.json`/framework config, or route removal behind an env guard).
