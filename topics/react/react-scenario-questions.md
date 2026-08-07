# React Scenario / Practical Coding Questions

## Metadata

- Difficulty: Intermediate
- Experience Level: 3–6 years
- Last Updated: 2026-08-07
- Source: Original implementations + web-researched question patterns. Companion to `react-core-concepts.md` (theory). Full citations: `resources/curated-resources.md`.

---

## Q1. Child updates parent state

### Problem

Parent renders a child input; the parent should receive the new value on change.

```jsx
function Parent() {
  const [value, setValue] = useState('');
  return (
    <>
      <Child onValueChange={setValue} />
      <p>Parent sees: {value}</p>
    </>
  );
}
function Child({ onValueChange }) {
  return <input onChange={(e) => onValueChange(e.target.value)} />;
}
```

### Why

Data down as props, events up as callbacks — the whole unidirectional flow model. The child never touches parent state directly.

### Follow-up

- How would two siblings share this value?
  *Short answer:* The parent passes `value` down to both as a prop alongside the callback — parent state is the single shared source of truth.

---

## Q2. Debounced search input

### Problem

Fire an API call only after the user stops typing for 400ms.

```jsx
function SearchBox({ onSearch }) {
  const [query, setQuery] = useState('');
  useEffect(() => {
    const id = setTimeout(() => { if (query) onSearch(query); }, 400);
    return () => clearTimeout(id);
  }, [query, onSearch]);
  return <input value={query} onChange={(e) => setQuery(e.target.value)} />;
}
```

### Why

Each keystroke re-runs the effect, and cleanup clears the *previous* pending timeout — only the last keystroke's timer survives.

### Follow-up

- Why not debounce in the handler with a `useRef` timer instead?
  *Short answer:* Both work — the effect version is more declarative; a ref-based one avoids an extra effect run and is more common in production debounce hooks.

---

## Q3. Fetch on mount with loading/error states

### Problem

Load a list on mount, handling loading and error.

```jsx
function UserList() {
  const [state, setState] = useState({ status: 'loading', data: null, error: null });
  useEffect(() => {
    let cancelled = false;
    fetch('/api/users')
      .then((r) => { if (!r.ok) throw new Error(`HTTP ${r.status}`); return r.json(); })
      .then((d) => !cancelled && setState({ status: 'success', data: d, error: null }))
      .catch((e) => !cancelled && setState({ status: 'error', data: null, error: e }));
    return () => { cancelled = true; };
  }, []);
  if (state.status === 'loading') return <Spinner />;
  if (state.status === 'error') return <p>{state.error.message}</p>;
  return <ul>{state.data.map((u) => <li key={u.id}>{u.name}</li>)}</ul>;
}
```

### Why

The `cancelled` flag prevents setting state after unmount. One `status` enum rather than separate booleans makes impossible states (`loading` + `error` together) unrepresentable.

### Follow-up

- Why a `status` enum over separate `loading`/`error`/`data` values?
  *Short answer:* Separate flags can represent impossible combinations simultaneously; a single enum makes invalid states structurally impossible.

---

## Q4. Dependent (cascading) dropdowns

### Problem

Selecting a country resets and repopulates the city dropdown.

```jsx
function CascadingSelect() {
  const [country, setCountry] = useState('');
  const [city, setCity] = useState('');
  const cities = country ? CITIES_BY_COUNTRY[country] : [];
  const handleCountry = (e) => { setCountry(e.target.value); setCity(''); };
  return (
    <>
      <select value={country} onChange={handleCountry}>{/* options */}</select>
      <select value={city} onChange={(e) => setCity(e.target.value)} disabled={!country}>
        {cities.map((c) => <option key={c} value={c}>{c}</option>)}
      </select>
    </>
  );
}
```

### Why

`cities` is derived during render, not stored in state synced by an effect. The explicit `setCity('')` is the key detail — otherwise a stale city persists against a new country.

### Follow-up

- Why derive `cities` inline instead of `useEffect` + `useState`?
  *Short answer:* It's a pure derivation from `country` — storing it separately just creates state that can desync, requiring an effect to fix for no benefit.

---

## Q5. Rendering trusted HTML

### Problem

Render server-provided rich-text HTML.

```jsx
import DOMPurify from 'dompurify';
function RichText({ html }) {
  return <div dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(html) }} />;
}
```

### Why

React escapes strings by default specifically to prevent XSS — this API opts out, hence the warning name. Sanitize unless the source is fully trusted (and "our own backend" isn't, if it stores user content).

### Follow-up

- What breaks concretely without sanitization on user-generated HTML?
  *Short answer:* Stored XSS — injected `<script>` or event-handler attributes execute in another user's session, enabling token theft or actions as that user.

---

## Q6. Immutable array updates

### Problem

A todo list supporting add/toggle/remove without mutation.

```jsx
const addTodo = (text) => setTodos((p) => [...p, { id: crypto.randomUUID(), text, done: false }]);
const toggleTodo = (id) => setTodos((p) => p.map((t) => t.id === id ? { ...t, done: !t.done } : t));
const removeTodo = (id) => setTodos((p) => p.filter((t) => t.id !== id));
```

### Why

`push`/index assignment/`splice` mutate in place — React compares by reference, so a mutated same-reference array looks unchanged and the re-render may be skipped.

### Follow-up

- What happens with `todos[i].done = !todos[i].done; setTodos(todos)`?
  *Short answer:* Same array reference passed back — React's reference check sees no change and may bail out, leaving the UI stale despite the data changing.

---

## Q7. Imperative focus via ref

### Problem

A "Continue" button that enables and auto-focuses once a checkbox is checked.

```jsx
function Form() {
  const [agreed, setAgreed] = useState(false);
  const buttonRef = useRef(null);
  useEffect(() => { if (agreed) buttonRef.current?.focus(); }, [agreed]);
  return (
    <>
      <input type="checkbox" checked={agreed} onChange={(e) => setAgreed(e.target.checked)} />
      <button ref={buttonRef} disabled={!agreed}>Continue</button>
    </>
  );
}
```

### Why

`disabled` is declarative (a function of state); focus is a one-time imperative action with no JSX equivalent — exactly what refs plus an effect are for.

### Follow-up

- Why is `disabled` declarative but focus imperative?
  *Short answer:* `disabled` is a persistent attribute React can set from state; focus is a one-time action with no prop representation, so it needs the imperative DOM API.

---

## Q8. Countdown timer

### Problem

Count down from N seconds, stopping at 0.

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

### Why

The functional updater avoids a stale closure over `remaining`. Note this version recreates the interval each tick since `remaining` is a dependency.

### Follow-up

- How would you create only *one* interval for the whole countdown?
  *Short answer:* Empty dependency array with a single interval that self-clears when it reaches zero, relying purely on the functional updater.

---

## Q9. Client-side search filter

### Problem

Filter a list as the user types, case-insensitively.

```jsx
const filtered = useMemo(
  () => items.filter((i) => i.name.toLowerCase().includes(query.toLowerCase())),
  [items, query]
);
```

### Why

`useMemo` avoids re-filtering on unrelated re-renders (it still refilters per keystroke, which is correct). For very large lists, debounce the filter too — memoization alone won't help.

### Follow-up

- When does client-side filtering stop being viable?
  *Short answer:* Once the dataset is too large to hold/filter performantly (tens of thousands+) or is server-paginated — then filtering moves server-side.

---

## Q10. Controlled radio group

### Problem

Render radios where only one can be selected, driven by state.

```jsx
function RadioGroup({ options, value, onChange }) {
  return options.map((opt) => (
    <label key={opt.value}>
      <input type="radio" name="group" value={opt.value}
        checked={value === opt.value} onChange={() => onChange(opt.value)} />
      {opt.label}
    </label>
  ));
}
```

### Why

Shared `name` gives native single-selection; `checked={value === opt.value}` makes React the source of truth rather than the browser's internal group tracking.

### Follow-up

- What breaks if each radio has a different `name`?
  *Short answer:* The browser treats them as unrelated groups, so multiple can appear selected — native mutual exclusivity is scoped by shared `name`.

---

## Q11. Class-based error boundary

### Problem

Catch a render error in a subtree and show a fallback.

```jsx
class ErrorBoundary extends React.Component {
  state = { hasError: false };
  static getDerivedStateFromError() { return { hasError: true }; }
  componentDidCatch(error, info) { logErrorToService(error, info); }
  render() {
    if (this.state.hasError) return this.props.fallback ?? <p>Something went wrong.</p>;
    return this.props.children;
  }
}
```

### Why

Still the only way to write one — no hook equivalent (see `react-core-concepts.md` Q12).

### Follow-up

- Why take the fallback as a prop rather than hardcoding it?
  *Short answer:* One reusable boundary can render a context-appropriate fallback per subtree instead of one generic message everywhere.

---

## Q12. Counter: `useState` vs. `useReducer`

### Problem

Same counter both ways, to compare.

```jsx
// useState
const [count, setCount] = useState(0);
// +: setCount(c => c + 1)   -: setCount(c => c - 1)   reset: setCount(0)

// useReducer
function reducer(state, action) {
  switch (action.type) {
    case 'increment': return { count: state.count + 1 };
    case 'decrement': return { count: state.count - 1 };
    case 'reset': return { count: 0 };
    default: throw new Error(`Unknown: ${action.type}`);
  }
}
const [state, dispatch] = useReducer(reducer, { count: 0 });
```

### Why

For one number `useState` is correct — this pair exists to make the mechanical difference concrete, not to recommend the reducer here.

### Follow-up

- When would you actually migrate this to `useReducer`?
  *Short answer:* Once related state must change together on the same action (count + step + history + clamping) — one value with one setter doesn't earn the overhead.

---

## Q13. Force re-render (escape hatch)

### Problem

Re-render after mutating a ref-held object from a non-React source.

```jsx
function useForceUpdate() {
  const [, setTick] = useState(0);
  return useCallback(() => setTick((t) => t + 1), []);
}
```

### Why

An interop escape hatch for imperative third-party instances held in refs. A code smell in ordinary app code, where the value should just be state.

### Follow-up

- Why is this an anti-pattern for normal state?
  *Short answer:* The "state" lives outside anything React tracks, so memoization, effect deps, and DevTools can't reason about it — every call site must remember to force the update.

---

## Q14. `useCallback` + `React.memo`

### Problem

Prevent memoized list items re-rendering on every parent render.

```jsx
const ListItem = React.memo(function ListItem({ item, onSelect }) {
  return <li onClick={() => onSelect(item.id)}>{item.name}</li>;
});

function List({ items }) {
  const [selectedId, setSelectedId] = useState(null);
  const handleSelect = useCallback((id) => setSelectedId(id), []);
  return <ul>{items.map((i) => <ListItem key={i.id} item={i} onSelect={handleSelect} />)}</ul>;
}
```

### Why

Without `useCallback`, `handleSelect` is a new reference each render, defeating `React.memo` even though behavior is identical.

### Follow-up

- Worth it if `ListItem` weren't memoized?
  *Short answer:* No — an unmemoized child re-renders on every parent render regardless, so the stable reference protects nothing.

---

## Q15. Theme switcher via Context

### Problem

A light/dark toggle accessible anywhere without prop drilling.

```jsx
function ThemeProvider({ children }) {
  const [theme, setTheme] = useState('light');
  const toggleTheme = useCallback(() => setTheme((t) => t === 'light' ? 'dark' : 'light'), []);
  const value = useMemo(() => ({ theme, toggleTheme }), [theme, toggleTheme]);
  return <ThemeContext.Provider value={value}>{children}</ThemeContext.Provider>;
}
function useTheme() {
  const ctx = useContext(ThemeContext);
  if (!ctx) throw new Error('useTheme must be used within a ThemeProvider');
  return ctx;
}
```

### Why

`useMemo` on the value prevents a fresh object invalidating every consumer on unrelated provider re-renders. The custom hook throws a specific error instead of a confusing null destructure.

### Follow-up

- Why throw in `useTheme` instead of returning null?
  *Short answer:* A loud error at the point of misuse is far easier to debug than a generic "cannot read property of null" surfacing downstream.

---

## Q16. Custom `useFetch` hook

### Problem

Extract Q3's pattern into a reusable hook.

```jsx
function useFetch(url) {
  const [state, setState] = useState({ status: 'loading', data: null, error: null });
  useEffect(() => {
    let cancelled = false;
    setState({ status: 'loading', data: null, error: null });
    fetch(url)
      .then((r) => { if (!r.ok) throw new Error(`HTTP ${r.status}`); return r.json(); })
      .then((d) => !cancelled && setState({ status: 'success', data: d, error: null }))
      .catch((e) => !cancelled && setState({ status: 'error', data: null, error: e }));
    return () => { cancelled = true; };
  }, [url]);
  return state;
}
```

### Why

The payoff of custom hooks over HOCs — any component gets independent loading state with zero extra tree nesting.

### Follow-up

- What's missing versus React Query?
  *Short answer:* Caching, in-flight request dedup, retry/backoff, stale-while-revalidate, and real cancellation via `AbortController` — exactly the gap those libraries fill.

---

## Q17. File upload with progress

### Problem

Upload a selected file and show progress.

```jsx
const xhr = new XMLHttpRequest();
xhr.upload.onprogress = (e) => {
  if (e.lengthComputable) setProgress(Math.round((e.loaded / e.total) * 100));
};
xhr.onload = () => setStatus(xhr.status === 200 ? 'done' : 'error');
const formData = new FormData();
formData.append('file', file);
xhr.open('POST', '/api/upload');
xhr.send(formData);
```

### Why

`fetch` still has no cross-browser upload-progress event — a common "why not just use fetch" gotcha.

### Follow-up

- Why can't `fetch` do this?
  *Short answer:* It exposes streaming for the *response* body but has no standardized upload-progress event for the request body across browsers.

---

## Q18. Cancelling with `AbortController`

### Problem

Cancel a stale search request when the query changes.

```jsx
useEffect(() => {
  if (!query) { setResults([]); return; }
  const controller = new AbortController();
  fetch(`/api/search?q=${encodeURIComponent(query)}`, { signal: controller.signal })
    .then((r) => r.json())
    .then(setResults)
    .catch((err) => { if (err.name !== 'AbortError') console.error(err); });
  return () => controller.abort();
}, [query]);
```

### Why

Stronger than Q3's "ignore stale response" — this actually cancels the network request, saving bandwidth and server load. `AbortError` is filtered out because it's expected, not a failure.

### Follow-up

- Why filter `AbortError` before logging?
  *Short answer:* `.abort()` deliberately rejects with it as intended behavior — logging it would produce noise on every routine cancellation.
