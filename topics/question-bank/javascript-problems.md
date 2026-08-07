# JavaScript Problem-Solving — Question Bank

## Metadata

- Difficulty: Beginner to Intermediate
- Experience Level: 1–6 years
- Last Updated: 2026-08-07
- Format: Problem → solution → complexity note. Overlaps deliberately with `topics/javascript/js-coding-problems.md`; this file favors breadth over depth.
- Purpose: The live-coding warm-up round — problems you should be able to write without thinking.

---

## Q1. Remove duplicates from an array

```js
const dedupe = (arr) => [...new Set(arr)];
// dedupe([1,2,2,3,1]) -> [1,2,3]
```
O(n). `Set` dedupes primitives by value, objects by reference.

---

## Q2. Find all even numbers

```js
const evens = (arr) => arr.filter((n) => n % 2 === 0);
```
O(n). Works for negatives — `-4 % 2 === 0` in JS.

---

## Q3. Check if a string is a palindrome

```js
function isPalindrome(str) {
  const s = str.toLowerCase().replace(/[^a-z0-9]/g, '');
  return s === [...s].reverse().join('');
}
```
O(n). Stripping punctuation and casing is the detail interviewers check for.

---

## Q4. Factorial (iterative + recursive)

```js
const factIter = (n) => { let r = 1; for (let i = 2; i <= n; i++) r *= i; return r; };
const factRec = (n) => (n <= 1 ? 1 : n * factRec(n - 1));
```
Iterative O(1) space; recursive O(n) stack and risks overflow for large n.

---

## Q5. Longest word in a string

```js
const longest = (s) => s.split(/\s+/).reduce((a, w) => (w.length > a.length ? w : a), '');
```
O(n). `>` keeps the first on ties; `>=` keeps the last.

---

## Q6. Smallest word in a string

```js
const shortest = (s) => s.split(/\s+/).reduce((a, w) => (w.length < a.length ? w : a));
```
O(n). No initial value here — the first word seeds the accumulator.

---

## Q7. Find the max without `Math.max`

```js
const max = (arr) => arr.reduce((m, n) => (n > m ? n : m), -Infinity);
```
O(n). `-Infinity` handles the empty-array case gracefully.

---

## Q8. Check if a number is prime

```js
function isPrime(n) {
  if (n < 2) return false;
  for (let i = 2; i * i <= n; i++) if (n % i === 0) return false;
  return true;
}
```
O(√n) — a factor above √n implies one below it, already checked.

---

## Q9. Reverse a string without `.reverse()`

```js
function reverse(str) {
  let out = '';
  for (let i = str.length - 1; i >= 0; i--) out += str[i];
  return out;
}
```
O(n).

---

## Q10. Sum of every third element

```js
const sumThirds = (arr) => arr.reduce((s, n, i) => ((i + 1) % 3 === 0 ? s + n : s), 0);
```
O(n). Confirm whether "third" is 1-indexed before coding.

---

## Q11. Fibonacci (three ways)

```js
const fibRec = (n) => (n <= 1 ? n : fibRec(n-1) + fibRec(n-2));            // O(2^n)
const fibIter = (n) => { let [a,b]=[0,1]; for(let i=0;i<n;i++) [a,b]=[b,a+b]; return a; }; // O(n)/O(1)
function fibMemo(n, c = new Map()) {
  if (n <= 1) return n;
  if (c.has(n)) return c.get(n);
  const r = fibMemo(n-1,c) + fibMemo(n-2,c);
  c.set(n, r); return r;
}
```
Bring up the exponential blowup unprompted — that's what's being tested.

---

## Q12. Longest run of consecutive 1s

```js
function longestOnes(arr) {
  let max = 0, cur = 0;
  for (const b of arr) { cur = b === 1 ? cur + 1 : 0; max = Math.max(max, cur); }
  return max;
}
```
O(n), O(1) space. The "reset a counter on break" pattern.

---

## Q13. Merge two sorted arrays

```js
function merge(a, b) {
  const out = []; let i = 0, j = 0;
  while (i < a.length && j < b.length) out.push(a[i] <= b[j] ? a[i++] : b[j++]);
  return out.concat(a.slice(i), b.slice(j));
}
```
O(n+m). This is merge sort's merge step.

---

## Q14. Check if two strings are anagrams

```js
const isAnagram = (a, b) => {
  const norm = (s) => s.toLowerCase().replace(/[^a-z0-9]/g,'').split('').sort().join('');
  return norm(a) === norm(b);
};
```
O(n log n) from the sort. A frequency-map version is O(n).

---

## Q15. Character frequency count

```js
const freq = (s) => [...s].reduce((m, c) => ({ ...m, [c]: (m[c] || 0) + 1 }), {});
```
O(n) time (the spread makes this O(n²) — use a mutating accumulator for real O(n)).

---

## Q16. Remove duplicate objects by key

```js
function uniqueBy(arr, key) {
  const seen = new Set();
  return arr.filter((o) => !seen.has(o[key]) && seen.add(o[key]));
}
```
O(n). `Set.add` returns the set (truthy), so the `&&` short-circuit works.

---

## Q17. Find the largest element in a nested array

```js
function maxNested(arr) {
  return arr.reduce((m, x) => Math.max(m, Array.isArray(x) ? maxNested(x) : x), -Infinity);
}
```
O(n) across all levels. Recursive since depth is unknown.

---

## Q18. Flatten a nested array

```js
const flatten = (arr) =>
  arr.reduce((f, x) => f.concat(Array.isArray(x) ? flatten(x) : x), []);
// built-in: arr.flat(Infinity)
```
O(n). Mention `.flat(Infinity)` exists — then show you can implement it.

---

## Q19. Quicksort (ascending and descending)

```js
function quicksort(arr, dir = 'asc') {
  if (arr.length <= 1) return arr;
  const [p, ...rest] = arr;
  const cmp = dir === 'asc' ? (n) => n < p : (n) => n > p;
  return [...quicksort(rest.filter(cmp), dir), p, ...quicksort(rest.filter(n => !cmp(n)), dir)];
}
```
Average O(n log n), worst O(n²) with a poor pivot on sorted input.

---

## Q20. Reverse the words in a sentence

```js
const reverseOrder = (s) => s.trim().split(/\s+/).reverse().join(' ');
const reverseEach  = (s) => s.split(' ').map(w => [...w].reverse().join('')).join(' ');
```
Both O(n). Always clarify which variant is meant — the question is ambiguous on purpose.

---

## Q21. Convert a string to an object

```js
const toObj = (s) =>
  s.split('&').reduce((o, pair) => {
    const [k, v] = pair.split('=');
    return { ...o, [k]: v };
  }, {});
// 'a=1&b=2' -> { a: '1', b: '2' }
```
O(n). The query-string parsing pattern.

---

## Q22. Product of the next two elements

```js
const productNextTwo = (arr) =>
  arr.slice(0, -2).map((_, i) => arr[i + 1] * arr[i + 2]);
// [1,2,3,4,5] -> [6, 12, 20]
```
O(n). Confirm the exact definition with an example first — sources differ.

---

## Q23. Second largest number

```js
function secondLargest(arr) {
  let a = -Infinity, b = -Infinity;
  for (const n of arr) {
    if (n > a) { b = a; a = n; }
    else if (n > b && n < a) b = n;
  }
  return b === -Infinity ? null : b;
}
```
O(n) single pass. The `n < a` guard handles duplicate maxima.

---

## Q24. Two-sum (find a pair adding to a target)

```js
function twoSum(arr, target) {
  const seen = new Map();
  for (let i = 0; i < arr.length; i++) {
    if (seen.has(target - arr[i])) return [seen.get(target - arr[i]), i];
    seen.set(arr[i], i);
  }
  return null;
}
```
O(n) with a hash map, versus O(n²) brute force.

---

## Q25. Run-length encoding

```js
function rle(str) {
  let out = '', count = 1;
  for (let i = 1; i <= str.length; i++) {
    if (str[i] === str[i-1]) count++;
    else { out += str[i-1] + count; count = 1; }
  }
  return out;
}
// 'aaabbbcccc' -> 'a3b3c4'
```
O(n). The loop runs one past the end to flush the final run.

---

## Q26. Capitalize the first letter of each word

```js
const titleCase = (s) =>
  s.split(' ').map(w => w.charAt(0).toUpperCase() + w.slice(1).toLowerCase()).join(' ');
```
O(n).

---

## Q27. Count vowels in a string

```js
const countVowels = (s) => (s.match(/[aeiou]/gi) || []).length;
```
O(n). `.match` returns `null` on no matches — guard it.

---

## Q28. Check if an array is sorted

```js
const isSorted = (arr) => arr.every((n, i) => i === 0 || arr[i-1] <= n);
```
O(n), short-circuits on the first violation.

---

## Q29. Chunk an array into groups of N

```js
const chunk = (arr, size) =>
  Array.from({ length: Math.ceil(arr.length / size) }, (_, i) =>
    arr.slice(i * size, i * size + size));
// chunk([1,2,3,4,5], 2) -> [[1,2],[3,4],[5]]
```
O(n).

---

## Q30. Find missing number in 1..n

```js
const missing = (arr, n) => (n * (n + 1)) / 2 - arr.reduce((s, x) => s + x, 0);
```
O(n), O(1) space using the arithmetic series sum — better than sorting.

---

## Q31. Group array of objects by a key

```js
const groupBy = (arr, key) =>
  arr.reduce((acc, o) => {
    (acc[o[key]] ||= []).push(o);
    return acc;
  }, {});
```
O(n). `||=` (logical OR assignment) keeps it terse.

---

## Q32. Debounce and throttle

```js
const debounce = (fn, ms) => {
  let t;
  return (...a) => { clearTimeout(t); t = setTimeout(() => fn(...a), ms); };
};
const throttle = (fn, ms) => {
  let last = 0;
  return (...a) => { const now = Date.now(); if (now - last >= ms) { last = now; fn(...a); } };
};
```
Debounce waits for a pause; throttle caps the rate. See `coding-questions/build-from-scratch.md` for edge-option versions.
