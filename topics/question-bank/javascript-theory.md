# JavaScript Theory — Question Bank

## Metadata

- Difficulty: Beginner to Advanced
- Experience Level: 1–8 years
- Last Updated: 2026-08-07
- Format: Rapid-fire. Short answer + a few clarifying bullets. For deep-dives on the trickiest of these, see `topics/javascript/javascript-fundamentals.md`.
- Purpose: Breadth coverage — the "can you answer 60 questions in 40 minutes" round.

---

## Q1. What are the data types in JavaScript?

**Answer:** Seven primitives — `string`, `number`, `bigint`, `boolean`, `undefined`, `symbol`, `null` — plus `object` (which covers arrays, functions, dates, etc.).

- Primitives are immutable and compared by value; objects are compared by reference.
- `typeof null === 'object'` is a famous language bug kept for backward compatibility.
- `typeof function(){} === 'function'`, even though functions are objects.

---

## Q2. What's the difference between `var`, `let`, and `const`?

**Answer:** `var` is function-scoped and hoisted as `undefined`; `let`/`const` are block-scoped and hoisted into the temporal dead zone. `const` prevents reassignment of the binding, not mutation of the value.

- `const arr = [1]; arr.push(2)` is legal — the binding didn't change, the contents did.
- `var` allows redeclaration in the same scope; `let`/`const` throw.
- `var` at the top level attaches to `window`; `let`/`const` don't.

---

## Q3. What is hoisting?

**Answer:** The engine registers declarations during a compile pass before execution. `var` is initialized to `undefined`; function declarations are hoisted whole; `let`/`const` are hoisted but uninitialized (TDZ).

- Function *declarations* are callable before their line; function *expressions* assigned to `var` are not (the variable is `undefined`).
- Class declarations are hoisted but, like `let`, sit in the TDZ.

---

## Q4. What is the Temporal Dead Zone?

**Answer:** The region between the start of a block and a `let`/`const` declaration's line, where accessing the variable throws a `ReferenceError`.

- Deliberate design improvement over `var`'s silent `undefined`, which hid real bugs.
- Proves `let`/`const` *are* hoisted — the engine knows about them, it just refuses access.

---

## Q5. What is a closure?

**Answer:** A function that retains access to its enclosing scope's variables even after that scope has finished executing.

- Powers data privacy, function factories, and the module pattern.
- The classic bug: `for (var i...)` with async callbacks — all closures share one `i`.
- Closures keep captured variables alive, which is a memory-leak vector if the closure outlives its usefulness.

---

## Q6. Explain the event loop.

**Answer:** Synchronous code runs on the call stack; when it's empty, the engine drains the *entire* microtask queue (promises, `queueMicrotask`), then processes one macrotask (`setTimeout`, I/O) — repeating that cycle.

- Microtasks always beat macrotasks, even a `setTimeout(fn, 0)`.
- A microtask that schedules more microtasks can starve macrotasks indefinitely.

---

## Q7. What's the difference between `null` and `undefined`?

**Answer:** `undefined` means "not assigned" (the engine's default); `null` means "intentionally empty" (a value you set deliberately).

- `typeof undefined === 'undefined'`, `typeof null === 'object'`.
- `null == undefined` is `true`; `null === undefined` is `false`.
- `value == null` is the idiomatic check for "either one."

---

## Q8. Undeclared vs. undefined vs. not defined?

**Answer:** *Undefined* — declared but no value assigned. *Undeclared* — assigned without any declaration keyword (creates an implicit global in sloppy mode, throws in strict mode). *Not defined* — never declared at all; accessing it throws a `ReferenceError`.

---

## Q9. What's the difference between `==` and `===`?

**Answer:** `===` compares value and type with no conversion; `==` coerces to a common type first.

- `'5' == 5` → true; `'5' === 5` → false.
- `NaN` equals nothing, including itself, under both.
- Only legitimate `==` idiom: `x == null`.

---

## Q10. Explain pass by value vs. pass by reference.

**Answer:** Primitives are passed by value (a copy); objects are passed by *reference value* — the reference is copied, so mutating the object affects the caller, but reassigning the parameter doesn't.

```js
function mutate(o) { o.x = 2; }      // caller sees x = 2
function reassign(o) { o = { x: 3 }; } // caller unaffected
```

---

## Q11. What is the `this` keyword, and how is it bound?

**Answer:** Determined by *how a function is called*: default binding (undefined/global), implicit (`obj.method()` → `obj`), explicit (`call`/`apply`/`bind`), and `new` (the new instance). Arrow functions have no own `this` — they inherit lexically.

- Losing `this` by passing `obj.method` as a bare callback is the classic bug.
- `.bind()` cannot override an arrow function's `this`.

---

## Q12. Difference between `call`, `apply`, and `bind`?

**Answer:** `call(thisArg, a, b)` invokes immediately with individual args; `apply(thisArg, [a, b])` invokes immediately with an array; `bind(thisArg, ...)` returns a *new function* with `this` permanently fixed, invoked later.

- Mnemonic: **C**all = **C**omma, **A**pply = **A**rray, **B**ind = **B**ound for later.

---

## Q13. What are arrow functions, and how do they differ from regular functions?

**Answer:** Shorter syntax with no own `this`, `arguments`, `super`, or `new.target` — and they can't be used as constructors.

- `this` is lexically inherited from the enclosing scope at definition time.
- Great for callbacks that need the surrounding `this`; wrong for object methods that need dynamic `this`.
- No `arguments` object — use rest parameters instead.

---

## Q14. What are the advantages of arrow functions?

**Answer:** Concise syntax, implicit return for single expressions, and lexical `this` that eliminates `.bind(this)` boilerplate in callbacks.

- `const double = n => n * 2` — no `function`, no `return`, no braces.
- Especially valuable inside class methods, `setTimeout`, and array callbacks.

---

## Q15. Spread vs. rest operator?

**Answer:** Same `...` syntax, opposite jobs. **Spread** expands an iterable into individual elements. **Rest** collects remaining arguments/elements into an array.

```js
const merged = [...a, ...b];              // spread
function sum(...nums) { }                  // rest
const { id, ...others } = obj;             // rest in destructuring
```

---

## Q16. What is destructuring?

**Answer:** Syntax for unpacking values from arrays or properties from objects into distinct variables.

```js
const [first, second = 10] = arr;
const { name, age: years, address: { city } = {} } = person;
```

- Supports defaults, renaming, nesting, and rest.
- A very common source of "cannot destructure property of undefined" errors — guard with `= {}`.

---

## Q17. What are the main ES6 features?

**Answer:** `let`/`const`, arrow functions, template literals, destructuring, default/rest/spread, classes, modules, promises, `Map`/`Set`, symbols, generators, iterators, and enhanced object literals.

---

## Q18. What are template literals?

**Answer:** Backtick strings supporting interpolation (`${expr}`), multi-line text without `\n`, and tagged templates for custom processing.

- Tagged templates power libraries like styled-components and GraphQL's `gql`.

---

## Q19. Difference between `Map` and a plain object?

**Answer:** `Map` accepts any key type (objects, functions), preserves insertion order, has a `.size`, and is directly iterable. Object keys are always strings/symbols and get stringified.

- `Map` is optimized for frequent additions/removals.
- Objects have prototype-inherited keys; `Map` has none.

---

## Q20. Difference between `Set` and an array?

**Answer:** `Set` stores only unique values with O(1) lookup via `.has()`; arrays allow duplicates with O(n) `.includes()`.

- `[...new Set(arr)]` is the standard dedupe idiom.
- `Set` uniqueness is by reference for objects, so structurally identical objects both survive.

---

## Q21. What are `WeakMap` and `WeakSet`?

**Answer:** Collections holding object keys *weakly* — an entry doesn't prevent its key from being garbage collected. Not iterable, no `.size`.

- Ideal for caching or attaching metadata to objects without causing leaks.
- Keys must be objects; primitives aren't allowed.

---

## Q22. Explain `map`, `filter`, and `forEach`.

**Answer:** `map` transforms each element and returns a new array of the same length. `filter` returns a new array of elements passing a test. `forEach` runs a side effect per element and returns `undefined`.

- `forEach` can't be broken out of; use `for...of` or `.some()` if you need early exit.
- `forEach` ignores returned promises — a common `async` bug.

---

## Q23. What is `reduce` used for?

**Answer:** Reducing an array to a single value by accumulating across elements — sums, grouping, flattening, or building objects.

```js
const total = items.reduce((acc, i) => acc + i.price, 0);
const byId = items.reduce((acc, i) => ({ ...acc, [i.id]: i }), {});
```

- Always pass an initial value — omitting it throws on an empty array.

---

## Q24. Difference between `some` and `every`?

**Answer:** `some` returns `true` if *at least one* element passes; `every` returns `true` only if *all* do. Both short-circuit.

- `[].every(...)` is `true` (vacuous truth); `[].some(...)` is `false`.

---

## Q25. Difference between `slice` and `splice`?

**Answer:** `slice(start, end)` returns a shallow copy of a portion and does **not** mutate. `splice(start, deleteCount, ...items)` removes/inserts in place and **does** mutate, returning the removed elements.

- `slice` also works on strings; `splice` is array-only.

---

## Q26. Difference between `find` and `filter`?

**Answer:** `find` returns the *first matching element* (or `undefined`) and stops there; `filter` returns *all* matches as a new array (or `[]`).

- `findIndex` is the index-returning equivalent of `find`.

---

## Q27. What is a pure function?

**Answer:** One that always returns the same output for the same input and produces no side effects (no mutation, no I/O, no external state changes).

- Pure functions are trivially testable and memoizable.
- Reducers must be pure — that's why Redux forbids mutation inside them.

---

## Q28. What are higher-order functions?

**Answer:** Functions that take a function as an argument, return a function, or both.

- `map`, `filter`, `reduce`, `setTimeout`, and every debounce/throttle implementation are HOFs.
- They enable composition and abstraction over behavior, not just data.

---

## Q29. What is currying?

**Answer:** Transforming a function of N arguments into a chain of functions each taking one argument, invoking the original once all are collected.

```js
add(1)(2)(3) // 6
```

- Enables partial application — pre-configuring a reusable function.
- Differs from partial application: currying always produces a unary chain.

---

## Q30. What is an IIFE?

**Answer:** Immediately Invoked Function Expression — a function defined and executed at once, historically used to create a private scope before block scoping existed.

```js
(function () { /* private scope */ })();
(() => { /* arrow version */ })();
```

- Largely obsoleted by `let`/`const` and modules, but still seen in bundled output.

---

## Q31. What is the prototype chain?

**Answer:** Every object has an internal `[[Prototype]]` link; property lookups walk up this chain until found or it hits `null`.

- `Object.getPrototypeOf(obj)` reads it; `__proto__` is the legacy accessor.
- Missing properties cost a full chain walk before returning `undefined`.

---

## Q32. Explain prototypal inheritance.

**Answer:** Objects inherit directly from other objects via the prototype chain, rather than from classes. `class` syntax is sugar over this same mechanism.

```js
class Dog extends Animal {}
// Dog.prototype.__proto__ === Animal.prototype
```

- Modifying a shared prototype at runtime affects every existing instance — a real hazard.

---

## Q33. Difference between `Object.create()` and `new`?

**Answer:** `Object.create(proto)` makes an object with `proto` as its prototype, with no constructor logic. `new Fn()` creates an object, links it to `Fn.prototype`, runs the constructor with `this` bound, and returns it.

---

## Q34. What are the ways to create an object?

**Answer:** Object literal, `new Object()`, constructor function with `new`, `Object.create(proto)`, ES6 `class`, and factory functions returning literals.

- Literals are idiomatic for plain data; classes for behavior + identity; factories for closures/privacy.

---

## Q35. `Object.keys()`, `Object.values()`, `Object.entries()`?

**Answer:** They return arrays of a plain object's own enumerable string-keyed properties — keys, values, and `[key, value]` pairs respectively.

- Skip inherited and symbol-keyed properties.
- `Object.entries()` + `.map()` is the standard way to iterate an object like an array.
- `Object.fromEntries()` converts back.

---

## Q36. `Object.freeze()` vs. `Object.seal()`?

**Answer:** `freeze` prevents adding, deleting, *and modifying* properties. `seal` prevents adding and deleting but allows modifying existing ones.

- Both are **shallow** — nested objects remain mutable.
- Silent failure in sloppy mode; throws in strict mode.

---

## Q37. Shallow copy vs. deep copy?

**Answer:** A shallow copy duplicates only the top level — nested objects are still shared references. A deep copy recursively duplicates everything.

- Shallow: `{...obj}`, `Object.assign({}, obj)`, `arr.slice()`.
- Deep: `structuredClone(obj)` (modern, handles cycles), or a recursive implementation.
- `JSON.parse(JSON.stringify(obj))` "works" but drops `undefined`, functions, symbols, and mangles Dates/Maps/Sets.

---

## Q38. What is a polyfill?

**Answer:** Code that implements a modern feature in environments that lack it, so older runtimes behave like newer ones.

```js
if (!Array.prototype.at) {
  Array.prototype.at = function (i) { return this[i < 0 ? this.length + i : i]; };
}
```

- Differs from a transpiler: Babel rewrites *syntax*, polyfills supply missing *APIs*.

---

## Q39. What is Babel?

**Answer:** A JavaScript compiler that transpiles modern syntax into a backward-compatible version, plus a plugin system used by frameworks (JSX transform, Reanimated worklets).

- Handles syntax; needs `core-js`/polyfills for missing runtime APIs.

---

## Q40. What are Promises, and what are their states?

**Answer:** Objects representing an eventual async result. Three states: **pending**, **fulfilled**, **rejected** — once settled, a promise's state never changes.

- `.then()`, `.catch()`, `.finally()` for chaining.
- Constructed with `new Promise((resolve, reject) => ...)`.

---

## Q41. `Promise.all` vs. `allSettled` vs. `race` vs. `any`?

**Answer:** `all` — resolves when all resolve, rejects on the first rejection. `allSettled` — always resolves with a status per promise. `race` — settles on the first to settle either way. `any` — resolves on the first fulfillment, rejects only if all reject.

- `race` implements timeouts; `allSettled` suits batch operations where partial failure is fine.

---

## Q42. What is async/await?

**Answer:** Syntactic sugar over promises. `async` makes a function return a promise; `await` pauses execution until the awaited promise settles, scheduling the rest as a microtask.

- `await` doesn't block the thread — it yields to the event loop.
- Use `try/catch` for errors instead of `.catch()`.
- `await` in a `for...of` runs sequentially; `Promise.all(arr.map(...))` runs concurrently.

---

## Q43. What are callbacks, and what is callback hell?

**Answer:** A function passed to be invoked later. Callback hell is deeply nested callbacks for sequential async work — hard to read and error-handle.

- Solved by promises and then async/await.
- Node's convention is error-first: `(err, result) => {}`.

---

## Q44. `setTimeout` vs. `setInterval`, and how do you cancel them?

**Answer:** `setTimeout` runs once after a delay; `setInterval` repeats until cleared. Cancel with `clearTimeout(id)` / `clearInterval(id)` using the returned ID.

- The delay is a *minimum*, not a guarantee — the callback waits for the stack to clear.
- Uncleared intervals are a top memory-leak and battery-drain source.

---

## Q45. What is `eval()`, and why avoid it?

**Answer:** Executes a string as code. Avoid it — it's a security risk (arbitrary code execution), prevents engine optimization, and makes debugging harder.

- Blocked entirely under Hermes, since bytecode precompilation leaves no compiler on device.

---

## Q46. Explain event bubbling and capturing.

**Answer:** Two phases of DOM event propagation. **Capturing** goes from root down to the target; **bubbling** goes from target back up to root. Handlers default to bubbling.

- `addEventListener(type, fn, true)` opts into the capture phase.
- `stopPropagation()` halts propagation; `preventDefault()` cancels the default action.

---

## Q47. What is event delegation?

**Answer:** Attaching one listener to a shared ancestor instead of many to individual children, relying on bubbling to catch events and inspecting `event.target`.

- Fewer listeners = less memory, and it works for dynamically added children automatically.

---

## Q48. `localStorage` vs. `sessionStorage` vs. cookies vs. IndexedDB?

**Answer:** `localStorage` — ~5-10MB, persists indefinitely, same-origin. `sessionStorage` — same but cleared when the tab closes. **Cookies** — ~4KB, sent with every HTTP request, can be `httpOnly`/`Secure`. **IndexedDB** — large structured async database with indexes and transactions.

- Only cookies travel to the server automatically, which is why session tokens use them.
- All are synchronous except IndexedDB.

---

## Q49. What is CORS?

**Answer:** Cross-Origin Resource Sharing — a browser security mechanism where the *server* must send `Access-Control-Allow-*` headers permitting requests from a different origin.

- Enforced by the browser, not the server — which is why mobile apps and Postman aren't affected.
- "Non-simple" requests trigger a preflight `OPTIONS` request first.

---

## Q50. `fetch` vs. `axios`?

**Answer:** `fetch` is built in and promise-based but doesn't reject on HTTP errors, has no timeout option, and needs manual JSON parsing. `axios` adds interceptors, automatic JSON, timeouts, and rejects on 4xx/5xx.

- Critical `fetch` gotcha: a 404 still resolves — check `response.ok` yourself.

---

## Q51. What are interceptors?

**Answer:** Hooks that run before a request is sent or after a response arrives, used for cross-cutting concerns — attaching auth headers, logging, centralized error handling, token refresh.

- Centralizing this beats duplicating the same logic at every call site.

---

## Q52. What are the error types in JavaScript?

**Answer:** `SyntaxError`, `ReferenceError`, `TypeError`, `RangeError`, `URIError`, `EvalError`, and `AggregateError` (from `Promise.any`).

- `TypeError` — wrong type ("x is not a function"). `ReferenceError` — undeclared variable. `RangeError` — out-of-range value (bad array length, infinite recursion).

---

## Q53. How do you handle errors in JavaScript?

**Answer:** `try/catch/finally` for synchronous and `await`ed code, `.catch()` for promise chains, plus global handlers (`window.onerror`, `unhandledrejection`, or `ErrorUtils.setGlobalHandler` in RN).

- `finally` always runs — but a `return` inside it overrides a pending return from `try`.
- Throw `Error` objects, not strings, so you get a stack trace.

---

## Q54. What are generators?

**Answer:** Functions declared `function*` that can pause and resume via `yield`, returning an iterator whose `.next()` advances execution.

```js
function* gen() { yield 1; yield 2; }
```

- Enable lazy/infinite sequences and custom iterables.
- Historically powered async flow control (redux-saga, co) before async/await.

---

## Q55. What are iterators and iterables?

**Answer:** An **iterator** is an object with a `.next()` returning `{value, done}`. An **iterable** implements `[Symbol.iterator]` returning an iterator — that's what makes `for...of` and spread work.

- Arrays, strings, `Map`, and `Set` are iterable; plain objects are not.

---

## Q56. What are symbols?

**Answer:** A primitive producing unique, immutable identifiers — used as non-colliding object keys and for well-known protocol hooks like `Symbol.iterator`.

- Symbol keys are skipped by `Object.keys()` and `JSON.stringify()`.

---

## Q57. What is `Object.assign()`?

**Answer:** Copies own enumerable properties from source objects onto a target, mutating and returning the target. A shallow copy.

- `Object.assign({}, a, b)` merges without mutating either — largely superseded by `{...a, ...b}`.

---

## Q58. What are optional chaining and nullish coalescing?

**Answer:** `?.` short-circuits to `undefined` instead of throwing when accessing a property of `null`/`undefined`. `??` returns the right side only when the left is `null`/`undefined` (unlike `||`, which also triggers on `0`, `''`, `false`).

```js
user?.address?.city
const count = value ?? 0;   // 0 stays 0
```

---

## Q59. What is the module system, and CommonJS vs. ESM?

**Answer:** CommonJS (`require`/`module.exports`) loads synchronously at runtime with dynamic exports. ESM (`import`/`export`) is statically analyzable at build time with live bindings — which is what enables tree shaking.

- ESM imports are hoisted and read-only; CommonJS gives you a value snapshot.

---

## Q60. What is tree shaking?

**Answer:** Dead-code elimination in bundlers — removing exports that are never imported anywhere.

- Requires ESM's static structure; CommonJS's dynamic nature blocks it.
- Side-effectful imports are preserved unless `sideEffects: false` is declared in `package.json`.

---

## Q61. What do `^` and `~` mean in `package.json`?

**Answer:** `^1.2.3` allows minor and patch updates (`<2.0.0`); `~1.2.3` allows patch only (`<1.3.0`); an exact `1.2.3` allows nothing.

- Lockfiles are what actually pin installs; the range only governs resolution when the lockfile is regenerated.

---

## Q62. Is JavaScript synchronous or asynchronous?

**Answer:** Synchronous and single-threaded by nature — it executes one statement at a time on one call stack. Asynchronous *behavior* comes from the runtime (browser/Node APIs) plus the event loop, not from the language executing in parallel.

---

## Q63. What are Web Workers?

**Answer:** Background threads running JS in parallel with the main thread, communicating via `postMessage` — used for CPU-heavy work that would otherwise freeze the UI.

- No DOM access from a worker.
- React Native's equivalent concerns are native modules and Reanimated worklets.

---

## Q64. What is `strict mode`?

**Answer:** `'use strict'` opts into safer semantics: no implicit globals, `this` is `undefined` in plain function calls, silent assignment failures throw, and duplicate parameters are errors.

- ES modules and class bodies are strict automatically.

---

## Q65. What is memoization?

**Answer:** Caching a function's results keyed by its arguments so repeated calls with the same inputs skip the computation.

- Only valid for pure functions.
- Unbounded caches leak — add an LRU or size cap.

---

## Q66. Explain DRY, KISS, YAGNI, and SOLID.

**Answer:** **DRY** — Don't Repeat Yourself. **KISS** — Keep It Simple, Stupid. **YAGNI** — You Aren't Gonna Need It (don't build for speculative futures). **SOLID** — five OO design principles: Single responsibility, Open/closed, Liskov substitution, Interface segregation, Dependency inversion.

- Worth noting in an interview that DRY is frequently over-applied — premature abstraction of superficially similar code creates worse coupling than the duplication it removed.

---

## Q67. TypeScript vs. JavaScript?

**Answer:** TypeScript is a typed superset that compiles to JavaScript. Types exist only at compile time and are fully erased — there's no runtime type checking.

- Benefits: compile-time error catching, better autocomplete, safer refactors, self-documenting signatures.
- Costs: a build step, learning curve, and type definitions for untyped dependencies.

---

## Q68. Authentication vs. authorization?

**Answer:** **Authentication** = who you are (login, credentials, tokens). **Authorization** = what you're allowed to do (roles, permissions, access control). Authentication always comes first.

- HTTP maps them: `401 Unauthorized` is actually an *authentication* failure; `403 Forbidden` is an authorization failure.
