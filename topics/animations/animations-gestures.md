# Animations & Gestures

> **Scope:** The built-in `Animated` API vs Reanimated 3, worklets and the UI-thread execution model, Gesture Handler, and `LayoutAnimation` — where each fits and why "just use Reanimated for everything" is the practical 2026 answer for anything non-trivial.
>
> **Sourcing note:** Grounded in live web research this session — [Vincent Asscher's 2026 RN interview questions guide](https://dev.to/asscher/56-react-native-interview-questions-junior-to-senior-2026-234e) covers this exact topic directly and in detail. Explanations and examples below are written fresh for this repo, and build on the JS-thread/UI-thread and Fabric/JSI concepts already covered in `topics/architecture/react-native-new-architecture.md`.

---

## 1. Why does the built-in `Animated` API need `useNativeDriver: true`, and what are its limits even with that flag on?

**Short Answer:** By default, `Animated` computes each animation frame's values on the JS thread and sends them across to the native side every frame — if the JS thread is busy (data processing, a re-render, garbage collection), frames get dropped and the animation stutters. `useNativeDriver: true` hands the *entire* animation (not just the trigger) to the native side to run independently of the JS thread — but it only supports non-layout properties (`opacity`, `transform`), not layout properties like `width`, `height`, or `top`/`left`, which still require the JS thread and can still drop frames under load.

**Deep Explanation:**
Without the native driver, `Animated.timing(value, { toValue: 1, duration: 300 }).start()` calculates each intermediate frame value in JS and pushes it across to the native view on every tick — completely dependent on the JS thread being free and responsive at 60fps, which is a fragile assumption the moment anything else (a network response handler, a heavy re-render elsewhere in the tree) competes for JS thread time during that same window. `useNativeDriver: true` changes this fundamentally: the animation's entire timing/interpolation logic is serialized once and handed to the native animation system, which then drives the view updates directly, completely independent of whatever the JS thread is doing for the rest of the animation's duration.

The catch is the property restriction: native-driver animations only work for properties that don't require triggering a new layout pass (`opacity`, `transform` — scale, translate, rotate), because those can be applied directly to a rendered layer without recomputing the surrounding layout. Properties that *do* affect layout (`width`, `height`, `top`, `margin`) can't be handed off this way under the classic `Animated` API, because changing them requires re-running Yoga's layout calculation, which historically had to happen on the JS/UI thread pairing the old architecture used — this is exactly the gap that made Reanimated (Q2) the standard answer for anything beyond simple opacity/transform effects.

**Follow-up/Cross Questions:**
- Why can `opacity` and `transform` be handled entirely on the native side, but `width` and `height` can't, under the classic `Animated` API?
  *Short answer:* `opacity`/`transform` are purely visual/compositing properties applied to an already-laid-out view (like a GPU layer transform), requiring no new layout pass — `width`/`height` changes require Yoga to recompute the surrounding layout tree, which the classic `Animated` native driver has no mechanism to trigger independently of the JS thread.
- What's a concrete symptom you'd see in an app relying on non-native-driver `Animated` animations while the JS thread is under load?
  *Short answer:* Visible stutter or complete freezing of the animation exactly during the period the JS thread is busy (e.g., during a heavy state update or a large list re-render), because the animation's frame-by-frame values are computed on that same contended thread rather than running independently.

---

## 2. What is Reanimated, and what does "runs on the UI thread via worklets" actually mean mechanically?

**Short Answer:** Reanimated (v3+, the current standard) lets you write animation logic in JavaScript that gets compiled into "worklets" — small, self-contained functions that can execute directly on the UI thread (not the JS thread), independent of whatever the JS thread is doing. This is why Reanimated animations stay smooth at 60fps even when the JS thread is completely busy processing data, unlike the classic `Animated` API's layout-property limitation from Q1.

**Deep Explanation:**
A worklet is marked with the `'worklet'` directive (or implicitly created by Reanimated's hooks like `useAnimatedStyle`), and Reanimated's Babel plugin compiles it so it can be serialized and run on a separate JS runtime that lives on the UI thread — a genuinely different execution context from your app's main JS thread, connected via JSI's ability to make direct, synchronous calls across threads without the old bridge's async serialization overhead. When you update a `useSharedValue`, the change propagates directly to whatever worklets reference it, and those worklets execute right there on the UI thread, updating the native view immediately — no round trip back to the main JS thread required for the animation frame itself.

The critical mental model interviewers specifically probe for: **shared values are not React state**. `const offset = useSharedValue(0)` and later `offset.value = 100` does *not* trigger a React re-render — it directly mutates a value the UI thread's worklets read, completely outside React's render cycle. This is precisely why Reanimated animations don't compete with React re-renders for the JS thread's attention, and it's also why mixing shared values with regular component state requires care: reading `offset.value` during a React render doesn't subscribe your component to its changes the way `useState` would.

**Follow-up/Cross Questions:**
- Why doesn't updating a `useSharedValue`'s `.value` trigger a React component re-render?
  *Short answer:* Shared values are intentionally designed to live outside React's state/render system entirely — they're read and written directly by UI-thread worklets, and mutating `.value` only notifies those worklets' internal subscriptions, never React's reconciler.
- What role does JSI specifically play in making worklets possible, versus the old bridge architecture?
  *Short answer:* JSI allows direct, synchronous function calls between JS and native code without serializing everything to JSON and passing it across an async bridge queue — this is what makes it feasible to run a worklet's compiled logic on a separate UI-thread JS runtime and have it communicate with native view updates with minimal overhead.

---

## 3. How does Gesture Handler relate to Reanimated, and why can't you build performant gesture-driven UI with the plain React Native `PanResponder`/touch APIs alone?

**Short Answer:** `react-native-gesture-handler` recognizes and tracks native touch gestures (pan, pinch, tap, long-press) using the platform's own native gesture recognition system rather than RN's JS-thread-based touch event system, and it's designed to feed gesture state directly into Reanimated worklets — so a drag gesture can update a shared value and drive an animation entirely on the UI thread, with zero JS-thread round trips per touch-move event.

**Deep Explanation:**
RN's built-in `PanResponder` and raw touch event handlers process every touch-move event on the JS thread — for a fast drag gesture producing many events per second, that's a lot of JS-thread traffic for something that's fundamentally about moving a view around, and any JS-thread contention during the gesture (again, the same fragility as Q1's non-native-driver `Animated`) causes visible lag between your finger and the dragged element. Gesture Handler instead delegates gesture *recognition* to native code (`UIGestureRecognizer` on iOS, similar APIs on Android), which can then hand off gesture state changes directly to a Reanimated worklet via the `useAnimatedGestureHandler`/newer Gesture API, keeping the entire drag-to-visual-update loop on the UI thread with no per-touch-move trip back to JS.

This pairing (Gesture Handler for recognition, Reanimated for the resulting animation) is the standard combination for anything gesture-driven that needs to feel genuinely responsive — a swipeable card, a bottom sheet, a custom slider — precisely because it removes the JS thread from the hot path of "finger moves, view should move too," which is the exact class of interaction most sensitive to any JS-thread jank.

**Follow-up/Cross Questions:**
- Why is gesture *recognition* specifically delegated to native code rather than just the resulting animation?
  *Short answer:* Recognizing a gesture (distinguishing a pan from a tap from a long-press, tracking velocity/direction) itself involves processing many rapid touch events — doing that recognition natively, not just the animation that follows it, avoids JS-thread involvement in the entire hot path, not just the visual update step.
- What would happen to a swipeable card's responsiveness if you used Gesture Handler for detection but the classic `Animated` API (without native driver, or for a layout property) for the resulting movement?
  *Short answer:* You'd reintroduce the exact JS-thread bottleneck Gesture Handler was meant to avoid — the gesture would be recognized natively and instantly, but the visual response driven by a JS-thread-dependent animation could still lag or stutter under JS thread contention, defeating much of the benefit of pairing them.

---

## 4. What is `LayoutAnimation`, and why is it described as "little control" compared to Reanimated?

**Short Answer:** `LayoutAnimation` is a simple, one-line API that automatically animates the *next* layout change (elements appearing, disappearing, resizing, or repositioning as a result of a state update) without you specifying individual property animations — it's genuinely convenient for simple transitions, but it offers only a handful of preset animation types/durations and no fine-grained control over individual elements' timing, easing curves, or gesture-driven interruption.

**Deep Explanation:**
`LayoutAnimation.configureNext(LayoutAnimation.Presets.easeInEaseOut)` called right before a state update that changes layout (adding/removing a list item, toggling a section's visibility) automatically animates the resulting layout diff — elements sliding into their new positions, fading in/out — without you writing any explicit animated-value logic at all. This is genuinely the fastest way to get a "smooth transition" for simple cases like an accordion expanding or a list item being removed with a fade.

The "little control" characterization is accurate: you're choosing from a small set of presets (or a custom config object with limited options) applied uniformly to *the whole layout change*, not animating individual elements with different timing/easing, not able to interrupt or reverse the animation mid-flight based on a gesture, and not able to chain it with other animation logic the way Reanimated's shared-value-driven approach allows. It's the right tool specifically for "I want this layout change to not feel abrupt" with minimal code, and the wrong tool the moment you need per-element control, gesture interruption, or anything beyond a simple preset transition — at which point Reanimated (often combined with `LayoutAnimation`-equivalent APIs Reanimated itself now provides, like its own layout animations feature) is the answer.

**Follow-up/Cross Questions:**
- What's a concrete UI case where `LayoutAnimation`'s lack of per-element control becomes a real limitation?
  *Short answer:* A list where different items need staggered entrance animations (each starting slightly after the previous) — `LayoutAnimation` applies one uniform transition to the whole layout diff, with no mechanism for staggering individual items' timing the way an explicit per-item animated value could.
- Does `LayoutAnimation` run on the UI thread the way Reanimated worklets do?
  *Short answer:* It's implemented as a native animation of the layout transition itself once triggered, so it doesn't have the classic `Animated` API's JS-thread-per-frame dependency — but it's still a fundamentally different, much more limited mechanism than Reanimated's general-purpose worklet system, not a comparable alternative for complex animation needs.

---

## 5. If someone asks "how would you build a smooth, interruptible bottom sheet," what's the actual architecture, referencing the pieces above?

**Short Answer:** Gesture Handler (Q3) recognizes the drag gesture natively and feeds pan updates directly to a Reanimated shared value; `useAnimatedStyle` (Q2) derives the sheet's `transform: translateY` from that shared value so the sheet visually tracks the finger with zero JS-thread involvement per frame; on release, a spring or decay animation (again running via Reanimated on the UI thread) settles the sheet into its nearest snap point, informed by gesture velocity for a natural-feeling interruption/fling behavior.

**Deep Explanation:**
This question is specifically designed to check whether a candidate can compose the individual pieces (Q1-Q4) into a coherent real answer rather than just defining each one in isolation. The full loop: `Gesture.Pan().onUpdate((event) => { translateY.value = event.translationY })` ties native gesture recognition directly to a shared value update — both steps running off the JS thread. `useAnimatedStyle(() => ({ transform: [{ translateY: translateY.value }] }))` derives the actual style object from that shared value, and because it's itself a worklet, this derivation also runs on the UI thread, so the sheet visually follows the finger with no perceptible lag regardless of what the JS thread is doing elsewhere in the app.

On release (`onEnd`), rather than a plain animation to a fixed endpoint, a well-built sheet uses the gesture's final velocity to decide which snap point to settle toward (a fast upward flick should snap open even if released only partway up) and drives that settle with `withSpring`/`withDecay` — both Reanimated animation functions that also execute entirely on the UI thread, meaning the whole gesture-to-settle interaction never touches the JS thread except for the one-time setup of the gesture and animated-style definitions. This is the concrete, composed answer that demonstrates understanding of why each piece (native gesture recognition, UI-thread shared values, UI-thread-driven settle animations) matters, rather than three separate facts recited independently.

**Follow-up/Cross Questions:**
- Why does using the gesture's velocity (not just its final position) matter for the snap-point decision on release?
  *Short answer:* A fast flick released partway through its travel should still snap to the intended endpoint (open or closed) the way a native iOS/Android sheet behaves — using only the release position would feel unnatural and unresponsive to genuinely fast gestures, which is why `withDecay`/velocity-aware spring configs are used instead of a plain position-only animation.
- Where, if anywhere, does the JS thread get involved in this entire bottom-sheet interaction after initial setup?
  *Short answer:* Ideally nowhere during the drag/settle interaction itself — the gesture recognition, shared value updates, style derivation, and settle animation are all designed to run on the UI thread; the JS thread is only involved once, defining the gesture and animated-style worklets when the component mounts.
