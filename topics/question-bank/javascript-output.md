# JavaScript Output-Based — Question Bank

## Metadata

- Difficulty: Intermediate to Advanced
- Experience Level: 2–8 years
- Last Updated: 2026-08-07
- Format: Snippet → output → one-line why. Extended explanations for the trickiest live in `topics/javascript/js-output-based-questions.md`.
- Purpose: The rapid "what does this log" round — tests actual understanding of coercion, hoisting, closures, the event loop, and `this`.

---

## Coercion & operators

**Q1.**
```js
console.log(1 + '2' + 3);        // '123'
console.log(1 + 2 + '3');        // '33'
```
Left-to-right: once a string appears, `+` concatenates. `1+2` resolves to `3` first in the second line.

**Q2.**
```js
console.log('5' - 2);   // 3
console.log('5' + 2);   // '52'
```
`-` has no string overload so it coerces to number; `+` does.

**Q3.**
```js
console.log([] + []);      // ''
console.log([] + {});      // '[object Object]'
console.log({} + []);      // '[object Object]' (as an expression)
```
Arrays stringify to `''`; plain objects to `'[object Object]'`.

**Q4.**
```js
console.log(true + true);    // 2
console.log(true + 'true');  // 'truetrue'
```
Booleans coerce to 1/0 for numeric addition, to their string form for concatenation.

**Q5.**
```js
console.log(0.1 + 0.2);              // 0.30000000000000004
console.log(0.1 + 0.2 === 0.3);      // false
```
IEEE 754 floating point can't represent 0.1 or 0.2 exactly. Compare with an epsilon.

**Q6.**
```js
console.log(null + 1);        // 1
console.log(undefined + 1);   // NaN
```
`null` coerces to 0; `undefined` coerces to `NaN`.

**Q7.**
```js
console.log('b' + 'a' + +'a' + 'a');  // 'baNaNa'
```
Unary `+` on `'a'` gives `NaN`, which stringifies to `'NaN'`.

**Q8.**
```js
console.log(typeof NaN);      // 'number'
console.log(NaN === NaN);     // false
```
`NaN` is a numeric value that equals nothing, including itself.

**Q9.**
```js
console.log(typeof null);            // 'object'
console.log(typeof undefined);       // 'undefined'
console.log(typeof typeof 1);        // 'string'
```
`typeof null` is a legacy bug; `typeof` always yields a string, so nesting gives `'string'`.

**Q10.**
```js
console.log(0 == '0');     // true
console.log(0 == '');      // true
console.log('0' == '');    // false
```
`==` coerces both sides to numbers, but two strings compare directly as strings.

**Q11.**
```js
console.log(null == undefined);    // true
console.log(null === undefined);   // false
console.log(null == 0);            // false
```
`null` and `undefined` are loosely equal only to each other — special-cased in the spec.

**Q12.**
```js
console.log([] == false);    // true
console.log([0] == false);   // true
console.log([1] == true);    // true
```
Arrays stringify then convert to number: `[]`→`''`→0, `[0]`→`'0'`→0, `[1]`→`'1'`→1.

**Q13.**
```js
console.log(2 + 3 * 4);       // 14
console.log((2 + 3) * 4);     // 20
let x = (1, 2, 3);
console.log(x);               // 3
```
Standard precedence; the comma operator returns its last expression.

**Q14.**
```js
console.log(1 < 2 < 3);   // true
console.log(3 > 2 > 1);   // false
```
Evaluates left to right: `3 > 2` → `true` → coerced to 1, and `1 > 1` is false.

**Q15.**
```js
console.log([1,2,3] + [4,5,6]);   // '1,2,34,5,6'
```
Both arrays stringify via `join(',')`, then concatenate.

---

## Hoisting & scope

**Q16.**
```js
console.log(a);   // undefined
var a = 5;
```
`var` is hoisted and initialized to `undefined`.

**Q17.**
```js
console.log(b);   // ReferenceError
let b = 5;
```
`let` is hoisted but sits in the temporal dead zone.

**Q18.**
```js
foo();   // 'foo'
function foo() { console.log('foo'); }

bar();   // TypeError: bar is not a function
var bar = function () {};
```
Function declarations hoist whole; expressions only hoist the `var` binding as `undefined`.

**Q19.**
```js
var x = 1;
function f() {
  console.log(x);   // undefined
  var x = 2;
}
f();
```
The inner `var x` shadows the outer one and is hoisted as `undefined`.

**Q20.**
```js
function f() {
  if (true) { var a = 1; let b = 2; }
  console.log(a);   // 1
  console.log(b);   // ReferenceError
}
```
`var` is function-scoped; `let` is block-scoped.

**Q21.**
```js
const obj = { a: 1 };
obj.a = 2;        // fine
obj = { a: 3 };   // TypeError: Assignment to constant variable
```
`const` freezes the binding, not the value.

**Q22.**
```js
function f(a, b = a * 2) { console.log(b); }
f(3);   // 6
function g(a = b, b = 2) { console.log(a); }
g();    // ReferenceError
```
Defaults evaluate left to right; referencing a later parameter hits its TDZ.

---

## Closures

**Q23.**
```js
for (var i = 0; i < 3; i++) setTimeout(() => console.log(i), 0);
// 3, 3, 3
for (let j = 0; j < 3; j++) setTimeout(() => console.log(j), 0);
// 0, 1, 2
```
`var` has one shared binding; `let` creates a fresh binding per iteration.

**Q24.**
```js
function counter() {
  let c = 0;
  return () => ++c;
}
const inc = counter();
console.log(inc(), inc(), inc());   // 1 2 3
```
The returned closure keeps `c` alive across calls.

**Q25.**
```js
const fns = [];
for (var i = 0; i < 3; i++) {
  (function (i) { fns.push(() => i); })(i);
}
console.log(fns.map(f => f()));   // [0, 1, 2]
```
The IIFE creates a new scope per iteration — the pre-ES6 fix.

**Q26.**
```js
let x = 1;
function outer() {
  console.log(x);   // 1
  let y = 2;
  function inner() { console.log(x, y); }   // 1 2
  inner();
}
outer();
```
Lexical scoping — inner functions see all enclosing scopes.

---

## Event loop & async

**Q27.**
```js
console.log('1');
setTimeout(() => console.log('2'), 0);
Promise.resolve().then(() => console.log('3'));
console.log('4');
// 1, 4, 3, 2
```
Sync first, then the full microtask queue, then macrotasks.

**Q28.**
```js
Promise.resolve()
  .then(() => console.log('a'))
  .then(() => console.log('b'));
setTimeout(() => console.log('c'), 0);
console.log('d');
// d, a, b, c
```
Chained `.then`s are microtasks drained fully before any macrotask.

**Q29.**
```js
async function f() {
  console.log('A');
  await null;
  console.log('B');
}
console.log('start'); f(); console.log('end');
// start, A, end, B
```
An async function runs synchronously until the first `await`, then yields.

**Q30.**
```js
setTimeout(() => console.log('t1'), 0);
setTimeout(() => console.log('t2'), 0);
Promise.resolve().then(() => console.log('p'));
// p, t1, t2
```
Microtasks precede all macrotasks regardless of scheduling order.

**Q31.**
```js
async function f() { return 1; }
f().then(v => console.log(v));   // 1
console.log(f());                 // Promise { ... }
```
`async` always wraps the return in a promise.

**Q32.**
```js
try { Promise.reject(new Error('x')); }
catch (e) { console.log('caught'); }
// UnhandledPromiseRejection — "caught" never logs
```
`try/catch` can't catch an async rejection; use `.catch()` or `await` inside the try.

**Q33.**
```js
const arr = [1, 2, 3];
arr.forEach(async (n) => { await delay(100); console.log(n); });
console.log('done');
// 'done' first, then 1, 2, 3 (roughly together)
```
`forEach` ignores returned promises — it doesn't await anything.

**Q34.**
```js
console.log(await Promise.all([1, Promise.resolve(2)]));   // [1, 2]
console.log(await Promise.race([delay(100, 'slow'), 'fast']));  // 'fast'
```
`Promise.all` wraps non-promises; `race` settles on the first settled value.

---

## `this` binding

**Q35.**
```js
const obj = {
  name: 'A',
  regular() { return this.name; },
  arrow: () => this?.name,
};
console.log(obj.regular());   // 'A'
console.log(obj.arrow());     // undefined
```
Arrow functions inherit `this` lexically, not from the call site.

**Q36.**
```js
const obj = { name: 'A', get() { return this.name; } };
const fn = obj.get;
console.log(fn());   // undefined (or TypeError in strict mode)
```
Detaching a method loses its implicit binding.

**Q37.**
```js
const obj = {
  name: 'A',
  greet() {
    setTimeout(function () { console.log(this.name); }, 0);
  },
};
obj.greet();   // undefined
```
The timer calls the callback with no receiver — use an arrow function.

**Q38.**
```js
function f() { return this; }
console.log(f.call({ a: 1 }));      // { a: 1 }
console.log(f.bind({ b: 2 })());    // { b: 2 }
const g = () => this;
console.log(g.call({ c: 3 }));      // NOT { c: 3 }
```
Arrow functions ignore `call`/`apply`/`bind` for `this`.

**Q39.**
```js
class A {
  x = 1;
  getX() { return this.x; }
}
const a = new A();
const fn = a.getX;
console.log(fn());   // TypeError — class bodies are strict mode
```
Class methods aren't auto-bound; detaching loses `this`.

---

## Arrays & objects

**Q40.**
```js
const arr = [1, 2, 3];
arr[10] = 99;
console.log(arr.length);              // 11
console.log(arr.filter(Boolean));     // [1, 2, 3, 99]
```
Assigning past the end extends `length` with empty slots, which `filter` skips.

**Q41.**
```js
console.log(new Array(3));                // [ <3 empty items> ]
console.log(new Array(3).map(() => 1));   // [ <3 empty items> ]
console.log(Array.from({length: 3}, () => 1));  // [1, 1, 1]
```
`map` skips empty slots entirely; `Array.from` actually creates elements.

**Q42.**
```js
console.log([10, 9, 1, 2].sort());              // [1, 10, 2, 9]
console.log([10, 9, 1, 2].sort((a,b) => a-b));  // [1, 2, 9, 10]
```
Default sort compares as strings.

**Q43.**
```js
const obj = {};
obj[1] = 'a'; obj['1'] = 'b'; obj[{}] = 'c';
console.log(obj);   // { '1': 'b', '[object Object]': 'c' }
```
Object keys are stringified, so `1` and `'1'` collide.

**Q44.**
```js
const o = Object.freeze({ a: 1, nested: { b: 2 } });
o.a = 9; o.nested.b = 9;
console.log(o.a, o.nested.b);   // 1 9
```
`freeze` is shallow.

**Q45.**
```js
const a = { x: 1 };
const b = { ...a };
b.x = 2;
console.log(a.x, b.x);   // 1 2

const c = { n: { x: 1 } };
const d = { ...c };
d.n.x = 2;
console.log(c.n.x);      // 2
```
Spread copies one level — nested references are shared.

**Q46.**
```js
console.log([1,2,3] === [1,2,3]);   // false
console.log({a:1} === {a:1});       // false
```
Objects compare by reference, never by structure.

**Q47.**
```js
const arr = [1,2,3];
const copy = arr;
copy.push(4);
console.log(arr);   // [1,2,3,4]
```
Assignment copies the reference, not the array.

**Q48.**
```js
console.log(JSON.stringify({ a: undefined, b: () => {}, c: 1 }));
// '{"c":1}'
```
`JSON.stringify` drops `undefined`, functions, and symbols.

**Q49.**
```js
console.log([..."hello"]);          // ['h','e','l','l','o']
console.log(Object.keys([1,2,3]));  // ['0','1','2']
```
Strings are iterable; array indices are string keys.

---

## Misc gotchas

**Q50.**
```js
function f() {
  try { return 1; }
  finally { console.log('finally'); }
}
console.log(f());   // 'finally' then 1

function g() {
  try { return 1; }
  finally { return 2; }
}
console.log(g());   // 2
```
`finally` always runs, and a `return` inside it overrides the pending return.

**Q51.**
```js
console.log((function () { return typeof arguments; })());   // 'object'
console.log((() => { return typeof arguments; })());          // ReferenceError
```
Arrow functions have no `arguments` object.

**Q52.**
```js
let a = 1;
{ let a = 2; console.log(a); }   // 2
console.log(a);                   // 1
```
Block scoping shadows the outer binding within the block only.
