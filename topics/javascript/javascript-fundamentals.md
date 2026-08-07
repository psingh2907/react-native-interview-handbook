# JavaScript Fundamentals for Senior Interviews

## Metadata

- Difficulty: Intermediate to Advanced
- Experience Level: 5–8 years
- Last Updated: 2026-08-07
- Source: Core ECMAScript semantics, framed with React Native/Hermes context where relevant

## Why this section exists

At 5 years of experience, interviewers assume you know JS syntax — what they're actually testing is whether you understand *why* it behaves the way it does under the hood, because that's what predicts whether you can debug a weird production bug at 11pm. Every question here pushes past "what's the syntax" into "what's actually happening."

---

## Q1. Explain closures, and walk through the classic `for` loop closure bug with `var` vs `let`.

### Short Answer

A closure is a function that retains access to variables from its enclosing scope even after that scope has finished executing. The classic bug: a `for (var i ...)` loop with an async callback captures the *same* `i` variable for every iteration (function-scoped), so all callbacks see its final value; `let` creates a new binding per iteration (block-scoped), fixing it.

### Deep Explanation

```js
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 0); // logs 3, 3, 3
}
for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 0); // logs 0, 1, 2
}
```

`var` is function-scoped — there's only one `i` for the whole loop, and by the time the `setTimeout` callbacks run (after the loop finishes, since they're macrotasks), all closures point at the same variable holding its final value. `let` is block-scoped, and the spec defines that each loop iteration gets a fresh binding, so each closure captures its own snapshot.

This matters practically anywhere you register callbacks in a loop — event listeners, array `.map()`/`.forEach()` with async work, or registering multiple native module callbacks.

### Follow-up / Cross Questions

- How would you fix the `var` version without switching to `let`?
  *Short answer:* Wrap the loop body in an IIFE that takes `i` as a parameter, creating a new scope per iteration: `(function(i) { setTimeout(() => console.log(i), 0); })(i)`.
- Does this same behavior apply inside `.forEach()`?
  *Short answer:* No — `.forEach()`'s callback is a genuine function invocation per element, so each call gets its own parameter binding regardless of `var`/`let`, sidestepping the loop-scoping issue entirely.

---

## Q2. Walk through the JS event loop — call stack, microtask queue, macrotask queue — and explain the exact output order of a mixed `Promise`/`setTimeout` example.

### Short Answer

The call stack runs synchronous code first; once it's empty, the engine drains the *entire* microtask queue (Promise callbacks, `queueMicrotask`) before processing a single macrotask (`setTimeout`, `setInterval`, I/O callbacks) — and this repeats after every macrotask.

### Deep Explanation

```js
console.log('1');
setTimeout(() => console.log('2'), 0);
Promise.resolve().then(() => console.log('3'));
console.log('4');
// Output: 1, 4, 3, 2
```

Synchronous code (`1`, `4`) runs first. Then the microtask queue is drained completely (`3`), and only after it's empty does the engine pull the next macrotask (`2`) off the queue — even though the `setTimeout` was scheduled with a 0ms delay. This ordering is a very common interview trip-up because "0ms" implies "immediately," but macrotasks always wait for the full microtask queue to empty first.

In React Native specifically, this same event loop model runs inside Hermes on the JS thread — there's no browser, so no `requestAnimationFrame` in the traditional sense (RN has its own equivalent), but the core microtask/macrotask ordering is identical since it's fundamental JS engine behavior, not a browser API.

### Follow-up / Cross Questions

- What happens if a microtask schedules another microtask?
  *Short answer:* It's added to the same queue and processed before the loop moves on to the next macrotask — microtasks can starve macrotasks indefinitely if they keep enqueueing more of themselves.
- Where does `async`/`await` fit into this model?
  *Short answer:* Code after an `await` is scheduled as a microtask continuation, so `await`-based code follows the exact same microtask-queue timing as `.then()` chains — it's syntactic sugar over promises, not a different scheduling mechanism.

---

## Q3. Explain the prototype chain and how it differs from `class` syntax, which is often mistaken for "real" classical inheritance.

### Short Answer

Every JS object has an internal `[[Prototype]]` link to another object; property lookups walk up this chain until found or the chain ends at `null`. `class` syntax is syntactic sugar over this same prototype-based mechanism — there's no separate classical inheritance system underneath.

### Deep Explanation

```js
class Animal {
  speak() { return 'generic sound'; }
}
class Dog extends Animal {
  speak() { return 'woof'; }
}
```

Under the hood, `Dog.prototype.__proto__ === Animal.prototype` — `extends` just wires up the prototype chain. Calling `dog.speak()` first checks `Dog.prototype` (found, stops there); if `Dog` didn't override it, JS would keep walking up to `Animal.prototype`.

This matters because prototype-chain lookups aren't free — a property miss on an object walks the entire chain before returning `undefined`, which is a real (if usually negligible) performance consideration in extremely hot code paths.

### Follow-up / Cross Questions

- What's the difference between `Object.create(proto)` and using `new`?
  *Short answer:* `Object.create(proto)` creates an object with `proto` directly as its prototype, no constructor function or `this`-binding logic involved; `new SomeConstructor()` creates a new object, sets its prototype to `SomeConstructor.prototype`, runs the constructor with `this` bound to the new object, and returns it.
- Why can modifying a shared prototype at runtime be dangerous?
  *Short answer:* Since all instances share the same prototype object by reference, a runtime mutation (e.g., patching `Array.prototype`) affects every existing and future instance app-wide — a classic source of hard-to-trace bugs, especially in a codebase pulling in third-party libraries that might do the same.

---

## Q4. Explain the four ways `this` gets bound in JavaScript, and where arrow functions fit in.

### Short Answer

`this` is determined by *how a function is called*, not where it's defined: default binding (plain call → `undefined` in strict mode/global object otherwise), implicit binding (`obj.method()` → `obj`), explicit binding (`.call()`/`.apply()`/`.bind()`), and `new` binding (`new Fn()` → the newly created object). Arrow functions don't have their own `this` at all — they lexically inherit it from the enclosing scope at definition time.

### Deep Explanation

```js
const obj = {
  value: 42,
  regular: function() { return this.value; },
  arrow: () => { return this.value; },
};
obj.regular(); // 42 — implicit binding, `this` is `obj`
obj.arrow();   // undefined — `this` is whatever it was where `obj` was defined (often module/global scope)
```

This is a genuinely common real-world bug source in React/RN class components (less so with hooks, but still relevant for older codebases or native module callback patterns): passing `this.someMethod` as a callback without binding loses its intended `this`, since it's now being called as a plain function reference, triggering default binding instead of implicit binding.

### Follow-up / Cross Questions

- Why do class methods often need `.bind(this)` in a constructor, or arrow-function class properties instead?
  *Short answer:* A class method passed as a standalone callback (e.g., `<Button onPress={this.handlePress} />`) is invoked without its object context, so `this` inside it is `undefined`; binding it in the constructor, or defining it as an arrow-function class property, locks `this` to the instance regardless of how it's later called.
- Does `.bind()` override an arrow function's `this`?
  *Short answer:* No — arrow functions ignore `.call()`/`.apply()`/`.bind()` attempts to change `this` entirely, since they never have their own `this` binding to override in the first place.

---

## Q5. What actually happens when you `await` a promise — desugar it into what the engine is really doing.

### Short Answer

`await` pauses the `async` function's execution at that point, registers the rest of the function as a `.then()` continuation on the awaited promise, and returns control to the caller immediately — it's syntactic sugar over promise chaining and generator-style suspension, not a blocking operation.

### Deep Explanation

```js
async function example() {
  console.log('a');
  const result = await fetchSomething();
  console.log('b', result);
}
```

Roughly desugars to:

```js
function example() {
  console.log('a');
  return fetchSomething().then(result => {
    console.log('b', result);
  });
}
```

The critical insight: `await` doesn't block the JS thread — it yields control back to the event loop, letting other synchronous code and microtasks run, and resumes the function body as a microtask once the awaited promise settles. This is why a `for` loop with sequential `await` calls processes items one at a time (each iteration waits for the previous promise), while `Promise.all()` with a mapped array of promises runs them concurrently.

### Follow-up / Cross Questions

- Why is `await` inside a `.forEach()` callback a common bug?
  *Short answer:* `.forEach()` doesn't wait for the promises returned by its callback — it fires all iterations synchronously and ignores whatever they return, so an `async` callback's `await` doesn't actually pause the loop; use a `for...of` loop or `Promise.all(array.map(...))` instead depending on whether you want sequential or concurrent execution.
- What happens if you `await` a non-promise value, like a plain number?
  *Short answer:* The engine wraps it in `Promise.resolve(value)` automatically, so `await 5` just yields one microtask tick and resumes with `5` — harmless, but adds an unnecessary microtask hop if done accidentally in a hot path.

---

## Q6. Explain `Promise.all`, `Promise.allSettled`, `Promise.race`, and `Promise.any` — when would you actually reach for each?

### Short Answer

`Promise.all` resolves when every promise resolves, rejects immediately if any one rejects. `Promise.allSettled` always resolves once every promise has settled (fulfilled or rejected), giving you a status per result instead of short-circuiting. `Promise.race` settles as soon as the *first* promise settles, whether fulfilled or rejected. `Promise.any` resolves as soon as the first one *fulfills*, only rejecting if all of them reject.

### Deep Explanation

Real usage patterns:
- `Promise.all` — parallel API calls where you need *all* of them to succeed to proceed (e.g., fetching a user profile and their permissions before rendering a screen); a single failure should abort the whole flow.
- `Promise.allSettled` — parallel independent operations where partial failure is acceptable and you want to know the outcome of each (e.g., syncing multiple offline-queue items — you want to know which succeeded and which to retry, not abort the whole batch on one failure).
- `Promise.race` — implementing a timeout: race your actual request against a promise that rejects after N milliseconds.
- `Promise.any` — trying multiple redundant sources and taking whichever succeeds first (e.g., hitting a primary and fallback API endpoint simultaneously, using whichever responds successfully first).

### Follow-up / Cross Questions

- How would you implement a fetch timeout using `Promise.race`?
  *Short answer:* `Promise.race([fetch(url), new Promise((_, reject) => setTimeout(() => reject(new Error('timeout')), 5000))])` — whichever settles first wins; if the timeout promise rejects first, the whole race rejects with the timeout error.
- What does `Promise.any` do if every promise rejects?
  *Short answer:* It rejects with an `AggregateError` containing all the individual rejection reasons, rather than any single error.

---

## Q7. How does JavaScript garbage collection actually work, and what are the most common ways to accidentally cause a memory leak despite having a GC?

### Short Answer

Modern JS engines (V8, Hermes) use a generational mark-and-sweep collector: reachable objects (traceable from GC roots like global scope, the call stack, and closures) are kept, unreachable ones are freed. Leaks still happen because "reachable" doesn't mean "actually needed" — code can accidentally keep a reference alive forever.

### Deep Explanation

Common leak patterns, all still relevant in RN/Hermes:

- **Forgotten timers/intervals** — a `setInterval` that's never cleared keeps its closure (and everything it references) alive for the app's whole lifetime.
- **Event listeners never removed** — a listener registered on mount but not cleaned up on unmount keeps the component (and its captured state) reachable long after it should be garbage.
- **Growing caches/arrays with no eviction** — an ever-appending array or plain-object cache (as opposed to a bounded cache) accumulates references indefinitely.
- **Closures capturing more than they need** — a closure capturing an entire large object when it only needs one field keeps the whole object reachable.

Hermes has its own GC tuned for mobile constraints (smaller heap budgets, different pause-time tradeoffs than V8's desktop/server-oriented GC), but the fundamental reachability-based mark-and-sweep model and the leak patterns above apply the same way.

### Follow-up / Cross Questions

- Why doesn't a garbage collector prevent all memory leaks?
  *Short answer:* GC only frees objects that are truly unreachable — if your own code still holds a live reference (even unintentionally, like via an uncleared timer), the object is reachable by definition and the GC has no way to know you "meant" to be done with it.
- How would you detect a JS-side memory leak in a React Native app?
  *Short answer:* Take heap snapshots (via Flipper or Chrome DevTools connected to Hermes) at two points separated by repeated navigation/interaction cycles, and compare — objects whose count keeps growing across cycles without returning to baseline indicate a leak.

---

## Q8. Explain hoisting, and the difference in hoisting behavior between `var`, `let`/`const`, and function declarations.

### Short Answer

All three are "hoisted" in the sense that the engine registers them during a compile pass before execution, but they behave differently: `var` declarations are hoisted and initialized to `undefined`; `let`/`const` are hoisted but left uninitialized in the "temporal dead zone" (accessing them before their declaration line throws); function declarations are hoisted with their full definition, so they're callable before the line they're written on.

### Deep Explanation

```js
console.log(a); // undefined
var a = 1;

console.log(b); // ReferenceError: Cannot access 'b' before initialization
let b = 2;

foo(); // works — logs "hi"
function foo() { console.log('hi'); }
```

The Temporal Dead Zone (TDZ) is the region between the start of a block and a `let`/`const` declaration's actual line — accessing the variable there throws, which is a deliberate design improvement over `var`'s silent `undefined` behavior that used to hide real bugs.

### Follow-up / Cross Questions

- Are `let` and `const` "not hoisted" then?
  *Short answer:* They *are* hoisted (the engine is aware of them from the start of the block), but unlike `var` they're not initialized until their declaration line executes — that's the TDZ, and it's a common nuance interviewers probe to see if you actually understand the mechanism vs. just repeating "let isn't hoisted."
- Does hoisting apply differently inside a function vs. the global scope?
  *Short answer:* The mechanism is the same, just scoped to whatever the nearest function or block is — `var` hoists to the nearest enclosing function (or global if none), while `let`/`const` hoist to the nearest enclosing block.

---

## Q9. Explain `==` vs `===`, and walk through a case where `==`'s coercion rules produce a genuinely surprising result.

### Short Answer

`===` compares value and type with no conversion; `==` first coerces operands to a common type using a specific, sometimes non-obvious algorithm before comparing — which is why `==` is generally discouraged except in a few well-understood idioms (like `x == null` to check for both `null` and `undefined`).

### Deep Explanation

Classic surprises:

```js
[] == false        // true  ([] → "" → 0, false → 0)
'' == 0             // true  ('' → 0)
null == undefined   // true  (special-cased, but null === undefined is false)
NaN == NaN          // false (NaN is never equal to anything, including itself, under either operator)
```

The one legitimately common, intentional use of `==` is `value == null`, which is a concise way to check for both `null` and `undefined` in one comparison, since those are the only two values that are loosely equal to `null` and not to anything else in a surprising way.

### Follow-up / Cross Questions

- How would you check if a value is `NaN` correctly, given `NaN == NaN` is `false`?
  *Short answer:* Use `Number.isNaN(value)` (strict, doesn't coerce) rather than the older global `isNaN(value)` (which coerces its argument first and can give false positives for non-numeric values).
- Is `Object.is()` the same as `===`?
  *Short answer:* Almost — it differs in two edge cases: `Object.is(NaN, NaN)` is `true` (unlike `===`), and `Object.is(0, -0)` is `false` (unlike `===`, which treats `0 === -0` as `true`).

---

## Q10. CommonJS vs ES Modules — what's actually different beyond the `require`/`import` syntax, and why does it matter for bundling/tree-shaking?

### Short Answer

CommonJS (`require`/`module.exports`) resolves and loads modules synchronously at runtime with dynamic, value-based exports; ES Modules (`import`/`export`) are statically analyzable at build time with live bindings — and that static structure is exactly what makes tree-shaking (eliminating unused exports from a bundle) possible.

### Deep Explanation

- CommonJS exports are just a regular object (`module.exports`) that can be mutated dynamically at runtime — a bundler can't fully know at build time what's actually used without executing code, which limits tree-shaking effectiveness.
- ES Modules have a static `import`/`export` structure the bundler can analyze without running any code, so unused exports can be confidently stripped from the final bundle.
- ES Module bindings are "live" — if a module updates an exported variable, every importer sees the new value automatically, unlike CommonJS where you get a snapshot of the exported value/object at require-time (though mutating an exported *object's properties* still reflects across CommonJS importers, since objects are referenced, not copied).
- Metro (RN's default bundler) and most modern bundlers support ES Module syntax and perform tree-shaking-like optimizations, but plenty of RN/npm ecosystem packages still ship as CommonJS, which can limit how much of the dependency tree is actually tree-shakeable in practice.

### Follow-up / Cross Questions

- Why can't a bundler tree-shake CommonJS code as effectively as ESM?
  *Short answer:* Because `require`/`module.exports` usage can be arbitrarily dynamic (conditional requires, computed property exports), a static analysis pass can't always prove an export is unused without actually executing the code, so bundlers conservatively keep more than strictly necessary.
- What does "live binding" mean in practice for ESM?
  *Short answer:* If module A exports a `let count = 0` and later reassigns it, every module that imported `count` sees the updated value automatically on next read — the import is a reference to the binding itself, not a one-time copy of its value at import time.

---

## Q11. Why can destructuring and the spread operator, both common in idiomatic React/RN code, become a performance concern in hot render paths like a FlatList row?

### Short Answer

Both create new objects/arrays on every call — `{ ...props, extra: 1 }` or `const { a, b } = obj` inside a frequently-re-rendered component allocates new references each render, which can defeat shallow-equality checks (`React.memo`, `PureComponent`) that rely on reference stability, triggering unnecessary re-renders.

### Deep Explanation

```js
function Row({ item }) {
  const style = { ...baseStyle, opacity: item.active ? 1 : 0.5 }; // new object every render
  return <View style={style}>...</View>;
}
```

Even if `item.active` hasn't changed, `style` is a brand-new object reference every render — if this object is passed down to a `React.memo`-wrapped child, that child re-renders anyway because the shallow comparison sees a "different" prop. In a FlatList with hundreds of rows, this compounds directly into the scroll-jank patterns covered in the FlatList performance file.

This doesn't mean avoid destructuring/spread entirely — they're fine for one-time setup code — but inside a component that renders per list item, be deliberate about what gets recreated every render vs. hoisted out or memoized (`useMemo` for computed objects, `StyleSheet.create` for static styles so React Native can reference them by ID instead of a fresh object).

### Follow-up / Cross Questions

- Why does `StyleSheet.create` help here specifically?
  *Short answer:* It returns stable numeric IDs (or is optimized similarly under Fabric) rather than plain objects recreated per render, so referencing the same style ID across renders doesn't break shallow-equality checks the way an inline object literal would.
- Would `useMemo` always fix this? What's the catch?
  *Short answer:* Only if its dependency array is correctly scoped — if you memoize `style` on `[item.active]`, it correctly only recomputes when `active` changes; but `useMemo` itself has a small overhead, so wrapping every trivial object in `useMemo` isn't free and should be reserved for cases where the recreated object actually causes a measurable re-render problem.

---

## Q12. Implement `debounce` and `throttle` from scratch, and explain the actual behavioral difference — a common live-coding question.

### Short Answer

Debounce delays execution until a pause in calls (resets the timer on every new call, so a function only fires after the calls *stop* for a given duration); throttle guarantees execution at most once per fixed interval, regardless of how many calls come in during that window.

### Deep Explanation

```js
function debounce(fn, delay) {
  let timer;
  return (...args) => {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), delay);
  };
}

function throttle(fn, interval) {
  let lastCall = 0;
  return (...args) => {
    const now = Date.now();
    if (now - lastCall >= interval) {
      lastCall = now;
      fn(...args);
    }
  };
}
```

Real usage split: debounce a search-input's API call (only fire once the user stops typing — directly relevant to the debounced querying you mention on your resume for SOP search); throttle a scroll handler or a "like button" spam-click guard (fire at most every N ms regardless of how fast the user triggers it, since you want periodic feedback during continuous activity, not silence until it stops).

### Follow-up / Cross Questions

- What happens to calls that occur during a throttle's "blocked" window — are they lost or queued?
  *Short answer:* In this basic implementation, they're simply dropped — a more advanced "trailing edge" throttle implementation would capture the last call during the blocked window and fire it once the window ends, which is a common follow-up ask in a live-coding round.
- How would you add a "leading vs trailing edge" option to debounce?
  *Short answer:* Leading-edge fires immediately on the first call and then ignores subsequent calls until the pause completes; trailing-edge (the implementation above) waits for the pause and fires once at the end — you'd add a flag to check whether it's the first call in a burst (fire immediately, then behave as normal) vs. always deferring to the timer.

---

## Q13. What are `WeakMap` and `WeakSet`, and why would you reach for one instead of a plain `Map`/`Set` or object, especially for caching?

### Short Answer

`WeakMap`/`WeakSet` hold their keys (objects only, not primitives) *weakly* — meaning the presence of a key in a `WeakMap` doesn't prevent that object from being garbage collected if there are no other references to it. This makes them ideal for caches/metadata keyed by object identity that shouldn't themselves keep those objects alive forever.

### Deep Explanation

```js
const cache = new WeakMap();
function getExpensiveComputation(obj) {
  if (cache.has(obj)) return cache.get(obj);
  const result = doExpensiveWork(obj);
  cache.set(obj, result);
  return result;
}
```

If `obj` is later discarded everywhere else in the app, the `WeakMap` entry for it is automatically eligible for garbage collection too — with a regular `Map`, that entry (and the object it references) would stay alive forever unless you manually deleted it, a classic memory-leak-via-cache pattern.

Tradeoffs: `WeakMap`/`WeakSet` aren't iterable (no `.keys()`, `.forEach()`, no way to get a size) precisely because their contents can be garbage collected at any time — the spec deliberately prevents you from relying on enumerating something whose membership isn't fully under your control.

### Follow-up / Cross Questions

- Why can't a `WeakMap` key be a primitive like a string or number?
  *Short answer:* Weak references only make sense for garbage-collectible objects — primitives aren't heap-allocated/garbage-collected the same way, so there's nothing for a "weak" reference to conditionally keep alive or release.
- Give a concrete React/RN use case for `WeakMap`.
  *Short answer:* Associating extra metadata with component instances or DOM/native view references without preventing them from being garbage collected once unmounted — e.g., a debug/profiling tool tracking render counts per component instance without itself causing a leak.

---

## Q14. What is currying, and why might a senior interview ask you to implement a `curry` function even though it's rarely used directly in day-to-day RN code?

### Short Answer

Currying transforms a function taking multiple arguments into a sequence of functions each taking one argument (or fewer), returning a new function until all arguments are collected. It's tested less because you'll write raw curry implementations in production and more because it demonstrates real comfort with closures, higher-order functions, and `arguments`/rest parameters.

### Deep Explanation

```js
function curry(fn) {
  return function curried(...args) {
    if (args.length >= fn.length) {
      return fn(...args);
    }
    return (...moreArgs) => curried(...args, ...moreArgs);
  };
}

const add3 = curry((a, b, c) => a + b + c);
add3(1)(2)(3); // 6
add3(1, 2)(3); // 6
add3(1, 2, 3); // 6
```

The implementation relies on `fn.length` (the number of declared, non-default, non-rest parameters) to know when enough arguments have been collected, and closures to accumulate arguments across multiple calls. Real-world adjacent uses: partial application for configuring reusable functions (e.g., a logging function pre-bound with a module name), or functional composition pipelines.

### Follow-up / Cross Questions

- What's the difference between currying and partial application?
  *Short answer:* Currying always transforms a function into a strict chain of single-argument (unary) functions; partial application fixes some arguments now and returns a function accepting the rest in one call, without requiring the fully-unary chain structure.
- What would break `fn.length`-based curry with a function that uses default parameters or rest parameters?
  *Short answer:* `fn.length` only counts parameters before the first default or rest parameter, so a curry implementation relying on it would think the function needs fewer arguments than it actually does — you'd need to pass the intended arity explicitly instead of inferring it from `fn.length`.

---

## Cross-reference

Pair Q2 (event loop) and Q7 (garbage collection) with the JS-thread-starvation and GC-jank questions in `topics/performance/flatlist-performance.md` — those are this same event-loop and GC model showing up as a concrete rendering problem. Pair Q1's `var`/`let` closure with any native module callback registration pattern in `topics/android-native/` or `topics/ios-native/`, since the same closure-capture logic applies there.
