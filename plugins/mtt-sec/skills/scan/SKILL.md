---
name: scan
description: Full defensive security scan of one MTT product - runs secrets, db, deps, auth, surface, and env checks in that order and writes one consolidated, severity-ordered report to C:\Dev\chat\security_<product>.txt. Read-only; proposes fixes as diffs. Use for "/mtt-sec:scan <product>", "security audit of <product>", or a full pre-launch review.
argument-hint: <product>
disable-model-invocation: true
---

# mtt-sec: scan

## Rules (always)

- Defensive audit of our own apps only. No exploit code, no offensive tooling.
- Read-only. Propose fixes as diffs; never apply without the owner's yes in chat, per fix ID.
- **Never print a secret value.** File, line, key name only.
- Never touch the accounts hub (macrotechtitan-accounts.replit.app / accounts.macrotechtitan.com).
- DDL, prod data writes, Stripe, and deletes need approval.
- Use existing connectors (OQ-Supabase, LegalSaaS-Supabase, Render, Vercel); never ask for credentials.
- Report to `C:\Dev\chat\security_<product>.txt`, severity-ordered summary at the top.
- Full rules: `references/rules.md`. Severity: `references/severity.md`.

## 0. Setup

1. Resolve `$ARGUMENTS` to a product in `references/products.md` (match name or alias,
   case-insensitive). Unknown product, or fields still `TODO`: stop and say which
   fields are missing. Don't guess hosts.
2. Read the product's **Intentionally public** and **Accepted risks** lists.
3. Create `C:\Dev\chat\.mtt-sec\<product>\`.
4. **Audit the code that's deployed**, not whatever the local checkout has. If the local
   checkout isn't on the production branch, or is behind it:
   `git -C <repo> fetch origin --quiet` (updates remote refs only), then snapshot it
   without touching the working tree:
   `git -C <repo> archive --format=tar -o C:\Dev\chat\.mtt-sec\<product>\src.tar origin/<prod-branch>`
   and `tar -xf C:\Dev\chat\.mtt-sec\<product>\src.tar -C C:\Dev\chat\.mtt-sec\<product>\src`.
   Record the commit (`git -C <repo> rev-parse --short origin/<prod-branch>`) in the report.
   gitleaks history still runs against the real repo (all refs).

## 1-6. Checks, in order

Run each skill's steps for this product. A check that can't run is recorded as
`BLOCKED: <reason>`; carry on with the rest.

1. `secrets` — gitleaks history + tree, .env files, keys in config, .gitignore
2. `db` — advisors, RLS, permissive policies, SECURITY DEFINER, views
3. `deps` — audit, triage, reachability
4. `auth` — cookies, tokens, reset/verify, admin guards, IDOR
5. `surface` — headers/CSP, CORS, unauthenticated admin, debug/seed endpoints
6. `env` — client-bundle leaks, live keys in preview, unused secrets

The auth and surface checks over a large codebase may be split across subagents, each
given this skill's rules verbatim and the snapshot path. Verify each subagent finding
by reading the cited lines yourself before it goes in the report.

## 7. Report

Write `C:\Dev\chat\security_<product>.txt` (plain text, wrap at ~100 columns):

```
MTT-SEC SCAN: <product>        <date>        commit <sha> on <prod-branch>
Hosts: ...   Checks run: ...   Blocked: ...

SUMMARY (severity-ordered)
  S1 Exploitable now : n   <ID> <one line> ...
  S2 Needs auth      : n   ...
  S3 Theoretical     : n   ...
  Suspected false positives: n (see section)
  Accepted (not re-raised): n

APPROVALS NEEDED TO FIX
  <ID>  <approval type>  <one line>

FINDINGS
  <ID> [S1] <title>
    Where:    file:line | URL
    Evidence: <no secret values>
    Why:      <one sentence>
    Fix:      <diff or exact config/SQL>
    Needs:    none | DDL | prod data | Stripe | delete | deploy

SUSPECTED FALSE POSITIVES  (confirm -> add to products.md Accepted risks)
  <FP-n> <what> - <why it looks benign> - suggested accepted-risk line

CHECKED, OK
BLOCKED / NOT COVERED
```

Sort findings S1 → S2 → S3, then by blast radius (PII/payments first). Every finding
has an ID that the owner can approve by name.

## 8. Finish

In chat: the report path, counts by severity, the top three findings by ID, and the
suspected false positives list. Do not apply any fix. Do not edit `products.md`
accepted risks until the owner confirms which false positives to accept.
