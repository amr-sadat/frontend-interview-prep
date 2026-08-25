# 🚀 Most Popular JavaScript Coding Interview Problems

> 🟢 Easy | 🟡 Medium | 🔴 Advanced

This is a standalone set of the JS coding problems that show up most consistently across interview prep resources — the classic algorithm warm-ups (FizzBuzz, palindrome, anagram, Two Sum) alongside the "implement it from scratch" staples (custom `bind`, custom `new`, deep clone). It deliberately overlaps only lightly with a separate frontend-utility-focused coding doc (debounce/throttle/curry/flatten/`Promise.all` polyfills) — if you have that file too, these two together cover almost everything a JS coding round draws from.

---

## Table of Contents

**🟢 Easy**

1. [🟢 FizzBuzz](#1--fizzbuzz)
2. [🟢 Reverse a string](#2--reverse-a-string)
3. [🟢 Check if a string is a palindrome](#3--check-if-a-string-is-a-palindrome)
4. [🟢 Check if two strings are anagrams](#4--check-if-two-strings-are-anagrams)
5. [🟢 Find the second-largest number in an array](#5--find-the-second-largest-number-in-an-array)
6. [🟢 Remove duplicates from an array](#6--remove-duplicates-from-an-array)
7. [🟢 Find the longest word in a string](#7--find-the-longest-word-in-a-string)

**🟡 Medium**

8. [🟡 Two Sum](#8--two-sum)
9. [🟡 Check for balanced parentheses/brackets](#9--check-for-balanced-parenthesesbrackets)
10. [🟡 Group an array of objects by a key (`groupBy`)](#10--group-an-array-of-objects-by-a-key-groupby)
11. [🟡 Chunk an array into groups of size N](#11--chunk-an-array-into-groups-of-size-n)
12. [🟡 Implement `Function.prototype.bind` from scratch](#12--implement-functionprototypebind-from-scratch)
13. [🟡 Find the most frequently occurring element](#13--find-the-most-frequently-occurring-element)
14. [🟡 Implement `Array.prototype.flat(depth)` for arbitrary depth](#14--implement-arrayprototypeflatdepth-for-arbitrary-depth)

**🔴 Advanced**

15. [🔴 Implement your own `new` operator](#15--implement-your-own-new-operator)
16. [🔴 Implement `instanceof` from scratch](#16--implement-instanceof-from-scratch)
17. [🔴 Deep clone an object, handling circular references](#17--deep-clone-an-object-handling-circular-references)
18. [🔴 Retry an async function with exponential backoff](#18--retry-an-async-function-with-exponential-backoff)
19. [🔴 Implement a simple rate limiter](#19--implement-a-simple-rate-limiter)
20. [🔴 Implement `Promise.race` from scratch](#20--implement-promiserace-from-scratch)

---

## 1. 🟢 FizzBuzz

**Problem:** Print numbers 1 to `n`. Multiples of 3 → "Fizz". Multiples of 5 → "Buzz". Multiples of both → "FizzBuzz". Otherwise, the number itself.

**Answer:**
```javascript
function fizzBuzz(n) {
  const result = [];
  for (let i = 1; i <= n; i++) {
    let output = "";
    if (i % 3 === 0) output += "Fizz";
    if (i % 5 === 0) output += "Buzz";
    result.push(output || String(i)); // falls back to the number if neither matched
  }
  return result;
}

fizzBuzz(15);
// ['1','2','Fizz','4','Buzz','Fizz','7','8','Fizz','Buzz','11','Fizz','13','14','FizzBuzz']
```

**Why this trivial-looking problem still gets asked:** it's not testing algorithmic ability — it's a filter for whether you can translate a simple spec into working code without freezing up. The one detail that separates a clean answer from a clunky one: **building the string incrementally** (`output += "Fizz"`, then `output += "Buzz"`) instead of writing four separate `if/else if` branches with `i % 15 === 0` as a special case. The incremental version naturally produces "FizzBuzz" for multiples of both without needing to special-case it — `15 % 3 === 0` and `15 % 5 === 0` are both true, so both strings get appended in order.

**Common follow-up:** "make it configurable" — accept a list of `[divisor, word]` pairs instead of hardcoding 3/5:
```javascript
function fizzBuzzGeneric(n, rules = [[3, "Fizz"], [5, "Buzz"]]) {
  const result = [];
  for (let i = 1; i <= n; i++) {
    const output = rules.reduce((acc, [divisor, word]) => acc + (i % divisor === 0 ? word : ""), "");
    result.push(output || String(i));
  }
  return result;
}
```

---

## 2. 🟢 Reverse a string

**Problem:** Given a string, return it reversed, without using `.split('').reverse().join('')` (the interviewer usually wants to see you can do it manually).

**Answer:**
```javascript
// Manual, in-place-style approach using two pointers
function reverseString(str) {
  const chars = str.split("");
  let left = 0;
  let right = chars.length - 1;
  while (left < right) {
    [chars[left], chars[right]] = [chars[right], chars[left]]; // swap via array destructuring
    left++;
    right--;
  }
  return chars.join("");
}

reverseString("hello"); // 'olleh'
```

**Why the two-pointer version matters over the one-liner:** `split('').reverse().join('')` is fine in production code, but interviewers ask this specifically to see the two-pointer *technique* — swapping from both ends toward the middle — because that same pattern reappears in palindrome checks, array reversal, and in-place array manipulation generally. Showing you understand the mechanism, not just the shortcut, is the actual point.

**Gotcha worth mentioning:** this approach breaks on multi-byte Unicode characters (emoji, some non-Latin scripts) that are represented as **surrogate pairs** — `"hello".split('')` splits on UTF-16 code units, not visual characters, so reversing can corrupt a surrogate pair into two invalid characters. The fix: `[...str]` (spread) or `Array.from(str)` iterates by Unicode code point instead of code unit, handling most (though not all — combined grapheme clusters like flag emoji are still tricky) multi-byte characters correctly.

---

## 3. 🟢 Check if a string is a palindrome

**Problem:** Return whether a string reads the same forwards and backwards, ignoring case and non-alphanumeric characters (the "ignoring punctuation" part is what usually separates a naive answer from a correct one).

**Answer:**
```javascript
function isPalindrome(str) {
  const cleaned = str.toLowerCase().replace(/[^a-z0-9]/g, ""); // strip spaces, punctuation, casing
  let left = 0;
  let right = cleaned.length - 1;
  while (left < right) {
    if (cleaned[left] !== cleaned[right]) return false;
    left++;
    right--;
  }
  return true;
}

isPalindrome("racecar");                     // true
isPalindrome("A man, a plan, a canal: Panama"); // true — punctuation/case ignored
isPalindrome("hello");                        // false
```

**Why two pointers instead of `cleaned === cleaned.split('').reverse().join('')`:** functionally identical result, but the two-pointer version can **short-circuit** — it returns `false` the instant it finds a mismatch, instead of always building a fully reversed copy of the string first. For a very long non-palindrome, that's a real (if usually minor) efficiency difference, and again demonstrates the technique rather than relying on built-ins.

**Common follow-up — "check if a string can be *rearranged* into a palindrome"** (a different, sneakier problem): a string can form a palindrome if and only if **at most one character has an odd count** — count character frequencies and check that constraint, rather than trying to check actual arrangements:
```javascript
function canFormPalindrome(str) {
  const counts = {};
  for (const ch of str.toLowerCase().replace(/[^a-z0-9]/g, "")) {
    counts[ch] = (counts[ch] || 0) + 1;
  }
  const oddCounts = Object.values(counts).filter(c => c % 2 !== 0).length;
  return oddCounts <= 1;
}
canFormPalindrome("carrace"); // true — rearranges to 'racecar'
```

---

## 4. 🟢 Check if two strings are anagrams

**Problem:** Determine if two strings are anagrams of each other (same characters, same frequency, different order).

**Answer:**
```javascript
function isAnagram(a, b) {
  const normalize = (str) =>
    str.toLowerCase().replace(/[^a-z0-9]/g, "").split("").sort().join("");
  return normalize(a) === normalize(b);
}

isAnagram("listen", "silent"); // true
isAnagram("hello", "world");   // false
```

**Why this is the go-to answer, and its actual complexity:** sorting both strings and comparing is O(n log n) due to the sort — clean and easy to explain, and fine for the vast majority of interview-sized inputs.

**The O(n) follow-up interviewers often want:** count character frequencies with a hash map instead of sorting — avoids the log n factor entirely:
```javascript
function isAnagramCounting(a, b) {
  const cleanA = a.toLowerCase().replace(/[^a-z0-9]/g, "");
  const cleanB = b.toLowerCase().replace(/[^a-z0-9]/g, "");
  if (cleanA.length !== cleanB.length) return false; // early exit — different lengths can't match

  const counts = {};
  for (const ch of cleanA) counts[ch] = (counts[ch] || 0) + 1;
  for (const ch of cleanB) {
    if (!counts[ch]) return false; // character missing, or count already exhausted back to 0
    counts[ch]--;
  }
  return true;
}
```
**Interview tip:** mention the length-mismatch early exit and the O(n) vs O(n log n) trade-off proactively — being asked to optimize your own first answer is one of the most common live follow-ups for this exact problem.

---

## 5. 🟢 Find the second-largest number in an array

**Problem:** Return the second-largest distinct value in an array of numbers, in a single pass (not by sorting).

**Answer:**
```javascript
function secondLargest(nums) {
  let largest = -Infinity;
  let second = -Infinity;
  for (const n of nums) {
    if (n > largest) {
      second = largest; // the old largest becomes the new second-largest
      largest = n;
    } else if (n > second && n < largest) { // n < largest excludes duplicates of the max
      second = n;
    }
  }
  return second === -Infinity ? null : second; // null if no valid second-largest exists
}

secondLargest([3, 1, 4, 1, 5, 9, 2, 6]); // 6
secondLargest([5, 5, 5]);                 // null — no distinct second value
```

**Why single-pass over `[...new Set(nums)].sort((a,b)=>b-a)[1]`:** the sort-based one-liner is O(n log n) and easy to write, but this is specifically an O(n) single-pass question — the point is tracking two running values simultaneously and correctly updating both when a new maximum is found (the trickiest line is `second = largest` happening *before* `largest = n`, not after).

**Edge cases to name unprompted:** arrays with fewer than 2 distinct values (return `null` or throw, per the interviewer's preference — ask), and duplicate maximum values (`[5, 5, 5]` has no valid "second largest" even though the array has 3 elements) — the `n < largest` condition in the `else if` is specifically there to reject duplicates of the current max from being counted as the second-largest.

---

## 6. 🟢 Remove duplicates from an array

**Problem:** Return an array with duplicate values removed, preserving original order.

**Answer:**
```javascript
// Modern, idiomatic — Set preserves insertion order
function unique(arr) {
  return [...new Set(arr)];
}

unique([1, 2, 2, 3, 1, 4]); // [1, 2, 3, 4]
```

**The manual version interviewers sometimes want** (to check you understand *why* `Set` works, not just that it exists):
```javascript
function uniqueManual(arr) {
  const seen = new Set();
  const result = [];
  for (const item of arr) {
    if (!seen.has(item)) {
      seen.add(item);
      result.push(item);
    }
  }
  return result;
}
```
Both are O(n) — `Set` lookups (`has`/`add`) are O(1) average case, same as a hash map.

**The gotcha worth raising proactively:** `Set` uses **`SameValueZero`** equality — this correctly treats `NaN` as equal to itself (`new Set([NaN, NaN]).size === 1`, unlike `NaN === NaN` which is `false`), but it does **not** deduplicate objects/arrays by structural equality — `[{a:1}, {a:1}]` stays as two elements, since `Set` compares object *references*, not contents. Deduplicating by object structure requires either `JSON.stringify` as a comparison key (with its own caveats — see the deep-clone question) or a custom equality check.

---

## 7. 🟢 Find the longest word in a string

**Problem:** Given a sentence, return the longest word. On a tie, return the first one that appears.

**Answer:**
```javascript
function longestWord(sentence) {
  return sentence
    .split(/\s+/) // split on whitespace, handles multiple spaces between words
    .reduce((longest, word) => (word.length > longest.length ? word : longest), "");
}

longestWord("The quick brown fox jumps over the lazy dog"); // 'quick'
```

**Why `reduce` with a strict `>` comparison, not `>=`:** using `>=` instead of `>` would make the comparison prefer the *last* word of equal max length instead of the first — the strict `>` is what guarantees "first word wins ties," matching the problem's usual spec. This small detail (`>` vs `>=`) is a common place candidates get the tie-breaking behavior backwards without realizing it.

**Follow-up — strip punctuation before comparing lengths:**
```javascript
function longestWordClean(sentence) {
  return sentence
    .split(/\s+/)
    .map(w => w.replace(/[^a-zA-Z0-9]/g, "")) // strip trailing punctuation like "dog."
    .reduce((longest, word) => (word.length > longest.length ? word : longest), "");
}
```

---

## 8. 🟡 Two Sum

**Problem:** Given an array of numbers and a target, return the indices of the two numbers that add up to the target. Assume exactly one solution exists.

**Answer:**
```javascript
function twoSum(nums, target) {
  const seen = new Map(); // value -> index of previously seen numbers
  for (let i = 0; i < nums.length; i++) {
    const complement = target - nums[i];
    if (seen.has(complement)) {
      return [seen.get(complement), i];
    }
    seen.set(nums[i], i);
  }
  return []; // no solution found
}

twoSum([2, 7, 11, 15], 9); // [0, 1] — nums[0] + nums[1] = 2 + 7 = 9
```

**Why this is one of the most-asked coding questions across the entire industry, not just frontend:** it's the canonical example of trading space for time. The brute-force nested-loop approach is O(n²) — for each number, scan the rest of the array for its complement. The hash-map version above is O(n) time / O(n) space — as you iterate once, you check whether you've *already seen* the number that would complete the current one, storing each number's index as you go.

**The detail that trips people up:** you check `seen.has(complement)` **before** adding the current number to the map, not after — otherwise a value could incorrectly pair with itself (e.g., target `4`, current number `2` — you don't want `2` to match against itself unless the array genuinely has two separate `2`s at different indices).

**Common follow-up — "what if there are multiple valid pairs and you need all of them?"**
```javascript
function twoSumAll(nums, target) {
  const seen = new Map();
  const pairs = [];
  for (let i = 0; i < nums.length; i++) {
    const complement = target - nums[i];
    if (seen.has(complement)) pairs.push([seen.get(complement), i]);
    seen.set(nums[i], i); // overwrites — only tracks the MOST RECENT index per value
  }
  return pairs;
}
```

---

## 9. 🟡 Check for balanced parentheses/brackets

**Problem:** Given a string of brackets (`()[]{}`, possibly mixed with other characters), determine if every opening bracket has a matching closing bracket in the correct order.

**Answer:**
```javascript
function isBalanced(str) {
  const pairs = { ")": "(", "]": "[", "}": "{" };
  const stack = [];

  for (const char of str) {
    if (char === "(" || char === "[" || char === "{") {
      stack.push(char);
    } else if (char === ")" || char === "]" || char === "}") {
      if (stack.pop() !== pairs[char]) return false; // mismatched or nothing to pop
    }
    // any other character is ignored
  }

  return stack.length === 0; // an unclosed opening bracket leaves the stack non-empty
}

isBalanced("{[()()]}"); // true
isBalanced("{[(])}");   // false — brackets close out of order
isBalanced("(()");      // false — unclosed opening paren
```

**Why a stack is the correct data structure here (worth stating explicitly):** brackets nest in **LIFO order** — the *most recently opened* bracket must be the *next one closed*. A stack's `push`/`pop` naturally models exactly that constraint. Trying to solve this with counters (counting `(` vs `)`) fails on inputs like `")("`, which has equal counts but is clearly unbalanced — order matters, not just totals.

**Two failure modes to check for explicitly, both of which the code above handles:**
1. **A closing bracket with nothing to match** — `stack.pop()` on an empty stack returns `undefined`, which correctly fails the `!== pairs[char]` check.
2. **Leftover opening brackets at the end** — the final `stack.length === 0` check catches strings like `"((("` that never got closed at all.

---

## 10. 🟡 Group an array of objects by a key (`groupBy`)

**Problem:** Given an array of objects, group them into an object keyed by some property (or a custom function of the element).

**Answer:**
```javascript
function groupBy(arr, keyFn) {
  return arr.reduce((groups, item) => {
    const key = typeof keyFn === "function" ? keyFn(item) : item[keyFn];
    (groups[key] ??= []).push(item); // ??= creates the array on first encounter of a key
    return groups;
  }, {});
}

const people = [
  { name: "Alice", age: 25 },
  { name: "Bob", age: 30 },
  { name: "Carol", age: 25 },
];

groupBy(people, "age");
// { 25: [{name:'Alice',age:25}, {name:'Carol',age:25}], 30: [{name:'Bob',age:30}] }

groupBy(people, (p) => (p.age >= 30 ? "senior" : "junior"));
// { junior: [Alice, Carol], senior: [Bob] }
```

**Why accept both a string key AND a function:** matches the ergonomics of Lodash's `_.groupBy` (and the native `Object.groupBy`, added in ES2024) — a string is convenient for the common case (`groupBy(arr, 'age')`), but a function handles derived/computed grouping keys that don't correspond to a literal property (like the junior/senior bucketing above). Supporting both with one small `typeof` check is a good signal of API design thinking, not just algorithm correctness.

**`??=` (logical nullish assignment) explained inline, since it's easy to skim past:** `(groups[key] ??= [])` means "if `groups[key]` is `null`/`undefined`, assign it `[]`; either way, evaluate to the (possibly just-created) array" — a compact way to write the common "initialize on first use" pattern without a separate `if (!groups[key])` check.

**Note on the modern native alternative:** `Object.groupBy(arr, keyFn)` (ES2024) does exactly this natively now — worth mentioning you're aware of it, while still being able to implement it by hand, since interviewers are testing the underlying pattern (reduce + accumulator object), not whether you've memorized the newest API.

---

## 11. 🟡 Chunk an array into groups of size N

**Problem:** Split an array into sub-arrays ("chunks") of a given maximum size.

**Answer:**
```javascript
function chunk(arr, size) {
  if (size <= 0) throw new Error("Chunk size must be positive");
  const result = [];
  for (let i = 0; i < arr.length; i += size) {
    result.push(arr.slice(i, i + size)); // slice handles the final, possibly shorter, chunk automatically
  }
  return result;
}

chunk([1, 2, 3, 4, 5, 6, 7], 3); // [[1,2,3], [4,5,6], [7]]
```

**Why `slice` handles the edge case for free:** `arr.slice(i, i + size)` never throws or needs special-casing when `i + size` exceeds `arr.length` — `slice` simply clamps to the array's actual end, which is exactly why the last chunk (`[7]`) comes out shorter without any extra conditional logic.

**The `reduce`-based one-liner version, if asked for something more compact:**
```javascript
const chunkReduce = (arr, size) =>
  arr.reduce((chunks, item, i) => {
    const chunkIndex = Math.floor(i / size);
    (chunks[chunkIndex] ??= []).push(item);
    return chunks;
  }, []);
```

**Practical use case worth naming:** batching API requests (send 100 IDs in chunks of 20 to respect a rate limit or URL length cap), or paginating a large in-memory list for rendering — this is a genuinely common real-world utility, not just an academic exercise.

---

## 12. 🟡 Implement `Function.prototype.bind` from scratch

**Problem:** Implement your own version of `.bind()` — fixing `this` and optionally partial-applying leading arguments, without using the native `bind`.

**Answer:**
```javascript
Function.prototype.myBind = function (context, ...boundArgs) {
  const originalFn = this; // 'this' inside myBind is the function .myBind() was called on

  return function (...callArgs) {
    // Support being called with 'new' — if so, 'this' should be the new instance, not the bound context
    const isNewCall = this instanceof boundFn;
    return originalFn.apply(isNewCall ? this : context, [...boundArgs, ...callArgs]);
  };

  function boundFn() {} // placeholder used only for the instanceof check above — see note below
};

function greet(greeting, punctuation) {
  return `${greeting}, ${this.name}${punctuation}`;
}

const user = { name: "Alice" };
const boundGreet = greet.myBind(user, "Hello");
boundGreet("!"); // 'Hello, Alice!'
```

**What this tests beyond "can you write a wrapper function":**
- **Closures** — the returned function closes over `originalFn`, `context`, and `boundArgs` from the outer scope.
- **Partial application** — arguments passed to `.myBind()` itself (`boundArgs`) are prepended to whatever arguments the bound function is later called with (`callArgs`), via `[...boundArgs, ...callArgs]`.
- **Correct `this` forwarding** — `originalFn.apply(context, ...)`, not `originalFn.call(context, ...)`, since we're spreading an already-assembled array of arguments.

**The `new` edge case above is a genuinely advanced detail, worth flagging as optional/bonus:** the real spec says a bound function, if called with `new`, should ignore the bound `this` and use the newly constructed object instead — the `isNewCall` check (a simplified approximation) is a nod to that behavior. Most interviewers are satisfied with the simpler version that omits this entirely:
```javascript
Function.prototype.myBindSimple = function (context, ...boundArgs) {
  const originalFn = this;
  return function (...callArgs) {
    return originalFn.apply(context, [...boundArgs, ...callArgs]);
  };
};
```
**Lead with the simple version, then mention the `new`-interaction edge case exists** if you want to signal depth — implementing the simple version correctly and clearly is worth more than a half-correct attempt at the full spec.

---

## 13. 🟡 Find the most frequently occurring element

**Problem:** Given an array (or string), return the element that appears most often. On a tie, return whichever appeared first.

**Answer:**
```javascript
function mostFrequent(arr) {
  const counts = new Map();
  let maxCount = 0;
  let result = arr[0];

  for (const item of arr) {
    const count = (counts.get(item) || 0) + 1;
    counts.set(item, count);
    if (count > maxCount) { // strict > preserves "first to reach the max" on ties
      maxCount = count;
      result = item;
    }
  }
  return result;
}

mostFrequent([1, 3, 2, 3, 4, 3, 2]); // 3 (appears 3 times)
mostFrequent("aabbbcc".split(""));    // 'b'
```

**Why tracking `maxCount`/`result` inline during the single pass, instead of building the full frequency map first and then scanning it separately:** it's still O(n) either way, but the inline version avoids a second full pass over the map — a small but real efficiency habit worth mentioning, and it naturally produces "first element to reach the current max wins ties" behavior via the strict `>` check, same tie-breaking principle as the longest-word problem above.

**Common follow-up — "return ALL elements tied for most frequent":**
```javascript
function allMostFrequent(arr) {
  const counts = new Map();
  for (const item of arr) counts.set(item, (counts.get(item) || 0) + 1);
  const maxCount = Math.max(...counts.values());
  return [...counts.entries()].filter(([, count]) => count === maxCount).map(([item]) => item);
}
```

---

## 14. 🟡 Implement `Array.prototype.flat(depth)` for arbitrary depth

**Problem:** Flatten a nested array up to a given depth (default depth 1, matching the native method's default), without using the built-in `.flat()`.

**Answer:**
```javascript
function customFlat(arr, depth = 1) {
  if (depth <= 0) return arr.slice(); // depth exhausted — return a shallow copy, don't flatten further

  return arr.reduce((acc, item) => {
    if (Array.isArray(item)) {
      acc.push(...customFlat(item, depth - 1)); // recurse with one less depth remaining
    } else {
      acc.push(item);
    }
    return acc;
  }, []);
}

customFlat([1, [2, [3, [4]]]]);        // [1, 2, [3, [4]]]  — default depth 1
customFlat([1, [2, [3, [4]]]], 2);      // [1, 2, 3, [4]]
customFlat([1, [2, [3, [4]]]], Infinity); // [1, 2, 3, 4] — fully flat
```

**Why this is a different (and more general) problem than the plain "flatten an array" question:** the plain flatten problem always goes infinitely deep; this one specifically tests whether you correctly **thread a decrementing depth counter through the recursion** — the base case (`depth <= 0`) is what makes shallow, partial flattening actually work, rather than either "flatten everything" or "flatten nothing."

**Edge case worth naming:** `depth = 0` should be a genuine no-op (return an equivalent but shallow-copied array, matching native `[].flat(0)` behavior) — the `arr.slice()` in the base case handles this correctly rather than accidentally mutating or returning the original reference.

---

## 15. 🔴 Implement your own `new` operator

**Problem:** Implement a function `myNew(Constructor, ...args)` that replicates what the `new` keyword does internally.

**Answer:**
```javascript
function myNew(Constructor, ...args) {
  // 1. Create a new plain object, linked to the constructor's prototype
  const obj = Object.create(Constructor.prototype);

  // 2. Call the constructor with 'this' bound to the new object
  const result = Constructor.apply(obj, args);

  // 3. If the constructor explicitly returned an OBJECT, use that instead of 'obj'
  //    (this matches real 'new' semantics — returning a primitive from a constructor is ignored)
  return result !== null && typeof result === "object" ? result : obj;
}

function Person(name) {
  this.name = name;
}
Person.prototype.greet = function () { return `Hi, I'm ${this.name}`; };

const p = myNew(Person, "Alice");
p.greet();               // "Hi, I'm Alice"
p instanceof Person;     // true — the prototype chain is correctly wired up
```

**The four steps `new` actually performs internally, which this implementation is deliberately structured to mirror:**
1. Create a brand-new empty object.
2. Link that object's `[[Prototype]]` to the constructor function's `.prototype` property (`Object.create(Constructor.prototype)` does exactly this).
3. Execute the constructor function with `this` bound to the new object.
4. Return the new object — **unless** the constructor explicitly returned its own object (in which case that object wins instead; returning a primitive like a string or number from a constructor is silently ignored by real `new`, which is why step 3 checks `typeof result === "object"` specifically).

**Why step 4's object-vs-primitive check is the detail that separates a correct answer from an almost-correct one:** many first attempts either always return `obj` (ignoring the case where the constructor returns its own object) or always return whatever the constructor returned (breaking for constructors that return `undefined`, which is the overwhelmingly common case). Getting this exactly right is what interviewers are specifically listening for.

---

## 16. 🔴 Implement `instanceof` from scratch

**Problem:** Implement `myInstanceof(obj, Constructor)`, replicating the `instanceof` operator's prototype-chain walk.

**Answer:**
```javascript
function myInstanceof(obj, Constructor) {
  if (typeof obj !== "object" || obj === null) return false; // primitives are never instances of anything

  let proto = Object.getPrototypeOf(obj);
  const target = Constructor.prototype;

  while (proto !== null) {
    if (proto === target) return true; // found the constructor's prototype somewhere up the chain
    proto = Object.getPrototypeOf(proto); // walk one level further up
  }
  return false; // reached the end of the chain (null) without finding a match
}

class Animal {}
class Dog extends Animal {}
const d = new Dog();

myInstanceof(d, Dog);    // true
myInstanceof(d, Animal); // true — walks past Dog.prototype to find Animal.prototype up the chain
myInstanceof(d, Array);  // false
```

**What `instanceof` is actually checking, which this makes explicit:** it does **not** check the constructor's *name* or check `obj.constructor === Constructor` (a common but incorrect assumption) — it walks `obj`'s prototype chain (`Object.getPrototypeOf` repeatedly) looking for whether `Constructor.prototype` appears anywhere in that chain. This is exactly why `instanceof` correctly reports `true` for a subclass instance against a parent class (`d instanceof Animal`) — inheritance via `extends` works by chaining prototypes, so `Animal.prototype` genuinely does appear further up `d`'s chain.

**Why this breaks across realms/iframes (worth mentioning as a known limitation, matching the real operator's behavior):** each iframe/worker has its own global objects, including its own `Array.prototype` — an array created in one iframe will correctly walk its *own* realm's prototype chain, but will never match `Constructor.prototype` from a *different* realm's `Array`, since they're different object references even though they represent conceptually "the same" built-in. This is a real `instanceof` limitation, not a bug in this implementation — `Array.isArray()` exists specifically to sidestep this problem for arrays.

---

## 17. 🔴 Deep clone an object, handling circular references

**Problem:** Implement `deepClone(obj)` that correctly handles nested objects/arrays AND objects that reference themselves (directly or indirectly) — without stack-overflowing or infinite-looping.

**Answer:**
```javascript
function deepClone(value, seen = new WeakMap()) {
  if (value === null || typeof value !== "object") return value; // primitives: return as-is

  if (seen.has(value)) return seen.get(value); // already cloned this exact object — reuse the clone

  let clone;
  if (Array.isArray(value)) {
    clone = [];
  } else if (value instanceof Date) {
    clone = new Date(value.getTime());
    seen.set(value, clone);
    return clone; // Date has no enumerable own keys to iterate — clone and return immediately
  } else if (value instanceof Map) {
    clone = new Map();
    seen.set(value, clone);
    value.forEach((v, k) => clone.set(deepClone(k, seen), deepClone(v, seen)));
    return clone;
  } else {
    clone = {};
  }

  seen.set(value, clone); // register BEFORE recursing — this is what breaks the circular loop

  for (const key of Object.keys(value)) {
    clone[key] = deepClone(value[key], seen);
  }
  return clone;
}

const obj = { name: "Alice" };
obj.self = obj; // circular reference

const cloned = deepClone(obj);
cloned.self === cloned; // true — the clone correctly points to ITSELF, not the original
cloned !== obj;          // true — genuinely a separate object
```

**The mechanism that makes circular references work, which is the entire point of this question:** a `WeakMap` (`seen`) maps each **original** object to its **already-created clone**. Critically, the clone is registered in `seen` **before** its properties are recursively cloned — so when the recursion loops back around to the same original object (because it references itself), `seen.has(value)` is now `true`, and the *already-in-progress* clone is returned instead of recursing infinitely.

**Why `WeakMap` specifically, not a plain `Map` or array:** `WeakMap` keys are weakly held — if the original object being cloned has no other references once cloning finishes, both the original and the `seen` map entry can be garbage collected. A regular `Map` would hold a strong reference to every object ever cloned for the lifetime of the `seen` map, which is a memory leak risk in long-running processes that call `deepClone` repeatedly.

**Explicitly name what's still missing, since a truly complete version is a lot of code:** this handles the two most commonly-tested types (`Date`, `Map`) beyond plain objects/arrays, but a fully general version would also need `Set`, `RegExp`, `ArrayBuffer`/typed arrays, and would need to decide what to do with functions and Symbols (usually: skip them, since they generally shouldn't be "cloned"). For production code, prefer the native `structuredClone()` — it handles all of this correctly out of the box; implementing it by hand is specifically an exercise in understanding *why* circular references are hard, not a suggestion to replace the native function.

---

## 18. 🔴 Retry an async function with exponential backoff

**Problem:** Given an async function that might fail (e.g., a flaky network request), implement a `retry` wrapper that retries it up to N times, waiting progressively longer between attempts.

**Answer:**
```javascript
function retry(fn, { retries = 3, baseDelay = 200, factor = 2 } = {}) {
  return async function (...args) {
    let lastError;
    for (let attempt = 0; attempt <= retries; attempt++) {
      try {
        return await fn(...args); // success — return immediately, no further attempts
      } catch (err) {
        lastError = err;
        if (attempt === retries) break; // out of retries — stop and throw below
        const delay = baseDelay * factor ** attempt; // exponential growth: 200, 400, 800, 1600...
        await new Promise(resolve => setTimeout(resolve, delay));
      }
    }
    throw lastError; // all attempts exhausted — surface the LAST error encountered
  };
}

const flakyFetch = () => fetch("/api/data").then(r => {
  if (!r.ok) throw new Error(`HTTP ${r.status}`);
  return r.json();
});

const reliableFetch = retry(flakyFetch, { retries: 4, baseDelay: 300 });
reliableFetch().then(data => console.log(data)).catch(err => console.error("All retries failed:", err));
```

**Why exponential (not fixed-interval) backoff is the "correct" answer to name explicitly:** retrying immediately, or at a fixed interval, tends to hammer a struggling server right when it's least able to handle load (this is a real-world failure pattern called a "retry storm"). Exponential backoff (`baseDelay * factor ** attempt`) spaces out retries progressively — giving the failing dependency more time to recover with each subsequent attempt, which is standard practice in real production retry logic (AWS SDKs, gRPC, most HTTP client libraries default to some form of this).

**A genuinely important production follow-up worth raising proactively — jitter:** if many clients all start retrying a failed shared dependency at the exact same moment, pure exponential backoff means they all retry *again* at the same synchronized intervals — still a thundering-herd problem, just spaced out. Adding random jitter desynchronizes clients:
```javascript
const delay = baseDelay * factor ** attempt * (0.5 + Math.random() * 0.5); // ±50% randomization
```

**Edge case to name:** not every error should be retried — a `404 Not Found` or a `401 Unauthorized` will fail identically on every retry (retrying is pure wasted time/load), while a `503 Service Unavailable` or a network timeout genuinely might succeed on a later attempt. A production-grade version accepts a `shouldRetry(error)` predicate rather than retrying unconditionally on any thrown error.

---

## 19. 🔴 Implement a simple rate limiter

**Problem:** Implement a function that only allows an action to run at most N times within a rolling time window (a common building block for API throttling, both client- and server-side).

**Answer:**
```javascript
// Sliding-window rate limiter using a timestamp log
function createRateLimiter(maxCalls, windowMs) {
  let timestamps = [];

  return function isAllowed() {
    const now = Date.now();
    timestamps = timestamps.filter(t => now - t < windowMs); // drop timestamps outside the current window

    if (timestamps.length < maxCalls) {
      timestamps.push(now);
      return true; // under the limit — action allowed
    }
    return false; // at capacity within the current window — reject
  };
}

const limiter = createRateLimiter(3, 1000); // max 3 calls per 1000ms rolling window
limiter(); // true
limiter(); // true
limiter(); // true
limiter(); // false — 4th call within the same second is rejected
// after ~1000ms passes, calls become allowed again as old timestamps age out
```

**Why this is called a "sliding window" and how it differs from a simpler "fixed window" approach:** a fixed-window limiter (e.g., "reset the counter to 0 every clock-aligned second") has a well-known edge-case flaw — a burst of `maxCalls` right at the *end* of one window plus another full burst right at the *start* of the next window means `2 × maxCalls` requests can slip through in a very short real-world time span, even though each individual window's count looks compliant. The sliding-window version above avoids this by continuously filtering `timestamps` against "now minus windowMs," rather than resetting on a fixed clock boundary — the constraint is always genuinely "no more than N calls in *any* trailing windowMs-long span," not "N calls per calendar-aligned bucket."

**Complexity trade-off worth naming:** this implementation is O(n) per call in the worst case (filtering the timestamp array), where n is bounded by `maxCalls` — fine for small limits, but a **token bucket** algorithm (maintaining a numeric token count that refills at a fixed rate, rather than an array of individual timestamps) is the more common production choice for very high-throughput scenarios, since it's O(1) per check instead of needing to filter an array.

**Practical use case:** debouncing/throttling (covered elsewhere) limit a *single* user's UI-triggered calls; a rate limiter like this is the same underlying idea applied to backend concerns — capping requests per API key, preventing a retry loop (see the previous question) from accidentally DDOSing your own backend, or client-side guarding against double-submit on a form.

---

## 20. 🔴 Implement `Promise.race` from scratch

**Problem:** Implement `Promise.race`, which settles (fulfills or rejects) as soon as the *first* promise in the input array settles, with that same value/reason.

**Answer:**
```javascript
function promiseRace(promises) {
  return new Promise((resolve, reject) => {
    if (promises.length === 0) return; // spec behavior: an empty array never settles at all — no timeout, nothing

    promises.forEach((p) => {
      Promise.resolve(p).then(resolve, reject); // whichever promise settles FIRST wins — resolve/reject only fire once
    });
  });
}

const fast = new Promise(resolve => setTimeout(() => resolve("fast"), 100));
const slow = new Promise(resolve => setTimeout(() => resolve("slow"), 500));

promiseRace([fast, slow]).then(console.log); // 'fast' — after ~100ms, 'slow' is still pending and ignored
```

**Why this implementation is genuinely short, and why that's not a red flag:** a native `Promise`'s `resolve`/`reject` functions can only meaningfully fire *once* — every subsequent call after the first is a silent no-op (see the "settle-once guarantee" in the from-scratch-`Promise` question, if you've covered that one). `Promise.race` exploits this directly: attach `.then(resolve, reject)` to *every* input promise, and whichever settles first naturally "wins" — every later settlement from the other promises is automatically ignored by the outer promise's own once-only semantics. No manual "have we already resolved?" flag is needed, because the underlying `Promise` machinery already provides that guarantee for free.

**The classic practical use case — implementing a timeout for any promise-based operation:**
```javascript
function withTimeout(promise, ms) {
  const timeout = new Promise((_, reject) =>
    setTimeout(() => reject(new Error(`Timed out after ${ms}ms`)), ms)
  );
  return promiseRace([promise, timeout]); // whichever settles first: the real operation, or the timeout
}

await withTimeout(fetch("/api/slow-endpoint"), 5000); // rejects if the fetch takes longer than 5s
```

**Edge case worth naming (and matching real spec behavior):** an empty array (`Promise.race([])`) returns a promise that **never settles** — not an immediate rejection, not `undefined`. This is a genuinely easy detail to get wrong (a natural instinct is to reject immediately with "no promises given"), and the implementation above handles it correctly simply by doing nothing when `promises.length === 0`, leaving the returned promise permanently pending, exactly matching native behavior.
