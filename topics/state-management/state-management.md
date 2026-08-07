# State Management

## Metadata

- Difficulty: Intermediate
- Experience Level: 3–6 years
- Last Updated: 2026-08-07
- Source: Web-researched (2026 RN interview guides) + practical knowledge. Full citations: `resources/curated-resources.md`.

---

## Q1. What's the decision framework for choosing a state management approach?

### Short Answer

Simplest tool that solves the actual problem: Context for small apps / infrequently-changing globals, Zustand for medium apps needing a lightweight global store, Redux Toolkit for large apps needing middleware and conventions, React Query for *server* state regardless of what handles client state.

### Deep Explanation

- Each rung solves what the previous strains under — it's not complexity for its own sake.
- Context's limit: every consumer re-renders on any value change, no selectors. Fine for theme/auth-user, a bottleneck for frequently-updating widely-consumed state.
- Zustand fills that gap with selector subscriptions and a minimal API — a reasonable default past Context.
- RTK earns its weight with middleware, enforced team conventions, and devtools.
- Server data ≠ client state — staleness, refetching, and caching are React Query's job, not Redux's.

### Follow-up / Cross Questions

- Symptom that Context has been outgrown?
  *Short answer:* Profiling shows many consumers re-rendering for state they don't even read whenever any part of a large context value changes.
- Why is server data in Redux/Zustand an anti-pattern today?
  *Short answer:* It needs invalidation, background refetching, staleness tracking, and request dedup — you'd hand-build exactly what React Query already provides.

---

## Q2. How does Zustand avoid Context's re-render problem?

### Short Answer

The store is a plain JS object outside React's tree; components subscribe to a *slice* via a selector (`useStore(s => s.count)`), and only re-render when that specific slice changes — not on every store update.

### Deep Explanation

- `create((set) => ({...}))` builds a closure holding state plus an update function, with a thin React binding (internally `useSyncExternalStore`).
- Selector + shallow-equality check means a component reading `state.count` doesn't re-render when `state.username` changes.
- This is the structural fix for Context's no-selector limitation.
- Gotcha: a selector returning a fresh object/array literal defeats the shallow check — select primitives, or use the shallow-compare helper.

### Follow-up / Cross Questions

- What if a selector returns a new object every time?
  *Short answer:* The default shallow check sees a new reference on every store update, causing unnecessary re-renders — select primitives or use a shallow-compare utility.
- Is the store itself reactive without the hook?
  *Short answer:* No — it's a plain object with a subscription mechanism; the hook bridges store changes to React re-renders.

---

## Q3. What does Redux Toolkit add over classic Redux?

### Short Answer

`configureStore` (sane defaults + DevTools), `createSlice` (action creators + reducers from one object, using Immer so you can write "mutating" code safely), and RTK Query (a built-in server-state layer). The "Redux = boilerplate" reputation describes pre-RTK Redux.

### Deep Explanation

- Classic Redux needed per feature: action type constants, action creators, a switch reducer, manual immutable spreading.
- `createSlice({name, initialState, reducers: {increment: (s) => { s.count += 1 }}})` collapses all of it — Immer translates the apparent mutation into a correct immutable update.
- RTK Query is a direct React Query competitor for teams already on Redux — same cache/dedup/refetch value, integrated into the same store and DevTools.
- Still more conceptual overhead than Zustand's flatter API — the choice is about needing that structure, not about boilerplate anymore.

### Follow-up / Cross Questions

- How can you write mutating code in a reducer if Redux requires immutability?
  *Short answer:* RTK wraps reducers with Immer, which tracks apparent mutations on a draft and produces a correct new immutable state behind the scenes.
- Why pick RTK Query over React Query?
  *Short answer:* A team already invested in Redux keeps server state in the same store, DevTools, and middleware pipeline instead of adding a second state model.

---

## Q4. Atomic state (Jotai/Recoil) vs. single store (Redux/Zustand)?

### Short Answer

Single-store centralizes state and uses selectors to carve out slices. Atomic models state as many small independently-subscribable atoms — the atom *is* the smallest unit, so granularity is the default rather than something you opt into.

### Deep Explanation

- `const countAtom = atom(0)`; `useAtom(countAtom)` subscribes only to that atom.
- Shines for state naturally composed of many independent pieces (form fields, scattered widget state) that would otherwise be one awkward giant object.
- Less natural for tightly-coupled state with complex interdependent transitions — that's where a centralized reducer is easier to audit and test.
- Jotai supports derived/computed atoms that recompute and notify subscribers when dependencies change. Recoil pioneered this but has lost momentum relative to Jotai.

### Follow-up / Cross Questions

- Can atoms derive from other atoms?
  *Short answer:* Yes — derived atoms recompute automatically and notify their own subscribers when dependency atoms change.
- Why is tightly-coupled state a worse fit for the atomic model?
  *Short answer:* When several pieces must change together consistently, one reducer keeps that transition auditable; scattering it across atoms risks drift or fragile cross-atom coordination.

---

## Q5. Does the choice change in React Native specifically?

### Short Answer

Same framework, but two RN-specific factors weigh heavier: persistence across app kills (no browser tab staying alive), and re-render cost on low-end hardware — which makes selector-based libraries worth reaching for sooner than on web.

### Deep Explanation

- Mobile apps get killed by the OS routinely; users expect resuming, not restarting — so persistence middleware (`redux-persist`, Zustand's `persist`) backed by AsyncStorage or MMKV is standard, not optional.
- MMKV is preferred for persistence: synchronous, mmap-backed, no async bridge round trip on rehydrate.
- Mid-range Android has far less headroom for re-render churn — Context's re-render-everything behavior that's negligible on desktop can visibly drop scroll FPS.

### Follow-up / Cross Questions

- Why MMKV over AsyncStorage for persistence middleware?
  *Short answer:* Synchronous, mmap-backed native storage — rehydrating state on launch without adding noticeable startup latency.
- An RN scenario where Context's behavior is more painful than on web?
  *Short answer:* A context consumed by every row in a long `FlatList` (e.g., a selected-items set) re-renders every visible row on any selection change, visibly dropping scroll FPS on constrained hardware.

---

## Q6. Where should server state, client state, and navigation state each live?

### Short Answer

Server state → React Query / RTK Query. Client/UI state → Context, Zustand, or Redux depending on scale. Navigation state → React Navigation owns it; don't duplicate it into your store.

### Deep Explanation

- The classic mistake is one global store holding all three — you end up hand-writing cache invalidation for server data and fighting React Navigation for route truth.
- Navigation state duplicated into Redux drifts from the navigator's actual state and creates two sources of truth for "what screen am I on."
- Form state is a fourth category — usually best kept local (`useState`/`react-hook-form`) rather than global, since it's transient and scoped to one screen.

### Follow-up / Cross Questions

- Why not mirror the current route into your global store?
  *Short answer:* React Navigation already owns that state — mirroring creates two sources of truth that drift, especially with deep links and back-gestures.
- Where does form state belong?
  *Short answer:* Local to the screen (`useState` or `react-hook-form`) — it's transient and scoped, so globalizing it adds coupling with no benefit.

---

## Q7. How do you avoid unnecessary re-renders from state updates in a list-heavy screen?

### Short Answer

Subscribe as narrowly as possible (selectors, not whole-store reads), memoize row components, keep callbacks stable with `useCallback`, and push state that only one row cares about *into* that row rather than the parent.

### Deep Explanation

- Reading the entire store in a parent means every store change re-renders the whole list.
- A row reading its own slice directly (rather than receiving it as a prop from a parent that re-renders) localizes the update to just that row.
- Combine with `React.memo` on the row and a stable `renderItem`/`keyExtractor` — see `topics/performance/flatlist-performance.md` for the full list-specific treatment.
- Measure before optimizing — profile which components actually re-render rather than memoizing everything preemptively.

### Follow-up / Cross Questions

- Why can moving a subscription *down* into a row improve performance?
  *Short answer:* The update re-renders only that row instead of the parent and its entire rendered list.
- What's the risk of memoizing everything preemptively?
  *Short answer:* Comparison and cache overhead across many components with no measured benefit — profile first to find the components that actually re-render hot.
