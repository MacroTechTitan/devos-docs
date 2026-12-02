---
name: db
description: Read-only database security audit of one MTT product - Supabase security advisors, RLS enabled on every table, permissive policies (true, or auth.role() = 'authenticated' alone), SECURITY DEFINER functions, and views exposed through the API. Also covers non-Supabase Postgres (grants, public schema). Use for RLS reviews or "is <product>'s database locked down".
argument-hint: <product>
---

# mtt-sec: db

## Rules (always)

- Read-only. **SELECT on catalog views only** (`pg_catalog`, `information_schema`).
  Never select user data rows. Never run DDL: proposed `ALTER`/`CREATE POLICY`/`REVOKE`
  go in the report as SQL diffs, applied only on the owner's yes.
- Never print a secret value (connection strings, keys, JWT secrets).
- Never touch the accounts hub.
- DDL, prod data writes, Stripe, and deletes need approval.
- Use the existing connectors: **OQ-Supabase** and **LegalSaaS-Supabase** (Supabase MCP),
  **Render** (`query_render_postgres` is read-only SQL) for Render Postgres. Never ask
  for credentials. Use the connector whose project list contains the product's ref.
- Report to `C:\Dev\chat\security_<product>.txt`, severity-ordered summary at the top.
- Full rules: `references/rules.md`. Severity: `references/severity.md`.

## Inputs

From `references/products.md`: database kind (Supabase ref / Render Postgres / other),
which connector, which schemas are API-exposed (Supabase default: `public`,
`graphql_public`).

## Steps (Supabase)

1. **Advisors.** `get_advisors` with `type: security` for the project ref. Record every
   lint (name, level, object). Then `type: performance` only for `auth_rls_initplan`
   and `multiple_permissive_policies` (they affect policy correctness).

2. **RLS on every table** in exposed schemas:
   ```sql
   select n.nspname as schema, c.relname as table, c.relrowsecurity as rls, c.relforcerowsecurity as forced
   from pg_class c join pg_namespace n on n.oid = c.relnamespace
   where c.relkind in ('r','p') and n.nspname in ('public','graphql_public')
   order by 1,2;
   ```
   `rls = false` on an exposed table: S1 if `anon` has any privilege on it, else S2.
   Check grants:
   ```sql
   select table_schema, table_name, grantee, string_agg(privilege_type, ',') as privs
   from information_schema.role_table_grants
   where grantee in ('anon','authenticated') and table_schema in ('public','graphql_public')
   group by 1,2,3 order by 1,2,3;
   ```

3. **Permissive policies.**
   ```sql
   select schemaname, tablename, policyname, cmd, roles, permissive, qual, with_check
   from pg_policies where schemaname in ('public','graphql_public') order by 1,2,3;
   ```
   Flag: `qual` or `with_check` is `true`; the only condition is
   `auth.role() = 'authenticated'` or `(auth.uid() IS NOT NULL)`; roles include `anon`
   or `public` on `INSERT/UPDATE/DELETE`; `UPDATE` without `with_check`. A `SELECT ... true`
   on a table in "Intentionally public" is accepted, not a finding.

4. **SECURITY DEFINER functions.**
   ```sql
   select n.nspname as schema, p.proname as fn, pg_get_userbyid(p.proowner) as owner,
          p.proconfig as config, has_function_privilege('anon', p.oid, 'execute') as anon_exec,
          has_function_privilege('authenticated', p.oid, 'execute') as auth_exec
   from pg_proc p join pg_namespace n on n.oid = p.pronamespace
   where p.prosecdef and n.nspname not in ('pg_catalog','information_schema','auth','storage','realtime','extensions','graphql','vault','pgsodium','supabase_functions','net','cron')
   order by 1,2;
   ```
   Flag: callable by `anon`/`authenticated` in an exposed schema (S2, S1 if it returns
   or modifies other users' rows); `config` lacks `search_path=` (S3).

5. **Exposed views.**
   ```sql
   select n.nspname, c.relname, c.reloptions
   from pg_class c join pg_namespace n on n.oid = c.relnamespace
   where c.relkind in ('v','m') and n.nspname in ('public','graphql_public');
   ```
   A view without `security_invoker=true` runs as its owner and bypasses RLS of the
   tables under it. Cross-check with grants from step 2.

6. **Storage.** `select id, name, public from storage.buckets;` Public buckets not in
   "Intentionally public" are findings. Policies on `storage.objects` get the step 3 test.

## Steps (non-Supabase Postgres, e.g. Render)

App-level auth (sessions + ORM) is the boundary here, so RLS absence is Info, not a
finding. Instead check: the app's DB role is not a superuser
(`select rolname, rolsuper, rolcreaterole, rolbypassrls from pg_roles where rolname = current_user;`),
`PUBLIC` has no `CREATE` on schema `public`, and the database is not reachable without
an IP allowlist (Render: `get_postgres` → `ipAllowList`; `0.0.0.0/0` is S2).

## Output section

`## Database` with findings `<P>-DB-n`. Each fix is the exact SQL (e.g.
`alter table public.x enable row level security;` plus a policy using `auth.uid()`),
marked **needs DDL approval**.
