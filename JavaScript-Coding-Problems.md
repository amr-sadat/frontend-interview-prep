# 🚀 JavaScript Coding Interview Problems

> 🟢 Easy | 🟡 Medium | 🔴 Advanced

Hands-on JavaScript coding problems frequently asked in frontend and senior JS interviews — from warm-ups and array/object utilities to polyfills, async concurrency control, and DOM/runtime challenges. For conceptual and modern ECMAScript questions, see [JavaScript.md](JavaScript.md).

---

## Table of Contents

### 🟢 Easy (6)

- [🟢 P1 - Check if a string is a palindrome (and two-pointer string reversal)](#-p1-check-if-a-string-is-a-palindrome-and-two-pointer-string-reversal)
- [🟢 P2 - Check if two strings are anagrams](#-p2-check-if-two-strings-are-anagrams)
- [🟢 P3 - Remove duplicates from an array](#-p3-remove-duplicates-from-an-array)
- [🟢 P4 - Implement `sleep`, `once`, and `promisify`](#-p4-implement-sleep-once-and-promisify)
- [🟢 P5 - Implement a `classnames` utility](#-p5-implement-a-classnames-utility)
- [🟢 P6 - Chunk an array into groups of size `N`](#-p6-chunk-an-array-into-groups-of-size-n)

### 🟡 Medium (17)

- [🟡 P7 - Two Sum](#-p7-two-sum)
- [🟡 P8 - Check for balanced parentheses / brackets](#-p8-check-for-balanced-parentheses--brackets)
- [🟡 P9 - Group an array of objects by a key (`groupBy`)](#-p9-group-an-array-of-objects-by-a-key-groupby)
- [🟡 P10 - Find the most frequently occurring element](#-p10-find-the-most-frequently-occurring-element)
- [🟡 P11 - Implement `Function.prototype.bind` from scratch](#-p11-implement-functionprototypebind-from-scratch)
- [🟡 P12 - Implement `Array.prototype.map`, `filter`, and `reduce` from scratch](#-p12-implement-arrayprototypemap-filter-and-reduce-from-scratch)
- [🟡 P13 - Implement `Array.prototype.flat(depth)` for arbitrary depth](#-p13-implement-arrayprototypeflatdepth-for-arbitrary-depth)
- [🟡 P14 - Implement `debounce` (with `leading`, `trailing`, `cancel`, `flush`) and `throttle`](#-p14-implement-debounce-with-leading-trailing-cancel-flush-and-throttle)
- [🟡 P15 - Implement `memoize` (with multi-argument object support)](#-p15-implement-memoize-with-multi-argument-object-support)
- [🟡 P16 - Implement `curry`, infinite currying, and `pipe` / `compose`](#-p16-implement-curry-infinite-currying-and-pipe--compose)
- [🟡 P17 - Implement `Promise.all`, `Promise.allSettled`, `Promise.any`, and `Promise.race` from scratch](#-p17-implement-promiseall-promiseallsettled-promiseany-and-promiserace-from-scratch)
- [🟡 P18 - Implement an `EventEmitter` (`on`, `off`, `once`, `emit`)](#-p18-implement-an-eventemitter-on-off-once-emit)
- [🟡 P19 - Implement an O(1) LRU (Least Recently Used) Cache](#-p19-implement-an-o1-lru-least-recently-used-cache)
- [🟡 P20 - Implement Deep Equal (`isEqual`)](#-p20-implement-deep-equal-isequal)
- [🟡 P21 - Implement Lodash-style `get(obj, path, defaultValue)` and `set(obj, path, value)`](#-p21-implement-lodash-style-getobj-path-defaultvalue-and-setobj-path-value)
- [🟡 P22 - Flatten and unflatten nested object keys](#-p22-flatten-and-unflatten-nested-object-keys)
- [🟡 P23 - Convert a flat array with `parentId` into a nested tree](#-p23-convert-a-flat-array-with-parentid-into-a-nested-tree)

### 🔴 Advanced (10)

- [🔴 P24 - Implement your own `new` operator](#-p24-implement-your-own-new-operator)
- [🔴 P25 - Implement `instanceof` from scratch](#-p25-implement-instanceof-from-scratch)
- [🔴 P26 - Deep clone an object, handling circular references](#-p26-deep-clone-an-object-handling-circular-references)
- [🔴 P27 - Implement a `Promise` from scratch (`MyPromise`)](#-p27-implement-a-promise-from-scratch-mypromise)
- [🔴 P28 - Implement a Promise Pool / Concurrency-Limited `mapAsync`](#-p28-implement-a-promise-pool--concurrency-limited-mapasync)
- [🔴 P29 - Retry an async function with exponential backoff, jitter, and `shouldRetry`](#-p29-retry-an-async-function-with-exponential-backoff-jitter-and-shouldretry)
- [🔴 P30 - Implement a cancelable / latest-only async wrapper (`takeLatest`)](#-p30-implement-a-cancelable--latest-only-async-wrapper-takelatest)
- [🔴 P31 - Implement a Rate Limiter (Sliding Window & O(1) Token Bucket)](#-p31-implement-a-rate-limiter-sliding-window--o1-token-bucket)
- [🔴 P32 - Render a Virtual DOM JSON tree & implement `getElementsByClassName`](#-p32-render-a-virtual-dom-json-tree--implement-getelementsbyclassname)
- [🔴 P33 - Implement `JSON.stringify` from scratch](#-p33-implement-jsonstringify-from-scratch)

---

## Coding Problems

### 🟢 P1. Check if a string is a palindrome (and two-pointer string reversal)

**Problem:** Determine whether a string reads the same forwards and backwards, ignoring case and non-alphanumeric characters.

**Answer:**
```javascript
function isPalindrome(str) {
  const cleaned = str.toLowerCase().replace(/[^a-z0-9]/g, "");
  let left = 0;
  let right = cleaned.length - 1;

  while (left < right) {
    if (cleaned[left] !== cleaned[right]) return false; // short-circuits on first mismatch
    left++;
    right--;
  }
  return true;
}

isPalindrome("racecar");                         // true
isPalindrome("A man, a plan, a canal: Panama");  // true
isPalindrome("hello");                           // false
```

**Two-pointer technique & Unicode gotcha (also applies to reversing a string manually):**
- Swapping or comparing from both ends (`left++`, `right--`) avoids allocating a reversed copy and short-circuits early.
- **Unicode pitfall:** `str.split("")` splits on UTF-16 code units, corrupting surrogate pairs (emoji like `"👋"`). Use `[...str]` or `Array.from(str)` to iterate by code point, or `Intl.Segmenter` for full grapheme clusters (like family/flag emoji).

**Common follow-up — can a string be *rearranged* into a palindrome?**
A string can form a palindrome iff **at most one** character has an odd frequency:
```javascript
function canFormPalindrome(str) {
  const odd = new Set();
  for (const ch of str.toLowerCase().replace(/[^a-z0-9]/g, "")) {
    odd.has(ch) ? odd.delete(ch) : odd.add(ch);
  }
  return odd.size <= 1;
}
canFormPalindrome("carrace"); // true ('racecar')
```

---

### 🟢 P2. Check if two strings are anagrams

**Problem:** Determine if two strings contain the exact same characters with the exact same frequencies, in any order.

**Answer (O(n) frequency map — preferred over O(n log n) sorting):**
```javascript
function isAnagram(a, b) {
  const cleanA = a.toLowerCase().replace(/[^a-z0-9]/g, "");
  const cleanB = b.toLowerCase().replace(/[^a-z0-9]/g, "");
  if (cleanA.length !== cleanB.length) return false; // fast early exit

  const counts = new Map();
  for (const ch of cleanA) counts.set(ch, (counts.get(ch) ?? 0) + 1);
  for (const ch of cleanB) {
    const remaining = counts.get(ch);
    if (!remaining) return false;
    counts.set(ch, remaining - 1);
  }
  return true;
}

isAnagram("listen", "silent"); // true
isAnagram("hello", "world");   // false
```

**Interview tip:** mention the sorting one-liner (`O(n log n)`) and immediately offer the `O(n)` frequency-map version above — optimizing from sort to hash map is the standard follow-up.

---

### 🟢 P3. Remove duplicates from an array

**Problem:** Return a new array with duplicate values removed while preserving first-seen order.

**Answer:**
```javascript
// Idiomatic O(n) — Set preserves insertion order
const unique = (arr) => [...new Set(arr)];

// Deduplicate objects by a key or selector function
function uniqueBy(arr, keyFn) {
  const seen = new Set();
  const result = [];
  for (const item of arr) {
    const key = typeof keyFn === "function" ? keyFn(item) : item[keyFn];
    if (!seen.has(key)) {
      seen.add(key);
      result.push(item);
    }
  }
  return result;
}

unique([1, 2, 2, 3, 1, 4]); // [1, 2, 3, 4]
uniqueBy([{ id: 1 }, { id: 2 }, { id: 1 }], "id"); // [{ id: 1 }, { id: 2 }]
```

**Gotcha to name:** `Set` uses **`SameValueZero`** equality — it treats `NaN` as equal to `NaN` (`new Set([NaN, NaN]).size === 1`), but compares objects by **reference**, not structure. For objects, use `uniqueBy` (or a structural key).

---

### 🟢 P4. Implement `sleep`, `once`, and `promisify`

**Problem:** Implement three staple JS utility functions frequently used as quick warm-ups.

**Answer:**
```javascript
// 1. sleep(ms) — resolves after ms milliseconds
const sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

// 2. once(fn) — invokes fn at most once and caches its first return value
function once(fn) {
  let called = false;
  let result;
  return function (...args) {
    if (!called) {
      called = true;
      result = fn.apply(this, args); // preserve `this`
      fn = null; // release closure reference after first invocation
    }
    return result;
  };
}

// 3. promisify(fn) — wraps a Node-style (err, result) callback function into a Promise
function promisify(fn) {
  return function (...args) {
    return new Promise((resolve, reject) => {
      fn.call(this, ...args, (err, value) => {
        if (err) return reject(err);
        resolve(value);
      });
    });
  };
}
```

**Detail interviewers check:** forwarding `this` via `.apply(this, args)` / `.call(this, ...)` so `once` and `promisify` still work when attached as object methods, and releasing `fn = null` in `once` to avoid retaining its closure. In modern Node.js, prefer native `util.promisify` or Promise-first APIs like `fs/promises`.

---

### 🟢 P5. Implement a `classnames` utility

**Problem:** Implement `classNames(...args)` (like the popular `clsx` / `classnames` npm package) that joins truthy class names from strings, numbers, nested arrays, and `{ className: boolean }` objects.

**Answer:**
```javascript
function classNames(...args) {
  const classes = [];

  for (const arg of args) {
    if (!arg) continue; // skips false, null, undefined, "", 0, NaN

    if (typeof arg === "string" || typeof arg === "number") {
      classes.push(String(arg));
    } else if (Array.isArray(arg)) {
      const inner = classNames(...arg);
      if (inner) classes.push(inner);
    } else if (typeof arg === "object") {
      for (const [key, value] of Object.entries(arg)) {
        if (value) classes.push(key);
      }
    }
  }

  return classes.join(" ");
}

classNames("btn", ["btn-lg", { active: true, disabled: false }], null, { dark: 1 });
// "btn btn-lg active dark"
```

**Why this is asked:** tests clean type discrimination, recursion on arbitrary array nesting, and handling falsy values without extra spaces.

---

### 🟢 P6. Chunk an array into groups of size `N`

**Problem:** Split an array into sub-arrays of at most `size` elements.

**Answer:**
```javascript
function chunk(arr, size) {
  if (!Number.isInteger(size) || size <= 0) {
    throw new RangeError("Chunk size must be a positive integer");
  }
  const result = [];
  for (let i = 0; i < arr.length; i += size) {
    result.push(arr.slice(i, i + size)); // slice clamps automatically on the last chunk
  }
  return result;
}

chunk([1, 2, 3, 4, 5, 6, 7], 3); // [[1, 2, 3], [4, 5, 6], [7]]
```

**Practical use case:** batching API requests (e.g., sending 100 IDs in chunks of 20 to respect rate limits or URL length caps) and client-side pagination.

---

### 🟡 P7. Two Sum

**Problem:** Given an array of numbers and a `target`, return the indices of two numbers that add up to `target`.

**Answer (O(n) time, O(n) space):**
```javascript
function twoSum(nums, target) {
  const seen = new Map(); // value -> index
  for (let i = 0; i < nums.length; i++) {
    const complement = target - nums[i];
    if (seen.has(complement)) {
      return [seen.get(complement), i];
    }
    seen.set(nums[i], i); // insert AFTER checking so an element can't pair with itself
  }
  return [];
}

twoSum([2, 7, 11, 15], 9); // [0, 1]
```

**Key detail:** check `seen.has(complement)` **before** storing `nums[i]` so an element at index `i` can't accidentally match itself (e.g., `nums = [2, 5]`, `target = 4`).

---

### 🟡 P8. Check for balanced parentheses / brackets

**Problem:** Determine whether every opening bracket (`(`, `[`, `{`) in a string is closed by the matching bracket in the correct order.

**Answer:**
```javascript
function isBalanced(str) {
  const pairs = { ")": "(", "]": "[", "}": "{" };
  const openings = new Set(["(", "[", "{"]);
  const stack = [];

  for (const ch of str) {
    if (openings.has(ch)) {
      stack.push(ch);
    } else if (ch in pairs) {
      if (stack.pop() !== pairs[ch]) return false;
    }
  }
  return stack.length === 0; // catches unclosed openings like "((("
}

isBalanced("{[()()]}"); // true
isBalanced("{[(])}");   // false
isBalanced("(()");      // false
```

**Why a stack:** nested brackets follow **LIFO** order — simple counters fail on `")("`.

---

### 🟡 P9. Group an array of objects by a key (`groupBy`)

**Problem:** Group items in an array into an object keyed by a property name or selector function.

**Answer:**
```javascript
function groupBy(arr, keyOrFn) {
  return arr.reduce((groups, item) => {
    const key = typeof keyOrFn === "function" ? keyOrFn(item) : item[keyOrFn];
    (groups[key] ??= []).push(item);
    return groups;
  }, Object.create(null)); // null-prototype avoids collisions with "constructor", "toString", etc.
}

const people = [
  { name: "Alice", age: 25 },
  { name: "Bob", age: 30 },
  { name: "Carol", age: 25 },
];

groupBy(people, "age");
groupBy(people, (p) => (p.age >= 30 ? "senior" : "junior"));
```

**Modern note:** ES2024 added native **`Object.groupBy(arr, fn)`** and **`Map.groupBy(arr, fn)`** (also returning a null-prototype object for `Object.groupBy`). Mention it, while still implementing cleanly by hand.

---

### 🟡 P10. Find the most frequently occurring element

**Problem:** Return the element that appears most often in an array. On a tie, return the one that reached the max count first.

**Answer:**
```javascript
function mostFrequent(arr) {
  if (arr.length === 0) return undefined;
  const counts = new Map();
  let maxCount = 0;
  let result = arr[0];

  for (const item of arr) {
    const count = (counts.get(item) ?? 0) + 1;
    counts.set(item, count);
    if (count > maxCount) { // strict > keeps the first element to reach maxCount
      maxCount = count;
      result = item;
    }
  }
  return result;
}

mostFrequent([1, 3, 2, 3, 4, 3, 2]); // 3
```

**Follow-up — return ALL elements tied for most frequent:**
```javascript
function allMostFrequent(arr) {
  if (arr.length === 0) return [];
  const counts = new Map();
  let max = 0;
  for (const item of arr) {
    const c = (counts.get(item) ?? 0) + 1;
    counts.set(item, c);
    if (c > max) max = c;
  }
  return [...counts.entries()].filter(([, c]) => c === max).map(([k]) => k);
}
```

---

### 🟡 P11. Implement `Function.prototype.bind` from scratch

**Problem:** Implement `myBind(context, ...boundArgs)` replicating `Function.prototype.bind`, including partial application and `new` operator compatibility.

**Answer:**
```javascript
Function.prototype.myBind = function (context, ...boundArgs) {
  if (typeof this !== "function") {
    throw new TypeError("myBind must be called on a function");
  }
  const originalFn = this;

  function bound(...callArgs) {
    // If invoked with `new`, ignore `context` and use the newly constructed `this`
    const isNewCall = Boolean(new.target);
    return originalFn.apply(isNewCall ? this : context, [...boundArgs, ...callArgs]);
  }

  // Preserve the original prototype chain when `bound` is used as a constructor
  if (originalFn.prototype) {
    bound.prototype = Object.create(originalFn.prototype);
  }

  return bound;
};

function greet(greeting, punctuation) {
  return `${greeting}, ${this.name}${punctuation}`;
}
const boundGreet = greet.myBind({ name: "Alice" }, "Hello");
boundGreet("!"); // "Hello, Alice!"

function Person(name, role) {
  this.name = name;
  this.role = role;
}
Person.prototype.say = function () { return `${this.name} (${this.role})`; };
const BoundPerson = Person.myBind({}, "Bob");
const p = new BoundPerson("Engineer");
p.say();                // "Bob (Engineer)"
p instanceof Person;    // true
```

**Interview tip:** start with the simple 4-line version (closure + `apply`), then add `new.target` + `Object.create(originalFn.prototype)` handling for `new` calls — `new.target` is more accurate than `this instanceof bound` (which can be spoofed via `.call(instance)`). Note that ES6 `class` constructors cannot be invoked with `.apply()` and require `Reflect.construct(originalFn, [...boundArgs, ...callArgs], new.target)`.

---

### 🟡 P12. Implement `Array.prototype.map`, `filter`, and `reduce` from scratch

**Problem:** Write spec-faithful polyfills for `map`, `filter`, and `reduce` (including sparse array holes and optional `initialValue` in `reduce`).

**Answer:**
```javascript
Array.prototype.myMap = function (callback, thisArg) {
  const len = this.length;
  const result = new Array(len);
  for (let i = 0; i < len; i++) {
    if (i in this) { // skip sparse array holes, matching native spec
      result[i] = callback.call(thisArg, this[i], i, this);
    }
  }
  return result;
};

Array.prototype.myFilter = function (callback, thisArg) {
  const len = this.length;
  const result = [];
  for (let i = 0; i < len; i++) {
    if (i in this) {
      const val = this[i]; // capture before callback in case callback mutates `this[i]`
      if (callback.call(thisArg, val, i, this)) {
        result.push(val);
      }
    }
  }
  return result;
};

Array.prototype.myReduce = function (callback, initialValue) {
  const len = this.length;
  const hasInitial = arguments.length >= 2; // NOT `initialValue !== undefined`!
  let acc = initialValue;
  let startIndex = 0;

  if (!hasInitial) {
    // Find the first non-hole element
    while (startIndex < len && !(startIndex in this)) startIndex++;
    if (startIndex >= len) {
      throw new TypeError("Reduce of empty array with no initial value");
    }
    acc = this[startIndex++];
  }

  for (let i = startIndex; i < len; i++) {
    if (i in this) {
      acc = callback(acc, this[i], i, this);
    }
  }
  return acc;
};
```

**Three edge cases that make this a senior answer:**
1. Checking `arguments.length >= 2` (not `initialValue !== undefined`), because `undefined` is a valid explicit `initialValue`.
2. Throwing a `TypeError` when reducing an empty array with no `initialValue`.
3. Checking `i in this` to skip sparse holes (`[1, , 3]`).

---

### 🟡 P13. Implement `Array.prototype.flat(depth)` for arbitrary depth

**Problem:** Flatten a nested array up to `depth` levels (default `1`, supports `Infinity`), skipping empty slots like native `.flat()`.

**Answer:**
```javascript
function customFlat(arr, depth = 1, result = []) {
  for (let i = 0; i < arr.length; i++) {
    if (!(i in arr)) continue; // native Array.prototype.flat strips sparse holes
    const item = arr[i];
    if (Array.isArray(item) && depth > 0) {
      customFlat(item, depth - 1, result); // shared accumulator avoids O(n²) spread copies & argument-stack limits
    } else {
      result.push(item);
    }
  }
  return result;
}

customFlat([1, [2, [3, [4]]]]);            // [1, 2, [3, [4]]]
customFlat([1, [2, [3, [4]]]], 2);         // [1, 2, 3, [4]]
customFlat([1, [2, [3, [4]]]], Infinity);  // [1, 2, 3, 4]
customFlat([1, , 3], 0);                   // [1, 3] (shallow copy, holes removed)
```

**Iterative alternative (avoids call-stack overflow on deeply nested arrays):** use an explicit stack of `[item, currentDepth]` pairs and `reverse()` at the end.

---

### 🟡 P14. Implement `debounce` (with `leading`, `trailing`, `cancel`, `flush`) and `throttle`

**Problem:** Implement production-ready `debounce` (supporting `leading`, `trailing`, `.cancel()`, `.flush()`) and `throttle` (supporting trailing call so the final event isn't lost).

**Answer:**
```javascript
function debounce(fn, delay, { leading = false, trailing = true } = {}) {
  let timer = null;
  let lastArgs = null;
  let lastThis = null;

  function invoke() {
    const args = lastArgs;
    const ctx = lastThis;
    lastArgs = lastThis = null;
    fn.apply(ctx, args);
  }

  function debounced(...args) {
    const isFirstInBurst = timer === null;
    lastArgs = args;
    lastThis = this;

    if (timer !== null) clearTimeout(timer);

    timer = setTimeout(() => {
      timer = null;
      if (trailing && lastArgs !== null) invoke();
    }, delay);

    if (leading && isFirstInBurst) invoke();
  }

  debounced.cancel = () => {
    if (timer !== null) clearTimeout(timer);
    timer = lastArgs = lastThis = null;
  };

  debounced.flush = () => {
    if (timer !== null) {
      clearTimeout(timer);
      timer = null;
      if (trailing && lastArgs !== null) invoke();
    }
  };

  return debounced;
}

// Throttle with trailing call (guarantees the final state after a burst is delivered)
function throttle(fn, interval) {
  let lastTime = 0;
  let timer = null;
  let lastArgs = null;
  let lastThis = null;

  return function (...args) {
    const now = Date.now();
    const remaining = interval - (now - lastTime);

    if (remaining <= 0) {
      if (timer) {
        clearTimeout(timer);
        timer = null;
      }
      lastTime = now;
      fn.apply(this, args);
    } else {
      lastArgs = args;
      lastThis = this;
      if (!timer) {
        timer = setTimeout(() => {
          lastTime = Date.now();
          timer = null;
          const argsToCall = lastArgs;
          const ctxToCall = lastThis;
          lastArgs = lastThis = null;
          fn.apply(ctxToCall, argsToCall);
        }, remaining);
      }
    }
  };
}
```

**Why interviewers love the `.cancel()` / `.flush()` follow-up:** in SPAs, calling `debounced.cancel()` on component unmount prevents memory leaks and stale state updates; `.flush()` ensures pending saves run before page navigation.

---

### 🟡 P15. Implement `memoize` (with multi-argument object support)

**Problem:** Implement a `memoize(fn, resolver)` helper that caches results of pure functions without relying on fragile `JSON.stringify` keys.

**Answer:**
```javascript
// Clean version with optional custom key resolver (like Lodash's _.memoize)
function memoize(fn, resolver) {
  const cache = new Map();

  function memoized(...args) {
    const key = resolver ? resolver.apply(this, args) : args[0];
    if (cache.has(key)) return cache.get(key);
    const result = fn.apply(this, args);
    cache.set(key, result);
    return result;
  }

  memoized.cache = cache; // allows callers to clear() or inspect cache
  return memoized;
}

// Multi-argument reference-equality memoize using a Map/WeakMap trie (object keys won't leak memory!)
function memoizeArgs(fn) {
  const createNode = () => ({
    primitives: new Map(),
    objects: new WeakMap(),
    hasResult: false,
    result: undefined,
  });
  const root = createNode();

  return function (...args) {
    let node = root;
    for (const arg of args) {
      const isObj = (typeof arg === "object" && arg !== null) || typeof arg === "function";
      const store = isObj ? node.objects : node.primitives;
      if (!store.has(arg)) store.set(arg, createNode());
      node = store.get(arg);
    }
    if (node.hasResult) return node.result;
    node.result = fn.apply(this, args);
    node.hasResult = true;
    return node.result;
  };
}
```

**Why the trie approach beats `JSON.stringify(args)`:** it handles functions, symbols, `undefined`, `NaN` (`Map` uses `SameValueZero`), and circular object references without serialization cost or key collisions (`memoize(fn)(1, "2")` vs `memoize(fn)("1,2")`). For bounded memory, combine with an LRU cache (P19).

---

### 🟡 P16. Implement `curry`, infinite currying, and `pipe` / `compose`

**Problem:** Implement generic `curry(fn, arity)`, infinite currying `sum(1)(2)(3)()`, and function composition helpers `pipe` and `compose`.

**Answer:**
```javascript
// 1. Generic curry (explicit arity handles default/rest params where fn.length is unreliable)
function curry(fn, arity = fn.length) {
  return function curried(...args) {
    if (args.length >= arity) {
      return fn.apply(this, args);
    }
    return function (...nextArgs) {
      return curried.apply(this, [...args, ...nextArgs]);
    };
  };
}

const sum3 = (a, b, c) => a + b + c;
const cSum = curry(sum3);
cSum(1)(2)(3);   // 6
cSum(1, 2)(3);   // 6

// 2. Infinite currying — invoke with no args to evaluate
function sum(a) {
  return function next(b) {
    if (b === undefined) return a;
    return sum(a + b);
  };
}
sum(1)(2)(3)(4)(); // 10

// 3. pipe (left-to-right) & compose (right-to-left)
const pipe = (...fns) => (x) => fns.reduce((v, fn) => fn(v), x);
const compose = (...fns) => (x) => fns.reduceRight((v, fn) => fn(v), x);

const process = pipe(
  (s) => s.trim(),
  (s) => s.toLowerCase(),
  (s) => s.replace(/\s+/g, "-")
);
process("  Hello World  "); // "hello-world"
```

---

### 🟡 P17. Implement `Promise.all`, `Promise.allSettled`, `Promise.any`, and `Promise.race` from scratch

**Problem:** Implement all four Promise combinators handling non-promise values, empty iterables, and input order preservation.

**Answer:**
```javascript
function promiseAll(iterable) {
  return new Promise((resolve, reject) => {
    const items = Array.from(iterable);
    if (items.length === 0) return resolve([]);

    const results = new Array(items.length);
    let completed = 0;

    items.forEach((item, i) => {
      Promise.resolve(item).then((val) => {
        results[i] = val; // indexed assignment preserves input order
        if (++completed === items.length) resolve(results);
      }, reject); // fail-fast on first rejection
    });
  });
}

function promiseAllSettled(iterable) {
  return new Promise((resolve, reject) => {
    const items = Array.from(iterable);
    promiseAll(
      items.map((item) =>
        Promise.resolve(item).then(
          (value) => ({ status: "fulfilled", value }),
          (reason) => ({ status: "rejected", reason })
        )
      )
    ).then(resolve, reject);
  });
}

function promiseRace(iterable) {
  return new Promise((resolve, reject) => {
    // Empty iterable intentionally stays pending forever (matches spec)
    for (const item of iterable) {
      Promise.resolve(item).then(resolve, reject); // Promise settles at most once
    }
  });
}

function promiseAny(iterable) {
  return new Promise((resolve, reject) => {
    const items = Array.from(iterable);
    if (items.length === 0) {
      return reject(new AggregateError([], "All promises were rejected"));
    }

    const errors = new Array(items.length);
    let rejected = 0;

    items.forEach((item, i) => {
      Promise.resolve(item).then(resolve, (err) => {
        errors[i] = err;
        if (++rejected === items.length) {
          reject(new AggregateError(errors, "All promises were rejected"));
        }
      });
    });
  });
}
```

**Spec details interviewers check:**
1. Accepting any **iterable** (`Array.from(iterable)`), not just arrays.
2. Wrapping every item with `Promise.resolve(item)` so plain values work.
3. Empty input edge cases: `all([])` / `allSettled([])` → `[]`, `race([])` → never settles, `any([])` → rejects with `AggregateError`.

---

### 🟡 P18. Implement an `EventEmitter` (`on`, `off`, `once`, `emit`)

**Problem:** Build an `EventEmitter` class supporting `on`, `off`, `once`, `emit`, and an unsubscribe handle returned from `on`/`once`.

**Answer:**
```javascript
class EventEmitter {
  #events = new Map();

  on(eventName, listener) {
    if (!this.#events.has(eventName)) {
      this.#events.set(eventName, []);
    }
    this.#events.get(eventName).push(listener);
    let active = true;
    return {
      unsubscribe: () => {
        if (!active) return; // idempotent: calling twice won't remove a duplicate registration
        active = false;
        this.off(eventName, listener);
      },
    };
  }

  once(eventName, listener) {
    const wrapper = (...args) => {
      this.off(eventName, wrapper);
      listener(...args);
    };
    wrapper._original = listener; // allows off(eventName, listener) before it fires
    return this.on(eventName, wrapper);
  }

  off(eventName, listener) {
    const listeners = this.#events.get(eventName);
    if (!listeners) return;

    const idx = listeners.findIndex((fn) => fn === listener || fn._original === listener);
    if (idx !== -1) listeners.splice(idx, 1);
    if (listeners.length === 0) this.#events.delete(eventName); // prevent empty-key memory leak
  }

  emit(eventName, ...args) {
    const listeners = this.#events.get(eventName);
    if (!listeners || listeners.length === 0) return false;

    // Iterate over a snapshot so removing a listener (e.g. `once`) during emit doesn't skip the next one!
    for (const listener of [...listeners]) {
      listener(...args);
    }
    return true;
  }
}

const emitter = new EventEmitter();
const sub = emitter.on("msg", (text) => console.log("A:", text));
emitter.once("msg", (text) => console.log("B (once):", text));
emitter.emit("msg", "hi"); // A: hi, B (once): hi
sub.unsubscribe();
emitter.emit("msg", "again"); // nothing logged
```

**Two subtle bugs this avoids:**
1. Iterating `[...listeners]` (a snapshot) inside `emit` so a `once` listener calling `off()` mid-loop doesn't shift indices and skip the next listener.
2. Deleting the `Map` key when its listener array becomes empty, preventing memory leaks for dynamic event names.

---

### 🟡 P19. Implement an O(1) LRU (Least Recently Used) Cache

**Problem:** Design an `LRUCache(capacity)` with **O(1)** `get(key)` and `put(key, value)` operations, evicting the least recently used entry when full.

**Answer:**
```javascript
class LRUCache {
  #capacity;
  #cache = new Map(); // JS Map preserves insertion order: oldest first, newest last

  constructor(capacity) {
    if (capacity <= 0) throw new RangeError("Capacity must be positive");
    this.#capacity = capacity;
  }

  get(key) {
    if (!this.#cache.has(key)) return -1;
    const value = this.#cache.get(key);
    // Refresh recency: delete and re-insert at the end in O(1)
    this.#cache.delete(key);
    this.#cache.set(key, value);
    return value;
  }

  put(key, value) {
    if (this.#cache.has(key)) {
      this.#cache.delete(key); // move to most-recent position
    } else if (this.#cache.size >= this.#capacity) {
      // First key from .keys() is always the least recently used
      const oldestKey = this.#cache.keys().next().value;
      this.#cache.delete(oldestKey);
    }
    this.#cache.set(key, value);
  }
}

const lru = new LRUCache(2);
lru.put("a", 1);
lru.put("b", 2);
lru.get("a");     // 1 — 'a' is now most recent, 'b' is oldest
lru.put("c", 3);  // evicts 'b'
lru.get("b");     // -1
```

**Why JS `Map` achieves O(1) without a manual doubly linked list:** ECMAScript guarantees `Map` preserves insertion order and supports O(1) average `get`, `set`, `delete`, and first-element iteration (`keys().next()`). Mention that in languages without an ordered hash map (or if asked to avoid `Map` ordering tricks), you combine a hash map with a doubly linked list.

---

### 🟡 P20. Implement Deep Equal (`isEqual`)

**Problem:** Compare two values for deep structural equality — handling `NaN`, arrays vs plain objects, `Date`, `RegExp`, `Map`, `Set`, and circular references.

**Answer:**
```javascript
function isEqual(a, b, seen = new Map()) {
  // Handles identical references, primitives, and NaN === NaN (note: Object.is uses SameValue, so +0 and -0 are distinct)
  if (Object.is(a, b)) return true;

  if (a === null || b === null || typeof a !== "object" || typeof b !== "object") {
    return false;
  }

  // Distinguish arrays from plain objects
  if (Array.isArray(a) !== Array.isArray(b)) return false;

  // Built-in value types
  if (a instanceof Date && b instanceof Date) return Object.is(a.getTime(), b.getTime());
  if (a instanceof RegExp && b instanceof RegExp) return a.source === b.source && a.flags === b.flags;
  if (Object.getPrototypeOf(a) !== Object.getPrototypeOf(b)) return false;

  // Cycle guard: track seen (a, b) pairs so unequal-length cycles terminate cleanly
  if (seen.get(a)?.has(b)) return true;
  if (!seen.has(a)) seen.set(a, new Set());
  seen.get(a).add(b);

  if (a instanceof Map && b instanceof Map) {
    if (a.size !== b.size) return false;
    for (const [k, v] of a) {
      if (!b.has(k) || !isEqual(v, b.get(k), seen)) return false;
    }
    return true;
  }

  if (a instanceof Set && b instanceof Set) {
    if (a.size !== b.size) return false;
    const bItems = [...b];
    for (const v of a) {
      const idx = bItems.findIndex((bv) => isEqual(v, bv, seen));
      if (idx === -1) return false;
      bItems.splice(idx, 1);
    }
    return true;
  }

  const keysA = Object.keys(a);
  const keysB = Object.keys(b);
  if (keysA.length !== keysB.length) return false;

  for (const key of keysA) {
    if (!Object.hasOwn(b, key)) return false; // distinguishes { a: undefined } from {}
    if (!isEqual(a[key], b[key], seen)) return false;
  }
  return true;
}

isEqual({ a: [1, NaN], b: new Date(0) }, { a: [1, NaN], b: new Date(0) }); // true
isEqual({ a: undefined }, { b: undefined }); // false (caught by Object.hasOwn)
```

**Subtle edge case:** `{ a: undefined }` vs `{ b: undefined }` have the same key count (`1`), and `b["a"]` is `undefined`, so without `Object.hasOwn(b, key)` a naive check returns `true`!

---

### 🟡 P21. Implement Lodash-style `get(obj, path, defaultValue)` and `set(obj, path, value)`

**Problem:** Safely read or write a deeply nested property using dot/bracket paths like `"a.b[0].c"` or `["a", "b", 0, "c"]`.

**Answer:**
```javascript
function parsePath(path) {
  if (Array.isArray(path)) return path.map(String);
  const keys = [];
  // Matches quoted brackets (['x.y']), unquoted brackets ([0]), or dot-separated segments
  const re = /\[(['"])(.*?)\1\]|\[([^\]]+)\]|([^.[\]]+)/g;
  for (const match of String(path).matchAll(re)) {
    keys.push(match[2] ?? match[3] ?? match[4]);
  }
  return keys;
}

function get(obj, path, defaultValue) {
  const keys = parsePath(path);
  let current = obj;

  for (const key of keys) {
    if (current == null) return defaultValue;
    current = current[key];
  }
  return current === undefined ? defaultValue : current;
}

function set(obj, path, value) {
  if (obj == null || typeof obj !== "object") return obj;
  const keys = parsePath(path);
  let current = obj;

  for (let i = 0; i < keys.length; i++) {
    const key = keys[i];
    if (key === "__proto__" || key === "constructor" || key === "prototype") {
      throw new Error("Blocked prototype pollution attempt");
    }
    if (i === keys.length - 1) {
      current[key] = value;
    } else {
      if (current[key] == null || typeof current[key] !== "object") {
        // Create an array if the next key is a non-negative integer index, else an object
        current[key] = /^\d+$/.test(keys[i + 1]) ? [] : {};
      }
      current = current[key];
    }
  }
  return obj;
}

const data = { a: { b: [{ c: 42 }] } };
get(data, "a.b[0].c");           // 42
get(data, "a.b[1].c", "none");   // "none"
set({}, "users[0].name", "Ada"); // { users: [{ name: "Ada" }] }
```

**Security detail interviewers love:** guarding against `__proto__` / `constructor` / `prototype` in `set()` prevents **prototype pollution**.

---

### 🟡 P22. Flatten and unflatten nested object keys

**Problem:** Convert `{ a: { b: 1, c: [2, 3] } }` into `{ "a.b": 1, "a.c.0": 2, "a.c.1": 3 }`, and implement the reverse.

**Answer:**
```javascript
function flattenObject(obj, prefix = "", result = {}) {
  for (const [key, value] of Object.entries(obj)) {
    const nextKey = prefix ? `${prefix}.${key}` : key;
    if (value !== null && typeof value === "object" && !(value instanceof Date)) {
      if (Object.keys(value).length === 0) {
        result[nextKey] = value; // preserve empty {} or []
      } else {
        flattenObject(value, nextKey, result);
      }
    } else {
      result[nextKey] = value;
    }
  }
  return result;
}

const BLOCKED_KEYS = new Set(["__proto__", "constructor", "prototype"]);

function unflattenObject(flat) {
  const result = {};
  for (const [path, value] of Object.entries(flat)) {
    const keys = path.split(".");
    let cur = result;
    for (let i = 0; i < keys.length; i++) {
      const key = keys[i];
      if (BLOCKED_KEYS.has(key)) {
        throw new Error("Blocked prototype pollution attempt");
      }
      if (i === keys.length - 1) {
        cur[key] = value;
      } else {
        if (!Object.hasOwn(cur, key)) {
          cur[key] = /^\d+$/.test(keys[i + 1]) ? [] : {};
        }
        cur = cur[key];
      }
    }
  }
  return result;
}

const flat = flattenObject({ user: { name: "Ada", scores: [10, 20] } });
// { "user.name": "Ada", "user.scores.0": 10, "user.scores.1": 20 }
unflattenObject(flat);
// { user: { name: "Ada", scores: [10, 20] } }
```

---

### 🟡 P23. Convert a flat array with `parentId` into a nested tree

**Problem:** Given a flat list of nodes `{ id, parentId, ... }` (in arbitrary order — children may appear before parents), build a nested tree with `children: []` in **O(n)** time.

**Answer:**
```javascript
function buildTree(items) {
  const byId = new Map();
  const roots = [];

  // Pass 1: clone each item with an empty children array and index by id
  for (const item of items) {
    byId.set(item.id, { ...item, children: [] });
  }

  // Pass 2: link each node to its parent (or roots if top-level)
  for (const node of byId.values()) {
    if (node.parentId == null) {
      roots.push(node);
    } else {
      const parent = byId.get(node.parentId);
      if (parent) parent.children.push(node);
      else roots.push(node); // orphan handling (ask interviewer: drop or promote to root?)
    }
  }

  return roots;
}

buildTree([
  { id: 3, parentId: 2, name: "Leaf" },
  { id: 1, parentId: null, name: "Root" },
  { id: 2, parentId: 1, name: "Branch" },
]);
// [{ id: 1, ..., children: [{ id: 2, ..., children: [{ id: 3, ..., children: [] }] }] }]
```

**Why two passes (O(n)) instead of recursive `items.filter()` (O(n²)):** works regardless of input order, doesn't mutate the input array, and handles deep trees without risking stack overflow.

---

### 🔴 P24. Implement your own `new` operator

**Problem:** Implement `myNew(Constructor, ...args)` replicating what the `new` keyword does internally.

**Answer:**
```javascript
function myNew(Constructor, ...args) {
  if (typeof Constructor !== "function") {
    throw new TypeError(`${Constructor} is not a constructor`);
  }

  // 1. Create a new object linked to Constructor.prototype (fall back to Object.prototype if non-object per spec)
  const proto =
    Constructor.prototype !== null &&
    (typeof Constructor.prototype === "object" || typeof Constructor.prototype === "function")
      ? Constructor.prototype
      : Object.prototype;
  const instance = Object.create(proto);

  // 2. Execute Constructor with `this` bound to the new object
  const result = Constructor.apply(instance, args);

  // 3. If Constructor explicitly returns an object OR function, use it; otherwise return `instance`
  const isObjectOrFn = (typeof result === "object" && result !== null) || typeof result === "function";
  return isObjectOrFn ? result : instance;
}

function Person(name) {
  this.name = name;
}
Person.prototype.greet = function () { return `Hi, I'm ${this.name}`; };

const p = myNew(Person, "Alice");
p.greet();           // "Hi, I'm Alice"
p instanceof Person; // true
```

**Edge cases many implementations miss:** returning a **function** from a constructor also overrides `instance` in real JS (`typeof fn === "function"`, not `"object"`), while returning a primitive (`42`, `"hi"`, `null`) is ignored. Note also that arrow functions are not constructible (they lack `[[Construct]]`), and ES6 `class` constructors throw if invoked via `.apply()` — use `Reflect.construct(Constructor, args)` for classes.

---

### 🔴 P25. Implement `instanceof` from scratch

**Problem:** Implement `myInstanceof(value, Constructor)` replicating the `instanceof` operator.

**Answer:**
```javascript
function myInstanceof(value, Constructor) {
  if (Constructor === null || (typeof Constructor !== "object" && typeof Constructor !== "function")) {
    throw new TypeError("Right-hand side of instanceof is not an object");
  }

  // Respect custom Symbol.hasInstance if defined (works on non-function objects too)
  const hasInstance = Constructor[Symbol.hasInstance];
  if (typeof hasInstance === "function" && hasInstance !== Function.prototype[Symbol.hasInstance]) {
    return Boolean(hasInstance.call(Constructor, value));
  }

  if (typeof Constructor !== "function") {
    throw new TypeError("Right-hand side of instanceof is not callable");
  }

  // Primitives (including null) are never instances — but functions ARE objects!
  if (value === null || (typeof value !== "object" && typeof value !== "function")) {
    return false;
  }

  const target = Constructor.prototype;
  if (target === null || (typeof target !== "object" && typeof target !== "function")) {
    throw new TypeError("Function has non-object prototype in instanceof check");
  }

  let proto = Object.getPrototypeOf(value);

  while (proto !== null) {
    if (proto === target) return true;
    proto = Object.getPrototypeOf(proto);
  }
  return false;
}

myInstanceof(() => {}, Function); // true!
myInstanceof([], Array);          // true
myInstanceof("hi", String);       // false (primitive string)
```

**Two details that catch candidates out:**
1. Allowing `typeof value === "function"` so `myInstanceof(fn, Function)` and `myInstanceof(fn, Object)` return `true`.
2. Knowing `instanceof` breaks across iframes/realms (different `Array.prototype` references), which is why `Array.isArray()` and ES2026 `Error.isError()` exist.

---

### 🔴 P26. Deep clone an object, handling circular references

**Problem:** Implement `deepClone(value)` supporting nested objects/arrays, `Date`, `RegExp`, `Map`, `Set`, symbol keys, and circular references without infinite recursion.

**Answer:**
```javascript
function deepClone(value, seen = new WeakMap()) {
  if (value === null || typeof value !== "object") return value;
  if (seen.has(value)) return seen.get(value); // breaks circular references

  if (value instanceof Date) return new Date(value.getTime());
  if (value instanceof RegExp) return new RegExp(value.source, value.flags);

  if (value instanceof Map) {
    const clone = new Map();
    seen.set(value, clone);
    value.forEach((v, k) => clone.set(deepClone(k, seen), deepClone(v, seen)));
    return clone;
  }

  if (value instanceof Set) {
    const clone = new Set();
    seen.set(value, clone);
    value.forEach((v) => clone.add(deepClone(v, seen)));
    return clone;
  }

  const clone = Array.isArray(value) ? [] : Object.create(Object.getPrototypeOf(value));
  seen.set(value, clone); // register BEFORE recursing!

  for (const key of Reflect.ownKeys(value)) { // includes string AND Symbol keys
    clone[key] = deepClone(value[key], seen);
  }
  return clone;
}

const a = { name: "Alice" };
a.self = a;
const b = deepClone(a);
b.self === b && b !== a; // true
```

**Why `WeakMap` + registering before recursing:** registering `seen.set(value, clone)` *before* recursing into children ensures any cycle pointing back to `value` immediately resolves to `clone`. In production, use native **`structuredClone()`** unless you need to preserve prototypes or functions.

---

### 🔴 P27. Implement a `Promise` from scratch (`MyPromise`)

**Problem:** Implement a minimal Promises/A+-style `MyPromise` supporting states (`pending`/`fulfilled`/`rejected`), async resolution, microtask scheduling, and `.then()` / `.catch()` chaining.

**Answer:**
```javascript
const PENDING = "pending";
const FULFILLED = "fulfilled";
const REJECTED = "rejected";

class MyPromise {
  #state = PENDING;
  #value = undefined;
  #handlers = [];

  constructor(executor) {
    let settled = false; // locks out duplicate executor calls even while a thenable is pending
    const resolve = (val) => {
      if (settled) return;
      settled = true;
      this.#resolve(val);
    };
    const reject = (err) => {
      if (settled) return;
      settled = true;
      this.#settle(REJECTED, err);
    };

    try {
      executor(resolve, reject);
    } catch (err) {
      reject(err);
    }
  }

  #resolve(value) {
    if (value === this) {
      return this.#settle(REJECTED, new TypeError("Chaining cycle detected for promise"));
    }

    // Unwrap if resolved with another Promise / thenable
    if (value !== null && (typeof value === "object" || typeof value === "function")) {
      let then;
      try {
        then = value.then;
      } catch (err) {
        return this.#settle(REJECTED, err);
      }

      if (typeof then === "function") {
        let called = false;
        try {
          then.call(
            value,
            (v) => {
              if (called) return;
              called = true;
              this.#resolve(v);
            },
            (e) => {
              if (called) return;
              called = true;
              this.#settle(REJECTED, e);
            }
          );
        } catch (err) {
          if (!called) this.#settle(REJECTED, err);
        }
        return;
      }
    }

    this.#settle(FULFILLED, value);
  }

  #settle(state, value) {
    if (this.#state !== PENDING) return;
    this.#state = state;
    this.#value = value;
    this.#flush();
  }

  #flush() {
    if (this.#state === PENDING) return;
    queueMicrotask(() => {
      while (this.#handlers.length) {
        const { onFulfilled, onRejected, resolve, reject } = this.#handlers.shift();
        const cb = this.#state === FULFILLED ? onFulfilled : onRejected;

        if (typeof cb !== "function") {
          // Pass-through when no handler was provided for this state
          (this.#state === FULFILLED ? resolve : reject)(this.#value);
          continue;
        }

        try {
          resolve(cb(this.#value));
        } catch (err) {
          reject(err);
        }
      }
    });
  }

  then(onFulfilled, onRejected) {
    return new MyPromise((resolve, reject) => {
      this.#handlers.push({ onFulfilled, onRejected, resolve, reject });
      this.#flush();
    });
  }

  catch(onRejected) {
    return this.then(null, onRejected);
  }

  static resolve(val) {
    return val instanceof MyPromise ? val : new MyPromise((res) => res(val));
  }

  static reject(err) {
    return new MyPromise((_, rej) => rej(err));
  }
}
```

**Key invariants interviewers check:**
1. **Settle-once:** calling `resolve` or `reject` a second time is a no-op.
2. **Always async:** `.then()` callbacks run in a **microtask** (`queueMicrotask`), even if the promise was already resolved synchronously.
3. **Chaining & unwrapping:** `.then()` returns a *new* `MyPromise`; returning a promise from a `.then()` handler unwraps it; omitting a handler passes the value/error down the chain.

---

### 🔴 P28. Implement a Promise Pool / Concurrency-Limited `mapAsync`

**Problem:** Run an array of async tasks with **at most `limit` tasks executing concurrently**, preserving input order in the returned results array.

**Answer:**
```javascript
async function mapAsyncLimit(items, limit, asyncFn) {
  if (limit !== Infinity && (!Number.isInteger(limit) || limit <= 0)) {
    throw new RangeError("Concurrency limit must be a positive integer or Infinity");
  }
  const results = new Array(items.length);
  let nextIndex = 0;
  let failed = false;

  // Spawn `min(limit, items.length)` worker coroutines sharing `nextIndex`
  async function worker() {
    while (!failed && nextIndex < items.length) {
      const i = nextIndex++; // claim next task synchronously before `await`
      try {
        results[i] = await asyncFn(items[i], i);
      } catch (err) {
        failed = true;
        throw err;
      }
    }
  }

  const workers = Array.from({ length: Math.min(limit, items.length) }, worker);
  await Promise.all(workers);
  return results;
}

// Example: fetch 20 URLs, at most 3 in flight at once
const responses = await mapAsyncLimit(urls, 3, (url) => fetch(url).then((r) => r.json()));
```

**Why the worker-pool pattern is the cleanest interview solution:**
- Each worker loops, grabs `const i = nextIndex++` synchronously (safe in single-threaded JS), awaits `asyncFn`, stores `results[i]` in order, and immediately picks up the next item — zero idle slots while work remains.
- Fail-fast automatically via `Promise.all(workers)`; for partial-failure tolerance, wrap `asyncFn` in `try/catch` and store `{ status, value/reason }`.

---

### 🔴 P29. Retry an async function with exponential backoff, jitter, and `shouldRetry`

**Problem:** Wrap a flaky async operation so it retries up to `retries` times with exponential backoff, random jitter, and an optional `shouldRetry(err)` predicate.

**Answer:**
```javascript
function retry(
  fn,
  { retries = 3, baseDelay = 200, factor = 2, maxDelay = 10_000, shouldRetry = () => true } = {}
) {
  return async function (...args) {
    let lastError;

    for (let attempt = 0; attempt <= retries; attempt++) {
      try {
        return await fn.apply(this, args);
      } catch (err) {
        lastError = err;
        if (attempt === retries || !shouldRetry(err)) break;

        // Exponential backoff + full/equal jitter to prevent thundering herds
        const expDelay = Math.min(maxDelay, baseDelay * factor ** attempt);
        const jittered = expDelay * (0.5 + Math.random() * 0.5);
        await new Promise((r) => setTimeout(r, jittered));
      }
    }
    throw lastError;
  };
}

const reliableFetch = retry(
  async (url) => {
    const res = await fetch(url);
    if (!res.ok) throw Object.assign(new Error(`HTTP ${res.status}`), { status: res.status });
    return res.json();
  },
  {
    retries: 4,
    shouldRetry: (err) => !err.status || err.status >= 500 || err.status === 429, // don't retry 400/401/404!
  }
);
```

---

### 🔴 P30. Implement a cancelable / latest-only async wrapper (`takeLatest`)

**Problem:** Wrap an async function (like search-as-you-type `fetch`) so that starting a new call **aborts any previous in-flight call** and guarantees stale responses never resolve into the UI.

**Answer:**
```javascript
function takeLatest(asyncFn) {
  let controller = null;

  const wrapped = async function (...args) {
    controller?.abort(); // cancel previous in-flight call
    const currentController = new AbortController();
    controller = currentController;
    const { signal } = currentController;

    const result = await asyncFn.call(this, ...args, { signal });
    if (signal.aborted) {
      throw signal.reason ?? new DOMException("Aborted", "AbortError");
    }
    return result;
  };

  wrapped.cancel = () => {
    controller?.abort();
    controller = null;
  };

  return wrapped;
}

const searchUsers = takeLatest(async (query, { signal }) => {
  const res = await fetch(`/api/users?q=${encodeURIComponent(query)}`, { signal });
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return res.json();
});

// Calling rapidly cancels the earlier network request automatically
searchUsers("a").catch((e) => { if (e.name !== "AbortError") throw e; });
const latest = await searchUsers("alice");
```

**Why this is a top senior FE question:** directly tests `AbortController`, preventing stale-response race conditions, and clean unmount cancellation (`searchUsers.cancel()`).

---

### 🔴 P31. Implement a Rate Limiter (Sliding Window & O(1) Token Bucket)

**Problem:** Allow an action to run at most `maxCalls` times per `windowMs`. Explain and implement both a **Sliding Window** and an **O(1) Token Bucket**.

**Answer:**
```javascript
// 1. Sliding-Window Log — exact rolling window, O(maxCalls) per check
function createSlidingWindowLimiter(maxCalls, windowMs) {
  const timestamps = [];

  return function isAllowed() {
    const now = Date.now();
    // Count expired timestamps (monotonically increasing) and remove in a single O(maxCalls) splice
    let expired = 0;
    while (expired < timestamps.length && now - timestamps[expired] >= windowMs) {
      expired++;
    }
    if (expired > 0) timestamps.splice(0, expired);

    if (timestamps.length < maxCalls) {
      timestamps.push(now);
      return true;
    }
    return false;
  };
}

// 2. Token Bucket — O(1) time & O(1) space, smooth refill + controlled bursts
function createTokenBucket(capacity, refillPerSecond) {
  let tokens = capacity;
  let lastRefill = Date.now();

  return function isAllowed(cost = 1) {
    const now = Date.now();
    const elapsedSec = (now - lastRefill) / 1000;
    tokens = Math.min(capacity, tokens + elapsedSec * refillPerSecond);
    lastRefill = now;

    if (tokens >= cost) {
      tokens -= cost;
      return true;
    }
    return false;
  };
}
```

**Trade-off to articulate:** a *fixed window* suffers from the 2× boundary-burst flaw. A *sliding-window log* is exact but stores `O(maxCalls)` timestamps; a *token bucket* is `O(1)` time and space and naturally allows short bursts up to `capacity` while enforcing an average rate.

---

### 🔴 P32. Render a Virtual DOM JSON tree & implement `getElementsByClassName`

**Problem:** (a) Convert a Virtual DOM descriptor object `{ type, props, children }` into real DOM nodes. (b) Implement `getElementsByClassName(root, classNames)` from scratch without using `querySelectorAll`.

**Answer:**
```javascript
// (a) Render Virtual DOM object → real DOM Node
function renderVNode(vnode) {
  if (vnode == null || typeof vnode === "boolean") {
    return document.createDocumentFragment();
  }
  if (typeof vnode === "string" || typeof vnode === "number") {
    return document.createTextNode(String(vnode));
  }

  const el = document.createElement(vnode.type);

  for (const [key, value] of Object.entries(vnode.props ?? {})) {
    if (value === false || value == null) continue;
    if (key.startsWith("on") && typeof value === "function") {
      el.addEventListener(key.slice(2).toLowerCase(), value);
    } else if (key === "className") {
      el.setAttribute("class", value);
    } else if (key === "style" && typeof value === "object") {
      Object.assign(el.style, value);
    } else if (value === true) {
      el.setAttribute(key, ""); // boolean HTML attribute (e.g., disabled="")
    } else {
      el.setAttribute(key, String(value));
    }
  }

  for (const child of vnode.children ?? []) {
    if (child == null || typeof child === "boolean") continue;
    el.appendChild(renderVNode(child));
  }
  return el;
}

// (b) Custom getElementsByClassName (supports multiple space-separated classes, DFS pre-order)
function getElementsByClassName(root, classNames) {
  const required = classNames.trim().split(/\s+/).filter(Boolean);
  if (required.length === 0) return [];

  const matches = [];

  function traverse(el) {
    // Note: native element.getElementsByClassName searches descendants only, not `root` itself
    for (const child of el.children) {
      if (required.every((cls) => child.classList.contains(cls))) {
        matches.push(child);
      }
      traverse(child);
    }
  }

  traverse(root);
  return matches;
}
```

**Interview details:** handling multiple space-separated class names (all must match, in any order), using `el.children` (element nodes only, skipping text/comment nodes), and noting that native `element.getElementsByClassName` excludes `root` itself.

---

### 🔴 P33. Implement `JSON.stringify` from scratch

**Problem:** Implement a simplified `jsonStringify(value)` matching key spec rules: primitives, escaping strings, arrays vs objects, skipping `undefined`/functions/symbols in objects (turning them into `null` in arrays), `toJSON()`, and throwing on circular references or `BigInt`.

**Answer:**
```javascript
function escapeString(str) {
  return str.replace(/[\\"\b\f\n\r\t\u0000-\u001f]/g, (ch) => {
    switch (ch) {
      case "\\": return "\\\\";
      case '"': return '\\"';
      case "\b": return "\\b";
      case "\f": return "\\f";
      case "\n": return "\\n";
      case "\r": return "\\r";
      case "\t": return "\\t";
      default: return `\\u${ch.charCodeAt(0).toString(16).padStart(4, "0")}`;
    }
  });
}

function jsonStringify(value, ancestors = new Set()) {
  if (value === null) return "null";

  const type = typeof value;
  if (type === "bigint") throw new TypeError("Do not know how to serialize a BigInt");
  if (type === "boolean") return String(value);
  if (type === "number") return Number.isFinite(value) ? String(value) : "null"; // NaN / Infinity -> null
  if (type === "string") return `"${escapeString(value)}"`;
  if (type === "undefined" || type === "function" || type === "symbol") return undefined;

  // Respect custom .toJSON() (e.g., Date.prototype.toJSON)
  if (typeof value.toJSON === "function") {
    return jsonStringify(value.toJSON(), ancestors);
  }

  if (ancestors.has(value)) throw new TypeError("Converting circular structure to JSON");
  ancestors.add(value);

  try {
    if (Array.isArray(value)) {
      const items = [];
      for (let i = 0; i < value.length; i++) {
        // Standard `for` loop visits sparse holes as `undefined` -> "null"
        const serialized = jsonStringify(value[i], ancestors);
        items.push(serialized === undefined ? "null" : serialized);
      }
      return `[${items.join(",")}]`;
    }

    const entries = [];
    for (const [k, v] of Object.entries(value)) {
      const serialized = jsonStringify(v, ancestors);
      if (serialized !== undefined) { // skip undefined/function/symbol properties
        entries.push(`${jsonStringify(k)}:${serialized}`);
      }
    }
    return `{${entries.join(",")}}`;
  } finally {
    // Remove from current path (NOT a global visited set — shared non-circular refs ARE valid!)
    ancestors.delete(value);
  }
}

const shared = { x: 1 };
jsonStringify({ a: shared, b: shared, n: NaN, u: undefined, arr: [1, undefined] });
// '{"a":{"x":1},"b":{"x":1},"n":null,"arr":[1,null]}'
```

**The senior-level detail in `finally { ancestors.delete(value); }`:** a DAG (the same object referenced twice at `{ a: shared, b: shared }`) is **not** circular and *must* serialize cleanly. Tracking only the active ancestor stack (not every visited object) gets this right!
