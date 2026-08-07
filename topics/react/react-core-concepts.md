# React Core Concepts

## Metadata

- Difficulty: Intermediate to Advanced
- Experience Level: 3–6 years
- Last Updated: 2026-08-07
- Source: React docs knowledge, condensed for quick revision. Full sourcing notes: `resources/curated-resources.md`.

---

## Q1. What is the Virtual DOM, and why does React use one?

### Short Answer

An in-memory JS object tree mirroring the real DOM. React diffs the new tree against the previous one (reconciliation) and applies only the minimal real DOM changes.

### Deep Explanation

- Every state/prop change re-runs your component functions, producing a new tree of plain-object React elements — not a DOM write yet.
- Reconciliation diffs new vs. old tree, computes a minimal patch, applies it to the real DOM in one batched pass.
- Not "faster than direct DOM" in the abstract — hand-tuned direct DOM code can beat it. The win is a declarative model that's *fast enough by default*.
- Fiber (React 16+) made reconciliation interruptible — React can pause/abort/prioritize work, unlocking concurrent features.

### Follow-up / Cross Questions

- Is Virtual DOM diffing always faster than direct DOM manipulation?
  *Short answer:* No — hand-tuned direct DOM code can win; the real value is dev ergonomics plus "fast enough without manual optimization."
- What changed with Fiber vs. the old stack reconciler?
  *Short answer:* Fiber made reconciliation interruptible (units of work), enabling prioritization and concurrent features the old synchronous reconciler couldn't support.

---

## Q2. What is JSX, and how does it become actual DOM elements?

### Short Answer

Syntactic sugar for `React.createElement()` (or the automatic `jsx()` runtime), compiled at build time into plain-object React elements — not DOM nodes.

### Deep Explanation

- `<div className="a">{text}</div>` → `React.createElement('div', {className:'a'}, text)` (classic) or `_jsx('div', {...})` (automatic runtime, RN 17+, no `import React` needed).
- Output is a React element — a description of UI, not the UI itself.
- The renderer (`react-dom` for web, Fabric for RN) walks the element tree and produces real host-platform nodes.
- Same element-creation model, different renderers — that's what lets DOM, native views, and test renderers all work from the same component code.

### Follow-up / Cross Questions

- Why don't you need `import React` anymore?
  *Short answer:* The automatic JSX runtime imports `jsx`/`jsxs` from `react/jsx-runtime` directly instead of desugaring to `React.createElement`.
- Element vs. component?
  *Short answer:* An element is a plain object description (`{type, props}`); a component is the function/class that returns elements.

---

## Q3. State vs. props — why are props "read-only"?

### Short Answer

Props flow one-way, parent → child, and are immutable from the child's side. State is local, owned by the component, mutated via `useState`/`setState`, and triggers a re-render.

### Deep Explanation

- A child "changing" a prop actually calls a callback prop, so the parent updates its own state and re-renders new props down — unidirectional flow.
- "Lifting state up": shared state between siblings must live in their common ancestor.
- State is private per component instance — two `<Counter />`s have independent state even with identical props.
- Never mutate state directly (`this.state.x = 5`) — `setState`/the hook setter schedules a batched re-render instead.

### Follow-up / Cross Questions

- Why does `setCount(count + 1)` called twice in one handler only increment once?
  *Short answer:* Both calls close over the same stale `count`; React batches using the last value. Use the functional form `setCount(c => c + 1)` twice instead.
- What does "lifting state up" solve?
  *Short answer:* Gives sibling components one source of truth by moving shared state to their nearest common ancestor.

---

## Q4. Map class lifecycle methods to their `useEffect` equivalents.

### Short Answer

`componentDidMount` ≈ `useEffect(fn, [])`. `componentDidUpdate` ≈ `useEffect(fn, [deps])` (but also runs on mount, unlike the class version). `componentWillUnmount` ≈ the returned cleanup function.

### Deep Explanation

- No exact match for `shouldComponentUpdate` (→ `React.memo`) or `getDerivedStateFromProps` (→ compute the value during render instead of storing it).
- Key gotcha: `componentDidUpdate` does *not* run on mount; `useEffect` with deps *does* run on mount by default.
- "Skip on mount, only run on update" needs a manual `useRef` flag — no built-in hook for it, because the team considers it usually an anti-pattern.
- Design intent: force effects to be idempotent (safe to run redundantly) instead of relying on a specific lifecycle phase firing.

### Follow-up / Cross Questions

- How do you replicate "only on update, not on mount"?
  *Short answer:* `useRef(true)` "isFirstRender" flag, checked and flipped inside the effect; skip the body while still true.
- Why does `useEffect` run after every render by default?
  *Short answer:* Forces idempotent effects based on current dependency values, avoiding a class of stale-closure/out-of-sync bugs.

---

## Q5. What does `useMemo` solve, and when does it *not* help?

### Short Answer

Memoizes an expensive computation's *result* across renders, recomputing only when a dependency changes. Doesn't help for cheap computations — the bookkeeping can cost more than just recomputing.

### Deep Explanation

- Best use: O(n log n)+ work, or producing a stable object/array reference passed to a `React.memo` child (a fresh literal every render defeats that child's memoization).
- Overused constantly — trivial arithmetic wrapped in `useMemo` adds comparison overhead for no benefit.
- React 19+'s compiler era is nudging toward letting the compiler auto-memoize instead of hand-placing `useMemo`.
- Not a correctness guarantee — React may discard the memoized value; never rely on it for a side effect's correctness.

### Follow-up / Cross Questions

- Why `useMemo` an object/array even if the computation is cheap?
  *Short answer:* To keep a stable reference — a fresh `{}`/`[]` literal every render breaks downstream reference-equality checks (`React.memo`, other deps arrays).
- Risk of relying on `useMemo` for correctness?
  *Short answer:* React doesn't guarantee persistence — it may recompute, silently breaking logic that assumed a stable identity.

---

## Q6. `useMemo` vs. `useCallback`?

### Short Answer

`useCallback(fn, deps)` is `useMemo(() => fn, deps)` — specialized for memoizing a function reference, not a computed value.

### Deep Explanation

- Without it, every render creates a new function instance — usually fine, but defeats a `React.memo` child's shallow-prop check if passed down as a prop.
- `useCallback` keeps the same reference across renders as long as deps haven't changed, letting the child's memo actually short-circuit.
- Common mistake: applying it to every handler "for performance" even when nothing downstream is memoized or reads it as an effect dependency — pure overhead then.

### Follow-up / Cross Questions

- When is `useCallback` actively harmful?
  *Short answer:* Applied indiscriminately across a large tree with no child ever benefiting from the stable reference — dependency-array overhead with zero upside.
- Does it help if passed to a non-memoized child?
  *Short answer:* No — a plain child re-renders on every parent render regardless of prop reference stability.

---

## Q7. `useReducer` — when over `useState`?

### Short Answer

A local, component-scoped Redux — a pure `(state, action) => newState` function. Reach for it when several state fields change together or the transition logic is complex enough to be hard to reason about across multiple `setX` calls.

### Deep Explanation

- Centralizes all transitions into one pure, unit-testable function (`reducer(state, action)` — no rendering needed).
- Valuable when fields are interdependent (form `values`/`errors`/`touched`/`isSubmitting` all changing together on one action).
- Decouples "what happened" (the action, serializable/loggable) from "how state changes" (the reducer) — useful for debugging multi-step wizards, undo/redo, optimistic-update rollback.
- Not always better — a handful of independent primitives are simpler with plain `useState`.

### Follow-up / Cross Questions

- Always better beyond a boolean toggle?
  *Short answer:* No — earns its complexity only once transitions are interdependent or numerous.
- How to test reducer logic in isolation?
  *Short answer:* Call the pure function directly with a state and action, assert on the returned state — no rendering needed.

---

## Q8. Why does `key` need to be stable, and what breaks with array index as key?

### Short Answer

`key` lets React match elements by *identity* across renders, not position. Index-as-key breaks when the list reorders/filters/inserts — the index-to-item mapping shifts, and React attaches the wrong old element (and its local state) to the wrong new data.

### Deep Explanation

- Without stable keys, React falls back to positional diffing — assumes same type at same index means "same element, patch in place."
- Delete item 0 from `[A,B,C]` with index keys: what was index 1 (`B`) is now index 0 — React thinks item 0's *content* changed, not that item 0 was removed.
- Any local per-row state (uncontrolled input value, toggle, scroll position) stays attached to the *position*, not the *data*.
- Index-as-key is fine only for static lists — never reordered/filtered/inserted in the middle. Rarer than assumed.

### Follow-up / Cross Questions

- Why does index-as-key sometimes "work" fine?
  *Short answer:* Works when the list is append-only at the end and never reordered or has middle items removed — the mapping never actually shifts.
- Performance cost of no keys at all?
  *Short answer:* React falls back to a less efficient diff and you lose the dev-mode warning safety net for broken list state.

---

## Q9. `React.memo` vs. `PureComponent`?

### Short Answer

Both skip a re-render via shallow comparison — `React.memo` for function components (props only), `PureComponent` for classes (props + state). Both are shallow by default; nested mutation without a new reference goes undetected.

### Deep Explanation

- `React.memo` shallow-compares new vs. old props; reuses previous output if all keys are `===` equal. A custom comparator is possible but rarely worth the added complexity/cost.
- `PureComponent` = `Component` + an auto-implemented `shouldComponentUpdate` doing the same shallow check.
- Both pay off only when the component is expensive to render *and* re-renders often with unchanged props — cheap components wrapped everywhere just add comparison overhead.

### Follow-up / Cross Questions

- Why can `React.memo` fail to prevent a re-render even when "nothing changed"?
  *Short answer:* Reference-equality check — a fresh inline `{}`/arrow-function prop is never `===` to the previous one even with identical contents.
- Does memoizing a component stop its children from re-rendering too?
  *Short answer:* Yes — if the memoized component doesn't re-render, its subtree doesn't either.

---

## Q10. Controlled vs. uncontrolled components — tradeoff?

### Short Answer

Controlled: value lives in React state (`value` + `onChange`), React is the source of truth, re-renders every keystroke. Uncontrolled: value lives in the DOM, read via `ref` when needed — no per-keystroke re-render, but no live reactivity either.

### Deep Explanation

- Controlled is the default recommendation: live validation, conditional disabling, formatting-as-you-type, syncing fields.
- Uncontrolled skips the per-keystroke re-render — reasonable for simple forms or performance-sensitive high-frequency inputs.
- File inputs are *always* uncontrolled — browsers block scripts from setting a file input's value programmatically (security).

### Follow-up / Cross Questions

- Why are file inputs always uncontrolled?
  *Short answer:* Browsers block programmatic value-setting on file inputs to prevent tricking the browser into "uploading" an arbitrary local file.
- Live validation on an uncontrolled input without controlling it fully?
  *Short answer:* Debounced `onChange`/`onBlur` reading `ref.current.value`, updating only a separate `error` state.

---

## Q11. What are refs, and what is `forwardRef` for?

### Short Answer

A ref (`useRef`) is an escape hatch for a DOM node or a mutable value that persists across renders without triggering one. `forwardRef` lets a function component accept and forward a parent-passed `ref`, since function components don't receive `ref` as a normal prop.

### Deep Explanation

- `useRef(initial)` returns a stable `{current}` object — updating `.current` never re-renders.
- Uses: DOM node access, storing a timer ID/previous-value cache/"is mounted" flag outside the render cycle.
- React deliberately doesn't forward `ref` automatically (avoids boilerplate for every component) — `forwardRef((props, ref) => ...)` opts in.
- `useImperativeHandle` + `forwardRef` exposes a curated imperative API (`{focus(), clear()}`) instead of the raw DOM node.

### Follow-up / Cross Questions

- Why doesn't updating `.current` cause a re-render?
  *Short answer:* Refs are an intentional escape hatch outside React's render cycle — React never reads `.current` to decide whether to re-render.
- What does `useImperativeHandle` add?
  *Short answer:* Lets the child define exactly which methods are exposed on the forwarded ref, instead of the raw DOM node/instance.

---

## Q12. Error boundaries — why class-only?

### Short Answer

Components that catch render-phase errors in their subtree and show a fallback instead of crashing the whole app. Require class lifecycle methods (`getDerivedStateFromError`, `componentDidCatch`) — no hook equivalent exists.

### Deep Explanation

- Default behavior on an uncaught render error: React unmounts the *entire* tree to avoid a corrupted partial UI.
- Error boundaries scope the blast radius to the wrapped subtree only.
- `getDerivedStateFromError` → returns state to trigger the fallback render. `componentDidCatch` → side effects like logging.
- Do **not** catch: event handler errors, async errors, SSR errors, or errors in the boundary itself.

### Follow-up / Cross Questions

- Why don't error boundaries catch `onClick` errors?
  *Short answer:* Event handlers run outside React's render phase — it's a normal uncaught JS exception, handled with try/catch instead.
- Fallout of zero error boundaries + one uncaught render error?
  *Short answer:* React unmounts the entire tree — blank screen instead of just the broken widget.

---

## Q13. HOCs — what problem, and main drawback vs. hooks?

### Short Answer

A function taking a component, returning a new one with added behavior — used for cross-cutting logic before hooks existed. Main drawback: "wrapper hell" (deep nesting, harder DevTools inspection, prop-name collisions between multiple HOCs).

### Deep Explanation

- `withLogging(MyComponent)` wraps without `MyComponent` knowing — pre-hooks, this (or render props) was the only way to share stateful logic.
- Custom hooks (`useAuth()`) replaced most of this — share logic *without* adding a tree node, avoiding wrapper hell.
- HOCs aren't dead: wrapping components you don't control, or genuinely non-hook-expressible patterns (intercepting/modifying rendered output itself) still use them.

### Follow-up / Cross Questions

- Something an HOC can do that a hook structurally can't?
  *Short answer:* Intercept and modify the *rendered output* itself (e.g., conditionally render nothing) — a hook can only supply data/behavior, not change what's rendered.
- "Wrapper hell" concretely?
  *Short answer:* `WithAuth(WithLogging(WithTheme(MyComponent)))` in DevTools — hard to find the real component among injected layers.

---

## Q14. `Suspense` + `React.lazy` — how does code splitting work?

### Short Answer

`React.lazy(() => import('./X'))` wraps a dynamic import so the component's code loads only when first rendered; `Suspense` shows a fallback while that import is in flight.

### Deep Explanation

- `React.lazy` returns a special component — if the import promise hasn't resolved, it "suspends," caught by the nearest `<Suspense fallback>`.
- Powers route-based code splitting — each route's bundle downloads only on navigation.
- Modern React (framework-backed) extends the same mechanism to async *data*, not just code — one boundary can cover multiple simultaneously-loading children.

### Follow-up / Cross Questions

- Why can one `Suspense` cover multiple lazy siblings with one fallback?
  *Short answer:* All descendants under one boundary share it — if any suspend, the whole boundary shows its fallback until all resolve.
- `React.lazy` with no wrapping `Suspense`?
  *Short answer:* Error at render time — a lazy component needs some ancestor `Suspense` to catch its suspension.

---

## Q15. Custom hooks — mechanism and Rules of Hooks?

### Short Answer

A regular function starting with `use` that calls other hooks — extracts and shares *stateful* logic. Must follow the Rules of Hooks: only call at the top level (never in loops/conditions), only from components or other hooks.

### Deep Explanation

- Two components calling the same custom hook get *independent* state — hooks are tied to the calling component's own render instance, not the hook function.
- React tracks hook state by *call order* within a component (an internal per-component slot list), not by name.
- Conditional hook calls misalign every subsequent hook's slot the moment the condition changes between renders — silent state corruption.
- A hook needing conditional logic should put the condition *inside* the hook body, not around the hook call.

### Follow-up / Cross Questions

- Why does calling a hook conditionally break things?
  *Short answer:* React matches hooks to stored state by call order — skipping a call in some renders shifts every subsequent hook's position.
- Can two components share state through the same custom hook?
  *Short answer:* No — each call creates independent state scoped to its own calling component.

---

## Q16. Context API vs. a state library — when to reach for which?

### Short Answer

Context: low-frequency-changing, broadly-needed values (theme, auth user, locale). State library: frequent updates to large shared state, needing selector-based subscriptions, middleware, or devtools.

### Deep Explanation

- `useContext` subscribes to a `Provider`'s value — *any* change re-renders *every* consumer, regardless of which slice they actually use. No selector mechanism.
- Fine for infrequent global values; a real bottleneck for large, frequently-changing, selectively-consumed state.
- Libraries (Zustand/Redux) add selector-based subscriptions (only re-render on the specific slice read) plus middleware, persistence, time-travel debugging.
- Rule of thumb: Context for plumbing, a library for actual state management.

### Follow-up / Cross Questions

- Why doesn't `useMemo` on the context value fully fix over-rendering?
  *Short answer:* Stops the reference from changing on unrelated re-renders, but every consumer still re-renders whenever the value genuinely changes, regardless of which slice they use.
- Selector-like behavior with Context alone?
  *Short answer:* Split into multiple granular contexts (one per slice) so a consumer of one isn't re-rendered by unrelated slices changing.

---

## Q17. What does Strict Mode actually do?

### Short Answer

A dev-only wrapper that intentionally double-invokes render functions and (since React 18) the mount-effect cycle, to surface impure renders and bad effect cleanup. Zero effect in production.

### Deep Explanation

- Double-renders in dev to catch non-pure render logic (mutating external state, API calls during render).
- Since React 18: double-fires mount → unmount → mount specifically to catch effects that don't clean up correctly — matters for future concurrent-rendering reuse scenarios.
- A subscription effect appearing to "fire twice" in dev under Strict Mode isn't necessarily a bug — it's verifying mount→unmount→mount produces the correct end state.

### Follow-up / Cross Questions

- Why did React 18 add double-invoke-effects specifically?
  *Short answer:* To prep codebases for concurrent features where a component might mount, get discarded, and remount — effects need to tolerate that cycle.
- Production performance impact?
  *Short answer:* None — the extra invocations only happen in dev builds.

---

## Q18. What are Portals, and a real use case?

### Short Answer

`createPortal(children, domNode)` renders into a DOM node outside the parent's DOM hierarchy, while staying in the same React tree (context, event bubbling still work). Classic use: modals/tooltips escaping a parent's `overflow: hidden` or `z-index`.

### Deep Explanation

- DOM-detached but React-tree-attached: still receives context from ancestors, synthetic events bubble through the *React* tree to the logical parent, not the DOM tree.
- Solves clipping/stacking-context problems `position: fixed` alone can't (an ancestor with `overflow: hidden`/`transform`/`filter` still clips it).

### Follow-up / Cross Questions

- Portal click event — bubbles to DOM parent or React parent?
  *Short answer:* React parent (the logical render location), not the real DOM ancestor of the portal target node.
- Why not just `position: fixed` + high `z-index` instead?
  *Short answer:* Still affected by an ancestor with `overflow: hidden` or a CSS transform/filter creating a new containing block — a portal sidesteps DOM ancestry entirely.

---

## Q19. `useEffect` vs. `useLayoutEffect`?

### Short Answer

`useEffect` runs async, after paint. `useLayoutEffect` runs synchronously after DOM mutations but *before* paint, blocking it until done. Use `useLayoutEffect` only to measure and synchronously adjust layout before the user sees a flicker.

### Deep Explanation

- `useEffect`'s post-paint timing is right for most side effects (fetching, subscriptions, logging) — doesn't block the browser from painting.
- `useLayoutEffect` matches the old `componentDidMount`/`componentDidUpdate` timing — right for measure-then-adjust (e.g., a tooltip flipping position before the user sees the wrong spot).
- Heavy work in `useLayoutEffect` blocks paint and can visibly jank the UI.

### Follow-up / Cross Questions

- `useLayoutEffect` for a slow network request — what happens?
  *Short answer:* Blocks paint until the synchronous portion completes, making the UI feel frozen — network work belongs in `useEffect`.
- Does `useLayoutEffect` run during SSR?
  *Short answer:* No — React warns and effectively no-ops it server-side (no DOM/paint there).

---

## Q20. CSR vs. SSR — tradeoff, and what is hydration?

### Short Answer

CSR ships an empty shell, JS builds the UI client-side — simpler, slower first paint, worse for non-JS crawlers. SSR renders initial HTML server-side for instant content, then "hydrates" (attaches listeners to existing DOM) to make it interactive.

### Deep Explanation

- CSR: server returns `<div id="root">`; browser downloads/parses/runs JS before anything meaningful appears.
- SSR (Next.js/Remix): real HTML sent per-request or at build time — content visible before any JS loads.
- Hydration reconciles against existing server HTML rather than recreating the DOM.
- Mismatch (server output ≠ client's first render) causes hydration errors/flicker — common cause: `Date.now()`, `window`, locale-dependent formatting during server render.

### Follow-up / Cross Questions

- Why can hydration mismatches happen with "correct" code?
  *Short answer:* Anything producing different output server vs. client (time, random values, `window` checks) makes the two renders disagree even though neither is individually wrong.
- Does SSR eliminate the JS download requirement?
  *Short answer:* No — the client still needs JS to hydrate and become interactive; SSR only front-loads visual content, not interactivity.

---

## Q21. Protected routes — what does React Router provide vs. what's app-level?

### Short Answer

React Router maps URLs to components declaratively — no built-in authorization concept. A "protected route" is an app-level wrapper checking auth state before rendering, redirecting to `/login` on failure.

### Deep Explanation

- `<RequireAuth>` wrapper reads auth state and either renders `children` or `<Navigate to="/login" />`.
- Should preserve the originally-requested path (`state={{from: location}}`) so post-login the user lands back where they were headed.
- Client-side "protection" only controls what the UI *renders* — real authorization must also be enforced server-side (client guards are trivially bypassable by hitting the API directly).

### Follow-up / Cross Questions

- Why isn't a client-side protected route enough on its own?
  *Short answer:* It only controls UI rendering — anyone can call the API directly, so the server must independently enforce authorization.
- How to preserve "return to where the user was going" after login?
  *Short answer:* Pass current location in `Navigate`'s `state`, then read `location.state?.from` post-auth to navigate back there.
