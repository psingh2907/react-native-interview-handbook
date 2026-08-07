# Curated Resources

> A links-and-glossary companion to the rest of the handbook — organized to mirror the `topics/` structure so you can jump to further reading right after finishing a section. Two categories: (1) every source actually used to research and ground this repo's content (cited individually inside each file too — this is the consolidated list), and (2) a dedicated Callstack deep-dive section, since Callstack's engineering blog is consistently the highest-signal source for React Native internals specifically (New Architecture, Re.Pack/microfrontends, native module internals) and is worth reading well beyond just interview prep.
>
> **How to use this file:** it's a jumping-off point, not a replacement for the topic files — read the relevant `topics/*.md` file first (it already has the synthesized, RN-context-specific answer), then come here if you want the primary source or want to go deeper than an interview needs.

---

## Callstack deep dives

Callstack (the consultancy behind Re.Pack, and major contributors to React Native core, TurboModules, and the New Architecture) writes the most consistently technical, implementation-level React Native content available. These are worth reading in full, not just skimming for interview soundbites.

**Microfrontends / Super Apps** (relevant to `topics/microfrontends/microfrontends-react-native.md`):
- [Step-by-Step Guide to Super App Development](https://www.callstack.com/blog/step-by-step-guide-to-super-app-development) — hands-on walkthrough of turning two RN apps into a minimal super app with Re.Pack 5 and Module Federation.
- [Shaping the Future of Super Apps in React Native](https://www.callstack.com/blog/shaping-the-future-of-super-apps-in-react-native)
- [`callstack/super-app-example`](https://github.com/callstack/super-app-example) — the actual runnable monorepo example (Re.Pack + Module Federation) referenced by the guide above.

**Navigation** (relevant to `topics/navigation/react-navigation.md`):
- [Less Boilerplate, More Type Safety: React Navigation 8's Typed Hooks](https://www.callstack.com/blog/less-boilerplate-more-type-safety-react-navigation-8s-typed-hooks) — directly extends the typed-navigation Q4 in the navigation file; covers what's new in v8 specifically.
- [Deep Links and Authentication in React Navigation 7](https://www.callstack.com/blog/deep-links-with-authentication-in-react-navigation) — a more advanced treatment of the deep-linking Q2 in the same file, specifically for auth-gated deep links.

**New Architecture / Native Modules** (relevant to `topics/architecture/react-native-new-architecture.md` and `topics/native-modules/native-modules.md`):
- [Experiment With the New Architecture of React Native](https://www.callstack.com/blog/experiment-with-new-architecture-of-react-native)
- [Announcing Node-API Support for React Native](https://www.callstack.com/blog/announcing-node-api-support-for-react-native) — newer, more advanced native-interop territory beyond JSI/TurboModules.

**Performance / Hermes** (relevant to `topics/performance/flatlist-performance.md` and `topics/fundamentals/react-native-fundamentals.md` Q5):
- [Optimize Android App Startup Time With Hermes](https://www.callstack.com/blog/optimize-android-app-startup-time-with-hermes) — concrete benchmarked numbers, worth having a real figure or two ready for an interview beyond "it's faster."

**Monorepo / project structure** (relevant to `topics/architecture/` and general RN project setup):
- [A Practical Guide to React Native Monorepo With Yarn Workspaces](https://www.callstack.com/blog/a-practical-guide-to-react-native-monorepo-with-yarn-workspaces)

**General:**
- [Callstack Blog — full index](https://www.callstack.com/blog) — best used by browsing rather than searching; they post frequently and the archive is deep.

---

## By topic — sources used in this repo

Each entry below is cited individually inside its corresponding file too; this is just the consolidated list so you don't have to open every file to find a link again.

### JavaScript & TypeScript
- `topics/typescript/typescript-fundamentals.md`: [GreatFrontEnd — TypeScript Interview Questions for Senior Developers (2026)](https://www.greatfrontend.com/blog/typescript-interview-questions-for-senior-frontend-developers), [Tomas Listiak — The 45 TypeScript Interview Questions](https://listiak.dev/blog/the-45-typescript-interview-questions-interview-cheat-sheet-i-wish-i-had)
- `coding-questions/build-from-scratch.md`: [GreatFrontEnd — 10+ Must-Know JavaScript Coding Interview Questions](https://www.greatfrontend.com/blog/10-must-know-javascript-coding-interview-questions), [Front End Interview Handbook — JavaScript Utility Functions](https://www.frontendinterviewhandbook.com/coding/javascript-utility-function)
- Official reference: [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html), [MDN JavaScript Reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference)

### React
- `topics/react/react-core-concepts.md` and `react-scenario-questions.md`: written from React docs knowledge (not independently fact-checked against a live source this session — see each file's sourcing note). Cross-check against [react.dev](https://react.dev) for anything load-bearing.

### React Native core
- `topics/fundamentals/react-native-fundamentals.md`, `topics/navigation/react-navigation.md`, `topics/networking/networking-offline.md`, `topics/state-management/state-management.md`, `topics/animations/animations-gestures.md`, `topics/native-modules/native-modules.md`: [Vincent Asscher — 56 React Native Interview Questions: Junior to Senior (2026)](https://dev.to/asscher/56-react-native-interview-questions-junior-to-senior-2026-234e) — the single richest source used in this build; worth reading end to end.
- `topics/navigation/react-navigation.md` also draws on: [LogRocket — React Navigation vs. React Native Navigation](https://blog.logrocket.com/react-navigation-vs-react-native-navigation/)

### Security
- `topics/security/mobile-security.md`: [React Native official Security docs](https://reactnative.dev/docs/security), [Space to Tech — React Native Security: 15 Best Practices](https://spacetotech.com/blog/react-native-security), [dev.to — React Native App Security: Threat Model, Storage, Auth, Network](https://dev.to/amitkumar13/react-native-app-security-threat-model-storage-auth-network-production-hardening-4dm)

### Testing
- `topics/testing/rn-testing.md`: [Famitha M A — React Native Testing in 2026: Jest, Detox, and Maestro Compared](https://fami-blog.hashnode.dev/react-native-testing-in-2026-jest-detox-and-maestro-compared)

### Build & Deployment
- `topics/build-deployment/build-deployment.md`: [AppsOnAir — React Native OTA Updates Guide 2026](https://www.appsonair.com/react-native-ota-updates-complete-2026-guide), [Instamobile — CI for React Native with Fastlane and GitHub Actions](https://instamobile.io/blog/continuous-integration-react-native-fastlane-github-actions/), [GitNexa — CI/CD for Mobile Apps: Complete 2026 Guide](https://www.gitnexa.com/blogs/mobile-app-cicd-pipeline-guide)

### Node.js / BFF
- `topics/node/nodejs-fundamentals.md`: [HireNodeJS — Node.js BFF Pattern: Production Guide for 2026](https://www.hirenodejs.com/blog/nodejs-backend-for-frontend-bff-2026) — the single best source in this build for the BFF-ownership-model argument specifically.

### System Design
- `system-design/mobile-system-design.md`: [System Design Handbook — Mobile System Design Interview: A Complete Guide (2026)](https://www.systemdesignhandbook.com/guides/mobile-system-design-interview/)

### Microfrontends (pre-existing file, built earlier in this project)
- `topics/microfrontends/microfrontends-react-native.md`: Callstack's Re.Pack blog content (see the dedicated Callstack section above for direct links).

---

## Official documentation (always the primary source of truth)

Blog posts and interview-prep sites go stale; these don't, and should be the tie-breaker whenever a secondary source seems out of date:

- [React Native docs](https://reactnative.dev/docs/getting-started)
- [React docs](https://react.dev/learn)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- [React Navigation docs](https://reactnavigation.org/docs/getting-started)
- [React Native Reanimated docs](https://docs.swmansion.com/react-native-reanimated/)
- [React Native Gesture Handler docs](https://docs.swmansion.com/react-native-gesture-handler/)
- [Expo docs](https://docs.expo.dev/)
- [Node.js docs](https://nodejs.org/en/docs)

---

## Glossary — terms this repo assumes you already know after reading it

A quick-reference for terms that come up repeatedly across files, in case you're skimming out of order:

**JSI (JavaScript Interface):** the C++ layer enabling direct, synchronous calls between JS and native code, replacing the old async bridge. Covered in `topics/architecture/react-native-new-architecture.md`.

**Fabric:** the New Architecture's rendering system, replacing the old bridge-based renderer with JSI-backed, concurrent-capable rendering.

**TurboModules:** the New Architecture's native module system — spec-first (via Codegen), lazily loaded, JSI-backed. Covered in `topics/native-modules/native-modules.md`.

**Codegen:** the build-time tool that generates native interface boilerplate from a TypeScript/Flow spec file for TurboModules and Fabric components.

**Worklet:** a JS function (Reanimated) compiled to run on the UI thread rather than the JS thread. Covered in `topics/animations/animations-gestures.md`.

**Hermes:** React Native's default JS engine, precompiling JS to bytecode at build time for faster startup. Covered in `topics/fundamentals/react-native-fundamentals.md`.

**BFF (Backend for Frontend):** a thin, client-specific backend service that aggregates and shapes calls to downstream services for one particular client surface. Covered in `topics/node/nodejs-fundamentals.md`.

**Module Federation / Re.Pack:** the mechanism (originally a web/Webpack concept, ported to RN via Re.Pack/Rspack) enabling independently-deployable "mini apps" within a host app — the technical foundation of RN super apps. Covered in `topics/microfrontends/microfrontends-react-native.md`.

**Discriminated union:** a TypeScript union of object types sharing one literal "discriminant" field, enabling exhaustive, narrowed handling of each variant. Covered in `topics/typescript/typescript-fundamentals.md`.

**Optimistic update:** updating the UI immediately in response to a user action, before server confirmation arrives, then reconciling once the real response comes back. Covered in `topics/networking/networking-offline.md` and `system-design/mobile-system-design.md`.
