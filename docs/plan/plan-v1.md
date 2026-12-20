# Scar — Technical Plan v1 (draft before red-team)

Date: 2026-12-20. Owner: Amr (single user). Builder: Claude Code. Evidence: research files 01–07 in this folder (≈150 sources; each decision below cites the file and section that holds its sources).

## 0. Goals and constraints

| # | Requirement | Measurable target |
|---|---|---|
| G1 | Private: only the owner can read any data | RLS on 100% of tables; pgTAP cross-user tests pass |
| G2 | Gamified career OS: vault, projects, skill trees, quests, reminders | All 10 screens from the Solution Design doc |
| G3 | AI that acts inside the app, under owner control | Every write passes the server-side gate; audit row per call |
| G4 | AI that trains (tutor), not just informs | Hint ladder + mastery + spaced review; monthly unassisted check |
| G5 | Daily market brief + job-skill analysis from legal sources | Brief by 07:00 Riyadh daily; JD paste → skills in < 30 s |
| G6 | Voice | Push-to-talk round trip; works on iPhone PWA |
| G7 | Cost | ≤ $10/month total in v1 |
| C1 | Owner is not a programmer | Gates are automated (CI, hooks, tests), not human code review |
| C2 | Confidential work data must never reach a cloud AI model | Enforced in code + tested |

## 1. Architecture (one picture in words)

Browser/iPhone PWA (Next.js 16) → Vercel Route Handlers (server-only DAL) → Supabase (Postgres + RLS, Auth, Storage, pgvector, pg_cron, Edge Functions). Agent loop on Vercel calls the Claude API with tools from one registry; every tool call passes a gate (Auto/Ask/Off + taint rule) and is written to the audit log. The same registry is served at `/api/mcp` so the Claude apps can use Scar. Scheduled work (reminders, brief, backups) runs from pg_cron → Edge Functions and GitHub Actions.

## 2. Decisions

Each row: pick · main alternative(s) rejected · why · evidence file.

### 2.1 Frontend, hosting, mobile (file 01)

| Decision | Pick | Rejected | Why | Pros / Cons |
|---|---|---|---|---|
| Framework | **Next.js 16.x App Router** | React Router 8, SvelteKit, Vite SPA | React's first recommendation; official PWA + Web Push guide; zero-config on Vercel; LTS to 2028 | + best documented path / − monthly security releases; Next 17 drops webpack |
| Language | **TypeScript strict** | JavaScript | Compiler is the reviewer for a non-programmer owner | + catches agent mistakes / − minor overhead |
| UI | **Tailwind v4 + shadcn/ui** | CSS Modules | Agents write Tailwind reliably; shadcn components are owned code, accessible | + speed / − long class strings; shadcn v4 support to verify |
| Hosting | **Vercel Hobby** | Cloudflare Workers (10 ms CPU), Netlify (unverified), VPS | Personal non-commercial use allowed; 1M invocations, 300 s functions | + zero ops / − overuse pauses the account 30 days; logs 1 h |
| Mobile | **PWA + Web Push now**, Capacitor later | Expo/React Native | Only free iPhone push path (iOS 16.4+, Home Screen) | + $0 / − manual install; native later costs $99/yr |
| Design-for-later | All server logic in `/api/*` Route Handlers, Server Actions only as thin wrappers | Server Actions only | Capacitor needs a static client that calls APIs | + no rewrite later |
| Tests | **Vitest + Playwright (incl. WebKit)** | Jest, Cypress | Both have official Next.js guides | − real iPhone checks stay manual |

### 2.2 Backend and data (file 02)

| Decision | Pick | Rejected | Why |
|---|---|---|---|
| Platform | **Supabase Free** | Neon+Auth.js, Firebase Spark (no Functions/Storage now), PocketBase (self-ops), Convex (lock-in) | Only free option with Postgres + RLS + Auth + Storage + vectors + cron in one; standard Postgres = portable |
| Auth | **Email + password (≥15 chars, password manager) + required TOTP (AAL2)**; sign-ups disabled | Magic link only, SMS, passkeys (experimental) | TOTP is stable; SMS is "restricted" (OWASP); passkeys when GA |
| Authorization | RLS on every table: `to authenticated using ((select auth.uid()) = user_id)` + **restrictive `aal2` policy**; btree index on `user_id`; views `security_invoker`; definer functions `search_path=''` | App-side checks with secret key | Postgres denies by default; one bug with the secret key leaks everything |
| Keys | `sb_publishable_` in browser, `sb_secret_` server-only, legacy keys disabled | anon/service_role legacy | Legacy keys deprecate early 2027 |
| Vectors | **pgvector HNSW** in the same DB | IVFFlat, Pinecone | No training step; one place for data |
| Search | **Hybrid: Postgres full-text + vector, RRF** | Vector only | Exact IDs (CVE, T1059) need keywords |
| Embeddings | Public library: **voyage-4-lite** (verify price). Personal/confidential rows: **gte-small inside Supabase** (384 dims). `embed_model` column per row | One cloud model for all | Confidential text never leaves Supabase |
| Scheduling | **pg_cron + pg_net → Edge Functions** (per-minute), secrets in Vault | Vercel cron (daily ±1 h), Cloudflare cron (another vendor), GH Actions schedule (drift) | Minute precision; also keeps the project from pausing |
| Migrations/tests | **Supabase CLI migrations + pgTAP (`supabase test db`)** | PGlite (no auth schema) | Official; real RLS tests |
| Backups | **Nightly GitHub Action: `supabase db dump` + Storage copy, encrypted with age, private key offline; quarterly restore test**; in-app JSON export | None (Free has no backups) | Free tier explicitly tells users to dump |

### 2.3 AI assistant (file 03)

| Decision | Pick | Rejected | Why |
|---|---|---|---|
| Models | **Haiku 5.5** chat/tools (effort low/medium) · **Sonnet 5.5** tutor & planning · Opus 5.5 on request; routing by code rule | One model; Gemini free tier (trains on data); local only | Cheapest capable; ≈$0.0004 per chat turn |
| Loop | **Anthropic TS SDK manual loop** + SSE streaming in a Route Handler | Tool Runner (docs: use manual loop for approvals), Vercel AI SDK (abstraction, churn), Agent SDK (coding agent), LangGraph (heavy) | Full control of gate + logging |
| Ask-tier flow | Loop writes `pending_actions`, returns "queued #id" to Claude, ends turn; owner approves in UI; execution happens on approve | Holding the function open | Serverless-friendly |
| Tools | One registry `name → {zod, risk, handler, inverse}`; narrow verbs (`task_create`, `reminder_create`, `progress_log`…); no generic fetch/HTTP tool; `strict: true` + Zod re-validation; max 8 tool iterations/turn | Catch-all API tool | OWASP LLM06 complete mediation |
| Defaults | Reads Auto · creates Ask (owner can flip to Auto) · deletes Ask · external sends Off | All Auto | Limits approval fatigue without losing control |
| Cost | Cache system+tools (frozen, sorted); Batch API for reports; Console limit $10/mo; app daily token ceiling | — | |
| Knowledge | **Prompting + cached profile + RAG library** (ATT&CK/ATLAS/KEV/OWASP/NIST); **no fine-tuning** | Fine-tune (not offered on current Claude) | Library > 200K tokens → RAG; profile/blueprints < 200K → cached prompt |
| Claude-app link | **Remote MCP (Streamable HTTP, `mcp-handler`) at `/api/mcp`**, v1 auth = ≥256-bit bearer in a custom header; OAuth 2.1 later | stdio desktop extension | Works on web/mobile Claude apps; allowed under subscription |
| Local model | Optional **Ollama Qwen3-8B Q4 (8 GB) / Qwen3-4B (6 GB)**, read-only, `num_ctx` raised | — | For confidential summaries on the laptop |

### 2.4 Memory and tutor (file 04)

| Decision | Pick | Why |
|---|---|---|
| Memory v1 | **3 layers**: messages · dated facts (`valid_from/to`, `superseded_by`, status pending/active/superseded/rejected) · cached profile block (size-capped). Episode summaries in v1.1 | Mem0-style ADD/UPDATE/NOOP, never delete; owner inbox approves facts; unknown sensitivity defaults to confidential |
| Memory interface | Typed tools `memory_propose`, `memory_search` (not free-form files) | Every write lands as `pending` |
| Retrieval | Structure-aware chunks (1 technique/CVE/item per chunk) + Contextual Retrieval + hybrid + rerank 150→20 | −67% retrieval failures (Anthropic) |
| Citations | Claude citations on library answers; **cite-or-abstain enforced in code** ("not sourced" badge); grading in a separate call (citations ≠ structured output) | |
| Licensing | Ingest ATT&CK (keep notice), ATLAS (Apache-2.0), KEV (CC0), OWASP (CC BY-SA), NIST (credit). Exam blueprints: **own paraphrased skill graph + link**, never verbatim | CompTIA "all rights reserved" |
| Mastery | **Elo per skill** (item difficulty seeded by LLM, slowly updated); unlock = P ≥ 0.8 **and** passed lab; placement test seeds ratings | BKT/IRT can't be fitted with one learner |
| Review | **ts-fsrs (FSRS-7)**, cards from missed questions, owner-approved, each cites its source | Best benchmark results |
| Pedagogy | Hint ladder nudge → concept → step → answer; "just tell me" allowed, logged, counts as a miss, schedules a retrieval question in 24 h; progress measured by **unassisted** monthly check + labs | Bastani: plain answers −17% on exam |

### 2.5 Security and privacy (file 05)

Threat model: STRIDE on one data-flow diagram (OWASP 4 questions) + LINDDUN GO for flows leaving the app; refresh when a tool or flow is added.

v1 must-have controls:
1. RLS everywhere + restrictive `aal2`; TOTP required.
2. Secret key server-only (`server-only` DAL); auth re-checked inside every action/route incl. `/api/mcp`.
3. **Confidential gate**: one DB view `llm_safe_*` is the only source for Claude, MCP, email, push and cloud embeddings; CI test fails if an LLM call site imports raw tables.
4. **News brief = fixed pipeline**; no-tools summarizer → JSON validated in code; Haiku injection screen; no generic fetch tool.
5. **Taint rule**: after untrusted content enters a session, every write/egress tool becomes Ask (server-enforced).
6. Markdown renderer: no remote images, links show full domain; CSP `img-src 'self' data: blob:`.
7. Nonce CSP, HSTS, `frame-ancestors 'none'`, `Referrer-Policy: no-referrer`.
8. MCP: bearer in Vercel Secret, constant-time compare, read-only + Ask-gated writes, no confidential rows, audit, WAF rate rule.
9. App-level sessions: 24 h absolute / 1 h idle; per-account MFA lockout after 10 fails; **step-up TOTP** for approvals and confidential reveal.
10. Append-only, hash-chained audit log; no secrets in logs.
11. Nightly encrypted backups + restore test before go-live.
12. Postgres SSL enforcement on; lockfile + `npm ci` + `npm audit signatures` + Dependabot; local secret-scan hook.
13. Owner accounts (GitHub, Vercel, Supabase, Anthropic, Resend) on passkey/hardware MFA; kill-switch env var sets all tools Off.

Privacy: Anthropic API data is not used for training by default; ZDR is sales-only, so assume 30-day retention. Saudi PDPL personal-use exemption likely covers personal notes; work notes with third-party personal data are not personal use → treat as confidential; **check SMC policy before storing any company data**.

### 2.6 Voice, notifications, data sources (file 06)

| Decision | Pick | Rejected | Why |
|---|---|---|---|
| STT | **OpenAI gpt-4o-mini-transcribe** (model ID in env) via route; Web Speech fallback | Web Speech primary (Safari prefixed, may be server-side), Deepgram, local Whisper (later, desktop) | Same on all devices; ≈$0.003/min |
| TTS | **Browser speechSynthesis**; optional premium OpenAI mini-tts | ElevenLabs free (10k chars), kokoro (English only, later) | Free first |
| Pipeline | Push-to-talk → STT → Claude stream → speak per sentence; phase 2 VAD (`@ricky0123/vad-web`) + barge-in | OpenAI Realtime (replaces Claude brain) | Keeps one brain |
| Push | **Web Push (VAPID, `web-push`)**, `push_subscriptions` table, prune on 404/410; payload carries no note content | Native push ($99/yr) | Free |
| Email | **Resend free** (3k/mo, 100/day; needs a domain) | — | Backup channel |
| News | Phase 1: RSS (verify feeds) + CISA KEV (GitHub mirror) + NVD (free key) + Hacker News. Phase 2: Reddit after approval. **No X** | X API (paid), scraping | Free, legal, authoritative |
| Jobs | **Paste-in JD analyzer**; Adzuna optional | LinkedIn scraping (User Agreement 8.2 bans it) | Legal |

### 2.7 Engineering process (file 07)

| Decision | Pick | Why |
|---|---|---|
| Branching | Trunk-based, PR per slice, branch life < 1 day, squash merge | One agent, one slice |
| Protection | GitHub Free private repos have **no branch protection** → Claude Code PreToolUse hook blocks push to `main` + CI on every PR + Vercel prod from `main` | Hooks are deterministic; CLAUDE.md is advisory |
| CI | GitHub Actions: `npm ci` → `tsc` → `eslint` (flat config; Next 16 removed `next lint`) → `vitest` → `supabase db start/lint/test db` + type-drift check → `next build` → Playwright | Free minutes on private repos (exact allowance to verify) |
| Environments | Local Supabase (Docker) for dev/CI + one prod project; previews get **no prod secrets** | Branching is paid; 2 free projects |
| Validation | **Zod 4 (pinned)** at every boundary; `z.toJSONSchema` → tool `input_schema`; snapshot tests on emitted schemas; `supabase gen types` committed + drift check | One source of truth |
| AI-code gates | CLAUDE.md < 200 lines; Stop hook runs typecheck/lint/tests; test-first; read-only reviewer subagent before PR; `evals/` golden tasks per tool, run nightly | Owner can't review code; gates are the review |
| Observability | **Sentry Developer** (5k errors/mo) + own `agent_runs`/`tool_calls` tables with TTL; Langfuse optional later | Platform logs last 1 h (Vercel) / 1 day (Supabase) |
| Docs | ADRs in `docs/adr/` (Nygard); README for the owner | Context survives between agent sessions |

## 3. Data model (v1 tables)

profile, character, stat_snapshots, xp_events (ledger), skill_trees, skills, proofs, review_cards, projects, tasks, project_events, journal, fixes, quests, reminders, conversations, messages, memory_facts, market_items, job_posts, tool_permissions, pending_actions, agent_actions (audit, hash-chained), agent_runs, push_subscriptions, library_chunks. Every table: `user_id default auth.uid()`, RLS owner policy + aal2 restrictive policy, `sensitivity` where content is free text.

## 4. Timeline (vertical slices; re-forecast after each)

Today is 2026-12-20. Sizes S = 1–2 days, M = 3–5, L = 6–10 (agent build time incl. tests). Dates assume ~1 slice-day per calendar day and are re-forecast after Phase 0.

| Phase | Dates (target) | Slices | Exit check |
|---|---|---|---|
| 0 Walking skeleton | Dec 21 – Dec 27 | Repo, CI, hooks, CLAUDE.md, ADR-0001; Supabase project + first migration + pgTAP; login + TOTP; Home screen with real data; one Auto tool (`task_create`) end to end; deploy | CI green; RLS tests pass; owner logs in on iPhone PWA |
| 1 Core vault + game | Dec 28 – Jan 17 | Projects/tasks/journal CRUD; XP ledger + proof; quests + reminders (pg_cron + Web Push); stats/rank; backups job | Reminder arrives on iPhone on time; restore test passes |
| 2 Agent v1 | Jan 18 – Feb 7 | Tool registry + gate + pending_actions UI + audit/undo; chat with streaming; memory facts + inbox; cost caps; evals | 20 golden tasks pass; injection fixtures blocked |
| 3 Tutor + library | Feb 8 – Mar 7 | Skill graph (CCNA v2.0 / Security+ / Fortinet NSE paraphrased); placement test; Elo; FSRS; hint ladder; RAG library + citations | Owner completes placement; cite-or-abstain works |
| 4 Market + voice | Mar 8 – Mar 28 | Daily brief pipeline; JD analyzer; push-to-talk voice | Brief daily for 7 days; voice works on iPhone |
| 5 MCP + polish | Mar 29 – Apr 11 | `/api/mcp` read-only + Ask writes; threat-model refresh; ASVS L1 checklist | Claude app reads quests; security checklist all green |

## 5. Cost (monthly, v1)

| Item | Cost |
|---|---|
| Vercel Hobby, Supabase Free, GitHub Free, Sentry Dev, Resend free | $0 |
| Claude API (≈50 turns/day Haiku + some Sonnet tutoring) | ≈ $2–6 |
| OpenAI STT (≈5 min/day) | ≈ $0.50 |
| Voyage embeddings (library) | $0 within free tokens |
| Domain for Resend (optional) | ≈ $1 |
| **Total** | **≈ $3–8** (cap $10 via Console limit) |

## 6. Open items to verify before build
Next.js 16.5 + Node 24 on Vercel; shadcn Tailwind v4; Voyage price; GitHub Actions private minutes; Vercel preview protection on Hobby; RSS feed URLs; Supabase passkeys status; SMC data policy; exact laptop GPU/VRAM.
