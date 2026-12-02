---
name: deps
description: Read-only dependency audit of one MTT product - npm/pnpm audit, severity triage, direct vs transitive, and whether the vulnerable code is actually reachable from production entry points. Use for "audit <product>'s dependencies", CVE triage, or npm audit reviews.
argument-hint: <product>
allowed-tools: Read Grep Glob Bash(npm audit *) Bash(pnpm audit *) Bash(pnpm why *) Bash(npm ls *)
---

# mtt-sec: deps

## Rules (always)

- Read-only. **Never** run `npm audit fix`, `pnpm update`, or `install`. Never edit a
  lockfile. Propose version bumps as diffs to `package.json` / `pnpm-workspace.yaml`.
- Never print a secret value (registry tokens in `.npmrc` included: key name only).
- Never touch the accounts hub.
- DDL, prod data writes, Stripe, and deletes need approval.
- Report to `C:\Dev\chat\security_<product>.txt`, severity-ordered summary at the top.
- Full rules: `references/rules.md`. Severity: `references/severity.md`.

## Steps

1. **Pick the package manager** from the lockfile in the repo root: `pnpm-lock.yaml`
   → pnpm, `package-lock.json` → npm. (pnpm repos often block npm with a preinstall
   hook; `pnpm audit` reads the lockfile and needs no install.)

2. **Audit the lockfile on the production branch.** Use a clean snapshot of that branch
   if the local checkout is behind (see `scan`). Output to `C:\Dev\chat\.mtt-sec\<product>\`.
   - pnpm: `pnpm audit --dir <repo> --json --prod` and again without `--prod`, writing
     each to a file by redirecting the tool's own `--json` output.
   - npm: `npm audit --prefix <repo> --json --omit=dev`.
   If the registry is unreachable, record `BLOCKED: audit endpoint unreachable`.

3. **Triage each advisory** (high and critical first, then moderate):
   - **Direct or transitive**: is the package in any workspace `package.json`?
     `pnpm why <pkg> --dir <repo>` (or `npm ls <pkg>`) for the path.
   - **Runtime or dev/build-only**: build tools (vite, esbuild, drizzle-kit, eslint,
     test runners) don't ship to production. A dev-only advisory is S3 at most.
   - **Reachable**: Grep the production source (not tests, scripts, or `.migration-backup`)
     for imports of the vulnerable package or of the direct dependency that pulls it in,
     and for the specific vulnerable API named in the advisory. State what you found:
     "imported in `src/x.ts:12`, calls `parse()` on request body" or "not imported by
     server or client code".
   - **Fix available**: first patched version, and whether it's a major bump.

4. **Rank** with `references/severity.md`: an advisory is S1 only if it's runtime,
   reachable from an unauthenticated request, and exploitable as described. CVSS alone
   never sets severity.

## Output section

`## Dependencies` with a table: advisory (GHSA id), package@version, direct/transitive,
prod/dev, reachable (yes/no/unknown + evidence), fixed-in, severity. Then proposed
diffs, grouped so one bump closes several advisories. Put advisories in unreachable
code under **Suspected false positives / not reachable**.
