# mtt-sec

Defensive security audit of Macro Tech Titan's own apps. Finds weaknesses in code and
config we own and proposes fixes. Read-only by default.

## Install

Try it for one session:

```bash
claude --plugin-dir C:\Dev\DevOS\plugins\mtt-sec
```

Validate the manifest and skills:

```bash
claude plugin validate C:\Dev\DevOS\plugins\mtt-sec
```

To install it permanently, add it to a local marketplace (a folder with
`.claude-plugin/marketplace.json` listing `{"name": "mtt-sec", "source": "./plugins/mtt-sec"}`),
then `claude plugin marketplace add <folder>` and `claude plugin install mtt-sec@<marketplace>`.
After editing a skill in a running session, run `/reload-plugins`.

**Tools it expects:** `gitleaks` (`winget install --id Gitleaks.Gitleaks -e`), `pnpm` or `npm`,
`curl.exe`, and the OQ-Supabase, LegalSaaS-Supabase, Render, and Vercel connectors.
A missing tool or connector makes that check report `BLOCKED`, not fail the scan.

## Commands

All take a product name from `references/products.md` (e.g. `dealmatch`, `oq`, `entitydocket`).

| Command | What it does |
|---|---|
| `/mtt-sec:scan <product>` | Runs every check below in order and writes one consolidated report. |
| `/mtt-sec:secrets <product>` | gitleaks over the working tree and all git history; tracked or near-tracked `.env` files; keys in committed config; `.gitignore` coverage. |
| `/mtt-sec:db <product>` | Supabase security advisors; RLS on every table; policies using `true` or `auth.role() = 'authenticated'` alone; `SECURITY DEFINER` functions; views exposed through the API; public buckets. Non-Supabase Postgres: role privileges and IP allowlist. |
| `/mtt-sec:deps <product>` | `pnpm audit` / `npm audit` on the production lockfile, triaged by direct vs transitive, prod vs dev, and whether the vulnerable code is reachable. |
| `/mtt-sec:auth <product>` | Session cookie flags, token lifetime and rotation, reset and verification flows, server-side admin guards, IDOR on handlers that take an id from the request. |
| `/mtt-sec:surface <product>` | Security headers and CSP on the live hosts, CORS behavior, admin paths reachable without auth, debug or seed endpoints live in production. |
| `/mtt-sec:env <product>` | Server-only vars leaking into client bundles, live keys in preview/staging envs, unused secrets still set. |

Reports go to `C:\Dev\chat\security_<product>.txt`, severity-ordered (see
`references/severity.md`). Raw tool output goes to `C:\Dev\chat\.mtt-sec\<product>\`,
outside every repo.

## Approving fixes

Every finding has an ID (`DM-AUTH-3`). Nothing changes until you say "apply DM-AUTH-3".
DDL, production data writes, anything touching Stripe, and deletes each need their own
yes. To silence a confirmed false positive, add it to the product's **Accepted risks**
in `references/products.md`.

## What it does not do

- No offensive tooling: no exploit code, payloads, fuzzing, brute force, wordlists, or
  scanning of hosts we don't own. Live checks are plain `GET`/`HEAD`/`OPTIONS` without
  credentials, against hosts listed in `products.md` only.
- Never touches the accounts hub (`macrotechtitan-accounts.replit.app` /
  `accounts.macrotechtitan.com`).
- Never prints a secret value. It reports file, line, and key name. It does not decrypt
  env vars, validate keys against providers, or rotate anything (rotation is yours).
- Never applies a fix, edits a target repo, runs `npm audit fix`, changes env vars,
  rewrites git history, or deploys.
- Never asks for credentials; it uses the connectors that are already set up.
- Does not test authenticated flows live (no logins, no cross-account requests). IDOR and
  auth findings come from reading the code, so they are marked CONFIRMED (code read end
  to end) or LIKELY.
- Not a pentest, compliance audit, or substitute for a third-party review.

## Layout

```
.claude-plugin/plugin.json
skills/{scan,secrets,db,deps,auth,surface,env}/SKILL.md
references/products.md    per-product hosts, repos, DBs, public surface, accepted risks
references/severity.md    S1 exploitable now / S2 needs auth / S3 theoretical
references/rules.md       ground rules every skill follows
```
