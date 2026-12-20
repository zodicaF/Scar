# 07 — Engineering process for Scar

Checked 2026-12-20. **Method note:** WebFetch could not reach docs.github.com (DNS blocked in this session), so I opened no pages directly. Every claim below comes from WebSearch results limited to the official domain cited. Each URL points to the page the search result quoted. "UNVERIFIED" marks claims I could not confirm from an allowed source.

Context: one owner who does not program, one AI agent writing every line, and a budget of zero. The main risk is not merge conflicts. It is unreviewed AI changes reaching production. Each choice below is judged on how well it gates that.

---

## 1. Repo + branching

| Option | Pros | Cons | Cost/limits | Source |
|---|---|---|---|---|
| **Trunk-based + short-lived PR branches** | Branches last "a couple of days" at most and have one owner, and merges go only into trunk. This matches one agent working one slice at a time. | Agents and worktrees make it easy to leave 4–5 branches open, which then become long-lived. | Free | https://trunkbaseddevelopment.com/short-lived-feature-branches/ , https://martinfowler.com/articles/branching-patterns.html |
| Commit straight to trunk | Simplest | Nothing to hang a review or CI on before merge | Free | https://trunkbaseddevelopment.com/committing-straight-to-the-trunk/ |
| GitFlow (develop/release branches) | Explicit release staging | Long-lived branches, which trunk-based development calls an anti-pattern. Too heavy for a single user. | Free | https://trunkbaseddevelopment.com/alternative-branching-models/ |

**GitHub Free limitation (important):** protected branches and rulesets work only in *public* repos on GitHub Free. Private repos need Pro, Team or Enterprise. Push rulesets need Team or Enterprise Cloud. Sources: https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches , https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets . So private zodicaF/scar on Free **cannot enforce "require PR + green checks" on `main`**. The Pro price is UNVERIFIED (I did not fetch the pricing page).

**Pick:** trunk-based development. Every change goes through a PR from a branch that lives under a day, with squash merge. Since server-side protection is not available, enforce the rules in three places: (a) a Claude Code hook that blocks `git push` to `main` (hooks are deterministic, CLAUDE.md is only advisory, see §5); (b) CI that runs on every PR; (c) Vercel deploys production from `main` only. Revisit GitHub Pro if the budget allows, because it is the only way to get real enforcement.
**Risks:** the agent or owner can still push to `main` from another client. The hook only covers Claude Code sessions.

## 2. CI

| Option | Pros | Cons | Cost/limits | Source |
|---|---|---|---|---|
| **GitHub Actions (hosted runners)** | Native to the repo. Official Supabase CLI and Playwright CI recipes exist. | Minutes on private repos are metered | GitHub Free: older docs say **2,000 min/month** for private repos. Current billing docs show the allowance as **$12/month** of compute instead. Hosted runner prices were cut by up to 39% from 2026-01-01. Public repos and self-hosted runners are free. Exact current minutes are UNVERIFIED. | https://docs.github.com/en/billing/reference/product-usage-included , https://docs.github.com/en/billing/concepts/product-billing/github-actions , https://github.blog/jp/2025-12-18-simpler-pricing-and-a-better-experience-for-github-actions/ |
| Vercel build only (no separate CI) | Zero setup. Every push gets a preview URL. | No tests, no DB checks. `next build` no longer lints in Next 16. | Hobby: 100 deployments/day | https://vercel.com/docs/limits , https://nextjs.org/docs/app/guides/upgrading/version-16 |
| Local-only checks via Claude hooks | Free, instant | Can be skipped. Leaves no record. | Free | https://code.claude.com/docs/en/hooks-guide |

**Lint:** Next 16 **removed `next lint`**. You now run ESLint (flat config, `eslint-config-next`, ESLint 9/10) or Biome directly (https://nextjs.org/docs/app/guides/upgrading/version-16 , https://nextjs.org/docs/app/api-reference/config/eslint). Biome is faster, but its rules sometimes differ from ESLint's and it cannot run ESLint plugins (https://biomejs.dev/introduction/comparison-with-other-tools/). **Pick ESLint flat config** because it covers the Next-specific rules (`core-web-vitals`) and react-hooks rules. Prettier or Biome can handle formatting only. That split is my choice, not sourced.

**Pipeline (one workflow, PR + push to main), in this order:**
1. `npm ci`, then `tsc --noEmit`, then `eslint .`, then `vitest run`. Vitest cannot unit-test async Server Components, so cover those with E2E (https://nextjs.org/docs/app/guides/testing/vitest).
2. `supabase db start`, then `supabase db lint --fail-on warning`, then `supabase test db` (pgTAP). Then regenerate types and fail if they differ from the committed file (https://supabase.com/docs/guides/deployment/ci/generating-types , https://supabase.com/docs/reference/cli/supabase-gen). CLI v3 renamed `--linked`/`--local` to `--remote` and changed `db push`, so pin the CLI version (https://supabase.com/docs/guides/local-development/cli/migrating-to-v3).
3. `next build`.
4. Playwright: `npx playwright install --with-deps`, `webServer` with `reuseExistingServer: !process.env.CI`, `workers: 1` on CI. Don't cache browsers (https://playwright.dev/docs/ci). Shard only if it gets slow (https://playwright.dev/docs/test-sharding).
5. Vercel's Git integration builds a preview per PR in parallel.

Cancel superseded runs (concurrency group) and run Playwright only when the PR is ready, to save minutes. This is my recommendation, not sourced.
**Risks:** the Supabase Docker stack plus Playwright browser install is the most expensive job. Watch minutes in the first month. Hobby's 100/day deployment cap counts previews (per a community reply, unofficial).

## 3. Environments

| Option | Pros | Cons | Cost/limits | Source |
|---|---|---|---|---|
| **Local Supabase CLI stack (Docker)** | Full stack per branch. `db reset` replays migrations and seed. Same stack used in CI. | Needs Docker. Dev-only: no TLS, no rate limiting, default credentials. | Free | https://supabase.com/docs/guides/local-development/cli-workflows , https://supabase.com/docs/guides/deployment/managing-environments |
| Second free Supabase project as staging | Real hosted parity (Auth, Storage, cron) | Uses the **2nd of 2** free active projects. Free projects **pause after ~1 week inactivity**. Needs a fresh project, not one cloned from prod. | Free, 2-project cap | https://supabase.com/kb/faqs/platform/free-project-pausing , https://supabase.com/docs/guides/deployment/managing-environments |
| Supabase Branching | Per-PR DB | **Not included on Free.** Pro+ only, $0.01344/h per Micro branch, not covered by spend cap or compute credits. | Paid | https://supabase.com/docs/guides/platform/manage-your-usage/branching , https://supabase.com/pricing |

**Pick:** local CLI stack for development and CI, plus a single production project. Add a free staging project only if a feature needs hosted-only behaviour (for example, testing pg_cron and Edge Functions end to end). Deploy migrations from CI with `supabase db push --yes --remote`, behind an approval step (https://supabase.com/docs/guides/deployment/maturity-model). The prod project must keep traffic, because free projects pause.
**Secrets:** Vercel Production and Preview variables default to *Secret* (write-only). Preview variables can be scoped to a Git branch (https://vercel.com/docs/cli/env , https://vercel.com/docs/environment-variables/managing-environment-variables). Preview deploys must **not** carry the prod `service_role` or Anthropic keys. Give previews no DB secrets at all, or a staging project's keys. GitHub Actions secrets hold `SUPABASE_ACCESS_TOKEN`, the DB password and the project ref, per the Supabase guide.
**Risks:** preview URLs on a single-user app could expose a prod-connected app. Turn on Vercel deployment protection for previews (I did not check what Hobby offers here: UNVERIFIED).

## 4. Validation + types

| Option | Pros | Cons | Cost | Source |
|---|---|---|---|---|
| **Zod 4** | One schema gives runtime validation, the TS type, and the tool `input_schema` via first-party `z.toJSONSchema()` (default Draft 2020-12; `io:"input"`; throws on unrepresentable types unless `unrepresentable:"any"`) | Minor 4.x releases changed JSON Schema output (4.5: code-point lengths; 4.6: chained numeric checks, email pattern), so pin the version | Free | https://zod.dev/json-schema , https://zod.dev/blog/zod-4-6 , https://zod.dev/blog/zod-4-5 |
| Hand-written JSON Schema + TS types | No dependency | Two sources of truth, which drift | Free | — |
| **`supabase gen types`** (DB types) | Typed supabase-js client. CI diff check catches stale types. | Flag names differ between CLI v2 and v3 | Free | https://supabase.com/docs/guides/api/rest/generating-types , https://supabase.com/docs/guides/deployment/ci/generating-types |

**Pick:** Zod 4 at every trust boundary (route handlers, server actions, MCP and agent tool inputs, LLM structured outputs). Build the tool registry so `name → {zodSchema, handler}` and derive `input_schema` with `z.toJSONSchema`. Commit generated DB types and have CI check them. Use snapshot tests on the emitted JSON Schemas so a Zod upgrade cannot silently change tool contracts. That last part is my recommendation.
**Risks:** JSON Schema features the Claude tool API does not accept. Check the emitted schemas against the API (claude-api reference, outside this file's scope).

## 5. Quality gates for AI-written code

| Option | Pros | Cons | Cost | Source |
|---|---|---|---|---|
| **CLAUDE.md (short, specific)** | Gives the agent the commands and conventions the repo can't show. Keep it under 200 lines, with checkable rules ("Run npm test before committing"). | Advisory only. Claude can decide a rule doesn't apply. | Free | https://code.claude.com/docs/en/best-practices , https://code.claude.com/docs/en/claude-md |
| **Hooks** | Deterministic shell commands at lifecycle events. A Stop hook that exits 2 sends Claude back to work until checks pass. | Shell scripts to maintain | Free | https://code.claude.com/docs/en/hooks-guide , https://code.claude.com/docs/en/hooks |
| **Test-first** | Write tests from input/output pairs, confirm they fail, then implement. Use independent subagents to check for overfitting. | Slower per slice | Tokens | https://www.anthropic.com/engineering/claude-code-best-practices |
| **Read-only reviewer subagent** | Fresh context, tools limited to Read/Grep/Glob, which Claude Code enforces | Extra tokens | Tokens | https://code.claude.com/docs/en/sub-agents , https://code.claude.com/docs/en/best-practices |
| Claude Code GitHub Action / managed Code Review | PR review comments in GitHub | Managed Code Review needs a Team/Enterprise plan. The self-managed `claude-code-action@v1` needs an `ANTHROPIC_API_KEY` (paid usage). | Paid / API tokens | https://code.claude.com/docs/en/code-review , https://code.claude.com/docs/en/github-actions |
| **LLM-feature evals** | A task is inputs plus success criteria, with multiple trials and mixed graders. Code-based grading is preferred where possible, LLM rubric where not. | API tokens per run | Tokens | https://www.anthropic.com/research/demystifying-evals-for-ai-agents , https://platform.claude.com/cookbook/misc-building-evals |

**Pick:** all the free ones. A CLAUDE.md under 200 lines holding the commands, the "never push to main" rule and the definition of done. A Stop hook running typecheck, lint and unit tests, plus a PreToolUse hook that blocks `git push origin main` and edits to `.env*`. Test-first per slice, and pgTAP tests for every RLS policy. A local `/code-review` or read-only reviewer subagent before each PR. For the agent: an `evals/` folder with golden tasks per tool (code-graded on which tool was called, its arguments and the DB state; LLM-graded for answer quality). Run evals manually or nightly, not per PR, to save tokens.
**Risks:** the owner cannot judge the code. The gates are the review. A green CI built on weak tests is the main failure mode, so require tests to fail first, and review the tests themselves.

## 6. Observability (free)

| Option | Pros | Cons | Cost/limits | Source |
|---|---|---|---|---|
| Vercel runtime logs | Built in | **Hobby keeps 1 hour.** Traces are kept 3 days on Hobby. Observability Plus is not on Hobby. | Free | https://vercel.com/docs/logs/runtime , https://vercel.com/docs/plans/hobby , https://vercel.com/changelog/vercel-tracing-is-now-generally-available |
| Supabase logs | Built in (API, Postgres, Auth) | **Free: 1 day.** Auth audit 24 h. Drops to 1 h if you exceed the query allowance. | Free | https://supabase.com/docs/guides/observability/logs |
| **Sentry Developer** | Errors with stack traces and source maps | 1 user (UNVERIFIED), **5,000 errors/month, 30-day retention** | Free | https://sentry.io/product/error-monitoring/ , https://docs.sentry.io/security-legal-pii/security/data-retention-periods/ |
| Langfuse Cloud Hobby | Purpose-built LLM traces, scores, evals | **50k units/month, 30-day data access, 2 users.** Third party holds the prompts. | Free | https://langfuse.com/pricing |
| Langfuse self-host | No usage fee on any tier | Needs your own infrastructure. Not free to host on this stack. | Infra cost | https://langfuse.com/pricing , https://langfuse.com/resources/engineering/clarifications |
| **Own `agent_runs` / `tool_calls` tables in Postgres** | Data stays in the private DB with RLS. Queryable, no retention cliff. | You build the UI. Uses the 500 MB DB quota (quota itself UNVERIFIED here). | Free | (design choice) |

**Pick:** Sentry Developer for errors, plus your own Postgres tables for LLM traces (model, tokens, latency, tool name and arguments, result, error, with a TTL job in pg_cron). Optionally use Langfuse Cloud Hobby later for eval dashboards. With 1-hour and 1-day platform log windows, anything worth keeping has to go to Sentry or Postgres.
**Risks:** logging personal content into traces. Redact, or store references instead of raw text.

## 7. Dependencies + supply chain

| Option | Pros | Cons | Cost | Source |
|---|---|---|---|---|
| **Dependabot alerts + security updates** | Dependency graph and Dependabot alerts are included on all plans. Security-update PRs are free once alerts are on. | Alerts are **off by default**, so enable them | Free | https://docs.github.com/en/get-started/learning-about-github/about-github-advanced-security , https://docs.github.com/code-security/dependabot/dependabot-alerts/about-dependabot-alerts |
| Dependabot version updates | Scheduled upgrade PRs via `dependabot.yml`, can be grouped | Creates PR noise | Free | https://docs.github.com/en/code-security/concepts/supply-chain-security/dependabot-version-updates |
| Renovate | Finer grouping and automerge | Not on the allowed source list, all details UNVERIFIED | Free (UNVERIFIED) | — |
| GitHub secret scanning / push protection | Blocks committed keys | **Private repos need GitHub Secret Protection, sold only to Team/Enterprise.** Personal push protection covers public repos only. | Not available | https://docs.github.com/en/code-security/concepts/secret-security/push-protection , https://docs.github.com/en/code-security/secret-scanning/push-protection-for-users |
| npm provenance | `npm audit signatures` verifies registry signatures and provenance of installed deps | Provenance proves where a package was built, not that it is safe. Only relevant to consuming, since Scar publishes no packages. | Free | https://docs.npmjs.com/viewing-package-provenance/ , https://docs.npmjs.com/generating-provenance-statements/ |

**Pick:** commit `package-lock.json` and use `npm ci` everywhere. Turn on Dependabot alerts and security updates, and run version updates weekly with grouping. Add `npm audit signatures` in CI. Because GitHub secret scanning is not available, add a local pre-commit secret scanner through a Claude PreToolUse hook (tool choice not verified from allowed sources), keep secrets only in Vercel, GitHub and Supabase, and gitignore `.env*`.
**Risks:** a leaked key goes undetected on GitHub's side. Rotate on any doubt.

## 8. Release / timeline method + docs

| Option | Pros | Cons | Source |
|---|---|---|---|
| **Walking skeleton, then vertical slices** | First iteration runs the whole journey end to end with stubs. Each slice is shippable and shows real progress. | Mapping requirements onto slices takes work | https://martinfowler.com/articles/programs-in-product-mode.html , https://martinfowler.com/articles/patterns-legacy-displacement/feature-parity.html |
| Layer-by-layer (DB, then API, then UI) | Feels orderly | No value and no visible progress until a feature reaches the top | https://martinfowler.com/articles/patterns-legacy-displacement/feature-parity.html |
| **ADRs (Nygard: title, status, context, decision, consequences)** | Short. Accepted records are never edited, only superseded, which suits handing context between agent sessions. | Needs discipline | https://adr.github.io/adr-templates/ , https://martinfowler.com/bliki/ArchitectureDecisionRecord.html |

**Pick:**
- **Phase 0 (skeleton):** login with TOTP, then one RLS table, then one agent tool call, then the result on screen. Deployed to Vercel prod, with the CI pipeline green.
- **Phases 1..n:** one user-visible capability each (for example, notes CRUD + search, embeddings/pgvector, cron jobs, the MCP server). Each slice carries its own migration, pgTAP tests, Zod schemas, unit and E2E tests, and evals if it touches the LLM.
- **Timeline method:** list the slices, size each S, M or L, and run the skeleton first as the calibration. Then forecast the rest from the measured time per slice (throughput) instead of up-front guesses, and re-forecast after each slice. No source gave numeric estimation guidance, so this method is my recommendation.
- **Docs:** ADRs in `docs/adr/NNNN-title.md` (Nygard/MADR). CLAUDE.md links to them. The README is written for the owner: what each phase delivered and how to run it.
**Risks:** scope creep within a slice, and agent context loss between sessions. ADRs and a per-slice checklist in the PR body help with both.
