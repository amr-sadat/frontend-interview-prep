# 🚀 JavaScript Interview Preparation Guide
> 🟢 Easy | 🟡 Medium | 🔴 Advanced

---

## Table of Contents

### 🟢 Easy

1. [🟢 What is the difference between `var`, `let`, and `const`?](#1--what-is-the-difference-between-var-let-and-const)
2. [🟢 What is the difference between `==` and `===`?](#2--what-is-the-difference-between--and-)
3. [🟢 What are closures?](#3--what-are-closures)
4. [🟢 What is the difference between `null` and `undefined`?](#4--what-is-the-difference-between-null-and-undefined)
5. [🟢 How do arrow functions differ from regular functions?](#5--how-do-arrow-functions-differ-from-regular-functions)
6. [🟢 How is `this` determined in JavaScript?](#6--how-is-this-determined-in-javascript)
7. [🟢 What are destructuring and the spread/rest operators?](#7--what-are-destructuring-and-the-spreadrest-operators)
8. [🟢 What are truthy/falsy values, and how does type coercion work?](#8--what-are-truthyfalsy-values-and-how-does-type-coercion-work)
9. [🟢 What do optional chaining (`?.`) and nullish coalescing (`??`) do?](#9--what-do-optional-chaining--and-nullish-coalescing--do)
10. [🟢 How do you reliably check a value's type in JavaScript?](#10--how-do-you-reliably-check-a-values-type-in-javascript)

### 🟡 Medium

11. [🟡 Explain the JavaScript Event Loop.](#11--explain-the-javascript-event-loop)
12. [🟡 What is prototypal inheritance?](#12--what-is-prototypal-inheritance)
13. [🟡 How do Promises and `async/await` work?](#13--how-do-promises-and-asyncawait-work)
14. [🟡 What is the difference between `call`, `apply`, and `bind`?](#14--what-is-the-difference-between-call-apply-and-bind)
15. [🟡 What are WeakMap and WeakSet?](#15--what-are-weakmap-and-weakset)
16. [🟡 Explain how the V8 Garbage Collector works and what causes memory leaks in SPAs.](#16--explain-how-the-v8-garbage-collector-works-and-what-causes-memory-leaks-in-spas)
17. [🟡 What are JavaScript Generators and Iterators?](#17--what-are-javascript-generators-and-iterators)
18. [🟡 What's the difference between `map`, `filter`, `reduce`, and `forEach`?](#18--whats-the-difference-between-map-filter-reduce-and-foreach)
19. [🟡 What's the difference between shallow copy and deep copy?](#19--whats-the-difference-between-shallow-copy-and-deep-copy)
20. [🟡 What's the difference between `Promise.all`, `Promise.race`, `Promise.allSettled`, and `Promise.any`?](#20--whats-the-difference-between-promiseall-promiserace-promiseallsettled-and-promiseany)
21. [🟡 What's the difference between ES Modules and CommonJS?](#21--whats-the-difference-between-es-modules-and-commonjs)
22. [🟡 What's the difference between `Object.freeze`, `Object.seal`, and `Object.preventExtensions`?](#22--whats-the-difference-between-objectfreeze-objectseal-and-objectpreventextensions)
23. [🟡 What is event delegation, and how does event bubbling/capturing work?](#23--what-is-event-delegation-and-how-does-event-bubblingcapturing-work)

### 🔴 Advanced

24. [🔴 Explain V8 engine internals: parsing, AST, Ignition, TurboFan.](#24--explain-v8-engine-internals-parsing-ast-ignition-turbofan)
25. [🔴 What are Proxy and Reflect objects?](#25--what-are-proxy-and-reflect-objects)
26. [🔴 Describe how tree-shaking works at the JS module level.](#26--describe-how-tree-shaking-works-at-the-js-module-level)
27. [🔴 What is the Temporal Dead Zone (TDZ)?](#27--what-is-the-temporal-dead-zone-tdz)
28. [🔴 Implement debounce and throttle from scratch.](#28--implement-debounce-and-throttle-from-scratch)
29. [🔴 Implement `Promise.all` from scratch.](#29--implement-promiseall-from-scratch)
30. [🔴 What is memoization, and how do you implement it?](#30--what-is-memoization-and-how-do-you-implement-it)
31. [🔴 What are private class fields, and how do they differ from convention-based privacy?](#31--what-are-private-class-fields-and-how-do-they-differ-from-convention-based-privacy)
32. [🔴 What is currying, and how do you implement a generic `curry()` function?](#32--what-is-currying-and-how-do-you-implement-a-generic-curry-function)

---

## Interview Questions

### 1. 🟢 What is the difference between `var`, `let`, and `const`?

**Answer:**

|                 | `var`                | `let`     | `const`   |
| --------------- | --------------------- | --------- | --------- |
| Scope           | Function              | Block     | Block     |
| Hoisted         | Yes (as `undefined`) | Yes (TDZ) | Yes (TDZ) |
| Re-declare      | Yes                   | No        | No        |
| Re-assign       | Yes                   | Yes       | No        |
| Global property | Yes                   | No        | No        |

**`const`** doesn't mean immutable — objects and arrays assigned to `const` can still be mutated. Use `Object.freeze()` for shallow immutability.

**Best practice:** Default to `const`, use `let` when reassignment is needed, avoid `var`.

---

### 2. 🟢 What is the difference between `==` and `===`?

**Answer:**

- **`===` (strict equality)** — Compares value AND type. No type coercion.
- **`==` (loose equality)** — Compares value after type coercion. Follows the Abstract Equality Comparison algorithm.

```javascript
0 == "0"; // true  (string coerced to number)
0 === "0"; // false (different types)
null == undefined; // true (special case)
null === undefined; // false
NaN == NaN; // false (NaN is never equal to itself)
```

**Always use `===`** unless you explicitly need type coercion (rare).

---

### 3. 🟢 What are closures?

**Answer:**
A closure is a function that **remembers and accesses its lexical scope** even when executed outside that scope.

```javascript
function makeCounter() {
  let count = 0; // lexical scope
  return {
    increment: () => ++count,
    decrement: () => --count,
    value: () => count,
  };
}

const counter = makeCounter();
counter.increment(); // 1
counter.increment(); // 2
counter.value(); // 2
// count is not directly accessible
```

**Use cases:** Module pattern, data privacy, memoization, partial application, event handlers preserving state.

---

### 4. 🟢 What is the difference between `null` and `undefined`?

**Answer:**

- **`undefined`** — Variable declared but not assigned; function returns nothing; property doesn't exist.
- **`null`** — Intentional absence of a value. Must be explicitly set.

```javascript
typeof undefined; // 'undefined'
typeof null; // 'object' (historical JS bug)

let x; // undefined
let y = null; // null (intentional empty)

null == undefined; // true
null === undefined; // false
```

**`undefined`** is the language default; **`null`** is a programmer's choice. In Angular HTTP, `null` is often used to reset a value, while `undefined` means "not yet received."

---

### 5. 🟢 How do arrow functions differ from regular functions?

**Answer:**

1. **`this` binding** — Arrow functions don't have their own `this`; they inherit it from the enclosing lexical scope. Regular functions bind `this` at call time.
2. **`arguments` object** — Arrow functions don't have `arguments`.
3. **Constructor** — Arrow functions cannot be used as constructors (`new` throws an error).
4. **`prototype`** — Arrow functions have no `prototype` property.

```javascript
class Timer {
  start() {
    // ✅ Arrow function: 'this' refers to the Timer instance
    setInterval(() => console.log(this), 1000);

    // ❌ Regular function: 'this' would be undefined (strict) or window
    setInterval(function () {
      console.log(this);
    }, 1000);
  }
}
```

---

### 6. 🟢 How is `this` determined in JavaScript?

**Answer:**
Unlike lexically-scoped variables, `this` is determined by **how a function is called** (its call-site), not where it's defined — with one major exception (arrow functions, see below). Four binding rules, in order of precedence:

```javascript
// 1. Default binding — plain function call
function show() { console.log(this); }
show(); // undefined (strict mode) or window/globalThis (sloppy mode)

// 2. Implicit binding — called as a method on an object
const obj = { name: "Alice", show() { console.log(this.name); } };
obj.show(); // 'Alice' — 'this' is whatever is left of the dot at call time

// 3. Explicit binding — call/apply/bind
show.call({ name: "Bob" }); // 'this' forced to the given object

// 4. 'new' binding — constructor call
function Person(name) { this.name = name; }
const p = new Person("Carol"); // 'this' is the newly created object
```

**The classic gotcha — losing `this` when detaching a method:**
```javascript
const obj = { name: "Alice", show() { console.log(this.name); } };
const detached = obj.show;
detached(); // undefined — 'this' reverts to default binding, the object context is lost
```
This is exactly why event handlers, `setTimeout` callbacks, and array callbacks passed as bare references (`btn.addEventListener('click', obj.show)`) silently break `this` — the function is called *without* its original object context.

**Arrow functions bypass all four rules** — they have no `this` of their own and instead capture `this` from the enclosing lexical scope at definition time, which is why they're the standard fix for callback context loss (see the arrow-vs-regular-function question above).

---

### 7. 🟢 What are destructuring and the spread/rest operators?

**Answer:**
Both use `...`/braces-and-brackets syntax to unpack or gather values, but in opposite directions.

**Destructuring** — unpacks values from arrays/objects into individual variables:
```javascript
const [first, second] = [10, 20]; // first = 10, second = 20
const { name, age = 18 } = { name: "Alice" }; // age falls back to default: 18
const { name: userName } = { name: "Alice" }; // rename while destructuring: userName = "Alice"

function greet({ name, age }) { return `${name}, ${age}`; } // destructure directly in params
```

**Spread (`...`)** — expands an iterable/object into individual elements:
```javascript
const arr = [1, 2, 3];
const copy = [...arr, 4]; // [1, 2, 3, 4] — shallow copy + append
const merged = { ...defaults, ...overrides }; // later keys win on conflict
```

**Rest (`...`)** — the inverse of spread: gathers remaining elements into an array/object:
```javascript
function sum(...nums) { return nums.reduce((a, b) => a + b, 0); } // rest params
const [first, ...rest] = [1, 2, 3, 4]; // first = 1, rest = [2, 3, 4]
const { id, ...otherFields } = user; // pull id out, keep everything else grouped
```

**Same `...` syntax, opposite direction:** on the left side of an assignment (a pattern) it's rest — *gathering*. On the right side (a value) it's spread — *expanding*. This is the detail that trips people up when reading unfamiliar code quickly.

---

### 8. 🟢 What are truthy/falsy values, and how does type coercion work?

**Answer:**
JavaScript coerces values to `true`/`false` in boolean contexts (`if`, `&&`, `||`, `!!`). There are exactly **eight falsy values** — everything else is truthy:

```javascript
false, 0, -0, 0n, "", null, undefined, NaN
```

Everything else — including `"0"` (non-empty string), `[]` (empty array), `{}` (empty object), and `"false"` (string) — is **truthy**. This is a common trap: an empty array or object is truthy, even though it "feels" empty.

```javascript
if ([]) console.log("runs"); // runs — [] is truthy
if ("0") console.log("runs"); // runs — non-empty string is truthy
```

**Coercion rules worth knowing:**
- `+` with a string operand triggers string concatenation; all other arithmetic operators (`-`, `*`, `/`) coerce operands to numbers.
```javascript
1 + "1"; // '11' (string concat)
1 - "1"; // 0 (numeric coercion)
```
- `==` coercion follows the Abstract Equality algorithm: `null == undefined` is a special-cased `true`, but `null`/`undefined` are never coerced to compare against anything else (`null == 0` is `false`).
- `Number()`, `String()`, `Boolean()` perform explicit coercion; prefer these (or `===`) over relying on implicit coercion for anything beyond simple truthy checks.

---

### 9. 🟢 What do optional chaining (`?.`) and nullish coalescing (`??`) do?

**Answer:**
Both are ES2020 additions that make working with possibly-missing values safer and terser.

**Optional chaining (`?.`)** — short-circuits to `undefined` instead of throwing, if the value before it is `null`/`undefined`:
```javascript
const city = user?.address?.city; // undefined if user or address is null/undefined
                                    // — no "Cannot read property 'city' of undefined" crash

user?.greet?.(); // only calls greet() if user AND greet both exist
arr?.[0]; // safe access into a possibly-null array
```

**Nullish coalescing (`??`)** — provides a fallback only for `null`/`undefined`, unlike `||` which falls back on *any* falsy value:
```javascript
const count = data.count ?? 0; // uses 0 only if data.count is null/undefined
const count2 = data.count || 0; // uses 0 if data.count is null/undefined/0/''/NaN/false — often wrong!
```

**The critical distinction from `||`:** if `data.count` is legitimately `0` (a valid value), `||` incorrectly overrides it with the fallback, while `??` correctly leaves `0` alone since `0` isn't nullish. This is the single most common real-world bug `??` was introduced to fix — any falsy-but-valid value (`0`, `''`, `false`) silently getting clobbered by `||` defaults.

```javascript
// Common combo: optional chaining + nullish coalescing
const displayName = user?.profile?.name ?? "Anonymous";
```

---

### 10. 🟢 How do you reliably check a value's type in JavaScript?

**Answer:**
No single operator covers every case — you pick based on what you're checking:

```javascript
typeof "hi";        // 'string'
typeof 42;           // 'number'
typeof true;          // 'boolean'
typeof undefined;     // 'undefined'
typeof {};             // 'object'
typeof [];              // 'object'   ⚠️ arrays report as 'object'
typeof null;             // 'object'   ⚠️ historical JS bug
typeof function(){};      // 'function'

Array.isArray([]);        // true  — the reliable way to detect arrays
Array.isArray({});        // false

[] instanceof Array;       // true — works, but fails across iframes/realms
                             // (each realm has its own Array constructor)

Object.prototype.toString.call([]);      // '[object Array]'
Object.prototype.toString.call(null);     // '[object Null]'
Object.prototype.toString.call(new Date()); // '[object Date]' — the most robust option
```

**Rules of thumb:**
- Use `typeof` for primitives (`string`, `number`, `boolean`, `undefined`, `function`) — never trust it for `null` or arrays.
- Use `Array.isArray()` to check for arrays — not `typeof` or even `instanceof` (which breaks across iframe/worker boundaries because each has its own global `Array`).
- Use `Object.prototype.toString.call(x)` when you need a fully robust check across realms and built-in types (Date, RegExp, Map, Set, etc.) — this is what most utility libraries (Lodash's `_.isPlainObject`, etc.) actually use under the hood.
- To check for `null` specifically: `x === null` — direct comparison, don't rely on `typeof`.

---

---

### 11. 🟡 Explain the JavaScript Event Loop.

**Answer:**
JavaScript is single-threaded. The event loop coordinates execution:

1. **Call Stack** — Executes synchronous code, LIFO order.
2. **Web APIs** — Browser handles async operations (timers, fetch, events) off the main thread.
3. **Macrotask Queue (Task Queue)** — `setTimeout`, `setInterval`, I/O callbacks, UI rendering. Processed one at a time between renders.
4. **Microtask Queue** — Promise callbacks (`.then`/`.catch`/`.finally`), `queueMicrotask`, `MutationObserver`. **Drained completely** after each macrotask, before the next render.

**Execution order:** Synchronous code → Microtasks (all) → Render → Macrotask → Microtasks → Render → ...

```javascript
console.log("1");
setTimeout(() => console.log("4"), 0); // macrotask
Promise.resolve().then(() => console.log("3")); // microtask
console.log("2");
// Output: 1, 2, 3, 4
```

---

### 12. 🟡 What is prototypal inheritance?

**Answer:**
Every JavaScript object has a hidden `[[Prototype]]` link (accessible via `Object.getPrototypeOf()` or `__proto__`). When a property isn't found on an object, the engine walks up the prototype chain.

```javascript
const animal = {
  breathe() {
    return "breathing";
  },
};
const dog = Object.create(animal); // dog's [[Prototype]] is animal
dog.bark = function () {
  return "woof";
};

dog.bark(); // 'woof' (own property)
dog.breathe(); // 'breathing' (from prototype)
```

**`class` syntax** is syntactic sugar over prototypal inheritance — `extends` sets up the prototype chain. Unlike classical inheritance, prototypes are _live objects_, not blueprints.

---

### 13. 🟡 How do Promises and `async/await` work?

**Answer:**
A `Promise` represents a value that will be available in the future. It can be in one of three states: **pending**, **fulfilled**, **rejected**.

```javascript
// Promise chain
fetch("/api/user")
  .then((res) => res.json())
  .then((user) => console.log(user))
  .catch((err) => console.error(err));

// async/await (syntactic sugar over Promises)
async function getUser() {
  try {
    const res = await fetch("/api/user");
    const user = await res.json();
    console.log(user);
  } catch (err) {
    console.error(err);
  }
}
```

`async/await` compiles to Promise chains. `await` pauses execution of the `async` function and schedules the rest as a microtask when the Promise resolves.

---

### 14. 🟡 What is the difference between `call`, `apply`, and `bind`?

**Answer:**
All three set the `this` context of a function:

```javascript
function greet(greeting, punctuation) {
  return `${greeting}, ${this.name}${punctuation}`;
}
const user = { name: "Alice" };

greet.call(user, "Hello", "!"); // Invoke immediately, args as comma-separated
greet.apply(user, ["Hello", "!"]); // Invoke immediately, args as array
const boundGreet = greet.bind(user, "Hello"); // Returns new function, does NOT invoke
boundGreet("!"); // 'Hello, Alice!'
```

**Mnemonic:** `call` = comma-separated, `apply` = array, `bind` = don't invoke yet.

---

### 15. 🟡 What are WeakMap and WeakSet?

**Answer:**

- **`WeakMap`** — Keys must be objects (not primitives). Keys are _weakly held_ — if the key object has no other references, it can be garbage collected (the WeakMap entry is removed automatically).
- **`WeakSet`** — Same concept but for values. Only stores objects.

```javascript
const cache = new WeakMap();

function process(element) {
  if (cache.has(element)) return cache.get(element);
  const result = expensiveOperation(element);
  cache.set(element, result);
  return result;
}
// When 'element' is removed from the DOM, its cache entry is GC'd automatically
```

**Use cases:** Caching computed data per DOM elements, storing private data per class instances without memory leaks.

---

### 16. 🟡 Explain how the V8 Garbage Collector works and what causes memory leaks in SPAs.

**Answer:**
V8 uses a **generational garbage collector**:

- **Young Generation (Scavenger)** — New objects allocated here. Minor GC runs frequently, promotes survivors to Old Generation.
- **Old Generation (Mark-Sweep/Mark-Compact)** — Long-lived objects. Major GC is less frequent but more expensive.

**Common SPA memory leaks:**

1. **Unsubscribed Observables** — RxJS subscriptions hold references to components that were destroyed.
2. **Global event listeners** not removed on component destroy.
3. **Detached DOM nodes** — DOM removed but held in JS variables/closures.
4. **Closures** — Accidentally keeping large objects in scope via closure.
5. **Timers** — `setInterval` not cleared when component is destroyed.
6. **Angular-specific** — Not calling `takeUntilDestroyed()` or `takeUntil(this.destroy$)`.

---

### 17. 🟡 What are JavaScript Generators and Iterators?

**Answer:**
An **Iterator** is an object with a `next()` method that returns `{ value, done }`.

A **Generator** is a function that returns an iterator, using `function*` syntax and `yield`:

```javascript
function* range(start, end, step = 1) {
  for (let i = start; i < end; i += step) {
    yield i;
  }
}

for (const num of range(0, 10, 2)) {
  console.log(num); // 0, 2, 4, 6, 8
}
```

**Practical use cases:**

- Lazy evaluation of large/infinite sequences.
- Implementing custom iteration (data structures, pagination).
- Redux-Saga uses generators to manage async side effects declaratively.
- Cooperative multitasking / coroutines.

---

### 18. 🟡 What's the difference between `map`, `filter`, `reduce`, and `forEach`?

**Answer:**
All four iterate over arrays, but differ in what they return and whether they mutate:

| Method | Returns | Use case |
|---|---|---|
| `forEach` | `undefined` — no return value | Side effects only (logging, pushing to an external array, DOM updates) |
| `map` | A **new array**, same length, transformed values | 1-to-1 transformation of every element |
| `filter` | A **new array**, subset of original | Keep only elements matching a condition |
| `reduce` | Any single accumulated value (array, object, number, string...) | Aggregation — sums, grouping, flattening, building any custom shape |

```javascript
const nums = [1, 2, 3, 4, 5];

nums.forEach(n => console.log(n));       // logs each, returns undefined
const doubled = nums.map(n => n * 2);     // [2, 4, 6, 8, 10]
const evens = nums.filter(n => n % 2 === 0); // [2, 4]
const sum = nums.reduce((acc, n) => acc + n, 0); // 15
```

**Key trap — `forEach` can't be broken out of and doesn't chain:** unlike a `for` loop, there's no way to `break` a `forEach` early (short of throwing), and since it returns `undefined`, you can't chain `.map()`/`.filter()` after it. If you need early exit, use `some()`/`every()`/a plain `for...of` loop instead.

**`reduce` is the most general — `map` and `filter` can both be implemented with it:**
```javascript
const doubled2 = nums.reduce((acc, n) => [...acc, n * 2], []); // same as map
```
This is a common "prove you understand `reduce`" interview follow-up, but note the spread-in-a-loop pattern above is O(n²) and shown for illustration only — real `map` doesn't work that way internally.

**Mutation note:** none of `map`/`filter`/`reduce`/`forEach` mutate the original array — they all read it. Contrast with mutating array methods like `push`, `sort`, `splice`, `reverse`, which change the array in place and are a common source of unexpected bugs (especially `sort`, which mutates *and* returns the same array, easy to miss).

---

### 19. 🟡 What's the difference between shallow copy and deep copy?

**Answer:**
**Shallow copy** duplicates only the top level — nested objects/arrays inside are still shared by reference with the original.

```javascript
const original = { name: "Alice", address: { city: "NYC" } };
const shallow = { ...original }; // or Object.assign({}, original)

shallow.name = "Bob";                 // does NOT affect original.name
shallow.address.city = "LA";          // DOES affect original.address.city — same nested object!
```

Common shallow-copy tools: spread (`{...obj}`, `[...arr]`), `Object.assign()`, `Array.prototype.slice()`. All of them copy one level deep only.

**Deep copy** recursively duplicates every nested level — no shared references anywhere.

```javascript
// Modern, native, correct for most data (but not functions, and drops some special types)
const deep = structuredClone(original);
deep.address.city = "LA"; // original.address.city is unaffected

// Older workaround — has real pitfalls
const deepOld = JSON.parse(JSON.stringify(original));
```

**Why `JSON.parse(JSON.stringify())` is a trap, not a real solution:**
- Silently **drops** `undefined` values, functions, and `Symbol` keys.
- Converts `Date` objects into strings (loses the `Date` type entirely).
- Throws on circular references.
- Loses `Map`/`Set`/`RegExp`/`BigInt` entirely, or mangles them.

**`structuredClone()` (native, no library needed as of modern browsers/Node 17+)** handles `Date`, `Map`, `Set`, circular references, and typed arrays correctly — it's the current best-practice default for deep cloning. It still can't clone functions or DOM nodes (throws a `DataCloneError`), and doesn't preserve prototype chains/class instances (you get a plain object back).

**When you actually need deep copy vs shallow:** shallow copy is enough (and cheaper) whenever you're only changing top-level fields. Reach for deep copy only when you need to mutate a nested structure without any risk of affecting the original — e.g., undo/redo history snapshots, or isolating a Redux/NgRx state slice before mutation-heavy processing.

---

### 20. 🟡 What's the difference between `Promise.all`, `Promise.race`, `Promise.allSettled`, and `Promise.any`?

**Answer:**
All four take an array (iterable) of promises and return a single new promise, but differ in *when* they resolve and how they handle rejection:

| Method | Resolves when | Rejects when | Result shape |
|---|---|---|---|
| `Promise.all` | **All** promises fulfill | **Any** one rejects (fails fast — stops waiting for the rest) | Array of fulfilled values, in order |
| `Promise.allSettled` | **All** promises settle (fulfilled or rejected) — never rejects itself | Never | Array of `{status, value}` or `{status, reason}` objects |
| `Promise.race` | **First** promise to settle (fulfill or reject) | If the first to settle is a rejection | The single settled value/reason |
| `Promise.any` | **First** promise to fulfill | Only if **all** reject (`AggregateError`) | The single fulfilled value |

```javascript
const p1 = fetch("/api/user");
const p2 = fetch("/api/posts");
const p3 = fetch("/api/comments");

// Fails fast — if ANY request fails, you get nothing, immediately
const [user, posts, comments] = await Promise.all([p1, p2, p3]);

// Never fails — get back the outcome of every request, successful or not
const results = await Promise.allSettled([p1, p2, p3]);
results.forEach(r => r.status === "fulfilled" ? use(r.value) : logError(r.reason));

// First one to finish wins — useful for timeouts
const result = await Promise.race([
  fetch("/api/data"),
  new Promise((_, reject) => setTimeout(() => reject(new Error("Timeout")), 5000))
]);

// First SUCCESS wins, ignoring failures — useful for redundant fallback sources
const fastest = await Promise.any([fetchFromCDN1(), fetchFromCDN2(), fetchFromCDN3()]);
```

**Choosing the right one:**
- **`all`** — you need every result and can't proceed with partial data (e.g., loading required page data in parallel).
- **`allSettled`** — you want every result regardless of individual failures (e.g., batch-uploading files where some may fail independently).
- **`race`** — implementing a timeout, or taking whichever of several equivalent sources responds first.
- **`any`** — redundant/fallback sources where you just need *one* success and don't care which.

---

### 21. 🟡 What's the difference between ES Modules and CommonJS?

**Answer:**
Both are module systems for splitting code into files with explicit imports/exports, but they differ fundamentally in *when* and *how* dependencies resolve.

```javascript
// CommonJS (Node.js legacy default, .cjs or "type": "commonjs")
const { readFile } = require("fs");
module.exports = { getUser };
module.exports.getUser = function () { /* ... */ };

// ES Modules (modern standard, .mjs or "type": "module", browsers natively)
import { readFile } from "fs";
export function getUser() { /* ... */ }
export default getUser;
```

| | CommonJS | ES Modules |
|---|---|---|
| Loading | **Synchronous**, runtime — `require()` executes and returns immediately | **Asynchronous**-capable, resolved at parse time before execution |
| Analysis | Dynamic — imports can be conditional/computed (`require(condition ? 'a' : 'b')`) | **Static** — import/export statements must be top-level, enabling static analysis |
| Tree-shaking | Not possible — bundlers can't statically know what's used | **Possible** — this is exactly why ESM is required for tree-shaking (see the tree-shaking question above) |
| `this` at module top-level | `module.exports` object | `undefined` |
| Browser support | None natively — requires a bundler | Native, via `<script type="module">` |
| Circular dependencies | Returns a possibly-incomplete `exports` object | Live bindings — references update even if the import happened before the export was fully evaluated |

**Why this distinction matters in interviews:** it's the direct prerequisite for the tree-shaking question — bundlers can only eliminate dead code from ES Modules because the static `import`/`export` syntax can be fully analyzed without running the code, whereas CommonJS's `require()` is just a function call that could theoretically do anything at runtime.

**Interop gotcha:** Node.js supports both, but mixing them has sharp edges — a CommonJS module's `module.exports = X` becomes the *default* export when imported from ESM, not a named export, which trips people up when migrating a codebase incrementally.

---

### 22. 🟡 What's the difference between `Object.freeze`, `Object.seal`, and `Object.preventExtensions`?

**Answer:**
Three progressively looser levels of object mutability restriction:

| | Add new properties | Delete properties | Modify existing property values | Change property descriptors |
|---|---|---|---|---|
| `Object.preventExtensions()` | ❌ No | ✅ Yes | ✅ Yes | ✅ Yes |
| `Object.seal()` | ❌ No | ❌ No | ✅ Yes | ❌ No |
| `Object.freeze()` | ❌ No | ❌ No | ❌ No | ❌ No |

```javascript
const obj = { name: "Alice" };

Object.preventExtensions(obj);
obj.age = 30;      // silently fails (throws in strict mode)
obj.name = "Bob";  // works — existing properties still mutable
delete obj.name;   // works — deletion still allowed

const sealed = Object.seal({ name: "Alice" });
sealed.age = 30;      // fails — no new properties
delete sealed.name;   // fails — no deletion
sealed.name = "Bob";  // works — existing values still mutable

const frozen = Object.freeze({ name: "Alice" });
frozen.name = "Bob"; // fails silently (throws in strict mode) — fully locked
```

**The gotcha shared by all three: they're shallow.** `Object.freeze()` only locks the object's own top-level properties — a nested object inside a frozen object is still fully mutable:

```javascript
const frozen = Object.freeze({ address: { city: "NYC" } });
frozen.address.city = "LA"; // works! — nested object was never frozen
```

For true deep immutability you need to recursively freeze every nested object yourself (or use a library like Immer, which uses a different, more ergonomic approach — structural sharing via drafts — rather than recursive freezing).

**Checking state:** `Object.isFrozen()`, `Object.isSealed()`, `Object.isExtensible()` — each corresponds to one of the three operations above.

---

### 23. 🟡 What is event delegation, and how does event bubbling/capturing work?

**Answer:**
DOM events propagate through the tree in three phases: **capturing** (root → target), **target** (the element itself), and **bubbling** (target → root, the default phase most listeners use).

```javascript
parent.addEventListener("click", handler, { capture: true }); // fires during capture phase (top-down)
parent.addEventListener("click", handler);                    // fires during bubble phase (bottom-up), default
```

**Event delegation** exploits bubbling: instead of attaching a listener to every individual child element, attach **one** listener to a shared ancestor, and inspect `event.target` to determine which child was actually interacted with.

```javascript
// Without delegation — a listener per row, doesn't work for rows added later
document.querySelectorAll(".list-item").forEach(item => {
  item.addEventListener("click", handleClick);
});

// With delegation — one listener, works even for rows added dynamically after the fact
document.querySelector(".list").addEventListener("click", (e) => {
  const item = e.target.closest(".list-item");
  if (item) handleClick(item);
});
```

**Why this matters:**
- **Performance** — one listener instead of hundreds/thousands (e.g., a table with 10,000 rows) — far less memory and setup cost.
- **Dynamic content** — newly added children (via `innerHTML`, `appendChild`, framework re-renders) are automatically covered — no need to re-bind listeners after every DOM update.
- This is exactly how frameworks like React implement their synthetic event system under the hood — a single listener on the root, dispatching to the appropriate component based on `event.target`.

**`stopPropagation()` vs `stopImmediatePropagation()`:**
```javascript
el.addEventListener("click", (e) => {
  e.stopPropagation(); // stops bubbling further UP the tree, but sibling listeners
                         // on THIS SAME element still run
});
el.addEventListener("click", (e) => {
  e.stopImmediatePropagation(); // stops bubbling AND prevents any other listener
                                  // on this same element from running
});
```
`stopPropagation()` alone is the common one — it prevents ancestor handlers (e.g., the delegated listener) from firing, useful when a child needs to "consume" a click without triggering a parent's delegated behavior. `stopImmediatePropagation()` is rarer — needed only when multiple listeners are stacked on the exact same element and you need to cancel siblings too.

---

---

### 24. 🔴 Explain V8 engine internals: parsing, AST, Ignition, TurboFan.

**Answer:**

1. **Parsing** — Source code → tokens (Lexer) → Abstract Syntax Tree (AST).
2. **Ignition (Interpreter)** — AST → bytecode. Fast startup, lower memory. Collects type feedback.
3. **TurboFan (JIT Compiler)** — Hot functions (called frequently) are compiled to highly optimised machine code using the type feedback from Ignition.
4. **Deoptimisation** — If type feedback assumptions are violated (e.g., function receives a string after being optimised for numbers), TurboFan deoptimises back to bytecode.
5. **Hidden Classes (Shapes)** — V8 assigns a hidden class to every object. Objects with the same properties in the same order share a hidden class, enabling fast property access (no dictionary lookup).

**Implication:** Always initialise object properties in the same order. Avoid adding/deleting properties dynamically.

---

### 25. 🔴 What are Proxy and Reflect objects?

**Answer:**
**`Proxy`** wraps an object and intercepts fundamental operations (get, set, delete, function calls, etc.) via **traps**:

```javascript
const reactive = (target) =>
  new Proxy(target, {
    get(obj, key) {
      console.log(`Reading: ${String(key)}`);
      return Reflect.get(obj, key);
    },
    set(obj, key, value) {
      console.log(`Setting: ${String(key)} = ${value}`);
      return Reflect.set(obj, key, value);
    },
  });

const state = reactive({ count: 0 });
state.count++; // Logs: Reading: count, Setting: count = 1
```

**`Reflect`** provides the same methods as Proxy traps, ensuring correct `this` and `receiver` handling. Vue 3's reactivity system is built on Proxy. Angular Signals use a different approach (getter-based tracking), but Proxy could also implement similar fine-grained reactivity.

---

### 26. 🔴 Describe how tree-shaking works at the JS module level.

**Answer:**
Tree-shaking is **dead code elimination** based on static analysis of ES module imports/exports.

**Requirements:**

1. **ES Modules** (`import`/`export`) — not CommonJS (`require`). CJS is dynamic and can't be statically analysed.
2. **Side-effect-free code** — Bundler must know a module has no side effects. Declared via `"sideEffects": false` in `package.json`.

```javascript
// ✅ Tree-shakable: only getUser is bundled
import { getUser } from "./api"; // getUser, createUser, deleteUser exist

// ❌ NOT tree-shakable: entire library is bundled
import * as api from "./api";
```

**Angular's Ivy** makes components, pipes, and directives tree-shakable by emitting them as standalone ES classes rather than registering them in an NgModule factory.

---

### 27. 🔴 What is the Temporal Dead Zone (TDZ)?

**Answer:**
Variables declared with `let` and `const` are hoisted to the top of their block scope but are NOT initialised. The period between the start of the block and the variable's declaration is the **Temporal Dead Zone**. Accessing the variable in this zone throws a `ReferenceError`.

```javascript
console.log(x); // ReferenceError: Cannot access 'x' before initialization
let x = 5;

// var has NO TDZ:
console.log(y); // undefined (hoisted as undefined)
var y = 5;
```

**In classes:** `super()` must be called before accessing `this` in a derived class constructor — violating this is also a TDZ-like restriction.

---

### 28. 🔴 Implement debounce and throttle from scratch.

**Answer:**

```javascript
// DEBOUNCE: delays execution until after delay ms of inactivity
function debounce(fn, delay, leading = false) {
  let timer;
  return function (...args) {
    const callNow = leading && !timer;
    clearTimeout(timer);
    timer = setTimeout(() => {
      timer = null;
      if (!leading) fn.apply(this, args);
    }, delay);
    if (callNow) fn.apply(this, args);
  };
}

// THROTTLE: executes at most once every interval ms
function throttle(fn, interval) {
  let lastTime = 0;
  return function (...args) {
    const now = Date.now();
    if (now - lastTime >= interval) {
      lastTime = now;
      fn.apply(this, args);
    }
  };
}

// Usage in Angular
searchInput.valueChanges
  .pipe(debounceTime(300), distinctUntilChanged())
  .subscribe((val) => this.search(val));
```

- **Debounce:** Waits for a pause. Best for: search input, resize handler, save drafts.
- **Throttle:** Executes regularly. Best for: scroll events, game loops, mouse move.

**Note:** these are simplified reference implementations. Production libraries like Lodash support both `leading` *and* `trailing` edges simultaneously (fire once immediately, then again after the quiet period), plus a `maxWait` option for debounce. Know the trade-off, but don't feel obligated to reproduce every edge case unless asked.

---
---

These fill gaps in the core-language coverage above — fundamentals that come up constantly (`this` binding, destructuring, optional chaining), medium-depth topics that separate "used JS" from "understands JS" (Promise combinators, event delegation, shallow vs deep copy), and advanced implementation questions that mirror the existing debounce/throttle-style "build it yourself" pattern.

---

### 29. 🔴 Implement `Promise.all` from scratch.

**Answer:**
A polyfill needs to: run all promises concurrently (not sequentially), preserve result order regardless of resolution order, and reject immediately if any promise rejects.

```javascript
function promiseAll(promises) {
  return new Promise((resolve, reject) => {
    const results = [];
    let completed = 0;
    const total = promises.length;

    if (total === 0) return resolve([]); // edge case: empty input resolves immediately

    promises.forEach((p, index) => {
      Promise.resolve(p) // handles non-promise values passed in the array too
        .then((value) => {
          results[index] = value; // preserves order — NOT push(), since results can
                                    // arrive out of order but must stay index-aligned
          completed++;
          if (completed === total) resolve(results);
        })
        .catch(reject); // first rejection wins, rest are ignored (fail-fast, matches spec)
    });
  });
}

// Usage — behaves identically to the native version
promiseAll([
  Promise.resolve(1),
  new Promise((res) => setTimeout(() => res(2), 100)),
  3, // plain values are valid too — spec requires wrapping via Promise.resolve()
]).then(console.log); // [1, 2, 3] — in order, even though promise 2 resolves last
```

**The two details interviewers actually check for:**
1. **Order preservation via indexed assignment** (`results[index] = value`), not `results.push(value)` — since promises can settle out of order but the final array must match input order.
2. **Wrapping each item in `Promise.resolve()`** — `Promise.all` accepts a mix of promises and plain values, and plain values should just pass through as immediately-resolved.

**Common follow-up:** implement `Promise.allSettled` — same structure, but instead of `.catch(reject)`, catch each individual rejection and store `{status: 'rejected', reason}` in the results array at that index, never rejecting the outer promise.

---

### 30. 🔴 What is memoization, and how do you implement it?

**Answer:**
Memoization is a caching optimization: store the result of an expensive function call keyed by its arguments, and return the cached result on subsequent calls with the same arguments instead of recomputing.

```javascript
function memoize(fn) {
  const cache = new Map();
  return function (...args) {
    const key = JSON.stringify(args); // simple key — has real limitations, see below
    if (cache.has(key)) return cache.get(key);
    const result = fn.apply(this, args);
    cache.set(key, result);
    return result;
  };
}

const slowSquare = (n) => { /* imagine expensive work */ return n * n; };
const fastSquare = memoize(slowSquare);
fastSquare(5); // computes, caches
fastSquare(5); // returns cached result instantly
```

**Where this matters in frontend work:**
- Expensive derived calculations (filtering/sorting large lists) recomputed on every render.
- `React.useMemo`/`useCallback`, Angular's `computed()` signals, and Vue's `computed()` are all memoization applied to reactive frameworks specifically.
- Recursive algorithms with overlapping subproblems (classic: Fibonacci) — memoization turns exponential time complexity into linear.

**Real trade-offs interviewers want you to name:**
1. **`JSON.stringify` as a cache key is fragile** — it fails for functions, `undefined` values inside objects, non-serializable arguments (DOM nodes, class instances), and is slow for large objects. For primitive-only arguments, a simpler key (e.g., joining args with a delimiter) is faster and safer.
2. **Unbounded cache growth is a memory leak** — a naive memoize cache grows forever if called with ever-changing arguments (e.g., memoizing a function keyed by a unique ID per request). Production memoization needs an eviction strategy — LRU (least-recently-used) cache with a max size is the standard fix.
3. **Only pure functions are safe to memoize** — memoizing a function with side effects, or one whose output depends on external mutable state, produces stale/wrong cached results.

```javascript
// LRU-aware memoize sketch (bounded size)
function memoizeLRU(fn, maxSize = 100) {
  const cache = new Map();
  return function (...args) {
    const key = JSON.stringify(args);
    if (cache.has(key)) {
      const val = cache.get(key);
      cache.delete(key);
      cache.set(key, val); // re-insert to mark as most-recently-used
      return val;
    }
    const result = fn.apply(this, args);
    if (cache.size >= maxSize) cache.delete(cache.keys().next().value); // evict oldest
    cache.set(key, result);
    return result;
  };
}
```

---

### 31. 🔴 What are private class fields, and how do they differ from convention-based privacy?

**Answer:**
Private class fields (`#field`, standardized ES2022) provide **true, enforced** encapsulation — unlike the old `_field` naming convention, which is just a signal to other developers, not an actual restriction.

```javascript
class BankAccount {
  #balance = 0; // truly private — inaccessible outside the class, even via bracket notation

  constructor(initial) {
    this.#balance = initial;
  }

  deposit(amount) {
    this.#balance += amount;
    return this.#balance;
  }

  #validateAmount(amount) { // private methods too, same # syntax
    if (amount <= 0) throw new Error("Invalid amount");
  }
}

const account = new BankAccount(100);
account.deposit(50); // 150
account.#balance;     // SyntaxError — not even accessible for reading, unlike _balance convention
account["#balance"];  // undefined — bracket notation can't bypass it either
```

**Why this is a real improvement over `_balance` convention:**
```javascript
class OldStyle {
  constructor() { this._balance = 0; } // just a naming hint
}
const old = new OldStyle();
old._balance = 999999; // works! — nothing actually prevents this, it's purely a convention
```
The underscore convention relies entirely on developer discipline; `#` fields are enforced by the JS engine itself — attempting external access is a syntax/runtime error, not just a style violation.

**Static private fields and methods** use the same syntax with `static`:
```javascript
class Config {
  static #instance;
  static getInstance() {
    if (!Config.#instance) Config.#instance = new Config();
    return Config.#instance;
  }
}
```

**Checking private field existence safely** — the `in` operator works with private fields specifically for this (ES2022 addition), useful for duck-typing checks across class hierarchies without throwing:
```javascript
class Foo { #x = 1; static hasX(obj) { return #x in obj; } }
```

**Trade-off to mention:** private fields are not accessible via `Object.keys()`, `JSON.stringify()`, or reflection — which is the point for encapsulation, but means you can't dynamically iterate over them the way you can with regular (even underscore-prefixed) properties. Some serialization/debugging patterns that relied on introspecting "private" conventional fields need explicit getter methods instead.

---

### 32. 🔴 What is currying, and how do you implement a generic `curry()` function?

**Answer:**
**Currying** transforms a function that takes multiple arguments into a sequence of functions that each take a single argument (or a subset), returning a new function until all arguments are collected. It's related to but distinct from **partial application** (fixing *some* arguments upfront and returning a function for the rest, without necessarily going one-argument-at-a-time) — currying is the specific, fully one-at-a-time discipline; partial application is the more general concept.

```javascript
// Un-curried
function add(a, b, c) { return a + b + c; }
add(1, 2, 3); // 6

// Manually curried
const curriedAdd = (a) => (b) => (c) => a + b + c;
curriedAdd(1)(2)(3); // 6

// Practical use — building specialized functions from a general one
const addTax = (rate) => (amount) => amount * (1 + rate);
const addSalesTax = addTax(0.08); // specialized, reusable
addSalesTax(100); // 108
```

**Generic `curry()` implementation** — turns *any* function into a curried version, accepting arguments either one at a time or in groups, using `fn.length` (the function's declared arity) to know when enough arguments have been collected:

```javascript
function curry(fn) {
  return function curried(...args) {
    if (args.length >= fn.length) {
      return fn.apply(this, args); // enough args collected — actually invoke
    }
    return (...nextArgs) => curried.apply(this, [...args, ...nextArgs]); // gather more, return a new function
  };
}

function sum3(a, b, c) { return a + b + c; }
const curriedSum = curry(sum3);

curriedSum(1)(2)(3);   // 6 — one at a time
curriedSum(1, 2)(3);   // 6 — grouped
curriedSum(1, 2, 3);   // 6 — all at once, behaves like the original
```

**Why this comes up in interviews:** it tests closures (each returned function closes over the accumulated `args`), function arity (`fn.length`), and rest/spread together — a compact way to check several fundamentals at once. It's also a real pattern used in functional-programming-style codebases (Ramda, Redux middleware composition, RxJS operator chaining) for building specialized, reusable functions from general ones.

**Limitation worth naming:** `fn.length` doesn't count default or rest parameters, so `curry()` as written above breaks on functions like `function f(a, b = 1, ...rest) {}` — a genuinely production-grade curry implementation needs an explicit arity argument (`curry(fn, arity)`) to handle those cases correctly.
