# React Native Fundamentals

> **Scope:** RN vs React, how RN actually renders to native views, the style system, platform-specific code, Metro/Hermes basics, Expo vs bare RN. The "day one" layer that every other topic folder in this repo builds on top of.
>
> **Sourcing note:** Grounded in live web research this session — primarily [Vincent Asscher's "56 React Native Interview Questions: Junior to Senior (2026)"](https://dev.to/asscher/56-react-native-interview-questions-junior-to-senior-2026-234e), a current, detailed 2026 source that matches what this repo already knows from `topics/architecture/`. Examples and explanations below are written fresh for this repo.

---

## 1. What is React Native, and how is it actually different from React?

**Short Answer:** React is a JS library for describing UI as a function of state; React Native uses the same component model, JSX, and reconciliation engine, but renders to real native platform views instead of the browser DOM. `<View>` becomes a `UIView` on iOS and an `android.view.View` on Android — you write JS/JSX, the user sees and touches a genuinely native UI, not a WebView.

**Deep Explanation:**
This is the single most load-bearing distinction in the whole framework, and it's why RN isn't "a website in a wrapper" the way Cordova/PhoneGap apps were. React's core (`react` package) is platform-agnostic — it only knows how to diff a tree of elements and call lifecycle/render functions. `react-native` is a *renderer*, exactly like `react-dom` is a renderer, except instead of producing DOM mutations it produces native view mutations through the Fabric renderer (New Architecture) or the old bridge (Old Architecture, being phased out). This is also why `react-native-web` can exist at all — swap the renderer, keep the same component code.

Practically: styling is JS objects via `StyleSheet`, not CSS; there's no DOM, no `document`, no CSS cascade; layout is Yoga's implementation of Flexbox (the *only* layout system RN supports — no CSS Grid); and every built-in component (`View`, `Text`, `Image`, `ScrollView`) maps to a real native widget under the hood, not an HTML tag.

**Follow-up/Cross Questions:**
- If `react` itself is platform-agnostic, what package is actually responsible for "becomes a `UIView`"?
  *Short answer:* The `react-native` renderer package (specifically Fabric's C++ core plus the platform-specific native view managers) — `react` just produces the element tree; the renderer is what turns it into real platform views.
- Why can't RN use CSS Grid?
  *Short answer:* RN's layout engine is Yoga, a cross-platform C++ implementation of Flexbox specifically — it was never built to implement the CSS Grid spec, so only flexbox-based layout is available.

---

## 2. What's the purpose of `StyleSheet.create()` if styles are just JS objects anyway?

**Short Answer:** `StyleSheet.create()` validates your style properties at creation time, giving clear dev-mode errors for invalid style keys instead of silent failures. Historically it also assigned numeric IDs to styles to reduce bridge serialization overhead — with the New Architecture's JSI removing the bridge, that specific optimization is largely irrelevant now; the real remaining value is dev-time validation, type checking, and enabling static analysis tooling.

**Deep Explanation:**
`const styles = StyleSheet.create({ container: { flex: 1, colr: 'red' } })` (typo: `colr`) fails immediately and loudly in development, whereas a plain object literal with the same typo would just silently do nothing at runtime — no error, just a layout that doesn't look right, with no clue why. This is the day-to-day value: it turns an entire category of "why isn't my style applying" bugs into an immediate, specific error.

The historical performance angle (assigning styles numeric IDs so only an ID crossed the JSON-serialized bridge instead of the full object every render) mattered a lot under the old bridge architecture, where every bit of serialized JSON traffic was a real cost. Under the New Architecture's JSI, style objects can be referenced/passed far more directly, so this specific micro-optimization matters much less than it used to — worth knowing so you don't cite it as the main reason to use `StyleSheet.create()` in a 2026 interview.

**Follow-up/Cross Questions:**
- Does skipping `StyleSheet.create()` and using inline style objects directly cause a correctness bug, or just lose validation/tooling benefits?
  *Short answer:* Just lose validation and tooling benefits — inline object styles still work correctly at runtime; you simply lose the dev-time typo/invalid-property checking and some static analysis support.
- Why would inline style *objects* (not `StyleSheet.create()` results) recreated on every render matter for performance, if not for the old bridge-ID reason?
  *Short answer:* A fresh object literal every render creates a new reference, which can defeat downstream `React.memo`/`useMemo` reference-equality checks on style-consuming child components — the same reference-stability concern covered in `topics/react/react-core-concepts.md` Q9, not a bridge-serialization concern.

---

## 3. What are the three ways to write platform-specific code, and when do you reach for each?

**Short Answer:** `Platform.OS === 'ios'` conditionals for small inline differences, `Platform.select({ ios: ..., android: ... })` for choosing between whole values (like a style object), and separate `.ios.js`/`.android.js` files (Metro automatically picks the right one per platform) for large, structurally different implementations.

**Deep Explanation:**
`Platform.OS` checks are the right tool for a single small divergence — a different `paddingTop` to account for the status bar, or an `if` branch around one native API call. `Platform.select()` is cleaner when you're choosing between two or more *complete* values rather than branching imperative logic: `const shadow = Platform.select({ ios: { shadowOpacity: 0.3, shadowRadius: 4 }, android: { elevation: 4 } })` reads better than a nested ternary for a whole style object.

Separate platform-extension files are the right call once the divergence is big enough that cramming both platforms into one file with conditionals hurts readability — a component whose iOS and Android implementations genuinely differ in structure, not just a few values, is a strong signal to split into `MyComponent.ios.tsx` / `MyComponent.android.tsx`, importing both from `MyComponent` with no extension and letting Metro's resolver pick the right file automatically at bundle time.

**Follow-up/Cross Questions:**
- Does Metro's platform-extension file resolution happen at build time or runtime?
  *Short answer:* Build time — Metro's module resolver picks the correct platform-suffixed file when bundling for a given target, so the unused platform's file isn't even included in that platform's bundle.
- What's a case where `Platform.Version` (not `Platform.OS`) matters more than which OS you're on?
  *Short answer:* Behavior that changed within one OS's own version history — e.g., Android 12+'s stricter runtime permission requirements for Bluetooth scanning (covered in `topics/android-native/android-native-internals.md`) needs an OS-version check, not just an Android-vs-iOS check.

---

## 4. What is AsyncStorage, and when should you reach for something else instead?

**Short Answer:** AsyncStorage is a simple, unencrypted, asynchronous key-value store persisted on-device, appropriate for small amounts of non-sensitive data (user preferences, UI state, feature flags). For large/structured/queryable datasets, use SQLite or WatermelonDB; for sensitive data (tokens, credentials), use the platform keychain via a library like `react-native-keychain`, never AsyncStorage.

**Deep Explanation:**
AsyncStorage's API (`getItem`/`setItem`/`multiGet`, etc.) is deliberately minimal — a flat, unencrypted string key-value store with no query capability, no relations, no schema. That's fine for "remember the user's selected theme" but wrong for "cache a few thousand chat messages you need to filter and paginate" (reach for WatermelonDB/SQLite, both actual databases with indexing and query support) or for "store an auth token" (reach for the OS keychain/keystore, which is hardware-backed encrypted storage — AsyncStorage on Android historically stored data in a plain SQLite file with no encryption at all, readable by anyone with device/root access).

This question is a favorite because the "wrong" answer (using AsyncStorage for tokens) is a real, common security mistake that shows up in production apps — see `topics/behavioral-resume-qna/resume-deep-dive.md`'s discussion of Gojoko's fintech context for exactly this kind of tradeoff mattering in practice.

**Follow-up/Cross Questions:**
- Why is storing an auth token in AsyncStorage specifically dangerous compared to a general "non-sensitive" data risk?
  *Short answer:* AsyncStorage's underlying storage isn't encrypted at rest, so a compromised or rooted/jailbroken device (or a backup extraction) can expose the raw token directly, unlike the OS keychain/keystore, which is hardware-backed and encrypted specifically to resist exactly that.
- What's the tradeoff of reaching for WatermelonDB/SQLite over AsyncStorage for a genuinely small dataset?
  *Short answer:* A real database adds setup complexity (schema, migrations, native dependency) that's unnecessary overhead for genuinely small, simple key-value data — the decision should scale with actual query/volume needs, not be a default upgrade for its own sake.

---

## 5. What is Metro, and what actually happens when you run a React Native app?

**Short Answer:** Metro is React Native's JavaScript bundler — it resolves the module graph starting from your entry file, transforms JS/TS/JSX (including platform-specific file resolution), and produces a single bundle the native app loads and executes. Since RN 0.70+, Hermes precompiles that bundle to bytecode at build time, so the app skips parsing raw JS on startup entirely.

**Deep Explanation:**
When you run `npx react-native start`, Metro starts a dev server that watches your files, resolves `import`/`require` statements into a dependency graph, transforms each file (Babel for JSX/TS, plus RN-specific transforms), and serves the resulting bundle to the native app over the dev server connection (with hot reloading via Fast Refresh). For a release build, this same resolution+transform pipeline runs once, producing a static bundle file that ships inside the app binary.

Hermes changes what happens after that: instead of shipping raw JS text that the device has to parse and JIT-compile at every cold start, Hermes precompiles the bundle to bytecode *at build time*. The device just loads and executes bytecode directly — this is the single biggest lever for React Native app startup time, cutting it by roughly 30-50% on mid-range Android devices specifically (the gain is smaller on high-end iPhones, where JavaScriptCore was already fast). The tradeoff: Hermes doesn't support `eval()` (the bytecode format makes dynamically executing arbitrary JS strings impossible), and it historically lagged slightly behind the newest ES syntax, so it's worth checking the compatibility table for cutting-edge language features.

**Follow-up/Cross Questions:**
- Why does Hermes specifically help more on mid-range Android devices than high-end iPhones?
  *Short answer:* JavaScriptCore (iOS's default JS engine before Hermes became cross-platform default) was already reasonably fast at parsing/JIT-compiling on high-end iPhone hardware, so skipping that step via precompiled bytecode has a smaller relative gain there than on weaker Android hardware where parsing/compiling was a proportionally bigger bottleneck.
- What's the practical debugging implication of Hermes not being the same engine as desktop Chrome's V8?
  *Short answer:* Debugging goes through Hermes' own built-in inspector protocol (accessed via Chrome DevTools, not the old "run code directly in Chrome's V8" debugger), which avoids the subtle behavior differences that came from actually executing your code in a completely different JS engine than the one running on-device.

---

## 6. What's the difference between Expo (managed) and bare React Native, and how does that choice affect the rest of your architecture?

**Short Answer:** Expo is a platform and toolchain layered on top of React Native that handles native builds, OTA updates, and ships a large set of pre-built native modules — you can go a long way writing zero native code. Bare React Native gives full, direct control over native code (Xcode/Android Studio projects you own outright) at the cost of setting up and maintaining that native tooling yourself. Expo's "dev client" / config plugins model has narrowed this gap significantly — most projects don't need a hard binary choice anymore.

**Deep Explanation:**
Historically this was a bigger fork in the road: "managed Expo" meant you literally couldn't add custom native code without ejecting (a one-way conversion to bare RN that was painful to reverse). That's no longer strictly true — Expo's **dev client** and **config plugins** system lets you add custom native modules/dependencies to an Expo project while still using Expo's build service (EAS Build) and most of its tooling, without a full eject. As of current guidance, most new React Native projects — especially those using Expo — default to starting with Expo, specifically because of superior DX (managed native builds, OTA updates via EAS Update, and increasingly Expo Router for file-based navigation), reaching for bare RN or "prebuild" only once a project has genuinely unusual native requirements Expo's plugin ecosystem doesn't cover.

The architectural implication worth raising in an interview: choosing Expo doesn't lock you out of custom native modules anymore, but it does mean your team needs to understand EAS Build's cloud-build model instead of running `xcodebuild`/`gradlew` locally by default, and config plugins as the mechanism for modifying native project files declaratively instead of hand-editing `Info.plist`/`AndroidManifest.xml` directly.

**Follow-up/Cross Questions:**
- Does choosing Expo mean you can never write custom Swift/Kotlin native module code?
  *Short answer:* No — with a dev client build and a config plugin (or a local native module inside an Expo project), custom native code is fully supported; the old "Expo = no native code" constraint applied to the legacy fully-managed workflow, not to modern Expo project setups.
- What's the actual cost of starting bare instead of with Expo for a team that's certain they'll need heavy native customization from day one?
  *Short answer:* You take on native build/tooling maintenance (Xcode/Android Studio project upkeep, manual native dependency linking in some cases, no built-in OTA update service) yourself from the start, in exchange for not having to learn or work within Expo's config-plugin abstraction for anything unusual.

---

## 7. What's the difference between `ScrollView` and `FlatList`, and why does it matter beyond "one is for long lists"?

**Short Answer:** `ScrollView` renders every child up front, all at once, regardless of what's actually visible on screen. `FlatList` virtualizes — it only renders items currently visible (plus a small buffer window) and recycles/unmounts items that scroll far out of view, which is the entire reason it stays performant on long lists where `ScrollView` would balloon memory and janky-render itself into the ground.

**Deep Explanation:**
This repo already has a dedicated deep-dive on this exact topic — see `topics/performance/flatlist-performance.md` for the full treatment (virtualization internals, `getItemLayout`, `windowSize`, `removeClippedSubviews`, key stability, and more). The short version worth having ready in a fundamentals-level conversation: `ScrollView` is genuinely fine, and often the *right* choice, for short, bounded content (a form, a settings screen with a fixed dozen rows) — virtualization has its own overhead (measuring, recycling, maintaining a viewport window) that isn't worth paying for content that was never going to be a performance problem in the first place. The rule of thumb from the research: default to `FlatList` once you're past a couple dozen items, and always for anything unbounded (an infinite feed, search results, chat history).

**Follow-up/Cross Questions:**
- Why does `ScrollView` becoming a performance problem show up specifically as memory growth rather than dropped frames, at least initially?
  *Short answer:* Every child is mounted and held in memory regardless of visibility, so the earliest symptom is memory footprint climbing with list length; dropped frames follow once that memory pressure and the sheer number of mounted native views start costing real layout/paint time too.
- Is there a middle ground between `ScrollView` and `FlatList` for moderately-sized, mostly-static lists?
  *Short answer:* `FlatList` with `initialNumToRender` tuned up and virtualization effectively minimized can behave close to a `ScrollView` for moderate lists while still keeping the option to scale, though for genuinely small/static content plain `ScrollView` remains simpler and perfectly adequate.

---

## 8. Explain controlled vs uncontrolled inputs in RN specifically — is this the same as the web?

**Short Answer:** Conceptually identical to React on the web (see `topics/react/react-core-concepts.md` Q10) — a controlled `TextInput` gets its value from state via `value`+`onChangeText` and React is the source of truth; an uncontrolled one manages its own internal text state, read imperatively via a ref when needed. RN's convention strongly favors controlled inputs as the default pattern, more so than typical web form code often does.

**Deep Explanation:**
`<TextInput value={text} onChangeText={setText} />` is the standard RN pattern — every keystroke updates state, which re-renders the input with the (usually identical) value back. This isn't just style preference: RN forms very commonly need the current text value available elsewhere immediately (live validation, character counters, a search-as-you-type filter, syncing to a sibling field) in a way that makes controlled inputs the practical default far more consistently than plain web forms, where uncontrolled inputs read via ref-on-submit are a completely normal, common pattern.

The performance caveat is the same one covered in the React core file: a controlled input re-renders the component on every keystroke, which is usually irrelevant but can matter in a screen with many expensive sibling components unless they're memoized — worth being ready to mention that RN's typical scale (mobile forms, rarely hundreds of simultaneous fields) makes this a much less common real bottleneck than large web forms sometimes hit.

**Follow-up/Cross Questions:**
- Why might a chat message input specifically favor an uncontrolled approach despite RN's controlled-by-default convention?
  *Short answer:* A high-frequency, latency-sensitive input like a chat compose box benefits from skipping a re-render on every keystroke, so some RN apps intentionally use a ref-based uncontrolled input there and only read the value on send, trading live-validation convenience for typing responsiveness.
- Does `TextInput`'s native text-editing behavior (autocorrect, cursor position) differ in how it interacts with controlled state compared to a web `<input>`?
  *Short answer:* Yes, in practice — because each keystroke on a controlled `TextInput` round-trips through JS state before the displayed value updates, poorly optimized re-renders can visibly interfere with cursor position/IME composition on some Android keyboards, a known RN-specific rough edge less common with plain web inputs.
