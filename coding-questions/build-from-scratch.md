# "Build It From Scratch" Coding Questions

> **Scope:** The machine-coding staple of senior JS/RN interviews — implement a well-known utility or piece of library internals yourself, live, with no library to lean on. Companion to `topics/javascript/js-coding-problems.md` (DSA-style problems) and `topics/react/react-scenario-questions.md` (React usage patterns) — this file is specifically about *implementing the underlying mechanism* rather than using it.
>
> **Sourcing note:** Grounded in live web research this session on current (2026) frontend/RN interview prep sources, which consistently flag debounce/throttle, `Promise.all`, curry, deep clone, event emitters, LRU-cache-backed memoization, and "implement `useState`" as the recurring machine-coding staples. Implementations below are written fresh for this repo.

---

## 1. Implement `debounce`, including the `leading` and `trailing` edge options

**Problem:** Write a `debounce(fn, delay, options)` that only invokes `fn` after `delay` ms of inactivity, supporting both trailing-edge (default — fire after the pause) and leading-edge (fire immediately on the first call, then ignore subsequent calls until the pause) invocation.

```js
function debounce(fn, delay, { leading = false, trailing = true } = {}) {
  let timeoutId = null;

  return function debounced(...args) {
    const isFirstCall = timeoutId === null;

    if (isFirstCall && leading) {
      fn.apply(this, args);
    }

    clearTimeout(timeoutId);
    timeoutId = setTimeout(() => {
      timeoutId = null;
      if (trailing && !(isFirstCall && leading)) {
        fn.apply(this, args);
      }
    }, delay);
  };
}
```

**Notes:** The interview-differentiating detail is the leading/trailing distinction — a naive debounce (trailing-only, which is what `topics/react/react-scenario-questions.md` Q2 uses for search-as-you-type) is the common case, but a strong candidate should be able to explain and implement leading-edge too: a leading-edge debounce is right for something like a button that should react to the *first* click immediately but ignore rapid double/triple clicks for the following `delay` window — the opposite use case from search-as-you-type's "wait for the user to stop."

---

## 2. Implement `throttle`, and explain precisely why it's the wrong tool for search-as-you-type

**Problem:** Write a `throttle(fn, limit)` that invokes `fn` at most once per `limit` ms, regardless of how many times it's called during that window.

```js
function throttle(fn, limit) {
  let inThrottle = false;
  let lastArgs = null;

  return function throttled(...args) {
    if (!inThrottle) {
      fn.apply(this, args);
      inThrottle = true;
      lastArgs = null;
      setTimeout(() => {
        inThrottle = false;
        if (lastArgs) {
          throttled.apply(this, lastArgs);
        }
      }, limit);
    } else {
      lastArgs = args;
    }
  };
}
```

**Notes:** This version fires immediately on the first call (leading-edge by default, like most throttle implementations), then guarantees at most one call per `limit` window, and — the detail that separates a complete answer from a partial one — replays the *last* set of arguments seen during a throttled window once the window ends, so a final in-progress change isn't silently dropped. Throttle's canonical use case is a continuous, high-frequency event you need to sample at a bounded rate (scroll position tracking, a drag handler updating a preview) — not search-as-you-type, where debounce's "wait for the pause" semantics are what you actually want, since throttle would keep firing API calls *while the user is still typing*, which is exactly the wasted-request problem debounce is designed to avoid.

---

## 3. Implement `Promise.all` from scratch

**Problem:** Given an array of promises (or plain values), return a single promise that resolves with an array of all resolved values in order, or rejects immediately with the first rejection reason encountered.

```js
function promiseAll(promises) {
  return new Promise((resolve, reject) => {
    const results = new Array(promises.length);
    let remaining = promises.length;

    if (remaining === 0) {
      resolve(results);
      return;
    }

    promises.forEach((p, index) => {
      Promise.resolve(p).then(
        (value) => {
          results[index] = value;
          remaining -= 1;
          if (remaining === 0) resolve(results);
        },
        (reason) => reject(reason),
      );
    });
  });
}
```

**Notes:** Two details commonly missed: wrapping each item in `Promise.resolve(p)` so the function correctly handles a mix of promises and plain non-promise values (matching real `Promise.all` behavior), and storing results by `index` rather than push-as-resolved order, since promises can resolve out of order but the returned array must preserve the original input order. The empty-array edge case (`Promise.all([])` resolves immediately with `[]`) is also an easy miss worth handling explicitly.

---

## 4. Implement a concurrency-limited promise pool (`runWithConcurrency(tasks, limit)`)

**Problem:** Given an array of task functions (each returning a promise) and a concurrency limit, run them with at most `limit` tasks in flight simultaneously, starting a new one as soon as any slot frees up, and resolve with all results once every task completes.

```js
async function runWithConcurrency(tasks, limit) {
  const results = new Array(tasks.length);
  let nextIndex = 0;

  async function worker() {
    while (nextIndex < tasks.length) {
      const currentIndex = nextIndex++;
      results[currentIndex] = await tasks[currentIndex]();
    }
  }

  const workers = Array.from({ length: Math.min(limit, tasks.length) }, worker);
  await Promise.all(workers);
  return results;
}

// runWithConcurrency([task1, task2, task3, ...], 3) runs at most 3 at a time
```

**Notes:** This is a genuinely common real-world need (uploading many files with a bounded number of simultaneous requests, batch-processing API calls without overwhelming a rate-limited endpoint) and a favorite senior-level machine-coding question specifically because the naive "just use `Promise.all` on everything" approach doesn't bound concurrency at all. The trick worth explaining out loud: spinning up exactly `limit` "worker" loops that each pull the next unclaimed task index and keep going until the shared index is exhausted — rather than manually tracking a fixed-size batch and waiting for the whole batch before starting the next, which would under-utilize slots whenever tasks finish at different times.

---

## 5. Implement `curry`

**Problem:** Write a `curry(fn)` that transforms a function taking multiple arguments into a sequence of functions each taking a single argument (or partial groups), invoking the original function once enough arguments have been collected.

```js
function curry(fn) {
  return function curried(...args) {
    if (args.length >= fn.length) {
      return fn.apply(this, args);
    }
    return (...moreArgs) => curried.apply(this, [...args, ...moreArgs]);
  };
}

// const add3 = curry((a, b, c) => a + b + c);
// add3(1)(2)(3) === 6
// add3(1, 2)(3) === 6
// add3(1)(2, 3) === 6
```

**Notes:** `fn.length` (the number of declared, non-default, non-rest parameters) is what makes this generic across any arity without hardcoding an argument count — worth explicitly noting the limitation this creates: a curried function with default parameters or a rest parameter reports a misleading `.length`, so this implementation doesn't correctly handle those cases without additional logic to specify the intended arity explicitly.

---

## 6. Implement `deepClone`

**Problem:** Write a `deepClone(value)` that recursively clones an object/array structure, correctly handling nested objects, arrays, and circular references (an object that references itself, directly or indirectly).

```js
function deepClone(value, seen = new WeakMap()) {
  if (value === null || typeof value !== 'object') return value;
  if (seen.has(value)) return seen.get(value);

  const clone = Array.isArray(value) ? [] : {};
  seen.set(value, clone);

  for (const key of Object.keys(value)) {
    clone[key] = deepClone(value[key], seen);
  }

  return clone;
}

// const a = { name: 'x' }; a.self = a;
// const cloned = deepClone(a); cloned.self === cloned (not a, and doesn't infinite-loop)
```

**Notes:** The circular-reference case is exactly what separates a complete answer from the common naive `JSON.parse(JSON.stringify(value))` shortcut, which throws (or infinite-loops, depending on environment) on a self-referencing object, and additionally silently drops `undefined` values, functions, and `Symbol` keys, and mangles `Date`/`Map`/`Set` into plain objects. The `WeakMap` tracks already-cloned objects by original reference, so encountering the same object again (whether truly circular or just referenced twice in the structure) returns the already-created clone instead of recursing infinitely or producing two divergent clones of what should be the same object.

---

## 7. Implement an `EventEmitter` (`on`, `off`, `emit`, `once`)

**Problem:** Build a minimal pub-sub event emitter supporting subscribing to named events, unsubscribing, one-time subscriptions, and emitting an event with arbitrary arguments to all current subscribers.

```js
class EventEmitter {
  #listeners = new Map();

  on(event, callback) {
    if (!this.#listeners.has(event)) this.#listeners.set(event, new Set());
    this.#listeners.get(event).add(callback);
    return this;
  }

  off(event, callback) {
    this.#listeners.get(event)?.delete(callback);
    return this;
  }

  once(event, callback) {
    const wrapper = (...args) => {
      this.off(event, wrapper);
      callback.apply(this, args);
    };
    return this.on(event, wrapper);
  }

  emit(event, ...args) {
    this.#listeners.get(event)?.forEach((callback) => callback.apply(this, args));
    return this;
  }
}
```

**Notes:** Using a `Set` per event (rather than an array) makes `off` an O(1) removal and naturally prevents the same callback being registered twice for the same event. `once`'s implementation is the detail worth narrating clearly: it doesn't need any special-case emit logic — it just wraps the callback in a function that unsubscribes *itself* the moment it's invoked, then registers that wrapper as a normal `on` listener, which is a clean, minimal way to express "fire once" purely in terms of the primitives already built. This is the same underlying pattern React Native's own `NativeEventEmitter` (covered in `topics/native-modules/native-modules.md` Q4) exposes for native module event streams.

---

## 8. Implement `memoize` with an LRU (least-recently-used) eviction policy

**Problem:** A plain memoize caches every unique input forever, which leaks memory unboundedly for a function called with many distinct arguments over a long-running session (exactly the failure mode a long-lived RN app process needs to avoid). Implement a memoized function whose cache never exceeds a fixed size, evicting the least-recently-used entry when a new distinct input arrives at capacity.

```js
class LRUCache {
  #capacity;
  #map = new Map(); // Map preserves insertion order, which we exploit for recency tracking

  constructor(capacity) {
    this.#capacity = capacity;
  }

  get(key) {
    if (!this.#map.has(key)) return undefined;
    const value = this.#map.get(key);
    this.#map.delete(key);
    this.#map.set(key, value); // re-insert to mark as most-recently-used
    return value;
  }

  set(key, value) {
    if (this.#map.has(key)) this.#map.delete(key);
    else if (this.#map.size >= this.#capacity) {
      const oldestKey = this.#map.keys().next().value; // first key = least recently used
      this.#map.delete(oldestKey);
    }
    this.#map.set(key, value);
  }
}

function memoizeLRU(fn, capacity = 100) {
  const cache = new LRUCache(capacity);
  return function memoized(...args) {
    const key = JSON.stringify(args);
    const cached = cache.get(key);
    if (cached !== undefined) return cached;
    const result = fn.apply(this, args);
    cache.set(key, result);
    return result;
  };
}
```

**Notes:** The clean trick is exploiting `Map`'s guaranteed insertion-order iteration: deleting and re-inserting a key on every `get`/`set` keeps the map's iteration order equal to recency order at all times, so "the least recently used entry" is always simply the *first* key in the map's iteration — no separate doubly-linked-list bookkeeping needed (the classic textbook LRU implementation uses a hash map plus a doubly-linked list specifically to get O(1) access to both ends; `Map`'s native ordering guarantee gets the same O(1) behavior with much less code). The `JSON.stringify(args)` key-generation is a real simplification worth flagging honestly — it breaks for arguments containing functions, `undefined`, circular references, or where argument order in object literals shouldn't matter but does to `JSON.stringify` — a production version would need a more careful key-generation strategy.

---

## 9. Implement a simplified `useState` (the mechanism, not the React internals) to demonstrate understanding of hook call-order tracking

**Problem:** Build a minimal version of the "array of hook slots indexed by call order" mechanism that makes React's actual `useState` work — the same mechanism referenced in `topics/react/react-core-concepts.md` Q15's explanation of why hooks can't be called conditionally.

```js
let hookStates = [];
let hookIndex = 0;

function useState(initialValue) {
  const currentIndex = hookIndex;
  hookStates[currentIndex] = hookStates[currentIndex] ?? initialValue;

  function setState(newValue) {
    hookStates[currentIndex] = newValue;
    render(); // trigger a re-render of the whole "component" function
  }

  hookIndex += 1;
  return [hookStates[currentIndex], setState];
}

function resetHookIndex() {
  hookIndex = 0; // must run before each "render" so hook calls realign to the same slots
}

// A toy "component":
function Counter() {
  const [count, setCount] = useState(0);
  const [name] = useState('counter');
  console.log(`${name}: ${count}`);
  return () => setCount(count + 1);
}

function render() {
  resetHookIndex();
  Counter();
}
```

**Notes:** This is deliberately not a full React reimplementation — it's a minimal demonstration of the exact mechanism `topics/react/react-core-concepts.md` Q15 describes: hook state lives in a module-level array, indexed purely by *call order* within a render, not by any name or identity. `resetHookIndex()` running before every render is what makes this work at all — each render call walks through `hookStates` in the same order as the previous render, as long as the same hooks are called in the same order every time, which is precisely why conditionally calling a hook (skipping a call in some renders) misaligns every subsequent hook with the wrong stored slot. Explaining *this* mechanism clearly is usually what a "how does `useState` work under the hood" interview question is actually testing — not expecting a candidate to reimplement React's fiber architecture.

**Follow-up worth having ready:** How would you extend this toy version to support `useEffect`'s dependency-array comparison? *Short answer:* Store both the effect callback and its previous dependency array in the same per-slot hook state, and on each render compare the new dependency array against the stored previous one (shallow equality per index) to decide whether to run the effect and its cleanup again — the same call-order-indexed storage mechanism, just holding a richer value per slot than a single state value.
