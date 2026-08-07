# React Core Concepts

> **Scope:** React theory and fundamentals — the questions that get asked before an interviewer moves on to RN-specific territory. Format: Short Answer → Deep Explanation → Follow-up/Cross Questions (with inline short answers).
>
> **Sourcing note:** Written from first principles / React docs knowledge, not fact-checked against a live source this session. Verify anything load-bearing (exact React version behavior, Suspense/concurrent feature details) against the current React docs before relying on it in an interview.

---

## 1. What is the Virtual DOM, and why does React use one?

**Short Answer:** The Virtual DOM is a lightweight in-memory JS object tree that mirrors the real DOM. React renders to this tree first, diffs it against the previous tree (reconciliation), and only applies the minimal set of real DOM mutations needed — because real DOM writes are expensive (layout/paint), and batching+diffing is cheaper than naive re-rendering.

**Deep Explanation:**
Every time state/props change, React doesn't touch the real DOM directly. It calls your component functions again, produces a new tree of React elements (plain JS objects: `{type, props, key}`), and runs a diffing algorithm (reconciliation) against the previous tree. The diff produces a minimal patch — "update this text node," "add this attribute" — which is then applied to the real DOM in one batched pass.

The actual perf win isn't "Virtual DOM is faster than real DOM" in the abstract — direct, hand-optimized real DOM updates can beat React. The win is that React gives you a declarative programming model (describe the UI as a function of state) while still being fast *enough* by default, because the diffing + batching avoids the worst case of "re-render everything on every state change." React's Fiber architecture (since v16) also made this reconciliation process interruptible — React can pause, abort, or prioritize work, which the old stack reconciler couldn't do.

**Follow-up/Cross Questions:**
- Is Virtual DOM diffing always faster than direct DOM manipulation?
  *Short answer:* No — hand-tuned direct DOM code can outperform it. The value is developer ergonomics plus "fast enough by default without manual optimization."
- What changed with Fiber vs the old stack reconciler?
  *Short answer:* Fiber restructured reconciliation into interruptible units of work, enabling prioritization, pausing, and concurrent features (transitions, Suspense) that the old synchronous stack reconciler couldn't support.

---

## 2. What is JSX, and how does it become actual DOM elements?

**Short Answer:** JSX is syntactic sugar for `React.createElement(type, props, ...children)` calls, compiled by Babel (or the new JSX transform) at build time. It produces plain JS objects (React elements), not DOM nodes — React later renders those elements into real DOM nodes via `ReactDOM.createRoot(...).render(...)`.

**Deep Explanation:**
`<div className="a">{text}</div>` compiles to `React.createElement('div', {className: 'a'}, text)` (classic transform) or, with the automatic JSX runtime (React 17+), to `_jsx('div', {className: 'a', children: text})` imported automatically from `react/jsx-runtime` — you no longer need `import React from 'react'` just to use JSX. Either way, the output is a React element: a plain object describing what should be on screen, not the screen itself. React's renderer (`react-dom` for web, the Fabric renderer for RN) walks this element tree and produces the actual host-platform nodes.

This separation is what lets the same React element-creation model target different renderers — DOM, native views, canvas, terminal (ink), test renderers — without changing component code.

**Follow-up/Cross Questions:**
- Why don't you need `import React` anymore in new projects?
  *Short answer:* The automatic JSX runtime (React 17+) has the compiler import `jsx`/`jsxs` from `react/jsx-runtime` directly, instead of desugaring to `React.createElement`, so the `React` identifier itself is no longer required in scope.
- What's a React element vs a React component?
  *Short answer:* An element is a plain object description of a piece of UI (`{type, props}`); a component is a function or class that returns elements. Elements are cheap and immutable; components are the reusable blueprint.

---

## 3. Explain state vs props — and why props are described as "read-only."

**Short Answer:** Props are inputs passed down from a parent, owned by the parent, immutable from the child's perspective. State is local, owned and mutated by the component itself via `useState`/`setState`, and triggers a re-render when it changes. Mutating props directly breaks React's unidirectional data flow and won't even work reliably since the parent's copy is unaffected.

**Deep Explanation:**
Props flow one direction: parent → child. A child that wants to "change" a prop actually needs to call a callback prop the parent gave it (e.g., `onChange`), so the parent updates its own state and re-renders with a new prop value down to the child. This is why "lifting state up" is a core pattern — if two siblings need to share data, the state has to live in their common ancestor and flow down as props.

State, by contrast, is private and encapsulated per component instance (or per hook call in function components). Two `<Counter />` instances have completely independent state even with identical props. `setState`/`useState`'s setter schedules a re-render (batched) rather than mutating in place — this is why you never do `this.state.x = 5` directly, and why the functional updater form (`setCount(c => c + 1)`) matters when new state depends on old state and multiple updates might be batched together.

**Follow-up/Cross Questions:**
- Why does `setCount(count + 1)` called twice in the same handler only increment once?
  *Short answer:* Both calls close over the same stale `count` from that render; React batches them into one update using the last value written. Use the functional form `setCount(c => c + 1)` twice to get two increments.
- What does "lifting state up" solve?
  *Short answer:* It gives sibling components a single source of truth by moving shared state to their nearest common ancestor, which then passes data down and change-handlers down to keep everyone in sync.

---

## 4. Map React class lifecycle methods to their `useEffect` equivalents.

**Short Answer:** `componentDidMount` ≈ `useEffect(fn, [])`. `componentDidUpdate` ≈ `useEffect(fn, [deps])` (runs on mount too, unlike the class version). `componentWillUnmount` ≈ the cleanup function returned from `useEffect`. There's no exact `getDerivedStateFromProps`/`shouldComponentUpdate` hook equivalent — those map to render-time logic and `React.memo`/`useMemo` respectively.

**Deep Explanation:**
The mapping isn't 1:1 because hooks unify "mount," "update," and "unmount" into a single effect model organized around *dependencies*, not lifecycle phases. `useEffect(() => { ...; return () => {...} }, [dep])` runs the setup function after every render where `dep` changed (including the first render — there's no "skip mount" by default, unlike `componentDidUpdate`), and runs the returned cleanup before the *next* effect run and on unmount.

Common gotcha: `componentDidUpdate` does NOT run on mount, but `useEffect` with deps DOES run on mount. If you need "only on update, not on mount" behavior you need a `useRef` flag to skip the first run manually — there's no built-in hook for that because the React team considers it usually an anti-pattern (better to restructure the effect to be idempotent regardless of mount/update).

`shouldComponentUpdate` (skip a re-render) maps to wrapping the component in `React.memo`. `getDerivedStateFromProps` (recompute state from new props before render) usually maps to just computing the derived value directly during render rather than storing it in state at all.

**Follow-up/Cross Questions:**
- How do you replicate "run only on update, not on mount" with hooks?
  *Short answer:* Track a `useRef(true)` "isFirstRender" flag, check and flip it inside the effect, and skip the body when it's still true on the first run.
- Why did the React team design `useEffect` to run after every render by default instead of mimicking `componentDidUpdate`?
  *Short answer:* To force effects to be written idempotently (safe to run redundantly) based on current dependency values rather than relying on "did this specific lifecycle phase fire," which reduces a whole class of stale-closure and out-of-sync bugs.

---

## 5. What problem does `useMemo` solve, and when does it *not* help?

**Short Answer:** `useMemo` memoizes the *result* of an expensive computation across re-renders, recomputing only when a dependency changes. It doesn't help — and can hurt slightly (memory + comparison overhead) — for cheap computations, since the memoization bookkeeping can cost more than just recomputing.

**Deep Explanation:**
`const sorted = useMemo(() => expensiveSort(list), [list])` avoids re-running `expensiveSort` on every render unless `list` itself changed by reference. This matters most for O(n log n)+ computations on large data, or for producing a stable object/array reference that's passed as a prop to a `React.memo`-wrapped child (otherwise a new array reference every render defeats the child's memoization even if the *contents* are the same).

It's commonly overused. Wrapping trivial arithmetic in `useMemo` adds a dependency-array comparison and cache-slot overhead for no benefit — React's own docs now (React 19+ compiler era) point toward letting the compiler auto-memoize rather than hand-placing `useMemo` everywhere. Also, `useMemo` is not a guarantee — React may discard the memoized value (e.g., under memory pressure in future concurrent features), so it must never be relied on for *correctness* (like triggering a side effect), only for performance.

**Follow-up/Cross Questions:**
- Why would you `useMemo` an array/object even if the computation itself is cheap?
  *Short answer:* To keep a stable reference across renders — a fresh `{}` or `[]` literal every render creates a new reference each time, which breaks referential-equality checks in `React.memo`, other `useMemo`/`useCallback` deps, or `useEffect` deps down the tree.
- What's the risk of relying on `useMemo` for correctness rather than performance?
  *Short answer:* React doesn't guarantee the memoized value persists — it may be discarded and recomputed by the engine, so any logic that assumes the memoized value's identity is stable (like a side effect) can silently break.

---

## 6. What's the difference between `useMemo` and `useCallback`?

**Short Answer:** `useCallback(fn, deps)` is `useMemo(() => fn, deps)` — it's `useMemo` specialized for memoizing a *function reference* itself (typically to pass as a stable callback prop), rather than memoizing a computed value.

**Deep Explanation:**
Without `useCallback`, every render creates a brand-new function instance for `handleClick`, even if its logic hasn't changed. That's usually fine — but if `handleClick` is passed as a prop to a `React.memo`-wrapped child, the new reference every render defeats the memoization and causes the child to re-render anyway. `useCallback(handleClick, [dep1, dep2])` keeps the same function reference across renders as long as the dependencies haven't changed, letting the child's memo check actually short-circuit.

The classic mistake: using `useCallback` on every handler "for performance" even when the component isn't passed to a memoized child and doesn't feed a `useEffect` dependency array — at that point it's pure overhead with no upside.

**Follow-up/Cross Questions:**
- When is `useCallback` actively harmful rather than just useless?
  *Short answer:* When it's applied indiscriminately across a large component tree, the dependency-array bookkeeping and cache-slot allocations can add measurable overhead without any child ever benefiting from the stable reference.
- If a `useCallback`'d function is passed to a plain (non-memoized) child component, does it help?
  *Short answer:* No — a plain child re-renders whenever its parent re-renders regardless of prop reference stability, so the memoization has no effect there.

---

## 7. Explain `useReducer` and when you'd reach for it over `useState`.

**Short Answer:** `useReducer(reducer, initialState)` manages state via a pure `(state, action) => newState` function, dispatched with `dispatch(action)`. Reach for it when state updates involve multiple sub-values that change together, or when the "next state" logic is complex enough that scattering it across several `setX` calls becomes hard to reason about or test.

**Deep Explanation:**
`useReducer` is essentially a local, component-scoped Redux. It centralizes all state-transition logic into one pure function you can unit test in isolation (call `reducer(state, action)`, assert on the output — no rendering needed). This is valuable when several state fields are interdependent (e.g., a form's `values`, `errors`, `touched`, `isSubmitting` all changing together in response to one action like `SUBMIT_START`), because with `useState` you'd need multiple `setX` calls in the right order inside every handler, duplicated across handlers, and error-prone to keep in sync.

It also decouples "what happened" (the dispatched action, a serializable description) from "how state changes" (the reducer), which makes state transitions traceable/loggable — genuinely useful for debugging complex UI state machines (multi-step wizards, undo/redo, optimistic updates with rollback).

**Follow-up/Cross Questions:**
- Is `useReducer` always the better choice for anything beyond a boolean toggle?
  *Short answer:* No — for a handful of independent primitives, several `useState` calls are simpler and more readable; `useReducer` earns its complexity only once state transitions are interdependent or numerous.
- How would you test reducer logic in isolation?
  *Short answer:* Call the reducer function directly with a given state and action object and assert on the returned state — no React rendering or hooks testing library needed, since it's a pure function.

---

## 8. Why does React require a stable `key` prop on list items, and what breaks if you use array index as the key?

**Short Answer:** `key` lets React's reconciler match elements across renders by *identity* rather than position, so it can correctly reorder, insert, remove, and preserve per-item state. Using array index as key breaks this when the list reorders/filters/inserts, because the index-to-item mapping shifts — React then matches the wrong old element to the wrong new data, causing stale state or wrong DOM mutations (e.g., a text input's typed value ending up on the wrong row after a delete).

**Deep Explanation:**
Without stable keys, React's list diffing falls back to positional comparison — "item at index 2 before" vs "item at index 2 now" — and assumes they're the same logical element if the type matches, patching props/children in place rather than remounting. If you delete item 0 from `[A, B, C]`, index-based keys mean what was "index 1 (B)" is now "index 0," so React thinks item 0 changed content rather than realizing item 0 was removed entirely. Any local state living in that row's component (an uncontrolled input's value, a `useState` toggle, scroll position, CSS transition state) stays attached to the *position*, not the *data*, and now displays against the wrong record.

Using a stable, unique identifier from the data itself (a DB id, a UUID) as key fixes this because React can now say "this exact key existed before, at a different position — move it" rather than "recreate/repatch what's now here." Index-as-key is *fine* only when the list is static (never reordered, filtered, or has items inserted/removed in the middle) — which is rarer than people assume.

**Follow-up/Cross Questions:**
- Why does using index as key sometimes appear to "work" fine in practice?
  *Short answer:* It works fine as long as the list is append-only at the end, never reordered, and never has items removed from the middle — in those specific cases the index-to-item mapping never actually shifts.
- What's the performance cost of *not* using keys at all (React's default warning case)?
  *Short answer:* React falls back to treating the whole list as unkeyed and re-renders/re-diffs less efficiently, and you lose React's dev-mode warning safety net for silently broken list state.

---

## 9. What is `React.memo`, and how is it different from `PureComponent`?

**Short Answer:** `React.memo(Component)` is a higher-order component that skips re-rendering a *function* component if its props are shallow-equal to the previous render's props. `PureComponent` is the same shallow-equality-based skip, but for *class* components (comparing both props and state). Both only do a shallow comparison by default — nested object/array mutations without a new reference won't be detected.

**Deep Explanation:**
`React.memo` wraps a function component and, before re-rendering it, shallow-compares the new props object's keys against the old one. If all are `===` equal, React reuses the previous render output and skips calling the component function again. You can pass a custom comparator as the second argument for deep or custom equality, though this is rare and can itself become a performance trap if the comparator is expensive.

`PureComponent` does the equivalent for classes by implementing `shouldComponentUpdate` with a shallow prop+state comparison automatically, so you don't have to hand-write it like you would extending plain `Component`.

Both are opt-in and only pay off when: (a) the component is expensive enough to render that skipping it matters, and (b) it re-renders often with props that are actually frequently unchanged. Wrapping cheap components in `memo` everywhere adds comparison overhead without meaningful savings — same tradeoff as `useMemo`/`useCallback` overuse.

**Follow-up/Cross Questions:**
- Why can `React.memo` fail to prevent a re-render even when "nothing changed" from the user's perspective?
  *Short answer:* Because it's a reference-equality shallow comparison — a new object/array/function literal created fresh every parent render (an inline `{}` or arrow function prop) is never `===` to the previous one, even with identical contents, so memo always sees it as "changed."
- Does wrapping a component in `React.memo` prevent its children from re-rendering too?
  *Short answer:* Yes, if the memoized component itself doesn't re-render, React doesn't re-render its subtree either — which is exactly the propagation-stopping effect that makes memo useful for expensive trees.

---

## 10. Controlled vs uncontrolled components — what's the tradeoff?

**Short Answer:** A controlled input's value lives in React state and is set via `value`+`onChange`, making React the single source of truth (every keystroke re-renders). An uncontrolled input keeps its value in the DOM itself, read via a `ref` when needed (e.g., on submit), which avoids per-keystroke re-renders but gives up React's ability to validate/transform/react to every change in real time.

**Deep Explanation:**
Controlled inputs are the default recommendation because they keep the UI's displayed state and the "truth" perfectly in sync — useful for live validation, conditionally disabling a submit button, formatting-as-you-type, or syncing one field's value to another. The cost is a re-render on every keystroke, which is usually irrelevant but can matter in a large form with many expensive sibling components re-rendering alongside the input unless they're memoized.

Uncontrolled inputs (`<input ref={inputRef} defaultValue="..." />`) skip that per-keystroke re-render entirely — the browser's native input handling manages the value, and you only reach in via `inputRef.current.value` when you actually need it (form submission). This is a reasonable choice for simple forms, file inputs (which are *always* uncontrolled since browsers won't let JS set a file input's value programmatically for security reasons), or performance-sensitive high-frequency inputs. The tradeoff is you lose live reactivity — no instant validation feedback, no synced "mirror" fields — without extra plumbing (e.g., a debounced `onChange` that reads the ref).

**Follow-up/Cross Questions:**
- Why are file inputs always uncontrolled?
  *Short answer:* Browsers block scripts from setting a file input's value programmatically as a security measure (to prevent a page from tricking the browser into "uploading" an arbitrary local file), so React can't fully control it either.
- How would you get live validation feedback on an uncontrolled input without controlling it fully?
  *Short answer:* Attach a debounced `onChange`/`onBlur` handler that reads `ref.current.value` and runs validation, updating only a separate `error` state — the input's own value stays DOM-managed, only the derived validation message is React state.

---

## 11. What are refs, and what is `forwardRef` for?

**Short Answer:** A ref (`useRef`/`createRef`) is an escape hatch to imperatively access a DOM node or persist a mutable value across renders without triggering a re-render when it changes. `forwardRef` lets a function component accept a `ref` passed from its parent and forward it to an inner DOM node or imperative handle, since function components don't receive `ref` as a normal prop by default.

**Deep Explanation:**
`useRef(initialValue)` returns a stable `{ current: initialValue }` object that persists identically across the component's entire lifetime — updating `.current` does NOT trigger a re-render, unlike state. This makes it useful for: holding a DOM node reference (`<div ref={myRef} />`), storing a mutable value you need between renders but that shouldn't drive UI (a timer ID, a previous-value cache, an "is mounted" flag), or avoiding stale closures in some effect patterns.

Because React intentionally treats `ref` as a special, non-forwarded prop (to avoid every component needing ref-handling boilerplate by default), a custom function component that wants to expose "give me the underlying `<input>` DOM node" to its parent must explicitly opt in via `forwardRef((props, ref) => <input ref={ref} {...props} />)`. Combined with `useImperativeHandle`, a component can expose a curated imperative API (e.g., `{ focus(), clear() }`) instead of the raw DOM node, keeping the internal implementation swappable.

**Follow-up/Cross Questions:**
- Why doesn't updating a ref's `.current` value cause a re-render?
  *Short answer:* Refs are explicitly designed as a mutable escape hatch outside React's state/render cycle — React never reads `.current` to decide whether to re-render, so it can't know or care that it changed.
- What does `useImperativeHandle` add on top of `forwardRef`?
  *Short answer:* It lets the child define exactly which methods/values are exposed on the forwarded ref (a curated imperative API) instead of exposing the raw DOM node or internal instance directly.

---

## 12. What are error boundaries, and why can't they be written as function components (pre-React 19 idioms)?

**Short Answer:** Error boundaries are components that catch JS errors thrown during rendering in their child tree, log them, and render a fallback UI instead of crashing the whole app. They must implement the class lifecycle methods `static getDerivedStateFromError` and/or `componentDidCatch` — there's no hook equivalent, so they're one of the few remaining legitimate uses of class components.

**Deep Explanation:**
By default, an uncaught error thrown during render anywhere in the tree unmounts the *entire* React tree, to avoid leaving a corrupted, partially-rendered UI on screen. Error boundaries scope that blast radius: wrap a risky subtree (say, a third-party widget or a route) in `<ErrorBoundary>`, and if it throws, only that subtree is replaced with a fallback, the rest of the app keeps working. `getDerivedStateFromError(error)` returns new state to trigger the fallback render; `componentDidCatch(error, info)` is for side effects like logging to an error-tracking service.

Error boundaries do NOT catch errors in event handlers (those are regular try/catch territory), async code, SSR, or errors thrown in the boundary itself. There's still no direct hooks-based way to implement one because the underlying mechanism relies on class-only lifecycle hooks into React's error-handling — libraries like `react-error-boundary` wrap this in a reusable component so you don't hand-write the class yourself.

**Follow-up/Cross Questions:**
- Why don't error boundaries catch errors inside `onClick` handlers?
  *Short answer:* Event handlers run outside React's render phase, so a thrown error there doesn't go through React's rendering error-catching path — it's an ordinary uncaught JS exception, handled with a normal try/catch.
- What's the practical fallout of one uncaught render error with zero error boundaries in the app?
  *Short answer:* React unmounts the entire component tree to avoid displaying a corrupted UI, so the user sees a blank screen instead of just the broken widget.

---

## 13. What problem do Higher-Order Components (HOCs) solve, and what's their main drawback vs hooks?

**Short Answer:** An HOC is a function that takes a component and returns a new component with added behavior/props (`withAuth(Component)`), used to share cross-cutting logic (auth checks, data fetching, logging) across unrelated components. Their main drawback is "wrapper hell" — deeply nested HOC compositions make the component tree hard to read in devtools and can create prop-naming collisions; hooks solve the same cross-cutting-logic-sharing problem without adding extra tree depth or component wrapping.

**Deep Explanation:**
`withLogging(MyComponent)` returns a new component that renders `<MyComponent {...props} />` after/around some side effect, without `MyComponent` needing to know about the logging at all. This was the primary code-reuse pattern before hooks — before hooks, you literally couldn't share stateful logic between components without either inheritance (discouraged) or wrapping components (HOCs) or render-props patterns.

Custom hooks (`useAuth()`, `useLogging()`) largely replaced this need because they let you extract and reuse stateful logic *without* adding a component to the tree, avoiding "wrapper hell" (five levels of `withA(withB(withC(Component)))` obscuring the actual component in React DevTools) and avoiding prop-name collisions between multiple HOCs injecting similarly-named props. HOCs aren't dead — some library APIs and certain non-hook-expressible patterns (like wrapping components you don't control, or class-component-only codebases) still use them — but for new code, a custom hook is almost always the more idiomatic choice.

**Follow-up/Cross Questions:**
- Give an example of something an HOC can do that a custom hook structurally cannot.
  *Short answer:* An HOC can intercept and modify the *rendered output* itself (e.g., conditionally render nothing, or wrap output in a different DOM structure) — a hook can only supply data/behavior to a component, it can't change what the component renders on the caller's behalf.
- What is "wrapper hell" concretely, in React DevTools terms?
  *Short answer:* Nesting many HOCs produces a deeply nested component tree in DevTools (`WithAuth(WithLogging(WithTheme(MyComponent)))`), making it harder to find and inspect the actual component and its real props among the injected wrapper layers.

---

## 14. What is `Suspense`, and how does `React.lazy` use it for code splitting?

**Short Answer:** `Suspense` lets a component "wait" for something (a lazily-loaded component's code chunk, or async data with newer APIs) and shows a fallback UI in the meantime. `React.lazy(() => import('./Component'))` wraps a dynamic `import()` so the component's code is fetched only when it's first rendered, and `Suspense` provides the loading fallback while that fetch is in flight.

**Deep Explanation:**
`React.lazy` returns a special component that, when React tries to render it, checks whether the underlying dynamic `import()` promise has resolved. If not, it "suspends" — throws the promise internally — which the nearest ancestor `<Suspense fallback={<Spinner />}>` catches and renders the fallback instead, then re-renders the real component once the import resolves. This is the mechanism behind route-based code splitting: each route's component bundle is only downloaded when the user actually navigates there, shrinking the initial bundle.

Modern React (Suspense for data fetching, used by frameworks like Next.js/Relay) extends the same mechanism to async data, not just code — a component can "suspend" while fetching data, and a shared `Suspense` boundary shows one fallback for multiple simultaneously-loading children instead of each one needing its own spinner/loading-state logic. This is still evolving territory (data-fetching Suspense isn't fully "vanilla React" without a compatible data layer), so exact semantics should be checked against current docs before quoting specifics in an interview.

**Follow-up/Cross Questions:**
- Why can `Suspense` show one fallback for multiple lazily-loaded siblings instead of one spinner per component?
  *Short answer:* All descendants under one `Suspense` boundary share it — if any of them suspend, the whole boundary shows its fallback until every suspended child has resolved, rather than each managing independent loading state.
- What happens if `React.lazy` is used without any wrapping `Suspense` boundary?
  *Short answer:* React throws an error at render time — a lazy component must have some ancestor `Suspense` boundary to catch its suspension, otherwise there's nothing to render while the chunk loads.

---

## 15. How do custom hooks work, and what's the "rules of hooks" they must still follow?

**Short Answer:** A custom hook is just a regular JS function whose name starts with `use` and that calls other hooks internally — it's a way to extract and share *stateful* logic between components. It must still follow the Rules of Hooks: only call hooks at the top level (never inside loops/conditions/nested functions) and only call hooks from React function components or other custom hooks.

**Deep Explanation:**
`function useToggle(initial = false) { const [on, setOn] = useState(initial); const toggle = useCallback(() => setOn(o => !o), []); return [on, toggle]; }` is a custom hook — calling it in two different components gives each its own independent `on` state, because hooks are tied to the *calling component's* fiber/render instance, not to the custom hook function itself. The `use` naming convention isn't just style — it's how the linter (`eslint-plugin-react-hooks`) and React's internal hook-call-order tracking know to treat it as a hook.

The rules exist because React tracks hook state by *call order* within a component (an internal linked list indexed by call position), not by name — so `if (condition) { useState(...) }` would misalign which state slot corresponds to which `useState` call between renders whenever `condition` changes, silently corrupting state. This is why hooks must be unconditional and always called in the same order every render; if a hook needs to be conditional, the condition belongs *inside* the hook body (an early return within the hook's own logic), not around the hook call itself.

**Follow-up/Cross Questions:**
- Why does calling a hook conditionally break things, mechanically?
  *Short answer:* React matches hook calls to their stored state by the order they're called in, not by name or identity — skipping a call in some renders shifts every subsequent hook's position, misaligning them with the wrong stored state.
- Can two components using the same custom hook share state through it?
  *Short answer:* No — each call to the custom hook creates independent state scoped to the calling component's own fiber; to share state across components you need to lift it up or use context/an external store.

---

## 16. What is the Context API for, and when should you reach for a state library (Redux/Zustand) instead?

**Short Answer:** Context lets you pass data through the component tree without manually threading props at every level ("prop drilling"), ideal for low-frequency-changing, broadly-needed values (theme, auth user, locale). Reach for a dedicated state library when you need frequent updates to a large shared state without re-rendering every consumer, fine-grained selector-based subscriptions, middleware (logging, persistence, undo), or devtools-driven debugging.

**Deep Explanation:**
`useContext` subscribes a component to a `Context.Provider`'s value — any change to that value re-renders *every* component consuming that context, regardless of whether the specific piece of data that component cares about actually changed (Context has no built-in selector mechanism to subscribe to a slice of the value). For infrequently-changing global values (theme, current user, i18n locale) this is completely fine. For frequently-changing, large, or performance-sensitive shared state (a big form, real-time data, a complex app-wide store with many independent slices), the "every consumer re-renders on any change" behavior becomes a real bottleneck.

State libraries like Redux, Zustand, or Jotai solve this with selector-based subscriptions — a component using `useSelector(state => state.user.name)` only re-renders when `state.user.name` specifically changes, not on every store update. They also typically add middleware (logging, persistence, async side-effect handling), time-travel debugging, and a more structured mental model for large apps with many independent, cross-cutting pieces of state. The rule of thumb: Context for "plumbing" (passing something down that rarely changes), a state library for "state management" (frequently-changing, selectively-consumed application state).

**Follow-up/Cross Questions:**
- Why doesn't wrapping a Context value in `useMemo` fully solve the over-rendering problem?
  *Short answer:* It stops the value reference from changing when the Provider's own component re-renders without new context data, but every consumer still re-renders whenever the context value genuinely does change, regardless of which slice of it they use.
- How would you get selector-like behavior with Context alone (without adding a state library)?
  *Short answer:* Split the context into multiple, more granular contexts (one per slice of state) so a consumer subscribing to only one context isn't re-rendered by changes to unrelated slices — more setup, but avoids adding a dependency.

---

## 17. What does React's Strict Mode actually do?

**Short Answer:** `<StrictMode>` is a development-only wrapper that helps surface bugs by intentionally double-invoking certain functions (component render functions, some hooks, and — since React 18 — the mount effect cycle) to catch code that isn't pure or isn't properly cleaning up after itself. It has zero effect in production builds.

**Deep Explanation:**
Strict Mode double-renders components in dev to catch render functions with side effects (render should be a pure function of props/state — no mutating external variables, no API calls during render). Since React 18, it also intentionally double-fires the mount effect cycle — mount, unmount, mount again — specifically to catch effects that don't clean up properly, which matters a lot for future concurrent rendering features where a component might be "pre-rendered" and its state reused instead of thrown away.

This is why a `useEffect(() => { subscribe(); return () => unsubscribe() }, [])` that appears to "fire the subscription twice" in dev under Strict Mode isn't a bug in your app necessarily — it's Strict Mode verifying that mount → unmount → mount produces the correct end state (one active subscription), which it will if the cleanup function is actually correct. If it *does* result in duplicated side effects, that's Strict Mode successfully catching a real cleanup bug that would otherwise surface unpredictably in production concurrent scenarios.

**Follow-up/Cross Questions:**
- Why did React 18 add the double-invoke-effects behavior specifically?
  *Short answer:* To prepare codebases for concurrent features where React might mount a component, discard it, and remount it (or offscreen-render and later reuse it) — effects need to tolerate that cycle correctly, and double-invoking in dev surfaces cleanup bugs early.
- Does Strict Mode's double-rendering affect production performance?
  *Short answer:* No — Strict Mode's extra invocations only happen in development builds; production builds render and effect once as normal.

---

## 18. What are Portals, and what's a real use case?

**Short Answer:** `createPortal(children, domNode)` renders a component's children into a DOM node outside its parent's DOM hierarchy, while keeping it inside the same React tree (context, event bubbling still work normally). The classic use case is modals/tooltips/dropdowns that need to visually escape a parent's `overflow: hidden` or `z-index` stacking context but still behave like a normal React child for state/context purposes.

**Deep Explanation:**
Without portals, a modal rendered as a normal child deep inside a scrollable card component would be clipped by that card's `overflow: hidden`, or trapped under a lower `z-index` stacking context. `createPortal(<Modal />, document.getElementById('modal-root'))` renders the modal's actual DOM into a sibling node at the document root (outside the clipping/stacking ancestor), while React still treats it as a logical child of wherever it was rendered from in the component tree — so it still receives context from ancestors, and synthetic events bubbling up from inside the portal still bubble through the *React* tree (to the logical parent), not the DOM tree (to `document.body`).

This dual behavior — DOM-detached but React-tree-attached — is the entire point: you get correct visual layering/positioning without losing the component composition model (props, context, event handling) that makes it a "real" child from React's perspective.

**Follow-up/Cross Questions:**
- If a portal's content dispatches a click event, does it bubble to the portal's DOM parent or its React parent?
  *Short answer:* It bubbles through the React tree to the logical parent (where the portal was rendered from), not through the actual DOM tree to whatever real DOM ancestor contains the portal target node.
- Why can't you solve the modal-clipping problem with just `position: fixed` and a high `z-index` instead of a portal?
  *Short answer:* `position: fixed` is still affected by an ancestor with `overflow: hidden` or a CSS `transform`/`filter` applied (which creates a new containing block), so a deeply nested modal can still get clipped even with fixed positioning — a portal sidesteps the DOM ancestry entirely.

---

## 19. What's the difference between `useEffect` and `useLayoutEffect`?

**Short Answer:** `useEffect` runs asynchronously after the browser has painted the screen. `useLayoutEffect` runs synchronously after DOM mutations but *before* the browser paints — blocking the paint until it finishes. Use `useLayoutEffect` only when you need to read layout (measure a DOM node) and synchronously adjust it before the user sees a flicker; default to `useEffect` for everything else.

**Deep Explanation:**
`useEffect`'s timing (post-paint, async) is right for the vast majority of side effects — data fetching, subscriptions, logging — because it doesn't block the browser from painting the current frame, keeping the UI responsive. `useLayoutEffect` runs at the same point in the cycle as `componentDidMount`/`componentDidUpdate` used to (synchronously, right after DOM mutations, before the browser paints), which means if you use it to, say, measure an element's height and then adjust something based on that measurement, the user never sees an intermediate "wrong" frame — but it does mean the browser can't paint until your synchronous code finishes, which can visibly janky the UI if the work is heavy.

Concretely: a tooltip that needs to measure its own size and flip position if it would overflow the viewport should use `useLayoutEffect` — doing it in `useEffect` would let the browser paint the tooltip in the wrong position for one frame, causing a visible flash before it jumps.

**Follow-up/Cross Questions:**
- What happens if you use `useLayoutEffect` for a slow operation like a network request?
  *Short answer:* It blocks the browser from painting the current frame until the synchronous portion of the effect completes, which for a slow operation makes the UI feel frozen/janky — network requests belong in `useEffect`, not `useLayoutEffect`.
- Does `useLayoutEffect` run on the server during SSR?
  *Short answer:* No — React warns and effectively no-ops it during server rendering (there's no DOM/paint on the server), so any layout-dependent logic in it only ever runs client-side after hydration.

---

## 20. CSR vs SSR — what's the tradeoff, and how does hydration fit in?

**Short Answer:** Client-Side Rendering (CSR) ships a mostly-empty HTML shell and lets JS build the whole UI in the browser — simple to reason about, but slower first paint and worse for SEO/crawlers that don't execute JS. Server-Side Rendering (SSR) renders the initial HTML on the server so the user sees content immediately, then "hydrates" — React attaches event listeners and takes over the already-rendered DOM — to make it interactive, trading server compute and complexity for faster perceived load and better SEO.

**Deep Explanation:**
In pure CSR (a typical Create React App-style setup), the server returns `<div id="root"></div>` plus a JS bundle; the browser downloads, parses, and executes that JS before anything meaningful appears — slower Time to First Contentful Paint, especially on slow networks/devices, and problematic for crawlers or link-preview bots that don't run JS (though major crawlers increasingly do execute JS, it's still a real risk factor). SSR frameworks (Next.js, Remix) render the actual HTML output on the server per-request (or at build time for static generation) and send *that* — the user sees real content immediately, before any JS has loaded.

Hydration is the process where React, once the JS bundle does load, walks the already-rendered server HTML and attaches event handlers/internal state to it *without* re-creating the DOM from scratch — it reconciles against the existing markup rather than replacing it. If the server-rendered output doesn't exactly match what the client would render (a "hydration mismatch" — e.g., using `Date.now()` or `window` during server render), React either warns and patches the DOM or, in worse cases, produces visible flicker/incorrect content until it resolves — a common real-world SSR bug class.

**Follow-up/Cross Questions:**
- Why can hydration mismatches happen even with correct code?
  *Short answer:* Anything that produces different output on server vs client — current time, random values, `window`/`navigator` checks, locale-dependent formatting without matching locales — causes the server HTML and the client's first render to disagree, even though neither render is individually "wrong."
- Does SSR eliminate the JS bundle download requirement entirely?
  *Short answer:* No — the client still needs to download and run JS to hydrate and become interactive; SSR only front-loads the *visual* content, not the interactivity, which is why "SSR feels fast but isn't clickable yet" is a real, measurable gap (addressed by techniques like streaming/selective hydration).

---

## 21. What's the difference between `react-router`'s declarative routing and a "protected route" pattern?

**Short Answer:** `react-router` maps URL paths to components declaratively (`<Route path="/dashboard" element={<Dashboard />} />`). A "protected route" is an application-level pattern layered on top — a wrapper component that checks auth state before rendering the route's element, redirecting to `/login` if the check fails, since React Router itself has no built-in concept of authorization.

**Deep Explanation:**
React Router's job ends at "match this URL to this component tree." Authorization is deliberately left to the application, because auth logic varies too much (role-based, token-expiry-based, feature-flag-based) to bake into a router. The common pattern is a `<RequireAuth>` wrapper: `<Route path="/dashboard" element={<RequireAuth><Dashboard /></RequireAuth>} />`, where `RequireAuth` reads auth state (context, a store, a hook) and either renders `children` or a `<Navigate to="/login" replace />`.

A subtlety worth mentioning in an interview: the redirect should typically preserve the originally-requested path (e.g., via `state={{ from: location }}` passed to `Navigate`) so that after a successful login, the user is sent back to where they were headed rather than dumped on a generic home page. Also worth distinguishing client-side "protection" (which only prevents the UI from *rendering* protected content) from actual security — any real authorization must also be enforced server-side, since client-side route guards are trivially bypassable by anyone hitting the API directly.

**Follow-up/Cross Questions:**
- Why is a client-side protected route not sufficient as your only authorization mechanism?
  *Short answer:* It only controls what the React app chooses to render — anyone can call the underlying API endpoints directly, bypassing the UI entirely, so the server must independently enforce authorization on every request.
- How would you preserve "return to where the user was going" after a login redirect?
  *Short answer:* Pass the current location in the `Navigate`'s `state` (e.g., `state={{ from: location }}`) when redirecting to `/login`, then read `location.state?.from` after successful auth to navigate back there instead of a default route.
