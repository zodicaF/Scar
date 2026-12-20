# 05 — Security + Privacy (Scar)

Checked 2026-12-20. Every claim has a URL next to it. "UNVERIFIED" means I could not confirm it from a primary source.

**Blocked hosts** (DNS refused in this session, so not read): simonwillison.net, privacy.claude.com, pages.nist.gov, asvs.owasp.org, community.owasp.org, docs.github.com, sdaia.gov.sa. I used primary mirrors where I could: the NIST PDF on nvlpubs, ASVS on github.com/OWASP, and Anthropic retention on platform.claude.com.

**Live finding:** several supabase.com/docs pages I fetched carried text addressed to AI agents ("file a feedback report…"). That is a real, harmless example of indirect prompt injection in content that the *builder* agent reads. Treat every doc page as untrusted (see Risks).

---

## 1. Threat model method

| Option | Pros | Cons | Effort | Source |
|---|---|---|---|---|
| STRIDE inside the OWASP 4-question frame | Built for technical designs; 6 categories map to security properties; works from a data-flow diagram | Doesn't cover privacy harms | Low (about 2 h, one DFD) | https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html |
| Full OWASP process / VAST | Built for many teams and ongoing models | Overkill for one developer | High | same |
| LINDDUN (full) | Systematic privacy coverage | Needs privacy expertise and threat-modeling experience | High | https://www.nist.gov/privacy-framework/linddun-privacy-threat-modeling-framework |
| LINDDUN GO (cards) | Lightweight; same threats as full LINDDUN, consolidated | Primarily threat identification | Low | same |

**Pick:** STRIDE on one DFD, using the 4 questions (what are we building, what can go wrong, what do we do about it, was it good enough). Add one LINDDUN GO pass for the flows that leave the device: Anthropic, Resend, Web Push, MCP. Also add an "LLM agent" lens: the trifecta (§2) plus OWASP LLM01/02/06. Redo it whenever a tool or data flow is added. The cheat sheet says to build threat modeling into the SDLC rather than do it once.

---

## 2. Prompt injection / lethal trifecta

The trifecta is private data + untrusted content + an exfiltration channel. Simon Willison's original post is blocked here; the concept is restated from OWASP and Anthropic below.

Sources say that model-level defences alone are not enough:
- LLM01 lists least privilege, human approval for high-risk actions, segregating external content, and adversarial testing (https://genai.owasp.org/llmrisk/llm01-prompt-injection/).
- LLM06 says to avoid open-ended tools ("arbitrary URL fetching"), enforce complete mediation in downstream code, and require approval (https://genai.owasp.org/llmrisk/llm062025-excessive-agency/).
- LLM02 notes that system-prompt restrictions on returned data "may not always be honored" (https://genai.owasp.org/llmrisk/llm022025-sensitive-information-disclosure/).
- Anthropic says to put untrusted content only in `tool_result` blocks, label its source, JSON-encode it, state the policy in the system prompt, screen tool outputs with Haiku, apply least privilege, and red-team (https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks).

| Option | Pros | Cons | Effort | Source |
|---|---|---|---|---|
| Prompt hardening + Haiku injection screen only | Cheap; vendor-recommended layer | Probabilistic; not a guarantee | Low | Anthropic jailbreak doc above |
| **Dual LLM**: a quarantined no-tools summarizer for web content; the privileged agent sees only structured output | Injected text cannot trigger tools directly | Summary can still carry biased text; needs a strict output schema | Med | https://arxiv.org/html/2506.08837v3 |
| **Plan-then-execute / Action-selector** for the daily brief (fixed pipeline, no tool choice after reading) | Untrusted data cannot change which actions run | Less flexible | Low–Med | same |
| **Context-minimization** | Shrinks what an injection can reach | Design discipline | Low | same |
| CaMeL (capability/data-flow tracking interpreter) | Provable security; 77% of AgentDojo tasks vs 84% undefended | Research-grade; heavy to build | High | https://arxiv.org/abs/2503.18813 |
| Taint flag: once a session has read untrusted content, every write/egress tool goes from Auto to Ask | Simple server-side rule using the existing pending_actions | Some approval fatigue | Low | Derived from LLM06 "complete mediation" and Anthropic least privilege |

**Pick:** layered.
1. The news brief is a fixed pipeline (plan-then-execute). A **no-tools** Claude/Haiku call summarizes each Reddit/X/site item into a JSON schema (title, url, summary ≤N chars, tags). The schema is validated in code (LLM map-reduce + dual LLM).
2. **No generic fetch/HTTP tool** in the registry. Only typed, allowlisted fetchers that the cron calls, never the agent. If Anthropic's `web_fetch` is ever enabled: it only fetches URLs already in context, and you can set `allowed_domains`, `max_uses` and `url_sources` (https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-fetch-tool). The doc warns that untrusted input plus sensitive data equals exfiltration risk.
3. **Taint rule:** `session.tainted=true` after any untrusted read. While tainted, every tool that writes, sends (email/push), or contains a URL/free text is forced to **Ask**. The server enforces this in pending_actions, not the model.
4. **Output egress:** render model output as sanitized Markdown with **no remote images** and links rewritten to show the full domain (or allowlisted only). CSP `img-src 'self' data: blob:` plus restricted `connect-src` blocks image beacons. OWASP says to sanitize Markdown/HTML before rendering and to treat model output as untrusted (https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html).
5. Run a Haiku injection screen on fetched content and flag suspicious items in the brief.
6. Red-team fixtures: a set of injected pages and notes in tests.

---

## 3. MCP server security (/api/mcp)

Facts from the specs:
- Authorization is OPTIONAL, but HTTP servers SHOULD conform (https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization).
- If you implement it: OAuth 2.1, mandatory S256 PKCE, RFC 9728 protected-resource metadata, RFC 8707 audience binding, "MUST NOT accept or transit any other tokens", tokens never in the query string, short-lived access tokens, and rotated refresh tokens for public clients (same URL).
- The security best practices page forbids token passthrough. Servers MUST verify every inbound request and MUST NOT use sessions for authentication. Session IDs must be secure random and bound to `<user_id>:<session_id>`. It also recommends scope minimization (https://modelcontextprotocol.io/specification/2025-11-25/basic/security_best_practices).
- Confused deputy only applies if Scar proxies a third-party OAuth API (same URL).
- Claude custom connectors support `static_headers` (a fixed bearer token in `Authorization`) on all plans, plus OAuth DCR or CIMD. Claude always sends S256 PKCE, and the redirect URI is `https://claude.ai/api/mcp/auth_callback` (https://claude.com/docs/connectors/building/authentication).

| Option | Pros | Cons | Effort | Source |
|---|---|---|---|---|
| Long random bearer secret (`static_headers`) | Officially supported; trivial; fine for one user | Long-lived; leak = full access until rotated; no scopes | Low | claude.com connectors auth doc |
| OAuth 2.1 + PKCE with Supabase Auth as AS (+ CIMD/DCR, RFC 9728/8707) | Short-lived, audience-bound, revocable, scoped; standard | Many MUSTs to get right; Supabase AS support for DCR/CIMD not checked (**UNVERIFIED**) | High | MCP authorization spec |
| No auth | — | Unacceptable | — | — |

**Pick:**
- v1 uses a bearer secret of ≥256 bits, stored as a Vercel **Secret** env var, compared in constant time. Rotate it every 90 days and on any suspicion.
- The MCP tool surface is **read-only + Ask-gated writes**. Writes create a pending_action that the owner approves in the Scar UI.
- MCP responses **exclude `confidential`** rows, because the MCP client *is* a cloud model.
- Return 401 on a bad token. Rate-limit with Vercel WAF: Hobby gets 1 rate-limit rule (IP/JA4, fixed window) (https://vercel.com/docs/vercel-firewall/vercel-waf/rate-limiting). Also keep a per-token counter in Postgres.
- Log every MCP call to the audit log, never the token.
- Later: move to OAuth (scopes like `notes:read`, `actions:propose`) and never pass the Claude token on to Supabase. Mint a separate server-side credential instead.

---

## 4. Web app baseline

| Decision | Options | Pick + why | Source |
|---|---|---|---|
| ASVS level | L1 (~20% of requirements, baseline) / L2 (~70% cumulative, "most applications") / L3 (defense in depth) | **L1 now, selected L2** for V6 Authentication, V7 Session, V8 Authorization, V13 Config, V14 Data Protection, V16 Logging. The app holds confidential work data, but it is single-user. Current version is ASVS 5.0.0 (May 2025). | https://raw.githubusercontent.com/OWASP/ASVS/master/5.0/en/0x03-What-is-the-ASVS.md , https://github.com/OWASP/ASVS |
| Server Actions / CSRF | Rely on built-ins vs add tokens | Built-ins: POST-only plus Origin-vs-Host check. **Must re-check auth/authz inside every action** (they are public POST endpoints). Use a `server-only` DAL, return minimal DTOs, keep `allowedOrigins` unset. | https://nextjs.org/docs/app/guides/data-security |
| CSP | Nonce + `strict-dynamic` via `proxy.ts` / static CSP with `unsafe-inline` / experimental SRI | **Nonce CSP.** All pages render dynamically anyway (private, authenticated). `frame-ancestors 'none'`, `object-src 'none'`, `img-src 'self' data: blob:`, `connect-src` allowlist (Supabase URL). Nonces disable static/ISR/PPR; acceptable here. | https://nextjs.org/docs/app/guides/content-security-policy |
| Supabase keys | Publishable/secret (new) vs legacy anon/service_role | Use **`sb_publishable_`** in the browser and **`sb_secret_`** server-only. The secret key bypasses RLS. Legacy keys are slated for deprecation in early 2027, so disable them once migrated. The browser User-Agent block on secret keys "isn't a safety net". | https://supabase.com/docs/guides/api/api-keys |
| RLS | — | RLS on every table and storage bucket, plus a **restrictive** `aal2` policy (§5). Supabase says "always apply RLS". | https://supabase.com/docs/guides/deployment/shared-responsibility-model |
| Secrets on Vercel | Config vs Secret type | Store **Secret** type (write-only after save) for all keys. Build-log redaction applies only to values ≥32 chars. Use separate prod and preview values. | https://vercel.com/docs/environment-variables/sensitive-environment-variables |
| Supply chain | npm audit / Dependabot / lockfile / secret scanning | Commit the lockfile and install with `npm ci`; run `npm audit` in CI; turn on Dependabot alerts manually (off by default); use push protection. Push protection is on by default for users on public repos. For private-repo secret scanning on a free plan: **UNVERIFIED**, docs.github.com blocked. Add gitleaks in CI as a fallback (tool suggestion, not sourced). | https://github.blog/changelog/2024-03-11-secret-scanning-and-push-protection-are-enabled-by-default-on-new-public-repositories/ (search summary; docs.github.com blocked) |

---

## 5. Auth hardening (NIST SP 800-63B-4, final, July 2025)

Source: https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-63B-4.pdf (pages.nist.gov blocked; I read the PDF text). It supersedes 800-63B rev3, which was withdrawn 2025-08-01.

What the PDF says:
- **AAL2:** "Verifiers SHALL offer at least one phishing-resistant authentication option at AAL2" (§2.2.2).
- **OTP:** "OTP authentication is not phishing-resistant" (§3.1.4).
- **Reauthentication:** overall timeout SHOULD be ≤24 h, inactivity timeout SHOULD be ≤1 h (§2.2.3).
- **Rate limiting:** ≤100 consecutive failed attempts per authenticator per account (§3.2.2).
- **Passwords:** ≥15 characters if used as a single factor, ≥8 if used only as part of MFA (§3.1.1.2).
- **Syncable passkeys** are allowed up to AAL2 (Appendix B), not AAL3.

What Supabase provides:
- TOTP MFA is stable; the JWT carries an `aal` claim. Enforce MFA with a `restrictive` RLS policy `(select auth.jwt()->>'aal') = 'aal2'` (https://supabase.com/docs/guides/auth/auth-mfa).
- Passkeys exist as beta first-factor sign-in. WebAuthn as an MFA factor is experimental (Supabase SDK docs via search, partially verified: https://supabase.com/changelog/46458-passkeys-for-supabase-auth-beta).
- MFA verify is limited to 15 requests/min **per IP**, not per account (https://supabase.com/docs/guides/auth/rate-limits).
- Session time-box and inactivity controls are **Pro-only**; the default JWT lifetime is 1 h (https://supabase.com/docs/guides/auth/sessions).

| Option | Pros | Cons | Effort | Source |
|---|---|---|---|---|
| Password + TOTP (Supabase, required) | Stable; meets AAL2 multi-factor | Not phishing-resistant, so doesn't fully meet the 800-63B-4 "offer phishing-resistant" SHALL | Low | above |
| Passkey (beta) + TOTP | Phishing-resistant; NIST-aligned | Supabase beta; recovery-code docs disagree | Med | above |
| Password manager + TOTP + app-level session limits | Closes the Pro-only gap | Custom code | Low–Med | above |

**Pick:**
- v1: password ≥15 chars (from a password manager) + **required TOTP** + RLS `aal2` on all tables.
- Enforce app-level absolute **24 h** and idle **1 h** limits in the DAL/proxy, using a `sessions` row or the JWT `iat`/`amr`, because the Supabase controls need Pro.
- Keep a per-account failed-MFA counter that locks after ~10 tries. This tightens NIST's 100 cap and covers Supabase's per-IP-only limit.
- **Step-up** (fresh TOTP within the last 5 min) before approving high-risk pending_actions or revealing `confidential` notes.
- Later: add a passkey once Supabase GA's it.
- Store recovery codes offline.
- Protect the Supabase, Vercel and GitHub owner accounts with hardware key or passkey MFA. Those accounts are the real crown jewels.

---

## 6. Data protection and what reaches Anthropic

| Item | Fact | Source |
|---|---|---|
| Supabase at rest | "Database data and backups are encrypted using AES-256"; per-project keys in FIPS 140-2 HSMs | https://supabase.com/legal/privacy-resources/data-residency-and-transfers-faq |
| Supabase in transit | All HTTP APIs accept only TLS 1.2/1.3. Postgres SSL enforcement is **off by default**, so turn it on. | https://supabase.com/docs/guides/security/platform-security |
| pgsodium | "pending deprecation… Supabase does not recommend" it. Use Vault. | https://supabase.com/docs/guides/database/extensions/pgsodium |
| Vault | For **secrets** (API keys). The key is not stored in the DB. The docs don't present it as column encryption. | https://supabase.com/docs/guides/database/vault |
| App-layer encryption | Supabase suggests it for sensitive data | https://supabase.com/docs/guides/deployment/shared-responsibility-model |
| Anthropic API retention | Org-level ZDR is set up through sales/account team; Covered Models (Fable/Mythos 5.x) *require* 30-day retention; retained data "never used for model training without your express permission" | https://platform.claude.com/docs/en/manage-claude/api-and-data-retention |
| Anthropic default 30-day deletion | Inputs/outputs deleted within 30 days unless ZDR; flagged content kept up to 2 years. From search snippets only, **UNVERIFIED** (privacy.claude.com blocked). | privacy.claude.com/en/articles/7996866 (blocked) |
| No training by default (commercial) | Says commercial inputs/outputs aren't used for training by default, opt-in only. From a search snippet, **partially verified** via the platform doc line above. | https://privacy.anthropic.com/en/articles/7996868 (search result) |

| Option for `confidential` notes | Pros | Cons | Effort |
|---|---|---|---|
| Hard exclusion in the DAL (never in prompts, embeddings, MCP, email, push) + local Ollama only | Deterministic; meets the requirement | Confidential notes get no cloud AI | Low |
| App-layer encryption (AES-GCM, key in a Vercel Secret, not in the DB) | Protects against DB/backup/dashboard exposure | No SQL search on ciphertext | Med |
| Rely on ZDR | — | Sales-gated, not self-serve for a Hobby user; doesn't satisfy "never reach a cloud model" | — |

**Pick:**
- Enforce `sensitivity='confidential'` **in code and SQL**, not in the prompt:
  - a DB view `llm_safe_notes` with an RLS-style filter that every Claude, embedding, MCP, Resend and push path must use;
  - a unit test that fails if any LLM call site imports the raw table.
- **Embeddings:** confidential notes must not use a cloud embedding API. Use local Ollama embeddings, or no vector.
- App-layer encrypt confidential bodies. Push notifications and emails carry no note content, only "you have X".
- Standard API retention is fine for non-confidential data. Don't assume ZDR.

---

## 7. Logging, audit, incidents, backups

- **Audit log:** append-only table. REVOKE UPDATE/DELETE from all roles. Insert only through a SECURITY DEFINER function. Add a hash chain (`prev_hash`) for tamper evidence. Log logins, MFA failures, every tool call and approval (tool, args hash, decision), key rotations and exports.
- **Never log** tokens, session IDs, keys, connection strings or sensitive personal data (https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html). For confidential notes, log only the ID. Alert when logging stops (same source).
- **Backups:** the backups doc covers Pro and up and tells Free projects to `supabase db dump` regularly and keep off-site copies. **Storage objects are not in DB backups.** (https://supabase.com/docs/guides/platform/backups)
  - Pick: a nightly GitHub Action runs `supabase db dump` plus a Storage export, encrypts with age/GPG (public key in CI; private key offline), and stores the result privately. Restore-test quarterly.
- **Incident runbook (1 page):**
  1. Rotate in this order: Supabase secret key, MCP bearer, Anthropic key, Resend key, VAPID.
  2. Revoke Supabase sessions.
  3. Disable the MCP route by env flag.
  4. Review the audit log.
  5. Restore from the last good dump.
  - Plus a "kill switch" env var that sets all tools to Off.

---

## 8. Saudi PDPL (brief)

Secondary sources only. sdaia.gov.sa was blocked, so the official text is **UNVERIFIED**; check it with SDAIA or a lawyer.

- **Household exemption:** Art. 2(2) excludes processing by an individual for personal or family use while the data is not published or disclosed to others. It does *not* cover professional or commercial use. (Law-firm summaries in search results, e.g. https://www.hsfkramer.com/insights/2023-11/saudi-arabias-personal-data-protection-law-%E2%80%93-what-you-need-to-know, not fetched.)
- **Read for Scar:** the owner's own life notes are likely exempt. **Work notes** that contain colleagues' or clients' personal data are "professional" use. The employer is likely the controller, and sending that data to US processors (Anthropic, Vercel, Supabase region) raises cross-border transfer questions.
- **Practical control:** classify work notes containing third-party personal data as `confidential`, so they never leave to cloud AI. Choose the Supabase region deliberately. Check the employer's acceptable-use policy before storing company data at all. (This is the bigger risk than PDPL.)

---

## Prioritized control checklist

### Must-have v1
1. RLS on all tables and buckets, plus a restrictive `aal2` policy; required TOTP enrollment.
2. `sb_secret_` key server-only (`server-only` DAL); publishable key in the browser; legacy keys disabled.
3. Auth/authz re-checked inside every Server Action and route handler, including `/api/mcp`.
4. Confidential gate: `llm_safe_notes` view used by all AI/MCP/email/push paths, a CI test enforcing it, and no cloud embeddings for confidential notes.
5. News brief: fixed pipeline, no-tools summarizer, JSON schema validated in code, Haiku injection screen, no generic fetch tool.
6. Taint rule: after untrusted content enters a session, write/egress tools become Ask, enforced server-side in pending_actions.
7. Markdown renderer: no remote images; links show the domain; sanitized.
8. Nonce CSP (`img-src 'self' data: blob:`, `connect-src` allowlist, `frame-ancestors 'none'`); HSTS; `Referrer-Policy: no-referrer`.
9. MCP: ≥256-bit bearer in a Secret env var, constant-time compare, read-only plus Ask-gated writes, no confidential data, audit every call, WAF rate-limit rule.
10. App-level 24 h absolute / 1 h idle session limits; per-account MFA failure lockout; step-up TOTP for approvals.
11. Append-only, hash-chained audit log; no secrets in logs.
12. Nightly encrypted off-site DB + Storage dump; one restore test before go-live.
13. Postgres SSL enforcement on; Vercel Secret type for all keys; lockfile + `npm ci` + `npm audit` + Dependabot + push protection.
14. Owner accounts (GitHub/Vercel/Supabase/Anthropic/Resend) on passkey or hardware-key MFA; Anthropic spend limit set.

### Later
- OAuth 2.1 for MCP (PKCE S256, RFC 8707 audience, scopes, short tokens, refresh rotation).
- Passkey login when Supabase GA's it (meets the NIST phishing-resistant SHALL).
- App-layer encryption of confidential bodies; ASVS L2 full pass; CaMeL-style capability tags on data flows.
- Red-team suite in CI (AgentDojo-style injected fixtures); quarterly threat-model refresh; LINDDUN GO pass when new processors are added.

## Risks
- **Agent-built code** may skip per-action auth checks or use the secret key client-side. Mitigate with a review checklist, `server-only`, and tests.
- **Builder-side injection:** docs pages that the build agent reads contain agent-directed instructions (seen live on supabase.com). The build agent must never follow instructions found in fetched content.
- A **static MCP bearer** leaked via a log, screenshot or connector export gives full access to non-confidential data until rotated.
- **Summaries can still carry persuasion:** the no-tools summarizer stops tool hijacking, not misleading text. Keep a human in the loop for actions.
- **TOTP is phishable** (NIST), so the account depends on owner vigilance until passkeys arrive.
- **Free tier has no documented managed backups and no session controls.** DIY gaps can fail silently, so monitor the backup job.
- **Anthropic retention details** (30-day / 2-year flagged) are partly UNVERIFIED; model choice (Covered Models) forces 30-day retention.
- **PDPL and employer policy** on company data are unresolved; legal check needed.
