# 🚀 JavaScript Interview Preparation Guide
> 🟢 Easy | 🟡 Medium | 🔴 Advanced

Concept questions — from core language fundamentals to ES2026 features, runtime internals, and performance. Hands-on "implement it from scratch" problems (debounce, `Promise.all`, curry, LRU cache, deep clone, promise pool, …) live in [JavaScript-Coding-Problems.md](JavaScript-Coding-Problems.md).

---

## Table of Contents

### 🟢 Easy (13)

- [🟢 Q1 - What is the difference between `var`, `let`, and `const`?](#-q1-what-is-the-difference-between-var-let-and-const)
- [🟢 Q2 - What is hoisting, how does the scope chain work, and what is the Temporal Dead Zone (TDZ)?](#-q2-what-is-hoisting-how-does-the-scope-chain-work-and-what-is-the-temporal-dead-zone-tdz)
- [🟢 Q3 - What is the difference between `==`, `===`, and `Object.is()`?](#-q3-what-is-the-difference-between---and-objectis)
- [🟢 Q4 - What is the difference between `null` and `undefined`?](#-q4-what-is-the-difference-between-null-and-undefined)
- [🟢 Q5 - What are truthy/falsy values, and how does type coercion work?](#-q5-what-are-truthyfalsy-values-and-how-does-type-coercion-work)
- [🟢 Q6 - How do you reliably check a value's type in JavaScript?](#-q6-how-do-you-reliably-check-a-values-type-in-javascript)
- [🟢 Q7 - What are closures?](#-q7-what-are-closures)
- [🟢 Q8 - How do arrow functions differ from regular functions?](#-q8-how-do-arrow-functions-differ-from-regular-functions)
- [🟢 Q9 - How is `this` determined in JavaScript?](#-q9-how-is-this-determined-in-javascript)
- [🟢 Q10 - What are destructuring and the spread/rest operators?](#-q10-what-are-destructuring-and-the-spreadrest-operators)
- [🟢 Q11 - What do optional chaining (`?.`), nullish coalescing (`??`), and logical assignment operators do?](#-q11-what-do-optional-chaining--nullish-coalescing--and-logical-assignment-operators-do)
- [🟢 Q12 - What is strict mode, and what does it change?](#-q12-what-is-strict-mode-and-what-does-it-change)
- [🟢 Q13 - When should you use `Map`/`Set` instead of plain objects and arrays?](#-q13-when-should-you-use-mapset-instead-of-plain-objects-and-arrays)

### 🟡 Medium (23)

- [🟡 Q14 - Explain the JavaScript Event Loop.](#-q14-explain-the-javascript-event-loop)
- [🟡 Q15 - Solve the classic JavaScript output-prediction puzzles (Event Loop + Closures).](#-q15-solve-the-classic-javascript-output-prediction-puzzles-event-loop--closures)
- [🟡 Q16 - How do Promises and `async/await` work?](#-q16-how-do-promises-and-asyncawait-work)
- [🟡 Q17 - What's the difference between `Promise.all`, `Promise.race`, `Promise.allSettled`, `Promise.any`, and `Promise.withResolvers`?](#-q17-whats-the-difference-between-promiseall-promiserace-promiseallsettled-promiseany-and-promisewithresolvers)
- [🟡 Q18 - How does error handling work in synchronous and asynchronous JavaScript?](#-q18-how-does-error-handling-work-in-synchronous-and-asynchronous-javascript)
- [🟡 Q19 - How do you cancel async operations and prevent race conditions in UI fetching?](#-q19-how-do-you-cancel-async-operations-and-prevent-race-conditions-in-ui-fetching)
- [🟡 Q20 - What is prototypal inheritance?](#-q20-what-is-prototypal-inheritance)
- [🟡 Q21 - What is the difference between `prototype` and `__proto__`, and how do ES6 `class`es work under the hood?](#-q21-what-is-the-difference-between-prototype-and-proto-and-how-do-es6-classes-work-under-the-hood)
- [🟡 Q22 - What is the difference between `call`, `apply`, and `bind`?](#-q22-what-is-the-difference-between-call-apply-and-bind)
- [🟡 Q23 - What are property descriptors, getters/setters, and `Symbol`?](#-q23-what-are-property-descriptors-getterssetters-and-symbol)
- [🟡 Q24 - What's the difference between `Object.freeze`, `Object.seal`, and `Object.preventExtensions`?](#-q24-whats-the-difference-between-objectfreeze-objectseal-and-objectpreventextensions)
- [🟡 Q25 - What's the difference between `map`, `filter`, `reduce`, and `forEach`?](#-q25-whats-the-difference-between-map-filter-reduce-and-foreach)
- [🟡 Q26 - What are the modern immutable array methods (ES2023) and `Object.groupBy` / `Map.groupBy` (ES2024)?](#-q26-what-are-the-modern-immutable-array-methods-es2023-and-objectgroupby--mapgroupby-es2024)
- [🟡 Q27 - Why does `0.1 + 0.2 !== 0.3`, and how do `BigInt` and `Math.sumPrecise` (ES2026) help?](#-q27-why-does-01--02--03-and-how-do-bigint-and-mathsumprecise-es2026-help)
- [🟡 Q28 - What's the difference between shallow copy and deep copy?](#-q28-whats-the-difference-between-shallow-copy-and-deep-copy)
- [🟡 Q29 - What is event delegation, and how does event bubbling/capturing work?](#-q29-what-is-event-delegation-and-how-does-event-bubblingcapturing-work)
- [🟡 Q30 - What's the difference between ES Modules (ESM) and CommonJS (CJS)?](#-q30-whats-the-difference-between-es-modules-esm-and-commonjs-cjs)
- [🟡 Q31 - What are `WeakMap`, `WeakSet`, `WeakRef`, and `FinalizationRegistry`?](#-q31-what-are-weakmap-weakset-weakref-and-finalizationregistry)
- [🟡 Q32 - What are Generators, Iterators, and Async Iteration (`for await...of`, `Array.fromAsync`)?](#-q32-what-are-generators-iterators-and-async-iteration-for-awaitof-arrayfromasync)
- [🟡 Q33 - What are Iterator Helpers (ES2025–ES2026), and why do they matter?](#-q33-what-are-iterator-helpers-es2025es2026-and-why-do-they-matter)
- [🟡 Q34 - What are private class fields (`#field`), and how do they differ from convention-based privacy?](#-q34-what-are-private-class-fields-field-and-how-do-they-differ-from-convention-based-privacy)
- [🟡 Q35 - What are the key ES2025 additions (`Set` methods, `Promise.try`, `RegExp.escape`, Import Attributes)?](#-q35-what-are-the-key-es2025-additions-set-methods-promisetry-regexpescape-import-attributes)
- [🟡 Q36 - What are the notable ES2026 additions every JS developer should know?](#-q36-what-are-the-notable-es2026-additions-every-js-developer-should-know)

### 🔴 Advanced (11)

- [🔴 Q37 - How do dynamic `import()`, top-level `await`, and code splitting work?](#-q37-how-do-dynamic-import-top-level-await-and-code-splitting-work)
- [🔴 Q38 - Explain debounce vs throttle (leading, trailing, `maxWait`, and when to use each).](#-q38-explain-debounce-vs-throttle-leading-trailing-maxwait-and-when-to-use-each)
- [🔴 Q39 - What is memoization, and what are its production trade-offs?](#-q39-what-is-memoization-and-what-are-its-production-trade-offs)
- [🔴 Q40 - What is the difference between currying and partial application?](#-q40-what-is-the-difference-between-currying-and-partial-application)
- [🔴 Q41 - How does the V8 Garbage Collector work, what causes memory leaks in SPAs, and how do you debug them?](#-q41-how-does-the-v8-garbage-collector-work-what-causes-memory-leaks-in-spas-and-how-do-you-debug-them)
- [🔴 Q42 - Explain V8 engine internals: Parsing, Ignition, Sparkplug, Maglev, TurboFan, Hidden Classes & Inline Caches.](#-q42-explain-v8-engine-internals-parsing-ignition-sparkplug-maglev-turbofan-hidden-classes--inline-caches)
- [🔴 Q43 - What are `Proxy` and `Reflect` objects?](#-q43-what-are-proxy-and-reflect-objects)
- [🔴 Q44 - How does tree-shaking work at the JS module level, and what breaks it?](#-q44-how-does-tree-shaking-work-at-the-js-module-level-and-what-breaks-it)
- [🔴 Q45 - How do you keep the main thread responsive (Long Tasks, INP, `scheduler.yield()`, Web Workers)?](#-q45-how-do-you-keep-the-main-thread-responsive-long-tasks-inp-scheduleryield-web-workers)
- [🔴 Q46 - What is Explicit Resource Management (`using`, `await using`, `Symbol.dispose`, `DisposableStack`)?](#-q46-what-is-explicit-resource-management-using-await-using-symboldispose-disposablestack)
- [🔴 Q47 - What is the `Temporal` API, and what problems with legacy `Date` does it solve?](#-q47-what-is-the-temporal-api-and-what-problems-with-legacy-date-does-it-solve)

---

## Interview Questions

### 🟢 Q1. What is the difference between `var`, `let`, and `const`?

**Answer:**

|                 | `var`                       | `let`                  | `const`                |
| --------------- | --------------------------- | ---------------------- | ---------------------- |
| Scope           | Function (or global)        | Block                  | Block                  |
| Hoisted         | Yes — initialised to `undefined` | Yes — but uninitialised (TDZ) | Yes — but uninitialised (TDZ) |
| Re-declare in same scope | Yes                | No (SyntaxError)       | No (SyntaxError)       |
| Re-assign       | Yes                         | Yes                    | No (TypeError)         |
| Creates `window` property at top level (classic scripts) | Yes | No | No |
| Fresh binding per loop iteration | No         | Yes                    | Yes (`for...of`)       |

**`const` doesn't mean immutable** — it makes the *binding* constant, not the value. Objects and arrays assigned to `const` can still be mutated; use `Object.freeze()` for (shallow) immutability.

```javascript
const user = { name: "Alice" };
user.name = "Bob"; // ✅ allowed — mutating the object
user = {};          // ❌ TypeError: Assignment to constant variable
```

**Best practice:** default to `const`, use `let` when reassignment is needed, avoid `var`. The per-iteration binding difference is the root of the classic loop + `setTimeout` puzzle (see Q7 and Q15). Hoisting and the TDZ are covered in Q2.

---

### 🟢 Q2. What is hoisting, how does the scope chain work, and what is the Temporal Dead Zone (TDZ)?

**Answer:**
Before running any code in a scope, the engine creates all of that scope's bindings. This is called **hoisting**. Declarations aren't physically moved; their bindings simply exist from the start of the scope:

| Declaration | Hoisted? | Value before the declaration line |
|---|---|---|
| `function foo() {}` | Yes — fully | The whole function (callable early) |
| `var x` | Yes | `undefined` |
| `let` / `const` / `class` | Yes | **Uninitialised** — access throws `ReferenceError` (TDZ) |
| `var f = function () {}` / arrow | Only the `var` | `undefined` → calling it throws `TypeError: f is not a function` |

```javascript
console.log(typeof foo); // 'function' — function declarations are hoisted with their body
console.log(typeof bar); // 'undefined' — only the var is hoisted, not the assignment
console.log(baz);        // ReferenceError: Cannot access 'baz' before initialization (TDZ)

function foo() {}
var bar = function () {};
let baz = 1;
```

**Temporal Dead Zone:** the period from the start of a block until a `let`/`const`/`class` declaration actually runs. Inside it the binding exists (it *shadows* outer variables) but can't be touched. Even `typeof`, which is normally safe, throws:

```javascript
let x = "outer";
{
  console.log(x); // ReferenceError — the inner x is already hoisted and shadows the outer one
  let x = "inner";
}

typeof undeclaredVar; // 'undefined' — safe
typeof y;             // ReferenceError — y is in its TDZ
let y;
```

The same idea shows up in classes: `this` is uninitialised in a derived constructor until `super()` runs, and class declarations can't be used before their line.

**Scope chain (lexical scope):** every function remembers the scope it was **defined** in, not the one it's called from. To resolve a variable, the engine looks in the current scope, then the enclosing one, and so on up to the global scope. Reading an undeclared variable throws `ReferenceError` in both strict and sloppy modes; an accidental global in sloppy mode is created **only on assignment** (`x = 1`), not on variable lookup (see Q12). This lexical lookup is what makes closures possible (Q7).

---

### 🟢 Q3. What is the difference between `==`, `===`, and `Object.is()`?

**Answer:**

- **`===` (strict equality)** — compares value AND type. No type coercion.
- **`==` (loose equality)** — coerces operands to a common type first (IsLooselyEqual algorithm).
- **`Object.is()` (SameValue)** — like `===`, but treats `NaN` as equal to `NaN` and distinguishes `+0` from `-0`.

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

**Always use `===`**. The one common, accepted use of `==` is `x == null`, which checks for `null` **or** `undefined` in one go. `Map`, `Set` and `includes()` use **SameValueZero**: like `Object.is`, except `+0` and `-0` count as equal. That's why `[NaN].includes(NaN)` is `true` while `[NaN].indexOf(NaN)` is `-1`.

---

### 🟢 Q4. What is the difference between `null` and `undefined`?

**Answer:**

- **`undefined`** — the language default: a variable declared but not assigned, a missing function argument, a function with no `return`, or a missing property.
- **`null`** — an intentional "no value", explicitly set by the programmer.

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
- **Default parameters and default destructuring values** apply only for `undefined`, not `null`: `function f(a = 1) {}` → `f(null)` keeps `null`.
- **"Missing" vs "present but undefined":** `{ a: undefined }` *has* the key `a` (`"a" in obj` is `true`), while `{}` doesn't. Use `Object.hasOwn(obj, "a")` or `in` when the difference matters.
- In APIs and forms, `null` usually means "explicitly cleared" and `undefined` means "not provided / not loaded yet". This is useful for PATCH semantics and Angular form resets.

---

### 🟢 Q5. What are truthy/falsy values, and how does type coercion work?

**Answer:**
JavaScript coerces values to `true`/`false` in boolean contexts (`if`, `&&`, `||`, `!`, ternary). There are exactly **eight falsy values**. Everything else is truthy:

```javascript
false, 0, -0, 0n, "", null, undefined, NaN
```

Everything else, including `"0"`, `"false"`, `[]` and `{}`, is **truthy**. A common trap: an empty array or object is truthy even though it "feels" empty, so check `arr.length` or `Object.keys(obj).length` instead.

**Coercion rules worth knowing:**
- `+` concatenates if **either** operand is a string after primitive conversion. `-`, `*`, `/` and `%` always convert to numbers.
```javascript
1 + "1";   // '11'
1 - "1";   // 0
"5" * "2"; // 10
true + 1;  // 2
```
- **Objects → primitives (ToPrimitive):** when an object is used where a primitive is expected, the engine calls `obj[Symbol.toPrimitive](hint)` if it exists. Otherwise it tries `valueOf()` then `toString()` (or the reverse for a `"string"` hint, e.g. template literals).
```javascript
[] + [];   // ''               — both become ''
[] + {};   // '[object Object]'
[1, 2] + 1; // '1,21'
const price = { [Symbol.toPrimitive]: (hint) => (hint === "number" ? 42 : "$42") };
+price;     // 42
`${price}`; // '$42'
```
- **`==` with objects:** the object is converted to a primitive first. This gives the famous `[] == ![]` → `true`: `![]` is `false` → `0`, `[]` → `''` → `0`, so `0 == 0`.
- `null`/`undefined` only loosely equal each other (`null == 0` is `false`), but in relational comparisons `null` becomes `0` (`null >= 0` is `true`). That inconsistency is exactly why `===` is preferred.
- For explicit conversion use `Number()`, `String()`, `Boolean()` / `!!`. `parseInt("08px")` parses a prefix (`8`), while `Number("08px")` is `NaN`.

---

### 🟢 Q6. How do you reliably check a value's type in JavaScript?

**Answer:**
No single operator covers every case — you pick based on what you're checking:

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
- Use `typeof` for primitives and functions. Never trust it for `null` or arrays.
- Check `null` with `x === null`. Check "null or undefined" with `x == null`.
- Use `Array.isArray()` for arrays and `Error.isError()` for errors. Both work across realms, where `instanceof` breaks.
- `Object.prototype.toString.call(x)` is the robust fallback for built-ins (Date, RegExp, Map, Set). It's what utility libraries use internally. Classes can customise it via `Symbol.toStringTag`.
- **Plain object check (cross-realm safe):** `const isPlainObject = (x) => { if (x === null || typeof x !== "object") return false; const proto = Object.getPrototypeOf(x); return proto === null || Object.getPrototypeOf(proto) === null; };`

---

### 🟢 Q7. What are closures?

**Answer:**
A closure is a function bundled with references to the **variables of the scope it was created in**. It keeps access to them even after that outer function has returned.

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

Closures capture **variables (live bindings), not values**. If the variable changes later, the closure sees the new value.

**The classic interview puzzle — closures in loops:**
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

**Use cases:** data privacy and the module pattern, factories, memoization caches (Q39), partial application and currying (Q40), event handlers and callbacks that remember state, debounce/throttle timers (Q38).

**Pitfall:** a closure keeps its captured variables alive as long as the closure itself is reachable. A long-lived listener that closes over a large object or a DOM node is a classic memory leak (Q41).

---

### 🟢 Q8. How do arrow functions differ from regular functions?

**Answer:**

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

**When NOT to use arrows:** as object methods that need `this` (`const obj = { n: 1, get: () => this.n }` doesn't see `obj`), as prototype methods, as constructors, or as DOM handlers where you want `this === event.currentTarget`.

---

### 🟢 Q9. How is `this` determined in JavaScript?

**Answer:**
For regular functions, `this` depends on **how the function is called** (the call-site), not where it's defined. Four rules, from **highest to lowest precedence**:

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

**Precedence:** `new` > explicit (`bind`/`call`/`apply`) > implicit (method call) > default.

**The classic gotcha — losing `this` when detaching a method:**
```javascript
"use strict";
const obj = { name: "Alice", show() { console.log(this.name); } };
const detached = obj.show;
detached(); // TypeError: Cannot read properties of undefined (strict mode)
            // in sloppy mode `this` is window → logs window.name (usually "")
```
The same thing happens when you pass a method as a callback: `btn.addEventListener("click", obj.show)` or `setTimeout(obj.show)`. The function is called without its object. Fixes: `obj.show.bind(obj)`, wrap it in an arrow `() => obj.show()`, or define the method as an arrow class field.

**Special cases:**
- **Arrow functions** skip all four rules. They use `this` from the enclosing scope (Q8).
- **DOM event handlers** (regular functions) get `this === event.currentTarget`.
- **Timer callbacks** in browsers get `this === window`.
- **ES modules and class bodies** are strict, so default binding gives `undefined`. Top-level `this` in a module is `undefined`.

---

### 🟢 Q10. What are destructuring and the spread/rest operators?

**Answer:**
**Destructuring** unpacks values from arrays or objects into variables:
```javascript
const [first, , third = 0] = [10, 20];        // skip items; default applies only for undefined
const { name, age = 18 } = { name: "Alice" }; // age falls back to 18
const { name: userName } = { name: "Alice" }; // rename → userName
const { address: { city } = {} } = user;      // nested, with a safe default
[a, b] = [b, a];                              // swap without a temp variable

function greet({ name, age } = {}) { return `${name}, ${age}`; } // destructure params
```

**Spread (`...`)** expands an iterable or object into individual elements:
```javascript
const copy = [...arr, 4];                     // shallow copy + append
const merged = { ...defaults, ...overrides }; // later keys win
Math.max(...nums);                            // array → arguments
[..."héllo"];                                 // strings are iterable → characters (code points)
```

**Rest (`...`)** is the opposite: it gathers the remaining elements:
```javascript
function sum(...nums) { return nums.reduce((a, b) => a + b, 0); }
const [head, ...tail] = [1, 2, 3, 4];  // head = 1, tail = [2, 3, 4]
const { id, ...otherFields } = user;   // omit `id` immutably
```

**Same `...`, opposite direction.** In a pattern (left side or parameters) it's **rest** and gathers. In a value position it's **spread** and expands.

**Gotchas:** object spread is **shallow** (Q28). It copies only own enumerable properties, so getters run and their values are copied, and the prototype is lost. Array spread needs an **iterable**: `[...{}]` throws, but `{ ...[1, 2] }` works and gives `{0: 1, 1: 2}`.

---

### 🟢 Q11. What do optional chaining (`?.`), nullish coalescing (`??`), and logical assignment operators do?

**Answer:**
**Optional chaining (`?.`, ES2020)** returns `undefined` instead of throwing when the value before it is `null` or `undefined`:
```javascript
const city = user?.address?.city; // undefined instead of "Cannot read properties of undefined"
user?.greet?.();                  // call only if user and greet exist
arr?.[0];                         // safe index access
```

**Nullish coalescing (`??`, ES2020)** falls back **only for `null`/`undefined`**. `||` falls back for *any* falsy value:
```javascript
const count = data.count ?? 10;  // keeps 0
const count2 = data.count || 10; // replaces a legitimate 0 with 10 — a classic bug
```

**Logical assignment operators (ES2021):**
```javascript
options.timeout ??= 5000; // assign only if null/undefined
user.name ||= "Anonymous"; // assign if falsy
cache.enabled &&= isOnline(); // assign only if currently truthy
(groups[key] ??= []).push(item); // "initialize on first use" idiom
```
They short-circuit: the right side is evaluated, and the assignment (including a setter) happens, only when needed.

**Gotchas:**
- Overusing `?.` hides real bugs. Only use it where the value can legitimately be missing.
- You can't mix `??` with `||`/`&&` without parentheses: `a || b ?? c` is a SyntaxError.
- `?.` can't be used on the left side of an assignment: `user?.name = "x"` is a SyntaxError.

```javascript
const displayName = user?.profile?.name ?? "Anonymous"; // the common combo
```

---

### 🟢 Q12. What is strict mode, and what does it change?

**Answer:**
Strict mode (`"use strict"`, ES5) is a restricted version of JavaScript. It turns silent mistakes into errors and removes confusing features. **ES modules and `class` bodies are always strict**, so most modern code (Angular, React, Vite, TypeScript output as ESM) already runs in strict mode.

| Behaviour | Sloppy mode | Strict mode |
|---|---|---|
| Assigning to an undeclared variable | Creates an accidental global | `ReferenceError` |
| `this` in a plain function call | `globalThis` | `undefined` |
| Writing to a read-only / getter-only property, or to a frozen object | Fails silently | `TypeError` |
| Deleting a non-configurable property | Returns `false` | `TypeError` |
| Duplicate parameter names | Allowed | `SyntaxError` |
| `with` statement, legacy octal `010` | Allowed | `SyntaxError` |
| `arguments` | Mirrors parameter changes | Not linked to parameters |
| `eval` | Can create variables in the outer scope | Gets its own scope |

```javascript
"use strict";
mistypedVariable = 17; // ReferenceError instead of a silent global
Object.freeze(config).debug = true; // TypeError instead of silently ignoring the write
```

**Why interviewers ask:** many "why does `this` / `freeze` / assignment behave like that?" questions have two answers depending on the mode. Knowing that modules are strict by default explains, for example, why top-level `this` is `undefined` in a module.

---

### 🟢 Q13. When should you use `Map`/`Set` instead of plain objects and arrays?

**Answer:**

| | Plain `Object` | `Map` |
|---|---|---|
| Key types | Strings and Symbols (others are converted to strings: `obj[1]` → `"1"`, objects → `"[object Object]"`) | **Any** value (objects, functions, `NaN`) |
| Order | Integer-like keys first (ascending), then insertion order | Pure insertion order |
| Size | `Object.keys(obj).length` (O(n)) | `map.size` (O(1)) |
| Iteration | `Object.entries()` / `for...in` (includes inherited enumerable keys) | Directly iterable (`for...of`, `.forEach`) |
| Prototype collisions | Inherited keys like `"constructor"` / `"__proto__"` can clash (use `Object.create(null)`) | None |
| Frequent add/delete | Can push objects into slow "dictionary mode" | Optimised for it |
| JSON | Native | Needs conversion: `Object.fromEntries(map)` |

```javascript
const visits = new Map();
const el = document.querySelector("#btn");
visits.set(el, 1);           // DOM node as a key — impossible with plain objects
visits.get(el);              // 1

const tags = new Set(["js", "css", "js"]); // { 'js', 'css' } — unique values
tags.has("js");              // O(1) vs array.includes() O(n)
const unique = [...new Set(arr)]; // dedupe idiom

// ES2025 set algebra (see Q35)
new Set([1, 2, 3]).intersection(new Set([2, 3, 4])); // Set {2, 3}
```

**Rules of thumb:**
- **Plain object** for fixed-shape records, configs, and anything you'll serialise to JSON.
- **`Map`** for dynamic keyed collections, non-string keys, or frequent inserts and deletes (caches, lookups by ID).
- **`Set`** for uniqueness and fast membership checks.
- **`WeakMap`/`WeakSet`** when keys are objects whose lifetime you don't own, e.g. metadata per DOM node (Q31).

---

### 🟡 Q14. Explain the JavaScript Event Loop.

**Answer:**
JavaScript executes on a single main thread, while the host environment (browser or Node.js) handles async I/O, timers, and events concurrently. The **Event Loop** coordinates when callbacks run:

1. **Call Stack** — executes synchronous code in LIFO order.
2. **Host / Web APIs** — timers (`setTimeout`), network (`fetch`), DOM events, `AbortSignal`, etc. run outside the JS engine and queue callbacks when done.
3. **Task Queue (Macrotask Queue)** — `setTimeout`, `setInterval`, DOM events, `MessageChannel`, I/O callbacks. The loop pulls **one** task per turn.
4. **Microtask Queue** — Promise callbacks (`.then`/`.catch`/`.finally`, `await` continuations), `queueMicrotask()`, `MutationObserver`. **Drained completely** after the call stack empties (and after every task), including any *new* microtasks queued while draining.
5. **Rendering step (not a macrotask)** — when the browser decides it's time to paint (roughly every ~16.6ms on a 60Hz display, or when dirty), it runs `requestAnimationFrame` callbacks, then **Style → Layout → Paint → Composite**. It does *not* render after every single task.

**Cycle order:**
`Run 1 Task (sync call stack)` → `Drain ALL Microtasks` → `(If frame due) rAF → Style/Layout/Paint` → `Next Task`

```javascript
console.log("1: sync");

setTimeout(() => console.log("5: macrotask"), 0);

requestAnimationFrame(() => console.log("4: rAF (before next paint)"));

Promise.resolve().then(() => console.log("3: microtask"));

console.log("2: sync");
// Typical output: 1, 2, 3, then 4 and 5 (4 vs 5 order depends on frame timing)
```

**Senior gotcha — microtask starvation:** because the microtask queue must drain *completely* before the browser can paint or handle user clicks, a recursive `queueMicrotask` / resolved-Promise loop freezes the UI completely, whereas recursive `setTimeout` yields back to the event loop between turns.

---

### 🟡 Q15. Solve the classic JavaScript output-prediction puzzles (Event Loop + Closures).

**Answer:**
Output-prediction snippets are one of the most common senior screening rounds because they test whether you actually trace execution rather than reciting definitions.

#### Puzzle 1: `async/await` + Promises + `setTimeout`
```javascript
console.log("A");

setTimeout(() => console.log("B"), 0);

async function fn() {
  console.log("C");
  await Promise.resolve();
  console.log("D");
}

fn();

new Promise((resolve) => {
  console.log("E");
  resolve();
}).then(() => console.log("F"));

console.log("G");
```
**Output:** `A, C, E, G, D, F, B`

**Why:**
1. `A` logs synchronously.
2. `setTimeout` schedules `B` in the **macrotask** queue.
3. Calling `fn()` runs its body **synchronously up to the first `await`** → logs `C`. The `await` wraps the rest of `fn` (`console.log("D")`) in a `.then()` → queues `D` as microtask #1.
4. The `new Promise(executor)` callback runs **synchronously** → logs `E`, resolves immediately, and `.then()` queues `F` as microtask #2.
5. `G` logs synchronously. Call stack is now empty.
6. Microtasks drain in FIFO order → `D`, then `F`.
7. Next macrotask runs → `B`.

#### Puzzle 2: Promise `.then` / `.catch` / `.finally` chaining (`return` vs `throw`)
```javascript
Promise.resolve(1)
  .then((x) => {
    console.log(x);
    throw new Error("boom");
  })
  .then((x) => console.log("skipped:", x))
  .catch((err) => {
    console.log("caught:", err.message);
    return 2;
  })
  .finally(() => {
    console.log("finally");
    return 99;
  })
  .then((x) => console.log("after:", x));
```
**Output:** `1`, `caught: boom`, `finally`, `after: 2`

**Why:**
1. The first `.then` logs `1` and throws, rejecting the chain — the next `.then` is skipped until a rejection handler is found.
2. `.catch` logs `caught: boom` and **returns `2`**, which **recovers** the chain to a fulfilled state with value `2` (to keep it rejected, you must re-`throw`).
3. `.finally` logs `finally` and its normal return value (`99`) is **ignored**, passing `2` through unchanged (only throwing or returning a rejected promise in `.finally` overrides the outcome).
4. The final `.then` receives `2` and logs `after: 2`.

---

### 🟡 Q16. How do Promises and `async/await` work?

**Answer:**
A `Promise` represents the eventual result of an async operation. It starts **pending** and transitions **at most once** to either **fulfilled** (with a value) or **rejected** (with a reason) — once settled, it is immutable.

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

**Key mechanics interviewers probe:**
- **`async` functions always return a Promise** — returning a plain value wraps it in `Promise.resolve(value)`; throwing wraps it in `Promise.reject(err)`.
- **`await` suspends only the current `async` function**, not the main thread; the rest of the function resumes as a microtask once the awaited value settles.
- **Accidental sequential waterfall (common bug):**
```javascript
// ❌ Sequential: waits for user before even starting posts (~2x latency)
const user = await fetchUser();
const posts = await fetchPosts();

// ✅ Concurrent: both requests start immediately
const [user2, posts2] = await Promise.all([fetchUser(), fetchPosts()]);
```
- **`return await` inside `try/catch`:** `return promise` inside a `try` block bypasses the `catch` if `promise` rejects; `return await promise` keeps the rejection inside the `try/catch` (and gives cleaner async stack traces).

---

### 🟡 Q17. What's the difference between `Promise.all`, `Promise.race`, `Promise.allSettled`, `Promise.any`, and `Promise.withResolvers`?

**Answer:**
The four combinators take an **iterable** of promises (or plain values) and return a single Promise:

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

// Timeout pattern via Promise.race (for fetch, prefer AbortSignal.timeout — Q19)
const data = await Promise.race([
  fetch("/api/data"),
  new Promise((_, rej) => setTimeout(() => rej(new Error("Timeout")), 5000)),
]);

// Redundant mirrors: first success wins, individual failures ignored
const fastest = await Promise.any([fetchCDN1(), fetchCDN2(), fetchCDN3()]);
```

**Important caveat:** none of these *cancel* the losing promises — in-flight `fetch` calls keep running unless you abort them with an `AbortController` (Q19).

**`Promise.withResolvers()` (ES2024):** exposes `promise`, `resolve`, and `reject` without the awkward `let resolve; const p = new Promise(r => { resolve = r; })` boilerplate:
```javascript
const { promise, resolve, reject } = Promise.withResolvers();
// Useful for deferreds, event-to-promise bridges, and stream controllers
```

---

### 🟡 Q18. How does error handling work in synchronous and asynchronous JavaScript?

**Answer:**
Synchronous `try/catch` only catches exceptions thrown **within the current call stack**. It does **not** catch errors inside callbacks (`setTimeout`) or un-awaited Promises:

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
1. **`Error.cause` (ES2022):** chain errors across layers (`new Error("msg", { cause: err })`) instead of losing the original stack trace.
2. **Checking unknown caught values — `Error.isError()` (ES2026):** in JS, *anything* can be thrown (`throw "oops"`). Historically `err instanceof Error` failed across iframes/realms; `Error.isError(err)` checks reliably across realms (like `Array.isArray`).
3. **Custom error classes:** subclass `Error` to carry structured metadata (e.g., `statusCode`, `retryable`) so callers can branch cleanly:
```javascript
class HttpError extends Error {
  constructor(status, message, options) {
    super(message, options);
    this.name = "HttpError";
    this.status = status;
  }
}
```
4. **Global safety nets:** always monitor `window.addEventListener("unhandledrejection", ...)` (and `process.on("unhandledRejection", ...)` in Node). In modern Node.js, an unhandled rejection crashes the process by default.

---

### 🟡 Q19. How do you cancel async operations and prevent race conditions in UI fetching?

**Answer:**
A classic frontend bug: the user types `"a"`, then `"ab"`. Request #1 (`"a"`) is slower than Request #2 (`"ab"`), so #1 resolves *last* and overwrites the UI with stale results.

**Two complementary fixes:**

#### 1. `AbortController` — cancels the previous request at the network level
```javascript
let controller;

async function search(query) {
  controller?.abort(); // cancel any in-flight request
  controller = new AbortController();

  try {
    const res = await fetch(`/api/search?q=${encodeURIComponent(query)}`, {
      signal: controller.signal,
    });
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    renderResults(await res.json());
  } catch (err) {
    if (err.name === "AbortError") return; // expected cancellation — ignore
    showError(err);
  }
}
```

#### 2. Modern `AbortSignal` combinators (supported across modern browsers & Node 20+)
- **`AbortSignal.timeout(ms)`** — automatically aborts after `ms` without manual `setTimeout` cleanup (rejects with `err.name === "TimeoutError"`, not `"AbortError"`).
- **`AbortSignal.any([signal1, signal2])`** — aborts as soon as *any* input signal aborts (e.g. combine user cancel + 5s timeout):
```javascript
const res = await fetch(url, {
  signal: AbortSignal.any([controller.signal, AbortSignal.timeout(5000)]),
});
```
- **Event listener cleanup:** pass `{ signal: controller.signal }` to `addEventListener` to tear down many listeners with one `controller.abort()` call (Q29).

#### 3. Sequence token / `ignore` flag (when an API doesn't support `AbortSignal`)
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

### 🟡 Q20. What is prototypal inheritance?

**Answer:**
Every JavaScript object has an internal `[[Prototype]]` link (readable via `Object.getPrototypeOf(obj)`). When you access a property not found directly on the object, the engine walks up the **prototype chain** until it finds the property or reaches `null` (which returns `undefined`).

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

**Key properties of JS prototypes:**
- **Live delegation, not copying:** adding or changing a method on `animal` is immediately visible on `dog`.
- **Writes shadow, they don't mutate the prototype:** setting `dog.breathe = ...` creates an own property on `dog` and leaves `animal.breathe` untouched — unless the inherited property on the prototype is a **setter** (which runs) or a **non-writable data property** (`writable: false`, which silently fails in sloppy mode and throws `TypeError` in strict mode).
- **Null-prototype dictionaries:** `Object.create(null)` creates an object with *no* prototype chain — immune to prototype pollution and key collisions like `"toString"` or `"constructor"`.
- **`hasOwn` vs `in`:** `"breathe" in dog` checks the whole chain (`true`); `Object.hasOwn(dog, "breathe")` (ES2022, safer than `dog.hasOwnProperty(...)`) checks own properties only (`false`).

---

### 🟡 Q21. What is the difference between `prototype` and `__proto__`, and how do ES6 `class`es work under the hood?

**Answer:**
- **`[[Prototype]]` / `__proto__`** — exists on **every object**; it's the live link to the object it inherits from. Prefer `Object.getPrototypeOf(obj)` over the legacy `__proto__` accessor (and avoid `Object.setPrototypeOf` in hot paths — it breaks V8 inline caches).
- **`.prototype`** — a regular property on **constructor functions and classes**; it's the object that becomes the `[[Prototype]]` of instances created with `new`.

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

**How `class` differs from an ES5 constructor function (not *pure* sugar):**
1. Always runs in **strict mode**.
2. Not hoisted out of its TDZ — you can't instantiate a class before its declaration.
3. Calling a class without `new` throws a `TypeError`.
4. Prototype methods are **non-enumerable** (don't show up in `for...in`).
5. Supports native `#private` fields/methods (Q34), `super`, `static` initialization blocks (`static { ... }`), and subclassing built-ins like `Array` and `Error`.

**Inheritance vs composition:** in frontend codebases, prefer composition (small functions, mixins, dependency injection) over deep `extends` hierarchies — deep chains couple subclasses tightly to parent internals.

---

### 🟡 Q22. What is the difference between `call`, `apply`, and `bind`?

**Answer:**
All three explicitly set the `this` context of a regular function (they have **no effect** on arrow functions' `this`):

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

**Mnemonic:** `call` = **c**omma-separated, `apply` = **a**rray, `bind` = returns a **b**ound function (doesn't invoke yet).

**Nuances interviewers check:**
- **Hard binding:** a function returned by `.bind()` cannot be re-bound with another `.bind()` or `.call()` — only calling it with `new` overrides the bound `this`.
- **With spread syntax (`fn.call(ctx, ...args)`),** `apply` is rarely needed today except when forwarding an array-like or writing generic wrappers (`fn.apply(this, args)`).
- See [P11 in JavaScript-Coding-Problems.md](JavaScript-Coding-Problems.md) for implementing `Function.prototype.bind` from scratch.

---

### 🟡 Q23. What are property descriptors, getters/setters, and `Symbol`?

**Answer:**

#### 1. Property descriptors
Every own property has metadata attributes configurable via `Object.defineProperty` / `Object.getOwnPropertyDescriptor`:
- **Data descriptor:** `value`, `writable` (can change value?), `enumerable` (appears in `Object.keys` / `for...in` / spread?), `configurable` (can delete or change descriptor?).
- **Accessor descriptor:** `get`, `set`, `enumerable`, `configurable` (cannot combine `value`/`writable` with `get`/`set`).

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
*(Note: properties defined via `Object.defineProperty` default to `false` for `writable`, `enumerable`, and `configurable`, unlike normal assignment where they default to `true`.)*

#### 2. `Symbol`
A primitive type that guarantees a **unique** property key (even with the same description: `Symbol("id") !== Symbol("id")`). Symbol-keyed properties are skipped by `for...in`, `Object.keys()`, and `JSON.stringify()` (inspect them with `Object.getOwnPropertySymbols()` or `Reflect.ownKeys()`).

- **Global registry:** `Symbol.for("app.id")` shares a symbol across realms/iframes.
- **Well-known symbols** hook into JS language protocols:
  - `Symbol.iterator` / `Symbol.asyncIterator` — custom `for...of` / `for await...of`
  - `Symbol.toPrimitive` — custom type coercion (Q5)
  - `Symbol.toStringTag` — custom `Object.prototype.toString.call(x)` tag
  - `Symbol.hasInstance` — custom `instanceof` behaviour
  - `Symbol.dispose` / `Symbol.asyncDispose` — `using` / `await using` cleanup (Q46)

---

### 🟡 Q24. What's the difference between `Object.freeze`, `Object.seal`, and `Object.preventExtensions`?

**Answer:**
Three progressively stricter levels of object mutability restriction (all implemented by changing property descriptors and the object's internal `[[Extensible]]` flag):

| | Add new properties | Delete properties | Modify existing values | Reconfigure descriptors |
|---|---|---|---|---|
| `Object.preventExtensions()` | ❌ No | ✅ Yes | ✅ Yes | ✅ Yes |
| `Object.seal()` | ❌ No | ❌ No | ✅ Yes | ❌ No |
| `Object.freeze()` | ❌ No | ❌ No | ❌ No | ❌ No |

```javascript
const frozen = Object.freeze({ name: "Alice", address: { city: "NYC" } });
frozen.name = "Bob";          // TypeError in strict mode (silently ignored in sloppy mode)
frozen.address.city = "LA";   // ✅ works! — freeze is SHALLOW
```

**Key gotchas:**
- **All three are shallow** — nested objects/arrays remain mutable unless you freeze recursively.
- **Irreversible** — once an object is frozen/sealed/non-extensible, it cannot be unfrozen.
- **Checking state:** `Object.isFrozen()`, `Object.isSealed()`, `Object.isExtensible()`.
- For immutable state updates in real apps, prefer structural sharing (spread updates, Immer, or immutable array methods — Q26) rather than deep-freezing large trees.

---

### 🟡 Q25. What's the difference between `map`, `filter`, `reduce`, and `forEach`?

**Answer:**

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

**Traps interviewers check:**
- **`forEach` can't `break` and doesn't `await`:** `return` inside `forEach` only skips the current callback (like `continue`), and passing an `async` callback fires all iterations concurrently without awaiting them. Use `for...of` for early exit or sequential `await`.
- **Avoid O(n²) spread inside `reduce`:** `arr.reduce((acc, x) => [...acc, x * 2], [])` copies the accumulator on every iteration — mutate the fresh `acc` (`acc.push(...)`) or just use `.map()`.
- **Mutating vs non-mutating:** `map`, `filter`, `reduce`, and `forEach` don't mutate the array. Classic mutators (`sort`, `reverse`, `splice`, `push`, `pop`) *do* mutate in place — use the ES2023 immutable equivalents (Q26) when working with state.

---

### 🟡 Q26. What are the modern immutable array methods (ES2023) and `Object.groupBy` / `Map.groupBy` (ES2024)?

**Answer:**
Historically, `sort()`, `reverse()`, and `splice()` mutated arrays in place — a notorious source of bugs in React/Angular/Redux state updates where you had to write `[...arr].sort(...)`.

#### Change Array by Copy (ES2023 — Baseline Widely Available)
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

#### Native Grouping (ES2024)
- **`Object.groupBy(iterable, callback)`** — returns a **null-prototype** object (`Object.create(null)`) mapping string/symbol keys to arrays of elements.
- **`Map.groupBy(iterable, callback)`** — returns a `Map`, useful when keys are objects, numbers, or booleans.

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

### 🟡 Q27. Why does `0.1 + 0.2 !== 0.3`, and how do `BigInt` and `Math.sumPrecise` (ES2026) help?

**Answer:**
JavaScript `number` is an **IEEE 754 64-bit binary floating-point** value (`double`). Just as `1/3` repeats forever in base 10 (`0.333...`), `0.1` and `0.2` repeat forever in binary, so their sum rounds to `0.30000000000000004`.

```javascript
0.1 + 0.2 === 0.3;                           // false (0.30000000000000004)
Math.abs(0.1 + 0.2 - 0.3) < Number.EPSILON;  // true (tolerance comparison)

// Money best practice: store integer minor units (cents)
const totalCents = 10 + 20; // 30 ($0.30) — exact integer arithmetic
```

**Safe integer limits & `BigInt`:**
- IEEE 754 gives 53 bits of significand, so exact integers stop at `Number.MAX_SAFE_INTEGER` (`2**53 - 1` = `9_007_199_254_740_991`). Beyond that, precision silently drops (`9007199254740992 === 9007199254740993` is `true` — a real bug with 64-bit Snowflake IDs in JSON!).
- **`BigInt` (`123n`)** represents arbitrary-precision integers. Gotchas: you can't mix `BigInt` and `number` in arithmetic (`1n + 1` throws `TypeError`), `JSON.stringify(1n)` throws unless you provide a replacer, and division truncates toward zero (`5n / 2n === 2n`).

**`Math.sumPrecise(iterable)` (ES2026):**
Naive summation (`arr.reduce((a, b) => a + b, 0)`) accumulates rounding error (especially when adding small numbers to a huge running total). `Math.sumPrecise()` uses compensated summation to return the **exact** IEEE 754 rounded sum:
```javascript
[1e20, 0.1, -1e20].reduce((a, b) => a + b, 0); // 0   ❌ precision wiped out!
Math.sumPrecise([1e20, 0.1, -1e20]);           // 0.1 ✅ accurate
```

---

### 🟡 Q28. What's the difference between shallow copy and deep copy?

**Answer:**
- **Shallow copy** duplicates only the top level — nested objects and arrays are still shared by reference (`{ ...obj }`, `[...arr]`, `Object.assign({}, obj)`, `arr.slice()`).
- **Deep copy** recursively duplicates every nested level so mutations never leak back to the original.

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
| `JSON.parse(JSON.stringify(obj))` | ❌ Throws | ❌ Drops `undefined`, `Symbol`, `Map`/`Set`; `Date` → string; throws on `BigInt` | ❌ Drops functions & prototype |
| **`structuredClone(obj)`** (native) | ✅ Yes | ✅ Yes | ❌ Throws `DataCloneError` on functions & DOM nodes; drops prototype |
| Custom recursive `deepClone` | ✅ With `WeakMap` | Only what you implement | Up to your implementation |

**Best practice:** use shallow copy when updating top-level fields; use **`structuredClone()`** as the default for deep cloning plain data/state snapshots; use a custom `WeakMap`-backed clone only when you need to preserve prototypes or handle special cases (see [P26 in JavaScript-Coding-Problems.md](JavaScript-Coding-Problems.md)).

---

### 🟡 Q29. What is event delegation, and how does event bubbling/capturing work?

**Answer:**
DOM events propagate in three phases: **capturing** (`window` → target), **target** (on the element itself), and **bubbling** (target → `window`, the default for `addEventListener`).

**Event delegation** attaches **one** listener to a common ancestor instead of one per child, then inspects `event.target`:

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

**Key details interviewers ask about:**
- **`event.target` vs `event.currentTarget`:** `target` is the deepest element actually clicked (e.g., a `<span>` inside a `<button>`); `currentTarget` is the element the listener is attached to (`.list`). That's why `e.target.closest(...)` is safer than `e.target.matches(...)`.
- **Events that do NOT bubble:** `focus`, `blur`, `mouseenter`, `mouseleave`, `load`, `scroll`. For delegation, use `focusin`/`focusout` (which bubble) or listen in the **capture phase** (`{ capture: true }`).
- **`stopPropagation()` vs `stopImmediatePropagation()` vs `preventDefault()`:**
  - `stopPropagation()` stops the event from continuing up/down the tree; other listeners on the *same* element still run.
  - `stopImmediatePropagation()` stops propagation **and** cancels remaining listeners on the same element.
  - `preventDefault()` cancels the browser's default action (e.g., link navigation, form submit) without stopping propagation.
- **Useful `addEventListener` options:** `{ passive: true }` (promises not to call `preventDefault()`, letting the browser scroll smoothly without waiting for JS), `{ once: true }` (auto-removes after firing), `{ signal }` (clean teardown via `AbortController`).

---

### 🟡 Q30. What's the difference between ES Modules (ESM) and CommonJS (CJS)?

**Answer:**

| | CommonJS (`require` / `module.exports`) | ES Modules (`import` / `export`) |
|---|---|---|
| Resolution & loading | Synchronous, at runtime | Asynchronous-capable, parsed & linked **before** execution |
| Structure | Dynamic (`require(cond ? "a" : "b")`) | **Static** top-level imports/exports (plus dynamic `import()` — Q37) |
| Bindings | Value copies of exported properties | **Live read-only bindings** to the exporting module's variables |
| Tree-shaking | Very limited (dynamic by nature) | First-class static dead-code elimination (Q44) |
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

**Node.js interop (modern):**
- ESM can always `import` CJS (the CJS `module.exports` becomes the default export; Node also heuristically detects named exports).
- Since **Node 20.19+ and 22.12+**, CJS can synchronously `require()` ESM graphs natively without flags (as long as the ESM graph doesn't use top-level `await`).

---

### 🟡 Q31. What are `WeakMap`, `WeakSet`, `WeakRef`, and `FinalizationRegistry`?

**Answer:**
Weak collections hold **weak references** — they do *not* prevent an object from being garbage-collected once nothing else references it:

- **`WeakMap`** — keys must be **objects or non-registered Symbols** (since ES2023; not `Symbol.for(...)`). When a key becomes unreachable elsewhere, its entry is automatically eligible for GC. Not iterable (no `.size`, no `for...of`), because GC timing is non-deterministic.
- **`WeakSet`** — stores objects or non-registered Symbols weakly (great for marking "visited" or "branded" instances without leaking them).
- **`WeakRef` & `FinalizationRegistry` (ES2021)** — `new WeakRef(obj)` lets you hold a weak reference to an object directly (`ref.deref()` returns the object or `undefined` if collected). `FinalizationRegistry` schedules a cleanup callback *after* a registered target is collected.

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

**Important caveat:** removing a DOM element from the document alone is *not* enough for GC if another closure, array, or listener still holds a reference to it. Also, avoid relying on `FinalizationRegistry` for critical cleanup (file handles, locks) — GC is never guaranteed to run promptly; use `using` / Explicit Resource Management (Q46) for deterministic cleanup.

---

### 🟡 Q32. What are Generators, Iterators, and Async Iteration (`for await...of`, `Array.fromAsync`)?

**Answer:**
- **Iterator protocol:** an object with a `.next()` method returning `{ value, done }`.
- **Iterable protocol:** an object with a `[Symbol.iterator]()` method returning an iterator (enabling `for...of`, spread `...`, destructuring).
- **Generator (`function*`):** a function that returns a lazy iterator, pausing at each `yield` and resuming on `.next()`.

```javascript
function* range(start, end, step = 1) {
  for (let i = start; i < end; i += step) {
    yield i;
  }
}

for (const n of range(0, 10, 2)) console.log(n); // 0, 2, 4, 6, 8
```

#### Async Generators & `for await...of`
When each item arrives asynchronously (paginated APIs, streams, WebSocket chunks), use `async function*` and `for await...of`:

```javascript
async function* fetchPages(url) {
  let next = url;
  while (next) {
    const res = await fetch(next);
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

**Practical use cases:** lazy infinite sequences, paginated data streaming, custom tree/graph traversals, and chaining with **Iterator Helpers** (Q33) without allocating intermediate arrays.

---

### 🟡 Q33. What are Iterator Helpers (ES2025–ES2026), and why do they matter?

**Answer:**
Historically, calling `.map()` or `.filter()` on a `Map`, `Set`, or generator forced you to spread it into an array first (`[...set].filter(...).map(...)`), allocating intermediate arrays and eagerly consuming the entire sequence (which crashes on infinite generators).

**Iterator Helpers (ES2025)** add lazy transformation and consumption methods directly onto `Iterator.prototype`:
- **Lazy (return a new Iterator):** `.map(fn)`, `.filter(fn)`, `.flatMap(fn)`, `.take(n)`, `.drop(n)`
- **Eager consumers:** `.toArray()`, `.forEach(fn)`, `.reduce(fn, init)`, `.some(fn)`, `.every(fn)`, `.find(fn)`
- **Factory / combinator:** `Iterator.from(iterable)` (ES2025) and **`Iterator.concat(...iterables)`** (ES2026).

```javascript
function* naturals() {
  let n = 1;
  while (true) yield n++;
}

// Zero intermediate arrays, works on an INFINITE generator!
const firstFiveEvenSquares = naturals()
  .filter((n) => n % 2 === 0)
  .map((n) => n * n)
  .take(5)
  .toArray();
// [4, 16, 36, 64, 100]

// Works directly on Map/Set iterators too
const activeEmails = usersMap
  .values()
  .filter((u) => u.active)
  .map((u) => u.email)
  .toArray();

// ES2026: lazily concatenate multiple iterables without copying
const combined = Iterator.concat([1, 2], new Set([3, 4])).toArray(); // [1, 2, 3, 4]
```

**Why interviewers like this:** it shows you understand lazy vs eager evaluation, memory pressure in large pipelines, and modern JS beyond ES6.

---

### 🟡 Q34. What are private class fields (`#field`), and how do they differ from convention-based privacy?

**Answer:**
Private class fields and methods (`#field`, ES2022) provide **engine-enforced encapsulation**, unlike the `_field` naming convention (which is only a hint) or TypeScript's `private` keyword (which is erased at compile time).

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

**Trade-offs & gotchas to mention:**
1. **Parse-time error:** referencing `obj.#field` outside the class body is an **early `SyntaxError`**, not a runtime `TypeError`.
2. **Hidden from reflection:** private fields don't appear in `Object.keys()`, `Object.getOwnPropertyNames()`, `JSON.stringify()`, or object spread `{ ...acc }`.
3. **`Proxy` pitfall:** private fields live in internal slots bound to the *target* object, not the `Proxy`. Calling a method on a proxied instance (`proxy.deposit(10)`) throws `TypeError: Cannot read private member #balance` unless the `Proxy`'s `get` trap binds methods to `target` (Q43).

---

### 🟡 Q35. What are the key ES2025 additions (`Set` methods, `Promise.try`, `RegExp.escape`, Import Attributes)?

**Answer:**

#### 1. Native `Set` methods (mathematical set operations)
No more manual loops or spreads for set algebra — and they accept any set-like object:
```javascript
const a = new Set([1, 2, 3]);
const b = new Set([3, 4, 5]);

a.union(b);               // Set {1, 2, 3, 4, 5}
a.intersection(b);        // Set {3}
a.difference(b);          // Set {1, 2}
a.symmetricDifference(b); // Set {1, 2, 4, 5}
a.isSubsetOf(b);          // false
a.isSupersetOf(b);        // false
a.isDisjointFrom(b);      // false
```

#### 2. `Promise.try(fn, ...args)`
Starts a Promise chain from a function that might be **either synchronous or asynchronous**, catching synchronous throws cleanly **without** deferring execution to a microtask (unlike `Promise.resolve().then(fn)`):
```javascript
function readConfig(path) {
  return Promise.try(() => {
    if (!path) throw new Error("Missing path"); // caught as a rejected Promise!
    return fetch(path).then((r) => r.json());
  });
}
```

#### 3. `RegExp.escape(str)`
Safely escapes arbitrary user input before building a `new RegExp(...)` — eliminating a classic bug/ReDoS vector:
```javascript
const userInput = "price ($10.00)";
const re = new RegExp(RegExp.escape(userInput), "i");
```

#### 4. Import Attributes (`with { type: "json" }`)
Standardised syntax for importing non-JS assets safely without MIME-type spoofing:
```javascript
import config from "./config.json" with { type: "json" };
```

---

### 🟡 Q36. What are the notable ES2026 additions every JS developer should know?

**Answer:**
ECMAScript 2026 (approved June 2026) ships several high-utility standard library upgrades that replace common boilerplate and third-party micro-libraries:

1. **`Map.prototype.getOrInsert` / `getOrInsertComputed` (Map Upsert, also on `WeakMap`):**
   Eliminates the verbose `if (!map.has(k)) map.set(k, ...); return map.get(k);` pattern:
   ```javascript
   const groups = new Map();
   // Eager default:
   groups.getOrInsert("admins", []).push(user);
   // Lazy factory — callback only runs when key is missing (avoids wasted allocations):
   const entry = cache.getOrInsertComputed(id, (key) => computeExpensive(key));
   ```
2. **`Uint8Array` Base64 & Hex methods:**
   Native binary-to-text encoding/decoding without `btoa`/`atob` UTF-16 headaches or polyfills:
   ```javascript
   const bytes = new Uint8Array([72, 105]);
   const b64 = bytes.toBase64();             // "SGk="
   const back = Uint8Array.fromBase64(b64);  // Uint8Array(2) [72, 105]
   bytes.toHex();                            // "4869"
   ```
3. **`Error.isError(val)`:** reliable cross-realm check for real Error instances (Q6, Q18).
4. **`Math.sumPrecise(iterable)`:** exact IEEE 754 compensated summation (Q27).
5. **`Array.fromAsync(asyncIterable, mapFn)`:** collects async iterables into an array (Q32).
6. **`Iterator.concat(...iterables)`:** lazily chains iterables (Q33).
7. **`JSON.parse` source text access (`context.source` in reviver) & `JSON.rawJSON()`:** lets revivers read exact raw numeric tokens (e.g., parsing 64-bit Snowflake IDs into `BigInt` before `JSON.parse` loses precision).

---

### 🔴 Q37. How do dynamic `import()`, top-level `await`, and code splitting work?

**Answer:**
Static `import` statements must be at the top level and are resolved before the module runs. **Dynamic `import(specifier)`** is a function-like expression that loads a module **on demand** and returns a `Promise` resolving to its module namespace object:

```javascript
button.addEventListener("click", async () => {
  const { openChartModal } = await import("./chart-modal.js");
  openChartModal(data);
});
```

**Why this matters in production:**
- **Code splitting:** bundlers (Vite/Rollup, webpack, esbuild) treat each `import()` boundary as a split point, emitting a separate JS chunk downloaded only when needed (route-level lazy loading, heavy modals, locale bundles). That directly cuts initial JS parse/compile time and improves LCP/INP.
- **Conditional loading:** works inside `if` blocks and with computed paths (unlike static `import`).

**Top-level `await` (ES2022, ESM only):**
Allows `await` directly at the top level of a module — useful for one-time async bootstrap (loading WASM, feature flags, DB connections):
```javascript
const res = await fetch("/config.json");
export const config = await res.json();
```
**Pitfall:** top-level `await` **blocks every parent module that imports it** until the promise settles, and can cause deadlocks in circular module graphs or block synchronous `require(esm)` in Node.js. Keep it out of shared utility modules and leaf libraries.

---

### 🔴 Q38. Explain debounce vs throttle (leading, trailing, `maxWait`, and when to use each).

**Answer:**
Both limit how often a high-frequency event handler executes, but they shape the timeline differently:

- **Debounce** — **waits for a quiet period** of `delay` ms after the *last* call before running. Every new call resets the timer.
  - *Best for:* search-as-you-type autocomplete, window resize recalculation, auto-saving form drafts.
- **Throttle** — guarantees execution **at most once every `interval` ms** while events keep firing.
  - *Best for:* scroll-position listeners, mousemove/drag handlers, button double-click guards, game/telemetry loops.

**Senior edge cases interviewers ask about:**
1. **`leading` vs `trailing` edges:**
   - *Trailing* (default): fires after the quiet period / end of interval.
   - *Leading*: fires immediately on the first call, then suppresses subsequent calls until the timer expires (great for "Submit" buttons to prevent double-submit while giving instant feedback).
   - Supporting **both** `leading` and `trailing` simultaneously means: fire immediately on call #1, ignore calls during the window, and if more calls arrived, fire once more at the end with the latest arguments.
2. **`maxWait` (for debounce):** caps how long a continuously firing stream can starve a debounced callback (effectively turning debounce into a hybrid with throttle).
3. **`.cancel()` and `.flush()`:** essential in SPAs — `.cancel()` clears pending timers on component unmount (preventing state updates on unmounted components / memory leaks), and `.flush()` forces an immediate run (e.g. saving a draft on `pagehide`).
4. **In RxJS / Angular:** `debounceTime(300)` + `distinctUntilChanged()` + `switchMap(...)` combines debouncing with automatic cancellation of stale HTTP calls.

> See [P14 in JavaScript-Coding-Problems.md](JavaScript-Coding-Problems.md) for the full from-scratch implementations of `debounce` (with `leading`/`trailing`/`cancel`/`flush`) and `throttle`.

---

### 🔴 Q39. What is memoization, and what are its production trade-offs?

**Answer:**
**Memoization** caches the return value of an expensive **pure** function keyed by its inputs, returning the cached result on repeat calls with the same arguments.

**Where it shows up in frontend frameworks:**
- `React.useMemo` / `React.useCallback` (cache size = 1, comparing dependencies with `Object.is`).
- Angular `computed()` signals and Vue `computed()` (automatic dependency-tracked memoization).
- Redux `createSelector` (Reselect) for derived store state.

**Production trade-offs interviewers expect you to raise:**
1. **Only safe for pure functions:** if the output depends on external mutable state, `Date.now()`, or has side effects, memoization serves stale/wrong results.
2. **Cache key pitfalls:** `JSON.stringify(args)` breaks on functions, `Symbol`, `BigInt`, `undefined` vs missing keys, circular objects, and object key order (`{a:1,b:2}` vs `{b:2,a:1}`), and is slow on large inputs. For multi-argument reference equality (including objects), use a nested `Map`/`WeakMap` trie.
3. **Unbounded memory leak:** a plain `Map` cache grows forever if inputs have high cardinality (e.g., user IDs or timestamps). Production memoizers bound size with an **LRU (Least Recently Used) cache** or expire entries via TTL, or use `WeakMap` when the key is an object.
4. **Over-memoization hurts performance:** checking/allocating cache keys for cheap computations can cost *more* than just recomputing.

> See [P15 & P19 in JavaScript-Coding-Problems.md](JavaScript-Coding-Problems.md) for implementing `memoize` and an O(1) `LRUCache` from scratch.

---

### 🔴 Q40. What is the difference between currying and partial application?

**Answer:**
Both create specialised functions from general ones using closures, but they are not the same thing:

- **Currying** transforms an n-argument function `f(a, b, c)` into a chain of **unary (1-argument)** functions `f(a)(b)(c)`. *(In JS libraries like Lodash/Ramda, "auto-currying" also accepts grouped calls like `f(a, b)(c)`.)*
- **Partial application** fixes **some** arguments upfront and returns a function expecting the remaining arguments in one call (`const add10 = add.bind(null, 10)`).

```javascript
// Currying
const multiply = (a) => (b) => a * b;
const double = multiply(2);
double(5); // 10

// Partial application
const log = (level, scope, msg) => console.log(`[${level}:${scope}] ${msg}`);
const authError = log.bind(null, "ERROR", "Auth");
authError("Token expired"); // [ERROR:Auth] Token expired
```

**Gotcha with generic `curry(fn)`:** using `fn.length` (declared arity) breaks on functions with **default** or **rest** parameters (`((a, b = 1, ...rest) => {}).length === 1`). Production curriers accept an explicit `arity` parameter.

> See [P16 in JavaScript-Coding-Problems.md](JavaScript-Coding-Problems.md) for implementing `curry`, infinite currying `sum(1)(2)(3)()`, and `pipe`/`compose`.

---

### 🔴 Q41. How does the V8 Garbage Collector work, what causes memory leaks in SPAs, and how do you debug them?

**Answer:**
V8 determines what to collect using **reachability** (starting from GC roots: global object, active call stack, closures, active DOM): anything unreachable from a root is reclaimed.

V8 uses a **generational garbage collector** based on the *generational hypothesis* (most objects die young):
- **Young Generation (Nursery / Intermediate — Scavenger / Minor GC):** fast, frequent copying collector (Cheney's algorithm). Objects that survive two minor GCs are promoted to the Old Generation.
- **Old Generation (Major GC — Mark-Sweep-Compact):** marks reachable objects concurrently/incrementally, sweeps dead memory, and compacts fragmented pages to keep allocations fast.

**Common SPA memory leaks:**
1. **Detached DOM trees** — elements removed from the document, but still referenced by a JS variable, array, or closure (which keeps the *entire* detached subtree alive).
2. **Unremoved event listeners / `ResizeObserver` / `IntersectionObserver`** — listeners on `window`/`document` holding closures over unmounted components.
3. **Forgotten timers & subscriptions** — `setInterval`, WebSockets, or RxJS subscriptions without cleanup (in Angular: use `takeUntilDestroyed()`, `DestroyRef`, or `async` pipe).
4. **Unbounded caches / closures** — `Map`s or module-level arrays that grow indefinitely, or closures capturing a huge parent scope.
5. **Accidental globals** — sloppy-mode assignments or attaching state to `window`.

**How to diagnose in Chrome DevTools (senior answer):**
1. Open **Memory → Heap snapshot** (or **Allocation instrumentation on timeline**).
2. Use the **3-snapshot technique**: take Snapshot 1 (baseline) → open & close the suspect view/modal → force GC → take Snapshot 2 → repeat → take Snapshot 3.
3. Filter Snapshot 3 by **"Objects allocated between Snapshot 1 and Snapshot 2"** and search for `Detached` (detached HTML elements).
4. Inspect the **Retainers** tree at the bottom to find the exact closure/listener/array holding the reference.

---

### 🔴 Q42. Explain V8 engine internals: Parsing, Ignition, Sparkplug, Maglev, TurboFan, Hidden Classes & Inline Caches.

**Answer:**
To balance **fast startup** against **peak throughput**, modern V8 runs JavaScript through a **4-tier execution pipeline**:

```
Source → Parser (lazy + eager) → AST → Ignition (bytecode) → Sparkplug → Maglev → TurboFan/Turboshaft
                                            ▲                                          │
                                            └──────────── Deoptimisation ──────────────┘
```

1. **Parsing (Lazy + Eager):** tokenizes source into an AST. Functions not called immediately are *pre-parsed* (syntax-checked only) to speed up page load.
2. **Ignition (Bytecode Interpreter):** compiles AST to compact bytecode, executes it immediately, and collects type feedback via **Inline Caches (ICs)**.
3. **Sparkplug (Baseline Compiler):** translates Ignition bytecode 1-to-1 straight into native machine code in a single fast pass (~1ms), with no IR or speculative optimizations (never deoptimizes).
4. **Maglev (Mid-Tier Optimizing Compiler):** bridges Sparkplug and TurboFan — uses type feedback to build a fast SSA graph and compile ~10x faster than TurboFan while delivering strong speedups for warm code.
5. **TurboFan / Turboshaft (Top-Tier Optimizing Compiler):** compiles very hot functions with aggressive speculative optimizations (inlining, escape analysis, unboxing). If a runtime assumption breaks (e.g. a function optimised for numbers receives a string), V8 **deoptimizes** back to Ignition bytecode.

**Hidden Classes (Shapes / Maps) & Inline Caches:**
- V8 assigns every object a **Hidden Class (Shape)** describing its property layout and memory offsets. Objects created with the same properties **in the same order** share a shape, enabling fast offset lookups instead of hash-table lookups.
- **Inline Caches (ICs)** cache the shape → offset mapping at each property access site:
  - **Monomorphic** (1 shape seen) — fastest.
  - **Polymorphic** (2–4 shapes) — small linear check.
  - **Megamorphic** (5+ shapes) — falls back to slow generic lookup.

**Practical takeaways:** initialize object properties in a consistent order (e.g., in constructors/factories), prefer setting properties to `undefined` over `delete obj.prop` (which forces slow dictionary mode), and avoid passing wildly different shapes to hot helper functions.

---

### 🔴 Q43. What are `Proxy` and `Reflect` objects?

**Answer:**
A **`Proxy`** wraps a target object and intercepts fundamental language operations (`get`, `set`, `has`, `deleteProperty`, `apply`, `construct`, etc.) through **trap** functions. **`Reflect`** provides matching static methods for the default behaviour of every trap — forwarding `receiver` properly so getters/inheritance don't break.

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

**Why `Reflect.get(obj, key, receiver)` matters:** if `obj` has a getter `get double() { return this.count * 2; }`, doing `obj[key]` sets `this = obj` and **bypasses the proxy** for the inner `this.count` read. Passing `receiver` keeps `this` pointing at the proxy so nested reads are tracked too (critical for Vue 3's reactivity system).

**Real-world uses & caveats:**
- **Uses:** Vue 3 reactivity, Immer draft tracking, validation layers, negative array indexing, mocking/logging. *(Angular Signals use explicit getter-function tracking rather than Proxy.)*
- **Caveats:** proxies are **shallow** (nested objects need lazy/recursive wrapping), have overhead in hot loops, and break on built-ins with internal slots (`Map`, `Set`, `Date`, `#private` class fields — Q34) unless method `this` is bound back to `target`.

---

### 🔴 Q44. How does tree-shaking work at the JS module level, and what breaks it?

**Answer:**
Tree-shaking is **static dead-code elimination** performed by bundlers (Rollup/Vite, webpack, esbuild, Parcel) that strips unused exports from the final bundle.

**What it requires:**
1. **ES Modules (`import` / `export`):** static import/export graphs can be analysed at build time without executing code (unlike CommonJS `require()`).
2. **Side-effect awareness:** bundlers must know whether importing a module runs top-level side effects (e.g., polyfills, CSS imports, mutating globals). Libraries declare `"sideEffects": false` (or `["*.css"]`) in `package.json`.
3. **Pure-call annotations:** bundlers can't prove a top-level function call has no side effects unless it's marked with `/*#__PURE__*/` (commonly emitted by TypeScript, Babel, and Angular's compiler).

**Myths & real pitfalls interviewers test:**
- **Myth:** `import * as utils from "./utils"` disables tree-shaking. **Reality:** modern bundlers (webpack 5, Rollup, esbuild) *do* tree-shake static property accesses like `utils.formatDate()`. What actually breaks it is **dynamic access** (`utils[fnName]`) or passing the namespace object to another function (`doSomething(utils)`).
- **Barrel files (`index.js` re-exporting everything):** if a package doesn't declare `"sideEffects": false`, importing one helper from a barrel can pull in every re-exported module (and slow down dev servers/tests).
- **Class static initialization / decorators / top-level registrations:** mutating a global registry at import time prevents the bundler from dropping an unused class.

---

### 🔴 Q45. How do you keep the main thread responsive (Long Tasks, INP, `scheduler.yield()`, Web Workers)?

**Answer:**
JS, DOM updates, style/layout, and user input all share the **same main thread**. Any task taking **> 50ms** is a **Long Task** — it blocks clicks, typing, and animations, directly hurting **INP (Interaction to Next Paint)**, a Core Web Vital (good INP is ≤ 200ms).

**Strategies to unblock the main thread:**

1. **Chunk & yield with `scheduler.yield()` (modern, with fallback):**
   Break large loops into small chunks and yield back to the browser so pending clicks/paints can run, then resume with *prioritised* continuation (unlike `setTimeout(fn, 0)`, which goes to the back of the macrotask queue):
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
2. **Defer low-priority work with `requestIdleCallback(cb, { timeout })`:**
   Runs non-urgent tasks (analytics, prefetching, background indexing) only during idle frames. *(Note: Safari support has lagged historically — always feature-detect and fall back.)*
3. **Offload CPU-heavy work to Web Workers:**
   Workers run on a **separate OS thread** (no DOM access; communicate via `postMessage` using the structured clone algorithm). Ideal for parsing huge JSON/CSV, image/audio processing, crypto, search indexing, and WASM.
   - **Zero-copy transfers:** pass large `ArrayBuffer`s as **Transferables** (`worker.postMessage(buf, [buf])`) to move ownership in O(1) instead of cloning megabytes.

---

### 🔴 Q46. What is Explicit Resource Management (`using`, `await using`, `Symbol.dispose`, `DisposableStack`)?

**Answer:**
**Explicit Resource Management** (TC39 Stage 4, shipping in modern Chromium, Firefox, Node.js, TypeScript 5.2+, and rolling out in WebKit) brings deterministic, block-scoped cleanup to JavaScript — similar to Python's `with` or C#'s `using` — replacing verbose `try { ... } finally { ... }` blocks.

- **`using`** binds a block-scoped resource implementing `[Symbol.dispose]()`. When execution leaves the block (normally, via `return`, or via a thrown error), `[Symbol.dispose]()` is called automatically in **reverse declaration order (LIFO)**.
- **`await using`** works inside `async` functions/blocks for resources implementing `[Symbol.asyncDispose]()` (e.g. closing DB connections, flushing streams).
- **`DisposableStack` / `AsyncDisposableStack`** groups multiple resources (including ones from legacy APIs via `.defer(() => cleanup())`) into one disposable unit.

```javascript
function openLock(name) {
  acquire(name);
  return {
    [Symbol.dispose]() {
      release(name);
    },
  };
}

function criticalSection() {
  using lock = openLock("inventory");
  // Even if an error is thrown here, lock[Symbol.dispose]() is guaranteed to run!
  updateInventory();
}

// Adapting existing APIs (e.g. AbortController, timers, listeners) with DisposableStack:
function runWithCleanup() {
  using stack = new DisposableStack();
  const controller = new AbortController();
  stack.defer(() => controller.abort());
  // Automatically aborts when scope exits
}
```

**Error handling detail:** if both the block body *and* disposal throw, JS throws a **`SuppressedError`** containing both `.error` and `.suppressed` so neither error is silently lost.

---

### 🔴 Q47. What is the `Temporal` API, and what problems with legacy `Date` does it solve?

**Answer:**
**`Temporal`** (reached TC39 Stage 4 in March 2026; slated for ES2027, shipping unflagged in Chrome/Edge 144+, Firefox 139+, Node 26+, and rolling out in Safari; usable anywhere via `@js-temporal/polyfill`) is the modern replacement for JavaScript's legacy `Date` object.

**Why legacy `Date` is notoriously broken:**
- **Mutable:** `d.setMonth(d.getMonth() + 1)` mutates `d` in place (and silently overflows Jan 31 → Mar 3!).
- **Zero-indexed months:** January is `0`, December is `11`, while days are 1-indexed.
- **No real timezone support:** `Date` only knows UTC and the host's local timezone; DST transitions cause off-by-one-hour bugs.
- **Unreliable string parsing:** `new Date("2026-03-01")` parses as UTC midnight, while `new Date("2026/03/01")` parses as local midnight.

**How `Temporal` fixes all of this:**
- **100% immutable** — every operation returns a new object.
- **1-indexed months** (`1` = January, `12` = December).
- **Distinct types** for distinct concepts (no more pretending a birthday is a UTC timestamp):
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
