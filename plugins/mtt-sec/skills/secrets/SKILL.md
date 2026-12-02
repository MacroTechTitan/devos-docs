---
name: secrets
description: Read-only secret audit of one MTT product repo - gitleaks over the working tree and full git history, tracked or near-tracked .env files, keys in committed config, and .gitignore coverage. Reports file, line, and key name only. Use for "scan <product> for secrets", leaked keys, or credential hygiene.
argument-hint: <product>
allowed-tools: Read Grep Glob Bash(gitleaks *) Bash(git -C *)
---

# mtt-sec: secrets

## Rules (always)

- Read-only. Propose fixes as diffs; never apply without the owner's yes in chat.
- **Never print a secret value.** File, line, key name only. Always `--redact`. Never
  read `Secret`/`Match` fields, never open the flagged line, never `git show` the commit.
- Never touch the accounts hub (macrotechtitan-accounts.replit.app / accounts.macrotechtitan.com).
- DDL, prod data writes, Stripe, and deletes need approval. History rewrites count as deletes.
- Use existing connectors; never ask for credentials.
- Report to `C:\Dev\chat\security_<product>.txt`, severity-ordered summary at the top.
- Full rules: `references/rules.md`. Severity: `references/severity.md`.

## Inputs

Look up `$ARGUMENTS` in `references/products.md`: repo path, production branch. Set
`<out>` = `C:\Dev\chat\.mtt-sec\<product>\`. Create it if missing.

## Steps

1. **Preflight.** `gitleaks version`. If missing, stop this check and record
   `BLOCKED: gitleaks not installed (winget install --id Gitleaks.Gitleaks -e)`. Do not install it.

2. **History, all refs.**
   `gitleaks git <repo> --log-opts="--all" --redact --no-banner --exit-code 0 --report-format json --report-path <out>\gitleaks-history.json`

3. **Working tree** (catches untracked and ignored files, including local `.env`).
   `gitleaks dir <repo> --redact --no-banner --exit-code 0 --report-format json --report-path <out>\gitleaks-dir.json`
   If the repo has `node_modules`, the dir scan is slow; that's fine, let it run.

4. **Read the JSON with Grep only**, pulling `RuleID`, `File`, `StartLine`, `Commit`,
   `Date`. Never `Read` the whole file into context (it contains redacted `Match`
   lines). Group by `RuleID` + `File`. Separate:
   - findings in files tracked on the production branch (`git -C <repo> ls-files`),
   - findings only in history (file since deleted or changed): still **live until rotated**,
   - findings only in untracked local files (Info unless the file is in a deploy artifact).

5. **.env files.**
   - Tracked: `git -C <repo> ls-files -- "*.env" "*.env.*" ".env*"` on the production
     branch (`git -C <repo> ls-tree -r --name-only <branch>` and Grep for `\.env`).
     Anything other than `.env.example` / `.env.sample` / `.env.template` is a finding.
   - Ever tracked: `git -C <repo> log --all --diff-filter=A --name-only --format= -- "*.env" ".env*"`.
   - Near-tracked: `.env*` present on disk but not matched by `.gitignore`
     (`git -C <repo> check-ignore -v <file>`; no output = not ignored).
   - Example files: Grep `.env.example` for values that look real (long, high entropy,
     known prefixes). Report key name only.

6. **Keys in committed config.** Grep tracked config (`*.json`, `*.yaml`, `*.yml`,
   `*.toml`, `.replit`, `render.yaml`, `vercel.json`, `*.config.*`, workflow files) for
   known prefixes: `sk_live_`, `rk_live_`, `whsec_`, `sk-ant-`, `sk-proj-`, `ghp_`,
   `github_pat_`, `xox[bp]-`, `AKIA`, `eyJhbGciOi` (JWT; Supabase service_role keys look
   like this), `-----BEGIN .*PRIVATE KEY`, `postgres(ql)?://[^:]+:[^@]+@`. Use
   `output_mode: files_with_matches` or `-o` with a pattern that stops at the prefix, so
   no value reaches context. Supabase **anon/publishable** keys in client config are
   expected (Info), **service_role** anywhere in the repo is S1.

7. **.gitignore coverage.** Confirm the root `.gitignore` (and each package's) covers:
   `.env`, `.env.*` with `!.env.example`, `*.pem`, `*.key`, `*.p12`, `secrets.*`,
   `*.sqlite`/`*.db` dumps, `backup*.tar.gz`/`*.sql`, `.vercel`, `.render`. Also list
   large binary or archive files that are tracked (`backup.tar.gz` and similar): they may
   contain data or secrets and gitleaks can't see inside them.

## Output section

`## Secrets` with findings (ID `<P>-SEC-n`), each: rule, file:line, commit (short),
first-seen date, tracked/history/local, severity, and the fix:
1. **Rotate first** at the provider (the owner does this; name the provider and key name).
2. Move to the host's env store (Render/Vercel), read via `process.env`.
3. Remove from the tree (diff). History rewrite only if the owner asks; it is a delete.
4. Add a `.gitignore` line (diff).

List gitleaks rules that hit test fixtures, example docs, or placeholder strings under
**Suspected false positives** with the reason.
