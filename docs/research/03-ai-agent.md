# 03 — AI Agent track (Scar)

Checked 2026-12-20. Every claim carries a source. **[UNVERIFIED]** = not confirmed on an allowed source in this pass.
Two Anthropic first-party domains outside the given list were used because the connector and Agent SDK docs live only there: `claude.com/docs` and `code.claude.com/docs`. They are flagged **(1P-extra)**.

---

## 1. Model provider and routing

Current Claude prices and IDs were verified against the pricing and models pages:

| Model (API ID) | In / Out $ per MTok | Cache read | Batch (−50%) | Notes |
|---|---|---|---|---|
| Haiku 5.5 `claude-haiku-5-5` | $0.10 / $0.50 for prompts ≤100K tokens; **$0.50 / $2.50 above 100K** | $0.01 | $0.05 / $0.25 | Default effort `medium`; 1M context |
| Sonnet 5.5 `claude-sonnet-5-5` | $2 / $10 | $0.10 (0.05×) | $1 / $5 | Default effort `high` |
| Opus 5.5 `claude-opus-5-5` | $4 / $20 | $0.20 (0.05×) | $2 / $10 | Thinking can't be turned off; default effort `medium` |

Sources: https://platform.claude.com/docs/en/about-claude/pricing , https://platform.claude.com/docs/en/about-claude/models/overview

| Option | Pros | Cons | Cost/limits | Source |
|---|---|---|---|---|
| **A. Claude API, routed Haiku→Sonnet→Opus** | One vendor for chat, the agent and MCP. Typed tool use with `strict: true`. Large cache discounts. Anthropic recommends routing simple queries to smaller, cheaper models | No free tier and no free credits; credits start at $5. Newer tokenizer produces ~30% more tokens for the same text | Start tier caps spend at $500/mo; you can set a lower limit yourself | pricing page above; https://platform.claude.com/docs/en/api/rate-limits ; https://www.anthropic.com/engineering/building-effective-agents |
| B. One model only (e.g. Sonnet 5.5 at `low` effort) | One cache namespace; simpler. Anthropic's pricing page suggests trying lower effort before switching models | ~20× Haiku's price per token | $2 / $10 | pricing page ("Cost optimization strategies") |
| C. Google Gemini free tier | Has a free tier | Free-tier data may be used for training; a second SDK and a second tool format | **[UNVERIFIED]**: ai.google.dev is not an allowed source | — |
| D. Local Ollama only | $0 per token; data stays local | Laptop must be on; 8B tool-use quality is much lower; Vercel can't reach it | Electricity only | §7 |

**Pick: A.** Use `claude-haiku-5-5` for chat and simple tool calls at effort `low`/`medium`, and `claude-sonnet-5-5` for tutoring and multi-step planning. Use `claude-opus-5-5` only when the owner explicitly asks for it.
- **Rough cost:** a Haiku turn with ~4K cached system+tools tokens, ~1K new input and ~500 output costs about **$0.0004**. That is under $1 per 1,000 turns (arithmetic from the pricing page).
- **Routing:** pick the model with a code rule (the route or a user toggle). Don't use an LLM router.
- **Risks:**
  - The prompt cache is per model, so switching models mid-chat starts cold.
  - Haiku 5.5 crosses into the 5× price band if a prompt exceeds 100K tokens. Cap the context.
  - There's no API free tier. A $5 prepaid balance is the real floor.

## 2. Agent loop implementation

| Option | Pros | Cons | Cost/limits | Source |
|---|---|---|---|---|
| **A. Anthropic TS SDK, manual loop** (`messages.stream` + your own `while stop_reason=="tool_use"`) | Full control: approval gates, audit logging, conditional execution. No framework layer to debug. Anthropic says to call the API directly first | You write ~100 lines of loop code | SDK is free | https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview ; building-effective-agents |
| B. Anthropic **Tool Runner** (`betaZodTool`, `toolRunner`) | Zod types, automatic loop | Beta. The docs say: "When you need human-in-the-loop approval, custom logging, or conditional execution, use the manual loop instead." | Free | https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-runner |
| C. Vercel AI SDK (`streamText` + `tool()` + Zod) | Best Next.js streaming UI (`@ai-sdk/react`), built-in tool approval parts, provider-agnostic, so Ollama could plug in later | Another abstraction over Anthropic features (cache breakpoints, effort, thinking). Versions move fast (`ai@7.1.15` and `ai@6.0.351` both released Dec 18). The approval API was renamed: `needsApproval` is deprecated in favour of `toolApproval` **[verify on install]** | Free (Apache-2.0) **[license UNVERIFIED]** | https://ai-sdk.dev/docs/ai-sdk-core/tools-and-tool-calling ; https://github.com/vercel/ai/releases |
| D. Claude Agent SDK | Claude Code harness: built-in file/bash tools, permissions, hooks | Runs the Claude Code binary and is built for filesystem/coding agents, so it's a poor fit for short serverless functions. Needs an API key: "Anthropic does not allow third party developers to offer claude.ai login" | Free + tokens | https://code.claude.com/docs/en/agent-sdk/overview (1P-extra) |
| E. LangGraph.js | Durable graphs, checkpointers, `interrupt` for human review. MIT | Heavy for one user. Adds LangChain concepts and a state store | Free | https://github.com/langchain-ai/langgraphjs |
| (F. Managed Agents) | Anthropic hosts the loop | Session runtime billed at $0.08/session-hour on top of tokens; beta; more than this app needs | — | pricing page |

**Pick: A for the server loop, with C's UI optional.**
- **Server:** a Next.js Route Handler runs the manual loop with the Anthropic SDK. Tools come from the registry, converted to `input_schema` with `strict: true`.
- **When a tool is tier Ask:** the loop writes a `pending_actions` row and returns a `tool_result` that says "awaiting owner approval" to Claude. The turn ends there. No serverless function sits waiting for the click.
- **Streaming:** use `client.messages.stream()` and send SSE to the browser.
- **Fallback:** if the owner prefers ready-made chat UI hooks, use C (AI SDK + `@ai-sdk/anthropic`), but keep approvals enforced in your own DB, not only in AI SDK state.
- **Risks:**
  - **Function duration:** Vercel Hobby limits (and Fluid compute defaults) are **[UNVERIFIED]** because vercel.com isn't an allowed source. Keep each request to one model turn plus quick tools.
  - **Tool inputs:** with streaming plus `eager_input_streaming`, inputs can arrive truncated, so validate them with Zod before running (skill reference: tool-use concepts).
  - **Forced tools:** forced `tool_choice` (`any`/`tool`) returns a 400 on Sonnet/Opus 5.5. Use `auto` plus `strict` instead (models overview / migration notes).

## 3. Cost controls

| Lever | Pros | Cons | Cost/limits | Source |
|---|---|---|---|---|
| **Prompt caching** (system + tool registry first, breakpoint after them) | Cache reads cost 0.1× on Haiku, 0.05× on Sonnet/Opus 5.5. A 5-minute write costs 1.25× and pays off after one read. Cached tokens don't count toward input rate limits | Any byte change in tools/system busts it (timestamps, unsorted tool list). Minimum cacheable prompt is 512 tokens on Haiku/Sonnet/Opus 5.5. Max 4 breakpoints | 5m and 1h TTLs | https://platform.claude.com/docs/en/build-with-claude/prompt-caching ; rate-limits page |
| **Batch API** | 50% off. Stacks with caching | Async (not for chat). No fast mode | Fits nightly "weekly review" or skill-gap reports | pricing page (Batch processing) |
| **Console spend limit** | Hard monthly stop. Workspace-level limits too | Hitting your own limit returns 400 `invalid_request_error`; the tier cap returns 429 `enforced_spend_limit_reached` without `retry-after` | Start-tier cap $500; set your own e.g. **$5–10/mo** | https://platform.claude.com/docs/en/api/rate-limits |
| **Effort + `max_tokens` + app-side token budget** | `effort: low` cuts thinking and output on chat routes. Task budgets (beta) let the model pace an agentic loop | Low effort can hurt tutoring quality, so tune each route | Task budget minimum is 20K tokens | models overview (default effort); skill reference |
| App-level daily cap (Supabase counter from `usage`) | Stops runaway loops before the Console limit trips | You build it | Free | — (design) |

**Pick: all of them.**
1. Freeze the system prompt and the tool list, sorted and deterministic, and cache them.
2. Put dynamic context (today's tasks, date) after the breakpoint.
3. Set the Console limit to $10/mo.
4. Cap the loop at N tool iterations per turn and keep a per-day token ceiling in Supabase.
5. Send reports to the Batch API.

Check `usage.cache_read_input_tokens` > 0 in logs.

**Risks:**
- The cache stops working silently (shows up as a cost spike).
- A spend-limit error must show a friendly message in the UI, not crash the app.

## 4. Tool design and human-in-the-loop approval

| Option | Pros | Cons | Source |
|---|---|---|---|
| **A. One typed registry + per-tool Auto/Ask/Off, enforced server-side** (`pending_actions`, audit log, undo) | Matches OWASP LLM06 mitigations: minimize extensions and functionality, **require user approval** for high-impact actions, **complete mediation** (authorize in your backend, not by trusting the LLM), log/monitor/rate-limit. Matches the MCP spec: "there SHOULD always be a human in the loop with the ability to deny tool invocations" | More code (approval queue UI) | https://genai.owasp.org/llmrisk/llm062025-excessive-agency/ ; https://modelcontextprotocol.io/specification/2025-11-25/server/tools |
| B. Rely on the client's prompts only (Claude app "Always allow"/"Blocked", AI SDK approval) | Little code | The client can be misconfigured. MCP annotations "MUST [be considered] untrusted"; Claude may skip confirmation depending on user settings | tools spec; https://claude.com/docs/connectors/building/review-criteria.md (1P-extra) |
| C. MCP elicitation (form) for confirmations inside the tool call | Native confirm dialog in Claude apps (accept/decline/cancel) | Needs spec 2026-07-28 support. Form mode **MUST NOT** request secrets. Client support varies | https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation ; https://claude.com/docs/connectors/building.md (1P-extra) |

**Pick: A as the source of truth, plus annotations and, later, C as a UX layer.**
- **Tool shape:**
  - Narrow, namespaced tools such as `task_create`, `reminder_create`, `progress_log`. No catch-all `api_request`.
  - Read and write tools kept separate.
  - Every MCP tool gets a `title` plus `readOnlyHint` or `destructiveHint`.
  - Errors are actionable; results are paginated or truncated.
  - Sources: https://www.anthropic.com/engineering/writing-tools-for-agents ; review-criteria (1P-extra).
- **Model input checks:**
  - `strict: true` on tools.
  - Zod validation on every call, even with `strict`.
  - Treat tool results and user-pasted text as untrusted data (prompt injection).
- **One gate for both paths:** the same gate code runs for in-app chat and for MCP calls. Ask-tier tools return "queued #id; approve in Scar", and the owner approves in the app.
- **Undo:** store the inverse operation in the audit row.
- **Risks:**
  - **Approval fatigue:** keep the defaults: reads Auto, creates Ask→Auto after trust, deletes Ask, external sends Off.
  - Parallel tool calls must all get a `tool_result` in one user message, or the loop breaks (skill reference).

## 5. Remote MCP server as a Claude custom connector

| Option | Pros | Cons | Cost/limits | Source |
|---|---|---|---|---|
| **A. Streamable HTTP on a Vercel route** (`app/api/mcp/route.ts` via `mcp-handler` 2.x or the official TS SDK) | Spec-standard remote transport (replaces HTTP+SSE). `mcp-handler` serves the 2026-07-28 spec with a stateless fallback for 2025 clients, needs no Redis, and ships `withMcpAuth` + RFC 9728 metadata helpers | Calls come from Anthropic's cloud, so the endpoint must be public on port 443. Tool call timeout is 240 s and results ~150K chars max on claude.ai/Desktop | Runs on existing Vercel/Supabase free tiers | https://modelcontextprotocol.io/specification/2025-11-25/basic/transports ; https://github.com/vercel/mcp-handler ; https://claude.com/docs/connectors/building.md (1P-extra) |
| B. Legacy HTTP+SSE | Older clients | Deprecated. Removed from `mcp-handler` 2.x | — | same |
| C. Local stdio / MCPB desktop extension | No public endpoint | Desktop only, not mobile or web. The laptop must run it | Free | https://claude.com/docs/connectors/custom (1P-extra) |

**Auth:**

| Option | Pros | Cons | Source |
|---|---|---|---|
| **A1. Static bearer secret in a custom request header** | Simplest for one user. Supported on Free/Pro/Max/Ultra. Claude stores it securely. Up to 4 headers | Shared secret with no per-user identity. Rotating it means removing and re-adding the connector | https://claude.com/docs/connectors/custom (1P-extra) |
| A2. OAuth 2.1 (spec-conformant) | Per-user tokens with refresh; what the MCP spec defines | Must implement RFC 9728 Protected Resource Metadata, PKCE S256, RFC 8707 `resource`, audience validation, no token passthrough. Claude callback is `https://claude.ai/api/mcp/auth_callback`. CIMD is recommended; DCR also works | https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization ; https://claude.com/docs/connectors/building.md (1P-extra) |

**Is it allowed?** Yes.
- Custom connectors are a feature of claude.ai plans, including Free, which is limited to **one** custom connector.
- The owner uses them inside the Claude apps under their own subscription.
- The prohibited pattern is a third-party app using claude.ai login or subscription limits for its own model calls. Scar's in-app assistant must use an API key.
- Sources: https://claude.com/docs/connectors/custom ; https://code.claude.com/docs/en/agent-sdk/overview (both 1P-extra).

**Pick:**
- Streamable HTTP via `mcp-handler` on `/api/mcp`.
- **Start with A1:** a 32+ byte random header secret, validated in constant time, plus an Origin check and rate limits per the transports spec.
- **Move to A2 (OAuth)** if more clients or users ever appear.
- Same registry and gate as §4.

**Risks:**
- A leaked URL plus secret means full agent access. Mitigate with Ask-tier gates server-side, the audit log and rotation.
- Use of the 2026-07-28 spec features (elicitation) depends on the client. Claude doesn't support sampling or resource subscriptions (building.md).
- There are open user reports of claude.ai OAuth callback bugs **[community reports, unverified]** (github.com/anthropics/claude-ai-mcp issues).

## 6. Fine-tuning vs RAG vs prompting ("strong tech background")

| Option | Pros | Cons | Cost/limits | Source |
|---|---|---|---|---|
| **A. Prompting + curated context (system prompt + owner profile/skills in DB, cached)** | Current models already have broad tech knowledge (knowledge cutoff Jun 2026). Anthropic: below ~200K tokens, "skip RAG" and put the whole knowledge base in the prompt; caching cuts cost up to 90% and latency >2× | Context grows; keep it curated | Cache reads $0.01–0.10/MTok | https://www.anthropic.com/news/contextual-retrieval ; models overview |
| B. RAG (pgvector in Supabase, contextual retrieval) | Scales past 200K tokens. Contextual embeddings + BM25 + rerank cut retrieval failures by 67% (5.7%→1.9%) | Needs an embeddings provider (Anthropic has no embeddings endpoint **[UNVERIFIED this pass]**) and more moving parts | ~$1.02/M doc tokens one-time to contextualize | contextual-retrieval |
| C. Fine-tuning | — | Not offered on the Claude API. Only Claude 3 Haiku on Amazon Bedrock was documented (GA Nov 2024), and it needs Provisioned Throughput. No current-model fine-tuning found **[UNVERIFIED]** | Expensive (AWS) | https://www.anthropic.com/news/fine-tune-claude-3-haiku ; https://platform.claude.com/cookbook/finetuning-finetuning-on-bedrock |

**Pick: A now, B only if the owner's notes outgrow ~200K tokens. No fine-tuning.**
- Anthropic's prompt-engineering guide puts success criteria and evals before prompt tuning (https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview).
- Optionally enable the server-side web search tool for current tech facts ($10 per 1K searches; pricing page).
- **Risk:** the model's knowledge ages after Jun 2026. Add web search or fetch if needed (web fetch has no extra fee).

## 7. Local model option (Ollama, 6–8 GB VRAM)

| Option | Pros | Cons | Fit for 6–8 GB | Source |
|---|---|---|---|---|
| **Qwen3-8B (Q4)** | Dense 8B, 128K native context. The report says Qwen3-8B-Base beats the larger Qwen2.5-14B-Base. Has a thinking mode | Weaker than Claude at tool use and reasoning; Chinese-origin licensing review is up to the owner | Q4 weights ≈ 5 GB (estimate: 8B × ~4.5 bits). Fits 8 GB; tight on 6 GB with context | https://arxiv.org/abs/2505.09388 |
| Llama 3.1 8B Instruct | Widely supported; tool calling | Older; the Qwen3 report shows it behind Qwen3-8B | Same as above | Qwen3 report comparison |
| Qwen3-4B | Fits 6 GB comfortably, with room for more context | Lower quality | ≈ 2.5–3 GB (estimate) | arXiv 2505.09388 |

Ollama facts:
- Default context is 4096 tokens; raise it with `num_ctx` or `OLLAMA_CONTEXT_LENGTH`.
- `ollama ps` shows whether the model runs 100% on GPU or is split with CPU.
- The KV cache can be quantized (`q8_0` ≈ half the memory) when Flash Attention is enabled.
- Models unload after 5 minutes by default.
- Source: https://github.com/ollama/ollama/blob/main/docs/faq.mdx . ollama.com/library was blocked in this session, so exact tags and sizes are **[UNVERIFIED]**.

**Pick:** optional. Use Qwen3-8B Q4 on 8 GB cards and Qwen3-4B on 6 GB cards, through Ollama on localhost, only for "confidential" notes such as summarizing or drafting.
- Don't give it write tools or Auto actions.
- It can't serve the Vercel app (it isn't reachable) unless the owner runs a tunnel, which is not recommended.

**Risks:**
- Context silently truncated at the 4K default.
- Partial CPU offload makes it slow.
- Worse instruction following, so keep it to read-only tasks.

---

## Overall pick

| Decision | Choice |
|---|---|
| Model | Haiku 5.5 default (effort low/medium), Sonnet 5.5 for tutoring, Opus 5.5 on demand |
| Loop | Anthropic TS SDK manual loop + streaming SSE (AI SDK UI optional) |
| Cost | Cache tools/system, Batch for reports, $10 Console limit, app daily cap |
| Tools/HITL | Typed registry, Auto/Ask/Off enforced in DB, audit + undo, MCP annotations |
| MCP | Streamable HTTP on Vercel (`mcp-handler`), header secret first, OAuth later |
| Knowledge | Prompt + cached curated context; RAG later; no fine-tune |
| Local | Optional Ollama Qwen3-8B/4B, read-only |

## Top risks
1. Excessive agency through prompt injection (pasted job posts, web pages) triggers writes. Fix: server-side Ask gates and complete mediation (OWASP LLM06).
2. Leaked MCP header secret. Fix: rotate it, rate-limit, keep destructive tools on Ask.
3. Cost surprises from a broken cache, Haiku's >100K price band, or runaway loops. Fix: Console limit, iteration cap, usage logging.
4. Vercel Hobby function duration and streaming limits **[UNVERIFIED]**. Keep turns short.
5. SDK/spec churn (AI SDK majors, MCP 2026-07-28 vs 2025-11-25). Pin versions.

## Sources (distinct)
platform.claude.com: pricing, models/overview, prompt-caching, api/rate-limits, tool-use/overview, tool-use/tool-runner, prompt-engineering/overview, cookbook/finetuning-on-bedrock · www.anthropic.com: building-effective-agents, writing-tools-for-agents, contextual-retrieval, fine-tune-claude-3-haiku · modelcontextprotocol.io: 2025-11-25 tools, transports, authorization; versioning; 2026-07-28 elicitation · genai.owasp.org LLM06:2025 · ai-sdk.dev tools-and-tool-calling, nextjs-app-router · github.com: vercel/ai releases, vercel/mcp-handler, langchain-ai/langgraphjs, ollama/ollama (+faq) · arxiv.org 2505.09388 · (1P-extra) claude.com/docs/connectors/{building, custom, review-criteria}, code.claude.com/docs/en/agent-sdk/overview.
