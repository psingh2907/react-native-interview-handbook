# React Native Fundamentals

## Metadata

- Difficulty: Beginner to Intermediate
- Experience Level: 2–6 years
- Last Updated: 2026-08-07
- Source: Web-researched (2026 RN interview guides) + core RN knowledge. Full citations: `resources/curated-resources.md`.

---

## Q1. What is React Native, and how does it differ from React?

### Short Answer

Same component model, JSX, and reconciler as React — but renders to real native platform views instead of the DOM. `<View>` becomes a `UIView` (iOS) and `android.view.View` (Android).

### Deep Explanation

- `react` is platform-agnostic — it only diffs an element tree and calls render functions.
- `react-native` is a *renderer* (like `react-dom`), producing native view mutations via Fabric instead of DOM mutations.
- No DOM, no `document`, no CSS cascade — styling is JS objects, layout is Yoga's Flexbox implementation only (no CSS Grid).
- Every built-in component maps to a real native widget, not an HTML tag — this is why RN isn't a WebView wrapper like Cordova was.

### Follow-up / Cross Questions

- What package actually turns an element into a `UIView`?
  *Short answer:* The `react-native` renderer (Fabric's C++ core + platform view managers) — `react` only produces the element tree.
- Why can't RN use CSS Grid?
  *Short answer:* Yoga is a cross-platform Flexbox implementation only — it was never built to implement the CSS Grid spec.

---

## Q2. What's the purpose of `StyleSheet.create()` if styles are just JS objects?

### Short Answer

Validates style properties at creation time (clear dev errors for typos instead of silent failures). Historically also assigned numeric IDs to reduce bridge serialization — largely irrelevant now that JSI removed the bridge.

### Deep Explanation

- A typo like `colr: 'red'` fails loudly in dev with `StyleSheet.create()`; a plain object literal silently does nothing.
- The old perf argument (only an ID crossed the JSON bridge) mattered under the old architecture — don't cite it as the main reason in a 2026 interview.
- Remaining value: dev-time validation, type checking, static analysis tooling support.

### Follow-up / Cross Questions

- Does skipping it cause a correctness bug, or just lose validation?
  *Short answer:* Just lose validation/tooling — inline object styles still work correctly at runtime.
- Why do inline style *objects* still matter for performance?
  *Short answer:* A fresh literal every render is a new reference, defeating downstream `React.memo` checks — a reference-stability concern, not a serialization one.

---

## Q3. What are the three ways to write platform-specific code?

### Short Answer

`Platform.OS === 'ios'` for small inline differences; `Platform.select({ios:..., android:...})` for choosing whole values; separate `.ios.js`/`.android.js` files (resolved by Metro at build time) for structurally different implementations.

### Deep Explanation

- `Platform.OS` — one small divergence (a `paddingTop` for the status bar, a single branching API call).
- `Platform.select()` — cleaner for whole values: `Platform.select({ios:{shadowOpacity:0.3}, android:{elevation:4}})`.
- Platform-extension files — when the divergence is structural, not just a few values. Import with no extension; Metro picks the right file per build target.
- `Platform.Version` matters separately — for behavior that changed *within* one OS's history (e.g., Android 12+ BLE permissions).

### Follow-up / Cross Questions

- Is platform-extension file resolution build time or runtime?
  *Short answer:* Build time — the unused platform's file isn't even included in that platform's bundle.
- When does `Platform.Version` matter more than `Platform.OS`?
  *Short answer:* OS-version-gated behavior like Android 12+'s stricter runtime BLE permissions — an OS check alone isn't enough.

---

## Q4. AsyncStorage — when is it right, and when is it wrong?

### Short Answer

Right for small, non-sensitive data (preferences, UI state, feature flags). Wrong for large/queryable datasets (use SQLite/WatermelonDB) and absolutely wrong for secrets (use Keychain/Keystore — it's unencrypted).

### Deep Explanation

- Flat, unencrypted, async key-value store — no queries, no relations, no schema.
- Wrong for "cache thousands of chat messages you need to filter/paginate" → real DB with indexing.
- Wrong for auth tokens → the OS keychain/keystore is hardware-backed encrypted storage. AsyncStorage on Android historically stored to a plain SQLite file readable with device/root access.
- MMKV is the common faster alternative for key-value needs (synchronous, mmap-backed).

### Follow-up / Cross Questions

- Real-world exposure scenario beyond "a hacker roots the phone"?
  *Short answer:* An unencrypted device backup extracted onto a separate computer exposes AsyncStorage contents without ever compromising the device itself.
- Tradeoff of jumping to SQLite/WatermelonDB for genuinely small data?
  *Short answer:* Adds schema/migration/native-dependency complexity that's unnecessary overhead — scale the choice to actual query/volume needs.

---

## Q5. What is Metro, and what happens when you run a React Native app?

### Short Answer

Metro is RN's bundler — resolves the module graph from your entry file, transforms JS/TS/JSX (including platform-specific resolution), and produces the bundle the native app loads. Since RN 0.70+, Hermes precompiles that bundle to bytecode at build time.

### Deep Explanation

- Dev: Metro runs a server, watches files, serves the bundle over the dev connection with Fast Refresh.
- Release: the same resolve+transform pipeline runs once, producing a static bundle shipped inside the binary.
- Hermes precompiles JS → bytecode at build time, so the device skips parsing entirely — cuts startup ~30-50% on mid-range Android (smaller gain on high-end iPhones where JSC was already fast).
- Tradeoff: no `eval()` (bytecode format), and Hermes historically lagged slightly on newest ES syntax.

### Follow-up / Cross Questions

- Why does Hermes help mid-range Android more than high-end iPhones?
  *Short answer:* JSC was already fast at parsing on high-end iPhone hardware — skipping parse has a smaller relative gain there than on weaker Android hardware.
- Debugging implication of Hermes not being V8?
  *Short answer:* Debugging goes through Hermes's own inspector protocol (via Chrome DevTools), avoiding the behavior differences of the old "run your code in Chrome's V8" debugger.

---

## Q6. Expo vs. bare React Native — how does the choice affect architecture?

### Short Answer

Expo handles native builds, OTA updates, and ships many pre-built native modules. Bare RN gives direct control over the native projects at the cost of maintaining that tooling. Dev clients + config plugins have narrowed the gap significantly — it's no longer a hard binary choice.

### Deep Explanation

- Old constraint: managed Expo couldn't add custom native code without a one-way "eject."
- Now: dev client + config plugins let you add custom native modules while keeping EAS Build and most Expo tooling.
- Current guidance: most new projects start with Expo (managed builds, EAS Update OTA, Expo Router), reaching for bare/prebuild only for unusual native requirements.
- Architectural implication: you learn EAS Build's cloud-build model and config plugins (declarative native file modification) instead of hand-editing `Info.plist`/`AndroidManifest.xml`.

### Follow-up / Cross Questions

- Does Expo mean never writing custom Swift/Kotlin?
  *Short answer:* No — dev client + config plugin (or a local native module) supports custom native code fully; the old constraint applied to the legacy fully-managed workflow.
- Cost of starting bare when you know you need heavy native work?
  *Short answer:* You own native build/tooling upkeep and lose the built-in OTA service, in exchange for no Expo abstraction to work around.

---

## Q7. `ScrollView` vs. `FlatList`?

### Short Answer

`ScrollView` renders every child up front regardless of visibility. `FlatList` virtualizes — renders only visible items plus a buffer, recycling as you scroll. Use `ScrollView` for short bounded content, `FlatList` past a couple dozen items or anything unbounded.

### Deep Explanation

- Full treatment in `topics/performance/flatlist-performance.md` — this is the fundamentals-level version.
- `ScrollView` is genuinely the *right* choice for a form or settings screen with a fixed dozen rows — virtualization has its own overhead.
- First symptom of `ScrollView` misuse is memory growth (all children mounted), then dropped frames as layout/paint cost compounds.

### Follow-up / Cross Questions

- Why does `ScrollView` misuse show as memory growth before frame drops?
  *Short answer:* Every child stays mounted regardless of visibility, so memory climbs with list length first; frame drops follow as the mounted view count costs real layout/paint time.
- A middle ground for moderate, mostly-static lists?
  *Short answer:* `FlatList` with `initialNumToRender` tuned up behaves close to a `ScrollView` while retaining the option to scale.

---

## Q8. Controlled vs. uncontrolled `TextInput` in RN specifically?

### Short Answer

Conceptually identical to React on web, but RN convention leans harder toward controlled — `<TextInput value={text} onChangeText={setText} />` is the default pattern far more consistently than in web forms.

### Deep Explanation

- RN forms commonly need the live value elsewhere (validation, counters, search filtering, syncing fields), making controlled the practical default.
- Same per-keystroke re-render caveat applies, but RN's typical scale (mobile forms, few fields) makes it a rarer real bottleneck than large web forms.
- RN-specific rough edge: poorly optimized re-renders on a controlled `TextInput` can visibly interfere with cursor position/IME composition on some Android keyboards.

### Follow-up / Cross Questions

- Why might a chat compose box favor uncontrolled despite the convention?
  *Short answer:* Skipping a re-render per keystroke on a latency-sensitive high-frequency input, reading the value only on send.
- Does `TextInput` behave differently from a web `<input>` with controlled state?
  *Short answer:* Yes in practice — each keystroke round-trips through JS state before display updates, which can disturb cursor/IME state on some Android keyboards.

---

## Q9. What are the threads in a React Native app, and what runs on each?

### Short Answer

Three main ones: the **JS thread** (your React code, business logic), the **UI/main thread** (native view rendering, touch handling, native module main-thread work), and the **shadow/background thread** (layout computation via Yoga). Reanimated adds a UI-thread JS runtime for worklets.

### Deep Explanation

- JS thread blocked → animations driven by JS stutter, touch handlers lag, list rows fail to render in time.
- UI thread blocked → the whole app freezes visibly (an ANR on Android if long enough).
- Layout runs off the main thread so a large tree's measurement doesn't block rendering.
- The core mental model behind most RN perf work: figure out *which* thread is the bottleneck before optimizing.

### Follow-up / Cross Questions

- Which thread does a `setState` in a scroll handler run on, and why does it matter?
  *Short answer:* The JS thread — a heavy one during scroll competes with row rendering, which is exactly why scroll-driven animations should use Reanimated (UI thread) instead.
- How do you tell whether jank is JS-thread or UI-thread bound?
  *Short answer:* The RN perf monitor shows separate JS and UI FPS — the one dropping tells you which side to profile.

---

## Q10. How do you debug a React Native app in 2026?

### Short Answer

The dev menu (shake / Cmd+D) for the JS debugger, element inspector, and perf monitor. React DevTools for the component tree. Chrome DevTools via Hermes's built-in inspector for network/logs. Xcode Instruments and Android Studio Profiler for native-layer issues.

### Deep Explanation

- Flipper was the standard until Meta deprecated active development (2024) — the ecosystem moved to Hermes's built-in inspector protocol.
- Perf Monitor overlay: JS FPS vs. UI FPS vs. memory — the fastest first triage of "which thread."
- Native crashes need symbolication and platform-native tools; JS heap snapshots won't show native leaks.

### Follow-up / Cross Questions

- Why was debugging through the *old* Chrome debugger problematic?
  *Short answer:* It executed your code in Chrome's V8 rather than Hermes on-device, producing subtle behavior differences from actual runtime.
- Where do you look for a leak that heap snapshots don't reveal?
  *Short answer:* Native memory profilers (Android Studio Memory Profiler, Xcode Instruments) — native-side leaks are invisible to JS heap tooling.

---

## Q11. How do you handle different screen sizes and orientations?

### Short Answer

Flexbox for relative layout instead of fixed pixels, `useWindowDimensions` for reactive screen size, `SafeAreaView`/safe-area insets for notches and system bars, and testing on both small (iPhone SE) and large (tablet) devices.

### Deep Explanation

- `useWindowDimensions` (hook) updates on rotation automatically, unlike a one-time `Dimensions.get()` call — a common bug source.
- Responsive breakpoints are computed from width, not hardcoded per device.
- Safe-area handling is genuinely required, not optional — notches, dynamic island, Android gesture bars.
- `PixelRatio` matters for image asset selection and hairline borders.

### Follow-up / Cross Questions

- Why is `Dimensions.get('window')` a bug source vs. `useWindowDimensions`?
  *Short answer:* It's a one-time read that doesn't update on rotation or foldable state change; the hook re-renders with fresh dimensions.
- What's the difference between `window` and `screen` dimensions?
  *Short answer:* `screen` is the full physical display; `window` is the app's visible area, which excludes system UI on Android — usually `window` is what you want.

---

## Q12. How do images work in RN, and what are the performance considerations?

### Short Answer

Local images use `require()` (resolved at build time, dimensions known); remote images need a `uri` plus explicit dimensions. For lists, caching and correctly-sized sources matter more than anything else — `FastImage` or `expo-image` add proper caching and priority loading.

### Deep Explanation

- `require('./x.png')` is statically analyzed by Metro — dynamic paths won't work.
- Remote images without explicit `width`/`height` cause layout shift and break `getItemLayout`.
- Downloading a 4K source to render a 100px thumbnail wastes bandwidth, memory, and decode time — server-side resizing/CDN variants matter.
- `resizeMode` affects how the image fills its frame, not the decoded size.

### Follow-up / Cross Questions

- Why can't you use a dynamic string in `require()` for a local image?
  *Short answer:* Metro resolves `require` paths statically at build time to include the asset in the bundle — a runtime-computed path can't be resolved then.
- What actually gets cached by default with the built-in `Image`?
  *Short answer:* Platform-level HTTP caching only, with limited control — which is why `FastImage`/`expo-image` exist for explicit memory+disk caching policy.

---

## Q13. What is Fast Refresh, and how does it differ from live reload?

### Short Answer

Fast Refresh hot-swaps edited modules while *preserving component state*; live reload reloaded the entire app and lost all state. Fast Refresh is the default since RN 0.61.

### Deep Explanation

- Edits to a component re-render just that component, keeping its `useState` values intact.
- Edits to a non-component module (a util file) trigger a broader re-run since state preservation can't be guaranteed.
- A syntax error shows a redbox and recovers on fix without a full reload.
- State is intentionally reset if a file's exports change structurally (e.g., you add/remove a hook), since preserving it would be unsafe.

### Follow-up / Cross Questions

- Why does editing a hook's order sometimes reset your component state?
  *Short answer:* Hook state is indexed by call order — a structural change means the preserved state can no longer be safely matched to the right slots.
- When would you deliberately do a full reload instead?
  *Short answer:* After native code changes, adding a native dependency, or when app state has drifted into a condition you can't reason about.

---

## Q14. What is Yoga, and why does it matter that RN uses it?

### Short Answer

Yoga is Meta's cross-platform C++ implementation of Flexbox — it computes layout for the shadow tree identically on iOS and Android, which is what makes one style definition produce the same layout on both platforms.

### Deep Explanation

- Runs off the main thread, so measuring a large tree doesn't block rendering.
- Explains RN's Flexbox-only constraint (Q1) and some defaults differing from web: `flexDirection` defaults to `column` (not `row`), `alignItems` defaults to `stretch`, and `position` defaults to `relative`.
- Under Fabric, layout became synchronous with the JS thread, eliminating a class of layout-flicker bugs from the old architecture.

### Follow-up / Cross Questions

- Why does `flexDirection` default to `column` in RN but `row` on web?
  *Short answer:* Mobile screens are vertical, so RN's default matches the dominant layout direction — a deliberate divergence from the CSS spec's default.
- What changed about layout timing under Fabric?
  *Short answer:* Layout became synchronous with the JS thread rather than an async round trip, removing races where JS-computed layout and mounted views disagreed mid-frame.
