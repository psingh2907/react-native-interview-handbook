# iOS Native Internals for React Native Developers

## Metadata

- Difficulty: Advanced
- Experience Level: 5–8 years
- Last Updated: 2026-08-07
- Source: Apple platform documentation + React Native iOS runtime internals, framed for RN developers who bridge native modules in Swift but may not have deep standalone-iOS background

## Why this section exists

You've bridged native modules in Swift (Brightcove Video SDK at upGrad) and shipped fintech/security-sensitive iOS apps (Gojoko). This mirrors the Android internals file — same idea, different platform. Where the two platforms diverge in ways that matter for interview answers, that's called out explicitly.

---

## Q1. What actually happens between a user tapping your app icon and your first React component rendering, on iOS?

### Short Answer

`dyld` loads the app binary and dynamic libraries, `UIApplicationMain`/the `App`/`AppDelegate` lifecycle starts, `AppDelegate` (via `RCTAppDelegate` in modern RN) creates the `RCTBridge`/`RCTHost`, Hermes initializes and executes the JS bundle, and only then does React reconciliation produce a view tree Fabric mounts as real `UIView`s.

### Deep Explanation

1. **Binary loading** — `dyld` (the dynamic linker) loads your executable and all linked dynamic frameworks/libraries before any of your code runs. This step alone is a meaningful chunk of iOS cold-start time, especially with many dynamic frameworks.
2. **App lifecycle start** — `UIApplicationMain` runs, `AppDelegate.application(_:didFinishLaunchingWithOptions:)` fires; in an RN app this is where `RCTAppDelegate` sets up the bridge/`RCTHost`.
3. **JS engine init** — Hermes initializes, loads the JS bundle (from Metro in dev, or a precompiled `.hbc`/JS bundle embedded in the app in release).
4. **Bridge/JSI setup** — native modules register (TurboModule registry), JSI host objects/functions are installed.
5. **First render** — JS renders, Fabric's Shadow Tree computes layout (Yoga), and native `UIView`s are created and added to the view hierarchy.

### Follow-up / Cross Questions

- What's the practical difference between reducing "binary load time" vs "JS execution time" as two separate startup optimization targets?
  *Short answer:* Binary load time (fewer dynamic frameworks, smaller executable) is a native/build-config lever entirely separate from JS execution time (bundle size, Hermes precompilation); improving one doesn't automatically improve the other, so each needs its own instrumentation and fixes.
- Where would you instrument iOS-side timing to isolate `dyld`/AppDelegate time from JS bundle execution time?
  *Short answer:* Instruments' App Launch template, or explicit `os_signpost`/custom timestamp markers at AppDelegate entry, RCTBridge/RCTHost creation, and first Fabric commit.

---

## Q2. Walk through the app/view lifecycle on iOS and where React Native hooks in — AppDelegate, SceneDelegate, and RCTRootView.

### Short Answer

`AppDelegate` (and `SceneDelegate` for multi-window/multi-scene support since iOS 13) manages app-level lifecycle events (foreground/background/terminate); RN's `RCTRootView` is a `UIView` embedded inside your view controller hierarchy that hosts the actual React-rendered content and receives lifecycle-relevant notifications (e.g., `UIApplicationDidBecomeActiveNotification`) which RN forwards to JS as `AppState` changes.

### Deep Explanation

- Apps supporting multiple windows/scenes (iPad multitasking) route lifecycle events through `SceneDelegate` instead of solely `AppDelegate` — RN apps need to handle both paths correctly if scene support is enabled, or lifecycle events can be missed.
- `RCTRootView` isn't a full-screen singleton by necessity — you can embed multiple `RCTRootView`s in a single native app (common in "brownfield" integration, mixing native screens with RN screens), each with its own module name pointing at a different JS entry component.
- `AppState`'s JS-visible states (`active`, `background`, `inactive`) map to specific native notifications: `inactive` specifically captures transient states iOS has that Android doesn't cleanly map to (e.g., mid-transition during a phone call interruption or the app switcher).

### Follow-up / Cross Questions

- In a brownfield app with multiple `RCTRootView`s, do they share one JS instance/bridge or run independently? (Typically share one `RCTBridge`/`RCTHost` — multiple root views, one JS runtime.)
  *Short answer:* Typically share one `RCTBridge`/`RCTHost` — multiple root views render into the same JS runtime, each pointing at a different JS entry component.
- What iOS-only `AppState` value exists that Android doesn't have a direct equivalent for, and why?
  *Short answer:* `inactive` — a transient state (e.g., mid-interruption like an incoming call or the app switcher) that iOS has explicitly, without a clean Android equivalent.

---

## Q3. Explain ARC (Automatic Reference Counting) and how a retain cycle could realistically happen in a native module you write.

### Short Answer

ARC automatically inserts retain/release calls at compile time based on strong/weak/unowned reference semantics — unlike Android's ART, there's no tracing garbage collector, so a retain cycle (two objects strongly referencing each other) leaks memory permanently unless broken with a `weak` or `unowned` reference.

### Deep Explanation

- Common RN-native-module retain cycle: a native module holds a strong reference to a delegate/callback closure that captures `self`, while that closure is stored on an object `self` also strongly references (e.g., a Bluetooth/NFC session delegate pattern, directly relevant to bridging work you've done on Android — the iOS equivalent bug is structurally the same idea, different mechanism).
- Escaping closures passed to async APIs (`DispatchQueue.async`, completion handlers) capture variables strongly by default — capturing `self` in a long-lived escaping closure without `[weak self]` is one of the most common iOS memory leak patterns in native module code.
- Unlike Android, where LeakCanary can heuristically detect leaked Activities, iOS leak detection relies more on manual tooling (Xcode's Memory Graph Debugger, Instruments' Leaks/Allocations templates) since there's no GC to trigger a "this should have been collected" signal.

### Follow-up / Cross Questions

- Why does `[weak self]` alone sometimes not be enough, and you also need `guard let self = self else { return }` inside the closure body?
  *Short answer:* Once weak, `self` becomes optional inside the closure — without safely unwrapping it, you either silently no-op or risk inconsistent behavior if `self` has already been deallocated mid-execution.
- How would you use Xcode's Memory Graph Debugger to confirm a suspected retain cycle in a native module?
  *Short answer:* Pause execution, open the Memory Graph Debugger, look for objects flagged with Xcode's built-in leak/cycle indicator, and trace the reference arrows between the two objects to confirm a cycle.

---

## Q4. Explain Grand Central Dispatch (GCD) and how a native module method should handle threading correctly on iOS.

### Short Answer

GCD manages a system of dispatch queues (serial and concurrent) that let you run work asynchronously without managing threads directly — a native module method invoked off the main thread should dispatch any main-thread-only work (anything touching `UIView`/`UIKit`) back to `DispatchQueue.main`, and should itself avoid blocking whatever queue RN invokes it on with long synchronous work.

### Deep Explanation

- RN native modules on iOS are, by default (unless a module opts into a specific queue via `methodQueue`), invoked on a background queue — meaning you must explicitly dispatch to `DispatchQueue.main.async { }` before touching any UIKit API, or you risk undefined behavior/crashes.
- `DispatchQueue.main` is *the* main thread's serial queue — it's the iOS equivalent of Android's main/UI thread requirement for View operations, and the concept directly parallels the Android threading question in the Android internals file.
- A method doing genuinely long-running work (network, heavy computation) should dispatch onto its own concurrent/background queue rather than blocking the queue RN gave it, mirroring the Android guidance about not blocking the native modules thread.

### Follow-up / Cross Questions

- What's the difference between a serial and a concurrent dispatch queue, and which would you choose for a queue processing your offline-sync uploads one at a time vs in parallel?
  *Short answer:* A serial queue runs one block at a time in order — right for uploads that must stay sequential (e.g., preserving sync order); a concurrent queue runs multiple blocks in parallel — right when uploads are independent and parallelism helps throughput.
- What happens if you call a UIKit API from a background thread and it "seems to work" in testing — why is that not safe to rely on?
  *Short answer:* UIKit isn't thread-safe by design; it can appear to work by chance under specific timing, but risks unpredictable crashes or corrupted view state under different timing conditions in production.

---

## Q5. How does Objective-C/Swift interop work for native modules, and why does it matter that RN's native module macros are Objective-C-based?

### Short Answer

React Native's native module system (`RCT_EXPORT_MODULE`, `RCT_EXPORT_METHOD`) is defined in Objective-C; writing a native module in Swift requires an Objective-C bridging header (or `@objc`-annotated Swift classes conforming to `RCTBridgeModule`) so the Objective-C runtime can still discover and invoke your Swift code via the same mechanism.

### Deep Explanation

- Swift-only native modules typically need: a small Objective-C `.m` file with `RCT_EXTERN_MODULE`/`RCT_EXTERN_METHOD` declarations that "announce" the Swift class and its methods to RN's Objective-C-based module registry, since RN's runtime discovery still runs through the Objective-C runtime's dynamic dispatch.
- This is why a Brightcove-style native module integration (Swift-based, since that's your stated language) likely still has a thin Objective-C shim file even though the actual logic is Swift — a good, specific detail to mention if asked about that project.
- New Architecture's Codegen changes this somewhat by generating typed Objective-C++/C++ protocol conformances from a JS spec file, reducing (but not eliminating) hand-written bridging boilerplate.

### Follow-up / Cross Questions

- If your team has both Objective-C legacy modules and new Swift modules, what interop friction would you expect, if any?
  *Short answer:* Not much functional friction — both compile together — but Swift modules still typically need a thin Objective-C shim/bridging declaration to be discoverable by RN's module registry, adding boilerplate.
- How does Codegen reduce the bridging header requirement compared to the legacy approach?
  *Short answer:* It generates typed Objective-C++/C++ protocol conformances directly from a JS spec file, reducing (though not eliminating) hand-written bridging boilerplate.

---

## Q6. On iOS specifically, how does the JS↔native call actually cross the boundary at the C++ level, and how is this different from Android's JNI-based crossing?

### Short Answer

On iOS, RN's shared C++ core (JSI, Fabric) communicates with Objective-C/Swift through Objective-C++ (`.mm` files), which lets C++ and Objective-C code call each other directly within the same compiled unit — there's no JNI-style separate marshaling boundary the way there is on Android, because Objective-C++ allows genuinely mixed compilation.

### Deep Explanation

- Objective-C++ (`.mm`) is a real hybrid: you can call a C++ method from Objective-C code and vice versa, compiled together, without an explicit interface-generation/marshaling layer analogous to JNI.
- This is a legitimate cross-platform-knowledge answer if asked "why might a native module bug manifest differently on iOS vs Android" — the iOS boundary is comparatively more direct, while Android's requires a JNI hop with its own marshaling costs and failure modes (`UnsatisfiedLinkError`, JNI reference table exhaustion, etc.) that don't have a direct iOS equivalent.
- Swift itself doesn't interoperate with C++ directly (as of the RN architecture generation you're describing) — Swift native modules still ultimately go through the Objective-C/Objective-C++ layer described in Q5, meaning pure-Swift-to-JSI-C++ still has an Objective-C++ shim in between.

### Follow-up / Cross Questions

- Given Swift can't directly bridge to C++, what does that imply about how much of RN's iOS native module layer is "really" Objective-C++ under a Swift-looking surface?
  *Short answer:* Even a “Swift native module” still routes through an Objective-C/Objective-C++ shim underneath — the JSI/C++ core never talks to Swift directly.
- Why might a crash originating in the JS↔native boundary be easier or harder to symbolicate on iOS vs Android?
  *Short answer:* Generally more direct on iOS since Objective-C++ crashes stay within one compiled/symbolicated binary; Android's JNI boundary can produce more fragmented stack traces spanning separate Java and native crash reporting systems.

---

## Q7. What's the iOS RunLoop, and why does it matter for React Native specifically?

### Short Answer

The RunLoop is the mechanism that keeps a thread alive processing events (touches, timers, dispatched blocks) instead of exiting after its initial work finishes — the main thread's RunLoop is what keeps your app responsive to UIKit events, and RN's JS thread also runs its own RunLoop-based execution model on iOS to process the JS event queue.

### Deep Explanation

- If the main thread's RunLoop is blocked (synchronous heavy work on the main thread), the app becomes unresponsive to touches — the iOS analogue to an Android ANR, though iOS doesn't show a system "app isn't responding" dialog the way Android does; it just watchdog-kills the app if blocked long enough at launch, or the UI simply freezes at runtime.
- RN's JS thread on iOS is driven by its own run loop-like mechanism to pull queued JS work — understanding this helps explain why long synchronous JS (a giant blocking loop, unbounded synchronous JSON parsing, etc.) freezes UI interaction even though it's "just JS," not native code: it starves the ability to schedule the native-side work that responds to touches and forwards them onward.

### Follow-up / Cross Questions

- What's the iOS watchdog timeout behavior at launch, and how is it different from a runtime main-thread freeze?
  *Short answer:* At launch, iOS enforces a hard watchdog timeout and will kill the app if it doesn't finish launching in time; a runtime freeze after launch isn't watchdog-killed — it just appears unresponsive until the RunLoop is freed.
- If a screen feels "janky" but not fully frozen, is that more likely a RunLoop-blocking issue or a rendering/layout cost issue — how would you tell the difference?
  *Short answer:* A fully frozen/unresponsive UI points to RunLoop blocking; jank that still responds to input but drops frames points more to per-frame rendering/layout cost.

---

## Q8. iOS has no garbage collector — how does this change memory-leak debugging strategy compared to the Android/ART model you're used to?

### Short Answer

Without a GC, iOS leaks are permanent and deterministic (an over-retained object simply never deallocates), which makes them easier to reproduce reliably but requires different tooling — Instruments (Leaks, Allocations) and Xcode's Memory Graph Debugger, rather than GC-log-based heuristics like Android's `LeakCanary`.

### Deep Explanation

- On Android, a "leak" sometimes self-resolves under memory pressure if the GC is aggressive enough before you'd notice — on iOS, a retained object stays retained indefinitely regardless of memory pressure, so a small leak compounds reliably over a session (relevant to something like a BLE/NFC session object retained per connect/disconnect cycle — it will show up as steadily climbing memory in Instruments, very deterministically).
- Instruments' Allocations tool with generation tracking ("mark generation, do the suspect action N times, compare live object counts") is the standard technique for confirming a specific object type is leaking — a concrete, credible thing to describe if asked how you've debugged a native-side leak on iOS.

### Follow-up / Cross Questions

- Why might a leak that's "small" per-occurrence still be worth fixing on iOS specifically, given no GC ever reclaims it?
  *Short answer:* It never self-corrects — it's permanent for the life of the process, so it compounds every time the leaking code path runs (e.g., every BLE connect/disconnect cycle).
- How would you set up a repeatable Instruments session to confirm a suspected leak in a specific native module?
  *Short answer:* Use the Allocations instrument, mark a generation, perform the suspect action N times, mark another generation, and compare live object counts — persistent growth confirms a leak tied to that action.

---

## Q9. Given your fintech work (Gojoko — card storage, certificate pinning, OWASP Mobile hardening), how does the Keychain differ from `UserDefaults`/plain file storage, and how would you implement certificate pinning natively on iOS?

### Short Answer

The Keychain is a hardware-backed, encrypted secure storage API meant for secrets (tokens, credentials) — unlike `UserDefaults` or plain files, Keychain items can be protected with device-passcode-dependent accessibility levels and are encrypted at rest independent of your app's own code; certificate pinning on iOS is typically implemented via `URLSession`'s `URLSessionDelegate` challenge-handling methods (comparing the server's certificate/public key against a bundled pinned value) or a library like TrustKit wrapping that pattern.

### Deep Explanation

- Keychain accessibility levels (e.g., `kSecAttrAccessibleWhenUnlockedThisDeviceOnly`) let you control whether an item is available before first unlock, whether it syncs to iCloud Keychain, and whether it's tied to this specific device — a real decision point for something like a stored auth token, and a good specific detail to have ready given this is directly in your resume's security bullet.
- Certificate/public-key pinning implementation: intercept `urlSession(_:didReceive:completionHandler:)`, extract the server's certificate chain, compare against a pinned certificate or public key hash bundled in the app, and only call the completion handler with `.useCredential` if it matches — otherwise cancel the challenge. The critical failure mode to know: what happens when the pinned certificate expires/rotates before you ship an app update with the new pin (this can hard-lock all users out of network access — you need a rotation strategy, e.g., pinning to an intermediate CA or shipping multiple valid pins ahead of rotation).
- This directly parallels the Android SSL pinning question in your resume deep-dive file — good to answer both in the same breath if asked to compare platforms.

### Follow-up / Cross Questions

- What's the actual failure mode if a pinned certificate expires before your next app release, and how do you prevent it?
  *Short answer:* All network requests relying on that pin fail closed, locking every user out of network access until an update ships with the new pin. Prevent it by pinning to an intermediate CA or shipping multiple valid pins ahead of rotation.
- Why would you pin to a public key hash rather than the full certificate?
  *Short answer:* A public key hash survives certificate renewal as long as the key pair stays the same, avoiding an app update every time the certificate itself is rotated.

---

## Q10. iOS aggressively restricts background execution too, but differently from Android's Doze/WorkManager model. How would you implement something like the background course-download feature from your upGrad work, correctly, on iOS?

### Short Answer

For downloads that must survive backgrounding/app termination, iOS provides a background `URLSession` (`URLSessionConfiguration.background(withIdentifier:)`), which hands the actual transfer off to the OS itself — the download continues even if your app is suspended or killed, and the OS relaunches your app briefly to deliver the completion callback.

### Deep Explanation

- This is architecturally different from Android's `WorkManager` (which schedules deferred, constraint-based work your app's code still runs) — a background `URLSession` transfer is executed by a system daemon (`nsurlsessiond`) outside your app process entirely, which is why it survives app termination, not just backgrounding.
- Your `AppDelegate` needs to implement `application(_:handleEventsForBackgroundURLSession:completionHandler:)` to be woken up and re-attach to the session's delegate when a background transfer completes while your app wasn't running.
- For work that isn't a simple file transfer (e.g., periodic background refresh/sync), `BGTaskScheduler` (`BGAppRefreshTask`/`BGProcessingTask`) is the modern iOS equivalent to Android's `WorkManager`, though iOS gives the system much more discretion over exactly when (or whether) a background task actually runs, which is a real behavioral difference worth naming if asked to contrast the two platforms.

### Follow-up / Cross Questions

- Why can't you rely on a plain (non-background-configured) `URLSession` for a large download the user might background the app during?
  *Short answer:* A standard session's transfers are tied to your app process — if the app is suspended or terminated mid-download, the transfer stops. Only a background-configured session hands the transfer to the OS's own daemon, which continues independent of your app's process state.
- How would you test `BGTaskScheduler` behavior, given the OS controls scheduling and won't reliably fire on your timeline in the simulator?
  *Short answer:* Use Xcode's debugger to simulate a background task firing on demand rather than waiting for real OS scheduling, since production timing isn't developer-controlled.

---

## Q11. What's the difference between static and dynamic frameworks/libraries on iOS, and how does this show up in a React Native project via CocoaPods?

### Short Answer

A static library/framework is linked directly into your app binary at build time (no separate loading at launch); a dynamic framework is loaded by `dyld` at launch time as a separate loadable image — RN projects historically default to static linking for most pods (faster launch, since there's less for `dyld` to resolve at startup) but some pods require dynamic linking (e.g., Swift-heavy pods with certain configurations, or `use_frameworks!` requirements).

### Deep Explanation

- More dynamic frameworks generally means more `dyld` work at launch (each one needs to be located, loaded, and have its symbols resolved), which is a real, measurable contributor to iOS cold-start time — directly relevant if you're asked to defend a startup-optimization claim on iOS specifically.
- CocoaPods' `use_frameworks!` (needed for some Swift pods) switches pods to build as frameworks rather than static libraries, which can meaningfully change both launch time and binary size — a real tradeoff decision, not just a boilerplate Podfile line.
- Swift Package Manager (SPM) is increasingly used alongside/instead of CocoaPods in the RN ecosystem for some native dependencies — worth knowing this shift is happening even if your direct experience is CocoaPods-based.

### Follow-up / Cross Questions

- If a startup-time investigation showed `dyld` image loading as the biggest chunk of cold-start time, what specific changes would you propose?
  *Short answer:* Reduce the number of dynamic frameworks/pods (consolidate or switch some to static linking), audit whether `use_frameworks!` is actually necessary, and enable more aggressive dead-code stripping.
- Why might a team choose `use_frameworks!` despite the startup cost — what does it buy them?
  *Short answer:* Some Swift pods require it, or the team wants module stability/binary compatibility benefits dynamic frameworks provide, accepting the startup tradeoff.

---

## Q12. Explain code signing and provisioning profiles at a level you could defend in an interview — what problem do they actually solve?

### Short Answer

Code signing cryptographically proves your app binary hasn't been tampered with and identifies the developer/organization that built it; a provisioning profile ties together your signing identity, an App ID, and the set of devices/entitlements (push notifications, background modes, etc.) allowed to run that specific build — both are required before iOS will install or run your app outside a simulator.

### Deep Explanation

- Distribution differs by profile type: Development (specific registered test devices), Ad Hoc (a limited device list, for pre-App-Store distribution), App Store (for submission/TestFlight), Enterprise (internal-only, no App Store review, requires an Apple Enterprise account) — worth knowing which one applies to which real-world distribution scenario (e.g., your Fastlane/CI release automation almost certainly used App Store profiles for release builds and possibly Ad Hoc for QA builds).
- Entitlements (push notifications, background modes, Keychain sharing, associated domains for deep linking) are declared in the provisioning profile and app capabilities — a mismatch between what your code tries to use and what the profile grants causes a launch-time crash or silent feature failure, not a build error, which makes it a classically confusing production bug category.
- Automating this correctly (via Fastlane's `match`/`sigh`, directly relevant to your CI/CD automation work) avoids the common failure mode of expired/mismatched certificates blocking a release pipeline.

### Follow-up / Cross Questions

- You have a feature that works in a debug build on your device but fails silently in a TestFlight build — what's your first hypothesis? (Missing entitlement in the distribution provisioning profile that happened to be present for the development one.)
  *Short answer:* A missing entitlement in the distribution provisioning profile that happened to be present (or implicitly allowed) in the development one — a very common signing/entitlement mismatch.
- How does Fastlane's `match` approach to certificate management solve a problem that manual certificate handling doesn't?
  *Short answer:* It centralizes and syncs certificates/profiles across a team via a shared encrypted repo, avoiding the classic “who has the latest cert” chaos and expired/mismatched certificate failures manual handling is prone to.

---

## Q13. Core NFC on iOS is much more restrictive than Android's NFC APIs. Given you built NFC authentication natively (Webmobril, Android/Kotlin), what would change if that feature needed an iOS implementation?

### Short Answer

Core NFC (iOS) requires explicit user-initiated scanning sessions (no passive background tag detection the way Android supports), has historically been read-mostly for many tag types with more limited write/format support than Android's NFC stack, and requires the NFC Tag Reading entitlement plus a usage description string — meaning an "NFC authentication" UX on iOS necessarily looks and feels different (an explicit scan sheet UI) rather than the more passive tap-to-trigger feel Android allows.

### Deep Explanation

- `NFCTagReaderSession`/`NFCNDEFReaderSession` require the user to actively trigger a scan (your app presents a system scanning sheet); there's no equivalent to Android's `NfcAdapter` foreground dispatch quietly detecting a tag whenever the screen is on.
- This is a legitimate, specific platform-parity gap to be honest about if asked — a good answer acknowledges the UX had to differ by platform rather than claiming feature parity that Core NFC's restrictions don't actually allow.
- Session timeouts and single-tag-per-session constraints on iOS also mean retry/error-handling UX needs to explicitly guide the user to re-scan, rather than the more continuous listening model Android permits.

### Follow-up / Cross Questions

- If a product manager asked for identical NFC UX on both platforms, how would you push back or reframe the ask given Core NFC's constraints?
  *Short answer:* Explain Core NFC's user-initiated scan-sheet requirement is a hard platform constraint (no passive background detection like Android), so true UX parity isn't achievable — propose an iOS-adapted flow that meets the same underlying product goal.
- What's the actual entitlement/Info.plist requirement for Core NFC, and what happens if it's missing?
  *Short answer:* Requires the NFC Tag Reading capability/entitlement and an `NFCReaderUsageDescription` string in Info.plist; without them, the app crashes or the NFC session simply fails to start.

---

## Q14. How do push notifications actually reach your JS code on iOS — walk through APNs to a JS-visible event.

### Short Answer

Apple Push Notification service (APNs) delivers a payload to the device, iOS wakes/notifies your app via `AppDelegate` methods (`didReceiveRemoteNotification`, or `UNUserNotificationCenterDelegate` methods for foreground presentation), and your RN push library (commonly wrapping Firebase Cloud Messaging or `PushKit`/`UserNotifications` directly) forwards that into a JS-visible event via the native module's event-emitter mechanism.

### Deep Explanation

- Registering for push requires: requesting user authorization (`UNUserNotificationCenter.requestAuthorization`), registering with APNs (`registerForRemoteNotifications`), receiving a device token in `didRegisterForRemoteNotificationsWithDeviceToken`, and typically forwarding that token to your backend (often via Firebase, given your Firebase/FCM listed skill, which itself wraps APNs on iOS).
- Silent/background push (`content-available: 1`) can wake your app briefly without user-visible UI, useful for background data sync — but is subject to iOS's discretion (not guaranteed timely delivery) and system-level throttling if abused, unlike a guaranteed-to-fire local mechanism.
- Foreground notification presentation (does a banner show while the app is open) is controlled by your `UNUserNotificationCenterDelegate`'s `willPresent` handler — a common bug is forgetting to implement this and having notifications silently not appear while the app is foregrounded, since iOS doesn't show them by default in that state unless you explicitly opt in.

### Follow-up / Cross Questions

- What's the difference in reliability/timing guarantees between a silent push and a scheduled local notification?
  *Short answer:* Silent push delivery timing is at iOS's discretion (can be delayed or dropped under system throttling) and isn't guaranteed; a scheduled local notification fires reliably at a developer-specified time since it's entirely device-local.
- How would you debug a report that "push notifications aren't arriving" for a subset of iOS users specifically — what layers would you check (device token registration, APNs cert/key validity, backend delivery, client-side handling)?
  *Short answer:* Check in order: device token registration success client-side, APNs certificate/key validity server-side, backend delivery logs/response codes from APNs, and client-side handling (foreground presentation delegate, notification permission status) for affected users' devices/OS versions.

---

## Q15. From a senior-engineer standpoint: if asked to reduce iOS app launch time, where would you look, and how is this different from the Android answer you'd give?

### Short Answer

Profile with Instruments' App Launch template first; then look at `dyld` image-loading time (dynamic framework count — see Q11), `AppDelegate`/`didFinishLaunchingWithOptions` work before the RN bridge starts, JS bundle execution time, and time-to-first-commit through Fabric — structurally similar stages to Android, but the specific tools and some root causes (dynamic framework count, code signing/entitlement checks) are iOS-specific.

### Deep Explanation

- Apple's own guidance distinguishes "pre-main time" (everything before your `main()`/`AppDelegate` code even starts — dominated by `dyld` and system-level setup) from "post-main time" (your own initialization code) — Instruments can show this split directly, which is a genuinely different diagnostic lens than anything Android gives you.
- Common iOS-specific levers: reducing dynamic framework count (Q11), auditing third-party SDK `didFinishLaunchingWithOptions` initialization work (directly analogous to the Android `Application.onCreate()` audit, same root cause pattern, different API surface), and confirming Hermes bytecode precompilation is enabled (identical lever to Android, since it's the same JS engine).
- Measurement: `MetricKit`'s launch time reports (aggregated, privacy-preserving, from real user devices) is the iOS-side equivalent to Android Vitals' cold-start metrics in Play Console — good to know this exists if asked how you'd measure a launch-time improvement in production, not just locally.

### Follow-up / Cross Questions

- What's "pre-main time," and why can't your own code optimize it directly?
  *Short answer:* The time before your own `main()`/AppDelegate code runs at all, dominated by `dyld` loading/linking dynamic libraries — you can only reduce it indirectly, by cutting the number/size of dynamic dependencies that need loading.
- How would you use `MetricKit` data differently from a local Instruments profiling session — what does each tell you that the other can't?
  *Short answer:* MetricKit aggregates real-world, privacy-preserving launch time data across your actual user base and device/OS diversity in production; a local Instruments session gives detailed, granular phase-by-phase timing on one specific device/build, useful for root-causing but not representative of the full user population.

---

## Cross-reference

Pair this with `topics/android-native/android-native-internals.md` for the direct platform comparisons (threading model, background execution, memory debugging, permissions/security), `topics/architecture/react-native-new-architecture.md` for the shared JSI/Fabric/TurboModules layer both platforms sit under, and the Gojoko/Webmobril/upGrad questions in `topics/behavioral-resume-qna/resume-deep-dive.md` for how these connect to your actual native bridging and security work.
