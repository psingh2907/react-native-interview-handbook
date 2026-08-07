# Animations & Gestures

## Metadata

- Difficulty: Intermediate to Advanced
- Experience Level: 3–6 years
- Last Updated: 2026-08-07
- Source: Web-researched (2026 RN interview guides) + practical knowledge. Full citations: `resources/curated-resources.md`.

---

## Q1. Why does the built-in `Animated` API need `useNativeDriver`, and what are its limits?

### Short Answer

By default `Animated` computes each frame's value on the JS thread — a busy JS thread drops frames. `useNativeDriver: true` hands the whole animation to native to run independently — but only supports non-layout properties (`opacity`, `transform`), not `width`/`height`/`top`.

### Deep Explanation

- Without the native driver: every frame value is computed in JS and pushed across — fragile to any JS-thread contention during the animation.
- With it: timing/interpolation is serialized once and handed to the native animation system, which drives view updates independently.
- The property restriction exists because `opacity`/`transform` apply to an already-laid-out view (compositing only), while `width`/`height` require re-running Yoga layout.
- That gap is exactly why Reanimated became the standard for anything beyond simple fades/transforms.

### Follow-up / Cross Questions

- Why can `opacity`/`transform` run natively but `width` can't?
  *Short answer:* They're compositing-level properties on an already-laid-out view; `width` changes require recomputing the surrounding layout tree, which the classic native driver can't trigger independently.
- Symptom of non-native-driver animations under JS load?
  *Short answer:* Visible stutter or freezing exactly while the JS thread is busy, since frame values are computed on that contended thread.

---

## Q2. What is Reanimated, and what does "runs on the UI thread via worklets" mean?

### Short Answer

Reanimated compiles marked JS functions into "worklets" that execute on the UI thread in a separate JS runtime, independent of the main JS thread — so animations stay at 60fps even when JS is fully busy.

### Deep Explanation

- A worklet is marked with `'worklet'` (or created implicitly by hooks like `useAnimatedStyle`) and compiled by Reanimated's Babel plugin.
- It runs in a second JS runtime living on the UI thread, connected via JSI's direct cross-thread calls (no old-bridge serialization).
- **Shared values are not React state** — `offset.value = 100` does *not* trigger a re-render; it directly updates what UI-thread worklets read.
- That's precisely why Reanimated animations never compete with React re-renders for JS-thread time.

### Follow-up / Cross Questions

- Why doesn't updating a shared value re-render the component?
  *Short answer:* Shared values live outside React's state system entirely — mutating `.value` notifies UI-thread worklets, never React's reconciler.
- What does JSI enable here that the old bridge couldn't?
  *Short answer:* Direct synchronous cross-thread calls without JSON serialization, making a second UI-thread JS runtime feasible with low overhead.

---

## Q3. How does Gesture Handler relate to Reanimated, and why not just `PanResponder`?

### Short Answer

Gesture Handler recognizes gestures using the platform's *native* recognizers rather than RN's JS-thread touch system, and feeds gesture state straight into Reanimated worklets — so a drag updates the view entirely on the UI thread with no JS round trip per touch-move.

### Deep Explanation

- `PanResponder` processes every touch-move on the JS thread — a lot of traffic for "move this view," and any JS contention shows as lag between finger and element.
- Gesture Handler delegates recognition to `UIGestureRecognizer`/Android equivalents, then hands state changes directly to a worklet.
- The pairing (GH for recognition, Reanimated for the resulting animation) removes the JS thread from the entire "finger moves → view moves" hot path.

### Follow-up / Cross Questions

- Why delegate *recognition* natively, not just the animation?
  *Short answer:* Recognition itself processes many rapid touch events (distinguishing pan from tap, tracking velocity) — doing it natively keeps the whole hot path off JS.
- What if you used GH for detection but classic `Animated` for the movement?
  *Short answer:* You'd reintroduce the JS-thread bottleneck — instant recognition but laggy visual response under load, defeating most of the benefit.

---

## Q4. What is `LayoutAnimation`, and why "little control"?

### Short Answer

A one-line API that automatically animates the *next* layout change — genuinely convenient for simple transitions, but limited to a few presets applied uniformly, with no per-element timing, easing, or gesture interruption.

### Deep Explanation

- `LayoutAnimation.configureNext(preset)` before a state update animates the resulting layout diff (items appearing, resizing, repositioning).
- Right tool for "make this accordion/list-removal not feel abrupt" with minimal code.
- Wrong tool the moment you need staggered per-item timing, interruptible/reversible animation, or chaining with other animation logic — that's Reanimated territory (which now offers its own layout animations too).
- Android historically required `UIManager.setLayoutAnimationEnabledExperimental(true)`.

### Follow-up / Cross Questions

- A concrete case where the lack of per-element control bites?
  *Short answer:* Staggered list entrance animations — `LayoutAnimation` applies one uniform transition to the whole diff, with no per-item timing offset.
- Does it run on the UI thread like Reanimated?
  *Short answer:* It's a native animation of the layout transition, so it avoids the per-frame JS dependency — but it's a far more limited mechanism, not a general-purpose alternative.

---

## Q5. Walk through building a smooth, interruptible bottom sheet.

### Short Answer

Gesture Handler recognizes the pan natively and writes to a Reanimated shared value; `useAnimatedStyle` derives `translateY` from it (also a worklet, also UI thread); on release, velocity-aware `withSpring`/`withDecay` settles to the nearest snap point — all without touching the JS thread.

### Deep Explanation

- `Gesture.Pan().onUpdate(e => { translateY.value = e.translationY })` — native recognition → shared value, both off the JS thread.
- `useAnimatedStyle(() => ({ transform: [{ translateY: translateY.value }] }))` — derivation is itself a worklet, so it runs UI-side too.
- `onEnd`: use the gesture's *velocity*, not just final position, to pick the snap point — a fast flick should complete even if released partway.
- After mount-time setup, the JS thread is uninvolved in the entire drag-and-settle interaction.

### Follow-up / Cross Questions

- Why does release velocity matter, not just position?
  *Short answer:* A fast flick released partway should still snap to its intended endpoint, matching native sheet behavior — position-only feels unresponsive to genuinely fast gestures.
- Where is the JS thread involved at all here?
  *Short answer:* Only once at mount, defining the gesture and animated-style worklets — never during the drag or settle.

---

## Q6. What causes animation jank, and how do you diagnose which kind you have?

### Short Answer

Either the JS thread is blocked (JS-driven animations stutter, touch lags) or the UI thread is overloaded (everything freezes, including native-driven animations). The RN perf monitor's separate JS FPS and UI FPS readouts tell you which.

### Deep Explanation

- JS FPS dropping, UI FPS fine → heavy JS work (large re-renders, expensive computation, a busy list) — fix by moving animation to Reanimated and reducing render work.
- UI FPS dropping → too many views, expensive layout, large images decoding, heavy native work on the main thread — fix by simplifying the view tree and offloading native work.
- Both dropping → often a bridge/JSI-heavy pattern or a genuinely overloaded device.
- Profile on a real low-end Android device; a simulator on a fast Mac hides almost all of this.

### Follow-up / Cross Questions

- Why is testing on a simulator misleading for animation performance?
  *Short answer:* Desktop-class CPU/GPU hides the JS and UI thread contention that actually causes jank on mid-range Android hardware.
- If UI FPS is fine but the animation still stutters, what does that point to?
  *Short answer:* A JS-driven animation competing with JS-thread work — the fix is moving it to the native driver or Reanimated, not reducing view complexity.

---

## Q7. How do you animate layout properties (height, width) performantly?

### Short Answer

Avoid animating them directly where possible — use `transform: scaleY` or opacity for visual effect, or animate layout with Reanimated (which handles layout properties on the UI thread) rather than the classic `Animated` API's JS-thread path.

### Deep Explanation

- Layout property animation forces a Yoga layout pass per frame — expensive and restricted from the classic native driver (Q1).
- Common substitutions: `scaleY` instead of `height`, `translateX` instead of `left`, `opacity` instead of mount/unmount.
- When you genuinely need real layout animation (a genuinely resizing container that affects siblings), Reanimated's layout animations or `LayoutAnimation` are the tools — not classic `Animated`.
- Absolute positioning a element out of flow lets you animate it with transforms without disturbing siblings' layout.

### Follow-up / Cross Questions

- Why is `scaleY` cheaper than animating `height`?
  *Short answer:* `scaleY` is a compositing transform on an already-laid-out view; `height` re-runs layout for the element and potentially its siblings every frame.
- When is real layout animation unavoidable?
  *Short answer:* When the resizing element must actually push/pull surrounding siblings — a transform only changes visual appearance, not the layout other elements respond to.
