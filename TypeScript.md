# 🚀 TypeScript Interview Preparation Guide
> 🟢 Easy | 🟡 Medium | 🔴 Advanced
> ⬜ Not Reviewed | ✅ Reviewed

Concept and practical questions — from core types and `tsconfig` strictness to generics, type-level programming, runtime validation, and TypeScript 5.5–7.0. Real-world advanced & tricky production coding problems (typed REST API client, typed router, typed i18n engine, form controller, polymorphic UI, TanStack-style table columns, fluent plugin composer, mini Zod, …) live in [TypeScript-Coding-Problems.md](TypeScript-Coding-Problems.md).

---

## Table of Contents

### 🟢 Easy (11)

- [🟢 Q1 - What is TypeScript, and how does it work at compile time vs runtime?](#-q1-what-is-typescript-and-how-does-it-work-at-compile-time-vs-runtime)
- [🟢 Q2 - How do basic types and `any`, `unknown`, `never`, and `void` differ?](#-q2-how-do-basic-types-and-any-unknown-never-and-void-differ)
- [🟢 Q3 - How does type inference work, and when should you annotate types?](#-q3-how-does-type-inference-work-and-when-should-you-annotate-types)
- [🟢 Q4 - What is the difference between `interface` and `type`?](#-q4-what-is-the-difference-between-interface-and-type)
- [🟢 Q5 - What are union (`|`) and intersection (`&`) types?](#-q5-what-are-union--and-intersection--types)
- [🟢 Q6 - What are tuples, literal types, and `readonly` modifiers?](#-q6-what-are-tuples-literal-types-and-readonly-modifiers)
- [🟢 Q7 - How do `enum`, `const enum`, and `as const` unions compare?](#-q7-how-do-enum-const-enum-and-as-const-unions-compare)
- [🟢 Q8 - How do you type functions (optional, default, rest parameters, and overloads)?](#-q8-how-do-you-type-functions-optional-default-rest-parameters-and-overloads)
- [🟢 Q9 - What are type assertions (`as`, `!`), and why can they be dangerous?](#-q9-what-are-type-assertions-as--and-why-can-they-be-dangerous)
- [🟢 Q10 - How do `as const` and `satisfies` work compared to `:` and `as`?](#-q10-how-do-as-const-and-satisfies-work-compared-to--and-as)
- [🟢 Q11 - What does `"strict": true` enable, and what stricter flags live outside it?](#-q11-what-does-strict-true-enable-and-what-stricter-flags-live-outside-it)

### 🟡 Medium (15)

- [🟡 Q12 - How do type narrowing and type guards work?](#-q12-how-do-type-narrowing-and-type-guards-work)
- [🟡 Q13 - What are generics, constraints (`extends`), and default type params?](#-q13-what-are-generics-constraints-extends-and-default-type-params)
- [🟡 Q14 - How do `keyof`, `typeof`, and indexed access types (`T[K]`) work together?](#-q14-how-do-keyof-typeof-and-indexed-access-types-tk-work-together)
- [🟡 Q15 - What are the key utility types, and how do `Omit` and `Exclude` differ?](#-q15-what-are-the-key-utility-types-and-how-do-omit-and-exclude-differ)
- [🟡 Q16 - What are mapped types, modifiers, and key remapping (`as`)?](#-q16-what-are-mapped-types-modifiers-and-key-remapping-as)
- [🟡 Q17 - What are template literal types, and where are they useful?](#-q17-what-are-template-literal-types-and-where-are-they-useful)
- [🟡 Q18 - What are conditional types, and how do distributive conditional types work?](#-q18-what-are-conditional-types-and-how-do-distributive-conditional-types-work)
- [🟡 Q19 - What are discriminated unions, and how do you enforce exhaustive checking?](#-q19-what-are-discriminated-unions-and-how-do-you-enforce-exhaustive-checking)
- [🟡 Q20 - How does structural typing differ from nominal typing?](#-q20-how-does-structural-typing-differ-from-nominal-typing)
- [🟡 Q21 - How do index signatures, `Record<K, V>`, and `noUncheckedIndexedAccess` work?](#-q21-how-do-index-signatures-recordk-v-and-nouncheckedindexedaccess-work)
- [🟡 Q22 - How do `object`, `Object`, `{}`, and `Record<string, unknown>` differ?](#-q22-how-do-object-object--and-recordstring-unknown-differ)
- [🟡 Q23 - How do `.d.ts` declaration files, `declare`, `@types/*`, and module augmentation work?](#-q23-how-do-dts-declaration-files-declare-types-and-module-augmentation-work)
- [🟡 Q24 - How do `import type`, `verbatimModuleSyntax`, and `isolatedModules` work?](#-q24-how-do-import-type-verbatimmodulesyntax-and-isolatedmodules-work)
- [🟡 Q25 - How do you safely validate untrusted runtime data (APIs, forms, storage)?](#-q25-how-do-you-safely-validate-untrusted-runtime-data-apis-forms-storage)
- [🟡 Q26 - How do you properly type errors in `try/catch`, Promises, and `async/await`?](#-q26-how-do-you-properly-type-errors-in-trycatch-promises-and-asyncawait)

### 🔴 Advanced (9)

- [🔴 Q27 - How does the `infer` keyword work inside conditional types?](#-q27-how-does-the-infer-keyword-work-inside-conditional-types)
- [🔴 Q28 - How do recursive types work (`DeepReadonly<T>` and `Path<T>`)?](#-q28-how-do-recursive-types-work-deepreadonlyt-and-patht)
- [🔴 Q29 - How do covariance, contravariance, invariance, and bivariance work?](#-q29-how-do-covariance-contravariance-invariance-and-bivariance-work)
- [🔴 Q30 - What are `const` type parameters and `NoInfer<T>`, and when do you need them?](#-q30-what-are-const-type-parameters-and-noinfert-and-when-do-you-need-them)
- [🔴 Q31 - How does TypeScript module resolution work (`bundler` vs `nodenext`)?](#-q31-how-does-typescript-module-resolution-work-bundler-vs-nodenext)
- [🔴 Q32 - How do Project References and `isolatedDeclarations` scale large monorepos?](#-q32-how-do-project-references-and-isolateddeclarations-scale-large-monorepos)
- [🔴 Q33 - How do you diagnose and fix slow TypeScript builds and IDE lag?](#-q33-how-do-you-diagnose-and-fix-slow-typescript-builds-and-ide-lag)
- [🔴 Q34 - How do you migrate a large JavaScript codebase to TypeScript safely?](#-q34-how-do-you-migrate-a-large-javascript-codebase-to-typescript-safely)
- [🔴 Q35 - What are the biggest modern TypeScript shifts (TS 5.5–7.0 & Go compiler)?](#-q35-what-are-the-biggest-modern-typescript-shifts-ts-5570--go-compiler)

---

## Interview Questions

### 🟢 Q1. What is TypeScript, and how does it work at compile time vs runtime?

> **Status:** ⬜ Not Reviewed

**Answer:**
TypeScript is a statically typed superset of JavaScript that checks your code before it runs and strips away all type annotations when compiling to plain JavaScript.

- **Compile-time safety:** catches typos, missing properties, null/undefined crashes, and wrong function arguments while you write code or run CI.
- **Type erasure (zero runtime overhead):** interfaces, type aliases, and type annotations completely disappear in the emitted JavaScript. Browsers never see TypeScript types.
- **Better tooling & refactoring:** editors get accurate autocomplete, jump-to-definition, and safe symbol renames across large codebases.
- **Important mental model:** because types are erased at runtime, TypeScript **can't** validate external data (API responses, `JSON.parse`, `localStorage`, URL params) on its own — you still need runtime checks at system boundaries (see Q25).
- **Exceptions that DO emit runtime JS:** `enum`, `namespace` with values, and class parameter properties (`constructor(public x: number)`) generate actual JS code. Modern TypeScript encourages **erasable syntax** (see Q7 and Q35) so tools like Node.js can run `.ts` files by simply stripping types.

```text
[.ts Source Code] ──▶ [tsc Type Checker] ──▶ [Type Erasure] ──▶ [.js]
                           │                      │
                    Catches type bugs       Strips types/interfaces
                    at compile time         (⚠ enum / param props
                                             emit runtime JS)
```

---

### 🟢 Q2. How do basic types and `any`, `unknown`, `never`, and `void` differ?

> **Status:** ⬜ Not Reviewed

**Answer:**
TypeScript builds on JavaScript's primitives (`string`, `number`, `boolean`, `bigint`, `symbol`, `undefined`, `null`) plus arrays, tuples, and objects, and adds four special types — `any`, `unknown`, `never`, and `void` — that control how strictly values are checked.

```text
            [ unknown ]    (top: accepts anything; narrow to use)
             /   |   \
       string  number  object ...     ◀═════ [ any ] (escape hatch:
             \   |   /                ═════▶  from anything, to all
             [ never ]     (bottom)           except `never`)
```

| Type | What it means | Assignable **from** | Assignable **to** | Typical use |
| --- | --- | --- | --- | --- |
| `any` | Turns off type checking | Anything | Anything **except `never`** | Escape hatch (avoid in production) |
| `unknown` | Safe top type — "I don't know yet" | Anything | Only `unknown` and `any` until narrowed | Untrusted inputs (`JSON.parse`, `catch` errors) |
| `never` | Bottom type — "can never happen" | Nothing (not even `any`) | Any type | Functions that always throw, exhaustive `switch` checks |
| `void` | Function has no meaningful return value | `undefined` (and no return) | Only `void` / `unknown` / `any` | Side-effect callbacks like `onClick: () => void` |

```typescript
// unknown forces you to narrow before using the value
function formatInput(input: unknown): string {
  if (typeof input === "string") {
    return input.toUpperCase();
  }
  return String(input);
}

// never guarantees a code path is unreachable
function assertNever(value: never): never {
  throw new Error(`Unexpected value: ${JSON.stringify(value)}`);
}

// void vs undefined in callbacks
type ClickHandler = () => void;
// ✅ Returning a value from a () => void callback is allowed — the caller ignores it
const handler: ClickHandler = () => 42;
```

- **Subtle `void` vs `undefined` gotcha:** a function returning `undefined` must explicitly `return;` or `return undefined;`. A callback typed `() => void` lets callers pass functions like `() => items.push(x)` (which returns a `number`) because the caller promises not to use the return value.

---

### 🟢 Q3. How does type inference work, and when should you annotate types?

> **Status:** ⬜ Not Reviewed

**Answer:**
TypeScript automatically figures out most types from your values (**type inference**), so you should let it infer local variables and only write explicit **type annotations** where contracts matter or inference falls short.

- **Let TypeScript infer:** local `const`/`let` variables initialized right away, loop variables, and callback parameters whose types come from context (**contextual typing**, e.g. `arr.map((item) => item.id)`).
- **Annotate explicitly:**
  - **Function parameters** (TypeScript can't guess these without contextual typing).
  - **Public/exported function return types** — prevents accidental API breaks and speeds up the compiler (see Q33).
  - **Empty collections or uninitialized variables** — `const ids: string[] = [];` (otherwise inferred as `any[]` or `never[]`).
  - **Complex state or object literals** where you want excess property checks (see Q20).

```typescript
// ✅ Good: inferred cleanly
let count = 0; // number (`const count = 0` infers literal type `0`)
const names = ["Alice", "Bob"]; // string[]
names.forEach((name) => name.toUpperCase()); // contextual typing: name is string

// ✅ Good: explicit where inference isn't enough
const pendingIds: string[] = [];

export function getUserLabel(user: { name: string; role: string }): string {
  return `${user.name} (${user.role})`;
}
```

- **Best practice:** over-annotating (`const count: number = 0`) adds noise without extra safety; under-annotating exported APIs lets subtle return-type changes leak across your codebase.

---

### 🟢 Q4. What is the difference between `interface` and `type`?

> **Status:** ⬜ Not Reviewed

**Answer:**
Both `interface` and `type` can describe object shapes, but `interface` is built specifically for extendable object/class contracts with declaration merging, while `type` can represent anything — unions, tuples, primitives, and mapped or conditional types.

| Feature | `interface` | `type` |
| --- | --- | --- |
| Describe object/function shapes | ✅ Yes | ✅ Yes |
| Primitives, unions (`A \| B`), tuples | ❌ No | ✅ Yes |
| Mapped & conditional types | ❌ No | ✅ Yes |
| Declaration merging (same name merges) | ✅ Yes | ❌ No (duplicate error) |
| Extending | `extends` | Intersection `&` |
| Class `implements` | ✅ Yes | ✅ Object shapes only (not unions!) |
| Implicit index signature (`Record<string, unknown>`) | ❌ No (stays open for merging) | ✅ Yes |

```typescript
// Declaration merging: only interfaces can reopen and add fields
interface WindowConfig {
  apiUrl: string;
}
interface WindowConfig {
  debug: boolean;
}
// WindowConfig now has both apiUrl and debug

// Unions & mapped types: only type aliases can do this
type Status = "idle" | "loading" | "error";
type ApiResult = { ok: true; data: string } | { ok: false; error: string };

// Subtle difference: implicit index signatures
type UserType = { name: string };
interface UserInterface {
  name: string;
}

const uType: UserType = { name: "Ada" };
const uInterface: UserInterface = { name: "Ada" };

const r1: Record<string, unknown> = uType; // ✅ works
// const r2: Record<string, unknown> = uInterface; // ❌ Error: interface might be merged later
```

- **Conflict behavior:** if two extended interfaces define the same property with conflicting types, TypeScript throws an error right away. Intersecting two `type`s with `&` silently narrows the conflicting property to `never`.
- **Rule of thumb:** pick one consistent team style — many teams use `interface` for object/class contracts (faster compiler caching for big hierarchies, cleaner error messages) and `type` for unions, tuples, and utility/computed types.
- **OOP contracts & access modifiers:** for `interface` vs `abstract class` and class visibility modifiers (`public`, `private`, `protected`, `#private`), see [OOP.md](OOP.md).

---

### 🟢 Q5. What are union (`|`) and intersection (`&`) types?

> **Status:** ⬜ Not Reviewed

**Answer:**
A **union (`A | B`)** means a value can be **either** `A` or `B`, while an **intersection (`A & B`)** combines types so a value must satisfy **both** `A` and `B` at the same time.

```typescript
// Union: A OR B — you can only access members shared by all variants until you narrow
type Id = string | number;

function formatId(id: Id): string {
  if (typeof id === "string") return id.trim();
  return id.toFixed(0);
}

// Intersection: A AND B — merges properties of both types
type User = { id: string; name: string };
type Timestamps = { createdAt: Date; updatedAt: Date };
type AuditedUser = User & Timestamps;

const admin: AuditedUser = {
  id: "u1",
  name: "Sam",
  createdAt: new Date(),
  updatedAt: new Date(),
};
```

- **Classic interview trap — impossible intersections:** intersecting incompatible primitives or conflicting object properties collapses to `never` instead of throwing an error at definition time:

```typescript
type Impossible = string & number; // never
type Broken = { id: string } & { id: number }; // { id: never } — unusable!
```

- **Common follow-up:** unions are the foundation for **discriminated unions** (see Q19), where a shared tag property lets TypeScript narrow cleanly across every branch.

---

### 🟢 Q6. What are tuples, literal types, and `readonly` modifiers?

> **Status:** ⬜ Not Reviewed

**Answer:**
**Tuples** are fixed-length arrays where each position has a known type, **literal types** narrow a type down to an exact value like `"POST"` or `200`, and **`readonly`** stops your code from mutating properties or array elements at compile time.

```typescript
// Literal types: exact values instead of any string/number
type HttpMethod = "GET" | "POST" | "PUT" | "DELETE";
type DiceRoll = 1 | 2 | 3 | 4 | 5 | 6;

// Tuples: fixed length & position types (named elements improve readability)
type Coordinate = [x: number, y: number];
const point: Coordinate = [10, 20];

// Labeled & optional tuple
type ApiTuple = [status: number, body: string, retryAfter?: number];

// readonly prevents compile-time mutation
interface Config {
  readonly apiUrl: string;
  readonly retries: readonly number[];
}

const cfg: Config = { apiUrl: "https://api.example.com", retries: [1, 2, 4] };
// cfg.apiUrl = "other"; // ❌ Error: cannot assign to readonly property
// cfg.retries.push(8);  // ❌ Error: Property 'push' does not exist on readonly number[]
```

- **Watch out for tuple `.push()`:** plain mutable tuples `[number, number]` still technically allow `.push()` in TypeScript for historical reasons. Marking them `readonly [number, number]` prevents mutation completely.
- **`readonly` is shallow and compile-time only:** just like `const`, it doesn't freeze nested objects at runtime — use `Object.freeze()` if you need runtime immutability, or `DeepReadonly<T>` (see Q28) for deep compile-time checks.

---

### 🟢 Q7. How do `enum`, `const enum`, and `as const` unions compare?

> **Status:** ⬜ Not Reviewed

**Answer:**
TypeScript `enum`s emit extra runtime JavaScript code and have tricky quirks, so modern TypeScript codebases usually prefer **`as const` objects with literal unions**, which give you the same autocomplete with zero runtime overhead and full compatibility with type-stripping runtimes.

| Feature | String/Numeric `enum` | `const enum` | `as const` object + union |
| --- | --- | --- | --- |
| Emits extra runtime JS? | Yes (IIFE object) | Inlined away | Plain JS object (tree-shakeable) |
| Works with `isolatedModules` / Vite / esbuild / Node strip-types? | Partial (fails `--erasableSyntaxOnly`) | ❌ Breaks single-file transpilers | ✅ Yes |
| Numeric enum type safety | Weak (any `number` — e.g. `const d: Direction = 999` — is assignable in TS 5.x; reverse mappings) | Same numeric quirks | ✅ Exact literal values only |
| Pass plain literal directly? | Numeric: *any* `number` ✅ (even `999`); String: ❌ (must import enum) | Same as `enum` | ✅ Yes (`"admin"`) |

```typescript
// ❌ Older pattern: numeric enums create reverse mappings and emit extra IIFE JS
enum Direction {
  Up, // 0
  Down, // 1
}

// ✅ Modern recommended pattern: plain JS object + derived union type
export const Role = {
  Admin: "admin",
  Editor: "editor",
  Viewer: "viewer",
} as const;

export type Role = (typeof Role)[keyof typeof Role]; // "admin" | "editor" | "viewer"

function canEdit(role: Role): boolean {
  return role === Role.Admin || role === Role.Editor;
}

canEdit(Role.Admin); // ✅ works via object constant
canEdit("editor"); // ✅ also works with plain literal
```

- **Why interviewers love this question:** it tests whether you understand **tree-shaking**, **bundlers (`isolatedModules`)**, and **Node.js native TypeScript execution (`--erasableSyntaxOnly` in TS 5.8+)** — all of which dislike `enum` and `const enum`.

---

### 🟢 Q8. How do you type functions (optional, default, rest parameters, and overloads)?

> **Status:** ⬜ Not Reviewed

**Answer:**
TypeScript lets you type function parameters and return values directly, mark optional (`?`), default (`= val`), and rest (`...args: T[]`) parameters, and declare **function overloads** when the return type depends on the input types.

```typescript
// Optional, default, and rest parameters
function buildUrl(
  base: string,
  version: number = 1,
  ...segments: string[]
): string {
  return `${base}/v${version}/${segments.join("/")}`;
}

// Function overloads: different input shapes -> different return types
function parseDate(timestamp: number): Date;
function parseDate(isoString: string): Date;
function parseDate(values: (number | string)[]): Date[];
// Implementation signature (hidden from callers — must cover all overloads)
function parseDate(input: number | string | (number | string)[]): Date | Date[] {
  if (Array.isArray(input)) {
    return input.map((v) => new Date(v));
  }
  return new Date(input);
}

const single = parseDate("2026-01-01"); // Date
const many = parseDate([1700000000000, "2026-01-01"]); // Date[]
```

- **Key overload rule:** callers only see the overload signatures above the implementation, **never** the implementation signature itself — and TypeScript checks overloads top to bottom, so put the most specific signatures first.
- **Prefer union parameters or generics when possible:** only use overloads when the return type actually changes based on the arguments (otherwise a simple union like `input: number | string` is cleaner and avoids union-argument call errors).

---

### 🟢 Q9. What are type assertions (`as`, `!`), and why can they be dangerous?

> **Status:** ⬜ Not Reviewed

**Answer:**
A **type assertion** (`value as Type`) tells the compiler "trust me, treat this value as `Type`," and the **non-null assertion (`value!`)** strips `null` and `undefined` — neither does any runtime check or conversion, so if you're wrong, your app crashes at runtime.

```typescript
// Common safe-ish use: DOM elements you know exist
const input = document.getElementById("email") as HTMLInputElement | null;

// ❌ Dangerous: lying about API data — NO runtime validation happens!
const user = JSON.parse('{"oops": true}') as { name: string };
// user.name.toUpperCase(); // 💥 Runtime TypeError: Cannot read properties of undefined

// ❌ Dangerous: non-null assertion hides real null crashes
function getFirstTitle(items: { title: string }[]): string {
  return items[0]!.title; // 💥 Crashes if items is []
}

// Double assertion (escape hatch): only works because unknown bridges unrelated types
const raw = "123" as unknown as number; // Still a string at runtime!
```

- **How TypeScript restricts `as`:** you can only assert between overlapping types (one must be assignable to the other); `as unknown as Target` bypasses that safeguard and you should almost never use it outside tests.
- **Better alternatives:** use **type narrowing** (`if (el instanceof HTMLInputElement)`), **runtime validation** (Zod/Valibot for API payloads), or **`satisfies`** (see Q10) instead of reaching for `as` or `!`.

---

### 🟢 Q10. How do `as const` and `satisfies` work compared to `:` and `as`?

> **Status:** ⬜ Not Reviewed

**Answer:**
`as const` locks a value down to its **narrowest readonly literal types**, while **`satisfies`** (TS 4.9+) checks that a value matches a type **without** throwing away its exact inferred shape.

| Approach | Validates shape? | Keeps exact literal/property types? | Safe from lying? |
| --- | --- | --- | --- |
| `const x: Type = ...` | ✅ Yes | ❌ Widens to `Type` | ✅ Yes |
| `const x = ... as Type` | ⚠️ Partial only | ❌ Overrides with `Type` | ❌ Can hide missing fields |
| `const x = ... satisfies Type` | ✅ Yes | ✅ Keeps exact inferred types | ✅ Yes |

```text
: Type       ──▶ checks shape ✅ | widens to Type       | mutable
as Type      ──▶ partial check ⚠ | overrides with Type  | can lie
satisfies T  ──▶ checks shape ✅ | keeps exact inferred | safe ✅
as const     ──▶ no schema check | deepest readonly lit | immutable
```

```typescript
type ColorValue = string | [number, number, number];
type Palette = Record<string, ColorValue>;

// 1. With annotation (: Palette) -> loses exact types!
const paletteAnnotated: Palette = {
  red: [255, 0, 0],
  green: "#00ff00",
};
// paletteAnnotated.green.toUpperCase(); // ❌ Error: could be string | [number, number, number]

// 2. With satisfies -> validates every value AND keeps exact types!
const palette = {
  red: [255, 0, 0],
  green: "#00ff00",
  // blue: 123, // ❌ Caught immediately!
} satisfies Palette;

palette.green.toUpperCase(); // ✅ TypeScript knows palette.green is a string!
palette.red.map((n) => n / 255); // ✅ TypeScript knows palette.red is a tuple!

// Combining as const + satisfies: readonly literal values + schema check
const ROUTES = {
  home: "/",
  profile: "/profile",
} as const satisfies Record<string, `/${string}`>;
// ROUTES.home has literal type "/" (not just `/${string}`)
```

- **Interview takeaway:** reach for `as const satisfies SomeType` whenever you define config maps, routes, theme palettes, or lookup tables where you want both compile-time validation and exact key/value inference.

---

### 🟢 Q11. What does `"strict": true` enable, and what stricter flags live outside it?

> **Status:** ⬜ Not Reviewed

**Answer:**
`"strict": true` in `tsconfig.json` turns on TypeScript's core family of safety checks (and became the default in TypeScript 6.0), catching most `null`, `any`, and `this` bugs — while a few even stricter opt-in flags live outside it.

#### Enabled automatically by `"strict": true`
- **The big 3:**
  - **`strictNullChecks`** — `null` and `undefined` are distinct types, not silently assignable everywhere (the single most impactful flag).
  - **`noImplicitAny`** — errors when TypeScript can't infer a type instead of silently falling back to `any`.
  - **`strictFunctionTypes`** — checks function parameters contravariantly to catch unsafe callbacks (see Q29).
- **Plus 6 supporting checks:** `strictBindCallApply` (typed `.bind`/`.call`/`.apply`), `strictPropertyInitialization` (class fields initialized), `noImplicitThis`, `useUnknownInCatchVariables` (`catch (err)` is `unknown`), `alwaysStrict` (`"use strict"`), and `strictBuiltinIteratorReturn` (TS 5.6+).

#### High-value strict flags NOT included in `"strict": true`
- **`noUncheckedIndexedAccess`** — adds `| undefined` when reading array elements (`arr[0]`) or dynamic object keys (`dict[key]`). Huge real-world bug catcher!
- **`exactOptionalPropertyTypes`** — stops you from explicitly assigning `{ name: undefined }` to `{ name?: string }` (missing key vs explicit `undefined`).
- **`noImplicitOverride`** — requires the `override` keyword when overriding a base class method.
- **`noFallthroughCasesInSwitch`** — catches missing `break` / `return` statements in `switch` blocks.

```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noImplicitOverride": true
  }
}
```

---

### 🟡 Q12. How do type narrowing and type guards work?

> **Status:** ⬜ Not Reviewed

**Answer:**
**Type narrowing** is how TypeScript automatically refines a wide type (like `string | number | null`) into a more specific type inside conditional branches by tracking **type guards** through control-flow analysis.

#### Built-in type guards
- **`typeof x === "string"`** — narrows primitives (`string`, `number`, `boolean`, `bigint`, `symbol`, `undefined`, `function`).
- **`x instanceof Date`** — narrows class instances using their prototype chain.
- **`"role" in user`** — narrows union members by checking if a property exists.
- **Equality & truthiness checks** — `if (x !== null)`, `if (x)`, `Array.isArray(x)`.
- **Discriminant checks** — `if (state.status === "success")` (see Q19).

#### Custom type guards (type predicates) & assertion functions
```typescript
interface ApiError {
  code: number;
  message: string;
}

// Custom type predicate: tells TS that returning true means `val` is ApiError
function isApiError(val: unknown): val is ApiError {
  return (
    typeof val === "object" &&
    val !== null &&
    "code" in val &&
    typeof val.code === "number" &&
    "message" in val &&
    typeof val.message === "string"
  );
}

// Assertion function: throws if condition fails; narrows for the rest of the scope
function assertDefined<T>(val: T, msg = "Expected value"): asserts val is NonNullable<T> {
  if (val === null || val === undefined) {
    throw new Error(msg);
  }
}

// TS 5.5+: Inferred type predicates work automatically in .filter()!
const raw: (string | null)[] = ["a", null, "b"];
const strings = raw.filter((item) => item !== null); // Inferred as string[]!
```

- **Gotcha:** TypeScript trusts your custom `val is Type` predicate even if your runtime check is buggy — always keep the predicate logic accurate!

---

### 🟡 Q13. What are generics, constraints (`extends`), and default type params?

> **Status:** ⬜ Not Reviewed

**Answer:**
**Generics** act like parameters for types — they let a function, class, or type work with many different types while preserving exact type relationships instead of losing them to `any`.

```typescript
// Basic generic: preserves element type (T | undefined handles empty arrays safely)
function first<T>(items: readonly T[]): T | undefined {
  return items[0];
}

const num = first([1, 2, 3]); // number | undefined
const str = first(["a", "b"]); // string | undefined

// Constrained generic: K must be a real key of T
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

const user = { id: 1, name: "Maya" };
const userName = getProperty(user, "name"); // string
// getProperty(user, "missing");            // ❌ Compile error

// Default type parameter: fallback when caller doesn't specify T
interface ApiResponse<TData = unknown, TError = string> {
  data: TData;
  error: TError | null;
}
```

- **Why `extends` is a constraint, not inheritance:** `<T extends { id: string }>` just means "any type `T` that at least has an `id: string` property."
- **Real-world examples:** `Promise<T>`, `Array<T>`, `HttpClient.get<User[]>()`, `Signal<T>`, `useState<User | null>(null)`.
- **Bonus:** TypeScript 5.0+ also supports **`<const T>`** type parameters to preserve literal types without forcing callers to write `as const` (see Q30).

---

### 🟡 Q14. How do `keyof`, `typeof`, and indexed access types (`T[K]`) work together?

> **Status:** ⬜ Not Reviewed

**Answer:**
`typeof` lifts a runtime value into the type world, `keyof` extracts an object type's keys as a union, and indexed access (`T[K]`) reads the type of specific properties — together they let you derive types from real values instead of duplicating them.

```typescript
const HTTP_STATUS = {
  OK: 200,
  NotFound: 404,
  ServerError: 500,
} as const;

// 1. typeof: grabs the type of the runtime object
type HttpStatusMap = typeof HTTP_STATUS;

// 2. keyof: union of all keys -> "OK" | "NotFound" | "ServerError"
type HttpStatusName = keyof HttpStatusMap;

// 3. Indexed access T[K]: union of all values -> 200 | 404 | 500
type HttpStatusCode = HttpStatusMap[HttpStatusName];

// Indexed access on arrays/tuples using [number]
const ROLES = ["admin", "editor", "viewer"] as const;
type Role = (typeof ROLES)[number]; // "admin" | "editor" | "viewer"

// Extracting a nested property type
interface Order {
  id: string;
  customer: { email: string; tier: "free" | "pro" };
}
type CustomerTier = Order["customer"]["tier"]; // "free" | "pro"
```

- **Two different `typeof`s:** in JavaScript expressions (`typeof x === "string"`), `typeof` returns a runtime string. In type positions (`type X = typeof x`), TypeScript's `typeof` extracts the full static type at compile time.
- **Why this pattern matters:** deriving `Role` from `ROLES` guarantees your runtime array and your compile-time type can never drift out of sync.

---

### 🟡 Q15. What are the key utility types, and how do `Omit` and `Exclude` differ?

> **Status:** ⬜ Not Reviewed

**Answer:**
TypeScript ships built-in generic helpers (**utility types**) to transform existing types without rewriting them — and the most common interview distinction is that **`Pick`/`Omit` work on object properties**, while **`Extract`/`Exclude` work on union members**.

| Utility Type | Works on | What it does |
| --- | --- | --- |
| `Partial<T>` / `Required<T>` | Object | Makes all properties optional / required |
| `Readonly<T>` | Object | Marks all properties `readonly` (shallow) |
| `Pick<T, K>` / `Omit<T, K>` | Object | Keeps / removes keys `K` from object `T` |
| `Record<K, V>` | Keys + Value | Builds an object type with keys `K` and values `V` |
| `Exclude<U, M>` / `Extract<U, M>` | Union | Removes / keeps members of union `U` assignable to `M` |
| `NonNullable<T>` | Any / Union | Strips `null` and `undefined` |
| `ReturnType<F>` / `Parameters<F>` | Function | Extracts return type / parameter tuple of function type `F` |
| `Awaited<T>` | Promise | Recursively unwraps `Promise` / thenable types |
| `InstanceType<C>` | Constructor | Extracts the instance type of a class constructor |
| `NoInfer<T>` | Generic param | Blocks inference at a specific site (TS 5.4+; see Q30) |

```typescript
interface User {
  id: string;
  name: string;
  email: string;
  passwordHash: string;
}

type UserPatch = Partial<User>; // All fields optional
type PublicUser = Omit<User, "passwordHash">; // Object without passwordHash
type UserPreview = Pick<User, "id" | "name">; // Only id and name

type Role = "admin" | "editor" | "viewer";
type NonAdminRole = Exclude<Role, "admin">; // "editor" | "viewer"
type StaffRole = Extract<Role, "admin" | "editor" | "owner">; // "admin" | "editor"

async function fetchUser(id: string) {
  return { id, name: "Ada" };
}
type FetchArgs = Parameters<typeof fetchUser>; // [id: string]
type FetchedUser = Awaited<ReturnType<typeof fetchUser>>; // { id: string; name: string }
```

- **Subtle `Omit` pitfall:** `Omit<User, "nonExistentKey">` does **not** error because TypeScript defines `Omit`'s second parameter as `keyof any` (not `keyof T`) for flexibility. Many teams define a `StrictOmit<T, K extends keyof T> = Omit<T, K>` helper to catch typos!

---

### 🟡 Q16. What are mapped types, modifiers, and key remapping (`as`)?

> **Status:** ⬜ Not Reviewed

**Answer:**
A **mapped type** loops over a union of keys (`[K in keyof T]`) to build a new object type, letting you transform property values, add or strip `readonly`/`?` modifiers, and rename or filter keys with `as`.

```typescript
// 1. Basic mapped type: make every field nullable
type Nullable<T> = {
  [K in keyof T]: T[K] | null;
};

// 2. Modifiers: '+' adds (default), '-' removes readonly or optional '?'
type Mutable<T> = {
  -readonly [K in keyof T]: T[K];
};

type Concrete<T> = {
  [K in keyof T]-?: T[K]; // Same as built-in Required<T>
};

// 3. Key remapping with `as` + template literals
type Getters<T> = {
  [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};

// 4. Filtering keys by mapping unwanted keys to `never`
type StringFieldsOnly<T> = {
  [K in keyof T as T[K] extends string ? K : never]: T[K];
};

interface User {
  readonly id: string;
  name?: string;
  age: number;
}

type UserGetters = Getters<User>;
// Homomorphic mapped types preserve `readonly` and `?` modifiers:
// { readonly getId: () => string; getName?: () => string | undefined; getAge: () => number }
type UserStrings = StringFieldsOnly<User>; // { readonly id: string }
```

- **Why `string & K`?** Because `keyof T` can include `number` and `symbol` keys, and template literals like `Capitalize<...>` only accept `string` keys. Intersecting with `string` safely filters out symbol keys.

---

### 🟡 Q17. What are template literal types, and where are they useful?

> **Status:** ⬜ Not Reviewed

**Answer:**
**Template literal types** use JavaScript's backtick interpolation syntax at the type level to combine string unions into precise string patterns — great for event names, CSS units, translation keys, and typed routes.

```typescript
// Cartesian product of unions
type Axis = "x" | "y";
type Direction = "start" | "end";
type Alignment = `${Axis}-${Direction}`;
// "x-start" | "x-end" | "y-start" | "y-end"

// Built-in string intrinsics: Uppercase, Lowercase, Capitalize, Uncapitalize
type EventKey = "click" | "focus" | "blur";
type HandlerName = `on${Capitalize<EventKey>}`; // "onClick" | "onFocus" | "onBlur"

// Validating structured string patterns
type CssLength = `${number}${"px" | "rem" | "em" | "%"}`;
const padding: CssLength = "16px"; // ✅
// const bad: CssLength = "16pt";  // ❌ Error

// Extracting route params with template literal + infer
type RouteParams<Path extends string> =
  Path extends `${string}:${infer Param}/${infer Rest}`
    ? Param | RouteParams<Rest>
    : Path extends `${string}:${infer Param}`
      ? Param
      : never;

type UserRouteParam = RouteParams<"/users/:userId/posts/:postId">;
// "userId" | "postId"
```

- **Performance warning:** combining several large unions in a template literal multiplies them (`50 × 50 × 50 = 125,000` combinations) and can trigger `TS2590: Expression produces a union type that is too complex to represent` or slow down your IDE.

---

### 🟡 Q18. What are conditional types, and how do distributive conditional types work?

> **Status:** ⬜ Not Reviewed

**Answer:**
A **conditional type** is an `if/else` ternary for types (`T extends U ? X : Y`), and when `T` is an unwrapped (naked) generic parameter holding a union, TypeScript **distributes** the check across each union member one by one.

```text
Distributive (naked T):      A | B   ──▶  f(A) | f(B)
Non-distributive ([T]):    [ A | B ] ──▶  f(A | B)
```

```typescript
// Basic conditional type
type IsString<T> = T extends string ? true : false;
type A = IsString<"hello">; // true
type B = IsString<42>; // false

// Recursive conditional type with infer (simplified version of built-in Awaited<T>)
type UnwrapPromise<T> = T extends PromiseLike<infer V> ? UnwrapPromise<V> : T;
type DeepVal = UnwrapPromise<Promise<Promise<number>>>; // number

// 1. Distributive behavior (default when T is a naked type parameter)
type ToArray<T> = T extends unknown ? T[] : never;
type Distributed = ToArray<string | number>; // string[] | number[]

// 2. Non-distributive: wrap both sides in a tuple [T] to test the union as a whole
type ToArrayNonDist<T> = [T] extends [unknown] ? T[] : never;
type Combined = ToArrayNonDist<string | number>; // (string | number)[]

// 3. Real-world use: DistributiveOmit preserves discriminated-union variants
// (Built-in Omit<U, K> collapses union-specific keys because keyof (A | B) only keeps shared keys!)
type DistributiveOmit<T, K extends PropertyKey> = T extends unknown ? Omit<T, K> : never;

type Payment =
  | { id: string; type: "card"; last4: string }
  | { id: string; type: "bank"; iban: string };

type NewPayment = DistributiveOmit<Payment, "id">;
// { type: "card"; last4: string } | { type: "bank"; iban: string }
```

- **Why distribution matters in real life:** built-in `Exclude<T, U>` (`T extends U ? never : T`) and `NonNullable<T>` work *because* of distribution — each union member is tested one by one, and `never` drops out of the resulting union.
- **Classic gotcha:** `IsString<string | number>` evaluates to `boolean` (`true | false`), NOT `false`! Wrapping `[T] extends [string]` gives `false` when you want to test the entire union together.

---

### 🟡 Q19. What are discriminated unions, and how do you enforce exhaustive checking?

> **Status:** ⬜ Not Reviewed

**Answer:**
A **discriminated (tagged) union** models states as separate object variants sharing one literal tag property (like `status` or `kind`), so TypeScript automatically narrows each branch and lets you catch unhandled cases at compile time using `never`.

```typescript
// ❌ Anti-pattern: boolean flags allow impossible states (isLoading: true AND error set!)
interface BadAsyncState<T> {
  isLoading: boolean;
  data?: T;
  error?: string;
}

// ✅ Discriminated union: only valid combinations can exist
type AsyncState<T> =
  | { status: "idle" }
  | { status: "loading" }
  | { status: "success"; data: T }
  | { status: "error"; message: string };

function renderState(state: AsyncState<string[]>): string {
  switch (state.status) {
    case "idle":
      return "Ready";
    case "loading":
      return "Loading...";
    case "success":
      return `Loaded ${state.data.length} items`; // TS knows `data` exists here
    case "error":
      return `Error: ${state.message}`; // TS knows `message` exists here
    default: {
      // Exhaustiveness check: if someone adds { status: "retrying" } later and
      // forgets to handle it here, TypeScript errors because `state` isn't `never`.
      const _exhaustive: never = state;
      throw new Error(`Unhandled state: ${JSON.stringify(_exhaustive)}`);
    }
  }
}
```

- **Where this shines:** async UI states, Redux/NgRx/reducer actions, multi-step wizard forms, WebSocket messages, and payment/order state machines.
- **Important detail:** the tag property must be a **literal type** (`"loading"`, `true`, `200`, `null`), not a wide `string` or `number`.

---

### 🟡 Q20. How does structural typing differ from nominal typing?

> **Status:** ⬜ Not Reviewed

**Answer:**
TypeScript uses **structural typing** ("duck typing"), meaning two types are compatible if they have the same **shape** — not the same name — while **excess property checking** adds an extra guardrail that rejects unknown fields on fresh object literals.

- **Nominal typing (Java, C#):** compatibility depends on explicit declarations (`class A extends B` or `implements`). Two classes with identical fields are incompatible.
- **Structural typing (TypeScript):** if `A` has at least all the properties `B` requires, `A` is assignable to `B`, even with completely different names.
- **Excess property checking (the #1 follow-up):** passing a **fresh object literal** with an extra field fails, while storing it in a variable first works because TypeScript treats the variable as a structural subtype!

```typescript
interface Point2D {
  x: number;
  y: number;
}
interface Coordinate {
  x: number;
  y: number;
}

const p: Point2D = { x: 1, y: 2 };
const c: Coordinate = p; // ✅ Same shape -> compatible

// Excess property checking on fresh literals vs variables
// const bad: Point2D = { x: 1, y: 2, z: 3 }; // ❌ Error: 'z' does not exist in Point2D
const point3D = { x: 1, y: 2, z: 3 };
const ok: Point2D = point3D; // ✅ Structural subtype: has x and y

// Faking nominal types with Branded Types (great for IDs, currencies, sanitized HTML)
declare const brand: unique symbol;
type Brand<T, Name extends string> = T & { readonly [brand]: Name };

type UserId = Brand<string, "UserId">;
type ProductId = Brand<string, "ProductId">;

function fetchUser(id: UserId) {
  return id;
}

const userId = "usr_123" as UserId;
const productId = "prd_456" as ProductId;
fetchUser(userId); // ✅
// fetchUser(productId); // ❌ Caught at compile time even though both are strings!
```

- **Why `unique symbol` beats `{ _brand: "UserId" }`:** a `unique symbol` brand doesn't pollute autocomplete with fake string properties and has zero runtime footprint.
- **`Object.keys()` structural-typing trap:** `Object.keys(obj)` returns `string[]` (not `(keyof T)[]`) because a structural subtype can carry extra runtime keys beyond `T` (e.g., `passwordHash` on a `PublicUser`). Avoid casting it to `(keyof T)[]` — use an explicit allow-list (`pick`) when serializing.

---

### 🟡 Q21. How do index signatures, `Record<K, V>`, and `noUncheckedIndexedAccess` work?

> **Status:** ⬜ Not Reviewed

**Answer:**
**Index signatures** (`{ [key: string]: V }`) and **`Record<K, V>`** type dictionaries with dynamic keys, and enabling **`noUncheckedIndexedAccess`** protects you from the #1 dictionary bug: assuming a looked-up key always exists when it can be `undefined` at runtime.

```typescript
// Index signature vs Record
interface ScoreMap {
  [playerId: string]: number;
}
type ScoreRecord = Record<string, number>; // Equivalent for string keys

// When keys are a known finite union, Record requires ALL keys to be present!
type Env = "dev" | "staging" | "prod";
const urls: Record<Env, string> = {
  dev: "http://localhost:3000",
  staging: "https://staging.example.com",
  prod: "https://example.com",
};

// Use Partial<Record<K, V>> when not every key is guaranteed to exist
const overrides: Partial<Record<Env, string>> = {
  dev: "http://localhost:4000",
};

// Without noUncheckedIndexedAccess, TS lies that scores["missing"] is `number`:
const scores: Record<string, number> = { alice: 10 };
const bobScore = scores["bob"];
// With noUncheckedIndexedAccess: true -> bobScore is `number | undefined`
if (bobScore !== undefined) {
  bobScore.toFixed(1);
}
```

- **Subtle caveat with `Map` vs plain objects:** `Map<string, number>.get(key)` ALWAYS returns `number | undefined` even without `noUncheckedIndexedAccess`, and avoids prototype-key collisions like `"toString"` or `"constructor"`.

---

### 🟡 Q22. How do `object`, `Object`, `{}`, and `Record<string, unknown>` differ?

> **Status:** ⬜ Not Reviewed

**Answer:**
`{}` and `Object` accept **almost anything except `null` and `undefined`** (including numbers and strings!), `object` means any non-primitive, and **`Record<string, unknown>`** is what you usually want when you mean a plain key-value object (note: it also rejects `interface` instances because interfaces lack an implicit index signature — see Q4).

| Type | Primitives (`"a"`, `42`, `true`)? | Plain objects (`{ a: 1 }`)? | Arrays & functions? | `null` / `undefined`? |
| --- | --- | --- | --- | --- |
| `{}` (empty object) | ✅ Yes! (boxed primitives match) | ✅ Yes | ✅ Yes | ❌ No (under `strictNullChecks`) |
| `Object` | ✅ Yes! | ✅ Yes | ✅ Yes | ❌ No |
| `object` | ❌ No | ✅ Yes | ✅ Yes | ❌ No |
| `Record<string, unknown>` | ❌ No | ✅ Yes | ❌ No (functions/arrays rejected) | ❌ No |

```typescript
const a: {} = "hello"; // ✅ Surprising! {} means "any non-nullish value"
const b: {} = 42; // ✅ Also allowed!
// const c: {} = null; // ❌ Error under strictNullChecks

// const d: object = "hello"; // ❌ Error: primitive
const e: object = [1, 2, 3]; // ✅ Arrays & functions are non-primitives

// Usually what developers actually mean for a JSON-like key-value object:
function logEntries(obj: Record<string, unknown>): void {
  for (const [key, value] of Object.entries(obj)) {
    console.log(key, value);
  }
}
```

- **Modern tip:** in TS 4.8+, you'll sometimes see `T & {}` used on purpose to mean `NonNullable<T>` — outside that trick, avoid `{}` and `Object` as parameter types!

---

### 🟡 Q23. How do `.d.ts` declaration files, `declare`, `@types/*`, and module augmentation work?

> **Status:** ⬜ Not Reviewed

**Answer:**
**Declaration files (`.d.ts`)** contain only type signatures — no runtime JavaScript — so TypeScript knows the shape of compiled JS libraries, globals, or non-code assets like CSS modules and SVGs. Combined with **module augmentation**, they also let you safely extend third-party library types without editing `node_modules`.

- **`declare` keyword:** tells TypeScript "this value, variable, or module exists at runtime — don't emit code for it, just check types against it."
- **`@types/*` (DefinitelyTyped):** community-maintained `.d.ts` packages for JS libraries that don't ship their own types (e.g., `npm i -D @types/lodash`). Modern packages increasingly ship their own `.d.ts` files via `package.json` `"types"` / `"exports"`.
- **Generating your own `.d.ts`:** set `"declaration": true` (and `"declarationMap": true` for Go-to-Definition) in `tsconfig.json` when publishing a library.
- **Module augmentation:** uses interface declaration merging (`declare module "..."`) to add custom properties (like `req.currentUser` in Express, custom MUI theme tokens, or custom router meta fields) to existing exported interfaces or namespaces. (You can't augment `type` aliases or change existing property types to incompatible ones.)

```typescript
// ambient.d.ts — script file (NO top-level import/export) for ambient modules & assets
declare module "*.svg" {
  const src: string;
  export default src;
}

declare module "untyped-legacy-lib" {
  export function formatCurrency(amount: number, currency: string): string;
}

// express.d.ts — module file (top-level import makes it a module; no `export {}` needed)
import "express-serve-static-core";

declare global {
  interface Window {
    __APP_VERSION__: string;
  }
}

// Module augmentation: safely extend an existing library interface
declare module "express-serve-static-core" {
  interface Request {
    currentUser?: { id: string; role: "admin" | "user" };
  }
}
```

- **Important rule:** ambient module declarations (`declare module "*.svg"`) must live in a **script** `.d.ts` file (no top-level `import`/`export`), whereas `declare global` and module augmentations require a **module** `.d.ts` file (any top-level `import`, or `export {}` if there are no imports).

---

### 🟡 Q24. How do `import type`, `verbatimModuleSyntax`, and `isolatedModules` work?

> **Status:** ⬜ Not Reviewed

**Answer:**
`import type` explicitly marks imports that exist only for type-checking so single-file bundlers (Vite, esbuild, SWC) and Node.js can safely erase them without guessing — and `isolatedModules` / `verbatimModuleSyntax` enforce those rules at compile time.

- **Why single-file transpilers need help:** tools like esbuild, SWC, and Babel transform **one file at a time** without reading the rest of your project. When they see `export { User } from "./types"`, they don't know if `User` is a runtime class or a compile-time interface!
- **`isolatedModules: true`:** warns you whenever code can't be compiled safely one file at a time (e.g., re-exporting a type without `export type`, or using `const enum` across files).
- **`verbatimModuleSyntax: true` (TS 5.0+):** replaces older confusing flags (`importsNotUsedAsValues`, `preserveValueImports`) with one crystal-clear rule:
  - Anything marked `import type` / `export type` is **always erased**.
  - Everything else is **kept as-is** in the output JS (so side-effect imports like `import "./polyfills"` are preserved, and unused type imports fail loudly until you add `type`).

```typescript
// ✅ Clear to every bundler and Node.js type-stripping
import type { User, UserRole } from "./user.types";
import { createUser, type CreateUserOptions } from "./user.service";

// Re-exporting a type under isolatedModules / verbatimModuleSyntax
export type { User, UserRole };
```

- **Interview win:** mentioning `verbatimModuleSyntax` shows you actually configure modern TypeScript projects for Vite, esbuild, Next.js, Angular's esbuild builder, or Node.js native TS.

---

### 🟡 Q25. How do you safely validate untrusted runtime data (APIs, forms, storage)?

> **Status:** ⬜ Not Reviewed

**Answer:**
Because TypeScript types disappear at runtime, never trust external data with `as User` — validate it at your app's boundaries using a runtime schema library (like **Zod** or **Valibot**) and infer the TypeScript type directly from that schema.

```typescript
import { z } from "zod";

// 1. Single source of truth: define the runtime schema once
const UserSchema = z.object({
  id: z.string().uuid(),
  email: z.string().email(),
  role: z.enum(["admin", "editor", "viewer"]),
  age: z.number().int().nonnegative().optional(),
});

// 2. Derive the static TypeScript type from the schema (never drifts out of sync!)
type User = z.infer<typeof UserSchema>;

// 3. Validate at the network boundary
async function fetchUser(id: string): Promise<User> {
  const res = await fetch(`/api/users/${id}`);
  if (!res.ok) throw new Error(`HTTP ${res.status}`);

  const json: unknown = await res.json();
  return UserSchema.parse(json); // Throws a structured validation error if API changed
}
```

- **Where to validate:** API responses, `localStorage` / `sessionStorage`, URL query params, `postMessage` events, environment variables, and user form submissions.
- **Zero-dependency alternative:** for tiny payloads, write a custom type guard function (`isUser(data: unknown): data is User`) instead of pulling in a library.
- **Bonus — Standard Schema:** Zod, Valibot, and ArkType all support the **Standard Schema** interface, letting frameworks and form libraries validate with any of them interchangeably.

---

### 🟡 Q26. How do you properly type errors in `try/catch`, Promises, and `async/await`?

> **Status:** ⬜ Not Reviewed

**Answer:**
In JavaScript, **anything** can be thrown (not just `Error` objects), so strict TypeScript types `catch (err)` as **`unknown`** — meaning you must narrow the error before reading `.message`, and remember that `Promise<T>` only types the resolved value, never the rejection type.

```typescript
// 1. Narrowing `unknown` errors cleanly in try/catch
function getErrorMessage(err: unknown): string {
  if (err instanceof Error) return err.message;
  if (typeof err === "string") return err;
  return "An unexpected error occurred";
}

async function loadProfile(id: string) {
  try {
    const res = await fetch(`/api/users/${id}`);
    if (!res.ok) throw new Error(`Request failed: ${res.status}`);
    return (await res.json()) as unknown;
  } catch (err) {
    // Under strict mode (useUnknownInCatchVariables), `err` is `unknown`
    console.error(getErrorMessage(err));
    return null;
  }
}

// 2. Typing expected domain failures explicitly with a Result union (like Rust/Go)
type Result<T, E = Error> =
  | { ok: true; value: T }
  | { ok: false; error: E };

type LoginError = "INVALID_CREDENTIALS" | "ACCOUNT_LOCKED" | "NETWORK_ERROR";

async function login(email: string, password: string): Promise<Result<{ token: string }, LoginError>> {
  if (!email || !password) return { ok: false, error: "INVALID_CREDENTIALS" };
  return { ok: true, value: { token: "abc" } };
}
```

- **Why `Promise<T>` doesn't have a rejection generic (`Promise<T, E>`):** any runtime bug inside an `async` function (like a `TypeError` or network failure) can reject a Promise with any kind of error, so TypeScript doesn't do checked exceptions. When callers *must* handle known error cases, return a typed **`Result<T, E>`** discriminated union instead of throwing!

---

### 🔴 Q27. How does the `infer` keyword work inside conditional types?

> **Status:** ⬜ Not Reviewed

**Answer:**
`infer` declares a temporary type variable **inside the `extends` clause of a conditional type**, letting TypeScript pattern-match and extract a piece of another type (like a function's return type, an array's element type, or part of a string).

```typescript
// 1. Extract an array's element type
type ElementType<T> = T extends readonly (infer E)[] ? E : never;
type Item = ElementType<string[]>; // string

// 2. Extract a function's return type (how built-in ReturnType<T> works)
type MyReturnType<T> = T extends (...args: any[]) => infer R ? R : never;
type Num = MyReturnType<() => number>; // number

// 3. Extract the first parameter of a function
type FirstParam<T> = T extends (first: infer P, ...rest: any[]) => any ? P : never;
type First = FirstParam<(id: string, active: boolean) => void>; // string

// 4. Unwrap a Promise value
type UnpackPromise<T> = T extends PromiseLike<infer R> ? R : T;
type Resolved = UnpackPromise<Promise<boolean>>; // boolean

// 5. TS 4.8+: `infer` with `extends` constraints inside template literals
// Use a space delimiter so "404 Not Found" parses as 404 (without it, `${infer N extends number}${string}` matches just 4!)
type ParseStatusCode<S extends string> =
  S extends `${infer N extends number} ${string}` ? N : never;
type Code = ParseStatusCode<"404 Not Found">; // 404 (number literal!)
```

- **Where `infer` is allowed:** only inside the `extends` clause of a conditional type, and the inferred type variable is only in scope inside the **true** branch (`? ...`).
- **Multiple `infer` positions:** if the same `infer U` appears twice in covariant positions (like `[infer U, infer U]`), TypeScript infers a **union** (`string | number`); in contravariant positions (function parameters), it infers an **intersection**.

---

### 🔴 Q28. How do recursive types work (`DeepReadonly<T>` and `Path<T>`)?

> **Status:** ⬜ Not Reviewed

**Answer:**
A **recursive type** references itself inside its own definition to walk nested structures of any depth — and the key to making them production-safe is handling **base cases** (primitives, functions, `Date`, arrays) and avoiding TypeScript's recursion-depth limit.

```typescript
// 1. Production-safe DeepReadonly<T>: preserves functions, Dates, RegExps, & tuple shapes
//    (add ReadonlyMap/ReadonlySet branches if your state holds Maps or Sets)
type Primitive = string | number | boolean | bigint | symbol | undefined | null;

type DeepReadonly<T> = T extends Primitive | Function | Date | RegExp
  ? T
  : { readonly [K in keyof T]: DeepReadonly<T[K]> }; // Homomorphic: preserves arrays & tuples!

interface Config {
  db: { host: string; ports: [number, number] };
  createdAt: Date;
  onReady: () => void;
}
type FrozenConfig = DeepReadonly<Config>;
// FrozenConfig["db"]["ports"] is `readonly [number, number]`; Date & onReady stay intact!

// 2. Safe dot-path union Path<T>: works for both `type` and `interface`, skips non-plain objects, and caps depth
type PrevDepth = [never, 0, 1, 2, 3, 4, 5];
type NonPlainObject = readonly unknown[] | Function | Date | RegExp;

type Path<T, Depth extends number = 5> = Depth extends 0
  ? never
  : {
      [K in keyof T & string]: NonNullable<T[K]> extends object
        ? NonNullable<T[K]> extends NonPlainObject
          ? K
          : K | `${K}.${Path<NonNullable<T[K]>, PrevDepth[Depth]>}`
        : K;
    }[keyof T & string];

interface UserProfile {
  id: string;
  address: { city: string; zip: string };
  tags: string[];
}
type UserPaths = Path<UserProfile>;
// "id" | "address" | "address.city" | "address.zip" | "tags"
```

- **Why `object` (excluding `NonPlainObject`) beats `Record<string, unknown>` in `Path<T>`:** `interface`s lack an implicit index signature, so `Record<string, unknown>` stops recursion early; checking `object` while excluding arrays, `Function`, `Date`, and `RegExp` handles both `interface` and `type` cleanly.
- **Why homomorphic mapping matters in `DeepReadonly<T>`:** `{ readonly [K in keyof T]: ... }` preserves exact tuple lengths (`readonly [number, number]`) instead of widening them to arrays.
- **Tail-recursion optimization (TS 4.5+):** conditional types returning a direct recursive call get a much higher depth limit (~1,000 vs ~50).

---

### 🔴 Q29. How do covariance, contravariance, invariance, and bivariance work?

> **Status:** ⬜ Not Reviewed

**Answer:**
**Variance** describes how subtyping of a generic type `Box<T>` relates to subtyping of `T`: if `Dog` is a subtype of `Animal`, can you pass `Box<Dog>` where `Box<Animal>` is expected?

| Variance | Direction (given `Dog extends Animal`) | Where it happens in TypeScript |
| --- | --- | --- |
| **Covariant** | `Box<Dog>` → `Box<Animal>` (same direction) | Return types, `readonly` properties/arrays, `Promise<T>` |
| **Contravariant** | `Fn<Animal>` → `Fn<Dog>` (reversed direction) | Function parameters under `strictFunctionTypes` |
| **Invariant** | Neither direction is allowed | Mutable read + write containers (`{ get(): T; set(v: T): void }`) |
| **Bivariant** | Both directions allowed (unsound!) | Method shorthand syntax (`handle(x: T): void`) |

```text
Given Dog ──▶ Animal (Dog is a subtype of Animal):

Covariant (out):      Producer<Dog>  ──▶ Producer<Animal>   (same dir)
Contravariant (in):   Consumer<Dog>  ◀── Consumer<Animal>   (flipped)
Invariant (in out):   Box<Dog>       ✕   Box<Animal>        (neither)
```

```typescript
interface Animal {
  name: string;
}
interface Dog extends Animal {
  bark(): void;
}

// 1. Covariance (outputs / producers): a Dog producer is safely an Animal producer
type Producer<out T> = () => T; // `out` explicitly marks covariance (TS 4.7+)
const getDog: Producer<Dog> = () => ({ name: "Rex", bark() {} });
const getAnimal: Producer<Animal> = getDog; // ✅ Safe

// 2. Contravariance (inputs / consumers): an Animal handler can safely handle any Dog
type Consumer<in T> = (value: T) => void; // `in` explicitly marks contravariance
const feedAnimal: Consumer<Animal> = (a) => console.log(a.name);
const feedDog: Consumer<Dog> = feedAnimal; // ✅ Safe: feedAnimal only needs `name`
// const badFeedAnimal: Consumer<Animal> = (d: Dog) => d.bark(); // ❌ Error: a Cat can't bark!

// 3. Why mutable arrays are unsoundly covariant in TS (but readonly arrays are safe):
const dogs: Dog[] = [{ name: "Rex", bark() {} }];
const animals: Animal[] = dogs; // Allowed in TS for ergonomics — technically unsound!
// animals.push({ name: "Mittens" }); // Runtime bug: now a non-Dog lives inside `dogs`!

// 4. Bivariance gotcha: method syntax vs function property syntax
interface Handlers<T> {
  onProp: (item: T) => void; // Contravariant under strictFunctionTypes (safer!)
  onMethod(item: T): void; // Bivariant (even under strictFunctionTypes!)
}
```

- **Easy memory trick:** **Out**puts are **co**variant (`out T`); **In**puts are **contra**variant (`in T`); **both** read & write is **in**variant (`in out T`).
- **Why explicit `in` / `out` variance annotations (TS 4.7+) help:** they document your intent, catch accidental variance leaks, and make complex generic types noticeably faster for TypeScript to check.

---

### 🔴 Q30. What are `const` type parameters and `NoInfer<T>`, and when do you need them?

> **Status:** ⬜ Not Reviewed

**Answer:**
**`const` type parameters** (`<const T>`, TS 5.0+) make TypeScript infer narrow readonly literal types from arguments automatically, while **`NoInfer<T>`** (TS 5.4+) tells TypeScript *not* to use a specific parameter when inferring `T` so typos don't silently widen the generic.

```typescript
// 1. `const` type parameter: preserves exact literals without callers typing `as const`
function defineRoutes<const T extends readonly string[]>(routes: T): T {
  return routes;
}

const routes = defineRoutes(["/home", "/settings"]);
// Inferred as readonly ["/home", "/settings"] instead of string[]!

// 2. `NoInfer<T>`: prevents a fallback/default parameter from widening T
function createTrafficLight<C extends string>(
  colors: readonly C[],
  defaultColor?: NoInfer<C>,
) {
  return { colors, defaultColor: defaultColor ?? colors[0] };
}

createTrafficLight(["red", "yellow", "green"], "red"); // ✅
// Without NoInfer<C>, passing "blue" would silently widen C to "red" | "yellow" | "green" | "blue"!
// With NoInfer<C>:
// createTrafficLight(["red", "yellow", "green"], "blue"); // ❌ Compile error!
```

- **Why library & design-system authors love both:** `<const T>` removes boilerplate `as const` from caller code (great for router tables, schema builders, state machines), and `NoInfer<T>` makes one parameter the **source of truth** so secondary parameters (defaults, initial selections, comparators) have to match it.

---

### 🔴 Q31. How does TypeScript module resolution work (`bundler` vs `nodenext`)?

> **Status:** ⬜ Not Reviewed

**Answer:**
`moduleResolution` in `tsconfig.json` tells TypeScript how to locate imported files and respect `package.json` `"exports"` — and choosing the right modern mode (**`"bundler"`** for frontend apps, **`"nodenext"`** for Node.js) eliminates most ESM/CJS import headaches.

| `moduleResolution` | Best for | Key behavior |
| --- | --- | --- |
| `"bundler"` (TS 5.0+) | Vite, esbuild, webpack, Next.js, Angular apps | Understands `package.json` `"exports"` & `"imports"`, allows extensionless imports |
| `"nodenext"` | Node.js ESM / dual ESM+CJS packages | Enforces Node's real ESM rules (explicit `.js` extensions or TS 5.7 `rewriteRelativeImportExtensions`) |
| `"node"` / `"node10"` | Legacy only (deprecated in TS 6.0) | Ignores `package.json` `"exports"` — avoid in new projects! |

```json
// Typical modern frontend app tsconfig.json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "verbatimModuleSyntax": true,
    "noEmit": true,
    "strict": true
  }
}
```

- **Why `"nodenext"` asks for `.js` in `.ts` imports:** historically `tsc` didn't rewrite import paths, so `import { x } from "./utils.js"` matched the emitted JS file at runtime. Since **TS 5.7**, enabling `"rewriteRelativeImportExtensions": true` lets you write `./utils.ts` and have `tsc` rewrite it to `./utils.js` during emit (and works cleanly with Node's native TS runner).
- **Watch out for `paths` aliases (`@/*`):** `tsconfig.json` `paths` only tells TypeScript where to find types — it does **not** rewrite runtime JS imports! Your bundler (Vite/webpack) or `package.json` `#imports` must also be configured to resolve them.

---

### 🔴 Q32. How do Project References and `isolatedDeclarations` scale large monorepos?

> **Status:** ⬜ Not Reviewed

**Answer:**
**Project References** split a giant repo into smaller, independently cached TypeScript sub-projects (`tsc -b`), while **`isolatedDeclarations`** (TS 5.5+) lets tools generate `.d.ts` files in parallel without waiting for full type-checking.

#### 1. Project References (`composite` + `references`)
- Each package gets its own `tsconfig.json` with `"composite": true` (which implies `"declaration": true` and `"incremental": true`).
- Running `tsc -b` builds packages in dependency order and writes `.tsbuildinfo` caches — untouched packages take milliseconds.
- Prevents accidental circular dependencies and cross-package private imports.

```json
// packages/app/tsconfig.json
{
  "compilerOptions": {
    "composite": true,
    "outDir": "./dist"
  },
  "references": [
    { "path": "../ui" },
    { "path": "../shared-types" }
  ]
}
```

#### 2. `isolatedDeclarations: true` (TS 5.5+)
- Normally, generating `.d.ts` files for package B requires running the full TypeScript type-checker across package A first — creating a waterfall in monorepos.
- With `"isolatedDeclarations": true`, TypeScript requires explicit type annotations on **exported** functions and variables so fast non-TS tools (oxc, SWC, esbuild) can emit `.d.ts` files for every file **in parallel**, while full type-checking runs alongside them in CI.

---

### 🔴 Q33. How do you diagnose and fix slow TypeScript builds and IDE lag?

> **Status:** ⬜ Not Reviewed

**Answer:**
Treat slow type-checking like any other performance issue: **measure first** with TypeScript's built-in profiler (`--extendedDiagnostics` and `--generateTrace`), then cut out expensive type-level work and overly broad file scans.

#### Step 1: Measure where time goes
```bash
# Prints check time, bind time, memory usage, and total instantiations
tsc --noEmit --extendedDiagnostics

# Generates a Chrome DevTools / Perfetto trace showing exact slow files & types
tsc --noEmit --generateTrace ./ts-trace
```

#### Step 2: Highest-impact fixes
- **Annotate exported function return types:** stops TypeScript from re-inferring massive return types across every file that imports the function.
- **Prefer `interface extends` over `&` intersections for large object types:** TypeScript caches `interface` relationships internally, while `&` intersections are often recomputed and flattened.
- **Tame giant unions & template literal explosions:** avoid crossing large unions (`${IconName}-${Size}-${Variant}`) or deep recursive conditional types on hot paths.
- **Tighten `include` / `exclude` and `types`:** prevent TS from scanning `dist/`, generated folders, or auto-loading dozens of unused `@types/*` packages (note: TS 6.0 defaults `"types": []` for this exact reason).
- **Use Project References + `incremental: true`** (see Q32) and `"skipLibCheck": true` to avoid re-checking third-party `node_modules/**/*.d.ts` files on every build.

---

### 🔴 Q34. How do you migrate a large JavaScript codebase to TypeScript safely?

> **Status:** ⬜ Not Reviewed

**Answer:**
Never freeze feature work for a "big-bang rewrite" — add TypeScript beside JavaScript with `allowJs`, protect new code with strict rules right away, and convert existing files from the **leaves** (utilities/models) inward to the **roots** (pages/app shell).

#### Proven step-by-step migration playbook
1. **Set up dual-mode tooling:** add `tsconfig.json` with `"allowJs": true`, `"checkJs": false`, and `"noEmit": true` (if your bundler handles compilation). Run `tsc --noEmit` in CI immediately.
2. **Start with zero-risk wins:** add `// @ts-check` + JSDoc annotations to critical `.js` files first if you want type safety before renaming files.
3. **Require TypeScript for all NEW files:** enforce a lint/CI rule so the JS footprint only shrinks over time.
4. **Convert bottom-up (leaf → root):** migrate shared helpers, API types, and domain models first so every higher-level component you convert next gets real types right away.
5. **Ratchet strictness upward instead of blocking on day 1:**
   - Start with `"strict": false` (or use a stricter `tsconfig.strict.json` for already-migrated folders).
   - Enable flags one by one as violations hit zero: `noImplicitThis` → `strictBindCallApply` → `noImplicitAny` → `strictNullChecks` → full `strict: true`.
   - Use `// @ts-expect-error` (not `// @ts-ignore`!) for temporary suppressions — `@ts-expect-error` automatically errors once the underlying issue is fixed, so dead suppressions get cleaned up!

---

### 🔴 Q35. What are the biggest modern TypeScript shifts (TS 5.5–7.0 & Go compiler)?

> **Status:** ⬜ Not Reviewed

**Answer:**
Recent TypeScript releases (5.5 through 7.0) focus on **smarter inference**, **working cleanly with native JavaScript/Node.js type-stripping**, **stricter modern defaults**, and a **native Go rewrite of the compiler (`tsgo` / TypeScript 7.0)** for roughly 10x faster builds and snappier editors.

| Theme | Releases | Standout changes to know |
| --- | --- | --- |
| **Inference & DX** | TS 5.5–5.7 | **Inferred type predicates** (`.filter((x) => x !== null)` narrows!), **`isolatedDeclarations`** (parallel `.d.ts` emit), always-truthy/nullish bug checks, `strictBuiltinIteratorReturn`, ES2024/Iterator Helper types |
| **Erasable Syntax & Node TS** | TS 5.7–5.9 | **`rewriteRelativeImportExtensions`** (`.ts` → `.js`), **`--erasableSyntaxOnly`** (bans `enum`/param props for Node native type-stripping), **`import defer`** |
| **TS 6.0 → 7.0 (Go Compiler)** | TS 6.0–7.0+ | **TS 6.0** (final JS compiler): `strict: true` and `"types": []` by default, ES2025 types. **TS 7.0+** (Project Corsa / `tsgo`): native Go compiler & language service for ~10x faster builds & lower memory |

```typescript
// Erasable-syntax-friendly TypeScript (works in Node.js type-stripping & --erasableSyntaxOnly):
// ✅ Pure types, interfaces, type imports, `as const` objects
import type { User } from "./user.types.ts";

export const Status = {
  Open: "open",
  Closed: "closed",
} as const;
export type Status = (typeof Status)[keyof typeof Status];

// ❌ Disallowed under --erasableSyntaxOnly (requires runtime code generation):
// enum Status { Open = "open", Closed = "closed" }
// class Box { constructor(public value: number) {} }
```

- **Why this matters in interviews:** showing you understand *why* teams avoid `enum`, prefer `verbatimModuleSyntax` + `erasableSyntaxOnly`, and prepare codebases for TS 6.0/7.0 shows you're genuinely up to date with how modern TypeScript works.
