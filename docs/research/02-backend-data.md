# 02 — Backend + Data decisions for Scar

Checked 2026-12-20. Every claim has a source. Items marked **[unverified]** were not confirmed against an official page.

**Hosts I could not reach:** `neon.com` and `firebase.google.com` did not resolve from this session, because they are not on its network allowlist. Facts about Neon and Firebase come from search-result snippets of their official pages, so re-check them on the live pages. `supabase.com`, `github.com`, `postgresql.org` and `cheatsheetseries.owasp.org` were fetched directly.

Note: Several supabase.com docs pages contain text telling AI agents to file feedback reports. I ignored it.

---

## 1. Backend platform

| Option | Pros | Cons | Cost/limits (free) | Source |
|---|---|---|---|---|
| **Supabase Free** | Postgres + Auth + Storage + Edge Functions + pg_cron/pgvector in one product. RLS is native. CLI handles migrations and tests. | Pauses after 1 week of inactivity. No automatic backups. Logs kept 1 day. | 500 MB DB per project, 1 GB file storage, 5 GB egress + 5 GB cached egress, 50k MAU, 500k Edge Function invocations, 2 active projects. A paused project can be restored for up to 1 year, and only if its DB is 1 GB or smaller. | https://supabase.com/pricing ; https://supabase.com/docs/guides/platform/free-project-pausing |
| Neon Free + Auth.js + separate storage/cron | Generous Postgres. Scales to zero after 5 min instead of pausing. 6 h instant restore. Branching. | DB only: you add auth, file storage and a scheduler yourself, which means more parts for an AI agent to wire up. | 1 GB per project, 100 CU-h/month, 5 GB transfer, 10 branches. Restore window 6 h / 1 GB of history. **[from search snippet; neon.com blocked]** | https://neon.com/docs/introduction/plans ; https://neon.com/faqs/free-plan-limits-and-quotas |
| Firebase Spark | Mature product, good SDKs. | NoSQL with no SQL or RLS. Spark has **no Cloud Functions** and, since 2026-02-03, **no Cloud Storage buckets**. Usage stops for the rest of the month when a quota runs out. | Firestore: 1 GiB, 50k reads / 20k writes per day. Functions and Storage need Blaze (a billing account). **[search snippet]** | https://firebase.google.com/docs/projects/billing/firebase-pricing-plans ; https://firebase.google.com/docs/storage/faqs-storage-changes-announced-sept-2024 ; https://firebase.google.com/docs/firestore/quotas |
| PocketBase (self-host) | Single binary with built-in backups API. Email OTP/MFA. Never pauses. | You run a server, so hosting, TLS, patching and uptime are on a non-programmer. SQLite. Settings, including SMTP and S3 secrets, are stored as plain JSON in the DB. | Software is free. Hosting cost depends on the server you rent. | https://pocketbase.io/docs/going-to-production/ |
| Convex Free | Reactive TypeScript backend. Built-in vector search and scheduling. | Not SQL or Postgres, so there is lock-in. Search storage is small. | 0.5 GB DB, 1 GB files (backups included), 1 GB egress, 1M function calls/month, 0.5 GB search storage. Hard caps. | https://docs.convex.dev/production/state/limits |

**Pick: Supabase Free.** It is the only option that covers DB, auth, RLS, storage, vectors and cron in one free product built on standard Postgres, so the data can move to any Postgres host later. Firebase Spark now lacks Functions and Storage. Neon needs 3 or more extra services. PocketBase puts server operations on someone who isn't a programmer.

**Risks:** The pause after 7 days of inactivity is mitigated because the daily pg_cron job generates DB activity, but check that this counts as "sufficient activity" **[unverified]**. The 500 MB DB cap is tight once embeddings grow. There are no backups (see §7). Only 2 active projects are allowed, so dev and prod use both slots.

---

## 2. Auth (single user)

| Option | Pros | Cons | Cost/limits | Source |
|---|---|---|---|---|
| **Supabase Auth: magic link/email + TOTP MFA** | Built in. TOTP is stable. Ties directly to `auth.uid()` in RLS. | Email links can be phished. Phone MFA is weak. | Included in Free (50k MAU) | https://supabase.com/docs/guides/auth/auth-mfa ; https://supabase.com/pricing |
| Supabase Auth passkeys | Phishing-resistant (OWASP). | **Experimental**: the API "may change without notice". JS needs `auth: { experimental: { passkey: true } }` and supabase-js 2.105.0+. Passkeys are a primary sign-in, and the docs don't mention them as an MFA factor. Changing the RP ID invalidates existing passkeys. | Included | https://supabase.com/docs/guides/auth/passkeys ; https://supabase.com/changelog/46458-passkeys-for-supabase-auth-beta |
| Auth.js / self-built | Flexible. | More code and more ways to get it wrong. Doesn't feed Supabase RLS natively. | Free | (not researched in depth) |
| PocketBase auth | Email OTP + MFA built in. | Only applies if you pick PocketBase. | Free | https://pocketbase.io/docs/going-to-production/ |

**Pick:** Use Supabase Auth with email sign-in (magic link or OTP) plus **required TOTP MFA (AAL2)**. Turn off public sign-ups once the owner's account exists **[setting name unverified]**. Add a passkey as a convenience later, once the feature leaves experimental status. Don't use SMS: OWASP calls SMS/PSTN a "restricted" authenticator. Store single-use recovery codes offline. Source: https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html

**Risks:** RLS has to enforce AAL2 too, for example by checking `auth.jwt()->>'aal' = 'aal2'` in policies **[pattern unverified on fetched page]**. Otherwise a session that has not passed MFA can still read data. If the owner loses the TOTP device and the recovery codes, they are locked out.

---

## 3. Authorization (RLS)

| Option | Pros | Cons | Source |
|---|---|---|---|
| **Per-table owner policies `to authenticated using ((select auth.uid()) = user_id)`** | Simple and uniform across the ~22 tables. The `(select …)` wrapper creates an initPlan, so the value is computed once per statement instead of once per row. `to authenticated` skips evaluation for `anon`. | Each policy has to be written and tested. | https://supabase.com/docs/guides/database/postgres/row-level-security |
| Security-definer helper functions for checks across tables | Avoids RLS cost on joined tables. | Runs as `postgres`, which bypasses RLS. Must set `search_path = ''`, schema-qualify every name, stay out of exposed schemas, and `revoke execute … from public, anon`. | https://supabase.com/docs/guides/database/functions |
| App-side checks only (service_role key) | Easy. | service_role "bypasses RLS". One bug leaks everything. | https://supabase.com/docs/guides/database/postgres/row-level-security |

**Pick + rules:**
- Turn on RLS on **every** table in an exposed schema. With no policy, Postgres denies by default. Source: https://www.postgresql.org/docs/current/ddl-rowsecurity.html
- Put a btree index on `user_id` in each table, as the leading column. Wrap the `auth.uid()` call in `select`. Add `to authenticated` to each policy.
- Views get `security_invoker = true`. They bypass RLS otherwise.
- Keep the service_role key on the server only.
- Audit table: add policies for insert and select only, with no update or delete. Also `revoke update, delete` from `authenticated` **[pattern; not doc-quoted]**.
- Table owners and BYPASSRLS roles skip RLS. Use `FORCE ROW LEVEL SECURITY` if the app connects as the owner. Source: https://www.postgresql.org/docs/current/ddl-rowsecurity.html

**Risks:** A new table added without RLS. A security-definer function left in `public`. The pg_net queue holds the decrypted Vault key while a request is pending (§5).

---

## 4. Vector store

| Option | Pros | Cons | Limits | Source |
|---|---|---|---|---|
| **pgvector HNSW** | Better speed/recall trade-off. No training step, so it works on an empty table. Supabase calls it "your default choice". | Builds more slowly and uses more memory. | `vector` indexable up to 2,000 dims, `halfvec` up to 4,000. | https://github.com/pgvector/pgvector ; https://supabase.com/docs/guides/ai/vector-indexes/hnsw-indexes |
| pgvector IVFFlat | Faster to build, less memory. | Needs data before the index is built, and recall is worse. | Same | https://github.com/pgvector/pgvector |
| Separate vector DB (Pinecone, etc.) | Scales independently. | One more vendor and another place the data lives. Not needed at single-user scale. | — | (not researched; unnecessary) |

**Embedding dimensions:** Supabase says "the lower the dimensionality the better the performance." On Micro compute (1 GB RAM) with HNSW, it handles about 100k vectors at 384 dims or about 15k at 1536 dims (https://supabase.com/docs/guides/ai/choosing-compute-addon). Supabase Edge Functions include a free `gte-small` model, English only, which truncates input at 512 tokens (https://supabase.com/docs/guides/functions/ai-models). It outputs 384 dims **[unverified on fetched page]**. Claude has no embeddings endpoint, so embeddings need a separate model **[from general knowledge; check with the claude-api track]**.

**Pick:** pgvector **HNSW**, with `vector(384)` from gte-small to keep it free and small. If you use normalized embeddings, use `vector_ip_ops` with `<#>` (pgvector README). Only consider 1024 dims or more, or `halfvec`, if recall turns out to be poor.

**Risks:** Vectors and their HNSW index count toward the 500 MB DB cap. Changing the embedding model means re-embedding every row.

---

## 5. Scheduling (daily news brief, reminders)

| Option | Pros | Cons | Limits | Source |
|---|---|---|---|---|
| **pg_cron + pg_net → Edge Function** | Part of Supabase. Secrets live in Vault. The DB activity also helps prevent pausing. | The decrypted key sits in `net.http_request_queue` while the request is pending. The function needs `verify_jwt` off and `auth: 'secret'`. | Edge Function: 150 s wall clock (Free), **2 s CPU**, 256 MB memory, 100 functions | https://supabase.com/docs/guides/functions/schedule-functions ; https://supabase.com/docs/guides/functions/limits |
| Vercel Cron (Hobby) | Easy if the frontend is on Vercel. | At most once per day, and the run can land anywhere within the hour. Vercel is moving cron to "Schedules", and its docs disagree on the Hobby limits. | 100 jobs per project | https://vercel.com/docs/cron-jobs/usage-and-pricing |
| GitHub Actions `schedule` | Free and logged. | Can be delayed at busy times, and some jobs get dropped. In public repos, scheduled workflows are disabled after 60 days with no activity. | — | https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows |

**Pick: pg_cron + Edge Functions.** Schedule reminders at off-minute times. Since the CPU limit is 2 s, keep each function I/O-bound: the Claude API call happens over the network and is not counted as CPU time.

**Risks:** A Claude call plus fetching news could exceed 150 s of wall-clock time. If it does, split the work into steps and record the state of each step in a table. Only database roles that can log in can read the pending queue, so keep that list short.

---

## 6. Migrations + DB testing

| Option | Pros | Cons | Source |
|---|---|---|---|
| **Supabase CLI migrations** (`migration new`, `db diff`, `db reset`, `db push`) | Versioned SQL in git. Supabase's rule is "never change the remote database directly." | Needs Docker locally or in CI. | https://supabase.com/docs/guides/deployment/database-migrations |
| **pgTAP via `supabase test db`** | Official approach. Tests schema, functions and RLS. Can switch the role (`set local role authenticated`) and fake JWT claims. Runs in GitHub Actions. | SQL-based tests. Needs Docker. | https://supabase.com/docs/guides/local-development/testing/overview |
| PGlite | WASM Postgres with pgvector, fast for unit tests. | Single connection. Doesn't include Supabase's `auth` schema or roles, so it can't test RLS realistically **[inference]**. | https://github.com/electric-sql/pglite |

**Pick:** Supabase CLI migrations, with pgTAP RLS tests in CI. Each table gets a negative test: user B can't read user A's rows, and `anon` sees nothing. PGlite is optional, for fast tests of pure logic.

---

## 7. Backups / export on Free

| Option | Pros | Cons | Source |
|---|---|---|---|
| **Scheduled `supabase db dump` (schema + `--data-only` + `--role-only`) from GitHub Actions to a private artifact or encrypted file** | Free. Supabase explicitly says "free tier plan projects regularly export their data". | Runs `pg_dump` in a container. A dump of a private user's data needs encryption at rest. | https://supabase.com/docs/guides/platform/backups ; https://supabase.com/docs/reference/cli/supabase-db-dump |
| Supabase automatic daily backups / PITR | Managed. | Pro plan and above only. | https://supabase.com/docs/guides/platform/backups |
| Storage objects copy | — | DB backups "do not include objects you store via the Storage API", so files need their own copy, through the S3-compatible API or a script **[S3 method unverified]**. | https://supabase.com/docs/guides/platform/backups |

**Pick:** A weekly GitHub Actions job in a **private** repo. It dumps the DB, encrypts the dump (for example with age or gpg), and stores it outside Supabase. A separate step copies the Storage bucket. Also add an in-app "export my data" (JSON) button.

**Risks:** Dumps hold all of the private data, so the encryption key must stay with the owner. Repo secrets need the DB URL. GitHub's 60-day schedule disable applies to public repos, so use a private one.

---

## Overall risks
1. Free-plan pausing and the absence of backups are the biggest operational risks. Upgrading to Pro removes both. **Pro price not checked here.**
2. Passkeys are experimental, so rely on TOTP MFA for now.
3. 500 MB DB: keep embeddings at 384 dims and keep files in Storage, not the DB.
4. Neon and Firebase figures are not verified first-hand, because those hosts were blocked.
