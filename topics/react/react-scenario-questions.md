# React Scenario-Based / Practical Coding Questions

> **Scope:** "Write a component that..." style questions — the practical counterpart to `react-core-concepts.md`. Format: Problem → Solution → Why it's built this way → Follow-up (short answer inline).
>
> **Sourcing note:** Original implementations written for this repo, not copied from any external source. Standard patterns — cross-check against current React docs if you want a second opinion on idiom.

---

## 1. Parent-child communication: child updates parent state

**Problem:** Parent renders a child input; when the child's value changes, the parent should receive and store the new value.

```jsx
function Parent() {
  const [value, setValue] = useState('');
  return (
    <div>
      <Child onValueChange={setValue} />
      <p>Parent sees: {value}</p>
    </div>
  );
}

function Child({ onValueChange }) {
  return <input onChange={(e) => onValueChange(e.target.value)} />;
}
```

**Why:** Data flows down as props (none needed here beyond the callback), events flow up as callback invocations — this is the entire "unidirectional data flow" model. The child never touches parent state directly; it just calls the function the parent handed it.

**Follow-up:** How would two sibling children share the value the parent tracks?
*Short answer:* The parent passes `value` down to both as a prop (in addition to the `onValueChange` callback to whichever child edits it) — the parent's state is the single shared source of truth.

---

## 2. Debouncing an input (search-as-you-type)

**Problem:** Fire an API call only after the user stops typing for 400ms.

```jsx
function SearchBox({ onSearch }) {
  const [query, setQuery] = useState('');

  useEffect(() => {
    const id = setTimeout(() => {
      if (query) onSearch(query);
    }, 400);
    return () => clearTimeout(id);
  }, [query, onSearch]);

  return <input value={query} onChange={(e) => setQuery(e.target.value)} />;
}
```

**Why:** Every keystroke updates `query` and re-runs the effect, but the effect's cleanup clears the *previous* pending timeout before scheduling a new one — so only the last keystroke's timeout ever survives to fire, 400ms after the user stops typing.

**Follow-up:** Why not just debounce inside the `onChange` handler with a `useRef`-held timer instead of `useEffect`?
*Short answer:* Both work; the `useEffect` version is more declarative (the debounce is a function of "query changed"), while a ref-based version in the handler avoids one extra render-triggered effect run — a `useRef` timer is marginally more common in production debounce-hook implementations.

---

## 3. Fetching data from an API on mount

**Problem:** Load a list of users when the component mounts, with loading/error states.

```jsx
function UserList() {
  const [state, setState] = useState({ status: 'loading', data: null, error: null });

  useEffect(() => {
    let cancelled = false;
    fetch('/api/users')
      .then((res) => {
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        return res.json();
      })
      .then((data) => !cancelled && setState({ status: 'success', data, error: null }))
      .catch((error) => !cancelled && setState({ status: 'error', data: null, error }));
    return () => { cancelled = true; };
  }, []);

  if (state.status === 'loading') return <Spinner />;
  if (state.status === 'error') return <p>Error: {state.error.message}</p>;
  return <ul>{state.data.map((u) => <li key={u.id}>{u.name}</li>)}</ul>;
}
```

**Why:** The `cancelled` flag prevents a "set state on an unmounted component" scenario — if the component unmounts before the fetch resolves, the cleanup flips `cancelled` and the stale response is discarded instead of calling `setState` on a dead component.

**Follow-up:** Why use one `status` field instead of separate `loading`/`error`/`data` booleans/values?
*Short answer:* Separate booleans can represent impossible states simultaneously (e.g., `loading: true, error: 'x'` at once) — a single `status` enum makes invalid combinations structurally impossible.

---

## 4. Dependent (cascading) dropdowns

**Problem:** A country dropdown and a city dropdown, where selecting a country resets and repopulates the city options.

```jsx
function CascadingSelect() {
  const [country, setCountry] = useState('');
  const [city, setCity] = useState('');
  const cities = country ? CITIES_BY_COUNTRY[country] : [];

  const handleCountryChange = (e) => {
    setCountry(e.target.value);
    setCity(''); // reset dependent field
  };

  return (
    <>
      <select value={country} onChange={handleCountryChange}>
        <option value="">Select country</option>
        {Object.keys(CITIES_BY_COUNTRY).map((c) => <option key={c} value={c}>{c}</option>)}
      </select>
      <select value={city} onChange={(e) => setCity(e.target.value)} disabled={!country}>
        <option value="">Select city</option>
        {cities.map((c) => <option key={c} value={c}>{c}</option>)}
      </select>
    </>
  );
}
```

**Why:** `cities` is derived directly during render from `country` rather than stored in its own `useEffect`-synced state — avoiding an unnecessary effect and a render-then-fix-up cycle. The explicit `setCity('')` in the country handler is the key detail: without it, an old city value could persist against a new country's city list.

**Follow-up:** Why compute `cities` inline instead of storing it in a `useEffect`+`useState` pair?
*Short answer:* It's a pure derivation from existing state (`country`) — storing it separately would just be state that can go out of sync with `country`, requiring an effect to keep them aligned for no benefit over computing it directly during render.

---

## 5. Rendering trusted HTML with `dangerouslySetInnerHTML`

**Problem:** Render server-provided rich-text HTML content safely.

```jsx
import DOMPurify from 'dompurify';

function RichText({ html }) {
  const clean = DOMPurify.sanitize(html);
  return <div dangerouslySetInnerHTML={{ __html: clean }} />;
}
```

**Why:** React escapes strings by default specifically to prevent XSS — `dangerouslySetInnerHTML` opts out of that protection, so the name is a deliberate warning label. Sanitizing with a library like DOMPurify before injecting is non-negotiable if the HTML source isn't 100% trusted (and "our own backend" still counts as untrusted if it round-trips user-generated content).

**Follow-up:** What actually breaks if you skip sanitization and the HTML source is user-generated?
*Short answer:* A malicious user could submit content containing `<script>` or event-handler attributes that execute in another user's browser session when rendered — a stored XSS vulnerability capable of stealing session tokens or performing actions as that user.

---

## 6. Updating an array in state (add/remove/edit items immutably)

**Problem:** A todo list where items can be added, toggled, and removed — without mutating state directly.

```jsx
function TodoList() {
  const [todos, setTodos] = useState([]);

  const addTodo = (text) =>
    setTodos((prev) => [...prev, { id: crypto.randomUUID(), text, done: false }]);

  const toggleTodo = (id) =>
    setTodos((prev) => prev.map((t) => (t.id === id ? { ...t, done: !t.done } : t)));

  const removeTodo = (id) =>
    setTodos((prev) => prev.filter((t) => t.id !== id));

  return (/* render using addTodo/toggleTodo/removeTodo */ null);
}
```

**Why:** `push`, direct index assignment, or `splice` mutate the existing array in place — React compares state by reference, so a mutated-but-same-reference array looks "unchanged" and React may skip the re-render entirely. Every update here creates a brand-new array/object, giving React a new reference to detect and re-render on.

**Follow-up:** What would actually go wrong (concretely) if `toggleTodo` used `todos[i].done = !todos[i].done` then `setTodos(todos)`?
*Short answer:* `setTodos(todos)` passes the same array reference back, so React's reference-equality check sees no change and may bail out of re-rendering, leaving the UI stale even though the underlying data mutated.

---

## 7. Enabling/focusing a sibling input from another component

**Problem:** A "Continue" button that becomes enabled, and auto-focuses, only after a checkbox is checked.

```jsx
function Form() {
  const [agreed, setAgreed] = useState(false);
  const buttonRef = useRef(null);

  useEffect(() => {
    if (agreed) buttonRef.current?.focus();
  }, [agreed]);

  return (
    <>
      <label>
        <input type="checkbox" checked={agreed} onChange={(e) => setAgreed(e.target.checked)} />
        I agree
      </label>
      <button ref={buttonRef} disabled={!agreed}>Continue</button>
    </>
  );
}
```

**Why:** The enable/disable state is derived declaratively (`disabled={!agreed}`), but focusing is an imperative DOM action that has no declarative prop equivalent — that's exactly the class of thing `useRef` + an effect is for. The effect only fires the imperative focus when `agreed` actually flips.

**Follow-up:** Why is `disabled={!agreed}` handled declaratively but focus handled imperatively via ref?
*Short answer:* `disabled` is just a DOM attribute React can set directly as a function of state; focus is a one-time imperative *action* (not a persistent attribute) — there's no JSX prop for "make this focused," so it has to go through the imperative DOM API via a ref.

---

## 8. Countdown timer component

**Problem:** A component that counts down from N seconds and stops at 0.

```jsx
function Countdown({ seconds }) {
  const [remaining, setRemaining] = useState(seconds);

  useEffect(() => {
    if (remaining <= 0) return;
    const id = setInterval(() => setRemaining((r) => r - 1), 1000);
    return () => clearInterval(id);
  }, [remaining]);

  return <p>{remaining}s remaining</p>;
}
```

**Why:** Using the functional updater (`r => r - 1`) means the interval callback never closes over a stale `remaining` — but note this version re-creates the interval every second since `remaining` is a dependency. A tighter version sets up a single `setInterval` once (`[]` deps) and relies purely on the functional updater, stopping via a separate check.

**Follow-up:** How would you rewrite this to only ever create *one* `setInterval` for the whole countdown instead of one per tick?
*Short answer:* Run the effect with an empty dependency array, use `setRemaining(r => (r <= 1 ? (clearInterval(id), 0) : r - 1))` inside the single interval, and clean up on unmount — the interval is created once and self-terminates by clearing itself when it reaches zero.

---

## 9. Search/filter a list client-side

**Problem:** Filter a rendered list of items as the user types into a search box, case-insensitively.

```jsx
function FilterableList({ items }) {
  const [query, setQuery] = useState('');

  const filtered = useMemo(
    () => items.filter((item) => item.name.toLowerCase().includes(query.toLowerCase())),
    [items, query]
  );

  return (
    <>
      <input value={query} onChange={(e) => setQuery(e.target.value)} placeholder="Search..." />
      <ul>{filtered.map((item) => <li key={item.id}>{item.name}</li>)}</ul>
    </>
  );
}
```

**Why:** `useMemo` avoids re-filtering the full list on every unrelated re-render (though it will still refilter on every keystroke, which is expected and correct — that's the whole point). For genuinely large lists (thousands of items), this is a candidate for debouncing the filter itself, not just memoizing it.

**Follow-up:** At what point does client-side filtering stop being viable, and what's the alternative?
*Short answer:* Once the dataset is too large to hold/filter client-side performantly (tens of thousands+ rows) or is paginated from the server, filtering has to move server-side — the client sends the query as a parameter and renders whatever page of results comes back.

---

## 10. Radio button group with controlled selection

**Problem:** Render a group of radio buttons where only one can be selected, reflecting state.

```jsx
function RadioGroup({ options, value, onChange }) {
  return (
    <>
      {options.map((opt) => (
        <label key={opt.value}>
          <input
            type="radio"
            name="radio-group"
            value={opt.value}
            checked={value === opt.value}
            onChange={() => onChange(opt.value)}
          />
          {opt.label}
        </label>
      ))}
    </>
  );
}
```

**Why:** All radios sharing the same `name` is what gives the browser native single-selection behavior; `checked={value === opt.value}` is what makes each one controlled by React state rather than the browser's own internal radio-group tracking, so the parent's `value` stays the single source of truth.

**Follow-up:** What breaks if each radio in the group has a different `name` attribute?
*Short answer:* The browser treats them as unrelated groups, so multiple radios can appear selected simultaneously since native mutual-exclusivity is scoped by shared `name`, not by shared React state alone.

---

## 11. Class-based error boundary (still the only way to write one)

**Problem:** Catch a rendering error in a subtree and show a fallback instead of crashing the app.

```jsx
class ErrorBoundary extends React.Component {
  state = { hasError: false };

  static getDerivedStateFromError() {
    return { hasError: true };
  }

  componentDidCatch(error, info) {
    logErrorToService(error, info);
  }

  render() {
    if (this.state.hasError) return this.props.fallback ?? <p>Something went wrong.</p>;
    return this.props.children;
  }
}

// usage: <ErrorBoundary fallback={<p>Oops</p>}><RiskyWidget /></ErrorBoundary>
```

**Why:** As covered in `react-core-concepts.md` Q12, there's no hook-based equivalent — `getDerivedStateFromError`/`componentDidCatch` are class-only lifecycle hooks into React's rendering error path.

**Follow-up:** Why does the fallback come from `props.fallback` rather than being hard-coded inside the boundary?
*Short answer:* Making it a prop lets the same reusable `ErrorBoundary` component render a context-appropriate fallback for each subtree it wraps, instead of one generic message everywhere it's used.

---

## 12. Counter with `useState` vs `useReducer`

**Problem:** Same counter component, implemented both ways, to compare.

```jsx
// useState version
function CounterState() {
  const [count, setCount] = useState(0);
  return (
    <>
      <button onClick={() => setCount((c) => c + 1)}>+</button>
      <span>{count}</span>
      <button onClick={() => setCount((c) => c - 1)}>-</button>
      <button onClick={() => setCount(0)}>Reset</button>
    </>
  );
}

// useReducer version
function reducer(state, action) {
  switch (action.type) {
    case 'increment': return { count: state.count + 1 };
    case 'decrement': return { count: state.count - 1 };
    case 'reset': return { count: 0 };
    default: throw new Error(`Unknown action: ${action.type}`);
  }
}

function CounterReducer() {
  const [state, dispatch] = useReducer(reducer, { count: 0 });
  return (
    <>
      <button onClick={() => dispatch({ type: 'increment' })}>+</button>
      <span>{state.count}</span>
      <button onClick={() => dispatch({ type: 'decrement' })}>-</button>
      <button onClick={() => dispatch({ type: 'reset' })}>Reset</button>
    </>
  );
}
```

**Why:** For a single number, `useState` is simpler and idiomatic — this pair exists purely to make the mechanical difference concrete: `useReducer` centralizes the transition logic in one testable function, at the cost of more boilerplate for a case this simple.

**Follow-up:** At what point would you migrate this from `useState` to `useReducer` in a real app?
*Short answer:* Once the counter gains related state that must change together in response to the same action (e.g., `count`, `step`, `history`, `min`/`max` clamping all reacting to one "increment" event) — a single state value with a single setter doesn't earn `useReducer`'s overhead.

---

## 13. Forcing a re-render (an escape hatch, used sparingly)

**Problem:** A rare case where you need to force a component to re-render without any state value actually changing (e.g., after mutating a ref-held object).

```jsx
function useForceUpdate() {
  const [, setTick] = useState(0);
  return useCallback(() => setTick((t) => t + 1), []);
}

function Widget() {
  const dataRef = useRef({ value: 1 });
  const forceUpdate = useForceUpdate();

  const mutateAndRerender = () => {
    dataRef.current.value += 1; // mutate outside React state
    forceUpdate(); // tell React to re-render anyway
  };

  return <button onClick={mutateAndRerender}>{dataRef.current.value}</button>;
}
```

**Why:** This exists as an escape hatch for interop with imperative/non-React data sources (e.g., a third-party library instance held in a ref) — it's a code smell in ordinary app code, where the mutated value should almost always just be `useState` instead.

**Follow-up:** Why is this considered an anti-pattern for typical application state?
*Short answer:* It bypasses React's whole state-change detection model — the "state" lives outside anything React tracks, so nothing (memoization, effect deps, DevTools) can reason about when or why it changed except by trusting every call site to remember `forceUpdate()`.

---

## 14. `useCallback` to prevent unnecessary child re-renders

**Problem:** A parent renders an expensive memoized list item component; clicking anywhere in the parent shouldn't re-render list items unnecessarily.

```jsx
const ListItem = React.memo(function ListItem({ item, onSelect }) {
  console.log('rendering', item.id);
  return <li onClick={() => onSelect(item.id)}>{item.name}</li>;
});

function List({ items }) {
  const [selectedId, setSelectedId] = useState(null);

  const handleSelect = useCallback((id) => setSelectedId(id), []);

  return (
    <ul>
      {items.map((item) => (
        <ListItem key={item.id} item={item} onSelect={handleSelect} />
      ))}
    </ul>
  );
}
```

**Why:** Without `useCallback`, `handleSelect` is a new function every render of `List`, which defeats `ListItem`'s `React.memo` since the `onSelect` prop reference changes every time even though the function's behavior is identical — `ListItem` would re-render on every parent render regardless of whether `item` changed.

**Follow-up:** If `ListItem` weren't wrapped in `React.memo`, would `useCallback` on `handleSelect` still be worth it?
*Short answer:* No — without memoization on the receiving component, it re-renders on every parent render regardless of prop reference stability, so the stable callback reference has nothing to protect.

---

## 15. Theme switcher via Context

**Problem:** A light/dark theme toggle accessible from any component without prop drilling.

```jsx
const ThemeContext = createContext(null);

function ThemeProvider({ children }) {
  const [theme, setTheme] = useState('light');
  const toggleTheme = useCallback(() => setTheme((t) => (t === 'light' ? 'dark' : 'light')), []);
  const value = useMemo(() => ({ theme, toggleTheme }), [theme, toggleTheme]);
  return <ThemeContext.Provider value={value}>{children}</ThemeContext.Provider>;
}

function useTheme() {
  const ctx = useContext(ThemeContext);
  if (!ctx) throw new Error('useTheme must be used within a ThemeProvider');
  return ctx;
}

function ThemeToggleButton() {
  const { theme, toggleTheme } = useTheme();
  return <button onClick={toggleTheme}>Current: {theme}</button>;
}
```

**Why:** Wrapping the context value in `useMemo` prevents a fresh `{theme, toggleTheme}` object on every `ThemeProvider` render from invalidating every consumer even when `theme` itself didn't change. The `useTheme` custom hook wrapping `useContext` gives a clear runtime error if someone uses it outside the provider, instead of a confusing `null` destructure crash.

**Follow-up:** Why throw inside `useTheme` instead of just letting consumers handle a possibly-`null` context value?
*Short answer:* A loud, specific error at the exact point of misuse ("must be used within a ThemeProvider") is far easier to debug than a generic `Cannot read property 'theme' of null` surfacing somewhere downstream in a consumer.

---

## 16. Custom data-fetching hook (reusable across components)

**Problem:** Extract the fetch-with-loading/error pattern from Q3 into a reusable hook.

```jsx
function useFetch(url) {
  const [state, setState] = useState({ status: 'loading', data: null, error: null });

  useEffect(() => {
    let cancelled = false;
    setState({ status: 'loading', data: null, error: null });
    fetch(url)
      .then((res) => {
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        return res.json();
      })
      .then((data) => !cancelled && setState({ status: 'success', data, error: null }))
      .catch((error) => !cancelled && setState({ status: 'error', data: null, error }));
    return () => { cancelled = true; };
  }, [url]);

  return state;
}

// usage: const { status, data, error } = useFetch('/api/users');
```

**Why:** This is the payoff of custom hooks over the HOC pattern (see `react-core-concepts.md` Q13) — any component can call `useFetch(url)` and get independent loading state, with zero extra component nesting in the tree.

**Follow-up:** What's missing from this hook for it to be production-grade (vs a library like React Query)?
*Short answer:* Caching/deduping identical in-flight requests across components, retry/backoff logic, stale-while-revalidate refetching, and request cancellation via `AbortController` instead of just ignoring late responses — this is exactly the gap libraries like React Query or SWR fill.

---

## 17. File upload with progress

**Problem:** Upload a selected file and show upload progress.

```jsx
function FileUploader() {
  const [progress, setProgress] = useState(0);
  const [status, setStatus] = useState('idle');

  const handleFile = (e) => {
    const file = e.target.files[0];
    if (!file) return;
    setStatus('uploading');

    const xhr = new XMLHttpRequest();
    xhr.upload.onprogress = (event) => {
      if (event.lengthComputable) setProgress(Math.round((event.loaded / event.total) * 100));
    };
    xhr.onload = () => setStatus(xhr.status === 200 ? 'done' : 'error');
    xhr.onerror = () => setStatus('error');

    const formData = new FormData();
    formData.append('file', file);
    xhr.open('POST', '/api/upload');
    xhr.send(formData);
  };

  return (
    <>
      <input type="file" onChange={handleFile} />
      {status === 'uploading' && <progress value={progress} max={100} />}
      {status === 'done' && <p>Upload complete</p>}
      {status === 'error' && <p>Upload failed</p>}
    </>
  );
}
```

**Why:** `fetch` still has no native upload-progress event as of current browser support, which is why this reaches for `XMLHttpRequest`'s `upload.onprogress` instead — a common "why not just use fetch" interview gotcha.

**Follow-up:** Why can't this be done with `fetch` and its `ReadableStream` body instead of `XMLHttpRequest`?
*Short answer:* `fetch` exposes streaming for the *response* body but has no standardized event for *upload* progress on the request body across browsers, so `XMLHttpRequest`'s `upload.onprogress` remains the practical choice for upload progress specifically.

---

## 18. Cancelling an in-flight request with `AbortController`

**Problem:** If the user changes a search query before the previous request resolves, cancel the stale request instead of racing it.

```jsx
function useSearch(query) {
  const [results, setResults] = useState([]);

  useEffect(() => {
    if (!query) { setResults([]); return; }
    const controller = new AbortController();

    fetch(`/api/search?q=${encodeURIComponent(query)}`, { signal: controller.signal })
      .then((res) => res.json())
      .then(setResults)
      .catch((err) => {
        if (err.name !== 'AbortError') console.error(err);
      });

    return () => controller.abort();
  }, [query]);

  return results;
}
```

**Why:** This is the more complete version of the "ignore stale response" pattern from Q3/Q16 — instead of just discarding a late response client-side, `AbortController` actually cancels the underlying network request, saving bandwidth and server load, and the `AbortError` is explicitly filtered out of error handling since it's an expected outcome, not a real failure.

**Follow-up:** Why check `err.name !== 'AbortError'` before logging, instead of logging every caught error?
*Short answer:* Calling `.abort()` deliberately rejects the fetch promise with an `AbortError` as expected, intentional behavior — treating it as a real error would log noise for every routine cancellation instead of only genuine failures.
