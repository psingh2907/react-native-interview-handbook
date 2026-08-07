# FlatList Performance Optimization in React Native

## Metadata

- Difficulty: Intermediate → Advanced
- Experience Level: 5+ years
- Last Updated: 2026-02-05
- Source: React Native core APIs, production experience

---

## Q1. Why does `FlatList` performance degrade with large datasets, and what are the primary bottlenecks?

### Short Answer

Performance degrades due to excessive re-renders, expensive item layouts, poor virtualization configuration, and unstable props causing unnecessary reconciliation.

### Deep Explanation

`FlatList` is a virtualized list backed by `VirtualizedList`. While it only renders a window of items, several factors can negate its benefits:

- **Re-renders**: Inline functions, unstable `renderItem`, or changing parent state force visible items to re-render.
- **Layout cost**: Variable-height items require runtime measurement, delaying scroll and mounting.
- **Virtualization misconfiguration**: Incorrect `windowSize`, `initialNumToRender`, or `maxToRenderPerBatch` can cause over-rendering.
- **JS thread pressure**: Heavy render logic, synchronous calculations, or frequent state updates block scrolling.
- **Key instability**: Non-deterministic or index-based keys break recycling and diffing.

The bottleneck is rarely the list itself—it is usually how items are rendered and how often React reconciliation is triggered.

### Real-world Example (React Native)

A feed screen rendering 1,000+ cards with inline `onPress={() => ...}` handlers and dynamic height images results in dropped frames during fast scrolls, especially on low-end Android devices.

### Follow-up / Cross Questions

- How does React reconciliation interact with `VirtualizedList`?
  *Short answer:* Only items in the current render window get reconciled each pass; items scrolled out are unmounted/recycled rather than diffed every render.
- Why are variable-height rows more expensive than fixed-height ones?
  *Short answer:* Without a known height, RN must measure each row after render (`onLayout`) before it can compute scroll offsets and virtualization boundaries — an extra layout pass `getItemLayout` would otherwise skip.

---

## Q2. How does `getItemLayout` improve performance, and when should it be avoided?

### Short Answer

`getItemLayout` allows `FlatList` to skip runtime measurement by providing deterministic item sizes, enabling faster scroll-to-index and mounting.

### Deep Explanation

Without `getItemLayout`, React Native measures item layouts asynchronously after render. This introduces delays for:

- Initial render
- `scrollToIndex`
- Fast scroll jumps

By providing `{ length, offset, index }`, `FlatList` can:

- Calculate positions synchronously
- Avoid layout passes
- Reduce memory churn

However, it should be avoided when:

- Item heights are dynamic or content-driven
- Conditional rendering changes layout size
- Animations affect item dimensions

Incorrect `getItemLayout` values cause visual glitches, incorrect scroll positions, and broken virtualization.

### Real-world Example (React Native)

A chat app with fixed-height message bubbles uses `getItemLayout` to enable instant jump-to-message and smooth infinite scroll without layout thrashing.

### Follow-up / Cross Questions

- What happens internally if `getItemLayout` returns incorrect offsets?
  *Short answer:* Scroll position math, `scrollToIndex`, and initial placement go wrong — items can appear misaligned, jump, or the list scrolls to the wrong spot.
- How would you optimize a list with mixed fixed and dynamic heights?
  *Short answer:* Group items into fixed-height “slots” where possible, or maintain a measured-height cache keyed by item id/type to approximate offsets without waiting on every layout pass.

---

## Q3. Explain the role of `keyExtractor` in FlatList performance.

### Short Answer

A stable, unique `keyExtractor` is critical for item recycling and minimizing unnecessary re-renders.

### Deep Explanation

React uses keys to match elements between renders. In `FlatList`:

- Stable keys allow item views to be reused
- Index-based keys break recycling when items are inserted or removed
- Changing keys force unmount/mount cycles instead of updates

Best practices:

- Use a backend-provided immutable ID
- Never use array index for mutable lists
- Ensure keys do not change across renders

Unstable keys directly increase memory usage and JS work during scroll.

### Real-world Example (React Native)

A notifications list using `index` as key causes the entire visible window to re-render when a new notification arrives at the top, resulting in scroll jank.

### Follow-up / Cross Questions

- Why does using index as key sometimes appear to “work”?
  *Short answer:* It only breaks when items are inserted/removed/reordered — a static list masks the bug because nothing ever shifts position.
- How do keys affect view recycling on Android vs iOS?
  *Short answer:* Both use key-based recycling to decide reuse vs. remount; unstable keys cause excessive teardown/recreation on both, though it's typically more visibly janky on Android due to heavier view-inflation cost.

---

## Q4. How do `React.memo`, `useCallback`, and `useMemo` impact FlatList performance?

### Short Answer

They reduce unnecessary re-renders by stabilizing component identity, props, and function references.

### Deep Explanation

In `FlatList`, only visible items are rendered—but they can still re-render frequently.

- `React.memo`: Prevents item re-render if props are shallow-equal
- `useCallback`: Stabilizes function references passed to items
- `useMemo`: Prevents expensive calculations during render

Misuse risks:

- Over-memoization increases memory usage
- Incorrect dependency arrays cause stale data bugs

Memoization is effective only when combined with stable props and proper keys.

### Real-world Example (React Native)

A product list memoizes `renderItem` and wraps row components in `React.memo`, reducing re-renders during filter state changes from ~20 per scroll frame to near zero.

### Follow-up / Cross Questions

- When does `React.memo` not help?
  *Short answer:* When it receives new object/array/function props every render (unrelated to its own memoization), since shallow prop comparison always sees them as changed.
- How do you detect wasted renders in a list?
  *Short answer:* React DevTools Profiler's highlight-updates/“why did this render” feature, or manual render-count logging per row.

---

## Q5. What are the trade-offs of tuning `windowSize`, `initialNumToRender`, and `maxToRenderPerBatch`?

### Short Answer

These props balance memory usage, scroll smoothness, and time-to-interactive.

### Deep Explanation

- **`initialNumToRender`**: Controls first paint cost
  - Too high → slow screen load
  - Too low → blank areas during fast scroll

- **`windowSize`**: Number of screens worth of items kept mounted
  - Larger → smoother scroll, more memory
  - Smaller → less memory, higher risk of blanking

- **`maxToRenderPerBatch`**: Items rendered per frame
  - Higher → faster fill, more JS load
  - Lower → smoother JS thread, slower content fill

Optimal values depend on:

- Item complexity
- Device class (low-end vs flagship)
- Scroll velocity expectations

### Real-world Example (React Native)

An e-commerce catalog reduces `windowSize` on Android Go devices to prevent OOM crashes while keeping a higher value on iOS.

### Follow-up / Cross Questions

- How would you dynamically tune these values per device?
  *Short answer:* Key off a device-capability signal (RAM, benchmark score, or a library like `react-native-device-info`) to lower these values on low-end devices, raise them on high-end ones.
- What metrics would you monitor to validate changes?
  *Short answer:* Scroll frame-drop rate/FPS, JS thread blocked time, and time-to-first-item-visible after tuning.

---

## Q6. When should you replace `FlatList` with alternatives like `SectionList` or custom virtualization?

### Short Answer

When data structure, interaction patterns, or performance constraints exceed what `FlatList` can handle efficiently.

### Deep Explanation

`FlatList` is optimal for:

- Homogeneous rows
- Linear data
- Moderate interaction complexity

Consider alternatives when:

- You need grouped data with headers (`SectionList`)
- You require bi-directional or grid virtualization with complex spans
- You need extreme performance with custom native-backed lists

Replacing `FlatList` increases maintenance cost and complexity, so optimization should be exhausted first.

### Real-world Example (React Native)

A financial app replaces a deeply nested `FlatList` setup with a single `SectionList` to eliminate nested virtualization conflicts and scroll lag.

### Follow-up / Cross Questions

- Why are nested `FlatList`s problematic?
  *Short answer:* Each nested list virtualizes independently of the outer one's viewport, often causing double-virtualization bugs or broken scroll behavior.
- What limitations of `VirtualizedList` affect advanced use cases?
  *Short answer:* It assumes single-direction scroll and roughly uniform item cost — grids, masonry layouts, or highly heterogeneous items usually need a purpose-built library (FlashList, RecyclerListView).

---

## Q7. How does `removeClippedSubviews` affect FlatList performance across platforms?

### Short Answer

`removeClippedSubviews` improves memory usage by unmounting off-screen views but can cause rendering issues and scroll glitches, especially on Android.

### Deep Explanation

When enabled, views outside the visible viewport are detached from the native view hierarchy. This reduces:

- Native memory footprint
- Overdraw cost
- Layout complexity

However, trade-offs differ by platform:

- **Android**: More aggressive clipping; can cause flickering, missing items, or broken shadows due to view recycling quirks.
- **iOS**: More stable but limited gains due to UIKit’s own optimizations.

It also breaks assumptions for:

- Absolute-positioned elements
- Shared element transitions
- Complex z-index stacking

This flag should only be enabled after validating scroll stability on target devices.

### Real-world Example (React Native)

A media-heavy feed enables `removeClippedSubviews` on Android low-end devices to prevent OOM crashes but disables it on iOS to avoid shadow clipping artifacts.

### Follow-up / Cross Questions

- Why does `removeClippedSubviews` behave differently on Android?
  *Short answer:* It's implemented via native view-visibility toggling in Android's view hierarchy, historically with more edge-case bugs (e.g., clipped views not un-clipping correctly) than iOS's UIKit-based clipping.
- How does this interact with Fabric and the new architecture?
  *Short answer:* Fabric's more predictable commit model reduces some historical flakiness, but it's still considered a legacy optimization — newer list libraries like FlashList handle recycling natively and don't need it.

---

## Q8. What performance issues arise from nested FlatLists, and how can they be mitigated?

### Short Answer

Nested FlatLists disable windowing optimizations and often lead to excessive mounting, scroll conflicts, and dropped frames.

### Deep Explanation

`VirtualizedList` assumes control over scroll boundaries. Nesting breaks this assumption:

- Parent list cannot accurately measure child list height
- Child list often renders all items eagerly
- Scroll events propagate inefficiently

Mitigation strategies:

- Flatten data into a single list
- Use `SectionList` for grouped content
- Replace inner lists with `map` when item count is small
- Disable scrolling on inner lists and delegate to parent

Ignoring these patterns leads to exponential render cost.

### Real-world Example (React Native)

A home screen with horizontal carousels inside a vertical feed replaces inner FlatLists with paginated views to restore virtualization and improve scroll FPS.

### Follow-up / Cross Questions

- Why does `nestedScrollEnabled` not solve virtualization issues?
  *Short answer:* It only resolves gesture/scroll-event conflicts between nested scrollables on Android — it doesn't change that the inner list still fully virtualizes independent of the outer viewport.
- How would you profile nested list rendering cost?
  *Short answer:* React DevTools Profiler combined with native frame timing (Systrace/Instruments) to see whether the outer or inner list dominates dropped frames.

---

## Q9. How does heavy usage of images impact FlatList performance, and what optimizations are required?

### Short Answer

Images increase memory pressure, layout cost, and JS-native coordination, making them a primary source of scroll jank.

### Deep Explanation

Key performance risks:

- Image decoding on the main thread
- Large bitmap memory allocation
- Layout reflow after image load
- Overdraw from transparent backgrounds

Optimizations include:

- Explicit width and height to avoid re-layout
- Deferred loading for off-screen images
- Caching strategies tuned per platform
- Avoiding inline base64 images

Image-heavy lists stress both JS and native layers, so optimizations must be holistic.

### Real-world Example (React Native)

A social feed predefines image dimensions from metadata and delays high-resolution loads until scroll settles, reducing frame drops during fast scroll.

### Follow-up / Cross Questions

- Why do images affect Android more than iOS?
  *Short answer:* Android's default bitmap decoding/memory model is less efficient without extra config (no automatic downsampling), and its native heap for bitmaps is a common OOM source; iOS's image pipeline manages memory more predictably.
- How does image decoding interact with the JS thread?
  *Short answer:* Decoding itself typically runs off the JS thread, but any JS-side state updates triggered by load/error callbacks, plus layout recalculation on image load, do consume JS thread time.

---

## Q10. What are the implications of state updates inside FlatList items?

### Short Answer

Local state updates inside items can trigger frequent re-renders and break list-level performance guarantees.

### Deep Explanation

Each item is a React component:

- Local state updates re-render the item
- Parent state updates may re-render all visible items
- Derived state inside render multiplies cost

Common pitfalls:

- Tracking selection state locally per item
- Inline derived values based on global state
- Dispatching actions on scroll-related events

Preferred patterns:

- Lift state to a normalized store
- Use refs for transient UI state
- Batch updates outside scroll events

### Real-world Example (React Native)

A selectable list moves checkbox state from item-level `useState` to a centralized store, reducing cascading re-renders during rapid selection changes.

### Follow-up / Cross Questions

- When is local state inside items acceptable?
  *Short answer:* For UI-only, isolated state that doesn't need to propagate elsewhere (e.g., a row's own expand/collapse toggle), especially if the row is memoized.
- How does React’s batching affect scroll performance?
  *Short answer:* Batching reduces render passes from rapid near-simultaneous updates; when updates fall outside the batching window (e.g., certain async callbacks), each triggers its own render pass, hurting scroll smoothness.

---

## Q11. How do layout animations and reordering affect FlatList performance?

### Short Answer

Layout animations introduce synchronous layout passes that can severely impact scroll performance if misused.

### Deep Explanation

Reordering items triggers:

- Key-based reconciliation
- Layout recalculation
- Potential view remounts

When combined with:

- `LayoutAnimation`
- Animated height/position changes
- Frequent list mutations

The result is blocked JS and UI threads.

Best practices:

- Avoid animating during scroll
- Freeze list updates while scrolling
- Use native-driven animations when possible

### Real-world Example (React Native)

A drag-and-drop list disables scroll during reorder animations to prevent layout thrashing and gesture conflicts.

### Follow-up / Cross Questions

- Why are layout animations more expensive than transform animations?
  *Short answer:* Layout animations (height/position changes) force a full re-measure/re-layout pass; transform animations (translate/scale/opacity) run purely on the compositor/GPU without touching layout.
- How does Fabric change layout scheduling?
  *Short answer:* Layout is computed off the main thread against an immutable Shadow Tree and committed atomically — more predictable/coalesced than the old architecture's layout scheduling.

---

## Q12. How do you profile and validate FlatList performance in production builds?

### Short Answer

By measuring real device metrics, JS thread usage, and render frequency under realistic data and interaction patterns.

### Deep Explanation

Key techniques:

- Release-mode profiling only
- Monitoring dropped frames and scroll FPS
- Logging render counts per item
- Simulating low-end device constraints

Anti-patterns:

- Trusting debug-mode performance
- Profiling with small datasets
- Ignoring memory pressure signals

Performance tuning without measurement often regresses over time.

### Real-world Example (React Native)

A production app logs item render counts and correlates them with scroll FPS drops to identify expensive row components missed during development profiling.

### Follow-up / Cross Questions

- Why is debug mode misleading for performance?
  *Short answer:* Debug builds run unminified JS with extra dev-only checks and without the full benefit of Hermes bytecode precompilation, making them meaningfully slower than what users actually see.
- What signals indicate virtualization failure in production?
  *Short answer:* Rapidly growing memory during scroll, frame-drop rate increasing the longer a session runs, or unbounded main-thread view count (indicating clipped views aren't actually recycled).

---

## Q13. What are the performance implications of dynamically changing item heights after initial render?

### Short Answer

Dynamic height changes trigger layout recalculation and can break virtualization assumptions, leading to jank and incorrect scroll positions.

### Deep Explanation

When item height changes after mount:

- The list must re-measure content size
- Offsets for subsequent items become invalid
- Scroll position may jump or rubber-band

Common triggers:

- Expanding/collapsing content
- Images loading without fixed dimensions
- Conditional rendering based on async data

Mitigation strategies:

- Reserve space with skeletons or placeholders
- Animate height changes outside scroll interactions
- Batch height-affecting updates

Lists with frequent post-render height changes scale poorly without strict controls.

### Real-world Example (React Native)

A comments list expands replies inline, causing scroll jumps; the fix involves rendering replies in a modal instead of inline expansion.

### Follow-up / Cross Questions

- Why does this affect Android more noticeably?
  *Short answer:* Android's view recycling and layout pass costs are generally higher, so any extra re-measure compounds more visibly into dropped frames.
- How does this interact with `getItemLayout`?
  *Short answer:* A static `getItemLayout` goes stale once heights change dynamically — you either fall back to `onLayout`-based measurement (losing the fast path) or maintain a cache that updates as real measurements arrive.

---

## Q14. How does FlatList behave under heavy concurrent state updates, and what patterns reduce contention?

### Short Answer

Concurrent state updates increase reconciliation frequency, starving the JS thread and degrading scroll responsiveness.

### Deep Explanation

During scroll:

- JS thread handles touch events, reconciliation, and layout commands
- Frequent state updates compete for execution time

High-risk patterns:

- Updating global state on scroll
- Dispatching analytics events synchronously
- Deriving list data from frequently changing selectors

Advanced mitigation:

- Use refs for transient data
- Defer non-UI work until scroll idle
- Co-locate state closer to where it’s consumed

Smooth lists minimize JS work during active scroll windows.

### Real-world Example (React Native)

An analytics-heavy app defers impression tracking until scroll end, restoring consistent 60 FPS scrolling.

### Follow-up / Cross Questions

- How would you detect JS thread starvation?
  *Short answer:* Track the gap between when a JS timer/event is scheduled and when it actually fires, or use a perf monitor exposing JS thread frame timing directly.
- What is the role of interaction scheduling here?
  *Short answer:* `InteractionManager.runAfterInteractions` (or similar) defers expensive updates until scroll/gesture interactions finish, avoiding contention with user-driven scrolling.

---

## Q15. What edge cases arise when using FlatList with real-time data updates (e.g., sockets)?

### Short Answer

Real-time inserts and updates can cause reordering, key instability, and excessive reconciliation if not carefully controlled.

### Deep Explanation

Challenges include:

- Items inserted at the top invalidating visible indices
- Frequent small updates causing render storms
- Race conditions between scroll and data updates

Best practices:

- Buffer updates and apply them in batches
- Freeze list updates during active scroll
- Use immutable IDs and stable sort order
- Avoid re-sorting the entire dataset per update

Without these safeguards, real-time feeds degrade rapidly under load.

### Real-world Example (React Native)

A live chat buffers incoming messages while the user scrolls history, applying them only when the user returns to the bottom.

### Follow-up / Cross Questions

- How do you detect “user actively scrolling”?
  *Short answer:* Track `onScrollBeginDrag`/`onScrollEndDrag` (or momentum equivalents) to know when to defer incoming updates until scrolling settles.
- Why does prepending data cost more than appending?
  *Short answer:* Prepending shifts every existing item's index/offset, forcing scroll-position recomputation to keep the viewport visually stable; appending just extends the list without touching existing positions.

---

## Q16. How does memory pressure influence FlatList behavior on low-end devices?

### Short Answer

Under memory pressure, aggressive garbage collection and view churn can amplify scroll jank and even trigger crashes.

### Deep Explanation

Low-end devices face:

- Smaller JS heap limits
- More frequent GC pauses
- Higher cost of view allocation

FlatList amplifies this when:

- Items are heavy (images, shadows, gradients)
- Window sizes are large
- Off-screen items are retained too long

Optimizations include:

- Reducing item complexity
- Tightening virtualization window
- Releasing references eagerly

Memory-aware tuning is often more impactful than pure render optimization.

### Real-world Example (React Native)

An Android Go device crashes on long scrolling sessions until item gradients are removed and window size reduced.

### Follow-up / Cross Questions

- How do you observe GC impact in React Native?
  *Short answer:* Native memory profiling tools per platform (Android Studio Profiler's GC events, Xcode Instruments Allocations) correlated with frame timing.
- Why does memory pressure manifest as scroll jank?
  *Short answer:* Low available memory triggers more frequent/aggressive GC cycles, which can pause the main/UI thread momentarily — enough to drop frames during a 60fps scroll.

---

## Q17. What are the risks of over-optimizing FlatList performance prematurely?

### Short Answer

Premature optimization increases complexity, reduces flexibility, and often introduces subtle bugs without measurable gains.

### Deep Explanation

Common risks:

- Incorrect memoization causing stale UI
- Hard-coded layout assumptions breaking future features
- Device-specific tuning that doesn’t generalize

Senior-level optimization follows:

1. Measure
2. Identify the bottleneck
3. Apply the smallest effective change
4. Re-measure

FlatList performance work should be incremental and data-driven.

### Real-world Example (React Native)

A team aggressively memoizes everything early, later struggling to add dynamic features due to brittle render logic.

### Follow-up / Cross Questions

- What signals indicate optimization is actually needed?
  *Short answer:* Measured frame drops on your real device target matrix — not a hunch.
- How do you balance performance with maintainability?
  *Short answer:* Prefer well-tested library-level solutions (e.g. FlashList) over ad hoc micro-optimizations that add code complexity for marginal gains; optimize only where profiling shows a real bottleneck.

---

## Q18. Why does FlatList scrolling degrade more severely on low-end Android devices compared to iOS?

### Short Answer

Low-end Android devices suffer from tighter memory limits, slower CPUs, more frequent GC pauses, and higher view allocation costs, all of which amplify FlatList inefficiencies.

### Deep Explanation

Key Android-specific constraints:

- Smaller JS heap limits lead to frequent garbage collection
- Slower UI thread struggles with view creation and layout
- Less efficient bitmap memory handling
- OEM customizations affecting rendering pipelines

FlatList issues that are tolerable on iOS often become critical on Android when:

- Item views are complex
- Window sizes are large
- Images are not aggressively optimized

Android performance tuning must assume constrained hardware as the baseline, not the edge case.

### Real-world Example (React Native)

A feed that scrolls smoothly on iPhone 13 stutters on Android Go devices until item shadows and gradients are removed and virtualization window is reduced.

### Follow-up / Cross Questions

- Why do GC pauses affect scroll smoothness?
  *Short answer:* A GC pause blocks the thread it runs on for milliseconds — enough to drop one or more frames mid-scroll.
- How does Android’s UI thread differ from iOS’s rendering model?
  *Short answer:* Android's View system has a historically heavier measure/layout/draw pipeline with more allocation overhead; iOS's UIKit/Core Animation pipeline is comparatively lighter and more GPU-composited by default.

---

## Q19. How does memory pressure lead to OOM crashes in FlatList-heavy screens on Android?

### Short Answer

Excessive retained views, large images, and wide virtualization windows can exhaust native or JS memory, triggering OOM crashes.

### Deep Explanation

OOM scenarios typically involve:

- Bitmaps consuming native heap memory
- Too many mounted item views retained off-screen
- Accidental memory leaks via refs or closures
- Long-lived lists with unbounded data growth

FlatList exacerbates this when:

- `windowSize` is large
- `removeClippedSubviews` is disabled
- Images are decoded at full resolution

Unlike iOS, Android often terminates the app abruptly when memory thresholds are crossed.

### Real-world Example (React Native)

A long-scrolling product list crashes after several minutes on Android until image resolutions are capped and off-screen items are aggressively clipped.

### Follow-up / Cross Questions

- How do native and JS heaps differ in Android?
  *Short answer:* The Hermes/JS heap holds JS objects under Hermes's own GC; the native/Java heap holds native module objects, bitmaps, and views under ART's GC — an OOM can happen independently in either.
- Why do images dominate memory usage in lists?
  *Short answer:* Decoded bitmap memory scales with pixel dimensions, not file size — many concurrently-held large images can exhaust native heap quickly without downsampling.

---

## Q20. What FlatList configuration changes are most effective for preventing OOM on low-end Android devices?

### Short Answer

Reducing mounted views, minimizing item complexity, and tightening virtualization parameters are the most effective defenses.

### Deep Explanation

High-impact adjustments:

- Lower `windowSize` and `initialNumToRender`
- Enable `removeClippedSubviews` selectively
- Simplify item layouts (no nested views, fewer shadows)
- Avoid retaining references to item data

Less effective changes:

- Overusing memoization
- Micro-optimizing render functions

Memory pressure is usually structural, not algorithmic.

### Real-world Example (React Native)

An app introduces a “lite mode” on Android that reduces window size and disables decorative UI, cutting memory usage nearly in half.

### Follow-up / Cross Questions

- How would you tune these values dynamically?
  *Short answer:* Same approach as tuning windowSize/batch values — key configuration off a device-capability signal.
- What risks come with overly aggressive clipping?
  *Short answer:* Visible blank/flash-in content if views unmount faster than the scroll speed can tolerate — trading memory safety for visual glitches.

---

## Q21. How does garbage collection behavior on Android impact FlatList performance under memory stress?

### Short Answer

Frequent garbage collection pauses block the JS thread, causing dropped frames and visible scroll stutter.

### Deep Explanation

Under memory pressure:

- Short-lived objects from renders accumulate quickly
- GC runs more frequently and for longer durations
- JS thread pauses delay event handling and reconciliation

FlatList-heavy screens worsen this by:

- Creating many temporary objects during render
- Mounting/unmounting views aggressively
- Handling rapid scroll events

Reducing allocation rate is often more important than reducing render count.

### Real-world Example (React Native)

A list generating derived objects inline during render causes constant GC churn; moving computations outside render stabilizes scroll performance.

### Follow-up / Cross Questions

- How can you detect GC-related jank?
  *Short answer:* Correlate native profiler GC event timestamps with dropped-frame timestamps; overlapping spikes indicate GC-caused jank.
- Why is allocation rate more important than total memory?
  *Short answer:* High churn triggers frequent GC cycles (each with a pause cost) even when total usage is within budget — rate matters as much as peak.

---

## Q22. What Android-specific pitfalls exist when using images inside FlatList items?

### Short Answer

Improper image sizing and caching can quickly exhaust native memory and trigger OOM crashes on Android.

### Deep Explanation

Android-specific risks:

- Images decoded at device resolution regardless of display size
- Native bitmap memory not managed by JS GC
- Weak default caching strategies

Critical mitigations:

- Always specify width and height
- Avoid full-resolution images in lists
- Reuse image components consistently
- Clear references when items unmount

Image misuse is the most common cause of Android OOM in FlatList screens.

### Real-world Example (React Native)

A news app crashes on Android when rendering full-size article images in a feed; resizing images server-side eliminates OOMs.

### Follow-up / Cross Questions

- Why does bitmap memory bypass JS GC?
  *Short answer:* Decoded bitmaps are allocated on the native/Android heap by the image library, entirely outside Hermes's JS heap — JS-side memory tooling has no visibility into it.
- How do recycled views interact with image caching?
  *Short answer:* A recycled view can briefly flash a stale image from its previous item if the loader doesn't cancel/update the request fast enough on reuse.

---

## Q23. How do long-lived FlatList screens behave under prolonged usage on low-end Android devices?

### Short Answer

Over time, memory fragmentation, retained references, and cumulative allocations degrade performance and can lead to crashes.

### Deep Explanation

Problems emerge during:

- Extended scrolling sessions
- Repeated navigation back to the same list
- Continuous real-time data updates

Common causes:

- Leaked refs to item data
- Global caches never cleared
- Lists that grow unbounded

Mitigation requires:

- Explicit cleanup on unmount
- Data pagination with hard limits
- Periodic memory usage validation

Long-session behavior often reveals issues missed in short testing cycles.

### Real-world Example (React Native)

A logistics app crashes after hours of usage until item-level refs are cleaned up on screen unmount.

### Follow-up / Cross Questions

- How would you test long-session memory stability?
  *Short answer:* Automated soak testing — scripted scrolling over an extended period, sampling memory at intervals, watching for a steady upward trend rather than a plateau.
- What signals indicate a slow memory leak versus normal growth?
  *Short answer:* Normal growth plateaus once the visible window's items/images stabilize; a leak shows memory climbing steadily and not returning to baseline even after scrolling back to the top or going idle.
