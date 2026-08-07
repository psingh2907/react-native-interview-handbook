# React Scenarios — Question Bank

## Metadata

- Difficulty: Intermediate
- Experience Level: 2–6 years
- Last Updated: 2026-08-07
- Format: Scenario → code → one-line why. Deeper treatments of the most-asked live in `topics/react/react-scenario-questions.md`.
- Purpose: The "build this component right now" round.

---

## Q1. Pass data from parent to child

```jsx
function Parent() { return <Child message="Hello" count={5} />; }
function Child({ message, count }) { return <p>{message} {count}</p>; }
```
Props flow down. Destructure in the signature for readability.

---

## Q2. Pass data from child to parent

```jsx
function Parent() {
  const [val, setVal] = useState('');
  return <Child onChange={setVal} />;
}
function Child({ onChange }) {
  return <input onChange={(e) => onChange(e.target.value)} />;
}
```
Events travel up via callback props — the child never touches parent state.

---

## Q3. Share data between siblings

```jsx
function Parent() {
  const [shared, setShared] = useState('');
  return <><SiblingA onUpdate={setShared} /><SiblingB value={shared} /></>;
}
```
Lift state to the common ancestor — the single source of truth.

---

## Q4. Debounce a search input

```jsx
const [query, setQuery] = useState('');
useEffect(() => {
  const id = setTimeout(() => query && onSearch(query), 400);
  return () => clearTimeout(id);
}, [query]);
```
Cleanup clears the previous timer, so only the last keystroke's fires.

---

## Q5. Fetch data on mount

```jsx
useEffect(() => {
  let cancelled = false;
  fetch('/api/data').then(r => r.json())
    .then(d => !cancelled && setData(d));
  return () => { cancelled = true; };
}, []);
```
The flag prevents setting state after unmount.

---

## Q6. Fetch when a prop changes

```jsx
useEffect(() => {
  const controller = new AbortController();
  fetch(`/api/user/${userId}`, { signal: controller.signal })
    .then(r => r.json()).then(setUser)
    .catch(e => { if (e.name !== 'AbortError') setError(e); });
  return () => controller.abort();
}, [userId]);
```
Aborting cancels the stale request when `userId` changes mid-flight.

---

## Q7. Dependent dropdowns

```jsx
const [country, setCountry] = useState('');
const [city, setCity] = useState('');
const cities = country ? CITIES[country] : [];
const onCountry = (e) => { setCountry(e.target.value); setCity(''); };
```
Derive `cities` during render; explicitly reset the dependent field.

---

## Q8. Render HTML from a string

```jsx
import DOMPurify from 'dompurify';
<div dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(html) }} />
```
React escapes by default to prevent XSS — sanitize before opting out.

---

## Q9. Add/remove items from an array in state

```jsx
const add = (item) => setItems(p => [...p, item]);
const remove = (id) => setItems(p => p.filter(i => i.id !== id));
const update = (id, patch) => setItems(p => p.map(i => i.id === id ? {...i, ...patch} : i));
```
Always create a new array — mutation keeps the same reference and may skip the re-render.

---

## Q10. Update a nested object in state

```jsx
setUser(p => ({ ...p, address: { ...p.address, city: 'Delhi' } }));
```
Spread every level you're changing — a shallow spread alone shares nested references.

---

## Q11. Toggle a boolean

```jsx
const [open, setOpen] = useState(false);
const toggle = () => setOpen(o => !o);
```
Functional updater avoids stale-closure bugs in rapid succession.

---

## Q12. Focus an input on mount

```jsx
const ref = useRef(null);
useEffect(() => { ref.current?.focus(); }, []);
return <input ref={ref} />;
```
Focus is imperative — no declarative prop exists for it.

---

## Q13. Focus a child input from the parent

```jsx
const Child = forwardRef((props, ref) => <input ref={ref} {...props} />);
function Parent() {
  const ref = useRef(null);
  return <><Child ref={ref} /><button onClick={() => ref.current.focus()}>Focus</button></>;
}
```
`forwardRef` is required — `ref` isn't a normal prop.

---

## Q14. Enable/disable a child input from the parent

```jsx
const [enabled, setEnabled] = useState(false);
<Child disabled={!enabled} />
```
Purely declarative — pass state down as a prop, no ref needed.

---

## Q15. Character countdown for a textarea

```jsx
const MAX = 200;
const [text, setText] = useState('');
<textarea value={text} maxLength={MAX} onChange={(e) => setText(e.target.value)} />
<span>{MAX - text.length} characters left</span>
```
Derive the count from state; don't store it separately.

---

## Q16. Search/filter a list

```jsx
const filtered = useMemo(
  () => items.filter(i => i.name.toLowerCase().includes(q.toLowerCase())),
  [items, q]
);
```
Derive during render, memoized — never store filtered results in state.

---

## Q17. Radio buttons showing the selection

```jsx
{options.map(o => (
  <label key={o.value}>
    <input type="radio" name="g" checked={value === o.value}
      onChange={() => setValue(o.value)} />{o.label}
  </label>
))}
<p>Selected: {value}</p>
```
Shared `name` gives native exclusivity; `checked` makes React the source of truth.

---

## Q18. Show the dropdown selection in a textbox

```jsx
const [selected, setSelected] = useState('');
<select value={selected} onChange={(e) => setSelected(e.target.value)}>...</select>
<input value={selected} readOnly />
```
Both read the same state — that's the whole mechanism.

---

## Q19. Counter with `useState`

```jsx
const [n, setN] = useState(0);
<button onClick={() => setN(c => c + 1)}>+</button>
<button onClick={() => setN(c => c - 1)}>-</button>
<button onClick={() => setN(0)}>Reset</button>
```

---

## Q20. Counter with `useReducer`

```jsx
const reducer = (s, a) => {
  switch (a.type) {
    case 'inc': return { n: s.n + 1 };
    case 'dec': return { n: s.n - 1 };
    case 'reset': return { n: 0 };
    default: throw new Error();
  }
};
const [state, dispatch] = useReducer(reducer, { n: 0 });
```
Centralizes transitions in one testable pure function.

---

## Q21. Error boundary

```jsx
class ErrorBoundary extends React.Component {
  state = { hasError: false };
  static getDerivedStateFromError() { return { hasError: true }; }
  componentDidCatch(e, info) { logError(e, info); }
  render() { return this.state.hasError ? this.props.fallback : this.props.children; }
}
```
Class-only — there's no hook equivalent.

---

## Q22. Detect a re-render

```jsx
const renders = useRef(0);
renders.current += 1;
console.log('Render #', renders.current);
```
A ref increments without causing another render — a `useState` counter would loop.

---

## Q23. Force a re-render

```jsx
const [, forceUpdate] = useReducer(x => x + 1, 0);
```
Escape hatch for imperative interop. A code smell in normal app code.

---

## Q24. Optimize with `useCallback` + `React.memo`

```jsx
const Row = React.memo(({ item, onSelect }) => <li onClick={() => onSelect(item.id)}>{item.name}</li>);
const onSelect = useCallback((id) => setSelected(id), []);
```
Without `useCallback` the new function reference defeats `memo` every render.

---

## Q25. Theme switcher with Context

```jsx
const ThemeCtx = createContext();
function ThemeProvider({ children }) {
  const [theme, setTheme] = useState('light');
  const value = useMemo(() => ({ theme, setTheme }), [theme]);
  return <ThemeCtx.Provider value={value}>{children}</ThemeCtx.Provider>;
}
```
`useMemo` on the value prevents invalidating all consumers on unrelated re-renders.

---

## Q26. Update the document title

```jsx
useEffect(() => { document.title = `${count} items`; }, [count]);
```
A textbook side effect, re-run only when the dependency changes.

---

## Q27. HOC that logs props

```jsx
const withLogging = (Wrapped) => (props) => {
  useEffect(() => { console.log(Wrapped.name, props); }, [props]);
  return <Wrapped {...props} />;
};
```
Cross-cutting behavior without touching the wrapped component.

---

## Q28. Custom data-fetching hook

```jsx
function useFetch(url) {
  const [state, setState] = useState({ loading: true, data: null, error: null });
  useEffect(() => {
    let cancelled = false;
    fetch(url).then(r => r.json())
      .then(d => !cancelled && setState({ loading: false, data: d, error: null }))
      .catch(e => !cancelled && setState({ loading: false, data: null, error: e }));
    return () => { cancelled = true; };
  }, [url]);
  return state;
}
```
Reusable across components with independent state each — the custom-hook payoff.

---

## Q29. Custom `useLocalStorage` hook

```jsx
function useLocalStorage(key, initial) {
  const [value, setValue] = useState(() => {
    try { return JSON.parse(localStorage.getItem(key)) ?? initial; }
    catch { return initial; }
  });
  useEffect(() => { localStorage.setItem(key, JSON.stringify(value)); }, [key, value]);
  return [value, setValue];
}
```
Lazy initializer avoids reading storage on every render; the try/catch handles corrupt data.

---

## Q30. Custom `usePrevious` hook

```jsx
function usePrevious(value) {
  const ref = useRef();
  useEffect(() => { ref.current = value; }, [value]);
  return ref.current;
}
```
The effect runs *after* render, so the ref still holds the previous value during render.

---

## Q31. Custom `useDebounce` hook

```jsx
function useDebounce(value, delay) {
  const [debounced, setDebounced] = useState(value);
  useEffect(() => {
    const t = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(t);
  }, [value, delay]);
  return debounced;
}
```
Debounces the *value* rather than the callback — often cleaner in React.

---

## Q32. File upload

```jsx
const onChange = (e) => {
  const file = e.target.files[0];
  const fd = new FormData();
  fd.append('file', file);
  fetch('/api/upload', { method: 'POST', body: fd });
};
<input type="file" onChange={onChange} />
```
File inputs are always uncontrolled — read from the event, not from state.

---

## Q33. Upload with progress

```jsx
const xhr = new XMLHttpRequest();
xhr.upload.onprogress = (e) => e.lengthComputable && setPct(Math.round(e.loaded/e.total*100));
xhr.open('POST', '/api/upload'); xhr.send(formData);
```
`fetch` has no cross-browser upload-progress event — a common gotcha.

---

## Q34. Cancel a request with `AbortController`

```jsx
const controller = new AbortController();
fetch(url, { signal: controller.signal })
  .catch(e => { if (e.name !== 'AbortError') handle(e); });
// later: controller.abort();
```
Filter `AbortError` — it's expected behavior, not a failure.

---

## Q35. Environment configuration

```jsx
const API = process.env.REACT_APP_API_URL;
```
Build-time substitution, not runtime — and never a place for secrets.

---

## Q36. Conditional rendering patterns

```jsx
{isLoading && <Spinner />}
{error ? <Error /> : <Content />}
{items.length > 0 ? <List /> : <Empty />}
```
Careful with `&&` on numbers — `{count && <X/>}` renders `0` when count is 0. Use `count > 0 &&`.

---

## Q37. Render a list with an empty state

```jsx
{items.length === 0
  ? <p>No items yet</p>
  : items.map(i => <Item key={i.id} {...i} />)}
```
Stable `key` from data, never the index for a mutable list.

---

## Q38. Modal with a Portal

```jsx
createPortal(<div className="modal">{children}</div>, document.getElementById('modal-root'))
```
Escapes parent `overflow: hidden` and stacking contexts while staying in the React tree.

---

## Q39. Close a modal on outside click

```jsx
useEffect(() => {
  const onClick = (e) => { if (!ref.current?.contains(e.target)) onClose(); };
  document.addEventListener('mousedown', onClick);
  return () => document.removeEventListener('mousedown', onClick);
}, [onClose]);
```
Cleanup is mandatory — an un-removed document listener leaks.

---

## Q40. Form with validation

```jsx
const [values, setValues] = useState({ email: '' });
const [errors, setErrors] = useState({});
const validate = () => {
  const e = {};
  if (!/\S+@\S+\.\S+/.test(values.email)) e.email = 'Invalid email';
  setErrors(e);
  return Object.keys(e).length === 0;
};
const onSubmit = (ev) => { ev.preventDefault(); if (validate()) submit(values); };
```
`preventDefault` stops the browser's native form submission.

---

## Q41. Multi-step form (wizard)

```jsx
const [step, setStep] = useState(0);
const [data, setData] = useState({});
const next = (partial) => { setData(d => ({...d, ...partial})); setStep(s => s + 1); };
const steps = [<StepOne onNext={next} />, <StepTwo onNext={next} />];
return steps[step];
```
Accumulate into one object; `useReducer` scales better past a few steps.

---

## Q42. Pagination

```jsx
const [page, setPage] = useState(1);
const pageItems = useMemo(
  () => items.slice((page - 1) * SIZE, page * SIZE),
  [items, page]
);
```
Derive the slice; reset to page 1 whenever filters change or you'll land on an empty page.

---

## Q43. Infinite scroll

```jsx
const observerRef = useCallback((node) => {
  if (!node) return;
  const obs = new IntersectionObserver(([e]) => e.isIntersecting && loadMore());
  obs.observe(node);
  return () => obs.disconnect();
}, [loadMore]);
<div ref={observerRef} />   // sentinel at list bottom
```
A sentinel element plus IntersectionObserver beats scroll-event math.

---

## Q44. Copy to clipboard

```jsx
const copy = async (text) => {
  try { await navigator.clipboard.writeText(text); setCopied(true); }
  catch { /* fallback for older browsers */ }
  setTimeout(() => setCopied(false), 2000);
};
```
The Clipboard API requires a secure context and a user gesture.

---

## Q45. Dark mode with system preference

```jsx
const [mode, setMode] = useState(() =>
  window.matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light');
useEffect(() => {
  const mq = window.matchMedia('(prefers-color-scheme: dark)');
  const onChange = (e) => setMode(e.matches ? 'dark' : 'light');
  mq.addEventListener('change', onChange);
  return () => mq.removeEventListener('change', onChange);
}, []);
```
Respect the OS preference by default, then let the user override it.
