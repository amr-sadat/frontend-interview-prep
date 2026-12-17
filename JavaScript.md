# 🚀 JavaScript Interview Preparation Guide
> 🟢 Easy | 🟡 Medium | 🔴 Advanced
> ⬜ Not Reviewed | ✅ Reviewed

Concept questions — from core language fundamentals to ES2026 features, runtime internals, and performance. Real-world advanced production coding problems (401 auth refresh queue, search autocomplete race conditions, SWR/LRU cache, bulk uploader, offline sync, virtual list, reactive store, WebSockets, …) live in [JavaScript-Coding-Problems.md](JavaScript-Coding-Problems.md).

---

## Table of Contents

### 🟢 Easy (12)

- [🟢 Q1 - What is the difference between `var`, `let`, and `const`?](#-q1-what-is-the-difference-between-var-let-and-const)
- [🟢 Q2 - What are hoisting, the Temporal Dead Zone (TDZ), and the scope chain?](#-q2-what-are-hoisting-the-temporal-dead-zone-tdz-and-the-scope-chain)
- [🟢 Q3 - What is the difference between `==`, `===`, and `Object.is()`?](#-q3-what-is-the-difference-between---and-objectis)
- [🟢 Q4 - What is the difference between `null` and `undefined`?](#-q4-what-is-the-difference-between-null-and-undefined)
- [🟢 Q5 - What are truthy/falsy values, and how does type coercion work?](#-q5-what-are-truthyfalsy-values-and-how-does-type-coercion-work)
- [🟢 Q6 - How do you reliably check a value's type in JavaScript?](#-q6-how-do-you-reliably-check-a-values-type-in-javascript)
- [🟢 Q7 - What are closures?](#-q7-what-are-closures)
- [🟢 Q8 - How do arrow functions differ from regular functions?](#-q8-how-do-arrow-functions-differ-from-regular-functions)
- [🟢 Q9 - How is `this` determined in JavaScript?](#-q9-how-is-this-determined-in-javascript)
- [🟢 Q10 - What are destructuring and the spread/rest operators?](#-q10-what-are-destructuring-and-the-spreadrest-operators)
- [🟢 Q11 - How do optional chaining, nullish coalescing, and logical assignment work?](#-q11-how-do-optional-chaining-nullish-coalescing-and-logical-assignment-work)
- [🟢 Q12 - When should you use `Map` and `Set` instead of plain objects and arrays?](#-q12-when-should-you-use-map-and-set-instead-of-plain-objects-and-arrays)

### 🟡 Medium (19)

- [🟡 Q13 - How does the JavaScript Event Loop work?](#-q13-how-does-the-javascript-event-loop-work)
- [🟡 Q14 - How do you solve classic Event Loop and Promise output puzzles?](#-q14-how-do-you-solve-classic-event-loop-and-promise-output-puzzles)
- [🟡 Q15 - How do Promises and `async/await` work?](#-q15-how-do-promises-and-asyncawait-work)
- [🟡 Q16 - How do `Promise.all`, `race`, `allSettled`, `any`, and `withResolvers` differ?](#-q16-how-do-promiseall-race-allsettled-any-and-withresolvers-differ)
- [🟡 Q17 - How does error handling work in synchronous and asynchronous JavaScript?](#-q17-how-does-error-handling-work-in-synchronous-and-asynchronous-javascript)
- [🟡 Q18 - How do you cancel async operations and prevent race conditions in UI fetching?](#-q18-how-do-you-cancel-async-operations-and-prevent-race-conditions-in-ui-fetching)
- [🟡 Q19 - What is prototypal inheritance?](#-q19-what-is-prototypal-inheritance)
- [🟡 Q20 - How do `prototype`, `__proto__`, and ES6 classes work under the hood?](#-q20-how-do-prototype-__proto__-and-es6-classes-work-under-the-hood)
- [🟡 Q21 - What is the difference between `call`, `apply`, and `bind`?](#-q21-what-is-the-difference-between-call-apply-and-bind)
- [🟡 Q22 - What are property descriptors, getters/setters, and `Symbol`?](#-q22-what-are-property-descriptors-getterssetters-and-symbol)
- [🟡 Q23 - What's the difference between `map`, `filter`, `reduce`, and `forEach`?](#-q23-whats-the-difference-between-map-filter-reduce-and-foreach)
- [🟡 Q24 - What are the modern immutable array methods and `groupBy` helpers?](#-q24-what-are-the-modern-immutable-array-methods-and-groupby-helpers)
- [🟡 Q25 - Why does `0.1 + 0.2 !== 0.3`, and how do `BigInt` and `Math.sumPrecise` help?](#-q25-why-does-01--02--03-and-how-do-bigint-and-mathsumprecise-help)
- [🟡 Q26 - What's the difference between shallow copy and deep copy?](#-q26-whats-the-difference-between-shallow-copy-and-deep-copy)
- [🟡 Q27 - What is event delegation, and how does event bubbling/capturing work?](#-q27-what-is-event-delegation-and-how-does-event-bubblingcapturing-work)
- [🟡 Q28 - What's the difference between ES Modules (ESM) and CommonJS (CJS)?](#-q28-whats-the-difference-between-es-modules-esm-and-commonjs-cjs)
- [🟡 Q29 - What are `WeakMap`, `WeakSet`, `WeakRef`, and `FinalizationRegistry`?](#-q29-what-are-weakmap-weakset-weakref-and-finalizationregistry)
- [🟡 Q30 - What are iterators, generators, and async iteration?](#-q30-what-are-iterators-generators-and-async-iteration)
- [🟡 Q31 - How do private class fields (`#field`) work?](#-q31-how-do-private-class-fields-field-work)

### 🔴 Advanced (9)

- [🔴 Q32 - How do dynamic `import()`, top-level `await`, and code splitting work?](#-q32-how-do-dynamic-import-top-level-await-and-code-splitting-work)
- [🔴 Q33 - What is the difference between debounce and throttle?](#-q33-what-is-the-difference-between-debounce-and-throttle)
- [🔴 Q34 - What is memoization, and what are its production trade-offs?](#-q34-what-is-memoization-and-what-are-its-production-trade-offs)
- [🔴 Q35 - How does garbage collection work, and how do you debug memory leaks?](#-q35-how-does-garbage-collection-work-and-how-do-you-debug-memory-leaks)
- [🔴 Q36 - How does the V8 engine execute and optimize JavaScript?](#-q36-how-does-the-v8-engine-execute-and-optimize-javascript)
- [🔴 Q37 - What are `Proxy` and `Reflect` objects?](#-q37-what-are-proxy-and-reflect-objects)
- [🔴 Q38 - How does tree-shaking work at the JS module level, and what breaks it?](#-q38-how-does-tree-shaking-work-at-the-js-module-level-and-what-breaks-it)
- [🔴 Q39 - How do you keep the JavaScript main thread responsive?](#-q39-how-do-you-keep-the-javascript-main-thread-responsive)
- [🔴 Q40 - What is the `Temporal` API, and what problems with legacy `Date` does it solve?](#-q40-what-is-the-temporal-api-and-what-problems-with-legacy-date-does-it-solve)

---

## Interview Questions

### 🟢 Q1. What is the difference between `var`, `let`, and `const`?

> **Status:** ⬜ Not Reviewed

**Answer:**
`var` is the old function-scoped way to declare variables, while `let` and `const` are block-scoped — with `const` stopping you from reassigning the variable to a new value.

| | `var` | `let` | `const` |
| --- | --- | --- | --- |
| Scope | Function (or global) | Block | Block |
| Hoisted | Yes — starts as `undefined` | Yes — uninitialised (TDZ) | Yes — uninitialised (TDZ) |
| Re-declare in same scope | Yes | No (`SyntaxError`) | No (`SyntaxError`) |
| Re-assign | Yes | Yes | No (`TypeError`) |
| Creates `window` property at top level (classic scripts) | Yes | No | No |
| Fresh binding per loop iteration | No | Yes | Yes (`for...of` / `for...in`) |

- **`const` doesn't make values immutable:** it only locks the variable binding, not the object or array inside it. You can still mutate properties on a `const` object — use `Object.freeze()` if you need (shallow) immutability.

```javascript
const user = { name: "Alice" };
user.name = "Bob"; // ✅ allowed — mutating the object
user = {};          // ❌ TypeError: Assignment to constant variable
```

- **Best practice:** default to `const`, switch to `let` only when you need to reassign, and avoid `var`. The per-iteration binding difference is what causes the classic loop + `setTimeout` puzzle (see Q7 and Q14). Hoisting and the TDZ are covered in Q2.

---

### 🟢 Q2. What are hoisting, the Temporal Dead Zone (TDZ), and the scope chain?

> **Status:** ⬜ Not Reviewed

**Answer:**
Before JavaScript runs a block or function, it scans ahead and sets up all of its variables in memory (**hoisting**), locks `let`/`const`/`class` variables until their line runs (the **TDZ**), and looks up variables by walking outward from where a function was written (the **scope chain**).

#### 1. Hoisting
Declarations aren't physically moved to the top of the file; JavaScript just registers their names in memory before running the scope:

| Declaration | Hoisted? | Value before the declaration line |
|---|---|---|
| `function foo() {}` | Yes — fully | The whole function (you can call it early) |
| `var x` | Yes | `undefined` |
| `let` / `const` / `class` | Yes | **Uninitialised** — touching it throws `ReferenceError` (TDZ) |
| `var f = function () {}` / arrow | Only the `var` | `undefined` → calling it throws `TypeError: f is not a function` |

```javascript
console.log(typeof foo); // 'function' — function declarations are hoisted with their body
console.log(typeof bar); // 'undefined' — only the var is hoisted, not the assignment
console.log(baz);        // ReferenceError: Cannot access 'baz' before initialization (TDZ)

function foo() {}
var bar = function () {};
let baz = 1;
```

#### 2. Temporal Dead Zone (TDZ)
- The **TDZ** runs from the start of a block until a `let`, `const`, or `class` declaration executes. During that gap, the binding already **shadows** outer variables of the same name, but any access (even `typeof`) throws `ReferenceError`.
- In derived classes, `this` is likewise in a TDZ until `super()` runs.

```text
{  <── block starts (x exists, uninitialised)
   ├─────────────── TDZ (ReferenceError) ───────────────┤
   let x = 1;  <── initialized here
   ├──────────────────── usable ────────────────────────┤
}
```

```javascript
let x = "outer";
{
  typeof undeclaredVar; // 'undefined' — safe for undeclared names
  console.log(x);       // ReferenceError — inner `x` shadows outer & is in TDZ
  typeof x;             // ReferenceError — `typeof` is NOT safe inside TDZ
  let x = "inner";
}
```

#### 3. Scope chain (lexical scope)
- Every function remembers the scope where it was **written**, not where it's called from later.
- When you read a variable, JavaScript checks the current scope first, then the outer scope, and keeps walking up to the global scope.
- Reading a variable that was never declared throws `ReferenceError` in both strict and sloppy modes. Sloppy mode only creates an accidental global **when you assign to it** (`x = 1`), not when you read it.
- This lexical lookup chain is what makes closures work (Q7).

---

### 🟢 Q3. What is the difference between `==`, `===`, and `Object.is()`?

> **Status:** ⬜ Not Reviewed

**Answer:**
`===` checks value and type without converting anything, `==` tries to convert both sides to a matching type first, and `Object.is()` is like `===` except it handles `NaN` and `-0` more accurately.

- **`===` (strict equality):** compares both value and type with zero type coercion.
- **`==` (loose equality):** converts operands to a common type first using the `IsLooselyEqual` rules.
- **`Object.is()` (SameValue):** behaves like `===`, except `NaN` equals `NaN` and `+0` is different from `-0`.

```javascript
0 == "0";           // true  (string coerced to number)
0 === "0";          // false (different types)
null == undefined;  // true  (special case)
null == 0;          // false (null only loosely equals undefined)
NaN === NaN;        // false (NaN is never equal to itself)
Object.is(NaN, NaN); // true
0 === -0;            // true
Object.is(0, -0);    // false
```

- **Everyday rule:** always use `===`. The one widely accepted exception is `x == null`, which cleanly checks for both `null` **and** `undefined` at once.
- **SameValueZero:** `Map`, `Set`, and `Array.prototype.includes()` use **SameValueZero** — just like `Object.is()`, except `+0` and `-0` count as equal. That's why `[NaN].includes(NaN)` is `true`, while `[NaN].indexOf(NaN)` returns `-1`.

---

### 🟢 Q4. What is the difference between `null` and `undefined`?

> **Status:** ⬜ Not Reviewed

**Answer:**
`undefined` means JavaScript hasn't been given a value yet, while `null` means a developer intentionally set a value to "empty".

- **`undefined`:** the language's default for a declared-but-unassigned variable, a missing function argument, a function with no `return`, or a property that doesn't exist.
- **`null`:** an explicit "no value" that you assign on purpose.

```javascript
typeof undefined; // 'undefined'
typeof null;      // 'object' (historical bug, kept for web compatibility)

let x;            // undefined
let y = null;     // null (intentional empty)

null == undefined;  // true
null === undefined; // false

JSON.stringify({ a: undefined, b: null }); // '{"b":null}' — undefined keys are dropped
Number(undefined); // NaN
Number(null);      // 0
```

**Practical differences:**
- **Default values:** default function parameters and destructuring defaults only kick in for `undefined`, not `null`. Calling `f(null)` on `function f(a = 1) {}` keeps `null`.
- **Missing vs present-but-undefined:** `{ a: undefined }` still has the key `"a"` (`"a" in obj` is `true`), while `{}` doesn't. Use `Object.hasOwn(obj, "a")` or `in` when that distinction matters.
- **APIs and forms:** `null` usually means "explicitly cleared" while `undefined` means "not provided or not loaded yet" — handy for `PATCH` requests and Angular form resets.

---

### 🟢 Q5. What are truthy/falsy values, and how does type coercion work?

> **Status:** ⬜ Not Reviewed

**Answer:**
Whenever JavaScript needs a boolean, string, or number, it automatically converts values behind the scenes — which is called type coercion, and it relies on a small list of eight falsy values.

#### 1. Truthy vs falsy
In boolean checks (`if`, `&&`, `||`, `!`, ternary), only **eight values** are falsy; everything else is truthy:

```javascript
false, 0, -0, 0n, "", null, undefined, NaN
```

- Everything else — including `"0"`, `"false"`, `[]`, and `{}` — is **truthy** *(the sole legacy browser quirk is `document.all`, which is falsy with `typeof === "undefined"` for old IE compatibility)*.
- **Common trap:** an empty array or object is truthy even though it feels empty, so check `arr.length` or `Object.keys(obj).length` instead.

#### 2. Key coercion rules
- **`+` vs other math operators:** `+` joins strings if **either** side turns into a string; `-`, `*`, `/`, and `%` always convert both sides to numbers.
```javascript
1 + "1";   // '11'
1 - "1";   // 0
"5" * "2"; // 10
true + 1;  // 2
```
- **Objects to primitives (`ToPrimitive`):** when an object is used where a primitive is expected, JavaScript calls `obj[Symbol.toPrimitive](hint)` if defined. Otherwise it tries `valueOf()` then `toString()` (or `toString()` first for a `"string"` hint, like inside template literals).
```javascript
[] + [];   // ''               — both become ''
[] + {};   // '[object Object]'
[1, 2] + 1; // '1,21'
const price = { [Symbol.toPrimitive]: (hint) => (hint === "number" ? 42 : "$42") };
+price;     // 42
`${price}`; // '$42'
```
- **`==` with objects:** objects are converted to primitives first. That causes the famous `[] == ![]` → `true` quirk: `![]` becomes `false` → `0`, and `[]` becomes `""` → `0`, so `0 == 0`.
- **`null` in comparisons:** `null` and `undefined` only loosely equal each other (`null == 0` is `false`), yet relational operators turn `null` into `0` (`null >= 0` is `true`). That inconsistency is why `===` is always safer.
- **Explicit conversion:** use `Number()`, `String()`, or `Boolean()` / `!!`. Note that `parseInt("08px")` reads the leading digits (`8`), while `Number("08px")` returns `NaN`.

---

### 🟢 Q6. How do you reliably check a value's type in JavaScript?

> **Status:** ⬜ Not Reviewed

**Answer:**
No single JavaScript operator handles every type cleanly, so you combine `typeof` for primitives, dedicated helpers like `Array.isArray()` and `Error.isError()` for built-ins, and `Object.prototype.toString.call()` as a fallback.

```javascript
typeof "hi";          // 'string'
typeof 42;            // 'number'
typeof 42n;           // 'bigint'
typeof Symbol();      // 'symbol'
typeof undefined;     // 'undefined'
typeof function(){};  // 'function'
typeof {};            // 'object'
typeof [];            // 'object'   ⚠️ arrays report as 'object'
typeof null;          // 'object'   ⚠️ historical bug

Array.isArray([]);    // true — the reliable way to detect arrays (works across realms)

[] instanceof Array;  // true — but fails across iframes/realms
                      // (each realm has its own Array constructor)

Object.prototype.toString.call(null);       // '[object Null]'
Object.prototype.toString.call(new Date()); // '[object Date]'
Object.prototype.toString.call(new Map());  // '[object Map]'

Error.isError(err);   // ES2026 — reliable, cross-realm check for real Error objects
Number.isNaN(x);      // true only for NaN (global isNaN() coerces: isNaN("abc") === true)
Number.isInteger(5.0); // true
```

**Rules of thumb:**
- **Primitives & functions:** use `typeof`, but never rely on it for `null` or arrays.
- **`null` checks:** use `x === null`, or `x == null` to match `null` and `undefined` together.
- **Arrays & errors:** use `Array.isArray()` and `Error.isError()`. Both work across iframes/realms where `instanceof` fails.
- **Built-in objects (`Date`, `RegExp`, `Map`, `Set`):** `Object.prototype.toString.call(x)` is the dependable fallback utility libraries use (and classes can customise its tag with `Symbol.toStringTag`).
- **Plain objects (cross-realm safe):** `const isPlainObject = (x) => { if (x === null || typeof x !== "object") return false; const proto = Object.getPrototypeOf(x); return proto === null || Object.getPrototypeOf(proto) === null; };`

---

### 🟢 Q7. What are closures?

> **Status:** ⬜ Not Reviewed

**Answer:**
A closure is a function that remembers and can still use the variables from the outer scope where it was created, even after that outer function has already finished running.

```javascript
function makeCounter() {
  let count = 0; // captured by the returned functions
  return {
    increment: () => ++count,
    decrement: () => --count,
    value: () => count,
  };
}

const counter = makeCounter();
counter.increment(); // 1
counter.increment(); // 2
counter.value();     // 2 — `count` is private: not reachable from outside
```

- **Live bindings, not snapshots:** closures hold a reference to the actual variable, not a frozen copy of its value. If that variable changes later, the closure sees the updated value.
- **The classic interview puzzle — closures in loops:**

```javascript
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i)); // 3, 3, 3 — one shared function-scoped `i`
}

for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i)); // 0, 1, 2 — `let` creates a fresh binding per iteration
}

// Pre-ES6 fix: an IIFE creates a new scope per iteration
for (var i = 0; i < 3; i++) {
  ((j) => setTimeout(() => console.log(j)))(i); // 0, 1, 2
}
```

- **Where you use them:** private state and the module pattern, factory functions, memoization caches (Q34), partial application and currying, stateful event handlers/callbacks, and debounce/throttle timers (Q33).
- **Watch out for memory leaks:** anything a closure captures stays in memory as long as that closure is reachable. A long-lived event listener closing over a large object or DOM node is a classic leak (Q35).

---

### 🟢 Q8. How do arrow functions differ from regular functions?

> **Status:** ⬜ Not Reviewed

**Answer:**
Arrow functions are shorter to write and permanently inherit `this` from the surrounding scope instead of getting their own `this` when called.

| | Regular function | Arrow function |
|---|---|---|
| `this` | Set at call time (Q9) | **Lexical** — inherited from the enclosing scope, can't be changed by `call`/`apply`/`bind` |
| `arguments` | Yes | No (use rest params `...args`) |
| Usable with `new` | Yes | No — `TypeError` |
| `prototype` property | Yes | No |
| `super`, `new.target` | Own | Inherited lexically |
| Can be a generator | Yes (`function*`) | No |
| Implicit return | No | Yes, for an expression body (`() => value`; wrap object literals: `() => ({ a: 1 })`) |

```javascript
class Timer {
  seconds = 0;
  start() {
    // ✅ Arrow: `this` is the Timer instance (inherited from start())
    setInterval(() => this.seconds++, 1000);

    // ❌ Regular function: browsers call timer callbacks with `this` = window
    //    (even in strict mode / inside classes) → window.seconds becomes NaN
    setInterval(function () { this.seconds++; }, 1000);
  }
}
```

- **When NOT to use arrow functions:** avoid them for object methods that need `this` (`const obj = { n: 1, get: () => this.n }` won't see `obj`), prototype methods, constructors, or DOM event handlers where you want `this === event.currentTarget`.

---

### 🟢 Q9. How is `this` determined in JavaScript?

> **Status:** ⬜ Not Reviewed

**Answer:**
For regular functions, `this` is decided by **how the function is called**, not where it's written — following four clear rules in priority order.

#### 1. The four binding rules (highest to lowest precedence)
`new` > explicit (`bind`/`call`/`apply`) > implicit (method call) > default.

```text
Arrow function? ─Yes─▶ Lexical `this` (enclosing scope)
      │ No
      ▼
1. `new Fn()`?           ─Yes─▶ Newly created object
2. `call`/`apply`/`bind` ─Yes─▶ Explicitly passed `this`
3. `obj.fn()`?           ─Yes─▶ Object left of dot (`obj`)
4. Plain `fn()`          ─Yes─▶ `undefined` (strict) / `globalThis`
```

```javascript
// 1. `new` binding — constructor call: `this` is the newly created object
function Person(name) { this.name = name; }
const p = new Person("Carol");

// 2. Explicit binding — call / apply / bind force `this`
function show() { console.log(this?.name); }
show.call({ name: "Bob" }); // 'Bob'
const bound = show.bind({ name: "Dan" }); // hard-bound: later call()/implicit calls can't override it
                                          // (only `new` can)

// 3. Implicit binding — called as a method: `this` is the object left of the dot
const obj = { name: "Alice", show };
obj.show(); // 'Alice'

// 4. Default binding — plain call: undefined in strict mode, globalThis in sloppy mode
show(); // strict: this === undefined
```

#### 2. The classic gotcha: losing `this` when detaching a method
```javascript
"use strict";
const obj = { name: "Alice", show() { console.log(this.name); } };
const detached = obj.show;
detached(); // TypeError: Cannot read properties of undefined (strict mode)
            // in sloppy mode `this` is window → logs window.name (usually "")
```
- A similar bug happens when you pass a method straight as a callback (`btn.addEventListener("click", obj.show)` or `setTimeout(obj.show)`): instead of `obj`, `this` gets bound to the **wrong object** (`btn` / `event.currentTarget` for DOM listeners, or `window` for browser timers) rather than `undefined`.
- **Fixes:** bind it (`obj.show.bind(obj)`), wrap it in an arrow (`() => obj.show()`), or define the method as an arrow class field.

#### 3. Special cases to remember
- **Arrow functions:** ignore all four rules and inherit `this` from the outer scope (Q8).
- **DOM event handlers:** regular function listeners get `this === event.currentTarget`.
- **Timer callbacks:** browsers call `setTimeout`/`setInterval` regular callbacks with `this === window`.
- **ES modules and classes:** always run in strict mode, so default binding gives `undefined` (and top-level `this` in a module is `undefined`).

---

### 🟢 Q10. What are destructuring and the spread/rest operators?

> **Status:** ⬜ Not Reviewed

**Answer:**
Destructuring pulls values out of arrays or objects into variables in one line, while `...` either **spreads** items out or **gathers** leftover items depending on where you write it.

#### 1. Destructuring
Unpacks values from arrays or objects directly into variables:
```javascript
const [first, , third = 0] = [10, 20];        // skip items; default applies only for undefined
const { name, age = 18 } = { name: "Alice" }; // age falls back to 18
const { name: userName } = { name: "Alice" }; // rename → userName
const { address: { city } = {} } = user;      // nested default — triggers ONLY on undefined (null still throws!)
[a, b] = [b, a];                              // swap without a temp variable

function greet({ name, age } = {}) { return `${name}, ${age}`; } // greet(null) still throws TypeError!
```

#### 2. Spread (`...`)
Expands an iterable or object into individual elements or properties:
```javascript
const copy = [...arr, 4];                     // shallow copy + append
const merged = { ...defaults, ...overrides }; // later keys win
Math.max(...nums);                            // array → arguments
[..."héllo"];                                 // strings are iterable → characters (code points)
```

#### 3. Rest (`...`)
Does the reverse — collects the remaining items into an array or object:
```javascript
function sum(...nums) { return nums.reduce((a, b) => a + b, 0); }
const [head, ...tail] = [1, 2, 3, 4];  // head = 1, tail = [2, 3, 4]
const { id, ...otherFields } = user;   // omit `id` immutably
```

- **Easy rule:** on the receiving side (destructuring patterns or function parameters), `...` is **rest** (gathers). In a value position, `...` is **spread** (expands).
- **Gotchas:** destructuring defaults only trigger on `undefined`, **not** `null` (`user.address = null` or `greet(null)` still throws `TypeError`). Object spread is **shallow** (Q26) and only copies own enumerable properties — getters run and their returned values are copied, and the prototype is dropped. Array spread requires an **iterable**: `[...{}]` throws, while `{ ...[1, 2] }` works and produces `{0: 1, 1: 2}`.

---

### 🟢 Q11. How do optional chaining, nullish coalescing, and logical assignment work?

> **Status:** ⬜ Not Reviewed

**Answer:**
These operators cut out repetitive `if` checks: `?.` safely stops when a value is missing, `??` provides a fallback only for `null`/`undefined`, and logical assignments (`??=`, `||=`, `&&=`) only assign when needed.

#### 1. Optional chaining (`?.`, ES2020)
Stops and returns `undefined` instead of throwing when the left side is `null` or `undefined`:
```javascript
const city = user?.address?.city; // undefined instead of "Cannot read properties of undefined"
user?.greet?.();                  // call only if user and greet exist
arr?.[0];                         // safe index access
```

#### 2. Nullish coalescing (`??`, ES2020)
Falls back **only** for `null` or `undefined`, unlike `||` which treats `0`, `""`, and `false` as missing:
```javascript
const count = data.count ?? 10;  // keeps 0
const count2 = data.count || 10; // replaces a legitimate 0 with 10 — a classic bug
```

#### 3. Logical assignment operators (ES2021)
Combine a check and an assignment, and **short-circuit** — so the right side isn't evaluated (and setters aren't triggered) unless the assignment actually runs:
```javascript
options.timeout ??= 5000; // assign only if null/undefined
user.name ||= "Anonymous"; // assign if falsy
cache.enabled &&= isOnline(); // assign only if currently truthy
(groups[key] ??= []).push(item); // "initialize on first use" idiom
```

**Gotchas:**
- **Don't spam `?.`:** sprinkling it everywhere hides real bugs — only use it when a value can legitimately be missing.
- **Wrap mixed operators in parentheses:** mixing `??` with `||` or `&&` without parentheses (`a || b ?? c`) is a `SyntaxError`.
- **Not on the left of `=`:** `user?.name = "x"` is a `SyntaxError`.

```javascript
const displayName = user?.profile?.name ?? "Anonymous"; // the common combo
```

---

### 🟢 Q12. When should you use `Map` and `Set` instead of plain objects and arrays?

> **Status:** ⬜ Not Reviewed

**Answer:**
Use plain objects for fixed-shape data and JSON, `Map` for dynamic key-value lookups (especially with non-string keys or frequent adds/deletes), and `Set` when you need unique values and fast membership checks.

| | Plain `Object` | `Map` |
|---|---|---|
| Key types | Strings and Symbols (others are converted to strings: `obj[1]` → `"1"`, objects → `"[object Object]"`) | **Any** value (objects, functions, `NaN`) |
| Order | Integer-like keys first (ascending), then insertion order | Pure insertion order |
| Size | `Object.keys(obj).length` (O(n)) | `map.size` (O(1)) |
| Iteration | `Object.entries()` / `for...in` (includes inherited enumerable keys) | Directly iterable (`for...of`, `.forEach`) |
| Prototype collisions | Inherited keys like `"constructor"` / `"__proto__"` can clash (use `Object.create(null)`) | None |
| Frequent add/delete | Can push objects into slow "dictionary mode" | Optimised for it |
| JSON | Native | Needs conversion: `Object.fromEntries(map)` (string/primitive keys only; object keys coerce to `"[object Object]"`) or `[...map]` → `new Map(entries)` for arbitrary keys |

```javascript
const visits = new Map();
const el = document.querySelector("#btn");
visits.set(el, 1);           // DOM node as a key — impossible with plain objects
visits.get(el);              // 1

const tags = new Set(["js", "css", "js"]); // { 'js', 'css' } — unique values
tags.has("js");              // O(1) vs array.includes() O(n)
const unique = [...new Set(arr)]; // dedupe idiom

// ES2025 set algebra
new Set([1, 2, 3]).intersection(new Set([2, 3, 4])); // Set {2, 3}
```

**Rules of thumb:**
- **Plain object:** fixed-shape records, config objects, and anything going through `JSON.stringify`.
- **`Map`:** dynamic collections, non-string keys, or heavy inserts/deletes (caches, lookup tables by ID).
- **`Set`:** deduplication and O(1) `.has()` membership checks.
- **`WeakMap` / `WeakSet`:** attaching metadata to objects whose lifetime you don't control, like DOM nodes (Q29).

---

### 🟡 Q13. How does the JavaScript Event Loop work?

> **Status:** ⬜ Not Reviewed

**Answer:**
JavaScript runs your code on a single main thread, while the browser or Node.js handles slow work (timers, network, clicks) in the background and uses the **Event Loop** to decide which callback runs next.

#### 1. The main pieces
1. **Call Stack:** runs synchronous code one frame at a time (LIFO — last in, first out).
2. **Host / Web APIs:** timers (`setTimeout`), network requests (`fetch`), DOM events, and `AbortSignal` run outside the JS engine and drop their callbacks into a queue when finished.
3. **Task Queue (Macrotask Queue):** holds `setTimeout`, `setInterval`, DOM events, `MessageChannel`, and I/O callbacks. The loop pulls **one** task per turn.
4. **Microtask Queue:** holds Promise callbacks (`.then`/`.catch`/`.finally`, `await` continuations), `queueMicrotask()`, and `MutationObserver`. It's **drained completely** after the call stack empties (and after every task), including any *new* microtasks added while draining.
5. **Rendering step (not a macrotask):** when the browser is ready to paint a frame (roughly every ~16.6ms on a 60Hz screen, or when the page is dirty), it runs `requestAnimationFrame` callbacks and then **Style → Layout → Paint → Composite**. It does *not* repaint after every single task.

#### 2. Cycle order
`Run 1 Task (sync call stack)` → `Drain ALL Microtasks` → `(If frame due) rAF → Style/Layout/Paint` → `Next Task`

```text
┌────────────┐  async ops   ┌───────────┐
│ Call Stack │ ───────────▶ │ Web APIs  │ (timers, fetch, DOM)
└─────▲──────┘              └─────┬─────┘
      │                           │ enqueue callbacks
      │    ┌──────────────────────┴───────────────────────┐
      │    ▼                                              ▼
      │ ┌─────────────────────────┐    ┌──────────────────────────┐
      │ │ Microtask Queue         │    │ Macrotask Queue          │
      │ │ (Promises, await)       │    │ (setTimeout, DOM events) │
      │ │ ──▶ drain ALL first     │    │ ──▶ pick 1 per turn      │
      │ └───────────┬─────────────┘    └─────────────┬────────────┘
      └─────────────┴───────────▶ Render (rAF → Paint, if frame due)
```

```javascript
console.log("1: sync");

setTimeout(() => console.log("5: macrotask"), 0);

requestAnimationFrame(() => console.log("4: rAF (before next paint)"));

Promise.resolve().then(() => console.log("3: microtask"));

console.log("2: sync");
// Typical output: 1, 2, 3, then 4 and 5 (4 vs 5 order depends on frame timing)
```

- **Senior gotcha — microtask starvation:** because the microtask queue must empty *completely* before the browser can paint or respond to clicks, a recursive `queueMicrotask` or resolved-Promise loop freezes the UI solid. Recursive `setTimeout` avoids this because it yields back to the event loop between turns.

---

### 🟡 Q14. How do you solve classic Event Loop and Promise output puzzles?

> **Status:** ⬜ Not Reviewed

**Answer:**
To trace these puzzles reliably, run all synchronous code first (including `new Promise` executors and `async` functions up to their first `await`), then drain every microtask in FIFO order, and only then run macrotasks like `setTimeout`.

#### Puzzle 1: `async/await` + Promises + `setTimeout`
```javascript
console.log("A");                        // 1. sync

setTimeout(() => console.log("B"), 0);   // 7. macrotask #1

async function fn() {
  console.log("C");                      // 2. sync (runs up to first await)
  await Promise.resolve();               //    queues continuation as microtask #1
  console.log("D");                      // 5. microtask #1
}

fn();

new Promise((resolve) => {
  console.log("E");                      // 3. sync (executor runs immediately)
  resolve();                             //    queues .then as microtask #2
}).then(() => console.log("F"));         // 6. microtask #2

console.log("G");                        // 4. sync
// Output: A, C, E, G, D, F, B
```

#### Puzzle 2: Promise `.then` / `.catch` / `.finally` chaining (`return` vs `throw`)
```javascript
Promise.resolve(1)
  .then((x) => {
    console.log(x);                      // 1. logs 1
    throw new Error("boom");             //    rejects chain
  })
  .then((x) => console.log("skipped:", x)) // skipped while rejected
  .catch((err) => {
    console.log("caught:", err.message); // 2. logs "caught: boom"
    return 2;                            //    recovers chain with value 2 (must re-throw to stay rejected)
  })
  .finally(() => {
    console.log("finally");              // 3. logs "finally"
    return 99;                           //    normal return ignored; only throw/rejected promise overrides
  })
  .then((x) => console.log("after:", x)); // 4. logs "after: 2"
// Output: 1, caught: boom, finally, after: 2
```

---

### 🟡 Q15. How do Promises and `async/await` work?

> **Status:** ⬜ Not Reviewed

**Answer:**
A `Promise` is a placeholder for a future result that settles once (either fulfilled or rejected), and `async/await` is cleaner syntax on top of Promises that lets you write async code like synchronous code.

- **One-way state machine:** a `Promise` starts **pending** and moves **at most once** to **fulfilled** (with a value) or **rejected** (with a reason). Once settled, its result never changes.

```text
                     resolve(value)   ┌───────────────────┐
                   ┌─────────────────▶│ Fulfilled (value) │ (settled)
┌───────────┐      │                  └───────────────────┘
│  Pending  │──────┤  (one-way, immutable once settled)
└───────────┘      │                  ┌───────────────────┐
                   └─────────────────▶│ Rejected (reason) │ (settled)
                     reject(reason)   └───────────────────┘
```

```javascript
// Promise chain
fetch("/api/user")
  .then((res) => {
    if (!res.ok) throw new Error(`HTTP ${res.status}`); // fetch only rejects on network error!
    return res.json();
  })
  .then((user) => console.log(user))
  .catch((err) => console.error(err))
  .finally(() => setLoading(false));

// async/await — syntactic sugar over Promises
async function getUser() {
  try {
    const res = await fetch("/api/user");
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    return await res.json();
  } catch (err) {
    console.error(err);
  } finally {
    setLoading(false);
  }
}
```

**Key details interviewers probe:**
- **`async` always returns a Promise:** returning a plain value wraps it in `Promise.resolve(value)`; throwing wraps it in `Promise.reject(err)`.
- **`await` only pauses the current `async` function:** it doesn't block the main thread. When the awaited Promise settles, the rest of the function resumes as a microtask.
- **Accidental sequential waterfall (common bug):**
```javascript
// ❌ Sequential: waits for user before even starting posts (~2x latency)
const user = await fetchUser();
const posts = await fetchPosts();

// ✅ Concurrent: both requests start immediately
const [user2, posts2] = await Promise.all([fetchUser(), fetchPosts()]);
```
- **`return await` inside `try/catch`:** writing `return promise` inside `try` leaves the block before the promise rejects, so `catch` never runs. Writing `return await promise` catches rejections inside `try/catch` and produces cleaner async stack traces.

---

### 🟡 Q16. How do `Promise.all`, `race`, `allSettled`, `any`, and `withResolvers` differ?

> **Status:** ⬜ Not Reviewed

**Answer:**
The four Promise combinators let you coordinate multiple async operations in parallel with different success/failure rules, while `Promise.withResolvers()` gives you a Promise and its `resolve`/`reject` handles upfront.

All four combinators accept any **iterable** of promises (or plain values) and return one Promise:

| Method | Resolves when | Rejects when | Empty iterable `[]` | Result shape |
|---|---|---|---|---|
| `Promise.all` | **All** fulfill | **Any** one rejects (fail-fast) | Resolves to `[]` | Array of values (input order) |
| `Promise.allSettled` | **All** settle (never rejects) | Never | Resolves to `[]` | Array of `{ status: "fulfilled", value }` or `{ status: "rejected", reason }` |
| `Promise.race` | **First** to settle (fulfill or reject) | First to settle is a rejection | **Never settles** (stays pending) | Single settled value/reason |
| `Promise.any` | **First** to fulfill | **All** reject (`AggregateError`) | Rejects with `AggregateError` | Single fulfilled value |

```javascript
// Fail-fast: need every result to render the page
const [user, posts] = await Promise.all([fetchUser(), fetchPosts()]);

// Independent batch: handle partial failures gracefully
const outcomes = await Promise.allSettled([upload(file1), upload(file2)]);

// Timeout pattern via Promise.race (for fetch, prefer AbortSignal.timeout — Q18)
const data = await Promise.race([
  fetch("/api/data"),
  new Promise((_, rej) => setTimeout(() => rej(new Error("Timeout")), 5000)),
]);

// Redundant mirrors: first success wins, individual failures ignored
const fastest = await Promise.any([fetchCDN1(), fetchCDN2(), fetchCDN3()]);
```

- **Important caveat:** none of these *cancel* the losing promises — in-flight `fetch` calls keep running in the background unless you abort them with an `AbortController` (Q18).
- **`Promise.withResolvers()` (ES2024):** gives you `{ promise, resolve, reject }` directly without the clunky `let resolve; const p = new Promise(r => { resolve = r; })` pattern:

```javascript
const { promise, resolve, reject } = Promise.withResolvers();
// Useful for deferreds, event-to-promise bridges, and stream controllers
```

---

### 🟡 Q17. How does error handling work in synchronous and asynchronous JavaScript?

> **Status:** ⬜ Not Reviewed

**Answer:**
`try/catch` only catches errors thrown while the current call stack is still active — for async work, you either chain `.catch()` on a Promise or `await` it inside an `async` function's `try/catch`.

```javascript
// ❌ Does NOT catch — the callback runs in a later turn after try/catch has exited
try {
  setTimeout(() => { throw new Error("boom"); }, 0);
} catch (e) { /* never runs */ }

// ✅ Async/await bridges Promise rejections back into try/catch
async function load() {
  try {
    const res = await fetch("/api/data");
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    return await res.json();
  } catch (err) {
    // Re-throw with context while preserving the original error (ES2022 Error.cause)
    throw new Error("Failed to load dashboard data", { cause: err });
  }
}
```

**Modern best practices:**
1. **Chain context with `Error.cause` (ES2022):** pass `{ cause: err }` (`new Error("msg", { cause: err })`) when re-throwing so you keep the original stack trace instead of losing it.
2. **Check unknown caught values with `Error.isError()` (ES2026):** JavaScript lets you throw anything (`throw "oops"`). `err instanceof Error` breaks across iframes/realms, while `Error.isError(err)` works reliably across realms (just like `Array.isArray`).
3. **Use custom error classes:** subclass `Error` to attach structured fields (like `statusCode` or `retryable`) so callers can handle different failures cleanly:
```javascript
class HttpError extends Error {
  constructor(status, message, options) {
    super(message, options);
    this.name = "HttpError";
    this.status = status;
  }
}
```
4. **Add global safety nets:** listen for `window.addEventListener("unhandledrejection", ...)` in browsers and `process.on("unhandledRejection", ...)` in Node. In modern Node.js, an unhandled rejection crashes the process by default.

---

### 🟡 Q18. How do you cancel async operations and prevent race conditions in UI fetching?

> **Status:** ⬜ Not Reviewed

**Answer:**
To stop slow, outdated responses from overwriting newer UI data, cancel previous requests with `AbortController` — or track a request ID and ignore stale responses when an API doesn't support cancellation.

**The classic bug:** the user types `"a"`, then `"ab"`. Request #1 (`"a"`) finishes *after* Request #2 (`"ab"`), overwriting the search results with stale data.

#### 1. `AbortController` + `AbortSignal` helpers — cancels at the network level
```javascript
let controller;

async function search(query) {
  controller?.abort(); // cancel any in-flight request
  controller = new AbortController();

  try {
    const res = await fetch(`/api/search?q=${encodeURIComponent(query)}`, {
      // Combine user cancellation with a 5s timeout (modern browsers & Node 20+)
      signal: AbortSignal.any([controller.signal, AbortSignal.timeout(5000)]),
    });
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    renderResults(await res.json());
  } catch (err) {
    if (err.name === "AbortError") return; // expected cancellation — ignore
    showError(err); // includes TimeoutError from AbortSignal.timeout()
  }
}
```
- **`AbortSignal.timeout(ms)`:** auto-aborts after `ms` with no manual `setTimeout` cleanup (rejects with `err.name === "TimeoutError"`, not `"AbortError"`).
- **Event listener cleanup:** pass `{ signal: controller.signal }` to `addEventListener` so one `controller.abort()` removes many listeners at once (Q27).

#### 2. Sequence token / `ignore` flag (when `AbortSignal` isn't supported)
```javascript
let latestId = 0;
async function loadTab(tabId) {
  const requestId = ++latestId;
  const data = await fetchTab(tabId);
  if (requestId !== latestId) return; // stale response — discard
  render(data);
}
```
*(In React, this is the `let ignore = false` cleanup inside `useEffect`; in Angular/RxJS, `switchMap` handles cancellation automatically.)*

---

### 🟡 Q19. What is prototypal inheritance?

> **Status:** ⬜ Not Reviewed

**Answer:**
In JavaScript, objects inherit directly from other objects: if you look up a property that isn't on an object, the engine follows its hidden `[[Prototype]]` link up the chain until it finds the property or hits `null`.

Every object has an internal `[[Prototype]]` link (readable with `Object.getPrototypeOf(obj)`). If the lookup reaches `null` without finding the property, it returns `undefined`.

```javascript
const animal = {
  breathe() {
    return "breathing";
  },
};

const dog = Object.create(animal); // dog.[[Prototype]] === animal
dog.bark = function () {
  return "woof";
};

dog.bark();    // 'woof' (own property)
dog.breathe(); // 'breathing' (inherited from animal)
dog.toString;  // [Function: toString] (from Object.prototype)
Object.getPrototypeOf(Object.prototype); // null (end of chain)
```

**Key details to remember:**
- **Live delegation, not copying:** adding or updating a method on `animal` shows up on `dog` right away.
- **Writes shadow instead of mutating the prototype:** setting `dog.breathe = ...` creates an own property on `dog` and leaves `animal.breathe` untouched — unless the inherited property on the prototype is a **setter** (which runs) or a **non-writable data property** (`writable: false`, which silently fails in sloppy mode and throws `TypeError` in strict mode).
- **Null-prototype dictionaries:** `Object.create(null)` makes an object with *no* prototype chain — safe from prototype pollution and collisions with names like `"toString"` or `"constructor"`.
- **`hasOwn` vs `in`:** `"breathe" in dog` searches the entire chain (`true`), while `Object.hasOwn(dog, "breathe")` (ES2022, safer than `dog.hasOwnProperty(...)`) checks only own properties (`false`).

---

### 🟡 Q20. How do `prototype`, `__proto__`, and ES6 classes work under the hood?

> **Status:** ⬜ Not Reviewed

**Answer:**
Every object has a hidden internal `[[Prototype]]` link to its parent (exposed on normal objects via the legacy `Object.prototype.__proto__` accessor), `.prototype` is the blueprint object on a constructor or class that new instances inherit from, and ES6 `class` builds on prototypes while adding stricter rules.

#### 1. `[[Prototype]]` / `__proto__` vs `.prototype`
- **`[[Prototype]]` vs `__proto__`:** `[[Prototype]]` is the internal slot on **every object** pointing to its parent. `__proto__` is **not** that slot itself — it's a legacy getter/setter accessor on `Object.prototype`, so null-prototype objects (`Object.create(null)`) don't have a `__proto__` accessor at all. Prefer `Object.getPrototypeOf(obj)` over `__proto__`, and avoid `Object.setPrototypeOf` in hot paths because it breaks V8 inline caches.
- **`.prototype`:** a normal property on **constructor functions and classes**; when you run `new Dog()`, the new instance's `[[Prototype]]` is set to `Dog.prototype`.

```javascript
class Animal {
  static kingdom = "Animalia";
  constructor(name) { this.name = name; }
  speak() { return `${this.name} makes a sound`; }
}

class Dog extends Animal {
  constructor(name, breed) {
    super(name); // MUST be called before `this` in a derived constructor
    this.breed = breed;
  }
  speak() { return `${super.speak()} (woof)`; }
}

const d = new Dog("Rex", "Lab");
Object.getPrototypeOf(d) === Dog.prototype;                  // true (instance chain)
Object.getPrototypeOf(Dog.prototype) === Animal.prototype;   // true (method inheritance)
Object.getPrototypeOf(Dog) === Animal;                       // true (static inheritance!)
```

```text
d ─▶ Dog.prototype ─▶ Animal.prototype ─▶ Object.prototype ─▶ null
                                                 ▲
Dog ─▶ Animal ─▶ Function.prototype ─────────────┘ (static chain)
```

#### 2. Why `class` isn't *pure* syntax sugar over ES5 functions
1. Always runs in **strict mode**.
2. Stays in the **TDZ** until its declaration runs — you can't create an instance of a class before its declaration line.
3. Calling a class without `new` throws a `TypeError`.
4. Prototype methods are **non-enumerable**, so they don't show up in `for...in`.
5. Supports native `#private` fields/methods (Q31), `super`, `static` initialization blocks (`static { ... }`), and subclassing built-ins like `Array` and `Error`.

- **Inheritance vs composition:** in frontend apps, prefer composition (small functions, mixins, dependency injection) over deep `extends` chains so subclasses aren't tightly coupled to parent internals.

---

### 🟡 Q21. What is the difference between `call`, `apply`, and `bind`?

> **Status:** ⬜ Not Reviewed

**Answer:**
All three let you manually set `this` for a regular function: `call` and `apply` run the function right away (with comma-separated args vs an array), while `bind` returns a new permanently bound function to call later.

*(None of the three can change `this` on an arrow function.)*

```javascript
function greet(greeting, punctuation) {
  return `${greeting}, ${this.name}${punctuation}`;
}
const user = { name: "Alice" };

greet.call(user, "Hello", "!");       // invokes immediately; args comma-separated
greet.apply(user, ["Hello", "!"]);    // invokes immediately; args as an array/array-like
const boundGreet = greet.bind(user, "Hello"); // returns a NEW function; supports partial application
boundGreet("!");                      // 'Hello, Alice!'
```

- **Quick memory trick:** `call` = **c**omma-separated, `apply` = **a**rray, `bind` = returns a **b**ound function without calling it yet.
- **Hard binding:** once a function is created with `.bind()`, another `.bind()` or `.call()` can't override its `this` — only calling it with `new` can.
- **`apply` today:** with spread syntax (`fn.call(ctx, ...args)`), you rarely need `apply` except when forwarding an array-like or writing generic wrappers (`fn.apply(this, args)`).

---

### 🟡 Q22. What are property descriptors, getters/setters, and `Symbol`?

> **Status:** ⬜ Not Reviewed

**Answer:**
Property descriptors control *how* a property behaves (read-only, hidden, getter/setter), while `Symbol` creates guaranteed-unique property keys that won't collide with normal string keys or show up in standard loops.

#### 1. Property descriptors & getters/setters
Every own property carries hidden metadata you can inspect or configure with `Object.getOwnPropertyDescriptor` / `Object.defineProperty`:
- **Data descriptor:** `value`, `writable` (can you reassign it?), `enumerable` (does it appear in `Object.keys`, `for...in`, or spread?), and `configurable` (can you delete it or change its descriptor?).
- **Accessor descriptor:** `get`, `set`, `enumerable`, `configurable` (you can't mix `value`/`writable` with `get`/`set`).

```javascript
const user = { first: "Ada", last: "Lovelace" };
Object.defineProperty(user, "id", {
  value: 42,
  writable: false,     // read-only
  enumerable: false,   // hidden from Object.keys() and JSON.stringify()
  configurable: false, // cannot be deleted or redefined
});

const person = {
  first: "Ada",
  last: "Lovelace",
  get fullName() { return `${this.first} ${this.last}`; },
  set fullName(val) { [this.first, this.last] = val.split(" "); },
};
```
*(Gotcha: properties created with `Object.defineProperty` default to `false` for `writable`, `enumerable`, and `configurable`, while normal assignment defaults all three to `true`.)*

#### 2. `Symbol`
A primitive type that's always unique — even with the same label (`Symbol("id") !== Symbol("id")`). Symbol keys are skipped by `for...in`, `Object.keys()`, and `JSON.stringify()`, and can be inspected with `Object.getOwnPropertySymbols()` or `Reflect.ownKeys()`.

- **Global registry:** `Symbol.for("app.id")` creates or reuses a shared symbol across realms/iframes.
- **Well-known symbols** let your objects plug into built-in JavaScript behaviours:
  - `Symbol.iterator` / `Symbol.asyncIterator` — custom `for...of` / `for await...of`
  - `Symbol.toPrimitive` — custom type coercion (Q5)
  - `Symbol.toStringTag` — custom `Object.prototype.toString.call(x)` tag
  - `Symbol.hasInstance` — custom `instanceof` behaviour
  - `Symbol.dispose` / `Symbol.asyncDispose` — `using` / `await using` cleanup

---

### 🟡 Q23. What's the difference between `map`, `filter`, `reduce`, and `forEach`?

> **Status:** ⬜ Not Reviewed

**Answer:**
`forEach` just runs side effects and returns `undefined`, `map` transforms every item into a new array of the same length, `filter` keeps matching items in a new array, and `reduce` folds the array down into a single value of any type.

| Method | Returns | Use case |
|---|---|---|
| `forEach` | `undefined` | Side effects only (logging, DOM updates) |
| `map` | **New array** (same length) | 1-to-1 transformation of every element |
| `filter` | **New array** (subset) | Keep elements matching a predicate |
| `reduce` | **Any** single accumulated value | Sums, grouping, indexing, flattening |

```javascript
const nums = [1, 2, 3, 4, 5];

nums.forEach((n) => console.log(n));              // undefined
const doubled = nums.map((n) => n * 2);           // [2, 4, 6, 8, 10]
const evens = nums.filter((n) => n % 2 === 0);    // [2, 4]
const sum = nums.reduce((acc, n) => acc + n, 0);  // 15
```

**Common traps interviewers test:**
- **`forEach` can't `break` and won't `await`:** `return` inside `forEach` only skips the current item (like `continue`), and an `async` callback fires every iteration at once without waiting. Use `for...of` whenever you need early exit or sequential `await`.
- **Avoid O(n²) spread inside `reduce`:** writing `arr.reduce((acc, x) => [...acc, x * 2], [])` copies the entire accumulator on every step — mutate the fresh `acc` (`acc.push(...)`) or just use `.map()`.
- **Non-mutating vs mutating:** `map`, `filter`, `reduce`, and `forEach` leave the original array untouched. Older methods (`sort`, `reverse`, `splice`, `push`, `pop`) mutate in place — use the ES2023 immutable versions (Q24) for state updates.

---

### 🟡 Q24. What are the modern immutable array methods and `groupBy` helpers?

> **Status:** ⬜ Not Reviewed

**Answer:**
ES2023 added non-mutating versions of `sort`, `reverse`, `splice`, and index assignment so you don't accidentally mutate state, and ES2024 added `Object.groupBy()` and `Map.groupBy()` to group collections in one line.

Older methods like `sort()`, `reverse()`, and `splice()` modify arrays in place, which caused subtle bugs in React, Angular, and Redux state updates (forcing `[...arr].sort(...)`).

#### 1. Change Array by Copy (ES2023 — Baseline Widely Available)
| Mutating (old) | Non-mutating (ES2023) | What it returns |
|---|---|---|
| `arr.sort(cmp)` | `arr.toSorted(cmp)` | Sorted copy |
| `arr.reverse()` | `arr.toReversed()` | Reversed copy |
| `arr.splice(i, del, ...items)` | `arr.toSpliced(i, del, ...items)` | Copy with items removed/inserted |
| `arr[i] = val` | `arr.with(i, val)` | Copy with index `i` replaced (supports negative indices!) |

```javascript
const scores = [30, 10, 20];
const sorted = scores.toSorted((a, b) => a - b); // [10, 20, 30]; scores is still [30, 10, 20]
const updated = scores.with(-1, 99);             // [30, 10, 99]

// Also ES2023: searching from the end without reversing
scores.findLast((n) => n > 15);      // 20
scores.findLastIndex((n) => n > 15); // 2
```

#### 2. Native Grouping (ES2024)
- **`Object.groupBy(iterable, callback)`:** returns a **null-prototype** object (`Object.create(null)`) grouping items under string or symbol keys.
- **`Map.groupBy(iterable, callback)`:** returns a `Map`, which is ideal when your keys are objects, numbers, or booleans.

```javascript
const users = [
  { name: "Alice", role: "admin" },
  { name: "Bob", role: "user" },
  { name: "Carol", role: "admin" },
];

const byRole = Object.groupBy(users, (u) => u.role);
// { admin: [Alice, Carol], user: [Bob] }

const byActive = Map.groupBy(users, (u) => u.role === "admin"); // Map with boolean keys
```

---

### 🟡 Q25. Why does `0.1 + 0.2 !== 0.3`, and how do `BigInt` and `Math.sumPrecise` help?

> **Status:** ⬜ Not Reviewed

**Answer:**
JavaScript numbers use 64-bit binary floating-point math where decimals like `0.1` and `0.2` can't be stored exactly — `BigInt` solves exact huge integers, and ES2026's `Math.sumPrecise()` avoids accumulated rounding error when summing numbers.

#### 1. Why `0.1 + 0.2 !== 0.3`
JavaScript `number` is an **IEEE 754 64-bit binary floating-point** value (`double`). Just like `1/3` repeats forever in base 10 (`0.333...`), `0.1` and `0.2` repeat forever in binary, so adding them rounds to `0.30000000000000004`.

```javascript
0.1 + 0.2 === 0.3;                           // false (0.30000000000000004)
Math.abs(0.1 + 0.2 - 0.3) < Number.EPSILON;  // true (unscaled EPSILON only works near 1!)

// For larger magnitudes, scale tolerance relative to the operands:
const nearlyEqual = (a, b) =>
  Math.abs(a - b) <= Number.EPSILON * Math.max(1, Math.abs(a), Math.abs(b));

// Money best practice: store integer minor units (cents)
const totalCents = 10 + 20; // 30 ($0.30) — exact integer arithmetic
```
- **Tolerance gotcha:** `Number.EPSILON` (~`2.22e-16`) is the gap between `1` and the next representable float. An unscaled `< Number.EPSILON` check only works for values near `1`; for larger numbers, scale the tolerance to the size of the values.

#### 2. Safe integer limits & `BigInt`
- **Safe integer ceiling:** IEEE 754 gives 53 bits of significand, so exact integers stop at `Number.MAX_SAFE_INTEGER` (`2**53 - 1` = `9_007_199_254_740_991`). Past that, precision silently drops (`9007199254740992 === 9007199254740993` is `true` — a real bug with 64-bit Snowflake IDs in JSON).
- **`BigInt` (`123n`):** handles arbitrarily large integers with zero precision loss.
- **`BigInt` gotchas:** you can't mix `BigInt` and `number` in math (`1n + 1` throws `TypeError`), `JSON.stringify(1n)` throws unless you pass a replacer, and division drops the remainder toward zero (`5n / 2n === 2n`).

#### 3. `Math.sumPrecise(iterable)` (ES2026)
Summing with `.reduce((a, b) => a + b, 0)` builds up rounding error, especially when small numbers get swallowed by a huge running total. `Math.sumPrecise()` uses compensated summation to return the **exact** IEEE 754 rounded sum:
```javascript
[1e20, 0.1, -1e20].reduce((a, b) => a + b, 0); // 0   ❌ precision wiped out!
Math.sumPrecise([1e20, 0.1, -1e20]);           // 0.1 ✅ accurate
```

---

### 🟡 Q26. What's the difference between shallow copy and deep copy?

> **Status:** ⬜ Not Reviewed

**Answer:**
A shallow copy only duplicates the top layer of an object or array (so nested objects are still shared), while a deep copy duplicates every nested level so changes never leak back to the original.

- **Shallow copy:** `{ ...obj }`, `[...arr]`, `Object.assign({}, obj)`, and `arr.slice()` copy only the first level — nested objects and arrays still point to the same references.
- **Deep copy:** recursively clones every nested level so mutating the copy can't affect the original.

```text
Shallow: original ─▶ { address ──┐ }
                                 ▼
         shallow  ─▶ { address ─▶ { city: "NYC" } }  (shared ref!)

Deep:    original ─▶ { address ─▶ { city: "NYC" } }
         deep     ─▶ { address ─▶ { city: "NYC" } }  (independent)
```

```javascript
const original = { name: "Alice", address: { city: "NYC" } };

const shallow = { ...original };
shallow.address.city = "LA"; // mutates original.address.city too!

const deep = structuredClone(original);
deep.address.city = "Boston"; // original.address.city is unaffected
```

| Method | Handles circular refs? | Preserves `Date`/`Map`/`Set`/`RegExp`/TypedArrays? | Handles functions / class prototypes? |
|---|---|---|---|
| `{ ...obj }` / `Object.assign` | N/A (shallow) | Reference only | Reference only / drops prototype |
| `JSON.parse(JSON.stringify(obj))` | ❌ Throws | ❌ `Map`/`Set` → `{}`; `Date` → string; `undefined` (array), `NaN`, `Infinity` → `null`; drops object `undefined`/`Symbol`; throws on `BigInt` | ❌ Drops functions & prototype |
| **`structuredClone(obj)`** (native) | ✅ Yes | ✅ Yes | ❌ Throws `DataCloneError` on functions & DOM nodes; drops prototype |
| Custom recursive `deepClone` | ✅ With `WeakMap` | Only what you implement | Up to your implementation |

- **Best practice:** use shallow copies for top-level updates, reach for **`structuredClone()`** by default when you need a deep copy of plain data/state snapshots, and write a custom `WeakMap`-backed clone only when you must preserve prototypes or handle special types (see [P7 in JavaScript-Coding-Problems.md](JavaScript-Coding-Problems.md)).

---

### 🟡 Q27. What is event delegation, and how does event bubbling/capturing work?

> **Status:** ⬜ Not Reviewed

**Answer:**
DOM events travel down to the target element (**capturing**) and back up (**bubbling**), which lets you attach **one** listener to a parent container (**event delegation**) instead of separate listeners on every child.

#### 1. The three event phases
1. **Capturing:** `window` → down the DOM tree to the target.
2. **Target:** on the element that was actually clicked/triggered.
3. **Bubbling:** back up from the target → `window` (this is the default phase for `addEventListener`).

```text
  Capturing          DOM Tree          Bubbling
  (phase 1)                            (phase 3)
     │             ┌──────────┐            ▲
     │             │  window  │            │
     ▼             └────┬─────┘            │
     │             ┌────▼─────┐            │
     │             │   <ul>   │            │
     ▼             └────┬─────┘            │
     │             ┌────▼─────┐            │
     │             │   <li>   │            │
     ▼             └────┬─────┘            │
     │             ┌────▼─────┐            │
     └────────────▶│ <button> │────────────┘
                   └──────────┘
                     Target (phase 2)
```

#### 2. Event delegation in practice
```javascript
const list = document.querySelector(".list");
const controller = new AbortController();

list.addEventListener(
  "click",
  (e) => {
    const item = e.target.closest(".list-item");
    if (!item || !list.contains(item)) return; // guard against nested lists
    handleClick(item);
  },
  { signal: controller.signal } // one abort() removes all listeners sharing this signal
);
```

#### 3. Key details interviewers ask about
- **`event.target` vs `event.currentTarget`:** `target` is the deepest element actually clicked (like a `<span>` inside a `<button>`), while `currentTarget` is the element holding the listener (`.list`). That's why `e.target.closest(...)` is safer than `e.target.matches(...)`.
- **Events that do NOT bubble:** `focus`, `blur`, `mouseenter`, `mouseleave`, `load`, and `scroll`. To delegate them, use `focusin`/`focusout` (which bubble) or listen during the **capture phase** (`{ capture: true }`).
- **Stopping events vs default actions:**

| Method | Stops travelling up/down tree? | Blocks other listeners on *same* element? | Cancels browser default action? |
|---|---|---|---|
| `stopPropagation()` | ✅ Yes | ❌ No | ❌ No |
| `stopImmediatePropagation()` | ✅ Yes | ✅ Yes | ❌ No |
| `preventDefault()` | ❌ No | ❌ No | ✅ Yes (e.g. link nav, form submit) |
- **Useful `addEventListener` options:** `{ passive: true }` (promises not to call `preventDefault()`, letting the browser scroll smoothly without waiting on JS), `{ once: true }` (auto-removes after firing once), and `{ signal }` (easy cleanup via `AbortController`).

---

### 🟡 Q28. What's the difference between ES Modules (ESM) and CommonJS (CJS)?

> **Status:** ⬜ Not Reviewed

**Answer:**
ES Modules (`import`/`export`) are the modern, static, async-capable standard used by both browsers and Node.js, while CommonJS (`require`/`module.exports`) is Node's older, synchronous, runtime-loaded format.

| | CommonJS (`require` / `module.exports`) | ES Modules (`import` / `export`) |
|---|---|---|
| Resolution & loading | Synchronous, at runtime | Asynchronous-capable, parsed & linked **before** execution |
| Structure | Dynamic (`require(cond ? "a" : "b")`) | **Static** top-level imports/exports (plus dynamic `import()` — Q32) |
| Bindings | Value copies of exported properties | **Live read-only bindings** to the exporting module's variables |
| Tree-shaking | Very limited (dynamic by nature) | First-class static dead-code elimination (Q38) |
| Strict mode & top-level `this` | Opt-in; `this === module.exports` | Always strict; `this === undefined` |
| Circular dependencies | Returns partially populated `exports` object | Live bindings work, **but** reading a `let`/`const` export before its declaration runs throws a **TDZ `ReferenceError`** |
| Browser support | None natively (needs bundler) | Native via `<script type="module">` |

```javascript
// ESM — live binding: counter updates are reflected in the importer
export let count = 0;
export const inc = () => ++count;

// Importer
import { count, inc } from "./counter.js";
inc();
console.log(count); // 1 (in CJS, destructuring `const { count } = require(...)` stays 0!)
```

**Modern Node.js interop:**
- **ESM importing CJS:** always works (`module.exports` becomes the default export, and Node also tries to detect named exports automatically).
- **CJS requiring ESM:** since **Node 20.19+ and 22.12+**, CJS can synchronously `require()` ESM graphs natively without flags — as long as the ESM graph doesn't use top-level `await`.

---

### 🟡 Q29. What are `WeakMap`, `WeakSet`, `WeakRef`, and `FinalizationRegistry`?

> **Status:** ⬜ Not Reviewed

**Answer:**
These tools hold **weak references** to objects — meaning they let you attach metadata, track instances, or watch for cleanup **without** stopping the garbage collector from freeing those objects when nothing else uses them.

- **`WeakMap`:** keys must be **objects or non-registered Symbols** (since ES2023; not `Symbol.for(...)`). Once a key has no other references, its entry can be garbage-collected automatically. It has no `.size` and isn't iterable because GC timing is unpredictable.
- **`WeakSet`:** holds objects or non-registered Symbols weakly — great for marking objects as "visited" or "branded" without leaking memory.
- **`WeakRef` & `FinalizationRegistry` (ES2021):** `new WeakRef(obj)` holds a direct weak pointer (`ref.deref()` returns the object or `undefined` if already collected). `FinalizationRegistry` schedules a cleanup callback *after* a registered target gets collected.

```javascript
const cache = new WeakMap();

function getMetrics(element) {
  if (cache.has(element)) return cache.get(element);
  const metrics = computeExpensiveMetrics(element);
  cache.set(element, metrics);
  return metrics;
}
// Once `element` is removed from the DOM AND no other JS reference points to it,
// both `element` and its cached metrics can be garbage-collected.
```

- **Important caveats:** simply removing a DOM node from the page isn't enough for GC if a closure, array, or event listener still holds a reference to it. Also, never depend on `FinalizationRegistry` for critical cleanup (file handles, locks) because GC is never guaranteed to run right away — use explicit cleanup (`try/finally` or `using`) when you need resources freed right away.

---

### 🟡 Q30. What are iterators, generators, and async iteration?

> **Status:** ⬜ Not Reviewed

**Answer:**
Iterators and generators let you produce values **one at a time on demand** instead of building a full array in memory, and async generators (`async function*`) do the same for data that arrives asynchronously like paginated APIs or streams.

#### 1. Iterators, iterables, and generators
- **Iterator protocol:** an object with a `.next()` method that returns `{ value, done }`.
- **Iterable protocol:** an object with a `[Symbol.iterator]()` method returning an iterator (which unlocks `for...of`, spread `...`, and array destructuring).
- **Generator (`function*`):** a function that returns a lazy iterator, pausing at each `yield` and resuming on the next `.next()` call.

```javascript
function* range(start, end, step = 1) {
  for (let i = start; i < end; i += step) {
    yield i;
  }
}

for (const n of range(0, 10, 2)) console.log(n); // 0, 2, 4, 6, 8
```

#### 2. Async Generators, `for await...of`, and `Array.fromAsync`
When each item arrives asynchronously (paginated APIs, streams, WebSocket chunks), use `async function*` with `for await...of` — or collect everything with ES2026's `Array.fromAsync()`:

```javascript
async function* fetchPages(url) {
  let next = url;
  while (next) {
    const res = await fetch(next);
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    const data = await res.json();
    yield data.items;
    next = data.nextUrl;
  }
}

for await (const page of fetchPages("/api/posts?page=1")) {
  render(page);
}

// ES2026: Array.fromAsync() collects an async iterable into an array cleanly
const allPages = await Array.fromAsync(fetchPages("/api/posts?page=1"));
```

#### 3. Iterator Helpers (ES2025–ES2026)
Iterator Helpers add lazy pipeline methods (`.map()`, `.filter()`, `.flatMap()`, `.take()`, `.drop()`) and eager consumers (`.toArray()`, `.reduce()`, `.find()`) directly onto iterators, plus `Iterator.from()` and `Iterator.concat()`, so you can transform `Map`, `Set`, and infinite generators without creating temporary arrays along the way:

```javascript
function* naturals() {
  let n = 1;
  while (true) yield n++;
}

// Zero intermediate arrays — works on an infinite generator!
const firstFiveEvenSquares = naturals()
  .filter((n) => n % 2 === 0)
  .map((n) => n * n)
  .take(5)
  .toArray(); // [4, 16, 36, 64, 100]

const combined = Iterator.concat([1, 2], new Set([3, 4])).toArray(); // [1, 2, 3, 4]
```

- **Practical use cases:** lazy infinite sequences, paginated data streaming, custom tree/graph traversals, and zero-copy data pipelines.

---

### 🟡 Q31. How do private class fields (`#field`) work?

> **Status:** ⬜ Not Reviewed

**Answer:**
Private class fields and methods (`#field`, ES2022) give you **true runtime privacy enforced by the JS engine**, unlike `_field` naming conventions (just a hint) or TypeScript's `private` keyword (erased at compile time).

```javascript
class BankAccount {
  #balance = 0;

  constructor(initial) {
    this.#balance = initial;
  }

  deposit(amount) {
    this.#validate(amount);
    this.#balance += amount;
    return this.#balance;
  }

  #validate(amount) {
    if (amount <= 0) throw new RangeError("Invalid amount");
  }

  // Ergonomic brand check (ES2022) — guard against null/primitives (`in` throws TypeError on non-objects)
  static isAccount(obj) {
    return obj !== null && typeof obj === "object" && #balance in obj;
  }
}

const acc = new BankAccount(100);
acc["#balance"]; // undefined — bracket notation cannot access private slots
// acc.#balance; // Parse-time (early) SyntaxError — the whole script fails to parse!
```

**Trade-offs and gotchas:**
1. **Parse-time error:** writing `obj.#field` outside the class body is an **early `SyntaxError`** before the code even runs, not a runtime `TypeError`.
2. **Invisible to reflection:** private fields don't appear in `Object.keys()`, `Object.getOwnPropertyNames()`, `JSON.stringify()`, or object spread `{ ...acc }`.
3. **`Proxy` pitfall:** private fields are stored in internal slots tied to the real *target* object, not a `Proxy` wrapper. Calling `proxy.deposit(10)` throws `TypeError: Cannot read private member #balance` unless the `Proxy`'s `get` trap binds methods back to `target` (Q37).

---

### 🔴 Q32. How do dynamic `import()`, top-level `await`, and code splitting work?

> **Status:** ⬜ Not Reviewed

**Answer:**
Dynamic `import()` loads a module on demand as a Promise so bundlers can split heavy code into separate chunks, while top-level `await` lets an ES module wait for async setup before exporting — though it blocks any module that imports it.

#### 1. Dynamic `import()` and code splitting
Static `import` statements must sit at the top of a file and load upfront. **Dynamic `import(specifier)`** works like a function that loads a module **on demand** and returns a `Promise` resolving to its module namespace object:

```javascript
button.addEventListener("click", async () => {
  const { openChartModal } = await import("./chart-modal.js");
  openChartModal(data);
});
```

- **Code splitting:** bundlers (Vite/Rollup, webpack, esbuild) treat each `import()` call as a split point and emit a separate JS chunk downloaded only when needed (lazy routes, heavy modals, locale files). That cuts initial JS parse/compile time and improves LCP and INP.
- **Conditional loading:** works inside `if` blocks and with computed paths, unlike static `import`.

#### 2. Top-level `await` (ES2022, ESM only)
Lets you write `await` directly at the top level of a module — handy for one-time async startup like loading WASM, feature flags, or DB connections:
```javascript
const res = await fetch("/config.json");
export const config = await res.json();
```
- **Pitfall:** top-level `await` **blocks every parent module that imports it** until the promise settles. It can also cause deadlocks in circular module graphs and prevents synchronous `require(esm)` in Node.js — keep it out of shared utilities and leaf libraries.

---

### 🔴 Q33. What is the difference between debounce and throttle?

> **Status:** ⬜ Not Reviewed

**Answer:**
Both tame rapid-fire events, but **debounce** waits until the events stop for a quiet window before running once, while **throttle** runs at a steady maximum rate (at most once per interval) while events keep firing.

#### 1. Core difference & when to use each
```text
Events:   ─●─●──●────●───────────●─●────────▶ time
Debounce: ─────────────────▲────────────▲───▶ (fires after quiet gap)
Throttle: ─▲───────▲───────▲─────▲──────────▶ (max 1 per interval)
```

- **Debounce:** waits for a quiet period of `delay` ms after the *last* call before running — every new call resets the timer.
  - *Best for:* search-as-you-type autocomplete, window resize recalculations, and auto-saving form drafts.
- **Throttle:** guarantees the handler runs **at most once every `interval` ms** while events keep arriving.
  - *Best for:* scroll-position listeners, mousemove/drag handlers, button double-click guards, and game/telemetry loops.

#### 2. Senior edge cases interviewers ask about
1. **`leading` vs `trailing` edges:**
   - *Trailing* (default): runs after the quiet period or at the end of the interval.
   - *Leading:* runs immediately on the first call, then ignores follow-up calls until the timer expires (ideal for a "Submit" button to give instant feedback while blocking double-submits).
   - Supporting **both** `leading` and `trailing` means: run right away on call #1, ignore calls during the window, and if more calls came in, run once more at the end with the latest arguments.
2. **`maxWait` (for debounce):** caps how long a nonstop stream of events can keep pushing a debounced call back — turning debounce into a debounce/throttle hybrid.
3. **`.cancel()` and `.flush()`:** must-haves in SPAs. `.cancel()` clears pending timers when a component unmounts (preventing state updates on unmounted components and memory leaks), and `.flush()` forces an immediate run (for example, saving a draft on `pagehide`).
4. **In RxJS / Angular:** `debounceTime(300)` + `distinctUntilChanged()` + `switchMap(...)` pairs debouncing with automatic cancellation of stale HTTP requests.

> See [P2 in JavaScript-Coding-Problems.md](JavaScript-Coding-Problems.md) for a debounced, race-safe autocomplete search client and [P9](JavaScript-Coding-Problems.md) for a rate-limited batched analytics dispatcher.

---

### 🔴 Q34. What is memoization, and what are its production trade-offs?

> **Status:** ⬜ Not Reviewed

**Answer:**
Memoization caches the output of an expensive **pure** function by its inputs so repeated calls with the same arguments return instantly — but in production you have to manage purity, cache keys, and memory bounds.

#### 1. Where you see it in frontend frameworks
- `React.useMemo` / `React.useCallback` (cache size of 1, comparing dependencies with `Object.is`).
- Angular `computed()` signals and Vue `computed()` (automatic dependency-tracked memoization).
- Redux `createSelector` (Reselect) for derived store state.

#### 2. Production trade-offs to call out
1. **Only safe for pure functions:** if a function depends on external mutable state, `Date.now()`, or has side effects, memoizing it returns stale or broken results.
2. **Cache key pitfalls:** `JSON.stringify(args)` breaks on functions, `Symbol`, `BigInt`, `undefined` vs missing keys, circular references, and differing object key order (`{a:1,b:2}` vs `{b:2,a:1}`), and is slow on large inputs. For multi-argument reference equality (including objects), use a nested `Map`/`WeakMap` trie.
3. **Unbounded memory leaks:** a plain `Map` cache grows forever when inputs have lots of unique values (like user IDs or timestamps). Bound it with an **LRU (Least Recently Used) cache** or TTL expiry, or use a `WeakMap` when the key is an object.
4. **Over-memoization can slow you down:** building keys and checking a cache for cheap work can cost *more* than just recomputing the value.

> See [P3 & P11 in JavaScript-Coding-Problems.md](JavaScript-Coding-Problems.md) for an O(1) LRU SWR request cache and `WeakMap`-memoized derived store selectors.

---

### 🔴 Q35. How does garbage collection work, and how do you debug memory leaks?

> **Status:** ⬜ Not Reviewed

**Answer:**
V8 frees any object that can no longer be reached from active roots (globals, call stack, closures, active DOM) using a two-generation collector — and you track down SPA memory leaks in Chrome DevTools using the 3-snapshot heap technique.

#### 1. How V8's generational Garbage Collector works
V8 uses **reachability** (starting from GC roots: global object, active call stack, closures, active DOM) and splits the heap into two generations based on the *generational hypothesis* (most objects die young):
- **Young Generation (Nursery / Intermediate — Scavenger / Minor GC):** a fast, frequent copying collector (Cheney's algorithm). Objects that survive two minor GCs get promoted to the Old Generation.
- **Old Generation (Major GC — Mark-Sweep-Compact):** marks reachable objects concurrently/incrementally, sweeps dead memory, and compacts fragmented pages to keep allocations fast.

#### 2. Common SPA memory leaks
1. **Detached DOM trees:** elements removed from the page that are still referenced by a JS variable, array, or closure — keeping the *entire* detached subtree alive.
2. **Unremoved listeners & observers:** `window`/`document` event listeners, `ResizeObserver`, or `IntersectionObserver` holding closures over unmounted components.
3. **Forgotten timers & subscriptions:** `setInterval`, WebSockets, or RxJS subscriptions never cleaned up (in Angular, use `takeUntilDestroyed()`, `DestroyRef`, or the `async` pipe).
4. **Unbounded caches & closures:** `Map`s or module-level arrays that grow forever, or closures holding onto a huge outer scope.
5. **Accidental globals:** sloppy-mode assignments or stashing state on `window`.

#### 3. Debugging leaks in Chrome DevTools (the 3-snapshot technique)
1. Open **Memory → Heap snapshot** (or **Allocation instrumentation on timeline**).
2. Take **Snapshot 1** (baseline) → open and close the suspect view or modal → force GC → take **Snapshot 2** → repeat once more → take **Snapshot 3**.
3. Filter Snapshot 3 by **"Objects allocated between Snapshot 1 and Snapshot 2"** and search for `Detached` (detached HTML elements).
4. Inspect the **Retainers** tree at the bottom to trace the exact closure, listener, or array keeping the object alive.

---

### 🔴 Q36. How does the V8 engine execute and optimize JavaScript?

> **Status:** ⬜ Not Reviewed

**Answer:**
To get both fast page startup and high peak speed, V8 runs JavaScript through a 4-tier pipeline — starting with quick bytecode interpretation and progressively compiling hot functions to faster native machine code using Hidden Classes and Inline Caches.

#### 1. Parsing + the 4-tier execution pipeline
```text
Source → Parser → AST → Ignition → Sparkplug → Maglev → TurboFan
                           ▲                               │
                           └──────── Deoptimisation ───────┘
```

First, **Parsing (Lazy + Eager)** turns source into an AST — pre-parsing uncalled functions (syntax-check only) to keep startup fast. V8 then runs code through **4 execution tiers**:

| Tier | Role | Speed / Trade-off |
|---|---|---|
| **1. Ignition** | Bytecode interpreter | Runs immediately; collects type feedback via Inline Caches (ICs). |
| **2. Sparkplug** | Baseline compiler | 1-to-1 bytecode → machine code in ~1ms; no IR or speculation (never deopts). |
| **3. Maglev** | Mid-tier optimizer | Builds a fast SSA graph from IC feedback; ~10× faster compile than TurboFan. |
| **4. TurboFan / Turboshaft** | Top-tier optimizer | Aggressive speculative optimizations (inlining, unboxing); **deoptimizes** to Ignition if type assumptions break. |

#### 2. Hidden Classes (Shapes / Maps) & Inline Caches
- **Hidden Classes (Shapes):** V8 assigns every object a hidden shape describing its property layout and memory offsets. Objects created with the same properties **in the same order** share one shape, allowing fast direct offset reads instead of slow hash-table lookups.
- **Inline Caches (ICs):** cache the shape → offset lookup at each property access site:
  - **Monomorphic** (1 shape seen) — fastest.
  - **Polymorphic** (2–4 shapes) — small linear check.
  - **Megamorphic** (5+ shapes) — falls back to a slow generic lookup.

#### 3. Practical takeaways for your code
Initialize object properties in a consistent order (in constructors or factories), prefer setting properties to `undefined` over `delete obj.prop` (which drops the object into slow dictionary mode), and avoid passing wildly different object shapes into hot helper functions.

---

### 🔴 Q37. What are `Proxy` and `Reflect` objects?

> **Status:** ⬜ Not Reviewed

**Answer:**
A `Proxy` wraps an object so you can intercept operations like reading or writing properties via **trap** functions, and `Reflect` provides matching default operations that forward `receiver` properly so getters and inheritance keep working.

```javascript
function reactive(target, onChange) {
  return new Proxy(target, {
    get(obj, key, receiver) {
      return Reflect.get(obj, key, receiver); // preserves `this` inside getters!
    },
    set(obj, key, value, receiver) {
      const ok = Reflect.set(obj, key, value, receiver);
      if (ok) onChange(key, value);
      return ok; // `set` trap MUST return a boolean (false throws TypeError in strict mode)
    },
  });
}

const state = reactive({ count: 0 }, (k, v) => console.log(`${k} -> ${v}`));
state.count++; // logs: count -> 1
```

- **Why `Reflect.get(obj, key, receiver)` matters:** if `obj` has a getter like `get double() { return this.count * 2; }`, writing `obj[key]` sets `this = obj` and **bypasses the proxy** when reading `this.count`. Passing `receiver` keeps `this` pointed at the proxy so nested reads are tracked too (which is how Vue 3's reactivity works).
- **Traps available:** `get`, `set`, `has`, `deleteProperty`, `apply`, `construct`, and more.
- **Real-world uses:** Vue 3 reactivity, Immer draft tracking, validation layers, negative array indexing, and mocking/logging. *(Angular Signals track reads via explicit getter functions rather than Proxy.)*
- **Caveats:** proxies are **shallow** (nested objects must be wrapped lazily or recursively), add overhead in hot loops, and break on built-ins with internal slots (`Map`, `Set`, `Date`, `#private` class fields — Q31) unless method `this` is bound back to `target`.

---

### 🔴 Q38. How does tree-shaking work at the JS module level, and what breaks it?

> **Status:** ⬜ Not Reviewed

**Answer:**
Tree-shaking is build-time dead-code elimination where bundlers (Rollup/Vite, webpack, esbuild, Parcel) trace static ES Module imports and strip out any unused exports from the final bundle.

#### 1. What tree-shaking needs to work
1. **ES Modules (`import` / `export`):** static import/export graphs can be analysed at build time without running the code (unlike dynamic CommonJS `require()`).
2. **Side-effect awareness:** bundlers need to know whether importing a file runs top-level side effects (polyfills, CSS imports, mutating globals). Packages signal this with `"sideEffects": false` (or `["*.css"]`) in `package.json`.
3. **Pure-call annotations:** bundlers can't prove a top-level function call has no side effects unless it's marked with `/*#__PURE__*/` (automatically emitted by TypeScript, Babel, and Angular's compiler).

#### 2. Myths and real pitfalls interviewers test
- **Myth:** `import * as utils from "./utils"` disables tree-shaking. **Reality:** modern bundlers (webpack 5, Rollup, esbuild) *do* tree-shake static accesses like `utils.formatDate()`. What actually breaks it is **dynamic access** (`utils[fnName]`) or passing the namespace object to another function (`doSomething(utils)`).
- **Barrel files (`index.js` re-exporting everything):** if a package doesn't set `"sideEffects": false`, importing a single helper from a barrel can drag in every re-exported module (and slow down dev servers and tests).
- **Top-level mutations:** class static initialization blocks, decorators, or top-level code that mutates a global registry at import time stop the bundler from safely dropping an unused class.

---

### 🔴 Q39. How do you keep the JavaScript main thread responsive?

> **Status:** ⬜ Not Reviewed

**Answer:**
Because JS, DOM updates, layout, and user input all share one main thread, any task over 50ms blocks clicks and hurts **INP** — so you keep the UI responsive by breaking up work with `scheduler.yield()`, deferring low-priority work, or moving heavy compute to Web Workers.

Any task running **> 50ms** is a **Long Task** that delays clicks, typing, and animations, hurting **INP (Interaction to Next Paint)**, a Core Web Vital (good INP is ≤ 200ms).

#### 1. Chunk & yield with `scheduler.yield()` (modern, with fallback)
Split big loops into small batches and yield back to the browser so pending clicks and paints can run, then resume with *prioritised* continuation (unlike `setTimeout(fn, 0)`, which drops you at the back of the macrotask queue):
```javascript
const yieldToMain = () =>
  typeof globalThis.scheduler?.yield === "function"
    ? globalThis.scheduler.yield()
    : new Promise((r) => setTimeout(r, 0));

async function processLargeList(items) {
  for (let i = 0; i < items.length; i++) {
    processItem(items[i]);
    if (i > 0 && i % 100 === 0) await yieldToMain();
  }
}
```

#### 2. Defer low-priority work with `requestIdleCallback(cb, { timeout })`
Runs non-urgent jobs (analytics, prefetching, background indexing) only when the browser has idle frame time. *(Safari support has lagged historically, so always feature-detect and provide a fallback.)*

#### 3. Offload CPU-heavy work to Web Workers
- Workers run on a **separate OS thread** (no DOM access; they communicate via `postMessage` using the structured clone algorithm). Ideal for parsing huge JSON/CSV, image/audio processing, crypto, search indexing, and WASM.
- **Zero-copy transfers:** pass large `ArrayBuffer`s as **Transferables** (`worker.postMessage(buf, [buf])`) to move ownership in O(1) instead of copying megabytes.

---

### 🔴 Q40. What is the `Temporal` API, and what problems with legacy `Date` does it solve?

> **Status:** ⬜ Not Reviewed

**Answer:**
`Temporal` is the modern, immutable replacement for JavaScript's broken `Date` object — giving you 1-indexed months, proper timezone and DST handling, and distinct types for instants, calendar dates, wall-clock times, and durations.

*(Reached TC39 Stage 4 in March 2026; slated for ES2027, shipping unflagged in Chrome/Edge 144+, Firefox 139+, Node 26+, and rolling out in Safari; usable anywhere today via `@js-temporal/polyfill`.)*

#### 1. Why legacy `Date` is notoriously broken
- **Mutable:** `d.setMonth(d.getMonth() + 1)` mutates `d` in place (and silently overflows Jan 31 → Mar 3!).
- **Zero-indexed months:** January is `0` and December is `11`, while days are 1-indexed.
- **Weak timezone support:** `Date` only knows UTC and the host's local timezone, causing off-by-one-hour bugs around DST changes.
- **Inconsistent string parsing:** `new Date("2026-03-01")` parses as UTC midnight, while `new Date("2026/03/01")` parses as local midnight.

#### 2. How `Temporal` fixes all of it
- **100% immutable:** every operation returns a new object.
- **1-indexed months:** `1` = January, `12` = December.
- **Distinct types for distinct concepts** (no more pretending a birthday is a UTC timestamp):
  - `Temporal.Instant` — exact point in UTC time (nanosecond precision).
  - `Temporal.ZonedDateTime` — timezone- and DST-aware date + time.
  - `Temporal.PlainDate` / `PlainTime` / `PlainDateTime` — wall-clock calendar/time without a timezone.
  - `Temporal.Duration` — exact length of time (`{ months: 1, days: 2 }`).

```javascript
// Safe calendar arithmetic (no mutation, no month overflow surprise)
const jan31 = Temporal.PlainDate.from("2026-01-31");
const feb28 = jan31.add({ months: 1 }); // 2026-02-28 (clamped cleanly; jan31 unchanged)

// Timezone & DST-safe conversion
const meeting = Temporal.ZonedDateTime.from("2026-03-08T01:30:00[America/New_York]");
const later = meeting.add({ hours: 2 }); // handles spring-forward DST gap accurately!
const inTokyo = later.withTimeZone("Asia/Tokyo");

// Clean diffing
const today = Temporal.Now.plainDateISO();
const daysLeft = today.until("2026-12-31", { largestUnit: "day" }).days;
```
