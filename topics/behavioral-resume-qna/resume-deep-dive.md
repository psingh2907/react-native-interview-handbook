# Resume Deep-Dive: Likely Interviewer Questions

## Metadata

- Difficulty: Varies (technical deep-dive to behavioral)
- Experience Level: 5 years, Senior React Native Developer
- Last Updated: 2026-08-07
- Source: Direct analysis of Praveen_RN_5YR.pdf

## How to use this file

Every bullet on your resume is a hook an interviewer can pull on. This file walks company-by-company through the claims you've made and the questions they invite, plus the cross-cutting and behavioral questions your specific timeline will trigger. Where I know enough from the resume to draft an answer angle, I have. Where only you know the real detail, I've marked it `[FILL IN]` — fill those in before an interview, because a vague answer to a follow-up on your own resume bullet is the fastest way to lose credibility.

---

# Part 1 — Company-by-company technical grill

## Delightree (Mar 2026 – Jul 2026, 5 months)

### Q1. Walk me through the offline-first audit and checklist system you built. What happens end-to-end when a field user completes an audit with no connectivity?

**What they're probing:** whether "offline-first" on your resume is a real architecture or a buzzword.

**Answer angle:** describe the write path (form state → local write via AsyncStorage → queued as a pending sync item), what the queue data structure looked like, how photo/media capture was handled (stored as local URIs vs blobs, when upload was triggered), conflict resolution when the same record is edited on two devices, and what happens on reconnect (retry strategy, backoff, partial failure handling).

**Follow-ups to expect:**
- Why AsyncStorage and not MMKV or SQLite/WatermelonDB for a queued-sync use case?
- How did you handle a photo upload that failed halfway through a batch sync?
- What if the app was killed mid-sync — did you lose the queue?

`[FILL IN: your actual queue implementation, retry/backoff strategy, and any data-loss edge case you hit in production]`

### Q2. You said you resolved scroll jank by migrating to FlashList and restructuring component state. What was actually causing the jank, and how did you diagnose it before jumping to a fix?

**Answer angle:** name the profiling tool (Flipper/React DevTools Profiler/Hermes sampling profiler), what you saw (excessive re-renders per row, unkeyed or unstable list items, heavy inline functions/objects recreated per render, `FlatList` recycling behavior vs `FlashList`'s cell recycling), and the specific state restructuring (lifting state up vs down, memoizing row components, moving derived state out of render).

**Follow-ups to expect:**
- Why does FlashList perform better than FlatList architecturally (estimated item size, recycling pool)?
- What's a case where FlashList would *not* help?
- How do you measure "resolved" — FPS counter, dropped frames, TTI?

`[FILL IN: the actual profiling data / before-after FPS numbers if you have them]`

### Q3. Tell me about Argent — you list it as automating on-device QA and visual regression. What is it, and what specifically did you build or configure?

**Answer angle:** be ready to explain this is not a widely-known off-the-shelf tool name to most interviewers, so you'll likely need to describe it from scratch: what it drives (iOS simulators/Android emulators), how OCR-aware screenshot diffing avoids false positives from font rendering/anti-aliasing, and how React render profiling was wired into the dev loop (pre-commit, CI, or manual).

**Follow-ups to expect:**
- How is this different from Detox or Maestro?
- What's a false positive you had to tune out of the visual diffing?
- Did this replace manual QA, or supplement it?

`[FILL IN: is Argent an internal tool, a third-party product, or something you built? Interviewers will ask this directly — have a one-line, confident answer ready]`

### Q4. "AI-powered SOP search with role-, location-, and permission-scoped content delivery" — where does the AI part actually live, and where does the permission scoping happen?

**Answer angle:** clarify whether ranking/search is AI-driven (embeddings/semantic search) or the "AI-powered" label refers to something else (e.g., an LLM summarizing SOPs), and whether scoping is enforced client-side (dangerous, easily bypassed) or server-side (correct — client only renders what the API already filtered).

**Follow-ups to expect:**
- If scoping was server-side, what did the client do with a 403 vs an empty result set?
- How did debouncing interact with response caching — did you ever serve a stale cached result for a query the user had already changed?

`[FILL IN: actual search backend — was there a vector DB / LLM involved, or was "AI-powered" marketing language for existing search]`

### Q5. Only five months at Delightree — what's the story there?

This will be asked, directly or indirectly. See Part 3 (Red-flag questions) for how to frame it.

---

## upGrad (Jan 2025 – Feb 2026, ~13 months)

### Q6. You "architected and scaled" the learning app for a global learner base. What did "architected" mean concretely — were you the sole/lead architect, or contributing to an existing architecture?

**Answer angle:** be precise here. "Architected and scaled" is a strong claim; interviewers will test whether you can defend ownership. Be ready to name what existed before you and what you introduced or changed.

`[FILL IN: your actual scope — greenfield vs existing codebase, team size, your specific ownership]`

### Q7. Walk me through the Brightcove Video SDK integration. Why does adaptive-bitrate streaming need native bridging at all instead of a JS video library?

**Answer angle:** Brightcove's SDK is native-only (Swift/Kotlin), so you wrote or used native modules to expose player controls, buffering/bitrate events, and playback state to JS. Explain the bridge surface: what methods/events crossed the JS↔native boundary, how you handled player lifecycle (backgrounding, orientation change, PiP if applicable), and how adaptive bitrate switching surfaced to the JS layer (or whether it was entirely native-managed and JS just requested play/pause/seek).

**Follow-ups to expect:**
- Old bridge or JSI-based communication for this module?
- How did you handle a native player crash without crashing the whole RN app?
- Did you build this on the old architecture or New Architecture (Fabric/TurboModules)? (Given your dates, likely old NativeModules — be honest if so, since your resume elsewhere emphasizes New Architecture expertise.)

`[FILL IN: old bridge vs TurboModule, and how player events were surfaced to JS]`

### Q8. Offline course downloads with background download queueing and encrypted local storage — what encryption, and what was the threat model?

**Answer angle:** name the actual mechanism (e.g., iOS Data Protection / Keychain-wrapped key, Android EncryptedSharedPreferences or Keystore-backed key, or a custom AES layer over downloaded files). Explain why background downloads needed platform-specific handling (iOS background URLSession vs Android WorkManager/foreground service) since JS timers don't survive backgrounding reliably.

**Follow-ups to expect:**
- What happens if the app is force-quit mid-download?
- How did you prevent a downloaded, DRM-sensitive video from being extracted from the device's filesystem?

`[FILL IN: actual encryption scheme and background download mechanism per platform]`

### Q9. You reduced release cycle time by 40% through Fastlane/GitHub Actions. 40% of what baseline, and what specifically got automated?

Interviewers drill resume percentages relentlessly — see Part 2 for how to defend metrics in general. Here specifically: what was the manual process before (manual archive/upload, manual TestFlight distribution, manual version bumping), and what Fastlane lanes replaced it.

`[FILL IN: the before/after release process, and how "40%" was actually measured — calendar time? number of manual steps? person-hours?]`

---

## Invia Pvt Ltd (Nov 2024 – Jan 2025, 3 months)

### Q10. This is your shortest stint — three months, one bullet point on the resume. What happened?

Be ready for this to be asked plainly. A three-month tenure with minimal detail reads as either a bad fit found quickly, a contract role, or a layoff/company issue. Whatever it is, have one honest, brief, non-defensive sentence ready — see Part 3.

### Q11. "Real-time visibility into data usage, billing insights, and threshold alerts" — how was "real-time" implemented? Polling, WebSockets, push notifications?

`[FILL IN: the actual mechanism — this is a specific enough claim that "I don't fully remember, it was a short project" is a believable but weak answer; try to recall at least the transport mechanism]`

---

## Gojoko Technologies (Aug 2023 – Sep 2024, ~13 months)

### Q12. You improved API response times by 30% via optimized caching and normalized state management with Apollo Client. Explain the normalization — what did the cache shape look like, and what bug were you fixing?

**Answer angle:** Apollo's normalized cache stores entities by `__typename:id`. Explain a concrete before/after: e.g., before, the same transaction object was fetched and stored separately per query (list view vs detail view), causing duplicate network calls and stale-data bugs when one view updated and another didn't reflect it; after normalization, both queries read from the same cache entry, and you configured `typePolicies`/field policies to merge correctly.

**Follow-ups to expect:**
- What's a normalization pitfall — an entity type without a stable `id` field?
- How did you handle cache invalidation after a mutation (refetch queries, optimistic response, manual cache write)?
- Was "30% faster" about network round-trips avoided, or actual server latency improvement?

`[FILL IN: whether the 30% was client-perceived (cache hits avoiding network) or actual backend latency — these are very different claims and you should know which one you're making]`

### Q13. Visa API integration and 3-D Secure — walk me through the payment flow. Where did the card data ever touch your React Native app's JS layer?

**This is a critical security question for a fintech app.** The correct answer is: ideally, raw card PAN/CVV never touches your JS bundle at all — it should go through a native SDK or a hosted/tokenized field (Visa/PCI-compliant SDK) so your app never handles raw card data, only tokens. If your implementation did handle raw card data in JS at any point, be ready to explain the compensating controls (PCI-DSS scope, encryption in transit, no logging/storage).

**Follow-ups to expect:**
- How did 3-D Secure's redirect/challenge flow work inside a native mobile app — WebView, native SDK challenge UI?
- What PCI-DSS scope did your app fall under?

`[FILL IN: exact card-data flow — this is the single question in your whole resume most likely to be scrutinized hardest if you're interviewing for another fintech role]`

### Q14. OWASP Mobile Top 10 — name three specific risks you mitigated and how, not just the category names.

**Answer angle:** be ready with specifics, not the checklist. E.g.:
- **M2 (Insecure Data Storage):** Keychain (iOS) / Keystore-backed encryption (Android) instead of AsyncStorage for tokens/secrets.
- **M3 (Insecure Communication):** certificate/SSL pinning — name the library (`react-native-ssl-pinning`, TrustKit, or a native implementation) and how you handled pin rotation without bricking the app on cert renewal.
- **M9 (Reverse Engineering):** Hermes bytecode as a baseline obfuscation layer, plus whether you added anything beyond that (ProGuard/R8 rules on Android).

**Follow-ups to expect:**
- How do you test that certificate pinning actually works (and doesn't silently fail open)?
- What's your process when the pinned certificate needs to rotate before an app store release goes out?

`[FILL IN: your actual pinning library/implementation and rotation process]`

---

## Webmobril Technologies (Sep 2021 – Aug 2023)

### Q15. Stripe integration — saved cards and refund flows. How did you avoid ever storing a raw card number, and where did the refund logic live (client or server)?

**Answer angle:** Stripe's SDK/Elements or `react-native-stripe-sdk` tokenizes card data client-side so raw PAN never hits your server or app storage; refunds should be a server-authorized operation (client never has the API secret key to issue a refund directly) — the client at most triggers a request to your backend, which calls Stripe's refund API.

`[FILL IN: which Stripe RN SDK you used, and confirm refund logic was server-side]`

### Q16. NFC authentication and device communication through custom native modules in Kotlin — describe the actual bridge. What NFC APIs were you calling on the Android side, and how did data cross into JS?

**Answer angle:** Android NFC (`NfcAdapter`, `Ndef`/`IsoDep` tag technologies depending on the tag type), a native module exposing methods like `startNfcSession`/`readTag` to JS, and how tag-read events were emitted back (`RCTDeviceEventEmitter` on old bridge, or a JSI-based emitter if this was later work). Also worth noting: NFC on iOS (Core NFC) has much tighter restrictions — clarify if this was Android-only.

**Follow-ups to expect:**
- Was this the legacy bridge or JSI? (Given the 2021-2023 timeframe, almost certainly legacy `NativeModules`/`NativeEventEmitter` — say so plainly.)
- How did you handle a tag read timing out or a malformed NDEF payload?

`[FILL IN: was this iOS + Android or Android-only, and confirm bridge type]`

### Q17. BLE device communication for IoT — which library, and how did you handle BLE's notoriously flaky connection lifecycle (disconnects, reconnection, permission prompts across Android versions)?

**Answer angle:** name the library (`react-native-ble-plx` is the common choice), and speak to Android's runtime permission changes across versions (`ACCESS_FINE_LOCATION` historically required for BLE scanning, `BLUETOOTH_SCAN`/`BLUETOOTH_CONNECT` on Android 12+), plus reconnection/retry strategy and how characteristic read/write and notifications were modeled in JS.

`[FILL IN: BLE library used and how you handled Android 12+ permission changes if this predates or postdates that]`

### Q18. "8–10 production applications" across e-commerce, NFC, and IoT in under two years, one company — that's a high shipping cadence. Were these parallel, sequential, and how large were the teams?

`[FILL IN: team size and whether these were concurrent contracts/client projects or sequential]`

---

# Part 2 — Defending your metrics

You have three headline numbers: **40% release cycle reduction**, **30% API response time improvement**, and **150+ franchise brands served**. Any of these can be — and likely will be — challenged directly with "how did you measure that?" A number without a measurement method sounds invented. For each, be ready to state:

1. The baseline (what was the "before" state, and how do you know its value).
2. The measurement method (a dashboard, manual timing, a specific metric like CI pipeline duration or Apollo DevTools network waterfall).
3. Whether it was your solo contribution or a team effort you contributed to (own this honestly — "I led/contributed to a change that reduced X" is more credible than implying solo authorship of a team win).

`[FILL IN for each of the three metrics above]`

---

# Part 3 — Red-flag questions your timeline will trigger

Your work history has a pattern an experienced interviewer will notice within seconds: five companies in five years, with two stints under six months (Invia: 3 months, Delightree: 5 months so far). This is not disqualifying, but it will be asked about, and dodging it looks worse than answering it directly.

### Q19. "I see several short stints in the last two years — Invia for three months, and you've been at Delightree five months. What's going on?"

**How to approach this, not what to say verbatim (only you know the real reasons):** lead with the factual, neutral reason first (layoff, contract role that ended, company instability, mutual fit issue, acquisition/restructuring) in one sentence, without editorializing or blaming former employers. Avoid vague language like "it wasn't the right fit" repeated across multiple roles — if that's said twice, the interviewer will conclude the common denominator is you, so be specific about what was different each time. If you're currently at Delightree and interviewing after 5 months, be ready for "are you currently employed?" and "does your current employer know you're interviewing?"

`[FILL IN: the real reason for the Invia stint, and your honest framing for why you're looking again after 5 months at Delightree]`

### Q20. You had a 2017–2021 gap between your degree and your first full-time developer role, described as competitive exam prep followed by self-directed learning. Walk me through that transition.

This is actually a strong story if told with specifics — self-taught into a first dev job is a good signal of initiative — but "self-directed training" alone invites "training how, and how do I know you were actually learning and not just saying that." Be ready with: what you actually built during that period (personal projects, freeCodeCamp/course completions, a portfolio, open-source contributions, freelance work), and how you validated your own progress before applying for jobs.

`[FILL IN: what you actually did 2017–2021 — specific projects, courses, or milestones. This is your origin story; it deserves a real, specific answer, not a summary]`

### Q21. Your resume lists an unusually heavy AI-tooling section — Claude Code, Cursor, Copilot, MCP, "Argent," "Callstack React Native agent skills," AI-driven code review. Some interviewers will be impressed; others will be skeptical this is resume-padding on a trend. Be ready to distinguish real usage from listed-because-trendy.

**Answer angle:** have one concrete story ready — a specific bug or feature where an AI tool materially changed your workflow (not "it helps me code faster" generically), and be honest about where you *don't* trust AI output (e.g., security-sensitive code, native bridging code, anything touching payments) given your fintech background. This combination — heavy AI tool usage plus fintech security work — is exactly the kind of contrast a sharp interviewer will pull on: "you handled Visa payment integrations and OWASP hardening — how much of that involved AI-generated code, and how did you validate it?"

`[FILL IN: a specific, real AI-assisted-dev story, and your actual policy on AI-generated code in security-sensitive paths]`

---

# Part 4 — Cross-project architecture questions

### Q22. Across five companies you've used Redux, Redux Toolkit, Zustand, Context API, and TanStack Query. Walk me through how you'd decide which one to reach for on a new project today, using two of your real projects as contrasting examples.

`[FILL IN: pick two — e.g., Gojoko's Apollo normalized cache vs Delightree's likely simpler local state — and explain the actual decision factors: server-state vs client-state, team size, existing conventions]`

### Q23. You've done offline-first three different ways across your career (Delightree's queued audit sync, upGrad's encrypted course downloads, implicitly others). If you were designing a general-purpose offline-first layer today, what would you standardize?

This is a system-design-flavored question testing whether you've actually synthesized lessons across projects or just executed each in isolation. Good answer shape: a shared sync-queue abstraction, conflict resolution strategy (last-write-wins vs vector clocks vs server-authoritative merge), and a storage layer choice (SQLite/WatermelonDB over AsyncStorage past a certain complexity threshold) — and be honest about where AsyncStorage was "good enough" vs where it wasn't.

### Q24. You bridged native modules in both Swift and Kotlin across multiple companies, spanning both the legacy bridge era (2021-2023 work) and New Architecture (recent). What's actually different about writing a native module today vs when you started?

Good place to demonstrate real before/after understanding: legacy `NativeModules`/`RCTBridgeModule` with async JSON-serialized calls and manual `NativeEventEmitter` events, vs TurboModules with Codegen-generated specs, JSI-based synchronous calls where needed, and lazy loading. This connects directly to the `topics/architecture/react-native-new-architecture.md` file already in this repo — review that file alongside this question.

---

# Part 5 — Standard behavioral (STAR) prompts tied to this resume

For each, prepare a 60–90 second STAR-format answer (Situation, Task, Action, Result) using a real project above.

- Tell me about a time you disagreed with a technical decision on your team. What did you do?
- Tell me about the hardest bug you've debugged in a native module — how did you isolate it across the JS/native boundary?
- Tell me about a time a release went wrong in production. What happened, and what changed in your process afterward?
- Your "Code Conqueror," "Amplifi Star Value," and "Best Team" awards — pick one and tell me the specific work behind it, not just that you received it.
- Tell me about a time you had to make a performance-vs-deadline tradeoff.
- Why are you looking to leave your current role after five months?

`[FILL IN each with a specific real example before your next interview — generic STAR answers are easy for an experienced interviewer to spot]`
