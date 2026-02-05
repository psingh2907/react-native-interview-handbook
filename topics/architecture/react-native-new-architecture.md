# React Native New Architecture (Hermes, JSI, Fabric, TurboModules)

## Metadata

- Difficulty: Advanced
- Experience Level: 5–8 years
- Last Updated: 2026-02-05
- Source: Combined analysis of React Native New Architecture documentation and ecosystem materials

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
- Which parts of the old bridge model still exist today?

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
- What debugging challenges does Hermes introduce?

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
- When would Static Hermes not be worth the trade-off?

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
- What risks come with synchronous native calls?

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
- What happens if a TurboModule blocks the JS thread?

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
- How does Fabric interact with Concurrent React?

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
- How do you measure gains objectively?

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
- What rollback strategies are essential?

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
- Why does removing the bridge shift memory risk?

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
- How would you justify migration to non-technical stakeholders?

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
- How would you profile startup regressions after migration?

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
- How do you harden JSI modules for production?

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
- What breaks if a native view mutates layout state?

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
- When would legacy NativeModules still be justified?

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
- How would you train a JS-heavy team for this shift?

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
- What new bugs can concurrency introduce?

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
- How do you maintain dual-architecture code paths safely?
