# react-native-interview-handbook — Roadmap

Status snapshot as of 2026-08-07. **The full planned structure is now complete** — every section below is done. This file is kept as a build log / status tracker; `README.md` is now the actual index to use day-to-day.

## What exists today

| Path | Status |
|---|---|
| `topics/architecture/react-native-new-architecture.md` | Done (17 Q&A, deep-dive style) |
| `topics/performance/flatlist-performance.md` | Done (large, needs a skim to confirm depth) |
| `topics/behavioral-resume-qna/resume-deep-dive.md` | Done — company-by-company grill questions, metric-defense prep, red-flag/tenure questions, cross-project architecture questions, STAR bank. Has `[FILL IN]` markers you need to complete with real specifics before an interview. |
| `topics/android-native/android-native-internals.md` | Done (15 Q&A) |
| `topics/ios-native/ios-native-internals.md` | Done (15 Q&A) |
| `topics/microfrontends/microfrontends-react-native.md` | Done (11 Q&A, web-researched) |
| `topics/javascript/javascript-fundamentals.md` | Done (14 Q&A) |
| `topics/javascript/js-output-based-questions.md` | Done (15 output-prediction snippets) |
| `topics/javascript/js-coding-problems.md` | Done (23 coding problems) |
| `topics/react/react-core-concepts.md` | Done (21 Q&A) |
| `topics/react/react-scenario-questions.md` | Done (18 practical/code questions) |
| `topics/typescript/typescript-fundamentals.md` | Done (15 Q&A, web-researched) |
| `topics/fundamentals/react-native-fundamentals.md` | Done (8 Q&A, web-researched) |
| `topics/navigation/react-navigation.md` | Done (6 Q&A, web-researched) |
| `topics/networking/networking-offline.md` | Done (6 Q&A, web-researched) |
| `topics/state-management/state-management.md` | Done (5 Q&A, web-researched) |
| `topics/animations/animations-gestures.md` | Done (5 Q&A, web-researched) |
| `topics/native-modules/native-modules.md` | Done (5 Q&A, web-researched) |
| `topics/security/mobile-security.md` | Done (5 Q&A, web-researched) |
| `topics/testing/rn-testing.md` | Done (5 Q&A, web-researched) |
| `topics/build-deployment/build-deployment.md` | Done (5 Q&A, web-researched, new section) |
| `topics/node/nodejs-fundamentals.md` | Done (6 Q&A, web-researched) |
| `system-design/mobile-system-design.md` | Done (6 Q&A, web-researched) |
| `coding-questions/build-from-scratch.md` | Done (9 implementations, web-researched) |
| `resources/curated-resources.md` | Done — Callstack deep-dive reading list (incl. your two suggested articles), consolidated source list per topic, official docs, glossary |
| `README.md` | Done — full index grouped by theme + "how to use this before an interview" guide |

The one finished file (`react-native-new-architecture.md`) is a good template: Metadata block → Q → Short Answer → Deep Explanation → Follow-up/Cross Questions. Recommend reusing that format for every topic so the whole handbook feels consistent.

## Proposed full structure

Grouped by theme, roughly in the order a React Native interview loop actually tests them (JS/TS fundamentals → React → RN core → RN advanced/architecture → native platform internals → systems/infra → behavioral).

### 1. Language fundamentals
- `topics/javascript/javascript-fundamentals.md` — **Done.** 14 Q&A (follow-up answers inline): closures & the classic `var`/`let` loop bug, event loop/microtask vs macrotask ordering, prototype chain vs `class` sugar, `this` binding rules, what `await` desugars to, `Promise.all`/`allSettled`/`race`/`any`, GC & leak patterns, hoisting/TDZ, `==` vs `===` coercion, CommonJS vs ESM & tree-shaking, why destructuring/spread cost re-renders in FlatList rows, debounce/throttle implementation, WeakMap/WeakSet, currying.
- `topics/javascript/js-output-based-questions.md` — **Done.** 15 "predict the output" snippets: coercion with `+`, `==` vs `===` falsy quirks, operator precedence/comma operator, hoisting (`var`/`let`/function decl vs expr), closures in loops (`var` vs `let`), microtask vs macrotask ordering (single and chained), `this` binding across method/arrow/detached calls, `this` inside `setTimeout`, sparse arrays & `.map`/`.filter` skipping holes, object key stringification, shallow `Object.freeze`, default-parameter TDZ, `finally` overriding `return`, async/await ordering.
- `topics/javascript/js-coding-problems.md` — **Done.** 23 problems with solutions + complexity notes: dedupe, find evens, palindrome check, factorial (iterative/recursive), longest word, max without `Math.max`, prime check, string reverse, Fibonacci (naive/memoized/iterative), longest run of 1s, merge sorted arrays, anagram check (two approaches), dedupe objects by key, largest nested element, char frequency, quicksort asc/desc, reverse word order vs reverse each word, flatten nested array, unflatten dot-notation object, product-of-next-two, second largest, two-sum, run-length encoding.
- `topics/typescript/typescript-fundamentals.md` — **Done.** 15 Q&A, grounded in live web research (GreatFrontEnd's 2026 senior TS interview guide + a current 2026 TS cheat sheet — see sources at the bottom of the file): `interface` vs `type`, `unknown` vs `any`, structural vs nominal typing, generics + `keyof`/indexed access, discriminated unions + exhaustiveness checking, type narrowing mechanisms, all the core utility types (and how to reimplement them), mapped/conditional types + `infer`, declaration merging, `satisfies`, template literal types, `never` vs `void`, branded types, `strictNullChecks`, function overloads.

### 2. React core
- `topics/react/react-core-concepts.md` — **Done.** 21 Q&A: Virtual DOM & why it exists, JSX compilation, state vs props, class lifecycle → `useEffect` mapping, `useMemo`, `useMemo` vs `useCallback`, `useReducer` vs `useState`, keys & why index-as-key breaks, `React.memo` vs `PureComponent`, controlled vs uncontrolled inputs, refs & `forwardRef`, error boundaries, HOCs vs hooks, `Suspense`/`React.lazy` code splitting, custom hooks & rules of hooks, Context API vs state libraries, Strict Mode, Portals, `useEffect` vs `useLayoutEffect`, CSR vs SSR & hydration, protected routes.
- `topics/react/react-scenario-questions.md` — **Done.** 18 practical "write a component that..." questions with code: parent-child communication, debouncing, API fetch with loading/error state, cascading dropdowns, `dangerouslySetInnerHTML` + sanitization, immutable array updates, imperative focus via ref, countdown timer, client-side filtering, controlled radio group, class-based error boundary, `useState` vs `useReducer` counter, force-update escape hatch, `useCallback` + `React.memo` combo, theme switcher via Context, custom `useFetch` hook, file upload with progress, `AbortController` request cancellation.

### 3. React Native core
- `topics/fundamentals/react-native-fundamentals.md` — **Done.** 8 Q&A, web-researched (2026 sources): RN vs React rendering model, why `StyleSheet.create()` still matters post-bridge, the 3 ways to write platform-specific code, AsyncStorage vs SQLite/WatermelonDB vs Keychain, Metro + Hermes bytecode precompilation and its startup-time impact, Expo vs bare RN in the dev-client era, ScrollView vs FlatList, controlled vs uncontrolled TextInput.
- `topics/navigation/react-navigation.md` — **Done.** 6 Q&A, web-researched: React Navigation vs Wix react-native-navigation (JS-rendered vs native-rendered navigation), deep linking config and Universal/App Links, stack/tab/drawer UX reasoning and nesting, typed navigation via declaration merging, `navigate`/`push`/`replace` semantics, Expo Router as the file-based alternative.
- `topics/networking/networking-offline.md` — **Done.** 6 Q&A, web-researched: fetch vs axios (timeout/interceptors), what "offline-first" actually means architecturally, conflict resolution strategies (last-write-wins vs field-level merge vs manual resolution) and sync-queue idempotency, NetInfo and its reachability pitfalls, websocket/chat architecture with optimistic updates, React Query's role alongside offline-first persistence.
- `topics/state-management/state-management.md` — **Done.** 5 Q&A, web-researched: the actual decision framework (Context → Zustand → Redux Toolkit → React Query for server state), how Zustand's selector subscriptions avoid Context's re-render-everything problem, what RTK actually adds over classic Redux, Jotai/Recoil's atomic model vs single-store, RN-specific considerations (persistence via AsyncStorage/MMKV, mobile re-render cost).
- `topics/animations/animations-gestures.md` — **Done.** 5 Q&A, web-researched: `Animated` + `useNativeDriver`'s layout-property limitation, Reanimated 3's worklet/UI-thread execution model and shared values not being React state, Gesture Handler + Reanimated pairing for gesture-driven UI, `LayoutAnimation`'s convenience-vs-control tradeoff, a composed "build a bottom sheet" answer tying all four together.
- `topics/native-modules/native-modules.md` — **Done.** 5 Q&A, web-researched: legacy bridge modules vs TurboModules workflow (spec-first + Codegen vs no compile-time contract), why TurboModules are lazily loaded and the startup-time impact, the large-integer JS-native precision problem and the string-boundary fix, Promise vs callback vs event-emitter API design decision, the iOS/Android native module threading model and main-thread UI requirements.

### 4. RN advanced / architecture (your strongest section already)
- `topics/architecture/` — expand beyond the current file: Old Bridge vs New Architecture recap, Codegen deep dive, migration case studies
- `topics/performance/` — expand: Hermes profiling, bundle size, startup time, memory leaks, JS thread vs UI thread bottlenecks (FlatList file already covers list perf)
- `topics/security/mobile-security.md` — **Done.** 5 Q&A, web-researched (2026 sources): why AsyncStorage is disqualified for sensitive data (Keychain/Keystore instead), SSL/certificate pinning and its real operational cost/failure modes, OWASP Mobile Top 10 as it applies to RN specifically (JS bundle extraction, hardcoded secrets), OAuth 2.0 + PKCE and why it's the current mobile auth standard, jailbreak/root detection's honest limits.
- `topics/testing/rn-testing.md` — **Done.** 5 Q&A, web-researched: the 70/20/10 testing pyramid and why that shape, Jest unit tests vs RNTL's "behavior not implementation" philosophy, Detox (gray-box) vs Maestro (black-box/YAML) — including how the 2026 consensus shifted from Detox-only, snapshot testing's real value and common over-reliance failure mode, what has to be mocked for hooks/native modules/navigation/global state in tests.
- `topics/build-deployment/build-deployment.md` — **Done** *(new folder — not on the original roadmap draft, added for release/deployment interview coverage)*. 5 Q&A, web-researched: OTA updates' hard JS-only boundary (and the exact New Architecture rule for what still requires a native release), **CodePush/App Center's March 2025 retirement and EAS Update as the current alternative** — a dated fact worth knowing explicitly, a pragmatic CI/CD tool division (GitHub Actions / EAS Build / EAS Submit / Fastlane), the real app store release process and its metadata/timing gotchas, app size optimization levers (Hermes, AAB, dependency auditing).

### 5. Native platform internals *(new — you flagged this as a gap)*
- `topics/android-native/android-native-internals.md` — **Done.** 15 Q&A: startup sequence, Activity lifecycle, ANRs, RN's threading model on Android, JVM/ART, JNI and how it relates to JSI/the bridge, Gradle build variants/flavors, APK vs AAB, background execution limits (Doze/WorkManager — ties to your offline-sync work), native vs managed heap leaks (ties to your BLE/NFC work), runtime permissions (BLE on Android 12+), Fabric's Shadow Tree vs Android's View pipeline, SoLoader, native module Promise threading, startup optimization.
- `topics/ios-native/ios-native-internals.md` — **Done.** 15 Q&A: startup sequence, AppDelegate/SceneDelegate/RCTRootView lifecycle, ARC & retain cycles, GCD threading, Objective-C↔Swift interop for native modules, how JSI crosses via Objective-C++ (vs Android's JNI), RunLoop, no-GC memory debugging, Keychain & cert pinning (ties to your Gojoko fintech work), background URLSession/BGTaskScheduler (vs Android WorkManager, ties to your upGrad downloads work), static vs dynamic frameworks, code signing/provisioning profiles, Core NFC's iOS restrictions (vs your Android NFC work), push notifications via APNs, launch-time optimization.

### 6. Systems & architecture at scale
- `topics/microfrontends/microfrontends-react-native.md` — **Done.** 11 Q&A: host/remote model and the native-binary boundary that makes mobile federation different from web, Module Federation vs your CodePush/OTA experience, Re.Pack/Rspack, when to use packages vs code splitting vs Module Federation (and how to push back if a team reaches for it wrongly), new failure modes (fallback UI, rollback, monitoring), strict version alignment, when it's a good fit vs an anti-pattern, a rollout plan for a first remote, the Teamworks case study (7 mini-apps, 1-2 days → 10 min lead time), super app/WeChat comparison, testing strategy.
- `topics/node/nodejs-fundamentals.md` — **Done.** 6 Q&A, web-researched (2026 sources, including a detailed production BFF-pattern guide): event loop phases and the `setImmediate` vs `setTimeout(fn,0)` ordering gotcha, streams and backpressure (`.pipe()`/`pipeline()`), Express vs Fastify vs NestJS decision framework, JWT/refresh-token auth pattern and why JWTs can't be cheaply revoked, REST vs GraphQL specifically framed around mobile round-trip/payload cost, and a deep section on the BFF pattern — why it's directly relevant to an RN career (client teams increasingly own their own BFF), the "no business logic in the BFF" rule, edge auth token exchange, and the "one BFF for web and mobile" anti-pattern.
- `system-design/mobile-system-design.md` — **Done.** 6 Q&A, web-researched (2026 sources): the standard mobile system design approach framework (clarify → estimate scale → sketch architecture → deep-dive), plus 5 full worked designs — offline-first architecture (ties to `topics/networking/`), a real-time chat app (WebSocket + message queue + presence + durable store), an image feed with layered memory/disk caching and CDN delivery, a push notification pipeline (device token lifecycle, fan-out via queue, foreground/background/killed handling), and an infinite-scroll feed (cursor vs offset pagination, ties to `topics/performance/flatlist-performance.md`).

### 7. Practice & meta
- `coding-questions/build-from-scratch.md` — **Done.** 9 "implement it live" machine-coding questions, web-researched (2026 sources): `debounce` with leading/trailing edges, `throttle` (and why it's wrong for search-as-you-type), `Promise.all` from scratch, a concurrency-limited promise pool, `curry`, `deepClone` with circular-reference handling, an `EventEmitter` (on/off/emit/once), `memoize` with LRU eviction (exploiting `Map`'s insertion-order guarantee), and a minimal `useState` demonstrating the hook call-order-indexing mechanism referenced elsewhere in the repo.
- `resources/curated-resources.md` — **Done.** Organized by topic section: a dedicated Callstack deep-dive reading list (microfrontends/super apps, typed React Navigation hooks, deep links, New Architecture, Node-API, Hermes startup perf, monorepos — including the two articles you specifically pointed to), the consolidated source list already cited individually in every other file, official docs links for every major library used in this repo, and a glossary of recurring terms (JSI, Fabric, TurboModules, Codegen, worklet, Hermes, BFF, Module Federation, discriminated union, optimistic update).
- `topics/behavioral-resume-qna/resume-deep-dive.md` — **Done** (built earlier). Company-by-company grill questions, metric-defense prep, red-flag/tenure questions, cross-project architecture questions, STAR bank.
- `README.md` — **Done.** Full index grouped by theme, a "how to use this before an interview" guide (week / day / hour-before variants), and an honest per-file confidence/sourcing summary.

## Status: complete

Every section originally planned is done, plus one addition (`topics/build-deployment/`) that wasn't on the initial draft but earned its place for release/deployment interview coverage. Remaining maintenance items are on you, not on the build:

1. **Fill in the resume file.** `topics/behavioral-resume-qna/resume-deep-dive.md` still has `[FILL IN]` markers — real numbers, real reasons for the short stints — that only you can complete.
2. **Spot-check anything load-bearing.** Most files are grounded in live 2026 web research with sources cited, but `topics/architecture/` and `topics/performance/` predate this build and haven't been independently re-verified — worth a skim against current docs if you're relying on specific claims there.
3. **Keep it current.** RN, TypeScript, and the broader ecosystem move fast (this repo itself flagged one already-stale fact — CodePush/App Center's March 2025 retirement — that older material would have gotten wrong). Worth a re-check of anything version-specific every few months.
