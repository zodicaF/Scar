# 01 — Frontend, Hosting, Mobile (Scar)

All facts checked **2026-12-20** unless marked. "UNVERIFIED" = could not confirm from an official page in this session.

**Blocked hosts in this session (DNS refused by sandbox):** developers.cloudflare.com, webkit.org, capacitorjs.com, docs.expo.dev, docs.netlify.com, www.netlify.com, tailwindcss.com, ui.shadcn.com, reactrouter.com, svelte.dev. Workarounds: official GitHub source repos (cloudflare/cloudflare-docs, expo/expo docs, ionic-team/capacitor-docs, tailwindlabs/tailwindcss, shadcn-ui/ui) and developer.apple.com in place of webkit.org.

**Headline correction:** the brief says "Next.js 15". Current stable is **Next.js 16.5** (2026-12-02); Next.js 16 is LTS through late 2028; Next.js 17 (early 2027) removes webpack, Turbopack only. Start on 16.x, not 15. — https://nextjs.org/blog

---

## 1. Web framework

| Option | Pros | Cons | Cost/limits | Source |
|---|---|---|---|---|
| **Next.js 16 (App Router)** | First on React's recommended list; built-in manifest + documented Web Push PWA guide; Server Actions/Route Handlers for the Claude API key server-side; `create-next-app` ships `AGENTS.md` for coding agents; zero-config on Vercel | Heavier mental model (Server vs Client Components); frequent security releases (monthly cadence in 2026) must be applied; static export (needed for bundled Capacitor) drops Server Actions, cookies, dynamic routes | Free, MIT | https://react.dev/learn/creating-a-react-app ; https://nextjs.org/docs/app/guides/progressive-web-apps ; https://nextjs.org/docs/app/getting-started/installation ; https://nextjs.org/blog |
| React Router (framework mode, ex-Remix) | Recommended by react.dev; Vite-based; simpler data model | Current major is v8.5.5 (2026-12-16) — churn v7→v8; fewer PWA/push docs; docs site unreachable here | Free | https://react.dev/learn/creating-a-react-app ; https://github.com/remix-run/react-router/releases |
| SvelteKit | Small bundles, adapters for Vercel/Cloudflare/Netlify/static | Not React: smaller ecosystem, Capacitor/Expo-React path lost; agent training data thinner. Latest @sveltejs/kit 3.5.3 (Dec 14). Adapter list UNVERIFIED (svelte.dev blocked) | Free | https://github.com/sveltejs/kit/releases |
| Vite SPA (React) | Simplest output, trivially wraps in Capacitor | You pick routing/data/server yourself; still need a separate backend for API key + cron + push | Free | https://react.dev/learn/creating-a-react-app |

**Pick: Next.js 16.x (App Router).** Best-documented path for exactly this app (PWA + push guide on nextjs.org), first-class on Vercel, recommended by React, agent-oriented tooling. **Risks:** keep up with security releases (`npx next upgrade`); Next 17 in early 2027 (Turbopack-only) — avoid webpack-only plugins.

## 2. Language

| Option | Pros | Cons | Cost | Source |
|---|---|---|---|---|
| **TypeScript** | Default in create-next-app; built-in TS plugin/type checker; catches agent mistakes at build time | Slight setup/strictness overhead | Free; min TS 5.1 | https://nextjs.org/docs/app/getting-started/installation |
| JavaScript | No types to write | Agent errors surface only at runtime; owner can't read code to catch them | Free | same |

**Pick: TypeScript (strict).** Non-programmer owner + AI builder => the compiler is the reviewer. **Risk:** none material.

## 3. Styling / UI

| Option | Pros | Cons | Cost | Source |
|---|---|---|---|---|
| **Tailwind CSS v4** | Default in create-next-app; latest 4.3.5 (2026-11-06); utility classes are what agents write most reliably | Long class strings; v4 config is CSS-first (differs from v3 tutorials) | Free, MIT | https://nextjs.org/docs/app/getting-started/installation ; https://raw.githubusercontent.com/tailwindlabs/tailwindcss/main/CHANGELOG.md |
| **shadcn/ui (on Tailwind)** | Open-source, copy-in components you own/modify (not a dependency lock-in); accessible primitives for dialogs, forms, tabs | Adds Radix-style deps; Tailwind v4 compatibility claim UNVERIFIED (ui.shadcn.com blocked) | Free, MIT | https://raw.githubusercontent.com/shadcn-ui/ui/main/README.md |
| CSS Modules | Built into Next.js, no deps | Agent must design every component from scratch; slower | Free | (Next.js built-in; not re-fetched) |

**Pick: Tailwind v4 + shadcn/ui components** (they are complements, not alternatives). **Risk:** verify shadcn's Tailwind v4 support at setup time.

## 4. Hosting

| Option | Pros | Cons | Cost/limits (free tier) | Source |
|---|---|---|---|---|
| **Vercel Hobby** | Zero-config Next.js; 1M function invocations, 4 CPU-hrs Active CPU, 360 GB-hrs memory, 100 GB transfer /mo; function max **300 s**; waiting on AI responses does **not** count as Active CPU | **Terms: "only ... for your personal or non-commercial use"** (OK for Scar; not if monetised). **Cron: once per day max, fires anywhere within the scheduled UTC hour** — unusable for timed reminders. Over-limit => team paused (503), waits 30 days, no auto-resume. Runtime logs 1 h. Cron Jobs marked legacy -> "Schedules" | $0 | https://vercel.com/legal/terms ; https://vercel.com/docs/plans/hobby ; https://vercel.com/docs/cron-jobs/usage-and-pricing ; https://vercel.com/docs/functions/usage-and-pricing ; https://vercel.com/docs/limits/fair-use-guidelines |
| Cloudflare Workers (Free) | 100k req/day; **Cron Triggers to per-minute granularity, 5 per account**; Next.js runs via "vinext" (Cloudflare's recommended path) or OpenNext; Pages only for static exports | **10 ms CPU per request**, 128 MB memory, 50 subrequests — tight for SSR + Claude streaming (wait time not counted, but rendering is); vinext/OpenNext compatibility gaps; commercial-use terms not stated in docs read | $0; Paid $5/mo min | https://raw.githubusercontent.com/cloudflare/cloudflare-docs/production/src/content/docs/workers/platform/limits.mdx ; .../workers/platform/pricing.mdx ; .../workers/framework-guides/web-apps/nextjs.mdx ; .../workers/configuration/cron-triggers.mdx |
| Netlify Free | Next.js support; scheduled functions | **UNVERIFIED** — all Netlify hosts blocked in this session; limits not checked | UNVERIFIED | — |
| Self-host (VPS / home box) | No platform limits; `next start` | Owner can't operate a server; patching/security burden; not free | VPS cost | https://react.dev/learn/creating-a-react-app (Next deploys to any Node/Docker host) |

**Pick: Vercel Hobby for the app + a separate free scheduler for reminders.** Personal single-user use is within the Hobby terms; limits are far above one user's traffic. Use one daily Vercel cron for the tech-news brief (precision within the hour is fine). For reminders needing minute precision, use a **Cloudflare Workers Cron Trigger** (free, per-minute, 5 per account) that calls a protected Vercel endpoint — the endpoint does the push send. **Risks:** (a) pause-for-30-days if limits are ever exceeded — add rate limiting/auth so bots can't burn invocations; (b) Vercel Cron Jobs are "legacy" and will migrate to "Schedules" (Hobby rules for Schedules not checked); (c) if Scar ever becomes commercial, Hobby is not allowed -> Pro $20/user/mo.

## 5. PWA + push now, native later

| Option | Pros | Cons | Cost | Source |
|---|---|---|---|---|
| **Installable PWA + Web Push** | Works on iOS 16.4+ **for Home Screen web apps only**; **no Apple Developer Program needed**; standard Push API + VAPID (`web-push`), Next.js has a full guide; permission must come from a user tap; Safari revokes permission if a push isn't shown immediately (no silent push); 4 KB payload; allow `*.push.apple.com` | Must "Add to Home Screen" manually (no install prompt on iOS Safari); no background sync guarantees; push needs HTTPS | $0 | https://developer.apple.com/documentation/usernotifications/sending-web-push-notifications-in-web-apps-and-browsers.md ; https://nextjs.org/docs/app/guides/progressive-web-apps ; https://developer.mozilla.org/en-US/docs/Web/API/Push_API ; webkit.org/blog/13878 (blocked; seen via search only) |
| **Capacitor (later)** | Wraps the same web app as a native iOS app; native plugins (push via APNs, local notifications); latest 9.2.0 (2026-12-11) | Needs bundled assets (`webDir` with `index.html`); `server.url` (load live site) is "**not intended for use in production**" => requires Next.js static export or a split client/API, which loses Server Actions etc.; native push needs paid Apple program | Apple Developer Program **$99/yr** for push/TestFlight/App Store; free Personal Team = 3 devices, 7-day profiles | https://raw.githubusercontent.com/ionic-team/capacitor/main/README.md ; https://raw.githubusercontent.com/ionic-team/capacitor-docs/main/docs/main/reference/config.md ; https://github.com/ionic-team/capacitor/releases ; https://developer.apple.com/programs/whats-included/ ; https://developer.apple.com/support/compare-memberships/ |
| React Native / Expo | Truly native UI; react.dev-recommended; free to build | Full UI rewrite (no DOM/Tailwind reuse without extra libs); iOS push credentials need a **paid** Apple account; dev builds | $0 Expo + $99/yr Apple | https://react.dev/learn/creating-a-react-app ; https://raw.githubusercontent.com/expo/expo/main/docs/pages/push-notifications/push-notifications-setup.mdx |

**Pick: PWA + Web Push now; defer native.** It is the only free path to iPhone push. Revisit Capacitor only if a native-only feature is needed (e.g. reliable local alarms, widgets); budget $99/yr then. **Design now for that future:** keep all server logic in Route Handlers (`/api/*`) callable by fetch, not only Server Actions, so a static-export client can reuse them. **Risks:** iOS Home Screen install is a manual step; EU/regional iOS PWA policy and iOS 26 Home Screen behaviour changes reported by third parties only (UNVERIFIED); test push on the real iPhone early.

## 6. Testing

| Option | Pros | Cons | Cost | Source |
|---|---|---|---|---|
| **Vitest** (unit) | Documented Next.js setup; fast; latest stable 5.1.2 | Async Server Components not fully supported by unit tools — Next recommends E2E for those | Free | https://nextjs.org/docs/app/guides/testing ; https://github.com/vitest-dev/vitest/releases |
| **Playwright** (E2E) | Documented Next.js setup; ships **WebKit** (27.2 in v1.66.1, Dec 18) => closest automated check of iPhone Safari | Browser downloads in CI; WebKit != real iOS (push/install can't be tested) | Free | https://nextjs.org/docs/app/guides/testing ; https://github.com/microsoft/playwright/releases |
| Jest / Cypress | Also documented by Next.js | Slower/heavier; redundant with the above | Free | https://nextjs.org/docs/app/guides/testing |

**Pick: Vitest + Playwright (incl. WebKit project).** **Risk:** push + Home Screen install need a manual on-device checklist.

---

## Summary of picks
Next.js 16.x App Router · TypeScript strict · Tailwind v4 + shadcn/ui · Vercel Hobby (+ Cloudflare Workers cron for minute-precise reminders) · PWA + Web Push (Capacitor later, $99/yr) · Vitest + Playwright.

## Top risks
1. Vercel Hobby cron is daily-only, ±1 h — reminders need an external scheduler.
2. Hobby over-limit => 30-day pause; protect endpoints.
3. Hobby = personal/non-commercial only.
4. Capacitor production needs bundled static assets — incompatible with server-only Next features; keep APIs as Route Handlers.
5. Next.js security-release cadence; Next 17 (Turbopack-only) early 2027.
6. Unverified items: Netlify limits, shadcn Tailwind v4 claim, SvelteKit adapters, iOS 26 PWA changes.
