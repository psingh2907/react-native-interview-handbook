# Android Native Internals for React Native Developers

## Metadata

- Difficulty: Advanced
- Experience Level: 5–8 years
- Last Updated: 2026-08-07
- Source: Android platform documentation + React Native Android runtime internals, framed for RN developers who bridge native modules but may not have deep standalone-Android background

## Why this section exists

You've bridged native modules in Kotlin (NFC, and Android-side work across multiple companies). Interviewers testing "senior" RN candidates increasingly probe whether you understand the Android platform underneath the bridge, not just the JS side of it. Every question here ties back to how it affects a React Native app specifically.

---

## Q1. What actually happens between a user tapping your app icon and your first React component rendering?

### Short Answer

Android creates the process and `Application`/`MainApplication` object, then starts `MainActivity` (a `ReactActivity`), which spins up the `ReactInstanceManager`/`ReactHost`, loads the JS bundle into Hermes, and only then does React reconciliation produce the first native view tree.

### Deep Explanation

Sequence:

1. **Process creation** — the OS forks a new Zygote-based process, loads the Android Runtime (ART), and instantiates your `Application` subclass (`MainApplication` in RN projects). This is where `SoLoader.init()` and native library loading happen.
2. **Activity creation** — `MainActivity` (extends `ReactActivity`) is created, `onCreate()` runs, and it delegates to `ReactActivityDelegate` to create the `ReactRootView` / `ReactHost`.
3. **JS engine init** — Hermes is initialized, and the JS bundle (either from Metro in dev or a bundled `.hbc` file in release) is loaded and executed.
4. **Bridge/JSI setup** — native modules register themselves (TurboModule registry in New Architecture), JSI bindings are established.
5. **First render** — JS calls into React, which produces a tree that Fabric's Shadow Tree computes layout for, and only then are native Android `View`s actually created/mounted.

The gap between step 1 and step 5 is your "time to first frame" — most startup optimization work targets shrinking this window.

### Follow-up / Cross Questions

- What's the difference between a cold start, warm start, and hot start, and which one does startup optimization work actually target?
  *Short answer:* Cold = process not running, full init from scratch (worst case, and what most startup optimization targets since it's the most measured/impactful). Warm = process alive but Activity destroyed, skips process/Application init. Hot = Activity just resumed from background, fastest, little to optimize.
- Where would you add a trace/marker to measure "time to interactive" precisely?
  *Short answer:* Right after `Application.onCreate()` begins, and right at the first Fabric commit/first drawn frame — using Android's `Trace` API or custom timestamps logged to a metrics pipeline.

---

## Q2. Explain the Activity lifecycle and exactly where a React Native app hooks into it.

### Short Answer

`ReactActivity` overrides the standard Android lifecycle methods (`onCreate`, `onResume`, `onPause`, `onDestroy`, etc.) and forwards each one to the `ReactInstanceManager`/`ReactHost`, which in turn notifies JS via the `AppState` module.

### Deep Explanation

- `onCreate()` → creates the `ReactRootView`, starts loading JS.
- `onResume()` → tells the JS instance the app is in the foreground (`AppState` becomes `'active'`).
- `onPause()` → app is losing focus (multi-window, a dialog, or backgrounding) — `AppState` becomes `'inactive'`/`'background'` depending on the exact transition.
- `onDestroy()` → tears down the `ReactInstanceManager` if the activity is truly finishing (not just a configuration change).

A critical, often-missed detail: **configuration changes** (rotation, dark mode toggle, locale change) by default destroy and recreate the Activity unless you declare `android:configChanges` in the manifest and handle it — RN's `ReactActivity` typically handles orientation this way to avoid a full JS reload on rotation.

### Follow-up / Cross Questions

- What happens to your JS state if a configuration change is *not* handled and the Activity is recreated?
  *Short answer:* The Activity and its `ReactRootView` are destroyed and recreated, which can force full JS re-execution/re-render — in-memory JS state is lost unless it was persisted separately (e.g., AsyncStorage, Redux persist).
- How does `onSaveInstanceState` relate (or not relate) to React state?
  *Short answer:* It doesn't automatically — that's Android's native bundle-based restoration; React state needs its own persistence layer to survive Activity recreation.

---

## Q3. What is an ANR, what causes one, and how would you debug a React Native app that's showing ANRs in the Play Console?

### Short Answer

An ANR (Application Not Responding) fires when the main/UI thread is blocked for too long (roughly 5 seconds for input dispatch, shorter for broadcast receivers) — the OS shows a "app isn't responding" dialog. In RN, the most common cause is a native module method doing blocking work synchronously on the main thread.

### Deep Explanation

Common RN-specific ANR causes:

- A **TurboModule/NativeModule method** that does disk I/O, a blocking network call, or heavy computation synchronously instead of on a background thread.
- **JSI synchronous calls** that end up blocking on native work with no timeout.
- Excessive **Shadow Tree/layout computation** on the main thread if it's not offloaded correctly.
- A poorly implemented **native UI component** (`ViewManager`) doing expensive work in `onMeasure`/`onLayout`.

Debugging approach:

- Play Console gives you ANR stack traces (via Android Vitals) — look at which thread was blocked and what call was on top of the stack.
- Use `StrictMode` in debug builds to catch disk/network-on-main-thread violations early.
- Systrace/Perfetto to see main thread activity around the ANR window.

### Follow-up / Cross Questions

- Why does the JS thread being blocked *not* directly cause an Android ANR? (Because the JS thread is separate from the Android main/UI thread — but a *native module* blocking the UI thread while handling a JS call does.)
  *Short answer:* ANR is measured against the Android main/UI thread specifically, a separate thread from RN's JS thread — JS blocking makes the UI unresponsive but doesn't itself trip the OS watchdog unless it cascades into a native module blocking the UI thread too.
- How would you enforce that native module authors on your team don't accidentally block the main thread?
  *Short answer:* Code review checklists for native module PRs, `StrictMode` enabled in debug/CI builds to catch violations early, and static analysis where feasible.

---

## Q4. Describe React Native's threading model on Android — which native OS threads exist, and what runs on each?

### Short Answer

At minimum: the **Main/UI thread** (Android's own, required for all View operations), the **JS thread** (where Hermes executes your JavaScript), and one or more **native modules threads** for async native work. Fabric adds a background thread for layout calculation off the UI thread.

### Deep Explanation

- **Main/UI thread**: owned by Android, mandatory for `View` creation, layout application, and touch dispatch. RN must always marshal actual view mutations back to this thread.
- **JS thread**: a single dedicated thread running Hermes. All your JS — component logic, hooks, state updates — runs here, never on the UI thread.
- **Native Modules thread**: legacy architecture ran most native module methods on a shared background thread by default (unless marked otherwise); TurboModules can be configured per-module.
- **Shadow/Layout thread (Fabric)**: New Architecture can compute layout off the main thread since the Shadow Tree is immutable and thread-safe by design, only committing to the main thread when applying final view mutations.

The old bridge's async messaging existed specifically to keep JS-thread work from ever blocking the UI thread directly — New Architecture's JSI still respects this separation for UI operations, even though it allows synchronous JS↔native calls where appropriate.

### Follow-up / Cross Questions

- Why can't arbitrary JS run directly on the UI thread?
  *Short answer:* It would compete directly with touch dispatch and view rendering for the same thread's time, degrading responsiveness even if the JS itself is fast.
- If JSI allows synchronous calls, what stops someone from writing a native method that blocks the UI thread by mistake?
  *Short answer:* Nothing automatic — it's a design/discipline responsibility of the module author; some TurboModule configs let you specify a dedicated queue, but misuse is still possible.

---

## Q5. What's the difference between JVM/Dalvik and ART, and does it matter for a React Native app?

### Short Answer

Dalvik (older, replaced) and ART (Android Runtime, current) both execute Android's native Java/Kotlin code compiled to DEX bytecode — but this is a separate runtime from Hermes, which executes your *JavaScript*. They coexist: ART runs your native module code, Hermes runs your JS.

### Deep Explanation

- ART does ahead-of-time (AOT) and just-in-time (JIT) compilation of DEX bytecode to native machine code, replacing Dalvik's older JIT-only model, improving app performance and battery life.
- This matters for RN because your **native modules** (Kotlin/Java code) run under ART, while your **JS bundle** runs under Hermes — two separate runtimes, two separate heaps, two separate GC behaviors, bridged via JNI/JSI.
- A memory leak in ART-managed native code (e.g., a native module holding a strong reference to an Activity) is invisible to JS-side memory profiling tools and vice versa.

### Follow-up / Cross Questions

- If you see a memory leak, how do you determine whether it's in the JS heap or the native (ART) heap?
  *Short answer:* Hermes's own memory/heap snapshot tooling (via Flipper or Chrome DevTools) for the JS side; Android Studio's Memory Profiler for the native/ART side — if it only shows up in one, that tells you which side it's on.
- What Android tooling would you use to profile native-side memory specifically (e.g., Android Studio Profiler, LeakCanary)?
  *Short answer:* Android Studio Memory Profiler (native allocation tracking), `dumpsys meminfo`, and LeakCanary for managed-heap object leaks (LeakCanary itself only covers the managed heap, not native allocations).

---

## Q6. Explain JNI and how it relates to what React Native's bridge/JSI actually does under the hood on Android.

### Short Answer

JNI (Java Native Interface) is Android's mechanism for Java/Kotlin code to call into C/C++ and vice versa. React Native's core (both the old bridge and JSI) is implemented in C++, and JNI is the glue that lets that C++ core talk to the Kotlin/Java side of your native modules on Android.

### Deep Explanation

- RN's core runtime (Hermes integration, the Shadow Tree/Fabric, JSI) is C++, shared across platforms.
- On Android specifically, your Kotlin/Java `NativeModule`/`TurboModule` classes are invoked from that C++ layer via JNI bindings that RN generates/maintains.
- This is different from iOS, where the C++ core talks to Objective-C/Swift more directly through Objective-C++ bridging rather than a JNI-style boundary.
- JNI crossings have real overhead (context switching, marshaling primitive/object types) — this is one of the layers JSI was designed to minimize compared to the old bridge's JSON serialization, but JNI itself doesn't disappear on Android; TurboModules still cross it, just with typed, codegen'd bindings instead of ad hoc reflection.

### Follow-up / Cross Questions

- Why is a JNI crossing considered expensive relative to a pure C++ function call?
  *Short answer:* It requires marshaling between Java/Kotlin object representations and native C++ types plus JNI's own reference-management bookkeeping — none of that exists in an in-process C++ call.
- Does JSI eliminate JNI on Android, or just make what crosses it more efficient? (The latter — Android native modules still ultimately cross the Java↔C++ boundary via JNI; JSI mainly restructures the JS↔C++ side.)
  *Short answer:* The latter — Android native modules still cross Java↔C++ via JNI; JSI restructures and speeds up the JS↔C++ side, but the Kotlin/Java↔C++ hop still goes through JNI, just with typed, codegen'd bindings instead of ad hoc reflection.

---

## Q7. What are Gradle build variants and flavors, and how would you use them in a React Native project with multiple environments (dev/staging/prod)?

### Short Answer

Build **types** (debug/release) control compilation settings like minification and signing; **flavors** let you define entirely separate variants (e.g., dev/staging/prod) with different app IDs, API endpoints, and resources, and Gradle combines type × flavor into a full build variant matrix.

### Deep Explanation

- Typical RN setup: `productFlavors { dev { applicationIdSuffix ".dev" }, staging { ... }, prod { ... } }`, each pointing at different `google-services.json`/API base URLs, often paired with `.env` files consumed at JS build time (e.g., via `react-native-config`).
- Combined with build types, you get variants like `devDebug`, `prodRelease`, each independently signable and installable side-by-side on one device (thanks to differing `applicationId`).
- R8/ProGuard rules typically only apply to `release` builds — a common bug source is code that works in debug (unminified) and breaks in release due to a missing keep rule for a reflectively-accessed native module class.

### Follow-up / Cross Questions

- You ship a release build and a native module silently stops working — what's your first hypothesis? (R8 stripped or renamed a class/method the JNI/TurboModule registry expects by exact name.)
  *Short answer:* R8/ProGuard stripped or renamed a class/method accessed reflectively or via JNI by exact name, and keep rules weren't configured for it.
- How do flavors interact with Metro's JS bundle — does the JS bundle know which flavor it's running under, and how would you wire that up?
  *Short answer:* Metro doesn't know about Gradle flavors directly — flavor-specific config is typically wired via `.env` files (e.g., `react-native-config`) or build-time environment variables that JS reads at runtime.

---

## Q8. What's the difference between an APK and an AAB (Android App Bundle), and does it change anything about how your React Native app is built or tested?

### Short Answer

An APK is a single installable package; an AAB is a publishing format Google Play uses to generate optimized, device-specific APKs (via Dynamic Delivery) — smaller downloads for end users, but you can't directly `adb install` an AAB without generating APKs from it first (e.g., via `bundletool`).

### Deep Explanation

- AAB splits by ABI (CPU architecture — relevant since RN apps ship native `.so` libraries per architecture: arm64-v8a, armeabi-v7a, x86, x86_64), density, and language, so a user only downloads what their device needs.
- This matters for RN specifically because Hermes and any native modules with native code ship architecture-specific binaries — without AAB splitting, every user downloads all architectures' worth of native libraries, bloating the APK.
- For local testing you generate a universal or device-specific APK from the AAB using `bundletool`, since Play Store-side splitting doesn't happen for sideloaded installs.

### Follow-up / Cross Questions

- If a crash only reproduces on a Play-Store-installed build but not your local release APK, what's a likely explanation? (Play Feature Delivery / native library ABI splitting behaving differently, or Play App Signing re-signing the bundle differently than local builds.)
  *Short answer:* Play App Signing re-signing the bundle differently than a local build, or ABI/library splitting shipping a different set of native libraries to that specific device than your local universal APK included.

---

## Q9. Android has aggressive background execution limits (Doze, App Standby, background service restrictions). How does this affect a React Native feature like background sync or background downloads?

### Short Answer

JS timers and most React Native code do not reliably execute while the app is backgrounded or the device is in Doze — background work needs to be handed off to Android-native mechanisms like `WorkManager`, a foreground `Service`, or platform download managers, not left running in the JS thread.

### Deep Explanation

- Since Android 6.0 (Doze) and subsequent versions, the OS aggressively suspends background CPU/network/wakelock access for apps not in active use, batching what background work is still permitted into maintenance windows.
- A JS `setInterval`-based "sync every 30 seconds" approach will simply stop firing once the app is backgrounded for more than a few minutes.
- The correct pattern for something like the offline-first sync queue: use `WorkManager` (via a native module, or a library wrapping it) to schedule reliable, constraint-aware background work (e.g., "run when network is available"), or `DownloadManager`/`WorkManager` for large downloads that must survive app backgrounding — this is exactly why background downloads on iOS/Android typically need native handling rather than pure JS.
- Headless JS (Android-specific RN feature) lets you run a JS function when the app is backgrounded, but it's still constrained by these same OS-level background execution limits and isn't a substitute for `WorkManager` on long-running or deferred work.

### Follow-up / Cross Questions

- What's the difference between Headless JS and a foreground Service for a long-running task, and when would you pick one over the other?
  *Short answer:* Headless JS suits short, infrequent tasks that can tolerate OS scheduling discretion (periodic sync); a foreground Service suits long-running, user-visible work (active download/call) needing a persistent notification and stronger execution guarantees.
- How would `WorkManager`'s constraint system (network required, charging required, etc.) change how you design a sync queue's retry logic?
  *Short answer:* Design retries as constraint-driven (“retry when network available”) rather than pure timer-based backoff, since WorkManager itself defers/holds work until constraints are met instead of you polling for connectivity.

---

## Q10. What's the difference between the Java/Kotlin heap and native heap on Android, and how would you diagnose a memory leak that only shows up after heavy native module usage (e.g., NFC/BLE session churn)?

### Short Answer

The managed (ART) heap holds your Kotlin/Java objects and is garbage collected automatically; native code (C/C++, and anything a native library allocates outside the JVM) uses a separate native heap that ART's GC doesn't manage — leaks there require native profiling tools, not just `LeakCanary`.

### Deep Explanation

- A classic RN-adjacent leak pattern: a native module registers a listener/callback (e.g., an NFC session delegate or a BLE connection callback) that holds a strong reference to the Activity or ReactContext, and that reference is never released when the module/session ends — this leaks the Activity on the *managed* heap and is catchable with `LeakCanary`.
- A different class of leak — native buffers, JNI global references not released, or native library internals holding memory — lives on the *native* heap and requires Android Studio's Memory Profiler (native allocation tracking) or `dumpsys meminfo`, not `LeakCanary`.
- For BLE/NFC specifically: session objects, characteristic subscriptions, and connection callbacks are common leak sources if `disconnect()`/`close()`/unregister calls aren't guaranteed to run on every exit path (including app backgrounding mid-session).

### Follow-up / Cross Questions

- Why wouldn't LeakCanary catch a native-heap leak?
  *Short answer:* It instruments the managed (ART) heap's object graph; it has no visibility into native/C++ allocated memory outside the JVM's object graph.
- Walk through the cleanup path you'd implement to guarantee a BLE session is always torn down, even if the JS side never calls a "disconnect" method explicitly (e.g., app killed mid-session).
  *Short answer:* Tie cleanup to lifecycle-aware callbacks (Activity `onDestroy`/`onStop` or a process-death-safe mechanism) rather than relying solely on a JS-side “disconnect” call that might never arrive if the app is killed abruptly.

---

## Q11. How does the runtime permissions model work on Android, and what changed around BLE/location permissions in Android 12+? How does this surface to your JS layer?

### Short Answer

Since Android 6.0, dangerous permissions (location, camera, BLE-adjacent, etc.) must be requested at runtime, not just declared in the manifest; Android 12 introduced `BLUETOOTH_SCAN`/`BLUETOOTH_CONNECT` as separate runtime permissions, decoupling BLE from requiring `ACCESS_FINE_LOCATION` (with a `neverForLocation` flag option) — a native module has to request these natively and report the result back to JS.

### Deep Explanation

- Pre-Android 12: BLE scanning required `ACCESS_FINE_LOCATION` at runtime (a historical quirk, since BLE beacons can be used for location inference), which confused users when a non-location app asked for location permission.
- Android 12+: `BLUETOOTH_SCAN` and `BLUETOOTH_CONNECT` are their own runtime permissions; if you declare `usesPermissionFlags="neverForLocation"` on the scan permission, you can skip requesting location entirely if your app truly doesn't derive location from BLE.
- A native module handling this needs to: check `targetSdkVersion` and OS version branching, call `ActivityCompat.requestPermissions`, handle the async callback in `onRequestPermissionsResult`, and surface a Promise/event back to JS — this is inherently native-side logic since JS has no direct API for Android's permission dialogs.

### Follow-up / Cross Questions

- If your app targets an older `targetSdkVersion`, does it still get the new granular BLE permissions, or the old location-based one? (Behavior is tied to `targetSdkVersion`, not just OS version — a common source of "works on my device, not in production" bugs.)
  *Short answer:* Behavior is tied to `targetSdkVersion`, not just OS version — an app targeting an older SDK still goes through the legacy location-based BLE flow even on a new OS. A common source of “works on my device, fails elsewhere” bugs.
- How would you design the JS-facing API for a permission request so callers don't need to know which Android version's rules apply?
  *Short answer:* Abstract the actual permission constants/flow behind one native method (e.g., `requestBlePermissions()`) that branches internally by OS version, so JS callers never need to know which rules apply.

---

## Q12. Explain how Fabric's Shadow Tree relates to Android's own View measure/layout/draw pipeline. Where does RN's layout end and Android's native layout begin?

### Short Answer

Fabric computes layout (via Yoga, the flexbox engine) off the main thread against an immutable Shadow Tree, then commits the final positions/sizes to real Android `View`s, which still go through Android's own `onMeasure`/`onLayout`/`onDraw` for actual rendering — RN doesn't replace Android's rendering pipeline, it drives it.

### Deep Explanation

- JS describes a component tree → Fabric's C++ layer builds/updates the Shadow Tree → Yoga computes flexbox layout against that tree, entirely off the Android main thread.
- Once a commit is ready, Fabric applies the resulting frame/position data to actual Android `View` objects (or `ViewGroup`s for custom native components), which then go through Android's normal `onMeasure`/`onLayout`/`onDraw` to actually render pixels.
- Custom native UI components (`ViewManager`s) still implement standard Android view logic (`onMeasure` etc.) if they need custom drawing/measurement beyond what Yoga-driven layout provides — RN doesn't shield you from Android's View system when you write a native UI component, it composes with it.

### Follow-up / Cross Questions

- If a custom native `ViewManager` does expensive work in `onMeasure`, does that block the JS thread, the Fabric layout thread, or the Android main thread? (The Android main thread — measure/layout/draw for actual Views always runs there, regardless of where Fabric computed its own shadow layout.)
  *Short answer:* The Android main thread — actual View measure/layout/draw always runs there regardless of where Fabric computed its own shadow layout.
- Why must the final commit/mutation step still happen on the main thread even though Shadow Tree computation doesn't?
  *Short answer:* Only the main thread is allowed to create/mutate real Android View objects; Shadow Tree computation is thread-safe data/layout math, but applying it to real UI requires the OS-mandated main-thread-only view APIs.

---

## Q13. What's `SoLoader`, and why does React Native depend on it at Android app startup?

### Short Answer

`SoLoader` is Facebook/Meta's library for loading native (`.so`) shared libraries on Android more reliably and efficiently than the platform default, and RN depends on it to load its own native C++ libraries (Hermes, the JSI/Fabric native core, and any native modules with native code) at startup.

### Deep Explanation

- Standard Android `System.loadLibrary` can be slow or fail in certain APK/split configurations (especially with Android App Bundles and native library compression); `SoLoader` adds support for things like backup extraction paths, better handling of split APKs, and dependency resolution between native libraries.
- `MainApplication.onCreate()` typically calls `SoLoader.init(this, ...)` before any RN native code runs — if this is misconfigured (e.g., in a custom Application class that doesn't call it, or calls it too late), you get native library load failures/crashes very early in startup, often manifesting as a confusing `UnsatisfiedLinkError`.

### Follow-up / Cross Questions

- You see `UnsatisfiedLinkError` referencing a Hermes or RN core symbol only on certain devices/architectures in production — what would you check first? (ABI split configuration, whether the given architecture's `.so` was actually included in the AAB/APK variant that shipped to that device.)
  *Short answer:* Whether that device's ABI (architecture) actually had its native library included in the shipped APK/AAB variant — likely an ABI-splitting configuration gap.

---

## Q14. What's the actual mechanism for how a native module method result gets back to a JS `Promise` or callback on Android, and what threading guarantees exist around it?

### Short Answer

A native method exposed via `@ReactMethod` (legacy) or a TurboModule spec accepts a `Promise` object (or callback) as a parameter; the native code does its work — often on a background thread — and calls `promise.resolve(...)`/`promise.reject(...)`, which RN's runtime marshals back into a JS Promise resolution on the JS thread.

### Deep Explanation

- The native method itself may be invoked on a designated native modules thread (legacy) or per TurboModule threading configuration; regardless of which native thread runs the actual work, resolving/rejecting the Promise triggers a hop back to the JS thread to actually settle the JS-side Promise — application code should never assume the resolve/reject call itself executes synchronously with the JS `await`.
- A common mistake: doing blocking I/O directly inside the `@ReactMethod` function body without dispatching it to a background thread/coroutine first, which — depending on threading configuration — can stall other queued native calls or, worse, the main thread if the module isn't threaded correctly.
- With Kotlin coroutines, a common modern pattern is launching a coroutine (e.g., on `Dispatchers.IO`) inside the native method and resolving the Promise from the coroutine's continuation, keeping the calling thread free.

### Follow-up / Cross Questions

- What happens if a native module never calls `resolve` or `reject` — does the JS `await` hang forever, time out, or throw? (It hangs indefinitely; RN doesn't impose a default timeout — you must implement one if needed.)
  *Short answer:* It hangs indefinitely; RN imposes no default timeout — you must implement one if needed.
- How would you structure a native module method that needs to both do async work *and* guarantee it never blocks whatever thread it's invoked on?
  *Short answer:* Launch the actual work on a background dispatcher/coroutine (e.g., `Dispatchers.IO`) immediately, returning control to the caller thread right away, then resolve/reject the Promise from within that coroutine once work completes.

---

## Q15. From a senior-engineer standpoint: if a company asked you to reduce Android app startup time by 30%, where would you actually look, given what you know about RN's Android startup sequence?

### Short Answer

Profile first (don't guess), then work backward through the startup sequence from Q1 — process/Application init, native library loading, JS bundle parse/execution, and first commit — since each stage has different, largely independent optimization levers.

### Deep Explanation

Likely levers, roughly in the order most RN teams find impactful:

- **Bundle format**: ensure Hermes bytecode precompilation is enabled (not parsing raw JS at startup) — this is table stakes, not optional, for any production RN app.
- **`Application.onCreate()` bloat**: audit everything running before `SoLoader.init()`/RN instance creation — third-party SDK initializations (crash reporting, analytics) are common culprits if done synchronously and eagerly.
- **Lazy TurboModule loading**: confirm modules are actually lazy-loaded (New Architecture default) rather than eagerly initialized (a common regression if a module is referenced somewhere during startup unintentionally).
- **JS-side startup work**: audit what runs before the first meaningful screen renders — synchronous JS work (large imports, eager state hydration) on the JS thread directly delays first render.
- **Native library size/ABI splitting**: confirm AAB splitting is actually configured correctly (see Q8) so devices aren't loading unnecessary native code.

Measurement: Android Vitals' cold-start metrics in Play Console, plus custom `TimeToDisplay`/systrace markers around each stage above, so you can attribute the 30% to specific stages rather than a single generic "startup" number — this directly connects to how you'd defend a startup-optimization metric on your resume (see the Metrics-defense section in the resume deep-dive file).

### Follow-up / Cross Questions

- Which of these levers would you expect to have diminishing returns first, and why?
  *Short answer:* Native library/ABI splitting — it's a one-time packaging fix; ongoing wins usually keep coming from JS execution and third-party SDK init audits, since those can regress repeatedly as the app grows.
- How would you set up a regression alert so a future PR doesn't silently reintroduce a startup regression?
  *Short answer:* Automated cold-start benchmarks in CI (scripted measurement on a reference device/emulator) with a threshold that fails the build or alerts if a PR regresses beyond a set tolerance.

---

## Cross-reference

Pair this with `topics/architecture/react-native-new-architecture.md` (JSI/Fabric/TurboModules from the RN side) and the native-module and payment/security questions in `topics/behavioral-resume-qna/resume-deep-dive.md` (your actual Kotlin bridging work at Webmobril and Gojoko) — several questions above are designed to connect directly to what you'll be asked about your own resume.
