# 🚀 JavaScript Coding Interview Problems

> 🟢 Easy | 🟡 Medium | 🔴 Advanced

Hands-on JavaScript coding problems commonly asked in frontend and senior JS interviews — covering warm-ups, array and object utilities, polyfills, async concurrency, and DOM/runtime challenges. For conceptual and modern JavaScript questions, see [JavaScript.md](JavaScript.md).

---

## Table of Contents

### 🟢 Easy (6)

- [🟢 P1 - Check if a string is a palindrome](#-p1-check-if-a-string-is-a-palindrome)
- [🟢 P2 - Check if two strings are anagrams](#-p2-check-if-two-strings-are-anagrams)
- [🟢 P3 - Remove duplicates from an array](#-p3-remove-duplicates-from-an-array)
- [🟢 P4 - Implement `sleep`, `once`, and `promisify`](#-p4-implement-sleep-once-and-promisify)
- [🟢 P5 - Implement a `classnames` utility](#-p5-implement-a-classnames-utility)
- [🟢 P6 - Split an array into chunks of size `N`](#-p6-split-an-array-into-chunks-of-size-n)

### 🟡 Medium (17)

- [🟡 P7 - Two Sum](#-p7-two-sum)
- [🟡 P8 - Check for balanced brackets](#-p8-check-for-balanced-brackets)
- [🟡 P9 - Group array items by a key (`groupBy`)](#-p9-group-array-items-by-a-key-groupby)
- [🟡 P10 - Find the most frequent element](#-p10-find-the-most-frequent-element)
- [🟡 P11 - Implement `Function.prototype.bind`](#-p11-implement-functionprototypebind)
- [🟡 P12 - Implement `map`, `filter`, and `reduce`](#-p12-implement-map-filter-and-reduce)
- [🟡 P13 - Implement `Array.prototype.flat(depth)`](#-p13-implement-arrayprototypeflatdepth)
- [🟡 P14 - Implement `debounce` and `throttle`](#-p14-implement-debounce-and-throttle)
- [🟡 P15 - Implement `memoize` with object argument support](#-p15-implement-memoize-with-object-argument-support)
- [🟡 P16 - Implement `curry`, `pipe`, and `compose`](#-p16-implement-curry-pipe-and-compose)
- [🟡 P17 - Implement `Promise.all`, `allSettled`, `any`, and `race`](#-p17-implement-promiseall-allsettled-any-and-race)
- [🟡 P18 - Implement an `EventEmitter`](#-p18-implement-an-eventemitter)
- [🟡 P19 - Implement an O(1) LRU Cache](#-p19-implement-an-o1-lru-cache)
- [🟡 P20 - Implement deep equality (`isEqual`)](#-p20-implement-deep-equality-isequal)
- [🟡 P21 - Implement `get` and `set` for nested paths](#-p21-implement-get-and-set-for-nested-paths)
- [🟡 P22 - Flatten and unflatten nested objects](#-p22-flatten-and-unflatten-nested-objects)
- [🟡 P23 - Convert a flat list into a nested tree](#-p23-convert-a-flat-list-into-a-nested-tree)

### 🔴 Advanced (10)

- [🔴 P24 - Implement the `new` operator](#-p24-implement-the-new-operator)
- [🔴 P25 - Implement `instanceof`](#-p25-implement-instanceof)
- [🔴 P26 - Deep clone an object with circular references](#-p26-deep-clone-an-object-with-circular-references)
- [🔴 P27 - Implement `Promise` from scratch (`MyPromise`)](#-p27-implement-promise-from-scratch-mypromise)
- [🔴 P28 - Implement a Promise pool (`mapAsyncLimit`)](#-p28-implement-a-promise-pool-mapasynclimit)
- [🔴 P29 - Retry an async function with exponential backoff](#-p29-retry-an-async-function-with-exponential-backoff)
- [🔴 P30 - Implement a cancelable async wrapper (`takeLatest`)](#-p30-implement-a-cancelable-async-wrapper-takelatest)
- [🔴 P31 - Implement a rate limiter (Sliding Window and Token Bucket)](#-p31-implement-a-rate-limiter-sliding-window-and-token-bucket)
- [🔴 P32 - Render a Virtual DOM tree and `getElementsByClassName`](#-p32-render-a-virtual-dom-tree-and-getelementsbyclassname)
- [🔴 P33 - Implement `JSON.stringify` from scratch](#-p33-implement-jsonstringify-from-scratch)

---

## Coding Problems

### 🟢 P1. Check if a string is a palindrome

**Problem:** Check whether a string reads the same forwards and backwards, ignoring letter case and non-alphanumeric characters.

**Answer:**
```javascript
function isPalindrome(str) {
  const cleaned = str.toLowerCase().replace(/[^a-z0-9]/g, "");
  let left = 0;
  let right = cleaned.length - 1;

  while (left < right) {
    if (cleaned[left] !== cleaned[right]) return false; // stop on first mismatch
    left++;
    right--;
  }
  return true;
}

isPalindrome("racecar");                         // true
isPalindrome("A man, a plan, a canal: Panama");  // true
isPalindrome("hello");                           // false
```

**Key points & edge cases:**
- Moving two pointers inward (`left++`, `right--`) avoids allocating a reversed copy and exits early on the first mismatch — the same technique works for reversing a string manually.
- **Unicode pitfall:** `str.split("")` splits on UTF-16 code units and breaks surrogate pairs (like emoji `"👋"`). Use `[...str]` or `Array.from(str)` for code points, or `Intl.Segmenter` for full grapheme clusters (like family or flag emoji).

**Common follow-up — can a string be rearranged into a palindrome?**
A string can form a palindrome if and only if **at most one** character appears an odd number of times:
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

**Problem:** Check if two strings contain the exact same characters with the exact same counts, in any order.

**Answer (O(n) frequency map):**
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

**Key points & edge cases:**
- Runs in **O(n)** time and exits immediately if the cleaned lengths don't match.
- In an interview, you can mention the sorting one-liner (**O(n log n)**) and then offer this **O(n)** frequency-map version right away — optimizing from sort to hash map is the standard follow-up.

---

### 🟢 P3. Remove duplicates from an array

**Problem:** Return a new array with duplicate values removed while keeping the first-seen order.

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

**Watch out for:**
- `Set` uses **`SameValueZero`** equality: it treats `NaN` as equal to `NaN` (`new Set([NaN, NaN]).size === 1`), but compares objects by **reference**, not by their contents.
- For arrays of objects, use `uniqueBy` (or a structural key) instead of `new Set(arr)`.

---

### 🟢 P4. Implement `sleep`, `once`, and `promisify`

**Problem:** Implement three common JavaScript helper functions often used as quick interview warm-ups: `sleep`, `once`, and `promisify`.

**Answer:**
```javascript
// 1. sleep(ms) — resolves after ms milliseconds
const sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

// 2. once(fn) — calls fn at most once and caches its first return value
function once(fn) {
  let called = false;
  let result;
  return function (...args) {
    if (!called) {
      called = true;
      result = fn.apply(this, args); // preserve `this`
      fn = null; // release closure reference after first call
    }
    return result;
  };
}

// 3. promisify(fn) — wraps a Node-style (err, result) callback into a Promise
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

**Key points & edge cases:**
- Forward `this` with `.apply(this, args)` and `.call(this, ...)` so `once` and `promisify` still work when attached as object methods.
- Setting `fn = null` inside `once` lets garbage collection free `fn` and its closure after the first call.
- In modern Node.js, prefer built-in `util.promisify` or Promise-based APIs like `fs/promises`.

---

### 🟢 P5. Implement a `classnames` utility

**Problem:** Implement `classNames(...args)` (like `clsx` or `classnames`) to join truthy class names from strings, numbers, nested arrays, and `{ className: boolean }` objects.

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

**Key points & edge cases:**
- Skips falsy values (`false`, `null`, `undefined`, `""`, `0`, `NaN`) so the output never has extra spaces.
- Handles nested arrays of any depth with recursion and includes only truthy keys from objects.

---

### 🟢 P6. Split an array into chunks of size `N`

**Problem:** Split an array into smaller sub-arrays of at most `size` elements each.

**Answer:**
```javascript
function chunk(arr, size) {
  if (!Number.isInteger(size) || size <= 0) {
    throw new RangeError("Chunk size must be a positive integer");
  }
  const result = [];
  for (let i = 0; i < arr.length; i += size) {
    result.push(arr.slice(i, i + size)); // slice stops cleanly at the end on the last chunk
  }
  return result;
}

chunk([1, 2, 3, 4, 5, 6, 7], 3); // [[1, 2, 3], [4, 5, 6], [7]]
```

**Key points & edge cases:**
- Guards against invalid `size` values (`0`, negative numbers, or non-integers) by throwing a `RangeError`.
- Practical uses: batching API requests (for example, sending 100 IDs in groups of 20 to respect rate limits or URL length caps) and client-side pagination.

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
    seen.set(nums[i], i); // store AFTER checking so an element can't pair with itself
  }
  return [];
}

twoSum([2, 7, 11, 15], 9); // [0, 1]
```

**Watch out for:**
- Always check `seen.has(complement)` **before** storing `nums[i]` so an element can't accidentally match itself (for example, `nums = [2, 5]` with `target = 4`).
- Runs in **O(n)** time and **O(n)** space instead of **O(n²)** nested loops.

---

### 🟡 P8. Check for balanced brackets

**Problem:** Check whether every opening bracket (`(`, `[`, `{`) in a string is closed by the matching bracket in the right order.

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

**Key points & edge cases:**
- Nested brackets follow **LIFO** (last in, first out) order, which is why a stack is needed — simple open/close counters fail on inputs like `")("`.
- Checking `stack.length === 0` at the end catches unclosed opening brackets like `"((("`.

---

### 🟡 P9. Group array items by a key (`groupBy`)

**Problem:** Group items in an array into an object keyed by a property name or a selector function.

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

**Key points & edge cases:**
- Using `Object.create(null)` avoids collisions with inherited `Object.prototype` keys like `"constructor"` or `"toString"`.
- ES2024 added native **`Object.groupBy(arr, fn)`** (which also returns a null-prototype object) and **`Map.groupBy(arr, fn)`** — mention them while still writing the manual version cleanly.

---

### 🟡 P10. Find the most frequent element

**Problem:** Return the element that appears most often in an array, breaking ties by whichever reached the highest count first.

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

**Key points & edge cases:**
- Runs in **O(n)** time and returns `undefined` for an empty array.
- Using strict `>` (`count > maxCount`) guarantees the first element to reach the top count wins on a tie.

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

### 🟡 P11. Implement `Function.prototype.bind`

**Problem:** Implement `myBind(context, ...boundArgs)` to match `Function.prototype.bind`, including pre-filled arguments and calls with `new`.

**Answer:**
```javascript
Function.prototype.myBind = function (context, ...boundArgs) {
  if (typeof this !== "function") {
    throw new TypeError("myBind must be called on a function");
  }
  const originalFn = this;

  function bound(...callArgs) {
    // When called with `new`, ignore `context` and use the newly created `this`
    const isNewCall = Boolean(new.target);
    return originalFn.apply(isNewCall ? this : context, [...boundArgs, ...callArgs]);
  }

  // Keep the original prototype chain when `bound` is used as a constructor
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

**Key points & edge cases:**
- In an interview, start with the simple 4-line closure + `.apply()` version, then add `new.target` and `Object.create(originalFn.prototype)` for `new` calls.
- `new.target` is more accurate than `this instanceof bound`, which can be spoofed with `.call(instance)`.
- ES6 `class` constructors cannot be called with `.apply()` — they require `Reflect.construct(originalFn, [...boundArgs, ...callArgs], new.target)`.

---

### 🟡 P12. Implement `map`, `filter`, and `reduce`

**Problem:** Write spec-accurate polyfills for `Array.prototype.map`, `filter`, and `reduce`, including sparse array holes and an optional `initialValue` in `reduce`.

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
      const val = this[i]; // capture before callback in case it mutates `this[i]`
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

**Key points & edge cases:**
- Check `arguments.length >= 2` (not `initialValue !== undefined`) because `undefined` is a valid explicit `initialValue`.
- Throw a `TypeError` when reducing an empty array (or an array with only holes) with no `initialValue`.
- Check `i in this` to skip sparse array holes (`[1, , 3]`), and capture `const val = this[i]` in `myFilter` before invoking the callback in case the callback mutates the array.

---

### 🟡 P13. Implement `Array.prototype.flat(depth)`

**Problem:** Flatten a nested array up to `depth` levels (default `1`, supports `Infinity`) while stripping empty sparse slots like native `.flat()`.

**Answer:**
```javascript
function customFlat(arr, depth = 1, result = []) {
  for (let i = 0; i < arr.length; i++) {
    if (!(i in arr)) continue; // native Array.prototype.flat strips sparse holes
    const item = arr[i];
    if (Array.isArray(item) && depth > 0) {
      customFlat(item, depth - 1, result); // shared array avoids O(n²) spread copies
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

**Key points & edge cases:**
- Passing a shared `result` array avoids **O(n²)** copying from repeated spreads and avoids hitting function argument-stack limits.
- Skips sparse holes (`!(i in arr)`), matching native `.flat()` even when `depth` is `0`.
- **Iterative alternative:** to avoid call-stack overflow on deeply nested arrays, use an explicit stack of `[item, currentDepth]` pairs and call `reverse()` at the end.

---

### 🟡 P14. Implement `debounce` and `throttle`

**Problem:** Implement production-ready `debounce` (with `leading`, `trailing`, `.cancel()`, and `.flush()`) and `throttle` (with a trailing call so the final event isn't lost).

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

// Throttle with trailing call (makes sure the final event after a burst still runs)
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

**Key points & edge cases:**
- Calling `debounced.cancel()` on component unmount in an SPA prevents memory leaks and stale state updates.
- Calling `debounced.flush()` runs any pending call right away — useful for saving unsaved changes before navigating away.
- Trailing `throttle` ensures the final state at the end of a burst (like scroll or resize events) is still delivered.

---

### 🟡 P15. Implement `memoize` with object argument support

**Problem:** Implement a `memoize` helper that caches pure function results without relying on fragile `JSON.stringify` keys.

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

  memoized.cache = cache; // lets callers clear() or inspect the cache
  return memoized;
}

// Multi-argument reference-equality memoize using a Map/WeakMap trie (object keys won't leak memory)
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

**Key points & edge cases:**
- The `Map`/`WeakMap` trie beats `JSON.stringify(args)` because it supports functions, symbols, `undefined`, `NaN` (`Map` uses `SameValueZero`), and circular object references without serialization cost.
- Avoids key collisions that `JSON.stringify` can create (like `memoize(fn)(1, "2")` vs `memoize(fn)("1,2")`).
- Using `WeakMap` for object arguments prevents memory leaks; for bounded cache size on primitives, pair with an LRU cache (P19).

---

### 🟡 P16. Implement `curry`, `pipe`, and `compose`

**Problem:** Implement generic `curry(fn, arity)`, infinite currying `sum(1)(2)(3)()`, and the function composition helpers `pipe` and `compose`.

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

// 2. Infinite currying — call with no arguments to get the final value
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

**Key points & edge cases:**
- Passing an optional `arity` to `curry` handles functions with default or rest parameters, where `fn.length` doesn't reflect the true argument count.
- `curry` forwards `this` via `.apply(this, ...)` so curried methods still work on objects.
- `pipe` applies functions left-to-right (`reduce`); `compose` applies them right-to-left (`reduceRight`).

---

### 🟡 P17. Implement `Promise.all`, `allSettled`, `any`, and `race`

**Problem:** Implement all four Promise combinators from scratch, handling non-promise values, empty iterables, and input order.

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
        results[i] = val; // indexed assignment keeps input order
        if (++completed === items.length) resolve(results);
      }, reject); // fail fast on first rejection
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

**Key points & edge cases:**
- Accept any **iterable** (`Array.from(iterable)` or `for...of`), not just arrays.
- Wrap every item with `Promise.resolve(item)` so plain values work alongside promises.
- Empty input rules: `all([])` and `allSettled([])` resolve to `[]`, `race([])` never settles, and `any([])` rejects with `AggregateError`.

---

### 🟡 P18. Implement an `EventEmitter`

**Problem:** Build an `EventEmitter` class with `on`, `off`, `once`, `emit`, and an `unsubscribe()` handle returned from `on` and `once`.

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
        if (!active) return; // safe to call twice without removing a duplicate listener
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
    wrapper._original = listener; // lets off(eventName, listener) remove it before it fires
    return this.on(eventName, wrapper);
  }

  off(eventName, listener) {
    const listeners = this.#events.get(eventName);
    if (!listeners) return;

    const idx = listeners.findIndex((fn) => fn === listener || fn._original === listener);
    if (idx !== -1) listeners.splice(idx, 1);
    if (listeners.length === 0) this.#events.delete(eventName); // avoid empty-key memory leak
  }

  emit(eventName, ...args) {
    const listeners = this.#events.get(eventName);
    if (!listeners || listeners.length === 0) return false;

    // Loop over a copy so removing a listener (like `once`) during emit won't skip the next one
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

**Watch out for:**
- Loop over a snapshot (`[...listeners]`) in `emit` so a `once` listener calling `off()` mid-loop doesn't shift indices and skip the next listener.
- Delete the `Map` key when its listener array becomes empty to prevent memory leaks with dynamic event names.
- Guarding `unsubscribe()` with `active` makes it idempotent, and storing `wrapper._original` lets `off(eventName, listener)` cancel a `once` listener before it fires.

---

### 🟡 P19. Implement an O(1) LRU Cache

**Problem:** Design an `LRUCache(capacity)` with **O(1)** `get(key)` and `put(key, value)` that evicts the least recently used entry when full.

**Answer:**
```javascript
class LRUCache {
  #capacity;
  #cache = new Map(); // JS Map keeps insertion order: oldest first, newest last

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

**Key points & edge cases:**
- ECMAScript guarantees `Map` preserves insertion order and supports **O(1)** average `get`, `set`, `delete`, and first-key lookup (`keys().next()`), so no manual doubly linked list is needed in JS.
- In languages without an ordered hash map (or if asked not to rely on `Map` ordering), combine a hash map with a doubly linked list to achieve the same **O(1)** time.

---

### 🟡 P20. Implement deep equality (`isEqual`)

**Problem:** Compare two values for deep structural equality, handling `NaN`, arrays vs plain objects, `Date`, `RegExp`, `Map`, `Set`, and circular references.

**Answer:**
```javascript
function isEqual(a, b, seen = new Map()) {
  // Handles identical references, primitives, and NaN === NaN (Object.is uses SameValue, so +0 and -0 differ)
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

  // Cycle guard: track seen (a, b) pairs so cycles of different lengths terminate cleanly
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

**Watch out for:**
- `{ a: undefined }` and `{ b: undefined }` have the same key count (`1`), and `b["a"]` is `undefined` — without `Object.hasOwn(b, key)`, a naive check wrongly returns `true`.
- Tracking seen `(a, b)` pairs in a `Map` of `Set`s stops circular references from causing infinite recursion, even when cycles have different lengths.
- `Object.is` treats `NaN` as equal to `NaN`, and uses `SameValue` (so `+0` and `-0` are treated as different).

---

### 🟡 P21. Implement `get` and `set` for nested paths

**Problem:** Safely read or write a deeply nested property using dot/bracket paths like `"a.b[0].c"` or arrays like `["a", "b", 0, "c"]`.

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

**Key points & edge cases:**
- Blocking `__proto__`, `constructor`, and `prototype` in `set()` prevents **prototype pollution**.
- When creating missing intermediate containers in `set()`, create an array if the next key is a non-negative integer index (`/^\d+$/`), otherwise create a plain object.
- `get()` returns `defaultValue` when traversing hits `null`/`undefined` or when the final value is `undefined`.

---

### 🟡 P22. Flatten and unflatten nested objects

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

**Key points & edge cases:**
- Keeps `Date` instances and empty `{}` / `[]` containers intact instead of dropping them during flattening.
- `unflattenObject` blocks `__proto__`, `constructor`, and `prototype` against **prototype pollution** and recreates arrays when the next segment is a numeric index (`/^\d+$/`).

---

### 🟡 P23. Convert a flat list into a nested tree

**Problem:** Turn a flat list of `{ id, parentId, ... }` nodes (in any order) into a nested tree with `children: []` in **O(n)** time.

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

**Key points & edge cases:**
- Two passes with a `Map` run in **O(n)** time instead of **O(n²)** recursive `items.filter()`.
- Works even when children appear before their parents, does not mutate the input objects, and avoids stack overflow on deep trees.
- For orphan nodes (non-null `parentId` with no matching parent), clarify with the interviewer whether to promote them to roots or drop them.

---

### 🔴 P24. Implement the `new` operator

**Problem:** Implement `myNew(Constructor, ...args)` to replicate what JavaScript's `new` keyword does under the hood.

**Answer:**
```javascript
function myNew(Constructor, ...args) {
  if (typeof Constructor !== "function") {
    throw new TypeError(`${Constructor} is not a constructor`);
  }

  // 1. Create a new object linked to Constructor.prototype (fall back to Object.prototype if non-object)
  const proto =
    Constructor.prototype !== null &&
    (typeof Constructor.prototype === "object" || typeof Constructor.prototype === "function")
      ? Constructor.prototype
      : Object.prototype;
  const instance = Object.create(proto);

  // 2. Run Constructor with `this` set to the new object
  const result = Constructor.apply(instance, args);

  // 3. If Constructor returns an object OR function, use it; otherwise return `instance`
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

**Watch out for:**
- Returning a **function** from a constructor also overrides `instance` (`typeof fn === "function"`, not `"object"`), while returning a primitive (`42`, `"hi"`, `null`) is ignored.
- If `Constructor.prototype` isn't an object or function, the spec falls back to `Object.prototype`.
- Arrow functions cannot be constructed (they lack `[[Construct]]`), and ES6 `class` constructors throw if called via `.apply()` — use `Reflect.construct(Constructor, args)` for classes.

---

### 🔴 P25. Implement `instanceof`

**Problem:** Implement `myInstanceof(value, Constructor)` to replicate JavaScript's `instanceof` operator.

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

  // Primitives (including null) are never instances — but functions ARE objects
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

**Watch out for:**
- Allow `typeof value === "function"` so `myInstanceof(fn, Function)` and `myInstanceof(fn, Object)` return `true`.
- Check custom `Symbol.hasInstance` first (which works even on non-function objects) before walking `Object.getPrototypeOf`.
- `instanceof` breaks across iframes/realms because each realm has its own `Array.prototype` — that's why `Array.isArray()` and ES2026 `Error.isError()` exist.

---

### 🔴 P26. Deep clone an object with circular references

**Problem:** Implement `deepClone(value)` supporting nested objects, arrays, `Date`, `RegExp`, `Map`, `Set`, symbol keys, and circular references without infinite recursion.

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
  seen.set(value, clone); // register BEFORE recursing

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

**Key points & edge cases:**
- Register `seen.set(value, clone)` **before** recursing into children so any cycle pointing back to `value` immediately resolves to `clone`.
- `WeakMap` avoids retaining cloned objects in memory, `Reflect.ownKeys` copies both string and `Symbol` keys, and `Object.create(Object.getPrototypeOf(value))` keeps prototypes intact.
- In production, prefer native **`structuredClone()`** unless you need to preserve prototypes or functions.

---

### 🔴 P27. Implement `Promise` from scratch (`MyPromise`)

**Problem:** Build a minimal Promises/A+-style `MyPromise` with `pending`/`fulfilled`/`rejected` states, async microtask scheduling, and `.then()` / `.catch()` chaining.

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
    let settled = false; // blocks duplicate executor calls even while a thenable is pending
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

    // Unwrap if resolved with another Promise or thenable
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
          // Pass through when no handler was provided for this state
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

**Key points & edge cases:**
- **Settle once:** calling `resolve` or `reject` a second time is ignored (the `settled` flag locks it out even while an inner thenable is still pending).
- **Always async:** `.then()` callbacks always run in a **microtask** (`queueMicrotask`), even if the promise settled synchronously.
- **Chaining & unwrapping:** `.then()` returns a new `MyPromise`, returning another promise or thenable unwraps it (rejecting self-cycles with `TypeError`), and omitting a handler passes the value or error down the chain.

---

### 🔴 P28. Implement a Promise pool (`mapAsyncLimit`)

**Problem:** Run an array of async tasks with at most `limit` tasks running at the same time while keeping results in input order.

**Answer:**
```javascript
async function mapAsyncLimit(items, limit, asyncFn) {
  if (limit !== Infinity && (!Number.isInteger(limit) || limit <= 0)) {
    throw new RangeError("Concurrency limit must be a positive integer or Infinity");
  }
  const results = new Array(items.length);
  let nextIndex = 0;
  let failed = false;

  // Spawn `min(limit, items.length)` workers sharing `nextIndex`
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

**Key points & edge cases:**
- Each worker claims `const i = nextIndex++` synchronously (safe in single-threaded JS), awaits `asyncFn`, writes `results[i]` in order, and immediately picks up the next item — leaving zero idle slots while work remains.
- Fails fast via `Promise.all(workers)` and stops other workers from claiming new items via `failed = true`.
- To tolerate partial failures instead of failing fast, catch errors inside the worker and store `{ status, value/reason }`.

---

### 🔴 P29. Retry an async function with exponential backoff

**Problem:** Wrap an unreliable async function so it retries up to `retries` times with exponential backoff, random jitter, and an optional `shouldRetry(err)` check.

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

        // Exponential backoff + jitter to avoid thundering herds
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
    shouldRetry: (err) => !err.status || err.status >= 500 || err.status === 429, // skip 400/401/404
  }
);
```

**Key points & edge cases:**
- Exponential backoff (`baseDelay * factor ** attempt`, capped at `maxDelay`) gives an overloaded server time to recover.
- Random jitter (`0.5`–`1.0` of the delay) spreads retries out so many failing clients don't hit the server together (**thundering herd**).
- `shouldRetry` skips permanent client errors (`400`, `401`, `404`) and retries only transient failures (network errors, `429`, `5xx`).

---

### 🔴 P30. Implement a cancelable async wrapper (`takeLatest`)

**Problem:** Wrap an async function (like search-as-you-type `fetch`) so starting a new call aborts any previous in-flight call and stale responses never reach the UI.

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

// Rapid calls automatically cancel the earlier network request
searchUsers("a").catch((e) => { if (e.name !== "AbortError") throw e; });
const latest = await searchUsers("alice");
```

**Key points & edge cases:**
- Uses `AbortController` to cancel superseded requests and prevent stale-response race conditions.
- Re-checks `signal.aborted` after `await` in case the wrapped function ignores `signal` and still resolves.
- Exposes `.cancel()` for clean cancellation when a component unmounts.

---

### 🔴 P31. Implement a rate limiter (Sliding Window and Token Bucket)

**Problem:** Limit an action to at most `maxCalls` per `windowMs` using both a **Sliding Window** and an **O(1) Token Bucket**.

**Answer:**
```javascript
// 1. Sliding-Window Log — exact rolling window, O(maxCalls) per check
function createSlidingWindowLimiter(maxCalls, windowMs) {
  const timestamps = [];

  return function isAllowed() {
    const now = Date.now();
    // Count expired timestamps (monotonically increasing) and remove in one splice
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

**Key points & edge cases:**
- A simple *fixed window* has a **2× boundary-burst flaw** (a full burst right before and right after the window boundary).
- A *sliding-window log* enforces an exact rolling window, but stores **O(maxCalls)** timestamps per limiter.
- A *token bucket* runs in **O(1)** time and **O(1)** space, allowing short bursts up to `capacity` while enforcing a steady average rate.

---

### 🔴 P32. Render a Virtual DOM tree and `getElementsByClassName`

**Problem:** Convert a Virtual DOM object `{ type, props, children }` into real DOM nodes, and implement `getElementsByClassName(root, classNames)` without using `querySelectorAll`.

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
    // Native element.getElementsByClassName searches descendants only, not `root` itself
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

**Key points & edge cases:**
- `getElementsByClassName` supports multiple space-separated class names (all must match, in any order) using DFS pre-order traversal.
- Looping over `el.children` visits only element nodes (skipping text and comment nodes) and excludes `root` itself, matching native `element.getElementsByClassName`.
- `renderVNode` ignores `null`/`undefined`/boolean children, wires `on*` event listeners, maps `className` to `class`, applies style objects, and handles boolean HTML attributes.

---

### 🔴 P33. Implement `JSON.stringify` from scratch

**Problem:** Implement a simplified `jsonStringify(value)` covering primitives, string escaping, arrays, objects, `toJSON()`, and throwing on circular references or `BigInt`.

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
    // Remove from active path (NOT a global visited set — shared non-circular refs are valid)
    ancestors.delete(value);
  }
}

const shared = { x: 1 };
jsonStringify({ a: shared, b: shared, n: NaN, u: undefined, arr: [1, undefined] });
// '{"a":{"x":1},"b":{"x":1},"n":null,"arr":[1,null]}'
```

**Watch out for:**
- Removing `value` in `finally { ancestors.delete(value); }` tracks only the active ancestor stack, so a shared non-circular object (a DAG like `{ a: shared, b: shared }`) serializes cleanly instead of falsely throwing a circular-reference error.
- `NaN` and `Infinity` become `"null"`; `undefined`, functions, and symbols are skipped in objects but become `"null"` in arrays (along with sparse holes).
- Calls custom `.toJSON()` methods (like `Date.prototype.toJSON`) before serializing, and throws a `TypeError` on `BigInt` or circular references.
