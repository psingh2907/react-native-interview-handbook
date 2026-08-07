# React Theory — Question Bank

## Metadata

- Difficulty: Beginner to Advanced
- Experience Level: 1–8 years
- Last Updated: 2026-08-07
- Format: Rapid-fire. Short answer + clarifying bullets. Deep-dives on the most-probed of these live in `topics/react/react-core-concepts.md`.
- Purpose: Breadth coverage for the fast-paced React round.

---

## Q1. What is React?

**Answer:** A JavaScript library for building user interfaces from composable components, using a declarative model where UI is a function of state.

- Library, not a framework — routing, state, and data fetching are your choice.
- Core ideas: components, one-way data flow, virtual DOM reconciliation.

---

## Q2. What is JSX?

**Answer:** Syntax sugar compiled into `React.createElement()` (or the automatic `jsx()` runtime) calls, producing plain-object React elements.

- Not HTML: `className`, `htmlFor`, camelCased attributes, `{}` for expressions.
- Must return a single root — use a Fragment to avoid an extra wrapper node.

---

## Q3. What is the DOM, and what is the Virtual DOM?

**Answer:** The DOM is the browser's live tree of the page. The Virtual DOM is React's lightweight in-memory copy — React diffs new against old and applies only the minimal real DOM changes.

- Real DOM writes trigger layout/paint and are expensive; batching and diffing avoid the worst case.
- The Virtual DOM isn't inherently faster than hand-tuned DOM code — it buys a declarative model that's fast enough by default.

---

## Q4. What is reconciliation?

**Answer:** React's diffing process comparing the new element tree to the previous one to decide the minimal set of updates.

- Different element types → destroy and rebuild that subtree.
- Same type → keep the instance, patch props.
- `key` identifies elements across renders in lists.

---

## Q5. What is Fiber?

**Answer:** React 16's reconciler rewrite, splitting rendering into interruptible units of work so React can pause, abort, prioritize, and resume — the foundation for concurrent features.

- The old stack reconciler was synchronous and uninterruptible once started.

---

## Q6. State vs. props?

**Answer:** Props are read-only inputs from a parent; state is private, component-owned data that triggers re-render when updated.

- A child changes parent data by calling a callback prop, never by mutating the prop.
- Two instances of the same component have independent state.

---

## Q7. Why is `setState` asynchronous?

**Answer:** React batches multiple state updates within the same event handler into one re-render for performance, so reading state immediately after setting it gives the old value.

- Use the functional updater when the next value depends on the previous: `setCount(c => c + 1)`.
- React 18 extended automatic batching to promises, timeouts, and native event handlers.

---

## Q8. What is the `setState` callback / how do you run code after a state update?

**Answer:** In class components, `setState(updater, callback)`. In function components, there's no callback — use `useEffect` with that state value as a dependency.

---

## Q9. What is prop drilling, and how do you avoid it?

**Answer:** Passing props through intermediate components that don't use them, purely to reach a deep descendant. Avoid with Context, a state library, or component composition (passing elements as `children`).

- Composition is the most underrated fix — often you can restructure so the data never needs to travel.

---

## Q10. What is the Context API?

**Answer:** A way to share values across the tree without prop drilling — `createContext`, a `Provider`, and `useContext` in consumers.

- Every consumer re-renders on any value change — no selectors.
- Right for low-frequency globals (theme, auth user, locale), wrong for hot state.

---

## Q11. What are hooks, and what are the Rules of Hooks?

**Answer:** Functions letting function components use state and lifecycle features. Rules: call only at the top level (never in conditions/loops/nested functions), and only from components or custom hooks.

- React tracks hook state by *call order*, so conditional calls misalign every subsequent hook.

---

## Q12. Explain `useState`.

**Answer:** Declares a state variable, returning `[value, setter]`. Calling the setter schedules a re-render.

- Pass a function for lazy initialization when the initial value is expensive: `useState(() => compute())`.
- State updates replace, not merge (unlike class `setState`).

---

## Q13. Explain `useEffect` and its dependency array.

**Answer:** Runs side effects after render. No array → every render. `[]` → once after mount. `[deps]` → whenever a dep changes. The returned function is cleanup, run before the next effect and on unmount.

- Unlike `componentDidUpdate`, it *also* runs on mount with deps.
- Missing dependencies cause stale closures — the lint rule exists for good reason.

---

## Q14. `useEffect` vs. `useLayoutEffect`?

**Answer:** `useEffect` runs asynchronously after paint; `useLayoutEffect` runs synchronously after DOM mutations but before paint, blocking it.

- Use `useLayoutEffect` only to measure and adjust layout before the user sees a flicker.
- It no-ops during SSR.

---

## Q15. Explain `useMemo`.

**Answer:** Memoizes a computed value, recomputing only when a dependency changes.

- Worth it for genuinely expensive computation or for stable object/array references passed to memoized children.
- Not a correctness guarantee — React may discard the cache.

---

## Q16. Explain `useCallback`.

**Answer:** Memoizes a *function reference* — `useCallback(fn, deps)` is `useMemo(() => fn, deps)`.

- Only helps if the receiving child is memoized or the function is an effect dependency.
- Applied indiscriminately, it's pure overhead.

---

## Q17. Explain `useRef`.

**Answer:** Returns a stable mutable `{current}` object persisting across renders. Updating `.current` does **not** re-render.

- Uses: DOM node access, timer IDs, previous-value caches, "is mounted" flags.
- The escape hatch from React's declarative model.

---

## Q18. Explain `useReducer`.

**Answer:** State via a pure `(state, action) => newState` reducer, dispatched with `dispatch(action)`.

- Better than `useState` when multiple fields change together or transitions are complex.
- The reducer is unit-testable in isolation — no rendering required.

---

## Q19. Explain `useContext`.

**Answer:** Subscribes a component to the nearest matching `Provider`'s value, re-rendering whenever that value changes.

- Wrap the provider value in `useMemo` to avoid invalidating consumers on unrelated re-renders.

---

## Q20. What is `useImperativeHandle`?

**Answer:** Used with `forwardRef` to customize what a parent's ref exposes — a curated API like `{focus(), clear()}` instead of the raw DOM node.

- Keeps the child's internals swappable behind a stable imperative interface.

---

## Q21. What are custom hooks?

**Answer:** Functions starting with `use` that call other hooks, extracting reusable stateful logic without adding tree nesting.

- Each call gets independent state — hooks tie to the calling component, not the hook function.
- The modern replacement for most HOC and render-prop use cases.

---

## Q22. Map class lifecycle methods to hooks.

**Answer:** `componentDidMount` → `useEffect(fn, [])`. `componentDidUpdate` → `useEffect(fn, [deps])`. `componentWillUnmount` → the cleanup return. `shouldComponentUpdate` → `React.memo`. `getDerivedStateFromProps` → compute during render.

- Caveat: `componentDidUpdate` doesn't run on mount, but `useEffect` with deps does.

---

## Q23. What are the class component lifecycle phases?

**Answer:** **Mounting** (`constructor` → `getDerivedStateFromProps` → `render` → `componentDidMount`), **Updating** (`getDerivedStateFromProps` → `shouldComponentUpdate` → `render` → `getSnapshotBeforeUpdate` → `componentDidUpdate`), **Unmounting** (`componentWillUnmount`), plus **Error handling** (`getDerivedStateFromError`, `componentDidCatch`).

---

## Q24. Why are keys needed in lists?

**Answer:** They let React match elements by identity across renders so it can reorder, insert, and remove correctly while preserving per-item state.

- Index-as-key breaks on reorder/filter/middle-insert — state attaches to position, not data.
- Safe only for static, append-only lists.

---

## Q25. What are Fragments?

**Answer:** A wrapper that groups children without adding a DOM node — `<React.Fragment>` or the shorthand `<>...</>`.

- Use the long form when you need a `key` (e.g., in a list).

---

## Q26. What is `React.memo`?

**Answer:** A HOC that skips re-rendering a function component when its props are shallow-equal to the previous render's.

- Defeated by inline object/array/function props, which are new references every render.
- Only worth it for components that are expensive *and* re-render often with unchanged props.

---

## Q27. `PureComponent` vs. `Component`?

**Answer:** `PureComponent` implements `shouldComponentUpdate` with a shallow props+state comparison automatically; `Component` always re-renders unless you write that logic yourself.

- The class equivalent of `React.memo`. Shallow only — nested mutations go undetected.

---

## Q28. Controlled vs. uncontrolled components?

**Answer:** Controlled — value lives in React state via `value`+`onChange`. Uncontrolled — the DOM holds the value, read via a ref when needed.

- File inputs are always uncontrolled (browsers block programmatic value setting).
- Controlled gives live validation at the cost of a re-render per keystroke.

---

## Q29. What are refs, and when should you use them?

**Answer:** Direct access to a DOM node or a persistent mutable value. Use for focus management, media playback, measurements, and third-party library integration.

- Avoid for anything achievable declaratively — refs bypass React's model.

---

## Q30. What is `forwardRef`?

**Answer:** Lets a function component receive a parent's `ref` and forward it to an internal element, since `ref` isn't a normal prop.

```jsx
const Input = forwardRef((props, ref) => <input ref={ref} {...props} />);
```

---

## Q31. What are error boundaries?

**Answer:** Class components implementing `getDerivedStateFromError` and/or `componentDidCatch` that catch render-phase errors in their subtree and show a fallback.

- Don't catch: event handler errors, async errors, SSR errors, or their own errors.
- No hook equivalent — one of the few remaining legitimate class uses.

---

## Q32. What are Higher-Order Components?

**Answer:** Functions taking a component and returning an enhanced one — the pre-hooks pattern for cross-cutting logic.

- Drawbacks: wrapper hell in DevTools, prop-name collisions.
- Still useful for wrapping components you don't control or modifying rendered output.

---

## Q33. What are render props?

**Answer:** A pattern where a component takes a function prop that returns JSX, letting the consumer control rendering while the component supplies state.

```jsx
<MouseTracker render={({x, y}) => <p>{x}, {y}</p>} />
```

- Largely replaced by custom hooks, which share logic without the extra component.

---

## Q34. What is `React.lazy` and Suspense?

**Answer:** `React.lazy(() => import('./X'))` defers loading a component's code until first render; `<Suspense fallback>` shows a placeholder while it loads.

- Enables route-based code splitting.
- A lazy component without an ancestor `Suspense` throws.

---

## Q35. What is Strict Mode?

**Answer:** A dev-only wrapper that double-invokes renders and (React 18+) the mount effect cycle to surface impure renders and missing cleanup. No production effect.

- An effect appearing to "run twice" in dev is usually Strict Mode verifying your cleanup is correct.

---

## Q36. What are Portals?

**Answer:** `createPortal(children, domNode)` renders into a DOM node outside the parent hierarchy while staying in the React tree.

- Context and event bubbling follow the *React* tree, not the DOM tree.
- Solves modal/tooltip clipping from `overflow: hidden` or stacking contexts.

---

## Q37. What are synthetic events?

**Answer:** React's cross-browser wrapper around native events, providing a consistent API regardless of browser differences.

- React 17+ attaches listeners at the root container, not `document`.
- `e.nativeEvent` reaches the underlying browser event.

---

## Q38. How do you communicate between components?

**Answer:** Parent→child via props; child→parent via callback props; siblings by lifting state to a common ancestor; distant components via Context, a state library, or an event bus.

---

## Q39. What is lifting state up?

**Answer:** Moving shared state to the nearest common ancestor of components that need it, so there's one source of truth flowing down as props.

---

## Q40. How do you optimize a React app's performance?

**Answer:** Memoize expensive components (`React.memo`) and computations (`useMemo`/`useCallback`), virtualize long lists, code-split routes with lazy/Suspense, stabilize keys, avoid inline object/function props in hot paths, and profile before optimizing.

- Measure first — the React DevTools Profiler shows what actually re-renders.

---

## Q41. How do you prevent unnecessary re-renders?

**Answer:** `React.memo` on components, `useMemo`/`useCallback` for stable references, splitting context by concern, moving state down to where it's actually used, and lifting expensive children out as `children` props.

---

## Q42. What is code splitting?

**Answer:** Breaking the bundle into chunks loaded on demand, so users download only what they need for the current view.

- Route-based splitting is the highest-leverage form.
- `import()` returns a promise resolving to the module.

---

## Q43. `package.json` vs. `package-lock.json`?

**Answer:** `package.json` declares dependency *ranges* and project metadata. `package-lock.json` records the exact resolved version of every package including transitives, guaranteeing identical installs.

- Always commit the lockfile — it's what makes builds reproducible.

---

## Q44. CSR vs. SSR?

**Answer:** CSR ships an empty shell and builds UI in the browser — slower first paint, worse for non-JS crawlers. SSR renders HTML server-side for instant content, then hydrates for interactivity.

- Hydration mismatches occur when server and client renders differ (time, random values, `window` checks).

---

## Q45. What is hydration?

**Answer:** Attaching React's event listeners and internal state to server-rendered HTML, reusing the existing DOM instead of rebuilding it.

- SSR front-loads *visual* content, not interactivity — the JS bundle still has to load.

---

## Q46. What is React Router, and how does routing work?

**Answer:** A library mapping URL paths to components declaratively via `<Routes>`/`<Route>`, with `<Link>` for navigation and hooks like `useNavigate`, `useParams`, `useLocation`.

- Client-side routing updates the URL and swaps components without a full page reload.

---

## Q47. How do you implement protected routes?

**Answer:** A wrapper component checking auth state that renders `children` or redirects to login — React Router has no built-in authorization.

- Preserve the intended destination (`state={{from: location}}`) to return there after login.
- Client-side guards are UI-only; the server must enforce authorization independently.

---

## Q48. What is `useNavigate` vs. `<Link>`?

**Answer:** `<Link>` renders an anchor for declarative user-initiated navigation. `useNavigate` returns a function for programmatic navigation (after a form submit, in an effect).

- Prefer `<Link>` for anything a user clicks — it preserves accessibility and right-click/open-in-new-tab.

---

## Q49. How do you fetch data in React?

**Answer:** `useEffect` with `fetch`/`axios` for the manual approach, or a data library (React Query, SWR, RTK Query) for caching, dedup, retries, and background refetching.

- Always handle loading, error, and cancellation (`AbortController` or an ignore flag).

---

## Q50. What are the common `useEffect` mistakes?

**Answer:** Missing dependencies (stale closures), unnecessary dependencies (effect loops), forgetting cleanup (leaks), setting state after unmount, and using an `async` function directly as the effect callback.

- The effect callback can't be `async` — it must return cleanup or nothing; define an inner async function and call it.

---

## Q51. What is derived state, and why is storing it an anti-pattern?

**Answer:** State computed from props or other state. Storing it in `useState` risks desync — compute it during render instead, memoizing only if genuinely expensive.

- If it can be calculated, it shouldn't be state.

---

## Q52. What are React 18's concurrent features?

**Answer:** Automatic batching everywhere, `useTransition` for marking updates non-urgent, `useDeferredValue` for deferring expensive re-renders, and improved Suspense.

- `startTransition` keeps urgent input responsive while a heavy update renders in the background.
- `isPending` lets you show a skeleton on the deferred work.

---

## Q53. What is `useId` for?

**Answer:** Generating stable unique IDs consistent between server and client renders — for accessibility attributes linking labels to inputs.

- Don't use it for list keys; it's for DOM ID collisions, not identity.
