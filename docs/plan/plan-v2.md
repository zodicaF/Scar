# Scar — Technical Plan v2

Revised 2026-12-20 after an expert red-team review. Single owner: Amr. Builder: Claude Code.

## 1. Summary

Scar v1 is a lean, private career app: a vault, a game layer (quests, XP, rank) and reminders, released by **31 Jan 2027**. It runs on **4 vendors**: Anthropic, Supabase, Vercel and GitHub. A narrow AI agent comes next, then tutor-lite, then the market brief. Each later phase starts only if two weeks of real use show you actually use Scar.

| What changed from v1 | Why (red-team finding #) |
|---|---|
| New Phase −1 gate: get SMC's written data policy before storing any work data | Storing employer firewall configs could breach company policy (#1) |
| MCP connector moved out of v1 | The Claude apps can browse and read Gmail, so data could leak beyond Scar's control (#2) |
| Every message is scanned for confidential data before it reaches Claude | The biggest leak path is you pasting a config into chat (#3) |
| The confidential rule is enforced by database permissions, not a code check | A code check can be bypassed without anyone noticing (#4, #5) |
| Vendors cut from 8 to 4 (OpenAI, Voyage, Resend and Sentry dropped from v1) | Fewer accounts to secure and fewer bills (#6, #16) |
| RAG library, Elo, hash chain, undo engine and 2 embedding models cut from v1 | Too much engineering for one user (#17, #22, #26, #28) |
| AI budget per feature, with spend shown on Home | Sonnet tutoring alone could cost ~$34/month (#11) |
| Timeline plans for Ramadan, Eid, the Fri–Sat weekend and a 2-week usage check | The calendar was ignored; nothing tested whether you'd use it (#10, #24) |

## 2. Goals and constraints

| # | Requirement | Target you can check |
|---|---|---|
| G1 | Only you can read your data | Every table locked; automatic tests prove a second user sees nothing |
| G2 | Career vault + game | Projects, tasks, journal, quests, XP/rank, reminders working daily |
| G3 | AI acts only under your control | Every action passes a server gate; the AI can never approve itself |
| G4 | AI trains you | Hints before answers; spaced review; a monthly check without help |
| G5 | Market brief + job skills from legal sources | Brief by 07:00 Riyadh; job post → skills in under 30 s |
| G6 | Voice (later) | Hold-to-talk round trip on iPhone |
| G7 | Cost | ≤ $10/month, with per-feature caps |
| C1 | You are not a programmer | Automated gates (CI, hooks, tests) replace human code review |
| C2 | Confidential data | Stored confidential notes are never sent to any AI; obvious confidential input is blocked before sending |

## 3. Phase −1: decisions before any code (Dec 21–24)

1. **SMC data policy (blocking).** Ask IT security or your manager in writing: may work notes go into a personal cloud app? Until there's an answer, Scar stores **no employer data**: no IPs, hostnames, configs, ticket text or colleague names. Learning notes in your own words are fine.
2. **Existing SMC skills.** Your Claude account already has skills containing SMC Stadium and Laysen firewall configs. Check them against the same policy.
3. **Target exam.** Pick one exam and a date. This decides which skill tree gets built first.
4. **Account inventory.** List every account that could take over Scar if hacked: GitHub, Vercel, Supabase, Anthropic Console, Claude.ai, email inbox, password manager, Apple ID. Each gets passkey or hardware-key MFA and a written recovery method.

## 4. Architecture

iPhone/desktop PWA (Next.js 16) → Vercel Route Handlers (server-only data layer) → Supabase (Postgres + RLS, Auth, Storage, pg_cron). The browser never calls the database directly; it calls Scar's own API. Scheduled work (reminders, brief) runs as pg_cron → pg_net → a Vercel route with a per-job secret. That keeps everything in one Node runtime. Backups run from a separate private GitHub repo. The agent loop runs on Vercel, calls Claude, and every tool call goes through one gate.

## 5. Decisions

### 5.1 Frontend, hosting, mobile

| Decision | Pick | Rejected | Why | Watch out for |
|---|---|---|---|---|
| Framework | **Next.js 16.x App Router** | React Router 8, SvelteKit, Vite SPA | React's first recommendation; official PWA + push guide; LTS to 2028 | Monthly security patches; Next 17 drops webpack in early 2027 |
| Language | **TypeScript strict** | JavaScript | The type checker catches the agent's mistakes | — |
| UI | **Tailwind v4 + shadcn/ui**, RTL-ready layout from day 1 | CSS Modules | The agent writes it reliably; Arabic later is cheap only if planned now | Verify shadcn's Tailwind v4 support |
| Hosting | **Vercel Hobby** | Cloudflare (10 ms CPU), Netlify (unverified), own server | Personal use allowed; 300 s functions | Going over limits pauses the account 30 days → rate limits on every endpoint |
| Deploys | **Production deploys only from a GitHub Action after CI is green**; preview deployments off | Vercel auto-deploy | Without branch protection, auto-deploy would ship broken code (#14) | — |
| Mobile | **PWA + Web Push**; Capacitor later | Expo | The only free iPhone push path (iOS 16.4+, Home Screen) | Manual "Add to Home Screen"; native later costs $99/yr |
| Future-proofing | All logic in `/api/*` Route Handlers | Server Actions only | Lets Capacitor reuse the API later | — |
| Tests | **Vitest + Playwright (WebKit)** + a 10-minute real-iPhone checklist at each phase end | Jest, Cypress | Official Next.js guides | Push and install can only be tested on the phone |

### 5.2 Backend and data

| Decision | Pick | Rejected | Why |
|---|---|---|---|
| Platform | **Supabase Free** | Neon, Firebase Spark, PocketBase, Convex | The only free product with Postgres + RLS + Auth + Storage + cron; standard Postgres can move hosts |
| Login | **Password (≥15 chars, from a password manager) + required TOTP; two TOTP factors** (phone app + password manager); sign-ups off | SMS, magic link only, passkeys (still experimental) | NIST/OWASP; a second factor prevents lock-out (#31) |
| Sessions | **`app_sessions` table checked by RLS**: 24 h max, 1 h idle | Checks in app code only | The free plan lacks session controls, and app-code checks don't bind the token (#8) |
| Access rules | RLS on every table + a restrictive `aal2` policy + an index on `user_id`; views `security_invoker`; definer functions `search_path=''` | Secret key in app code | Postgres denies by default |
| AI data role | **A dedicated `llm_reader` database role** that can read only `llm_safe_*` views. Agent, jobs and (later) MCP use least-privilege roles, never `sb_secret_` | A code lint | Permissions can't be bypassed by a missed line of code (#4, #5) |
| Keys | **New keys only** (`sb_publishable_`, `sb_secret_`); CI fails on the old names `anon` / `service_role` | Legacy keys | Legacy keys are deprecated in early 2027 (#25) |
| Search | **Postgres full-text search** (simple config, Arabic + English) | Vectors / pgvector in v1 | Enough for one user; no extra model or vendor (#17) |
| Scheduling | **pg_cron → pg_net → Vercel route**, per-job secret; times stored as `timestamptz`, owner TZ `Asia/Riyadh` | Edge Functions (second runtime), Vercel cron (daily only), Cloudflare | One runtime, 300 s limit, minute precision (#32) |
| Migrations | **Supabase CLI + pgTAP tests**; CI blocks destructive SQL unless labeled; database dump right before every push to prod | Approval by eye | You can't review SQL, so the machine must (#15) |
| Backups | **Nightly encrypted dump (age) from a separate private repo**; key in the password manager + paper; restore test before go-live; alert after 2 failures | One shared repo | CI can't use up the backup minutes; the external connection also keeps Supabase from pausing (#12, #13) |
| Kill switch | **A settings row** (`agent_enabled`) toggled in the app, with env var as backup | Env var only | Env changes need a redeploy (#29) |

### 5.3 AI assistant (Phase 2)

| Decision | Pick | Rejected | Why |
|---|---|---|---|
| Models | **Haiku 5.5** for chat and tools; **Sonnet 5.5** only for grading, planning and lab review (effort low/medium) | Sonnet for all tutoring, Gemini free tier, local only | Keeps tutoring inside budget (#11) |
| Budget | App counter per feature: chat $2, tutor $5, brief $1; Console limit $10; features degrade gracefully, never crash; spend shown on Home | One global cap | A global cap kills every AI feature mid-month (#11) |
| Loop | **Anthropic TypeScript SDK, manual loop**, streaming; max 8 tool steps per turn | Tool Runner, Vercel AI SDK, Agent SDK, LangGraph | Anthropic's docs recommend a manual loop when approvals are needed |
| Tools | **6–8 narrow tools** in one registry (Zod schema, risk level, handler); no generic fetch tool; **no approve tool** | 20+ tools | Haiku reliability (#36); the AI can never approve itself (#20) |
| Approvals | Ask-tier actions land in `pending_actions`; you approve with a tap that shows the exact arguments. **Step-up TOTP only for delete, export, confidential reveal, permission changes and the kill switch**, valid 15 min | TOTP on every approval | Too many codes means you'd switch everything to Auto (#21) |
| Prompt-injection defense | Every row has a `provenance` label. Reading anything untrusted (pasted job post, web summary, memory from a tainted chat) taints the session, and then every write needs approval | Taint only during a live web read | Untrusted text stored in the database is still untrusted later (#19) |
| Input DLP | **A pre-filter on chat and job-post input**: IPs, MACs, FortiOS/IOS config syntax, PSKs, "SMC", site names. A match blocks sending and offers "save as confidential note (no AI)" | Trust the label | Pasting is the biggest leak path (#3) |
| Memory | Messages + dated facts. Low-risk facts (goals, preferences, schedule) **activate automatically** and appear in a weekly digest with one-tap reject; sensitive facts wait for approval and expire after 14 days | Every fact pending | A second inbox gets ignored (#37) |
| Knowledge | Prompting + cached profile + short curated docs as Claude **citation documents** (no vectors). CISA KEV is a SQL table | RAG library, fine-tuning | Claude already knows ATT&CK and OWASP; KEV is structured data (#28) |
| Evals | 10 tasks you write in plain words, made into fixtures; 5 runs each, ≥ 90% pass; graded by code (tool, args, DB state); run locally, never with CI secrets | One run, in CI | Models are nondeterministic (#27) |

### 5.4 Tutor-lite (Phase 3)

| Decision | Pick | Why |
|---|---|---|
| Skill tree | **One exam** (chosen in Phase −1), paraphrased into Scar's own skill graph, version-stamped, linked to the official PDF | Blueprints are copyrighted; exams change (CCNA v2.0 goes live Feb 3 2027) |
| Mastery | **Rolling accuracy on the last N unaided questions** per skill + a lab done with a screenshot proof | Elo can't converge with one learner and LLM-guessed difficulty (#26) |
| Review | **ts-fsrs (FSRS)**, cards from missed questions, each card cites its source | Best published benchmark; cheap |
| Teaching | Hint ladder: nudge → concept → step → answer. "Just tell me" is allowed, logged, counts as a miss, and brings back a review within 24 h | Plain-answer AI lowered exam scores by 17% in a ~1,000-student study |
| Why not just Claude Learning mode? | Scar knows your skill tree, your misses and your schedule, and tests you without help monthly. If a 2-week trial shows no advantage, skip the tutor | Validates before building (#10) |

### 5.5 Security and privacy (v1 checklist)

Threat model: one-page STRIDE on the real data-flow diagram, redone when a tool or data flow is added.

1. RLS on all tables + restrictive `aal2` + the `app_sessions` check; two TOTP factors.
2. The browser calls only Scar's API; `sb_secret_` lives in one server module and the backup job (CI grep enforces this).
3. `llm_reader` role with view-only grants; a pgTAP test proves it can't read raw tables.
4. Input DLP on chat and job-post input, tested with fixtures.
5. Provenance-based taint; the "AI can never approve" invariant tested.
6. Markdown with no remote images; links show the full domain; nonce CSP tested per feature in Playwright.
7. CI test jobs hold **no secrets**; actions pinned by SHA; `npm ci`; Dependabot alerts on; local secret-scan hook.
8. Repo scan blocks private IP ranges, FortiOS syntax and "SMC" in code; fixtures use documentation IP ranges only.
9. Logs and traces store IDs, not text; the service worker never caches API responses.
10. Append-only audit log (no update or delete allowed), plus nightly off-site backup.
11. Every account from the Phase −1 inventory on passkey or hardware MFA.
12. Kill switch row + an incident runbook (rotate keys, revoke sessions, restore).

Privacy: Anthropic doesn't train on API data by default; assume 30-day retention. Saudi PDPL's personal-use exemption likely covers personal notes, but not work notes about other people. The SMC policy decides the rest.

### 5.6 Engineering process

| Decision | Pick | Why |
|---|---|---|
| Branching | Trunk-based; one PR per slice; branches live under a day | One agent, one slice |
| Protection | A Claude Code hook blocks pushes to `main`; production deploys only after green CI. GitHub Pro (~$4/mo, verify) adds real branch protection, optional | GitHub Free has no branch protection on private repos |
| CI | `npm ci` → `tsc` → `eslint` → `vitest` → Supabase local + pgTAP + type-drift → `next build` → Playwright (on ready PRs and `main` only); concurrency cancel | Saves Actions minutes |
| Validation | **Zod 4 (pinned)** at every boundary; tool schemas generated from Zod and snapshot-tested; DB types generated and drift-checked | One source of truth |
| AI-code gates | CLAUDE.md under 200 lines; Stop hook runs checks; tests written first; read-only reviewer subagent before each PR | Gates replace code review |
| Errors | An `errors` table with redaction (no Sentry in v1) | One vendor fewer; no personal data leaves |
| Docs | ADRs in `docs/adr/`; plain-English README for you | Context survives between sessions |

### 5.7 Later phases (decided by usage, in May)

| Feature | Plan when built |
|---|---|
| Market brief | KEV + NVD + RSS + Hacker News; fixed pipeline; summarizer with no tools; results stored as untrusted; by 07:00 Riyadh (Phase 4) |
| Job analyzer | Paste the job post text; never scrape LinkedIn; post marked untrusted (Phase 4) |
| Voice | 1-day spike on your iPhone first, with the free browser speech engine; DLP runs on the transcript before Claude; OpenAI STT only if quality needs it |
| MCP connector | Read-only allowlist of low-value fields (quests, skills, XP); writes go to Ask; secret rotation built into the UI |
| RAG library / Elo / Capacitor / Ollama | Only with evidence that they're needed |

## 6. Data model v1 (17 tables)

profile, settings, xp_events, skills, review_cards, projects, tasks, journal, quests, reminders, conversations, messages, memory_facts, pending_actions, agent_actions, push_subscriptions, job_posts, plus app_sessions. Rank, stats and character are **views** over the XP ledger. Every table has `user_id`, RLS and `aal2`; text tables carry `sensitivity` and `provenance`.

## 7. Timeline

Assumes about 1 hour of your time on weekdays and 3–4 hours on Fri/Sat. Ramadan 2027 ≈ Feb 8 – Mar 9, Eid ≈ Mar 10 (to confirm with Umm al-Qura).

| Phase | Dates | Scope | Done when |
|---|---|---|---|
| −1 Decisions | Dec 21 – 24 | SMC policy request sent; exam chosen; account inventory + MFA | Answers recorded in ADR-0000 |
| 0 Skeleton | Dec 25 – Jan 7 | Repo, lean CI, deploy-after-green, new keys, login with 2 TOTP, `app_sessions`, Home screen, PWA install, **one test push to your iPhone** | CI green; RLS tests pass; push received |
| 1 Core vault + game | Jan 8 – Jan 31 | Projects, tasks, journal, quests, reminders (Riyadh time, Fri–Sat weekend), XP + rank, away mode (freezes streaks, pauses reminders), JSON/CSV export, backups + restore test | Reminder on time; restore works; export opens |
| Usage check | Feb 1 – Feb 14 | You use Scar daily; only bug fixes | ≥ 5 active days/week, then choose the next phases |
| 2 Agent v1 | Feb 15 – Mar 8 (Ramadan, half pace) | Haiku chat, 6–8 tools, gate, DLP, taint, approvals, budgets, kill switch, light memory, local evals | Evals ≥ 90%; injection and DLP tests blocked; spend under budget 2 weeks |
| Eid break | Mar 9 – Mar 14 | Rest | — |
| 3 Tutor-lite | Mar 15 – Apr 11 | One exam tree, questions, Sonnet grading, rolling mastery, FSRS, hint ladder, monthly check | 2 weeks of reviews done; first unaided check recorded |
| 4 Market + jobs | Apr 12 – May 2 | Daily brief, job-post analyzer | Brief 7 days in a row; job post → skills < 30 s |
| 5 Decide | May | MCP, voice, RAG, Capacitor: by usage | One ADR per choice |

## 8. Cost (monthly)

| Item | v1 (Phases 0–1) | With agent + tutor |
|---|---|---|
| Vercel, Supabase, GitHub Free | $0 | $0 |
| Claude API | $0 | ≈ $3–8 (capped per feature, $10 hard limit) |
| Optional GitHub Pro | ($4) | ($4) |
| **Total** | **$0** | **≤ $10** |

## 9. Red-team findings and decisions

All 40 findings, with what the plan does about each. Severity: C = Critical, H = High, M = Medium, L = Low.

| # | Sev | Problem | Decision |
|---|---|---|---|
| 1 | C | SMC data policy was only an open item | Accepted: Phase −1 blocking gate; no employer data until answered |
| 2 | C | MCP gives the Claude apps all three leak ingredients | Accepted: MCP out of v1; later read-only allowlist |
| 3 | C | Typing or pasting confidential text bypasses the gate | Accepted: input DLP; C2 rewritten honestly |
| 4 | H | The code-check gate isn't enforceable | Accepted: `llm_reader` DB role + pgTAP proof |
| 5 | H | MCP and Edge jobs bypass RLS via the secret key | Accepted: least-privilege roles; per-job secrets |
| 6 | H | Only 5 of ~12 critical accounts hardened | Accepted: Phase −1 account inventory |
| 7 | H | CI install scripts run beside account-wide secrets | Accepted: secret-free test jobs; SHA-pinned actions |
| 8 | H | App-level session limits don't bind the token | Accepted: `app_sessions` RLS + browser calls only Scar's API |
| 9 | H | Scope is three products in 16 weeks | Accepted: half the scope; lean v1 by Jan 31 |
| 10 | H | No check that you'll use it | Accepted: 2-week usage check |
| 11 | H | Sonnet tutoring could cost ~$34/month | Accepted: Haiku tutor, Sonnet grading only, per-feature caps |
| 12 | H | Supabase pauses if you're away 7+ days | Accepted: external nightly backup connection + failure alert |
| 13 | H | Backups share CI minutes | Accepted: separate backup repo |
| 14 | H | Vercel deploys red builds | Accepted: deploy only after green CI; previews off |
| 15 | H | Destructive migrations approved by eye | Accepted: CI blocks destructive SQL; dump before each push |
| 16 | M | 8 vendors | Accepted: 4 in v1 |
| 17 | M | Two embedding models; gte-small contradicts C2 | Accepted: no vectors in v1; full-text search |
| 18 | M | Sentry, logs, traces, SW cache were missing from the leak list | Accepted: no Sentry; IDs-only traces; no SW API cache |
| 19 | M | Untrusted data in the DB isn't tracked | Accepted: `provenance` column drives taint |
| 20 | M | Nothing stops the AI approving itself | Accepted: no approve tool; tap-only approvals; tested |
| 21 | M | Step-up on every approval causes fatigue | Accepted: step-up only for high-risk actions, 15-min window |
| 22 | M | Hash chain proves nothing without an anchor | Accepted: cut; append-only + off-site backup |
| 23 | M | No target exam chosen; CCNA v2.0 date | Accepted: choose one exam in Phase −1. **Partly rejected:** "Fortinet NSE" is current naming again since Jul 15 2026 |
| 24 | M | Ramadan overlaps the tutor phase | Accepted: half pace in Ramadan; Eid break; Fri–Sat weekend |
| 25 | M | Agent habit of using legacy Supabase keys | Accepted: CI grep; new keys only |
| 26 | M | Elo on noisy inputs | Accepted: rolling accuracy + FSRS |
| 27 | M | Single-run evals, self-graded | Accepted: 5 runs, ≥90%, your own tasks, run locally |
| 28 | M | Security RAG library doesn't fit a networking-first learner | Accepted: cut; citation docs in prompt; KEV as a table |
| 29 | M | Env-var kill switch needs a redeploy | Accepted: DB settings row |
| 30 | M | The builder agent could leak SMC data into the repo | Accepted: documentation-only IPs; repo scan |
| 31 | M | Phone, backup key and recovery codes are single points of failure | Accepted: 2 TOTP factors; key in password manager + paper; restore runbook |
| 32 | L | Three different schedulers across the research | Accepted: pg_cron → Vercel route; Riyadh TZ |
| 33 | L | pg_net queue holds secrets | Accepted: pgTAP proves no access to schema `net` |
| 34 | L | CSP would break features | Accepted: CSP tested per feature |
| 35 | L | Cache misses on light use | Accepted as-is; Haiku stays cheap |
| 36 | L | Haiku with too many tools | Accepted: 6–8 tools; evals decide |
| 37 | L | Memory inbox gets ignored | Accepted: low-risk facts auto-activate; weekly digest |
| 38 | L | Voice untested on iPhone, adds a vendor | Accepted: deferred; 1-day iPhone spike with free browser speech first |
| 39 | L | Offline, away mode, Arabic, accessibility, export missing | Accepted: away mode, RTL-ready, axe checks, JSON/CSV export in Phase 1 |
| 40 | L | Static MCP secret rotation is manual | Accepted for later: rotation built into the UI |

## 10. Still to verify before building

GitHub Actions minutes for private repos and the GitHub Pro price; shadcn/ui with Tailwind v4; Node 24 on Vercel; whether external connections stop Supabase pausing; Supabase `amr` claim for step-up; Ramadan/Eid dates; Vercel preview protection on Hobby. Several official sites were blocked in this research session; these items stay marked until checked.
