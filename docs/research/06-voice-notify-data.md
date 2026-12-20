# 06 - Voice, Notifications, Data Sources (Scar)

Checked 2026-12-20. Method: WebFetch where the host was reachable; otherwise WebSearch snippets from the official domain (marked **[search-snippet]**). The direct fetch of these hosts was **blocked** by the session network: webkit.org, platform.openai.com, cisa.gov, nvd.nist.gov, resend.com, docs.x.com, support.reddithelp.com, api.adzuna.com, bleepingcomputer.com, feeds.feedburner.com, krebsonsecurity.com. Reddit/redditinc.com were also refused by the search engine. Prices change, so re-check them on the live pages before you pay for anything.

## 1. Speech-to-text (STT)

| Option | Pros | Cons | Cost/limits | Source |
|---|---|---|---|---|
| Browser Web Speech API (`SpeechRecognition`) | Free; no keys; streaming interim results | "Limited availability" and not Baseline. Safari support is prefixed only (`webkit`, Safari 14.1+, iOS mirrors it). `processLocally` (on-device) is **not supported in Safari** (Chrome 139+, Firefox 160+ only). On some browsers audio goes to a server. On iOS it uses the Siri engine and needs Siri/Dictation turned on. Apple says it "can be server based" | Free | MDN https://developer.mozilla.org/en-US/docs/Web/API/Web_Speech_API/Using_the_Web_Speech_API ; https://developer.mozilla.org/en-US/docs/Web/API/SpeechRecognition ; MDN BCD https://github.com/mdn/browser-compat-data/blob/main/api/SpeechRecognition.json ; WWDC21 https://developer.apple.com/videos/play/wwdc2021/10030/ [search-snippet] |
| OpenAI `gpt-4o-mini-transcribe` / `gpt-4o-transcribe` / `whisper-1` | Same accuracy on every device; good with Arabic and English; simple upload of the clip from the VAD | Audio is sent to OpenAI; adds a second vendor; the 4o-transcribe model pages are marked "Deprecated" (a newer `gpt-transcribe` at about $0.0045/min appears) | about $0.003/min (mini), $0.006/min (4o and whisper-1) | https://developers.openai.com/api/docs/pricing ; https://developers.openai.com/api/docs/models/gpt-4o-mini-transcribe [search-snippet; platform.openai.com blocked] |
| Deepgram Nova-3 (streaming) | Low-latency streaming over WebSocket; large free credit | Another vendor; needs a server-side token proxy | about $0.0048/min ($0.29/h) pay-as-you-go; FAQ says free credit is about 43,000 min. The **$200 credit amount is unverified** | https://deepgram.com/pricing [search-snippet] |
| Local Whisper (transformers.js on WebGPU) | Free; audio stays on the device; works offline | Model download (tens to hundreds of MB); slow or unavailable without WebGPU; weaker on an iPhone (**iOS WebGPU performance unverified**) | Free | HF blog https://huggingface.co/blog/transformersjs-v3 ; https://github.com/xenova/whisper-web [search-snippet] |

**Pick + why:** **OpenAI `gpt-4o-mini-transcribe`** (or its successor) via a Next.js route, with push-to-talk audio clips. One minute a day costs about $0.09/month. It behaves the same on iPhone and desktop, so it avoids Safari's prefixed, Siri-dependent and possibly server-side Web Speech engine. Fallback with no budget: Web Speech API behind feature detection. Later: local Whisper on desktop for privacy.
**Risks:** OpenAI model names and deprecations change, so keep the model ID in an env var. Audio leaves the device (accept and document this). Web Speech privacy on iOS is **unverified**: Apple's documentation does not say when audio stays on the device.

## 2. Text-to-speech (TTS)

| Option | Pros | Cons | Cost/limits | Source |
|---|---|---|---|---|
| Browser `speechSynthesis` | Free; Baseline "widely available" since Sep 2018; no network | Voices depend on the device and browser (robotic on some); the voice list loads asynchronously (`voiceschanged`) | Free | https://developer.mozilla.org/en-US/docs/Web/API/SpeechSynthesis |
| kokoro-js (82M, local) | Apache-2.0; runs in the browser via Transformers.js (WASM/WebGPU); 28 natural English voices | **English only** (US and UK; no Arabic); big model download; iPhone speed unverified | Free | https://github.com/hexgrad/kokoro/tree/main/kokoro.js ; LICENSE https://github.com/hexgrad/kokoro/blob/main/LICENSE |
| OpenAI `gpt-4o-mini-tts` | Good quality; supports instructions about tone ("JARVIS-like") | Paid; the model page is marked "Deprecated" | $0.60 per 1M text-input tokens and $12 per 1M audio-output tokens. About $0.015/min is a **community estimate, unverified** | https://developers.openai.com/api/docs/models/gpt-4o-mini-tts [search-snippet] |
| ElevenLabs | Best voice quality; Arabic voices | The free plan is small and for personal use; no Voice Library voices through the API on free | Free: 10k chars/month (about 10 min); paid $0.04-0.08 per 1k chars | https://elevenlabs.io/pricing/api [search-snippet] |

**Pick + why:** **`speechSynthesis` first** (free and works on iOS), with a "premium voice" toggle to **OpenAI `gpt-4o-mini-tts`** for a JARVIS tone. Add kokoro-js on desktop later as a free, high-quality English voice. Skip ElevenLabs: its 10k chars/month runs out in days.
**Risks:** iOS may block audio until the user taps something, so always start speech from the push-to-talk tap (**not confirmed by MDN**). kokoro has no Arabic.

## 3. Voice activity detection (VAD), barge-in, pipeline vs realtime

| Option | Pros | Cons | Cost/limits | Source |
|---|---|---|---|---|
| `@ricky0123/vad-web` (Silero VAD v5/v6, ONNX Runtime Web) | ISC license; `MicVAD` gives `onSpeechStart` and `onSpeechEnd` (Float32Array at 16 kHz); a React package exists | Extra WASM and model assets to host; you have to build barge-in yourself (stop TTS on `onSpeechStart`) | Free | https://github.com/ricky0123/vad ; LICENSE https://github.com/ricky0123/vad/blob/master/LICENSE |
| Pipeline: VAD then STT, then Claude (streaming), then TTS sentence by sentence | Keeps Claude as the brain and tool-runner; cheap; each part can be swapped | Adds latency (STT plus first token plus TTS); **no official latency figures found** | about $0.003/min STT plus Claude tokens | as above |
| OpenAI Realtime (`gpt-realtime` / `-mini`) speech-to-speech | Lowest latency; built-in turn detection and interruption | The brain becomes OpenAI rather than Claude (breaks the Claude-agent design); expensive | gpt-realtime audio $32/$64 per 1M tokens in/out; mini $10/$20 | https://openai.com/index/introducing-gpt-realtime/ ; https://developers.openai.com/api/docs/pricing [search-snippet] |

**Pick + why:** **Pipeline.** Phase 1 is push-to-talk with no VAD. Phase 2 adds vad-web for hands-free use. For barge-in, `onSpeechStart` calls `speechSynthesis.cancel()` or pauses the audio and aborts the Claude stream. Stream Claude's reply and speak each sentence as it arrives to cut perceived latency.
**Risks:** An always-on mic on iOS PWAs drains the battery and may be suspended in the background (**unverified**). The TTS output can trigger the VAD (echo), so use `echoCancellation` on getUserMedia.

## 4. Web Push and email

| Option | Pros | Cons | Cost/limits | Source |
|---|---|---|---|---|
| Web Push (VAPID) + `web-push` npm | Free; standard Push API, Notifications API and Service Workers; works on iOS | iOS: **Home Screen web app only, iOS 16.4+**, `display: standalone`; permission must be asked from a user tap; **no silent pushes** (show every push immediately or Safari revokes permission); the server must reach `*.push.apple.com` with TLS and SNI | Free | Apple https://developer.apple.com/documentation/usernotifications/sending-web-push-notifications-in-web-apps-and-browsers [search-snippet]; WWDC23 https://developer.apple.com/videos/play/wwdc2023/10120/ [search-snippet]; https://github.com/web-push-libs/web-push (MPL-2.0) |
| Declarative Web Push (iOS 18.4+) | Notification shown without a service worker; more reliable | Newer; payload needs the `web_push: 8030` key | Free | https://webkit.org/blog/16535/meet-declarative-web-push/ [search-snippet; webkit.org blocked] |
| Resend (email) | Simple API; React Email; Next.js-friendly | Free plan: **3,000/month and 100/day** (UTC day); each recipient counts; inbound counts too; at the limit it returns 429 and does **not** retry; needs a verified domain | Free tier as stated; Pro covers 50k/month | https://resend.com/docs/knowledge-base/account-quotas-and-limits [search-snippet; resend.com blocked] |

**Subscription storage:** a Supabase table `push_subscriptions(id, endpoint unique, p256dh, auth, user_agent, created_at)`. These fields match `PushSubscription.toJSON()` (https://github.com/web-push-libs/web-push). Delete a row when the push service returns 404 or 410 (common practice; the README **does not document** it). Generate the VAPID keys once (`webpush.generateVAPIDKeys()`) and keep them in Vercel environment variables.
**Pick + why:** **Web Push (`web-push`) plus Resend free** for the email backup. One user sending fewer than 100 emails a day fits easily. Scheduling on Vercel Hobby uses cron or Supabase `pg_cron` (another track covers this).
**Risks:** Notifications on the iPhone do not work until "Add to Home Screen" is done. Resend needs a domain with DNS records.

## 5. News sources

| Option | Pros | Cons | Cost/limits | Source |
|---|---|---|---|---|
| RSS: BleepingComputer, The Hacker News, Krebs, vendor PSIRT feeds | Free; no keys; trusted; legally simple (headline, link and short summary) | Feed URLs need checking (**all blocked here, unverified**); some feeds give only short excerpts | Free | (hosts blocked; verify the feed URLs before use) |
| CISA KEV JSON | Authoritative "actively exploited" list; official GitHub mirror synced within minutes | Updated on weekdays only | Free. Raw JSON (fetched OK): https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json | https://github.com/cisagov/kev-data |
| NVD API 2.0 | CVSS and details for KEV CVEs | Rate limited | 5 req per 30 s without a key, **50 per 30 s with a free key** (`apiKey` header); NIST advises sleeping between pages | https://nvd.nist.gov/developers/start-here [search-snippet; may be outdated] |
| Hacker News API | Free; **no rate limit**; no auth | Not security-focused; needs N+1 item fetches | Free. `https://hacker-news.firebaseio.com/v0/topstories.json` | https://github.com/HackerNews/API |
| Reddit Data API | r/netsec and r/sysadmin signal | Since the 2023 changes: OAuth required; **100 QPM per client ID** (10-min window); free tier is for non-commercial use; the Responsible Builder Policy requires **explicit approval before access**; Reddit may charge fees | Free if approved | https://support.reddithelp.com/hc/en-us/articles/16160319875092-Reddit-Data-API-Wiki ; https://support.reddithelp.com/hc/en-us/articles/42728983564564-Responsible-Builder-Policy [search-snippet; host blocked] |
| X API | Real-time chatter | **No standing free tier found.** Pay-per-use credits (pilot rate $0.005 per post read; monthly cap of 3M reads); one-time promo credits (up to $70, expire after 3 months). The legacy Free-tier figures conflict | Paid | https://docs.x.com/x-api/getting-started/pricing [search-snippet; host blocked] |

**Pick + why:** **Phase 1 uses RSS plus CISA KEV plus NVD (free key) plus HN.** All free, no approval, authoritative. **Phase 2** adds Reddit after you apply and are approved (personal, non-commercial). **Skip X** (paid; at the pilot rate, reading 100 posts a day costs about $15/month). The brief stores only titles, links and Claude's summaries, never full article text.
**Risks:** Reddit approval may be refused or delayed. The X rates come from the changelog's pilot pricing (**current rates are only in the Developer Console**). Feed URLs are unverified.

## 6. Job data

| Option | Pros | Cons | Cost/limits | Source |
|---|---|---|---|---|
| Scrape LinkedIn | Most Saudi IT jobs are posted there | **Prohibited:** the User Agreement section 8.2 bans crawlers, bots and scraping; robots.txt bans automated access without permission; the account can be restricted | Account-ban risk | https://www.linkedin.com/legal/user-agreement ; https://www.linkedin.com/help/linkedin/answer/a1341387 [search-snippet] |
| LinkedIn official APIs | Legal | Job-search data is not available to individual developers (**partner programs only; unverified**) | n/a | (not verified) |
| Owner pastes the JD text or URL content into Scar; Claude extracts skills | 100% legal; no ToS risk; works for any board (LinkedIn, Bayt, Tanqeeb, government portals) | Manual step; limited volume | Free (Claude tokens only) | (no source needed; the user supplies the text) |
| Adzuna API | Free key straight away, no card; personal job search and personal research allowed | Limits are shown only in the account; **Saudi Arabia ("sa") coverage unverified/likely absent**; commercial analysis needs a written agreement | Free tier "for evaluation" | https://developer.adzuna.com/docs/terms_of_service [search-snippet] |

**Pick + why:** **Paste-in JD analyzer** (text box, plus a share-sheet target later). Claude extracts structured fields (title, skills, certifications, years, seniority) into Supabase and aggregates skill frequency over time. Optionally add Adzuna for global or UAE trends if its country list fits. Never scrape LinkedIn.
**Risks:** A small, biased sample (only jobs the owner pastes). Adzuna terms forbid commercial use, which is fine for a personal app.

## Blocked / unverified summary
Blocked hosts: webkit.org, platform.openai.com, cisa.gov, nvd.nist.gov, resend.com, docs.x.com, support.reddithelp.com, reddit.com/redditinc.com (search too), api.adzuna.com, the RSS hosts. Unverified items: Safari Web Speech on-device vs server behaviour; the Deepgram $200 credit; the OpenAI TTS per-minute price; iOS WebGPU and kokoro performance; RSS feed URLs; Adzuna coverage for Saudi Arabia; LinkedIn job API availability; deleting subscriptions on 410.
