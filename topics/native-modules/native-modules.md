# Native Modules: Legacy vs TurboModules

> **Scope:** The old bridge-based `NativeModules`/`RCT_EXPORT_METHOD`/`@ReactMethod` system vs TurboModules, and what actually changes when you write a native module end to end under the New Architecture — threading, type mapping, and the Promise/callback/event decision.
>
> **Sourcing note:** Grounded in live web research this session — [Vincent Asscher's 2026 RN interview questions guide](https://dev.to/asscher/56-react-native-interview-questions-junior-to-senior-2026-234e) covers native module development under the New Architecture in specific, practical detail (the exact "hard parts" interviewers ask about). This file builds directly on `topics/architecture/react-native-new-architecture.md`'s existing JSI/Fabric/TurboModules/Codegen deep-dive — read that first if you haven't; this file focuses on the practical "writing a module" workflow rather than re-explaining the underlying architecture.

---

## 1. What's the essential difference between writing a legacy native module and a TurboModule, in terms of actual workflow?

**Short Answer:** Legacy modules are written directly against the bridge's native APIs — `RCT_EXPORT_METHOD` macros on iOS, `@ReactMethod`-annotated methods on Android — with no compile-time contract between the JS side and the native side; a mismatched method signature only fails at runtime. TurboModules start from a JS-side type spec (TypeScript or Flow), run Codegen to generate the native interface boilerplate from that spec, and you implement the platform-specific logic *against* the generated interface — giving you a compile-time-checked contract instead of a runtime hope.

**Deep Explanation:**
The legacy workflow: write an Objective-C/Swift class with methods marked `RCT_EXPORT_METHOD`, and a parallel Java/Kotlin class with `@ReactMethod`-annotated methods, both independently hand-matching whatever the JS side calls via `NativeModules.MyModule.someMethod(...)`. Nothing checks that the JS call signature actually matches the native method signature — a renamed parameter or changed argument order on either side is a silent runtime failure (usually a crash or a `undefined` where you expected a value), discovered only when that code path actually runs.

The TurboModule workflow inverts this: you first define the module's shape in a JS/TS spec file — the argument types, return types, method names — exactly as if it were a plain TypeScript interface. Codegen reads this spec and generates the native-side boilerplate (Objective-C++ and Java/Kotlin interfaces) your platform implementation must conform to. Get a type wrong, and it's a build-time Codegen/compile error, not a runtime surprise. This is the same underlying "type the boundary, don't just hope" principle covered in `topics/typescript/typescript-fundamentals.md` — applied here to the JS-native boundary itself rather than just JS-side data.

**Follow-up/Cross Questions:**
- If a legacy module's JS call signature and native implementation drift out of sync, when would that actually surface as a bug?
  *Short answer:* Only at runtime, the first time that specific method is actually invoked — there's no build-time check connecting the two sides, so the mismatch can sit undetected in code that isn't frequently exercised until it eventually crashes or misbehaves in production.
- What language is the spec file for a TurboModule typically written in?
  *Short answer:* TypeScript (or Flow, though TypeScript is now the dominant convention) — the same language used for the rest of a typed RN app's JS code, which is also why the type-safety habits from the TypeScript file directly carry over to writing these specs correctly.

---

## 2. Why are TurboModules described as "lazily loaded," and why does that matter for startup performance?

**Short Answer:** Legacy native modules are all eagerly instantiated and registered at app startup, whether or not the app ever actually calls into them during that session — every module's initialization cost is paid on every cold start regardless of use. TurboModules are only initialized the first time JS code actually requires/calls them, so an app with many native modules (some rarely used) pays startup cost only for the ones genuinely exercised early, not the full set.

**Deep Explanation:**
Under the legacy bridge, the native module registry is built once at launch — every registered module's native-side setup (allocating resources, initializing any internal state) runs during that startup window before the app's JS even begins executing meaningfully, adding up across dozens of third-party and custom modules in a larger app even if the user's session never touches most of them (a barcode-scanning module, say, in a session where the user never opens the scanner). TurboModules use JSI to look up and instantiate a module lazily, on first access from JS — the module simply doesn't exist natively until something actually calls into it, which for many real sessions means a meaningful chunk of an app's total native module surface is never instantiated at all.

This directly compounds with Hermes' bytecode precompilation (`topics/fundamentals/react-native-fundamentals.md` Q5) as one of the concrete, measurable New Architecture startup wins — both reduce work that used to happen unconditionally at cold start regardless of what the user actually does in that session.

**Follow-up/Cross Questions:**
- Does lazy loading mean a TurboModule's *JS-side spec* is also not loaded until first use, or just the native-side implementation?
  *Short answer:* It's specifically the native-side instantiation/initialization that's deferred — the JS spec itself is just a type definition with no runtime cost either way; the actual savings come from not constructing and initializing the native object graph until it's genuinely needed.
- In what scenario would lazy loading provide close to zero measurable startup benefit?
  *Short answer:* An app whose very first screen immediately calls into most or all of its registered native modules on launch would see little practical difference, since lazy loading only helps when there's a real gap between "app starts" and "this particular module is actually first used."

---

## 3. What's the "large integer precision" type-mapping problem interviewers ask about, and how do you actually avoid it?

**Short Answer:** JavaScript numbers are IEEE 754 doubles, which can only represent integers exactly up to 2^53 - 1 — passing a large integer (a database ID, a timestamp in certain formats) from native code to JS, or vice versa, through a numeric parameter can silently lose precision if the value exceeds that range. The practical fix: pass large IDs/values as strings across the native module boundary instead of as numbers, converting only where you genuinely need numeric arithmetic on the JS side.

**Deep Explanation:**
A native-side 64-bit integer (a `Long` in Java/Kotlin, a `long`/`NSInteger` on iOS) can represent values far beyond JS's safe integer range; if a native module method returns such a value directly as a JS `number`, values beyond `Number.MAX_SAFE_INTEGER` (2^53 - 1) get silently rounded to the nearest representable double — no error, no warning, just a subtly wrong ID that might not be caught until a lookup using that ID mysteriously fails. This is exactly the kind of boundary-crossing precision bug that's easy to miss in testing (small test IDs are always safely within range) and painful to debug in production once IDs grow large enough to actually exceed it.

The standard mitigation: any native value that's used as an identifier or opaque token — where you never need to do arithmetic on it, only compare/pass it around — should cross the JS-native boundary as a string, not a number, sidestepping the precision issue entirely since strings have no equivalent representable-range limitation. This is worth connecting explicitly to the "boundary" framing from the `unknown`-vs-`any` and branded-types discussions in the TypeScript file: the native module boundary is exactly the kind of untrusted/lossy edge where deliberate, careful type choices matter more than convenience.

**Follow-up/Cross Questions:**
- Why does this precision-loss bug specifically evade casual testing?
  *Short answer:* Small test/development IDs are almost always well within JS's safe integer range, so the bug only manifests once real production data grows large enough to exceed 2^53 - 1 — by which point the affected IDs might already be deeply embedded in a live dataset.
- Besides database IDs, what's another native value type prone to this same issue?
  *Short answer:* High-precision timestamps (particularly nanosecond-resolution native timers or certain epoch-millisecond values on the higher end of their range) can also approach or exceed JS's safe integer boundary, making them a similar candidate for string-based boundary crossing when exact precision matters.

---

## 4. Promises vs callbacks vs events — how do you decide which one a given native module method should use?

**Short Answer:** Use a Promise for a one-shot asynchronous operation with a single eventual result (read a file, fetch device info, prompt for a permission) — it maps cleanly to `await` on the JS side. Use an event emitter for anything that produces an ongoing stream of updates over time rather than one final answer (location updates, Bluetooth scan results, a sensor stream). Callbacks are largely a legacy pattern from before Promise-based native module APIs were standard, still occasionally seen but generally superseded by Promises for one-shot cases.

**Deep Explanation:**
A Promise-returning native method (`async requestPermission(): Promise<boolean>`) fits the exact same mental model as any other async JS operation — the caller `await`s it, gets one final resolved value or a rejection, and the interaction is over. This is the right shape for anything with a clear "start, then eventually finish with a result" lifecycle: reading a file, showing a native picker/dialog and getting the user's choice, performing a one-time native computation.

An event-emitter pattern (`NativeEventEmitter` subscribing to named events the native side fires whenever it has new data) is the right shape when there isn't a single "final" result at all — a Bluetooth device scan doesn't resolve once with "here are all the devices," it emits a stream of "found a device" events over an open-ended scanning period; a location-tracking module emits a new position periodically for as long as tracking is active. Trying to force this into a Promise would mean either resolving too early (missing later updates) or never resolving at all (blocking the caller indefinitely) — neither is correct, which is exactly why this is treated as a genuine design decision rather than a stylistic preference. Callbacks (a success callback and an error callback passed directly as method arguments) were the standard pre-Promise pattern for one-shot operations and still appear in some codebases/libraries, but Promises are the clearly preferred modern choice for that same use case since they compose with `async`/`await` and Promise combinators naturally.

**Follow-up/Cross Questions:**
- Why is a plain callback-based API considered worse than a Promise-based one for a one-shot native operation, beyond just style preference?
  *Short answer:* Promises compose naturally with `async`/`await`, `Promise.all`/`allSettled`, and standard JS error-handling (`try`/`catch`) throughout the rest of the codebase, whereas raw callbacks require separate, inconsistent success/error-handling conventions per module and don't compose with those same standard async patterns.
- How would you unsubscribe from a native event-emitter-based module to avoid a leak?
  *Short answer:* Call `.remove()` on the subscription object returned by `NativeEventEmitter.addListener(...)`, typically inside a `useEffect` cleanup function — the exact same cleanup discipline used for any other subscription-based effect (covered generally in `topics/react/react-core-concepts.md` Q4).

---

## 5. What's the threading model for native module methods, and what breaks if you get it wrong?

**Short Answer:** On iOS, native module methods run on a background dispatch queue by default — if a method needs to touch UIKit (any UI update), it must explicitly dispatch that work to the main thread, or it crashes or silently fails to update the UI. On Android, `@ReactMethod`-annotated methods run on a separate thread pool by default, not the main/UI thread — the same "explicitly hop to the main thread for UI work" requirement applies there too, via `runOnUiThread` or equivalent.

**Deep Explanation:**
This is a direct extension of the platform-native threading concepts already covered in `topics/ios-native/ios-native-internals.md` (GCD, RunLoop) and `topics/android-native/android-native-internals.md` (threading model, ANRs) — applied specifically to the native module boundary. A native module method that needs to, say, present a native alert or update a native view directly (rather than just computing a value to hand back to JS) must be careful about which thread it's actually executing on: iOS UIKit APIs are documented as main-thread-only, and calling them from the background queue a native module method runs on by default produces undefined behavior (commonly a crash, sometimes a silent no-op) rather than a clean error.

The practical takeaway worth stating plainly in an interview: "does this native method need to touch the UI" is the deciding question — if yes, explicitly dispatch that specific piece of work to the main thread (`dispatch_async(dispatch_get_main_queue(), ...)` on iOS, `runOnUiThread { ... }` on Android) while keeping the rest of the method's work (computation, I/O) off the main thread where it belongs, rather than either blindly running everything on the main thread (risking UI jank on the calling side, or violating platform requirements the other direction) or blindly leaving everything on the background queue (risking the UIKit-off-main-thread crash class).

**Follow-up/Cross Questions:**
- Why does calling a UIKit API from a background thread often produce inconsistent behavior rather than a reliable, clear error every time?
  *Short answer:* UIKit's main-thread requirement isn't always strictly enforced by a hard runtime check for every API — some calls happen to "work" inconsistently depending on internal state and timing, which is precisely what makes this class of bug dangerous: it can pass casual testing and only manifest as an intermittent crash under specific conditions in production.
- If a native module method does heavy computation (not UI work) with no need to touch the main thread at all, is there still a reason to be deliberate about which background thread/queue it runs on?
  *Short answer:* Yes — dumping heavy work onto a shared thread pool other native modules or platform subsystems also rely on can create contention and unpredictable latency across unrelated features, so deliberately using a dedicated queue for genuinely heavy or latency-sensitive native work is still good practice even away from the main-thread constraint specifically.
