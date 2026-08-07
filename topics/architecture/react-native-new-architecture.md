# React Native New Architecture (Hermes, JSI, Fabric, TurboModules)

## Metadata

- Difficulty: Advanced
- Experience Level: 5–8 years
- Last Updated: 2026-08-07
- Source: Combined analysis of React Native New Architecture documentation and ecosystem materials. Q18–Q25 added later, informed by [anisurrahman072's React Native Advanced Guide — New Architecture in depth](https://github.com/anisurrahman072/React-Native-Advanced-Guide/blob/master/New-Architecture/New-Architecture-in-depth.md), which covers the build/runtime phase split and the Fabric render pipeline in more detail than most sources.

---

## Q1. What fundamental problems in the old React Native architecture does the New Architecture solve?

### Short Answer

It removes the asynchronous, JSON-based bridge and replaces it with synchronous, typed, and direct communication between JavaScript and native code.

### Deep Explanation

The old architecture relied on:

- The **Bridge** (batched, async, JSON-serialized messages)
- Separate lifecycles for JS and native
- Heavy marshaling costs and delayed execution

This caused:

- High latency for frequent native ↔ JS calls
- Inability to call native code synchronously
- Performance cliffs in animations, gestures, and large lists

The New Architecture introduces:

- JSI for direct function calls
- Fabric for synchronous rendering
- TurboModules for lazy-loaded, typed native modules

The core shift is from _message passing_ to _direct invocation_.

### Follow-up / Cross Questions

- Why was JSON serialization such a bottleneck?
  *Short answer:* Every native↔JS call had to serialize arguments to a JSON string, copy it across the bridge, and parse it on the other side — expensive for high-frequency calls (scroll, gestures) and made synchronous access impossible.
- Which parts of the old bridge model still exist today?
  *Short answer:* Many third-party native modules still use the legacy `NativeModules`/bridge API; RN maintains an interop layer so old-architecture and new-architecture modules can coexist during a gradual migration.

---

## Q2. How does Hermes fundamentally change JavaScript execution in React Native?

### Short Answer

Hermes is a mobile-optimized JavaScript engine designed to minimize startup time, memory usage, and runtime overhead.

### Deep Explanation

Hermes introduces:

- Ahead-of-time bytecode compilation
- Reduced memory footprint compared to JSC
- Deterministic performance across Android devices

Key internals:

- JS source → Hermes bytecode during build
- No runtime parsing on app startup
- Tight integration with JSI for native calls

Trade-offs:

- Slightly slower peak JS execution in some workloads
- Engine-specific debugging and profiling quirks

Hermes is a prerequisite for unlocking most New Architecture performance gains.

### Follow-up / Cross Questions

- Why does Hermes improve startup more than runtime?
  *Short answer:* It precompiles JS to bytecode ahead of time, eliminating on-device parse/compile cost that dominates cold start. Peak execution speed is a separate concern where a JIT-based engine can sometimes edge it out.
- What debugging challenges does Hermes introduce?
  *Short answer:* Stack traces/sourcemaps need Hermes-specific symbolication, and debugging goes through Hermes's own debugger protocol rather than generic V8/JSC tooling.

---

## Q3. What is Static Hermes, and why is it important in production apps?

### Short Answer

Static Hermes links the Hermes engine directly into the app binary, reducing dynamic loading overhead and improving startup reliability.

### Deep Explanation

With Static Hermes:

- Hermes is compiled into the app binary
- No shared library loading at runtime
- Faster cold starts and fewer linker issues

Production benefits:

- Improved startup consistency on low-end devices
- Reduced risk of ABI or packaging issues
- Better performance under memory pressure

Trade-offs:

- Larger binary size
- Less flexibility for engine swapping

Static Hermes is particularly valuable for Android apps targeting constrained devices.

### Follow-up / Cross Questions

- Why does dynamic linking hurt startup on Android?
  *Short answer:* Loading a shared library (`.so`) at runtime requires the dynamic linker to locate, map, and resolve symbols before first use — real latency, worse on slower storage/low-end devices.
- When would Static Hermes not be worth the trade-off?
  *Short answer:* When binary size matters more than startup time, or you need to swap JS engines without a full rebuild.

---

## Q4. Explain JSI and why it is the foundation of the New Architecture.

### Short Answer

JSI (JavaScript Interface) allows JavaScript to call native code directly through C++ bindings without serialization.

### Deep Explanation

JSI provides:

- A C++ abstraction over the JS runtime
- Direct access to JS objects and functions
- Synchronous, type-safe native calls

Key implications:

- Native modules can be written once in C++
- No JSON marshaling or message queues
- Enables synchronous APIs previously impossible

JSI is engine-agnostic, enabling Hermes, JSC, or future engines to share the same native interface.

### Follow-up / Cross Questions

- How does JSI differ from JNI or Objective-C bridges?
  *Short answer:* JSI is one C++ abstraction shared across platforms; JNI and Objective-C bridging are platform-specific glue you'd otherwise write separately per platform.
- What risks come with synchronous native calls?
  *Short answer:* They can block the calling thread if native work is slow, and native exceptions can now propagate synchronously into JS execution instead of being isolated by an async boundary.

---

## Q5. How do TurboModules improve native module performance and architecture?

### Short Answer

TurboModules replace legacy NativeModules with lazy-loaded, typed, and JSI-backed native modules.

### Deep Explanation

TurboModules introduce:

- Codegen-generated type-safe bindings
- Lazy initialization (modules load only when used)
- Direct JSI invocation instead of bridge calls

Benefits:

- Faster app startup
- Reduced memory footprint
- Better compile-time safety

Migration challenges:

- Requires spec files and codegen
- Native modules must follow stricter patterns
- Some third-party libraries lag behind

TurboModules shift native integration from runtime-dynamic to build-time-defined.

### Follow-up / Cross Questions

- How does lazy loading change memory behavior?
  *Short answer:* Modules only allocate/initialize on first access, lowering baseline memory and startup cost, but shifting cost to first-use latency.
- What happens if a TurboModule blocks the JS thread?
  *Short answer:* All pending JS execution and UI updates depending on JS stall — blocking work must be dispatched off-thread inside the native implementation.

---

## Q6. What is Fabric, and how does it change React Native rendering?

### Short Answer

Fabric is the new rendering system that enables synchronous rendering and tighter coordination between JS and native views.

### Deep Explanation

Fabric replaces the old UIManager pipeline with:

- A shared C++ Shadow Tree
- Synchronous layout and commit phases
- Immutable render trees

Key improvements:

- Predictable rendering behavior
- Reduced layout thrashing
- Better integration with concurrent React features

Trade-offs:

- Stricter layout assumptions
- Requires updated native view implementations
- Some legacy UI patterns break

Fabric aligns React Native’s rendering model more closely with React’s core architecture.

### Follow-up / Cross Questions

- Why does synchronous rendering matter?
  *Short answer:* It removes races between JS-computed layout and what's actually mounted, so the UI a user sees always matches the latest committed state.
- How does Fabric interact with Concurrent React?
  *Short answer:* Its immutable, atomic commit model lets React interrupt/restart renders without leaving native UI in an inconsistent state — something the old bridge couldn't safely support.

---

## Q7. What are the real-world performance gains of enabling the New Architecture?

### Short Answer

Lower startup time, reduced memory usage, smoother animations, and more predictable performance under load.

### Deep Explanation

Observed gains typically include:

- Faster cold starts (Hermes + TurboModules)
- Lower JS-to-native latency (JSI)
- Reduced dropped frames during interaction (Fabric)
- Better behavior under memory pressure

However:

- Gains vary by app profile
- CPU-bound JS still limits performance
- Poorly written native code can negate benefits

The New Architecture removes ceilings but does not eliminate the need for optimization.

### Follow-up / Cross Questions

- Which apps benefit least from the New Architecture?
  *Short answer:* Apps already light on JS/rendering work, or bottlenecked on network/API latency rather than bridge/render overhead.
- How do you measure gains objectively?
  *Short answer:* Before/after comparison on a fixed device matrix using TTI, dropped-frame rate, cold start time, and memory footprint — not anecdotal impressions.

---

## Q8. What are the main risks and pitfalls when enabling the New Architecture in an existing app?

### Short Answer

Third-party library incompatibility, subtle rendering bugs, and increased build complexity.

### Deep Explanation

Common issues include:

- Native libraries not migrated to TurboModules/Fabric
- Assumptions broken by synchronous rendering
- Hard-to-debug crashes in C++/JSI layers

Operational risks:

- Longer CI build times
- More complex native debugging
- Partial migration states increasing complexity

Incremental rollout and feature-flagging are critical for safe adoption.

### Follow-up / Cross Questions

- How would you audit third-party readiness?
  *Short answer:* Check each dependency's changelog/issues for Fabric/TurboModule support, test in an isolated branch, check community compatibility trackers.
- What rollback strategies are essential?
  *Short answer:* Build-time feature-flagging the New Architecture toggle, a ready previous release, and staged rollout to a small user percentage first.

---

## Q9. How does the New Architecture affect memory management and GC behavior?

### Short Answer

It reduces JS object churn but introduces native-side memory management responsibilities.

### Deep Explanation

Improvements:

- Less JS object allocation from bridge serialization
- Fewer temporary objects during native calls

New risks:

- Native memory leaks in C++ modules
- Lifespan mismatches between JS and native objects
- Harder-to-detect leaks outside JS GC

Teams must now monitor both JS heap and native memory closely.

### Follow-up / Cross Questions

- How do you detect native-side leaks?
  *Short answer:* Native memory profilers (Android Studio Memory Profiler, Xcode Instruments) — JS heap snapshots won't show them.
- Why does removing the bridge shift memory risk?
  *Short answer:* JSI keeps native objects alive via direct references instead of ephemeral serialized messages, so a dangling reference now keeps native memory alive longer instead of naturally clearing on each round trip.

---

## Q10. When should a team delay adopting the New Architecture?

### Short Answer

When stability, library compatibility, or team expertise is insufficient to support the added complexity.

### Deep Explanation

Delaying is reasonable if:

- The app relies on unmaintained native libraries
- The team lacks C++ or native debugging expertise
- Performance is already acceptable
- Release cadence is high-risk

The New Architecture is a strategic investment, not a mandatory upgrade.

### Follow-up / Cross Questions

- What signals indicate readiness to migrate?
  *Short answer:* All critical third-party dependencies are Fabric/TurboModule-compatible, the team has native debugging capacity, and a rollback plan exists.
- How would you justify migration to non-technical stakeholders?
  *Short answer:* Frame it around user-facing outcomes (faster app, fewer crashes) and a risk-managed rollout — not architecture jargon.

---

## Q11. How does enabling the New Architecture change the startup sequence of a React Native app?

### Short Answer

Startup shifts from bridge initialization and eager native module loading to Hermes bytecode execution with lazy TurboModule initialization.

### Deep Explanation

In the old architecture:

- JS bundle parsing happened at runtime
- All NativeModules were initialized eagerly
- Bridge setup added blocking startup cost

With the New Architecture:

- Hermes executes precompiled bytecode
- TurboModules load on demand
- JSI bindings are established upfront but remain lightweight

This results in:

- Faster cold starts
- Reduced memory spikes during launch
- More predictable startup on low-end Android devices

However, misconfigured TurboModules can still introduce startup regressions if accessed too early.

### Follow-up / Cross Questions

- What native work still happens before first render?
  *Short answer:* Native module registration/JSI binding setup, plus any main-thread work in Application/AppDelegate before the RN root view is created.
- How would you profile startup regressions after migration?
  *Short answer:* Explicit timing markers at each phase (native init, JS bundle load, first commit), compared against a baseline with platform profiling tools (systrace/Instruments).

---

## Q12. What new failure modes does JSI introduce compared to the legacy bridge?

### Short Answer

JSI introduces crash-prone native execution paths and tighter coupling between JS and native lifecycles.

### Deep Explanation

With JSI:

- Native code runs synchronously inside JS execution
- Exceptions in C++ can crash the app immediately
- Memory safety becomes the developer’s responsibility

Unlike the bridge:

- Errors are no longer isolated by async boundaries
- Mismanaged lifetimes can lead to use-after-free bugs
- Threading mistakes surface as native crashes

This raises the bar for native code quality and testing.

### Follow-up / Cross Questions

- Why were many bridge errors non-fatal?
  *Short answer:* Bridge calls were async and serialized, so an exception on one side typically failed just that message, not the whole runtime.
- How do you harden JSI modules for production?
  *Short answer:* Rigorous null/bounds checking, exception boundaries in native code, and careful testing of object lifetimes/ownership before shipping.

---

## Q13. How does Fabric affect layout measurement and synchronization with native views?

### Short Answer

Fabric enforces synchronous, deterministic layout commits using immutable render trees shared between JS and native.

### Deep Explanation

Key changes:

- Layout is computed once per commit
- Native views receive atomic updates
- No partial or out-of-order UI updates

Benefits:

- Eliminates layout tearing
- Improves consistency under heavy updates
- Aligns better with Concurrent React semantics

Costs:

- Stricter assumptions about layout purity
- Custom native views must fully support Fabric APIs
- Bugs surface earlier due to reduced tolerance

Fabric prioritizes correctness over flexibility.

### Follow-up / Cross Questions

- Why does Fabric require immutable trees?
  *Short answer:* Immutability lets the Shadow Tree be computed off the main thread safely, without locks, since nothing can mutate it mid-computation.
- What breaks if a native view mutates layout state?
  *Short answer:* It can desync the Shadow Tree's understanding of layout from what's actually rendered, causing thrashing or visual glitches.

---

## Q14. How do TurboModules change dependency management and build-time guarantees?

### Short Answer

TurboModules move correctness checks from runtime to build time using codegen and typed specs.

### Deep Explanation

Key shifts:

- Native APIs defined via schema files
- Bindings generated at build time
- Missing or mismatched methods fail compilation

Advantages:

- Fewer runtime crashes
- Clear JS-native contracts
- Easier large-team collaboration

Trade-offs:

- Slower iteration when changing native APIs
- Increased build complexity
- Harder dynamic behavior compared to legacy modules

TurboModules favor stability and scale over flexibility.

### Follow-up / Cross Questions

- How does codegen reduce runtime ambiguity?
  *Short answer:* It generates typed native interfaces at build time from a JS spec, so mismatches become compile errors instead of runtime crashes/silent failures.
- When would legacy NativeModules still be justified?
  *Short answer:* Rapid prototyping or highly dynamic APIs, where the overhead of maintaining strict spec files isn't worth it yet.

---

## Q15. How does the New Architecture impact debugging and production observability?

### Short Answer

Debugging shifts from JS-centric tools to mixed JS, C++, and native workflows, increasing operational complexity.

### Deep Explanation

New challenges include:

- Native crashes originating from JSI calls
- Limited stack traces crossing JS ↔ C++ boundaries
- Harder reproduction of lifecycle-sensitive bugs

Observability requires:

- Native crash reporting symbols
- Memory tracking beyond JS heap
- Explicit logging around TurboModule boundaries

Teams must upgrade tooling and practices to maintain reliability.

### Follow-up / Cross Questions

- What tooling gaps exist today?
  *Short answer:* Cross-boundary stack traces (JS → C++ → native) are still fragmented, requiring manual correlation across separate JS and native crash reports.
- How would you train a JS-heavy team for this shift?
  *Short answer:* Pair JS engineers with native-savvy mentors on crash triage, invest in symbolicated crash reporting, and build runbooks for common JSI/TurboModule failure patterns.

---

## Q16. How does the New Architecture interact with Concurrent React features?

### Short Answer

Fabric and JSI make Concurrent React viable by supporting interruptible rendering and synchronous native commits.

### Deep Explanation

The old architecture:

- Could not safely interrupt renders
- Relied on async UI updates
- Made concurrency unpredictable

With Fabric:

- Render trees are immutable
- Commits are atomic
- Native UI stays consistent during interruptions

This enables:

- Better responsiveness under load
- Safer future adoption of concurrent features
- Closer alignment with React core evolution

However, concurrency increases complexity and requires careful state management.

### Follow-up / Cross Questions

- Why was concurrency unsafe before Fabric?
  *Short answer:* The old architecture couldn't guarantee an interrupted/restarted render wouldn't leave native views half-updated, since updates weren't atomic.
- What new bugs can concurrency introduce?
  *Short answer:* Stale closures/state reads if effects aren't cleaned up between interrupted renders, and harder-to-reproduce race conditions in async updates.

---

## Q17. How should teams approach incremental migration to the New Architecture?

### Short Answer

Through staged enablement, strict monitoring, and selective module migration rather than a full rewrite.

### Deep Explanation

Best practices:

- Enable Hermes first
- Audit third-party library readiness
- Migrate critical native modules selectively
- Gate Fabric/TurboModules behind feature flags

Risks of big-bang migration:

- Difficult rollback
- Broad regression surface
- Team overload

Incremental adoption minimizes blast radius and preserves delivery velocity.

### Follow-up / Cross Questions

- What metrics would you monitor during rollout?
  *Short answer:* Crash rate, ANR/hang rate, cold start time, dropped-frame rate, and JS error rate — segmented by New Architecture on/off cohorts.
- How do you maintain dual-architecture code paths safely?
  *Short answer:* Abstract behind feature flags, keep clear ownership of migrated vs. unmigrated modules, and run automated tests against both configurations during the transition.

---

## Q18. Explain the two phases of the New Architecture — build time vs. run time — and which components live in each.

### Short Answer

**Phase 1 (build time):** the build compiles JS to Hermes bytecode and Codegen generates native code from your typed specs. **Phase 2 (run time):** Hermes, JSI, TurboModules, Fabric, Fabric Renderer, and Yoga all operate when the user launches the app. Codegen runs *only* at build time — never at runtime.

### Deep Explanation

- Build time: `bytecode` + Codegen-generated native code are both packaged into the APK/IPA.
- Run time: the two big components are **TurboModules** (native module system) and **Fabric** (renderer), with Hermes, JSI, Yoga, and the Fabric Renderer as their supporting pieces.
- The clean mental split — "Codegen already ran before the app shipped; everything else runs on device" — is a frequent point of confusion worth stating explicitly in an interview.
- This also explains why a Codegen spec change requires a full rebuild and store release, not an OTA update (`topics/build-deployment/build-deployment.md` Q1).

### Follow-up / Cross Questions

- Why can't Codegen run at runtime?
  *Short answer:* It generates *native* source that must be compiled into the binary — there's no compiler on-device, so it has to happen before the artifact ships.
- Which New Architecture component is the reason a spec change can't ship OTA?
  *Short answer:* Codegen — a changed TurboModule/Fabric spec regenerates native interfaces that must be recompiled, which OTA can't do.

---

## Q19. What are Codegen's two actual jobs?

### Short Answer

**Static type checking** (bridging JS's dynamic typing to JSI's C++ static typing) and **generating native code** for TurboModules and Fabric components from your typed JS specs.

### Deep Explanation

- JS is dynamically typed; JSI is written in C++, which is statically typed — Codegen is the type checker resolving that mismatch at the boundary.
- You write typed JS (TypeScript/Flow) describing the module or component's interface; Codegen outputs per-platform native code implementing that interface.
- Result: JS and native communicate directly with a compile-time-verified contract, no bridge, and you don't hand-write the boilerplate.
- Note the direction: **Codegen produces native code for JSI to use — Codegen itself doesn't use JSI.** That relationship gets asked and misstated often.

### Follow-up / Cross Questions

- Does Codegen use JSI?
  *Short answer:* No — it *generates* native code that JSI then uses at runtime; Codegen itself is a build-time tool with no runtime involvement.
- What's the practical benefit beyond type safety?
  *Short answer:* It removes the hand-written per-platform binding boilerplate, cutting the work of creating and maintaining native modules and components.

---

## Q20. Walk through Fabric's three-phase render pipeline.

### Short Answer

**Render** — React builds the element tree, and Fabric creates a corresponding C++ React Shadow Tree. **Commit** — Yoga calculates layout, and the new tree is promoted as the next tree to mount. **Mount** — the shadow tree is transformed into the host view tree with actual pixels on screen.

### Deep Explanation

- **Render phase:** a shadow node is created for each React *host* component (a `<View>` becomes a `<ViewShadowNode>`) — not for composite components. Parent-child relationships are mirrored automatically.
- **Commit phase:** two operations — *layout calculation* (Yoga computes each shadow node's position and size) and *tree promotion* (the new tree becomes the one to mount, representing the latest state).
- **Mount phase:** the Fabric Renderer creates a host view for each shadow node and mounts it, using native graphics APIs (Core Animation on iOS, SurfaceView on Android).
- Knowing the phase names *and* what happens in each is a strong differentiator — most candidates can name Fabric but not describe its pipeline.

### Follow-up / Cross Questions

- Why is a shadow node created only for host components, not composite ones?
  *Short answer:* Composite components are pure JS abstractions that eventually render host components — only the host components correspond to something actually mountable on the platform.
- Which phase does Yoga do its work in?
  *Short answer:* The commit phase — layout calculation is one of that phase's two operations, alongside tree promotion.

---

## Q21. What is Yoga, and where exactly does it fit in the New Architecture?

### Short Answer

Yoga is a cross-platform C++ Flexbox layout engine (present in the old architecture too) that runs during Fabric's **commit phase**, computing the position and size of each React shadow node before the mount phase draws anything.

### Deep Explanation

- It's the reason one style definition produces identical layout on iOS and Android — layout math lives in shared C++, not per-platform code.
- Explains RN's Flexbox-only constraint and its deliberate divergences from web CSS defaults (`flexDirection: column`, `alignItems: stretch`).
- Under the New Architecture, layout became synchronous with the JS thread, eliminating the old architecture's layout "jump" problem when embedding an RN-rendered view in a native screen.
- Yoga is not new — it's the one major component that carried over from the old architecture largely intact.

### Follow-up / Cross Questions

- Was Yoga introduced with the New Architecture?
  *Short answer:* No — it existed in the old architecture too; what changed is that layout now runs synchronously within Fabric's commit phase rather than via an async bridge round trip.
- What concrete bug did asynchronous layout cause in the old architecture?
  *Short answer:* A visible layout "jump" when embedding an RN-rendered view into a native screen, because layout resolved after the view was already placed.

---

## Q22. What specific problems does JSI's *synchronous* capability solve, given async is usually preferable?

### Short Answer

JSI doesn't make everything synchronous — it makes synchronous *possible* where async was genuinely wrong. Three canonical cases: initializing native modules, reading native constants, and native methods that must return a value immediately (clipboard, current location).

### Deep Explanation

- **Module initialization:** some native modules must be ready before first use; doing it asynchronously causes delays or crashes. JSI allows synchronous init at startup.
- **Constants:** device info, platform values, and similar are read constantly — forcing every read through an async bridge message was pure overhead.
- **Immediate-return methods:** clipboard reads, current location, and similar need a value *now*; wrapping them in callbacks or promises was ceremony around an inherently synchronous operation.
- Async remains preferred for most work, because sync calls block the calling thread — the point is having the option, not defaulting to it.

### Follow-up / Cross Questions

- Why was forcing constants through the async bridge specifically wasteful?
  *Short answer:* They're immutable values read frequently — paying a serialize/queue/deserialize round trip for a value that never changes was pure overhead with no benefit.
- What's the risk of overusing synchronous JSI calls?
  *Short answer:* Each one blocks the calling thread until native work completes — a slow synchronous call stalls JS execution and any UI depending on it.

---

## Q23. What are the three threads in a React Native app, and what changed about them?

### Short Answer

**JS thread** (runs the bundle in the JS engine), **Native/UI thread** (native code, rendering, gestures), **Shadow thread** (layout calculation). In the old architecture the Bridge mediated between JS and native; the New Architecture replaces that mediation with JSI's direct calls.

### Deep Explanation

- Old architecture's bridge was **asynchronous** (one layer submits and waits, even when unnecessary), **single-threaded** (JS computation all on one thread), and carried **serialization overhead** (JSON encode/decode on every crossing).
- JSI removes the mediation entirely — JS holds direct references to native objects and invokes methods on them, like holding a DOM element reference on web.
- The threads still exist; what changed is how they communicate.
- Reanimated adds a fourth context — a second JS runtime on the UI thread for worklets (`topics/animations/animations-gestures.md`).

### Follow-up / Cross Questions

- Name the bridge's three specific limitations.
  *Short answer:* Asynchronous (forced waiting even when unnecessary), single-threaded (all JS computation on one thread), and serialization overhead (JSON encode/decode on every crossing).
- What's the web analogy for how JSI exposes native objects to JS?
  *Short answer:* Holding a DOM element reference — `const el = document.createElement('div')` gives JS a handle it can call methods on directly; JSI gives JS the same kind of direct handle on native objects.

---

## Q24. How does TurboModules' lazy loading actually work, and what did it replace?

### Short Answer

It replaced the legacy bridge-based module system, where *every* native module was initialized at startup whether used or not. TurboModules let JS hold references that resolve on first use, so a module loads only when actually required.

### Deep Explanation

- Old system: every native module (Bluetooth, geolocation, file storage) initialized during startup, even in a session where the user never touches them.
- New system: JS holds a reference; the native module is instantiated on first actual access — directly improving app start-up time.
- Because JSI is C++, the same module logic can be written once and exposed to Java/Objective-C via bindings, reducing per-platform porting work.
- Combined with Hermes bytecode precompilation, this is one of the two concrete, measurable startup wins of the New Architecture.

### Follow-up / Cross Questions

- Why does writing module logic in C++ reduce cross-platform work?
  *Short answer:* C++ runs on Android, iOS, Windows, and macOS and can bind to Java/Objective-C — so one implementation is shared and only thin per-platform bindings are written.
- When does lazy loading deliver little benefit?
  *Short answer:* When the first screen immediately exercises most registered modules — there's no gap between app start and first use to save.

---

## Q25. Trace the complete end-to-end flow of the New Architecture at app launch.

### Short Answer

Bytecode loads into Hermes → JS communicates with native via JSI (no bridge) → native modules are implemented as TurboModules over JSI → React components translate to native views via Fabric → Yoga calculates layout → Fabric Renderer draws using native graphics APIs.

### Deep Explanation

1. **Hermes** loads the precompiled bytecode — no on-device parse/compile step.
2. **JSI** provides direct JS↔native communication, replacing the bridge's serialize-and-queue model.
3. **TurboModules** implement native modules over JSI, lazily instantiated on first use.
4. **Fabric** translates React components into native views, also over JSI.
5. **Yoga** computes layout (position, size, alignment) during the commit phase.
6. **Fabric Renderer** draws to screen via Core Animation (iOS) / SurfaceView (Android), handling animations, gestures, and accessibility.

Being able to narrate this whole chain in order — and name which component does what at each step — is the single strongest signal on this topic in an interview.

### Follow-up / Cross Questions

- Where does Codegen appear in this runtime flow?
  *Short answer:* Nowhere — it already ran at build time; the native code it generated is what TurboModules and Fabric are executing here.
- Which step would you point to if asked "where did the bridge go?"
  *Short answer:* Steps 2–4 — JSI now handles what the bridge mediated, for both native modules (TurboModules) and rendering (Fabric).

---

## Attribution

Q18–Q25 were written for this repo but informed by [anisurrahman072's *React Native — Ultimate Guide on New Architecture in depth*](https://github.com/anisurrahman072/React-Native-Advanced-Guide/blob/master/New-Architecture/New-Architecture-in-depth.md), which is worth reading in full — it covers the build/runtime phase split, the Fabric render pipeline, and the component relationships more thoroughly than most sources. The explanations above are original; the topic structure and several framings (the two-phase model, Codegen's two jobs, the end-to-end flow) follow that guide's organization.
