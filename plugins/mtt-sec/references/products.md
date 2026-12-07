# MTT products: audit targets

The scan resolves `<product>` against the headings below (name or alias, any case).
Fields marked `TODO` or `UNCONFIRMED` must be filled or confirmed by the owner before a
check depends on them; `scan` stops on a TODO host rather than guessing.

**Out of scope for every product:** the accounts hub,
`macrotechtitan-accounts.replit.app` and `accounts.macrotechtitan.com`. Products that
sign in through it are audited only on their own side of the handoff.

Accepted-risk IDs use `<PREFIX>-AR-<n>` and carry the date the owner accepted them.

---

## Deal Match

- **Aliases:** dealmatch, deal-match, dm, Deal Match AI
- **ID prefix:** DM
- **Repo:** `C:\Dev\DealMatchAI\repo` (GitHub `MacroTechTitan/Deal-Match-AI`). The
  `C:\Dev\DealMatchAI\wt-*` folders are worktrees of it.
- **Production branch:** `deploy/production`, fast-forwarded by `.github/workflows/deploy-batch.yml`
  from `reconcile/replit-production-2026-08-31` (PRs merge there). `main` is not production.
- **Hosts:**
  - App: `https://dealmatch.macrotechtitan.com` (Vercel; rewrites `/api/*` and `/uploads/*` to Render)
  - API: `https://dealmatch-api.onrender.com`
  - Related: `crediwall.com` (`PUBLIC_PROFILE_HOST`, public profile host served by the same API). TODO: confirm in scope.
- **Hosting:**
  - Vercel project `deal-match-ai` (`prj_OREcuhwnHvNERKWbIcBWu0GRpUrK`, team `team_KBxWvGwKC1acpv5sM4yEnAAx`)
  - Render web `dealmatch-api` (`srv-das061navr4c738fhicg`), worker `Deal-Match-AI` (`srv-dbo9gbc9v7es73el62s0`; render.yaml calls it `dealmatch-worker`), workspace `tea-d5qdpvnpm1nc738ov9lg`
- **Database:** Neon Postgres 16 (pooled + unpooled URLs in `DATABASE_URL*`). Not Supabase,
  not Render Postgres. **No connector**: the `db` check is BLOCKED until a read-only Neon
  connector or role exists. App-level auth (sessions + Drizzle) is the boundary; no RLS.
- **Auth:** Auth0 (tenant `macrotechtitandev.us.auth0.com`) → `POST /api/auth/auth0-callback`
  → express-session (connect-pg-simple). Local password routes are off in production.
  Admin = `users.role = 'ADMIN'` (+ `adminRole` sub-role); `ADMIN_EMAILS` promotes at login.
- **Admin path convention:** `/api/admin/*`, guarded by `requireAdmin` / `requireSuperAdmin`
  / `requireDataPermission` (`artifacts/api-server/src/auth.ts`, `lib/admin-roles.ts`).
  Unauthenticated → 403 `SIGNED_OUT`. SPA admin pages at `/admin*` (HTML is public; data isn't).
- **Intentionally public:**
  - SPA HTML and assets; `/robots.txt`, `/sitemap.xml`
  - `/api/healthz`, `/api/healthz/worker`, `/api/system/status`
  - `/api/public/*` (changelog, catalog-summary, waitlist, unsubscribe, launch-stats,
    shareholders teaser, Maximus chat, founding-offer), rate-limited
  - `/api/v1/openapi.json` (public API docs)
  - `/api/admin-invite/:token` (invite preview)
  - Signed webhooks: `/api/stripe/webhook`, credits webhook, Resend inbound/events (Svix),
    Gmail push, Graph webhook, OpenClaw callback
  - `/api/mcp` and `/.well-known/oauth-*` (bearer/OAuth, `cors *` without credentials)
  - `VITE_AUTH0_DOMAIN`, `VITE_AUTH0_CLIENT_ID`, `VITE_SENTRY_DSN` in the client bundle
- **Accepted risks** (accepted by owner 2026-12-02, from the first scan's FP-1..FP-9 in
  `C:\Dev\chat\security_dealmatch.txt`). Scans list matches under "Accepted (not re-raised)".
  Re-raise one if its scope changes (new file, real-length key, code starts calling the API).
  - DM-AR-1: gitleaks `stripe-access-token` / `jwt` in redaction-test fixtures:
    `artifacts/api-server/src/__tests__/{error-reports,activity-log,activity-client-events}.pglite.test.ts`,
    `artifacts/api-server/src/lib/activity/registry.test.ts`, `artifacts/deal-match-ai/src/lib/activity.test.ts`.
  - DM-AR-2: gitleaks `curl-auth-header` on placeholder headers (`Bearer YOUR_API_KEY`, `{API_KEY}`,
    `x-api-key: YOUR_API_KEY`) in `artifacts/deal-match-ai/src/pages/{api-docs,admin,email-verifier}.tsx`,
    `artifacts/api-server/EMAIL_VERIFIER.md`, and inside `backup.tar.gz`.
  - DM-AR-3: gitleaks `linkedin-client-id` / `linkedin-client-secret` on field names
    (`investorLinkedIn`, `firmlinkedin`, ...) in `routes/investors.ts`, `routes/admin/investors-master.ts`,
    `lib/deal-feed/{linkedin,render}.ts`, `routes/routes.ts`, `free-enrich-sources.ts`, `pages/admin.tsx`
    (and their older `client/` paths in history).
  - DM-AR-4: gitleaks `generic-api-key` in test files: `byo-keys.pglite.test.ts`,
    `integrations-hub.pglite.test.ts`, `visual-artists.pglite.test.ts`, `datasets/gov/sam-entities.test.ts`,
    `pages/data-providers.test.tsx`.
  - DM-AR-5: `VITE_AUTH0_CLIENT_ID` in `.replit` (current line 67, history line 42): public SPA client ID.
  - DM-AR-6: gitleaks `generic-api-key` in `formd-insiders.tsx:242` (`.migration-backup/client/...`,
    history `client/src/pages/formd-insiders.tsx`): not deployed. Does not cover DM-SEC-3
    (`WIDGET_API_KEY` in history), which stays an open finding until rotated or accepted separately.
  - DM-AR-7: client-bundle pattern matches that are redaction regexes, a PEM format check, an
    `sk-ant-` input placeholder, "SLOVAKIA", and the `TOKEN_ENCRYPTION_KEY` UI label.
  - DM-AR-8: transitive advisories with no reachable call path: lodash (`_.template`, `_.unset` via
    `@auth0/auth0-spa-js`), brace-expansion (via exceljs > archiver), axios / form-data /
    follow-redirects (via `@sendgrid/client`, fixed host). Re-check on any upgrade of those parents.
  - DM-AR-9: unanchored `*.replit.dev` / `*.repl.co` CORS regexes in `lib/cors-origins.ts`, active only
    when `NODE_ENV != production` (verified live 2026-11-28: foreign origins not reflected).
  - DM-AR-10 (accepted 2026-12-07, was finding DM-SEC-3): `WIDGET_API_KEY` hard-coded in
    `client/src/pages/insiders.tsx:8`, commit `476d47d4` (2026-02-26), git history only. Accepted as a
    publishable client-side widget key; not rotated. Re-raise if the key reappears in current source
    or the provider treats it as a secret.
- **Notes:** repo has a tracked `backup.tar.gz` at the root and a `.migration-backup/`
  tree (old Replit code, not deployed). Production code is `artifacts/` + `lib/`.

---

## OptimaQuant

- **Aliases:** oq, optima, optima-quant
- **ID prefix:** OQ
- **Repo:** `C:\Dev\OptimaQuant\optima-quant` (GitHub `MacroTechTitan/optima-quant`).
  `C:\Dev\OptimaQuant` itself is not a repo.
- **Production branch:** `master`
- **Hosts:** `https://optimaquant.com`, `https://www.optimaquant.com` (Vercel),
  `https://optima-quant-api.onrender.com`, `https://claudecoon-pipeline.onrender.com`,
  `https://oq-pricing.onrender.com`
- **Hosting:** Vercel (SPA, `/api/*` → `/api/index`; project name TODO). Render:
  `optima-quant-api`, `claudecoon-pipeline` (free plan), `oq-pricing`, worker
  `oq-signal-executor`. `optimaquant-api` (`srv-d7i222f7f7vs738tgc00`) is suspended: TODO
  confirm it can be deleted (delete needs approval).
- **Database:** UNCONFIRMED. `render.yaml` declares Render Postgres `optimaquant-db`
  (`dpg-d7i222f7f7vs738tgc0g-a`, IP allowlist `0.0.0.0/0`); LegalSaaS docs name Supabase
  `crgttphjcfkretpvrstf` as "OQ". Connector: **OQ-Supabase** for the Supabase ref, Render
  `query_render_postgres` for the Render DB. TODO: owner to say which is production.
- **Auth:** Auth0 JWT (`middlewares/auth0.ts`, `checkJwt` + `getOrCreateUser`).
- **Admin path convention:** `/api/admin/*` (`routes/admin-*.ts`), `requireAdmin` in
  `middlewares/admin.ts` (DB email must equal `ADMIN_EMAIL`; has a hard-coded fallback
  address; denials return 404).
- **Intentionally public:** `/embed/*` (`frame-ancestors *`, meant to be framed),
  `/widget/*`, `/webhooks/tradingview`, invite-track router, `/api/pipeline` proxy (TODO
  confirm it is meant to be public).
- **Accepted risks:** TODO
- **Env names of note:** `DATABASE_URL`, `API_JWT_SECRET`, `ENCRYPTION_KEY`,
  `STRIPE_SECRET_KEY`, `PIPELINE_API_KEY`, `GH_PASSWORD` (all `sync: false`).

---

## EntityDocket

- **Aliases:** entitydocket, legalsaas, legal-saas, ed
- **ID prefix:** ED
- **Repo:** `C:\Dev\LegalSaaS` (GitHub `MacroTechTitan/legal-saas`).
  `C:\Dev\LegalSaaS-dual-role` is a worktree (`feat/dual-role-client`).
- **Production branch:** `master` (Render `legal-saas-api` and the compliance cron both
  deploy `master`; `docs/SCOPE.md` §12 still says `sprint/0-foundation`, stale).
- **Hosts:** `https://entitydocket.com` (marketing, built in Lovable; app at `/portal`),
  `https://legal-saas-api.onrender.com`. `https://api.entitydocket.com` is the Auth0
  audience; TODO confirm whether it is a live host.
- **Hosting:** Render web `legal-saas-api` (`srv-d9apgq67r5hc7397mjbg`, no health check
  path set), cron `entitydocket-compliance-reminders`. Vercel project `legal-saas-web`
  (TODO: docs call it a placeholder; confirm whether it serves anything).
- **Database:** Supabase `gjczfgrvnmpjijenmylv` via **LegalSaaS-Supabase**. Never touch
  `crgttphjcfkretpvrstf` from this product (`docs/PROJECT_TARGETS.md`). `startup-checks.ts`
  refuses to boot against the wrong ref or with RLS bypass misconfigured.
- **Auth:** Auth0 tenant `legalsaas.us.auth0.com`; Post-Login Action adds `firm_id` and
  `role` claims (namespace `https://entitydocket.com/`) and blocks users without a firm.
- **Admin path convention:** `/admin/*` (e.g. `/admin/fee-schedule`); `matter-access.ts`
  grants admin for role `owner` or an admin capability. Firm isolation is RLS on the app
  DB pool. TODO: how the platform-admin routes are guarded.
- **Intentionally public:** `GET /invite/:token` (`publicInvite.ts`), claim-invite routes,
  the marketing site.
- **Accepted risks:**
  - ED-AR-1 (documented in repo): `STARTUP_CHECKS=warn` emergency downgrade exists. Date TODO.
- **Notes:** a local `.env.local` exists in the repo folder; the `secrets` check verifies it
  is git-ignored.

---

## PrivSec

- **Aliases:** privsec, privsecsite
- **ID prefix:** PS
- **Repo:** GitHub `MacroTechTitan/PrivSecSite`. **TODO: no local clone found.** Clone it
  (e.g. `C:\Dev\PrivSec\PrivSecSite`) before `secrets`, `deps`, `auth`, `env` can run.
  `C:\Dev\PrivSec` holds only DB dumps and an export zip (sensitive; never commit).
  `C:\Dev\DealMatchAI\wt-privsec-src` is a Deal Match worktree, not PrivSec source.
- **Production branch:** `main` (Render `PrivSec` deploys `main`)
- **Hosts:** `https://privsec.macrotechtitan.com`, `https://privsec.onrender.com`
- **Hosting:** Render web `PrivSec` (`srv-dauqcm97lnhs739hh56g`, health `/health`).
- **Database:** Neon Postgres 16 (`neondb`; schemas `public`, `stripe`, `_system`). No
  connector: `db` check BLOCKED.
- **Auth:** shared SSO via the accounts hub (`/api/product-login?app=privsec`) plus
  `/api/auth/me`, `/api/auth/config`. The hub itself is out of scope; audit the callback
  and session creation on PrivSec's side only.
- **Admin path convention:** TODO (source not available)
- **Intentionally public:** TODO confirm. Seen answering unauthenticated GETs:
  `/api/companies[/:slug]`, `/api/investors[/:slug]`, `/api/public/v1/revenue`,
  `/api/lists/top-private-companies`, `/api/rankings`, `/api/changelog`,
  `/api/platform-stats`, `/api/credit-packs`, `/health`.
- **Accepted risks:** TODO

---

## Other products (TODO)

Add a section per product with the same fields before scanning it. Known from the Render
workspace, not yet described:

- **Telepath OS**: Render `telepath-os` (deploys `feature/phase1-production-synapse`),
  Render Postgres `telepath-os-db`. Repo TODO (`C:\Dev\Telepath-OS`?). TODO all fields.
- **AI Connect**: Render `ai-connect-api`. Repo `C:\Dev\ai-connect`? TODO all fields.
- **MTT Ad Network**: Render `mtt-ad-network` (free plan). TODO all fields.
- **LifeHackProtocol**, **FilmStack**, **maximusAI**, **MTT-Support**, **WindowZenOptimizer**:
  folders exist under `C:\Dev`. TODO: say which are live products and add sections.
- Leftover Render services `aic-sprint-5-7-final`, `aic-sprint-5-6-retest`,
  `template-html-js`, `Dashboard` (suspended): TODO decide scope or retire (delete needs approval).
