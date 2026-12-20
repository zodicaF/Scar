# 04 - RAG + Memory + Tutor decisions for Scar

All sources checked 2026-12-20. **Blocked hosts in this session (could not fetch):** attack.mitre.org, www.cisa.gov, www.nist.gov, docs.voyageai.com, pmc.ncbi.nlm.nih.gov. Where a fact came from search snippets only (not a fetched page) it is marked **[snippet]**; where it is not verified at all it is marked **[unverified]**.

---

## 1. Memory architecture

| Option | Pros | Cons | Cost/limits | Source |
|---|---|---|---|---|
| MemGPT / Letta (OS-style tiers, agent self-edits memory via function calls) | Proven pattern for multi-session chat; Apache-2.0 | Separate server (`letta server`) beside Supabase; agent decides what to write, so no human approval | Extra service to run | https://arxiv.org/abs/2310.08560 , https://github.com/letta-ai/letta |
| Mem0 (extract facts -> LLM picks ADD / UPDATE / DELETE / NOOP against top-10 similar memories) | J=66.9% on LOCOMO vs 72.9% full-context, but p95 latency 1.44 s vs 17.1 s and ~7k vs ~26k tokens; timestamps used -> temporal J 55.5 vs OpenAI memory 21.7 | Plain Mem0 DELETEs contradicted facts (history lost); only Mem0g (graph, Neo4j) marks old facts invalid | LLM call per write | https://arxiv.org/html/2504.19413 |
| Generative Agents (memory stream + reflection + retrieval) | Reflection/summaries shown to matter in ablation | Built for simulation, not for an owner to audit | LLM call per reflection | https://arxiv.org/abs/2304.03442 |
| Anthropic memory tool (`memory_20250818`, client-side `/memories` files) + compaction/context editing | First-party; you own storage (map `/memories` to Postgres rows); pairs with server-side compaction; ZDR-eligible | File model, not rows; you must add path-traversal checks, size caps, expiry; Claude writes freely unless your handler gates it | No extra fee beyond tokens | https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool , https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents |

**Pick + why:** Keep the proposal's design but ship **3 layers in v1**: (1) raw messages, (2) dated facts with `valid_from/valid_to/superseded_by` + pending inbox, (3) cached profile block. Write path = Mem0-style ADD/UPDATE/NOOP, but **never DELETE**: supersede (Mem0g's "mark invalid" idea), which keeps history for temporal questions. Expose it to Claude through the memory tool interface backed by Postgres so the handler can force every write to `pending`. Add **episode summaries (layer 2b) in v1.1**: Anthropic's compaction covers in-session summarising, so cross-session episodes only matter once raw history is too large to search well. 4 layers is not wrong, but it is more than v1 needs.

**Risks:** an inbox the owner never clears means memory stops updating, so auto-expire or batch-approve low-risk facts. The LLM may label sensitivity wrongly, so default unknown facts to `confidential`. Memory files can carry prompt injection from pasted transcripts, so treat stored memory as data. Context rot if the profile block grows, so cap its size (Anthropic: "smallest set of high-signal tokens").

---

## 2. Embeddings + hybrid search

| Option | Pros | Cons | Cost/limits | Source |
|---|---|---|---|---|
| Supabase built-in `gte-small` (Edge Runtime, `Supabase.ai.Session`) | No external API; data stays in Supabase (good for `confidential`); 384 dims = small HNSW | **English-only**; **truncates at 512 tokens**; weaker model (MTEB avg 61.36 per Supabase blog [snippet]) | Edge Function compute only | https://supabase.com/docs/guides/functions/ai-models , https://supabase.com/docs/guides/ai/vector-columns |
| Voyage `voyage-4` / `voyage-4-lite` / `voyage-context-4` (Anthropic docs name Voyage; Anthropic has no embedding model) | 32k context; Matryoshka dims 256/512/1024/2048; int8/binary quantisation; `voyage-context-4` makes document-aware chunk vectors; rerankers `rerank-3`/`-lite` | Another vendor + key; text leaves Supabase | $0.06 / $0.02 per 1M tokens, 200M free tokens [snippet: docs.voyageai.com blocked] | https://platform.claude.com/docs/en/build-with-claude/embeddings |
| OpenAI `text-embedding-3-small` / `-large` | Cheap; Supabase hybrid-search example uses `-large` cut to 512 dims | Third vendor alongside Anthropic | $0.02 / 1M (small) [snippet, developers.openai.com not on allowlist] | https://supabase.com/docs/guides/ai/hybrid-search |
| Hybrid: Postgres FTS (`tsvector` + GIN) + pgvector HNSW, fused by RRF | Exact IDs (T1059, CVE-2024-xxxx, AML.T0051) match by keyword, while vectors cover paraphrase; one SQL function | Need to tune `full_text_weight`, `semantic_weight`, `rrf_k` (default 50) | Free in Postgres | https://supabase.com/docs/guides/ai/hybrid-search |

**Pick + why:** **Hybrid search (RRF) is required**, because security text is full of exact IDs that pure vectors miss. Embed the public library with **`voyage-4-lite` at 512 or 1024 dims**: the free 200M tokens cover the whole corpus many times over, and gte-small's 512-token cap and English-only limit are real costs. Embed **confidential memory rows with `gte-small` in-Supabase** (separate column/table), so confidential text never reaches a cloud API. Do not mix models in one vector column.

**Risks:** two embedding spaces mean two indexes. Voyage pricing still needs checking from the official page. Changing models later means re-embedding everything, so store `embed_model` per row.

---

## 3. Chunking, contextual retrieval, reranking, citations

| Option | Pros | Cons | Cost/limits | Source |
|---|---|---|---|---|
| Plain chunks (few hundred tokens) | Simplest | Baseline top-20 failure 5.7% | - | https://www.anthropic.com/news/contextual-retrieval |
| Contextual Retrieval (Claude writes 50-100 token context per chunk; embed + BM25 the result) | Failures -35% (embeddings) / -49% (+ contextual BM25) | One-time LLM pass | ~$1.02 per 1M doc tokens with prompt caching | same |
| + Reranking (retrieve 150 -> rerank -> top 20) | Failures -67% (5.7% -> 1.9%) | Extra latency + a vendor call | Voyage rerank pricing unverified | same; reranker models listed at https://platform.claude.com/docs/en/build-with-claude/embeddings |
| `voyage-context-4` instead of LLM-written context | Document context without an LLM pass; 120k tokens with auto-chunking | No published head-to-head vs Anthropic's method found | [unverified] | https://platform.claude.com/docs/en/build-with-claude/embeddings |
| Claude Citations (custom content documents, 1 block = 1 RAG chunk) | `cited_text` guaranteed to point to the supplied text; not billed as output tokens | **Cannot be combined with structured outputs (400 error)**; small input-token overhead | - | https://platform.claude.com/docs/en/build-with-claude/citations |

**Pick + why:** **Structure-aware chunking** (one ATT&CK/ATLAS technique, one KEV record, one OWASP item = one chunk; long NIST text split into a few hundred tokens), plus **Contextual Retrieval**, plus **hybrid search**, then **rerank top-150 to top-20** (Anthropic found 20 chunks beat 5 and 10). Pass the chunks as **custom-content citation documents**, and enforce cite-or-abstain in code: if a factual answer has no citation blocks, show "not sourced". Keep tutor grading (JSON) as a **separate call** because citations and structured outputs can't be used together. Note: Anthropic says a knowledge base under 200k tokens can go straight into the prompt. Exam blueprints alone probably fit that, so cache them in the prompt instead of using RAG.

**Risks:** an LLM-written context line can add errors to chunks, so generate it once and spot-check. Stale KEV data, so re-sync daily.

---

## 4. Data source licensing

| Source | License / terms | Can we store + embed? | Format | Source |
|---|---|---|---|---|
| MITRE ATT&CK | Non-exclusive, royalty-free license for research, development and commercial use; must reproduce MITRE copyright + license | Yes, with attribution text kept | STIX JSON (mitre/cti) | https://github.com/mitre/cti/blob/master/LICENSE.txt (attack.mitre.org blocked) |
| MITRE ATLAS | Apache-2.0 ("Copyright 2021-2026 MITRE") | Yes; keep NOTICE/attribution | `dist/ATLAS-latest.yaml` (schema v6.2.0); STIX via tool | https://github.com/mitre-atlas/atlas-data , raw LICENSE file |
| CISA KEV | CC0 (per CISA's official GitHub mirror) | Yes | JSON + CSV + JSON schema; updated weekdays, synced within minutes of cisa.gov | https://github.com/cisagov/kev-data (cisa.gov blocked) |
| OWASP Top 10 (2025) | CC BY-SA 4.0 (LICENSE file) | Yes; attribution; **ShareAlike applies only if we publish adaptations**, not to private use | Markdown on GitHub | https://github.com/OWASP/Top10 , https://owasp.org/www-project-top-ten/ |
| OWASP LLM / GenAI Top 10 (2026 edition, Aug 4 2026; 2025 archived) | CC BY-SA 4.0 | Yes, same terms | GitHub | https://github.com/OWASP/www-project-top-10-for-large-language-model-applications |
| NIST CSF 2.0, AI RMF | US-government work: no permission needed in the US, may be copyrighted abroad; NIST asks for credit [snippet: nist.gov blocked] | Yes, credit NIST | PDF / OLIR JSON | https://nist.gov/cyberframework/faqs [snippet] |
| CompTIA Security+ objectives | "All rights reserved"; reproduction needs written consent [snippet] | **Do not store the full text verbatim.** Store our own skill-node paraphrase + objective IDs + a link | PDF | https://partners.comptia.org/docs/default-source/resources/security-701-certification-guide_oct-final [snippet, not on allowlist] |
| Cisco CCNA exam topics | PDF marked "Cisco Public"; no reuse license found. v2.0 goes live 2027-02-03 per a secondary source [snippet] | Topic list for private single-user use is low risk but **unverified**; store paraphrased nodes + link | PDF | https://learningcontent.cisco.com/documents/marketing/exam-topics/200-301_CCNA_v2.0_Exam_Topics_PDF.pdf [snippet] |
| Fortinet NSE | Not researched: **unverified** | Treat like CompTIA | - | - |

**Pick + why:** ingest ATT&CK, ATLAS, KEV, OWASP and NIST in full with an `attribution` + `license` column per chunk, and show the attribution in citation UI. For vendor blueprints, store only **our own skill graph** (IDs, short paraphrase, weightings) and link the official PDF.

**Risks:** blueprint versions change (CCNA v2.0 in Feb 2027, Security+ "V7" label [snippet]), so version-stamp the graph. This is not legal advice.

---

## 5. Mastery model

| Option | Pros | Cons | Evidence | Source |
|---|---|---|---|---|
| Elo (student vs item rating) | Online update, few parameters, works with no prior data (single user); multivariate Elo adds a small gain | No explicit "learned" state; tune K-factor | Multivariate Elo beat standard Elo, gain small | https://arxiv.org/abs/1910.12581 |
| BKT (HMM per skill: P(L0), learn, slip, guess) | Direct P(mastered), fits a 0.8 threshold; time-based | 4 params per skill hard to fit with one learner; ignores item difficulty | BKT and IRT are mathematically linked (stationary BKT ~ IRT) | https://arxiv.org/abs/1803.05926 |
| IRT (1PL/2PL, hierarchical/temporal) | Item difficulty calibrated; good placement tests | Calibration needs many test-takers (we have 1) | Bayesian IRT variants matched or beat DKT | https://arxiv.org/abs/1604.02336 |
| Deep KT (RNN) | - | Needs big data; not interpretable | IRT >= DKT per above | https://arxiv.org/abs/1604.02336 |

**Pick + why:** **Elo per skill node, with item difficulty taken from the LLM/author's prior (1PL-style)**. Map rating to P(correct on a median item) and unlock at 0.8 **plus** a passed hands-on lab, as proposed. With n=1 learner, IRT/BKT parameters can't be fitted from data, while Elo updates online. Use the placement test as Elo seeding (adaptive, IRT-style item choice).

**Risks:** LLM-estimated item difficulty is noisy, so let Elo also update item ratings slowly. Guessing on multiple choice inflates the rating, so weight free-response/lab evidence higher. Forgetting isn't modelled, so FSRS (below) handles decay.

---

## 6. Spaced repetition

| Option | Pros | Cons | Cost/limits | Source |
|---|---|---|---|---|
| FSRS-6/7 via `ts-fsrs` | MIT; TS-native for Next.js; FSRS-3..7 supported (default FSRS-7); optimizer package `@open-spaced-repetition/binding` | **ts-fsrs v6 needs Node >= 24**; optimizer needs review history | Free | https://github.com/open-spaced-repetition/ts-fsrs |
| FSRS benchmark | ~350M reviews / ~10k Anki collections: FSRS-6 log loss 0.346, RMSE(bins) 0.065 vs FSRS-5 0.356 / 0.074; FSRS-7 better again | Benchmark page I fetched did not show SM-2 numbers | - | https://github.com/open-spaced-repetition/srs-benchmark |
| SM-2 | Trivial to implement | No head-to-head numbers verified here **[unverified]** | Free | - |

**Pick + why:** **ts-fsrs (FSRS-7 default) with default parameters**, then run the optimizer after about 1-2k reviews. Cards are auto-generated from missed tutor questions and owner-approved. Pin Node 24 on Vercel/runtime.

**Risks:** the "SM-2 is worse" claim is not verified from the allowed sources. LLM-generated cards can be wrong, so cite the source chunk on every card.

---

## 7. Tutoring pedagogy

| Option | Evidence | Source |
|---|---|---|
| Unguarded chat (answers on demand) | ~1,000 HS students: GPT Base +48% in practice but **-17% on the exam** vs control; GPT Tutor (hints, guardrails) +127% in practice, exam no worse than control [snippet; PNAS 2025 / SSRN, not on arXiv] | https://papers.ssrn.com/abstract=4895486 [snippet] |
| Guiding-question / don't-give-answer strategies | Tutor CoPilot RCT (900 tutors, 1,800 students): +4 pp mastery, +9 pp for lower-rated tutors; effect came through more guiding questions and fewer give-aways | https://arxiv.org/abs/2410.03017 |
| Pedagogy-tuned LLM (LearnLM), human-supervised | Exploratory RCT, 165 students: >= human tutors on all outcomes; 66.2% vs 60.7% on novel problems; praised for Socratic questions | https://arxiv.org/abs/2512.23633 |
| Structured AI tutor vs active learning | Harvard physics RCT (194 students): learned more in less time [snippet; PMC blocked] | https://news.harvard.edu/gazette/story/2024/09/professor-tailored-ai-tutor-to-physics-course-engagement-doubled/ [snippet] |
| Anthropic "Learning mode" | Socratic: "How would you approach this problem?" instead of answers | https://www.anthropic.com/news/introducing-claude-for-education |

**Pick + why:** keep **hint-first ladder** (nudge -> concept -> worked step -> answer), with **"just tell me" allowed but logged**. A forced reveal counts as a failed attempt for Elo/FSRS and schedules a retrieval question within 24h. Practice gains without exam gains (Bastani) are the failure mode to avoid, so **measure on unassisted checks**: the placement test retaken monthly plus labs. Put reference solutions/cited chunks in the tutor prompt so hints are correct, the same idea as the GPT Tutor guardrails [snippet].

**Risks:** the owner may game "just tell me", so show the cost on screen. Retrieval-practice/testing-effect literature was not checked on an allowed host **[unverified]**. Most studies are K-12/undergrad math/physics, not adult IT trainees.

---

## Source list (distinct, fetched unless marked)
1. https://www.anthropic.com/news/contextual-retrieval
2. https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
3. https://www.anthropic.com/news/introducing-claude-for-education
4. https://platform.claude.com/docs/en/build-with-claude/citations
5. https://platform.claude.com/docs/en/build-with-claude/embeddings
6. https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool
7. https://supabase.com/docs/guides/ai/hybrid-search
8. https://supabase.com/docs/guides/functions/ai-models
9. https://supabase.com/docs/guides/ai/vector-columns [snippet]
10. https://arxiv.org/html/2504.19413 (Mem0)
11. https://arxiv.org/abs/2310.08560 (MemGPT)
12. https://arxiv.org/abs/2304.03442 (Generative Agents)
13. https://github.com/letta-ai/letta
14. https://github.com/mitre/cti/blob/master/LICENSE.txt
15. https://github.com/mitre-atlas/atlas-data
16. https://github.com/cisagov/kev-data
17. https://github.com/OWASP/Top10 ; https://owasp.org/www-project-top-ten/
18. https://github.com/OWASP/www-project-top-10-for-large-language-model-applications
19. https://arxiv.org/abs/1910.12581 ; https://arxiv.org/abs/1803.05926 ; https://arxiv.org/abs/1604.02336
20. https://github.com/open-spaced-repetition/ts-fsrs ; https://github.com/open-spaced-repetition/srs-benchmark
21. https://arxiv.org/abs/2410.03017 ; https://arxiv.org/abs/2512.23633
