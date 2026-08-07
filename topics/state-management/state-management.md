# State Management

> **Scope:** Context vs Zustand vs Redux Toolkit vs MobX/Jotai/Recoil, React Query for server state, and — the actual point of this topic in an interview — how to reason about *which* to reach for instead of reciting API differences.
>
> **Sourcing note:** Grounded in live web research this session — [Vincent Asscher's 2026 RN interview questions guide](https://dev.to/asscher/56-react-native-interview-questions-junior-to-senior-2026-234e) directly addresses "how do you manage global state" as a mid-level interview staple with a clear complexity-ladder framing; explanations below are written fresh for this repo and build on `topics/react/react-core-concepts.md` Q16 (Context vs state libraries), which covers the underlying Context re-render mechanics this file assumes.

---

## 1. What's the actual decision framework for choosing a state management approach, rather than a fixed opinion on "the best one"?

**Short Answer:** Pick the simplest tool that solves your actual problem, and let the problem's shape — not team habit or resume-building — drive the choice: React Context for small apps or infrequently-changing global values, Zustand for medium apps needing a lightweight global store with good performance, Redux Toolkit for large apps needing middleware/team conventions/time-travel debugging, and React Query/TanStack Query specifically for *server* state regardless of what you use for client state.

**Deep Explanation:**
This ladder isn't arbitrary complexity for complexity's sake — each rung solves a problem the previous one starts to strain under. Context's core limitation (every consumer re-renders on any value change, no selector mechanism — see `topics/react/react-core-concepts.md` Q16) is completely fine for a theme or auth-user value that rarely changes and has few consumers, and becomes a real bottleneck for frequently-updating, widely-consumed state. Zustand solves exactly that gap with selector-based subscriptions and a minimal API, without Redux's boilerplate or conceptual overhead — a reasonable default for most apps that have outgrown Context but don't need Redux's full feature set. Redux Toolkit earns its complexity once a team specifically needs middleware (logging, analytics side effects, saga-style async orchestration), enforced conventions across a large team, or time-travel debugging for genuinely complex state interactions.

The point worth making explicitly in an interview: server data (API responses) and client state (UI toggles, form values, navigation state) are fundamentally different problems with different correct tools. Server state has staleness, needs refetching, benefits from caching and deduplication — that's React Query/TanStack Query's job specifically, not Redux's or Zustand's, even though early-era Redux apps often (wrongly, in hindsight) tried to force server data through the same store as client state.

**Follow-up/Cross Questions:**
- What's a concrete symptom that a Context-based global state has outgrown Context and needs a real state library?
  *Short answer:* Measurable, visible re-render churn across many unrelated consumers whenever any part of a large shared context value changes — profiling shows components re-rendering for state they don't even read, which selector-based subscriptions in Zustand/Redux would eliminate.
- Why is putting server data into Redux/Zustand generally considered an anti-pattern today?
  *Short answer:* Server data needs cache invalidation, background refetching, staleness tracking, and deduplication of concurrent requests — behavior a generic client-state store doesn't provide out of the box, requiring you to hand-build exactly what a dedicated server-state library like React Query already solves.

---

## 2. Walk through what actually happens with Zustand under the hood — why does it avoid the re-render problem Context has?

**Short Answer:** Zustand stores are plain JS objects outside React's render tree, updated via a `set` function; components subscribe to a *slice* of that store via a selector function (`useStore(state => state.count)`), and Zustand only re-renders a given component when the specific slice it selected actually changes — not on every store update the way a Context consumer re-renders on every provider value change.

**Deep Explanation:**
`const useStore = create((set) => ({ count: 0, increment: () => set((s) => ({ count: s.count + 1 })) }))` creates a store completely outside React's component tree — it's just a JS closure holding state and an update function, with a thin React-binding hook (`useStore`) layered on top. When a component calls `useStore((state) => state.count)`, Zustand subscribes that component specifically to changes in the *result* of that selector, using a shallow-equality check by default — if `count` doesn't change, that component doesn't re-render, even if other unrelated fields in the same store update.

This is the structural fix for Context's "every consumer re-renders on any change" limitation (`topics/react/react-core-concepts.md` Q16): Context has no concept of "subscribe to a slice," so every value change re-renders every consumer regardless of relevance, whereas Zustand's selector-subscription model means a component reading `state.count` genuinely doesn't care about, and doesn't re-render for, a change to `state.username` in the same store.

**Follow-up/Cross Questions:**
- What happens if a component's selector returns a new object/array literal every time instead of a primitive?
  *Short answer:* Zustand's default shallow-equality check sees a new reference on every store update (even if the underlying values are identical), causing unnecessary re-renders — the fix is either selecting primitives directly, using a shallow-compare utility Zustand provides, or memoizing the derived object.
- Is Zustand's store itself reactive the way React state is, or does it need the hook binding to trigger renders?
  *Short answer:* The store itself is just a plain mutable object with a subscription mechanism — it has no inherent connection to React's rendering; the `useStore` hook is what bridges store changes to component re-renders via `useSyncExternalStore` internally.

---

## 3. What does Redux Toolkit actually add on top of "plain Redux," and is the boilerplate reputation still deserved in 2026?

**Short Answer:** Redux Toolkit (RTK) is the current official, opinionated way to write Redux — it bundles `configureStore` (sensible defaults, DevTools wired in), `createSlice` (generates action creators and reducers together from one object, using Immer internally so you can write "mutating" reducer code that's actually producing immutable updates safely), and RTK Query (a built-in data-fetching/caching layer comparable to React Query). The old "Redux = massive boilerplate" reputation largely describes pre-RTK, hand-written action-type-constant-plus-switch-statement Redux, which RTK was specifically built to eliminate.

**Deep Explanation:**
Classic Redux required, per feature: string action type constants, action creator functions, a switch-statement reducer handling each type, and manual immutable update spreading (`{ ...state, count: state.count + 1 }`, worse for nested state). `createSlice({ name: 'counter', initialState, reducers: { increment: (state) => { state.count += 1 } } })` collapses all of that into one declaration — the reducer function can write `state.count += 1` directly (looks like mutation) because RTK uses Immer under the hood to translate that into a correct, safe immutable update, and both the action creator (`increment()`) and the reducer are generated from the same slice definition, eliminating the classic action-type/reducer-case duplication.

RTK Query specifically is worth knowing as a direct competitor to React Query for teams already committed to Redux — it provides the same caching/deduplication/background-refetching value for server state, generated from an API slice definition, integrated into the same Redux store and DevTools rather than living as a separate cache. The realistic 2026 framing for an interview: Redux's *reputation* for boilerplate is outdated for anyone actually using RTK (the now years-old official recommendation), but RTK still carries more conceptual overhead (actions, reducers, the store, middleware concepts) than Zustand's much flatter API — the choice between them is genuinely about whether a team needs RTK's structure/middleware/DevTools ecosystem, not about boilerplate anymore.

**Follow-up/Cross Questions:**
- How does `createSlice` let you write "mutating" code in a reducer when Redux fundamentally requires immutable state updates?
  *Short answer:* RTK wraps reducer logic with Immer, which lets you write code that looks like direct mutation of a draft state object; Immer tracks those apparent mutations and produces a correctly new, immutable state object behind the scenes, without you having to manually spread/copy.
- What's a reason a team might choose RTK Query over React Query despite both solving the same server-state problem?
  *Short answer:* A team already fully invested in Redux for client state benefits from RTK Query's server-state cache living in the same store, using the same DevTools and middleware pipeline, rather than introducing a second, separate state-management mental model alongside Redux.

---

## 4. What's the difference between the "atomic" state model (Jotai/Recoil) and the "single store" model (Redux/Zustand)?

**Short Answer:** Redux/Zustand centralize state in one (or a few) larger store objects that components select slices from. Jotai/Recoil model state as many small, independent "atoms," each an individually subscribable unit — a component using one atom only re-renders when that specific atom changes, with no need for manual selector functions to carve out a slice of a larger object, because the atom *is* already the smallest unit.

**Deep Explanation:**
`const countAtom = atom(0)` in Jotai defines a standalone piece of state; `const [count, setCount] = useAtom(countAtom)` in a component subscribes only to that atom. Compare this to Zustand, where you'd typically have one larger store object and use a selector (`useStore(s => s.count)`) to avoid subscribing to the whole thing — Jotai's model makes that granularity the default unit of state rather than something you opt into via selectors.

This atomic model shines for state that's naturally composed of many independent, loosely-related pieces — form fields, widget-level UI state scattered across a large app — where a single centralized store would either become one giant object with awkward selector logic everywhere, or require manually splitting into many separate stores. It's a less natural fit for state with complex, tightly-coupled update logic that benefits from being reasoned about as one cohesive unit (the kind of case `useReducer`/Redux's centralized-reducer model handles well, per `topics/react/react-core-concepts.md` Q7). Recoil pioneered this pattern for React specifically but has seen its active development and community momentum decline relative to Jotai in recent years, worth knowing if asked to recommend one over the other today.

**Follow-up/Cross Questions:**
- Can atoms in Jotai depend on or derive from other atoms?
  *Short answer:* Yes — Jotai supports derived/computed atoms (an atom whose value is computed from one or more other atoms), which automatically recompute and notify their own subscribers when their dependency atoms change, similar in spirit to a selector or computed property.
- Why might tightly-coupled state with complex interdependent transitions be a worse fit for the atomic model than for `useReducer`/Redux?
  *Short answer:* When several pieces of state must always change together consistently in response to one event, centralizing that transition logic in one reducer function keeps it auditable and testable as a single unit, whereas scattering the same logic across many independently-updating atoms risks the pieces drifting out of sync or requiring fragile cross-atom coordination.

---

## 5. In a React Native app specifically (vs a web React app), does the "right" state management choice change at all?

**Short Answer:** The core decision framework (Q1) is the same, but two RN-specific factors matter more than they typically would on web: state persistence across app kills/restarts (most state libraries need an explicit persistence layer wired to AsyncStorage/MMKV, since there's no equivalent of a browser tab staying alive), and re-render cost on lower-end mobile hardware, which makes selector-based subscription models (Zustand, Jotai, RTK with reselect) a more consistently worthwhile investment than they might be on a powerful desktop browser.

**Deep Explanation:**
On web, a page reload is a common, expected reset point users tolerate; on mobile, an app being killed by the OS (backgrounded and reclaimed for memory, or force-closed) and relaunched needs to feel like resuming, not starting over, for most non-trivial apps — this makes persistence middleware (`redux-persist`, Zustand's `persist` middleware, both typically backed by AsyncStorage or the faster MMKV) a much more standard, expected part of the state management setup in RN than it usually is in a web SPA, where session-only state is often perfectly acceptable.

The performance angle: mobile devices, especially mid-range Android hardware, have meaningfully less headroom than a desktop browser for re-render churn — the same Context-re-renders-everything problem (`topics/react/react-core-concepts.md` Q16) that's a minor concern on a fast desktop can produce visibly janky scrolling or input lag on a budget Android phone. This tilts the practical calculus in RN toward reaching for selector-based state management sooner than a web team building the equivalent feature might, particularly for state that touches frequently-re-rendering surfaces like list items or animated screens.

**Follow-up/Cross Questions:**
- Why is MMKV often preferred over AsyncStorage specifically for state persistence middleware in RN?
  *Short answer:* MMKV is a synchronous, native key-value store built for speed (backed by mmap'd memory rather than AsyncStorage's asynchronous bridge-crossing reads/writes), which matters for persistence middleware that needs to rehydrate state quickly on app launch without adding noticeable startup latency.
- What's a concrete RN scenario where Context's re-render-everything behavior would be more noticeable than the equivalent on a web app?
  *Short answer:* A Context value consumed by many rows in a long `FlatList` (e.g., a "selected items" set consumed by every row to determine its checkbox state) re-renders every visible row on any selection change — on constrained mobile hardware this can visibly drop scroll frame rate in a way the same pattern might not on a powerful desktop browser rendering a much shorter visible list.
