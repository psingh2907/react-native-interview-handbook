# JavaScript Coding Problems

> **Scope:** The "write a function that..." staples that show up in phone screens and take-homes — plain JS/algorithmic, not React-specific (see `topics/react/` and `coding-questions/` for those). Format: Problem → Solution → Complexity/notes.
>
> **Sourcing note:** Original implementations written for this repo. These are well-known, standard problems (dedupe, palindrome, Fibonacci, etc.) — the *problems* themselves are generic interview staples with no single canonical source; the solutions here are written fresh, not copied.

---

## 1. Remove duplicates from an array

```js
function removeDuplicates(arr) {
  return [...new Set(arr)];
}

// removeDuplicates([1, 2, 2, 3, 1]) -> [1, 2, 3]
```

**Notes:** `Set` only dedupes by `===`-style equality (so objects with identical shape but different references stay distinct). O(n) time, O(n) space. Without `Set`: `arr.filter((item, i) => arr.indexOf(item) === i)` — same result, O(n²).

---

## 2. Find all even numbers in an array

```js
function findEvens(arr) {
  return arr.filter((n) => n % 2 === 0);
}

// findEvens([1, 2, 3, 4, 5, 6]) -> [2, 4, 6]
```

**Notes:** O(n). Watch for negative numbers: `-4 % 2 === 0` still holds in JS (unlike some languages where modulo of negatives behaves differently), so this works correctly for negatives too.

---

## 3. Check if a string is a palindrome

```js
function isPalindrome(str) {
  const cleaned = str.toLowerCase().replace(/[^a-z0-9]/g, '');
  return cleaned === [...cleaned].reverse().join('');
}

// isPalindrome('A man, a plan, a canal: Panama') -> true
```

**Notes:** O(n). Stripping non-alphanumeric characters and lowercasing first is the detail interviewers check for — a naive `str === str.split('').reverse().join('')` fails on punctuation/casing/spacing.

---

## 4. Factorial (iterative and recursive)

```js
function factorialIterative(n) {
  let result = 1;
  for (let i = 2; i <= n; i++) result *= i;
  return result;
}

function factorialRecursive(n) {
  if (n <= 1) return 1;
  return n * factorialRecursive(n - 1);
}

// factorialIterative(5) -> 120
```

**Notes:** Iterative: O(n) time, O(1) space. Recursive: O(n) time, O(n) space (call stack) — and risks a stack overflow for large `n` since JS has no guaranteed tail-call optimization in most engines despite it being in the ES6 spec.

---

## 5. Longest word in a string

```js
function longestWord(str) {
  return str.split(/\s+/).reduce((longest, word) =>
    word.length > longest.length ? word : longest, '');
}

// longestWord('the quick brown fox') -> 'quick'
```

**Notes:** O(n). Ties go to the first word encountered (`>` not `>=`); flip the comparison for "last longest word wins" instead.

---

## 6. Find the maximum number in an array without `Math.max`

```js
function findMax(arr) {
  return arr.reduce((max, n) => (n > max ? n : max), -Infinity);
}

// findMax([3, 7, 2, 9, 4]) -> 9
```

**Notes:** O(n). Starting the accumulator at `-Infinity` (rather than `arr[0]`) handles an empty array gracefully, returning `-Infinity` instead of throwing or returning `undefined`.

---

## 7. Check if a number is prime

```js
function isPrime(n) {
  if (n < 2) return false;
  for (let i = 2; i * i <= n; i++) {
    if (n % i === 0) return false;
  }
  return true;
}

// isPrime(17) -> true, isPrime(18) -> false
```

**Notes:** O(√n) — the loop only needs to check divisors up to `√n`, since any factor larger than `√n` would have a corresponding factor smaller than `√n` already checked.

---

## 8. Reverse a string without built-in `.reverse()`

```js
function reverseString(str) {
  let result = '';
  for (let i = str.length - 1; i >= 0; i--) result += str[i];
  return result;
}

// reverseString('hello') -> 'olleh'
```

**Notes:** O(n). The `[...str].reverse().join('')` one-liner is the idiomatic version in real code; this manual version is what interviewers usually want to see you can write from scratch.

---

## 9. Fibonacci sequence (recursive, memoized, and iterative)

```js
// naive recursive — O(2^n), exponential blowup
function fibRecursive(n) {
  if (n <= 1) return n;
  return fibRecursive(n - 1) + fibRecursive(n - 2);
}

// memoized — O(n) time, O(n) space
function fibMemo(n, cache = new Map()) {
  if (n <= 1) return n;
  if (cache.has(n)) return cache.get(n);
  const result = fibMemo(n - 1, cache) + fibMemo(n - 2, cache);
  cache.set(n, result);
  return result;
}

// iterative — O(n) time, O(1) space
function fibIterative(n) {
  let [a, b] = [0, 1];
  for (let i = 0; i < n; i++) [a, b] = [b, a + b];
  return a;
}

// fibIterative(10) -> 55
```

**Notes:** The naive version recomputes the same subproblems exponentially many times — a strong candidate to bring up "how would you optimize this" unprompted, since interviewers are usually specifically probing for whether you recognize the overlapping-subproblems pattern.

---

## 10. Find the longest run of consecutive 1s in a binary array

```js
function longestConsecutiveOnes(arr) {
  let maxRun = 0;
  let current = 0;
  for (const bit of arr) {
    current = bit === 1 ? current + 1 : 0;
    maxRun = Math.max(maxRun, current);
  }
  return maxRun;
}

// longestConsecutiveOnes([1, 1, 0, 1, 1, 1, 0, 1]) -> 3
```

**Notes:** O(n) single pass, O(1) space. Classic "reset a running counter on break" pattern — the same shape reused for longest-substring/longest-subarray problems generally.

---

## 11. Merge two sorted arrays into one sorted array

```js
function mergeSorted(a, b) {
  const result = [];
  let i = 0, j = 0;
  while (i < a.length && j < b.length) {
    result.push(a[i] <= b[j] ? a[i++] : b[j++]);
  }
  return result.concat(a.slice(i), b.slice(j));
}

// mergeSorted([1, 3, 5], [2, 4, 6]) -> [1, 2, 3, 4, 5, 6]
```

**Notes:** O(n + m) time, O(n + m) space — this is literally the merge step of merge sort, worth mentioning since it often leads into "now implement merge sort" as a follow-up.

---

## 12. Check if two strings are anagrams

```js
function isAnagram(a, b) {
  const normalize = (str) => str.toLowerCase().replace(/[^a-z0-9]/g, '').split('').sort().join('');
  return normalize(a) === normalize(b);
}

// isAnagram('listen', 'silent') -> true
```

**Notes:** O(n log n) due to the sort. An O(n) alternative: build a character-frequency map for each string and compare maps — faster for long strings, more code to write under interview pressure.

```js
function isAnagramFast(a, b) {
  if (a.length !== b.length) return false;
  const counts = {};
  for (const ch of a) counts[ch] = (counts[ch] || 0) + 1;
  for (const ch of b) {
    if (!counts[ch]) return false;
    counts[ch]--;
  }
  return true;
}
```

---

## 13. Remove duplicate objects from an array by a key

```js
function uniqueByKey(arr, key) {
  const seen = new Set();
  return arr.filter((item) => {
    if (seen.has(item[key])) return false;
    seen.add(item[key]);
    return true;
  });
}

// uniqueByKey([{id: 1}, {id: 2}, {id: 1}], 'id') -> [{id: 1}, {id: 2}]
```

**Notes:** O(n). This is the "why `[...new Set(arr)]` doesn't work for objects" follow-up to Q1 — `Set` dedupes primitives by value but objects by reference, so two structurally-identical-but-distinct objects would both survive a plain `Set` dedupe; deduping by a specific key sidesteps that.

---

## 14. Find the largest element in a nested array (arbitrary depth)

```js
function findLargestNested(arr) {
  let max = -Infinity;
  for (const item of arr) {
    if (Array.isArray(item)) {
      max = Math.max(max, findLargestNested(item));
    } else {
      max = Math.max(max, item);
    }
  }
  return max;
}

// findLargestNested([1, [2, [3, 9], 4], 5]) -> 9
```

**Notes:** O(n) where n is the total number of elements across all nesting levels. Recursive by nature since the nesting depth is unknown ahead of time — an iterative version would need an explicit stack to simulate the recursion.

---

## 15. Count character frequency in a string

```js
function charFrequency(str) {
  const counts = {};
  for (const ch of str) counts[ch] = (counts[ch] || 0) + 1;
  return counts;
}

// charFrequency('hello') -> { h: 1, e: 1, l: 2, o: 1 }
```

**Notes:** O(n) time, O(k) space where k is the number of distinct characters. The `for...of` iterates by Unicode code point (not UTF-16 code unit), which matters for correctness with emoji/multi-byte characters — a plain indexed loop (`str[i]`) would split surrogate pairs incorrectly.

---

## 16. Quicksort (ascending and descending)

```js
function quicksort(arr, order = 'asc') {
  if (arr.length <= 1) return arr;
  const [pivot, ...rest] = arr;
  const compare = order === 'asc' ? (a, b) => a < b : (a, b) => a > b;
  const left = rest.filter((n) => compare(n, pivot));
  const right = rest.filter((n) => !compare(n, pivot));
  return [...quicksort(left, order), pivot, ...quicksort(right, order)];
}

// quicksort([5, 2, 9, 1, 5, 6]) -> [1, 2, 5, 5, 6, 9]
// quicksort([5, 2, 9, 1, 5, 6], 'desc') -> [9, 6, 5, 5, 2, 1]
```

**Notes:** Average O(n log n), worst case O(n²) (already-sorted input with first-element pivot is the classic worst case — real implementations use median-of-three or random pivot selection to avoid this). This version favors readability (functional, allocates new arrays) over in-place efficiency — worth mentioning the in-place Lomuto/Hoare partition version exists and is what production sort implementations actually use.

---

## 17. Reverse the words in a sentence (keep word order intact, reverse each word... or reverse word order — both variants)

```js
// reverse the order of words, keep each word intact
function reverseWordOrder(str) {
  return str.trim().split(/\s+/).reverse().join(' ');
}

// reverseWordOrder('the sky is blue') -> 'blue is sky the'

// reverse each individual word, keep word order intact
function reverseEachWord(str) {
  return str.split(' ').map((word) => [...word].reverse().join('')).join(' ');
}

// reverseEachWord('the sky is blue') -> 'eht yks si eulb'
```

**Notes:** Both O(n). This question is frequently asked ambiguously on purpose ("reverse the words") — always clarify which of the two the interviewer means before coding either one.

---

## 18. Flatten a nested array (arbitrary depth, without `Array.prototype.flat`)

```js
function flatten(arr) {
  return arr.reduce((flat, item) =>
    flat.concat(Array.isArray(item) ? flatten(item) : item), []);
}

// flatten([1, [2, [3, [4, 5]], 6]]) -> [1, 2, 3, 4, 5, 6]
```

**Notes:** O(n) total elements. `arr.flat(Infinity)` is the built-in one-liner for arbitrary depth — interviewers asking this want to see you can implement what `.flat()` does under the hood, typically as a follow-up to "do you know a built-in for this."

---

## 19. Convert a flat object with dot-notation keys into a nested object

```js
function unflatten(obj) {
  const result = {};
  for (const [key, value] of Object.entries(obj)) {
    const parts = key.split('.');
    let current = result;
    parts.forEach((part, i) => {
      if (i === parts.length - 1) {
        current[part] = value;
      } else {
        current[part] = current[part] || {};
        current = current[part];
      }
    });
  }
  return result;
}

// unflatten({ 'user.name': 'Alice', 'user.age': 30, 'active': true })
// -> { user: { name: 'Alice', age: 30 }, active: true }
```

**Notes:** O(n × d) where d is average key depth. This comes up in config-parsing and form-data contexts (e.g., reconstructing nested API payloads from flat form field names like `address.city`).

---

## 20. Given an array, return a new array where each element is the product of the next two elements

```js
function productOfNextTwo(arr) {
  const result = [];
  for (let i = 0; i < arr.length - 2; i++) {
    result.push(arr[i + 1] * arr[i + 2]);
  }
  return result;
}

// productOfNextTwo([1, 2, 3, 4, 5]) -> [6, 12, 20]
// (2*3=6, 3*4=12, 4*5=20)
```

**Notes:** O(n). The exact semantics of "next two" varies by how the question is phrased in different sources (some mean current × next, not next × next-next) — always confirm the precise definition with an example before coding.

---

## 21. Find the second largest number in an array

```js
function secondLargest(arr) {
  let first = -Infinity, second = -Infinity;
  for (const n of arr) {
    if (n > first) {
      second = first;
      first = n;
    } else if (n > second && n < first) {
      second = n;
    }
  }
  return second === -Infinity ? null : second;
}

// secondLargest([3, 7, 2, 9, 9, 4]) -> 7
```

**Notes:** O(n) single pass — the interview-favored answer over `[...new Set(arr)].sort((a,b) => b-a)[1]` (O(n log n)) specifically because it's asked to test whether you reach for the O(n) approach instead of a lazy sort. Note the `n < first` guard: without it, duplicate max values (`[9, 9]`) would incorrectly report `9` as the second-largest instead of correctly finding the *next distinct* value.

---

## 22. Two-sum: find a pair of numbers in an array that add up to a target

```js
function twoSum(arr, target) {
  const seen = new Map();
  for (let i = 0; i < arr.length; i++) {
    const complement = target - arr[i];
    if (seen.has(complement)) return [seen.get(complement), i];
    seen.set(arr[i], i);
  }
  return null;
}

// twoSum([2, 7, 11, 15], 9) -> [0, 1]  (2 + 7 = 9)
```

**Notes:** O(n) time, O(n) space using a hash map — the canonical improvement over the naive O(n²) nested-loop brute force, and one of the most commonly asked warm-up DSA questions across all languages, not just JS.

---

## 23. Run-length encoding

```js
function runLengthEncode(str) {
  let result = '';
  let count = 1;
  for (let i = 1; i <= str.length; i++) {
    if (str[i] === str[i - 1]) {
      count++;
    } else {
      result += str[i - 1] + count;
      count = 1;
    }
  }
  return result;
}

// runLengthEncode('aaabbbcccc') -> 'a3b3c4'
```

**Notes:** O(n). The loop deliberately runs to `i <= str.length` (one past the end) so the final run gets flushed on the last iteration when `str[i]` is `undefined` and never equals `str[i-1]`.
