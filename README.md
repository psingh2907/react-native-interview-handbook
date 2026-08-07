# React Native Interview Handbook

A complete, opinionated interview-prep reference for a React Native developer — covering JavaScript/TypeScript fundamentals, React, React Native core and advanced architecture, native platform internals (Android/iOS), microfrontends, Node.js/BFF, mobile system design, and resume-specific behavioral prep.

Every topic file follows the same format: **Short Answer → Deep Explanation → Follow-up/Cross Questions** (with inline short answers to the follow-ups), so you can skim for a quick refresher or read deep when you have time. Most sections are grounded in live 2026 web research rather than written from memory alone — each file's header states exactly what was researched and links the sources; check `resources/curated-resources.md` for the consolidated list.

See `ROADMAP.md` for the full build history and status of every section.

---

## How to use this before an interview

**If you have a week:** read every file once, top to bottom, in the order below — it's structured to build on itself (JS/TS → React → RN core → RN advanced → native internals → systems/infra → behavioral). Don't skip the Follow-up sections; that's where interviewers actually probe.

**If you have a day:** run `topics/question-bank/` — ~245 rapid-fire questions built exactly for this. Anything you can't answer in one sentence is a gap; go read the matching deep-dive file. Then fill in any remaining `[FILL IN]` markers in `topics/behavioral-resume-qna/resume-deep-dive.md` with real numbers/specifics — that file is the one place a generic answer visibly fails.

**If you have an hour before the call:** re-read `topics/architecture/react-native-new-architecture.md`, `topics/performance/flatlist-performance.md`, and whichever native-internals file (Android/iOS) matches the role — these are consistently the highest-density, most-probed sections for a mid-to-senior RN interview. Then skim your resume file's metric-defense and red-flag sections once more.

**For a system design round specifically:** read `system-design/mobile-system-design.md` Q0 (the approach framework) closely — the framework matters more than memorizing any one worked design, since the interviewer's actual prompt will differ from all five examples here.

---

## 1. Language fundamentals

- [`topics/javascript/javascript-fundamentals.md`](topics/javascript/javascript-fundamentals.md) — closures, event loop, prototypes, `this`, async/await, Promise combinators, GC/leaks, hoisting/TDZ, `==` vs `===`, modules, debounce/throttle, WeakMap/WeakSet, currying
- [`topics/javascript/js-output-based-questions.md`](topics/javascript/js-output-based-questions.md) — "predict the output" snippets: coercion, hoisting quirks, closures in loops, microtask/macrotask ordering, `this`-binding edge cases
- [`topics/javascript/js-coding-problems.md`](topics/javascript/js-coding-problems.md) — 23 classic coding problems with solutions and complexity notes
- [`topics/typescript/typescript-fundamentals.md`](topics/typescript/typescript-fundamentals.md) — `interface` vs `type`, generics, discriminated unions, utility types, `satisfies`, branded types, declaration merging

## 2. React

- [`topics/react/react-core-concepts.md`](topics/react/react-core-concepts.md) — Virtual DOM, hooks, memoization, error boundaries, Context, Suspense, Strict Mode, SSR/hydration
- [`topics/react/react-scenario-questions.md`](topics/react/react-scenario-questions.md) — 18 practical "write a component that..." questions with code

## 3. React Native core

- [`topics/fundamentals/react-native-fundamentals.md`](topics/fundamentals/react-native-fundamentals.md) — RN vs React, StyleSheet, platform-specific code, Metro/Hermes, Expo vs bare
- [`topics/navigation/react-navigation.md`](topics/navigation/react-navigation.md) — React Navigation vs Wix, deep linking, typed navigation, Expo Router
- [`topics/networking/networking-offline.md`](topics/networking/networking-offline.md) — fetch vs axios, offline-first architecture, conflict resolution, websockets, React Query
- [`topics/state-management/state-management.md`](topics/state-management/state-management.md) — Context vs Zustand vs Redux Toolkit vs Jotai, decision framework
- [`topics/animations/animations-gestures.md`](topics/animations/animations-gestures.md) — Animated vs Reanimated 3, worklets, Gesture Handler, LayoutAnimation
- [`topics/native-modules/native-modules.md`](topics/native-modules/native-modules.md) — legacy bridge modules vs TurboModules, threading, Promise/callback/event design

## 4. React Native advanced / architecture

- [`topics/architecture/react-native-new-architecture.md`](topics/architecture/react-native-new-architecture.md) — JSI, Fabric, TurboModules, Hermes, Codegen (17 Q&A deep-dive)
- [`topics/performance/flatlist-performance.md`](topics/performance/flatlist-performance.md) — FlatList virtualization internals and optimization (23 Q&A deep-dive)
- [`topics/security/mobile-security.md`](topics/security/mobile-security.md) — Keychain/Keystore, SSL pinning, OWASP Mobile Top 10, OAuth 2.0 + PKCE
- [`topics/testing/rn-testing.md`](topics/testing/rn-testing.md) — testing pyramid, Jest/RNTL, Detox vs Maestro, snapshot testing
- [`topics/build-deployment/build-deployment.md`](topics/build-deployment/build-deployment.md) — OTA updates, CI/CD, app store release process, app size optimization

## 5. Native platform internals

- [`topics/android-native/android-native-internals.md`](topics/android-native/android-native-internals.md) — Activity lifecycle, ANRs, JNI, threading, Gradle, Fabric vs Android View pipeline
- [`topics/ios-native/ios-native-internals.md`](topics/ios-native/ios-native-internals.md) — AppDelegate/SceneDelegate, ARC, GCD, JSI via Objective-C++, RunLoop, code signing

## 6. Systems & architecture at scale

- [`topics/microfrontends/microfrontends-react-native.md`](topics/microfrontends/microfrontends-react-native.md) — Module Federation, Re.Pack/Rspack, super apps, native-binary boundary constraints
- [`topics/node/nodejs-fundamentals.md`](topics/node/nodejs-fundamentals.md) — event loop, streams, Express/Fastify/NestJS, JWT/OAuth, REST vs GraphQL, the BFF pattern
- [`system-design/mobile-system-design.md`](system-design/mobile-system-design.md) — the approach framework plus 5 worked designs (offline-first, chat, image feed, push notifications, infinite scroll)

## 7. Question bank (breadth-first revision)

- [`topics/question-bank/`](topics/question-bank/README.md) — **~245 rapid-fire Q&A** for fast revision and gap-finding, the counterpart to the depth-first files above:
  - [`javascript-theory.md`](topics/question-bank/javascript-theory.md) — 68 questions
  - [`javascript-output.md`](topics/question-bank/javascript-output.md) — 52 predict-the-output snippets
  - [`javascript-problems.md`](topics/question-bank/javascript-problems.md) — 32 coding warm-ups
  - [`react-theory.md`](topics/question-bank/react-theory.md) — 53 questions
  - [`react-scenarios.md`](topics/question-bank/react-scenarios.md) — 45 practical component scenarios

## 8. Practice & meta

- [`coding-questions/build-from-scratch.md`](coding-questions/build-from-scratch.md) — implement debounce/throttle, `Promise.all`, a concurrency-limited pool, curry, deepClone, EventEmitter, LRU-backed memoize, a minimal `useState`
- [`topics/behavioral-resume-qna/resume-deep-dive.md`](topics/behavioral-resume-qna/resume-deep-dive.md) — company-by-company grill questions, metric-defense prep, red-flag/tenure questions, STAR bank. **Has `[FILL IN]` markers — complete these before relying on it.**
- [`resources/curated-resources.md`](resources/curated-resources.md) — every source cited across this repo, a dedicated Callstack deep-dive reading list, official docs, and a glossary

---

## A note on sourcing and reliability

Confidence varies by file — check each file's header note for specifics:

- **Highest confidence:** files built from live 2026 web research this session with sources cited (most of `topics/`, `system-design/`, `coding-questions/`, `topics/typescript/`) — grounded in what's actually being asked right now, not just training data.
- **Solid but not independently fact-checked this session:** `topics/android-native/`, `topics/ios-native/` — high-confidence platform knowledge, not live-verified against current docs.
- **Pre-existing, not authored by this process:** `topics/architecture/react-native-new-architecture.md` and `topics/performance/flatlist-performance.md` were written before this build and haven't been independently re-verified.
- **Grounded in your actual resume:** `topics/behavioral-resume-qna/resume-deep-dive.md`, with `[FILL IN]` markers for anything only you can verify.

None of this replaces checking the official docs (linked in `resources/curated-resources.md`) for anything load-bearing in an actual interview.
