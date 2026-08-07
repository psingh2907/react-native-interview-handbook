# Native Modules: Legacy vs. TurboModules

## Metadata

- Difficulty: Advanced
- Experience Level: 4–8 years
- Last Updated: 2026-08-07
- Source: Web-researched (2026 RN interview guides, Callstack TurboModule posts) + practical knowledge. Builds on `topics/architecture/react-native-new-architecture.md`. Full citations: `resources/curated-resources.md`.

---

## Q1. Legacy native module vs. TurboModule — workflow difference?

### Short Answer

Legacy: write native methods directly (`RCT_EXPORT_METHOD` / `@ReactMethod`) with no compile-time contract to the JS side — mismatches fail at runtime. TurboModule: start from a TS/Flow spec, run Codegen to generate the native interface, implement against it — mismatches fail at build time.

### Deep Explanation

- Legacy: an Objective-C/Swift class and a parallel Java/Kotlin class, both hand-matching whatever JS calls via `NativeModules.MyModule.x()`. Nothing verifies they agree.
- A renamed param or changed argument order is a silent runtime failure, found only when that path executes.
- TurboModule: the spec file *is* the contract. Codegen produces native interfaces the implementation must conform to — type errors surface at compile time.
- Same "type the boundary" principle as `topics/typescript/typescript-fundamentals.md`, applied to the JS↔native seam.

### Follow-up / Cross Questions

- When does a legacy module's JS/native drift actually surface?
  *Short answer:* At runtime, the first time that method is invoked — no build-time check connects the two sides.
- What language is a TurboModule spec written in?
  *Short answer:* TypeScript (dominant convention) or Flow — the same typed JS the rest of the app uses.

---

## Q2. Why are TurboModules "lazily loaded," and why does it matter?

### Short Answer

Legacy modules are all eagerly instantiated at startup whether used or not. TurboModules initialize only on first access from JS, so an app with many rarely-used native modules pays startup cost only for what's actually exercised.

### Deep Explanation

- Old bridge: the full native module registry is built at launch — every module's setup runs before JS meaningfully starts, across dozens of custom and third-party modules.
- A barcode scanner module still costs startup time in a session where the user never opens the scanner.
- TurboModules use JSI to look up and instantiate on demand — the native object simply doesn't exist until called.
- Compounds with Hermes bytecode precompilation as the two concrete New Architecture startup wins.

### Follow-up / Cross Questions

- Is the JS-side spec also lazily loaded?
  *Short answer:* No — the spec is just a type definition with no runtime cost; the savings come from deferring native instantiation.
- When does lazy loading provide near-zero benefit?
  *Short answer:* When the first screen immediately calls into most registered modules on launch — there's no gap between "app starts" and "module first used."

---

## Q3. What's the large-integer precision problem across the native boundary?

### Short Answer

JS numbers are IEEE 754 doubles — exact integers only up to 2^53 - 1. A 64-bit native integer (a database ID) passed as a JS number silently rounds beyond that. Fix: pass IDs and opaque tokens as **strings**.

### Deep Explanation

- A native `Long`/`NSInteger` can exceed JS's safe integer range; crossing as a `number` rounds with no error or warning.
- The result is a subtly wrong ID that only fails later when a lookup mysteriously misses.
- Evades testing because dev/test IDs are always small and safely in range — it only bites once production IDs grow large.
- Anything used purely as an identifier (never arithmetic) should cross as a string.

### Follow-up / Cross Questions

- Why does this evade casual testing?
  *Short answer:* Small dev/test IDs sit well inside the safe range — the bug only manifests once real data exceeds 2^53 - 1.
- Another value type prone to this?
  *Short answer:* High-precision timestamps (nanosecond-resolution native timers, high-end epoch-ms values) can approach or exceed the same boundary.

---

## Q4. Promises vs. callbacks vs. events — how do you choose?

### Short Answer

Promise for a one-shot async operation with a single result (read a file, request a permission). Event emitter for an ongoing stream (location updates, BLE scan results). Callbacks are a legacy pattern largely superseded by Promises for one-shot cases.

### Deep Explanation

- Promise maps cleanly to `await` and composes with `Promise.all`/try-catch across the rest of the codebase.
- Event emitter fits when there's no single "final" result — a BLE scan emits found-device events over an open-ended period; a Promise would either resolve too early or never.
- Forcing a stream into a Promise is a genuine design error, not a style choice.
- Callbacks (separate success/error function args) predate Promise support and produce inconsistent per-module error conventions.

### Follow-up / Cross Questions

- Why are callbacks worse than Promises beyond style?
  *Short answer:* Promises compose with `async`/`await`, `Promise.all`, and standard try/catch; raw callbacks need per-module conventions that don't compose with any of that.
- How do you unsubscribe from a native event emitter?
  *Short answer:* Call `.remove()` on the subscription returned by `addListener`, inside a `useEffect` cleanup — the same discipline as any subscription effect.

---

## Q5. What's the threading model for native module methods?

### Short Answer

iOS: methods run on a background dispatch queue by default — touching UIKit requires explicitly dispatching to the main thread. Android: `@ReactMethod` runs on a separate thread pool, not the main thread — same explicit `runOnUiThread` requirement for UI work.

### Deep Explanation

- Extends the GCD/threading detail in `topics/ios-native/` and `topics/android-native/` to the module boundary specifically.
- UIKit is main-thread-only; calling it from a module's default background queue produces undefined behavior — often a crash, sometimes a silent no-op.
- Deciding question: does this method touch the UI? If yes, dispatch *that specific piece* to main while keeping computation/IO off it.
- Blocking the JS thread from a synchronous JSI call stalls all pending JS and dependent UI updates — dispatch heavy work off-thread inside the native implementation.

### Follow-up / Cross Questions

- Why is UIKit-off-main inconsistent rather than a reliable error?
  *Short answer:* The requirement isn't hard-enforced on every API — some calls "work" inconsistently depending on internal state and timing, which is what makes this bug class dangerous.
- Does thread choice matter for pure computation with no UI work?
  *Short answer:* Yes — dumping heavy work on a shared pool other modules rely on creates contention and unpredictable latency; use a dedicated queue for heavy or latency-sensitive work.

---

## Q6. How do you expose a native UI component (not just a module) to React Native?

### Short Answer

A native **View Manager** (`ViewManager` on Android, `RCTViewManager` on iOS) — or under the New Architecture, a Fabric component defined by a spec and generated via Codegen — which maps JS props to native view properties and emits events back to JS.

### Deep Explanation

- Different from a TurboModule: a module exposes *functions*; a view manager exposes a *renderable component* that participates in the layout tree.
- Props flow via prop setters on the manager; events flow back through an event emitter that surfaces as `onSomething` props in JS.
- Under Fabric, custom views must implement the new component APIs — a common migration break for older third-party UI libraries.
- Layout is still Yoga's job unless the view does its own measurement (`onMeasure`/`intrinsicContentSize`), which is where a lot of custom-view bugs live.

### Follow-up / Cross Questions

- Module vs. view manager — how do you decide?
  *Short answer:* If it renders something in the layout tree, it's a view manager; if it's a function you call for data or an action, it's a module.
- Why do custom native views commonly break under Fabric?
  *Short answer:* Fabric requires the new component APIs and stricter layout assumptions — views written against the old UIManager pipeline need real migration, not just a recompile.

---

## Q7. How do you debug a native module that's failing only in release builds?

### Short Answer

Check ProGuard/R8 stripping (Android), missing release-only permissions or entitlements (iOS), symbolicated native crash logs, and anything relying on dev-only behavior — then reproduce with a release build attached to Xcode/Android Studio rather than guessing.

### Deep Explanation

- ProGuard/R8 can strip or rename classes reflectively referenced by a native module — needs explicit keep rules.
- Debug builds carry permissions, entitlements, and network exceptions (cleartext, localhost) that release builds don't.
- Native crashes need symbolication to be readable — an unsymbolicated stack is just addresses.
- Timing differs too: release builds are faster, so race conditions masked by debug-build slowness surface only in release.

### Follow-up / Cross Questions

- Why can a race condition appear only in release?
  *Short answer:* Release builds run faster and skip dev-only work, changing timing enough to expose races the slower debug build accidentally serialized.
- What's the first thing to check for an Android-only release failure?
  *Short answer:* ProGuard/R8 keep rules — reflectively-referenced classes get stripped or renamed unless explicitly preserved.
