# JavaScript Output-Based Questions ("What does this log?")

> **Scope:** The "predict the console output" style of question — tests whether you actually understand coercion, hoisting, closures, the event loop, and `this` binding rather than just being able to define them. Companion to `javascript-fundamentals.md`.
>
> **Sourcing note:** Original snippets written for this repo to exercise well-known JS gotchas — not copied from any external source. The underlying language behaviors (coercion rules, event loop ordering, hoisting) are standard ECMAScript semantics, stable across modern engines.

---

## 1. Type coercion with `+`

```js
console.log(1 + '2' + 3);
console.log(1 + 2 + '3');
console.log('5' - 2);
console.log('5' + 2);
console.log(true + true);
console.log([] + []);
console.log([] + {});
```

**Output:**
```
'123'
'33'
3
'52'
2
''
'[object Object]'
```

**Explanation:** `+` is overloaded — if either operand is a string, it does string concatenation left-to-right; otherwise it's numeric addition. `1 + '2'` → `'12'` (string), then `'12' + 3` → `'123'`. But `1 + 2` → `3` (both numbers) evaluates *first*, then `3 + '3'` → `'33'`. `-` has no string-concat overload, so `'5' - 2` coerces `'5'` to a number: `3`. `[] + []` coerces both arrays to strings via `toString()` (empty string each) → `''`. `[] + {}` → `'' + '[object Object]'` → `'[object Object]'`.

---

## 2. `==` vs `===` and falsy coercion

```js
console.log(0 == '0');
console.log(0 == '');
console.log(0 == []);
console.log('' == []);
console.log(null == undefined);
console.log(null === undefined);
console.log(NaN == NaN);
```

**Output:**
```
true
true
true
true
true
false
false
```

**Explanation:** `==` coerces both sides toward a common type before comparing. `0 == '0'` → string coerced to number, `0 == 0` → true. `0 == []` → array coerces to string `''`, then to number `0` → true. `'' == []` → array coerces to `''` → true. `null == undefined` is a special-cased true in the spec (they only loosely equal each other and themselves), but `null === undefined` is false since `===` never coerces and they're different types. `NaN` is famously never equal to anything, including itself, under both `==` and `===` — this is why `Number.isNaN()` exists instead of `x === NaN`.

---

## 3. Operator precedence and the comma operator

```js
console.log(2 + 3 * 4);
console.log((2 + 3) * 4);
let x = (1, 2, 3);
console.log(x);
console.log(typeof typeof 1);
```

**Output:**
```
14
20
3
'string'
```

**Explanation:** Standard precedence: `*` binds tighter than `+`. The comma operator evaluates every expression left to right and returns only the *last* one's value — `(1, 2, 3)` evaluates to `3`. `typeof 1` is `'number'` (a string), so `typeof 'number'` is `'string'`.

---

## 4. Hoisting: `var` vs function declarations

```js
console.log(a);
var a = 5;

console.log(b);
let b = 5;

foo();
function foo() { console.log('foo called'); }

bar();
var bar = function () { console.log('bar called'); };
```

**Output:**
```
undefined
Uncaught ReferenceError: Cannot access 'b' before initialization
foo called
Uncaught TypeError: bar is not a function
```

**Explanation:** `var a` is hoisted with its declaration split from its assignment — `a` exists as `undefined` at the top of scope until the `var a = 5` line executes, so logging it before assignment gives `undefined`, not an error. `let b` is hoisted too, but into the "temporal dead zone" — it exists but can't be *accessed* before its declaration line, throwing a `ReferenceError`. Function *declarations* (`function foo() {}`) are hoisted whole, body included, so calling `foo()` before its textual position works fine. A function *expression* assigned to a `var` (`var bar = function(){}`) only hoists the `var bar` binding (as `undefined`), not the assignment — so `bar()` before that line throws `bar is not a function`, since `bar` is `undefined` at that point, not a function.

**Note:** In each of these examples, only one statement throws in practice — subsequent lines wouldn't actually execute after an uncaught error. They're shown together here purely to compare the four hoisting behaviors side by side.

---

## 5. Closures inside a loop — the classic `var` bug

```js
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log('var:', i), 0);
}

for (let j = 0; j < 3; j++) {
  setTimeout(() => console.log('let:', j), 0);
}
```

**Output:**
```
var: 3
var: 3
var: 3
let: 0
let: 1
let: 2
```

**Explanation:** `var i` is a single binding shared across all loop iterations — by the time the `setTimeout` callbacks actually run (after the synchronous loop has fully finished, since even a 0ms timeout is a macrotask deferred behind the current execution), `i` has already reached `3`, so all three callbacks read the same final value. `let j` creates a *fresh binding per iteration* (part of `let`'s per-iteration scoping in `for` loops specifically), so each closure captures its own snapshot — `0`, `1`, `2` respectively.

**Follow-up:** How do you fix the `var` version without switching to `let`?
*Short answer:* Wrap the loop body in an IIFE that takes `i` as a parameter (`(function(i){ setTimeout(() => console.log(i), 0); })(i)`), creating a new function-scoped binding per iteration manually — the pre-ES6 workaround for exactly this problem.

---

## 6. Promise / microtask vs macrotask ordering

```js
console.log('1');

setTimeout(() => console.log('2'), 0);

Promise.resolve().then(() => console.log('3'));

console.log('4');
```

**Output:**
```
1
4
3
2
```

**Explanation:** All synchronous code runs first: `'1'` and `'4'` log immediately (the `setTimeout` and `.then` callbacks are merely *scheduled*, not run, during synchronous execution). Once the call stack is empty, the event loop drains the **microtask queue** completely before touching the **macrotask/task queue** — so the Promise's `.then` (`'3'`) runs before the `setTimeout` callback (`'2'`), even though the timeout was scheduled first and with a 0ms delay.

---

## 7. Chained microtasks vs a macrotask

```js
setTimeout(() => console.log('timeout'), 0);

Promise.resolve()
  .then(() => console.log('promise 1'))
  .then(() => console.log('promise 2'))
  .then(() => console.log('promise 3'));

console.log('sync');
```

**Output:**
```
sync
promise 1
promise 2
promise 3
timeout
```

**Explanation:** Every `.then` in a chain schedules a *new* microtask once the previous one resolves — and since the microtask queue is drained completely (including microtasks that get added *during* draining) before the event loop proceeds to the next macrotask, all three chained `.then` calls run before `setTimeout`'s callback, no matter how long the chain is.

---

## 8. `this` binding: method call vs standalone reference vs arrow function

```js
const obj = {
  name: 'Alice',
  regular: function () { return this.name; },
  arrow: () => { return this.name; },
};

console.log(obj.regular());
console.log(obj.arrow());

const detached = obj.regular;
console.log(detached());
```

**Output:**
```
'Alice'
undefined
Uncaught TypeError: Cannot read properties of undefined (reading 'name')
```
*(or `undefined` in non-strict mode, where `this` falls back to the global object instead of being `undefined`)*

**Explanation:** `obj.regular()` — called *as a method*, so `this` is bound to `obj` at call time, giving `'Alice'`. `obj.arrow` is an arrow function, which never has its own `this` — it lexically captures `this` from where it was *defined* (the module/top level, where `this` isn't `obj`), so `this.name` is `undefined` there regardless of how it's called. `detached()` calls the same function as `regular`, but detached from `obj` — in strict mode (default in modules/classes), `this` is `undefined`, so `this.name` throws; in old-style non-strict scripts, `this` would fall back to the global object, giving `undefined` instead of throwing.

---

## 9. `this` inside a `setTimeout` callback within a method

```js
const timer = {
  seconds: 0,
  start: function () {
    setTimeout(function () {
      this.seconds++;
      console.log(this.seconds);
    }, 0);
  },
};
timer.start();
```

**Output:**
```
Uncaught TypeError: Cannot read properties of undefined (reading 'seconds')
```
*(or logs `NaN` in non-strict mode, where `this` is the global object and `this.seconds++` creates/increments a global property from `undefined`)*

**Explanation:** The callback passed to `setTimeout` is a plain function, called by the timer internals with no particular receiver — so `this` inside it is not `timer`. This is *the* canonical reason arrow functions are preferred for callbacks that need the enclosing `this`: `setTimeout(() => { this.seconds++; ... }, 0)` would correctly capture `timer` as `this` lexically from `start`'s own `this`.

---

## 10. Array holes, `length`, and sparse array quirks

```js
const arr = [1, 2, 3];
arr[10] = 99;
console.log(arr.length);
console.log(arr);
console.log(arr.filter(Boolean).length);

const arr2 = new Array(3);
console.log(arr2.length);
console.log(arr2);
console.log(arr2.map(x => 1));
```

**Output:**
```
11
[ 1, 2, 3, <7 empty items>, 99 ]
4
3
[ <3 empty items> ]
[ <3 empty items> ]
```

**Explanation:** Assigning to an out-of-range index extends `.length` to `index + 1` and leaves the gap as genuine "empty slots" (not `undefined` values — a real distinction: `in` operator and iteration methods treat them differently). `filter(Boolean)` skips empty slots entirely, only counting the 4 actual values (`1, 2, 3, 99`). `new Array(3)` creates an array with `length: 3` but **no actual elements** — just empty slots. Crucially, `.map()` (like `.filter()`, `.forEach()`) **skips empty slots** — it never even calls the callback for them — so `arr2.map(x => 1)` returns another sparse array of 3 empty slots, not `[1, 1, 1]`, which trips people up constantly.

---

## 11. Object key coercion

```js
const obj = {};
obj[1] = 'a';
obj['1'] = 'b';
obj[{}] = 'c';
obj[[1, 2]] = 'd';

console.log(obj);
console.log(Object.keys(obj));
```

**Output:**
```
{ '1': 'b', '[object Object]': 'c', '1,2': 'd' }
[ '1', '[object Object]', '1,2' ]
```

**Explanation:** Plain object keys are always strings (or Symbols) — any non-string, non-Symbol key gets coerced via `toString()` before being used. The numeric key `1` and string key `'1'` are the *same* property, so the second assignment overwrites the first. `{}` stringifies to `'[object Object]'`; `[1, 2]` stringifies via `Array.prototype.toString` (which joins with commas) to `'1,2'`. This is exactly why `Map` exists — it preserves arbitrary key types (objects, arrays, functions) as distinct keys without stringification.

---

## 12. `Object.freeze` is shallow

```js
const config = Object.freeze({ name: 'app', nested: { debug: true } });

config.name = 'changed';
config.nested.debug = false;

console.log(config.name);
console.log(config.nested.debug);
```

**Output:**
```
'app'
false
```

**Explanation:** `Object.freeze` only prevents reassignment/addition/deletion of the *top-level* properties on the object it's called on — `config.name = 'changed'` silently fails (or throws in strict mode). But `config.nested` is a reference to a separate, unfrozen object; freezing `config` never touched it, so mutating `config.nested.debug` works fine. Deep-freezing requires recursively freezing every nested object yourself (or a utility library that does it).

---

## 13. Default parameters referencing earlier parameters

```js
function greet(name, greeting = `Hello, ${name}`) {
  console.log(greeting);
}
greet('Alice');
greet('Bob', 'Hi there');

function broken(greeting = `Hello, ${name}`, name) {
  console.log(greeting);
}
broken(undefined, 'Charlie');
```

**Output:**
```
'Hello, Alice'
'Hi there'
Uncaught ReferenceError: Cannot access 'name' before initialization
```

**Explanation:** Default parameter expressions are evaluated left-to-right at call time and *can* reference earlier parameters in the list — `greeting`'s default correctly sees `name` because `name` comes first. But `broken` puts `greeting` (whose default references `name`) *before* `name` in the parameter list — parameters, like `let`, have their own temporal dead zone, so referencing `name` before its own parameter slot has been reached throws.

---

## 14. `try/catch/finally` return value interaction

```js
function test() {
  try {
    return 1;
  } finally {
    console.log('finally ran');
  }
}
console.log(test());

function test2() {
  try {
    return 1;
  } finally {
    return 2;
  }
}
console.log(test2());
```

**Output:**
```
'finally ran'
1
2
```

**Explanation:** `finally` always runs before the function actually returns, even though `return 1` has already been "queued" — the log happens first, then the queued return value (`1`) is delivered. In `test2`, the `finally` block itself contains a `return 2` — a `return` inside `finally` **overrides** any pending return value from the `try` block entirely, so `2` wins even though `try` returned first. This override behavior is exactly why `return`/`break`/`continue` inside `finally` is considered a footgun and generally avoided in real code.

---

## 15. Immediately-invoked async function and `await` ordering

```js
async function main() {
  console.log('A');
  await null;
  console.log('B');
}

console.log('start');
main();
console.log('end');
```

**Output:**
```
'start'
'A'
'end'
'B'
```

**Explanation:** Calling `main()` runs synchronously up to the first `await` — so `'start'`, then `main()` begins and logs `'A'` before hitting `await null`. At that point, execution yields back to the caller (the rest of `main` is scheduled as a microtask to resume after the awaited value settles), so `'end'` logs next as the synchronous script continues. Only once the call stack is clear does the microtask queue run, resuming `main` and logging `'B'`. This is the same underlying mechanism as Q6/Q7 — `await` is essentially sugar over `.then()`.
