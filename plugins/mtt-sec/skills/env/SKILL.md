---
name: env
description: Read-only environment-variable audit of one MTT product - server-only vars leaking into client bundles (grep built output for key prefixes), live keys set in preview/staging envs, and unused secrets still set on Render/Vercel. Names only, never values. Use for env hygiene, client-bundle leak checks, or "which secrets are set where".
argument-hint: <product>
---

# mtt-sec: env

## Rules (always)

- Read-only. **Never decrypt or print env values.** Use names, target environments,
  type (plain/encrypted/sensitive), and last-updated dates only. Never call a
  "get value" / decrypt endpoint.
- Never edit, add, or remove env vars; propose changes in the report. Removing a var
  is a delete and needs approval.
- Never touch the accounts hub.
- DDL, prod data writes, Stripe, and deletes need approval.
- Use existing connectors (Vercel, Render). Never ask for credentials.
- Report to `C:\Dev\chat\security_<product>.txt`, severity-ordered summary at the top.
- Full rules: `references/rules.md`. Severity: `references/severity.md`.

## Steps

1. **Client-exposed names in source.** Grep client code for env access:
   `import.meta.env.`, `process.env.NEXT_PUBLIC_`, `VITE_`, `REACT_APP_`, `PUBLIC_`.
   Any client-prefixed var whose name contains `SECRET`, `SERVICE_ROLE`, `PRIVATE`,
   `PASSWORD`, `TOKEN` (other than public/anon tokens), `sk_` is a finding. Check bundler
   config for `define:` / `envPrefix` that widens what ships (e.g. `envPrefix: ''`, or
   `define: { 'process.env': process.env }`).

2. **Built output.** If a built bundle exists locally (`dist/`, `.next/static`,
   `build/`), Grep it. Otherwise fetch the live bundle: read the production HTML
   (`curl.exe -sS https://<app-host>/`), take the main `<script src>` URLs, and download
   them to `C:\Dev\chat\.mtt-sec\<product>\bundle\` with `curl.exe -sS -o <file> <url>`.
   Grep the bundles with `output_mode: count` or `files_with_matches` for:
   `sk_live_`, `rk_live_`, `whsec_`, `sk-ant-`, `sk-proj-`, `ghp_`, `github_pat_`,
   `xox[bp]-`, `AKIA[0-9A-Z]{16}`, `-----BEGIN`, `postgres(ql)?://`, `service_role`,
   `SUPABASE_SERVICE`, `DATABASE_URL`, `SESSION_SECRET`, `STRIPE_SECRET`. Use `-o` with
   patterns that end at the prefix so no value reaches context. To tell a Supabase
   service_role JWT from an anon one without decoding it, Grep for the base64 forms of
   `"role":"service_role"` (`InJvbGUiOiJzZXJ2aWNlX3JvbGUi`, `cm9sZSI6InNlcnZpY2Vfcm9sZS`).
   anon/publishable keys are expected.

3. **Live keys in non-production envs.** Vercel: `filter_project_envs` (names, targets,
   type). Render: `get_service` for each service and its env var **names** (preview
   services and the staging services in products.md). Flag a payment/provider key name
   set for Preview/Development whose name or type doesn't mark it as test, especially
   `STRIPE_SECRET_KEY` shared across Production and Preview: preview deploys run on any
   branch, so a live key there runs live charges from unreviewed code (S2). You can't
   see the value, so report it as "same var set for Production and Preview; confirm it
   is a test key" (UNVERIFIED unless names differ by target).

4. **Unused secrets.** For every env var name set on the host, Grep the production
   source (server + client + config + workflows) for the name. Not referenced anywhere:
   S3 "unused secret still set; remove after confirming" (removal needs approval).
   Referenced in code but not set on the host: Info (may have a default; note it if the
   default is a hard-coded secret).

5. **Sensitive flag.** On Vercel, secrets should be type `sensitive` or `encrypted`,
   not `plain`. Plain-type secret names: S3.

## Output section

`## Environment` with findings `<P>-ENV-n`: var name, where (bundle URL / file:line /
host + target), severity, and the fix (rename to drop the client prefix and read it
server-side, move to Production-only target, mark sensitive, or remove).
