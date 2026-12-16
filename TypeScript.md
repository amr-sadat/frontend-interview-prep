# 🚀 TypeScript Interview Preparation Guide
> 🟢 Easy | 🟡 Medium | 🔴 Advanced

Concept and practical questions — from core types and `tsconfig` strictness to generics, type-level programming, runtime validation, and TypeScript 5.5–7.0. Real-world advanced & tricky production coding problems (typed REST API client, typed router, typed i18n engine, form controller, polymorphic UI, TanStack-style table columns, branded types, mini Zod, …) live in [TypeScript-Coding-Problems.md](TypeScript-Coding-Problems.md).

---

## Table of Contents

### 🟢 Easy (13)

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
- [🟢 Q11 - How do `public`, `private`, `protected`, and `#private` differ?](#-q11-how-do-public-private-protected-and-private-differ)
- [🟢 Q12 - What is the difference between `interface` and `abstract class`?](#-q12-what-is-the-difference-between-interface-and-abstract-class)
- [🟢 Q13 - What does `"strict": true` enable, and what stricter flags live outside it?](#-q13-what-does-strict-true-enable-and-what-stricter-flags-live-outside-it)

### 🟡 Medium (17)

- [🟡 Q14 - How do type narrowing and type guards work?](#-q14-how-do-type-narrowing-and-type-guards-work)
- [🟡 Q15 - What are generics, constraints (`extends`), and default type params?](#-q15-what-are-generics-constraints-extends-and-default-type-params)
- [🟡 Q16 - How do `keyof`, `typeof`, and indexed access types (`T[K]`) work together?](#-q16-how-do-keyof-typeof-and-indexed-access-types-tk-work-together)
- [🟡 Q17 - What are the key utility types, and how do `Omit` and `Exclude` differ?](#-q17-what-are-the-key-utility-types-and-how-do-omit-and-exclude-differ)
- [🟡 Q18 - What are mapped types, modifiers, and key remapping (`as`)?](#-q18-what-are-mapped-types-modifiers-and-key-remapping-as)
- [🟡 Q19 - What are template literal types, and where are they useful?](#-q19-what-are-template-literal-types-and-where-are-they-useful)
- [🟡 Q20 - What are conditional types, and how do distributive conditional types work?](#-q20-what-are-conditional-types-and-how-do-distributive-conditional-types-work)
- [🟡 Q21 - What are discriminated unions, and how do you enforce exhaustive checking?](#-q21-what-are-discriminated-unions-and-how-do-you-enforce-exhaustive-checking)
- [🟡 Q22 - How does structural typing differ from nominal typing?](#-q22-how-does-structural-typing-differ-from-nominal-typing)
- [🟡 Q23 - How do index signatures, `Record<K, V>`, and `noUncheckedIndexedAccess` work?](#-q23-how-do-index-signatures-recordk-v-and-nouncheckedindexedaccess-work)
- [🟡 Q24 - How do `object`, `Object`, `{}`, and `Record<string, unknown>` differ?](#-q24-how-do-object-object--and-recordstring-unknown-differ)
- [🟡 Q25 - How do TypeScript decorators work (standard ES decorators vs legacy)?](#-q25-how-do-typescript-decorators-work-standard-es-decorators-vs-legacy)
- [🟡 Q26 - How do `.d.ts` declaration files, `declare`, and `@types/*` packages work?](#-q26-how-do-dts-declaration-files-declare-and-types-packages-work)
- [🟡 Q27 - What are declaration merging and module augmentation?](#-q27-what-are-declaration-merging-and-module-augmentation)
- [🟡 Q28 - How do `import type`, `verbatimModuleSyntax`, and `isolatedModules` work?](#-q28-how-do-import-type-verbatimmodulesyntax-and-isolatedmodules-work)
- [🟡 Q29 - How do you safely validate untrusted runtime data (APIs, forms, storage)?](#-q29-how-do-you-safely-validate-untrusted-runtime-data-apis-forms-storage)
- [🟡 Q30 - How do you properly type errors in `try/catch`, Promises, and `async/await`?](#-q30-how-do-you-properly-type-errors-in-trycatch-promises-and-asyncawait)

### 🔴 Advanced (12)

- [🔴 Q31 - How does the `infer` keyword work inside conditional types?](#-q31-how-does-the-infer-keyword-work-inside-conditional-types)
- [🔴 Q32 - How do recursive types work (`DeepReadonly<T>` and `Path<T>`)?](#-q32-how-do-recursive-types-work-deepreadonlyt-and-patht)
- [🔴 Q33 - How do covariance, contravariance, invariance, and bivariance work?](#-q33-how-do-covariance-contravariance-invariance-and-bivariance-work)
- [🔴 Q34 - How do you make invalid states unrepresentable in TypeScript?](#-q34-how-do-you-make-invalid-states-unrepresentable-in-typescript)
- [🔴 Q35 - What are `const` type parameters and `NoInfer<T>`, and when do you need them?](#-q35-what-are-const-type-parameters-and-noinfert-and-when-do-you-need-them)
- [🔴 Q36 - How do you type HOFs, event emitters, and polymorphic UI components?](#-q36-how-do-you-type-hofs-event-emitters-and-polymorphic-ui-components)
- [🔴 Q37 - What are TypeScript mixins, and when should you prefer composition?](#-q37-what-are-typescript-mixins-and-when-should-you-prefer-composition)
- [🔴 Q38 - How does TypeScript module resolution work (`bundler` vs `nodenext`)?](#-q38-how-does-typescript-module-resolution-work-bundler-vs-nodenext)
- [🔴 Q39 - How do Project References and `isolatedDeclarations` scale large monorepos?](#-q39-how-do-project-references-and-isolateddeclarations-scale-large-monorepos)
- [🔴 Q40 - How do you diagnose and fix slow TypeScript builds and IDE lag?](#-q40-how-do-you-diagnose-and-fix-slow-typescript-builds-and-ide-lag)
- [🔴 Q41 - How do you migrate a large JavaScript codebase to TypeScript safely?](#-q41-how-do-you-migrate-a-large-javascript-codebase-to-typescript-safely)
- [🔴 Q42 - What are the biggest modern TypeScript shifts (TS 5.5–7.0 & Go compiler)?](#-q42-what-are-the-biggest-modern-typescript-shifts-ts-5570--go-compiler)

---

## Interview Questions

### 🟢 Q1. What is TypeScript, and how does it work at compile time vs runtime?

**Answer:**
TypeScript is a statically typed superset of JavaScript that checks your code before it runs and strips away all type annotations when compiling to plain JavaScript.

- **Compile-time safety:** catches typos, missing properties, null/undefined crashes, and wrong function arguments while you write code or run CI.
- **Type erasure (zero runtime overhead):** interfaces, type aliases, and type annotations completely disappear in the emitted JavaScript. Browsers never see TypeScript types.
- **Better tooling & refactoring:** editors get accurate autocomplete, jump-to-definition, and safe symbol renames across large codebases.
- **Important mental model:** because types are erased at runtime, TypeScript **cannot** validate external data (API responses, `JSON.parse`, `localStorage`, URL params) on its own — you still need runtime checks at system boundaries (see Q29).
- **Exceptions that DO emit runtime JS:** `enum`, `namespace` with values, and class parameter properties (`constructor(public x: number)`) generate actual JS code. Modern TypeScript encourages **erasable syntax** (see Q7 and Q42) so tools like Node.js can run `.ts` files by simply stripping types.

---

### 🟢 Q2. How do basic types and `any`, `unknown`, `never`, and `void` differ?

**Answer:**
TypeScript builds on JavaScript's primitives (`string`, `number`, `boolean`, `bigint`, `symbol`, `undefined`, `null`) plus arrays, tuples, and objects, and adds four special types — `any`, `unknown`, `never`, and `void` — that control how strictly values are checked.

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

**Answer:**
TypeScript automatically figures out most types from your values (**type inference**), so you should let it infer local variables and only write explicit **type annotations** where contracts matter or inference falls short.

- **Let TypeScript infer:** local `const`/`let` variables initialized right away, loop variables, and callback parameters whose types come from context (**contextual typing**, e.g. `arr.map((item) => item.id)`).
- **Annotate explicitly:**
  - **Function parameters** (TypeScript cannot guess these without contextual typing).
  - **Public/exported function return types** — prevents accidental API breaks and speeds up the compiler (see Q40).
  - **Empty collections or uninitialized variables** — `const ids: string[] = [];` (otherwise inferred as `any[]` or `never[]`).
  - **Complex state or object literals** where you want excess property checks (see Q22).

```typescript
// ✅ Good: inferred cleanly
const count = 0; // number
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

- **Conflict behavior:** if two extended interfaces define the same property with incompatible types, TypeScript immediately errors. Intersecting two `type`s with `&` silently narrows the conflicting property to `never`.
- **Rule of thumb:** pick one consistent team style — many teams use `interface` for object/class contracts (faster compiler caching for big hierarchies, cleaner error messages) and `type` for unions, tuples, and utility/computed types.

---

### 🟢 Q5. What are union (`|`) and intersection (`&`) types?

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

- **Common follow-up:** unions are the foundation for **discriminated unions** (see Q21), where a shared tag property lets TypeScript narrow cleanly across every branch.

---

### 🟢 Q6. What are tuples, literal types, and `readonly` modifiers?

**Answer:**
**Tuples** are fixed-length arrays where each position has a known type, **literal types** narrow a type down to an exact value like `"POST"` or `200`, and **`readonly`** stops your code from mutating properties or array elements at compile time.

```typescript
// Literal types: exact values instead of any string/number
type HttpMethod = "GET" | "POST" | "PUT" | "DELETE";
type DiceRoll = 1 | 2 | 3 | 4 | 5 | 6;

// Tuples: fixed length & position types (named elements improve readability)
type Coordinate = [x: number, y: number];
const point: Coordinate = [10, 20];

// Variadic / labeled tuple with optional trailing element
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
- **`readonly` is shallow and compile-time only:** just like `const`, it does not freeze nested objects at runtime — use `Object.freeze()` if you need runtime immutability, or `DeepReadonly<T>` (see Q32) for deep compile-time checks.

---

### 🟢 Q7. How do `enum`, `const enum`, and `as const` unions compare?

**Answer:**
TypeScript `enum`s emit extra runtime JavaScript code and have tricky quirks, so modern TypeScript codebases usually prefer **`as const` objects with literal unions**, which give you the same autocomplete with zero runtime overhead and full compatibility with type-stripping runtimes.

| Feature | String/Numeric `enum` | `const enum` | `as const` object + union |
| --- | --- | --- | --- |
| Emits extra runtime JS? | Yes (IIFE object) | Inlined away | Plain JS object (tree-shakeable) |
| Works with `isolatedModules` / Vite / esbuild / Node strip-types? | Partial (fails `--erasableSyntaxOnly`) | ❌ Breaks single-file transpilers | ✅ Yes |
| Numeric enum type safety | Weak (any `number` assignable in older TS; reverse mappings) | Same numeric quirks | ✅ Exact literal values only |
| Pass plain string literal directly? | ❌ No (must import enum) | ❌ No | ✅ Yes (`"admin"`) |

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

**Answer:**
A **type assertion** (`value as Type`) tells the compiler "trust me, treat this value as `Type`," and the **non-null assertion (`value!`)** strips `null` and `undefined` — neither performs any runtime check or conversion, so if you are wrong, your app crashes at runtime.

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

- **How TypeScript restricts `as`:** you can only assert between overlapping types (one must be assignable to the other); `as unknown as Target` bypasses that safeguard and should almost never appear outside tests.
- **Better alternatives:** use **type narrowing** (`if (el instanceof HTMLInputElement)`), **runtime validation** (Zod/Valibot for API payloads), or **`satisfies`** (see Q10) instead of reaching for `as` or `!`.

---

### 🟢 Q10. How do `as const` and `satisfies` work compared to `:` and `as`?

**Answer:**
`as const` locks a value down to its **narrowest readonly literal types**, while **`satisfies`** (TS 4.9+) checks that a value matches a type **without** throwing away its exact inferred shape.

| Approach | Validates shape? | Keeps exact literal/property types? | Safe from lying? |
| --- | --- | --- | --- |
| `const x: Type = ...` | ✅ Yes | ❌ Widens to `Type` | ✅ Yes |
| `const x = ... as Type` | ⚠️ Partial only | ❌ Overrides with `Type` | ❌ Can hide missing fields |
| `const x = ... satisfies Type` | ✅ Yes | ✅ Keeps exact inferred types | ✅ Yes |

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

### 🟢 Q11. How do `public`, `private`, `protected`, and `#private` differ?

**Answer:**
TypeScript's `public`, `private`, `protected`, and `readonly` control visibility at **compile time only**, whereas JavaScript's native `#field` syntax enforces true privacy at **runtime**.

| Modifier | Same class | Subclass | Outside | Enforced at runtime? |
| --- | --- | --- | --- | --- |
| `public` (default) | ✅ | ✅ | ✅ | N/A |
| `protected` | ✅ | ✅ | ❌ | ❌ Compile-time only |
| `private` | ✅ | ❌ | ❌ | ❌ Compile-time only |
| `#field` (JS native) | ✅ | ❌ | ❌ | ✅ Truly private at runtime |

```typescript
class Account {
  #pin = "1234"; // True JS runtime private field

  // Parameter properties: shorthand to declare & assign fields in one step
  constructor(
    public readonly id: string,
    protected balance: number,
    private internalTag: string,
  ) {}

  verifyPin(attempt: string): boolean {
    return this.#pin === attempt;
  }
}

class SavingsAccount extends Account {
  addInterest(rate: number): void {
    this.balance *= 1 + rate; // ✅ protected is accessible in subclasses
    // this.internalTag;      // ❌ Error: private
    // this.#pin;             // ❌ Error: private identifier
  }
}
```

- **`private` loophole:** at runtime, `(account as any).internalTag` still exists on the object and shows up in `Object.keys()` / `JSON.stringify()`. A `#pin` field is hidden from `Object.keys()`, `JSON.stringify()`, and bracket access.
- **Note on parameter properties:** `constructor(private x: number)` generates runtime JS code, so it is disallowed under `--erasableSyntaxOnly` (TS 5.8+). Write normal field declarations if you target native Node.js type-stripping.
- **Bonus — `override` keyword:** marking a subclass method `override speak()` tells TypeScript to error if the base class removes or renames `speak` (especially useful with `"noImplicitOverride": true`).

---

### 🟢 Q12. What is the difference between `interface` and `abstract class`?

**Answer:**
An **`interface`** is a compile-time-only contract with zero runtime code, while an **`abstract class`** is a real runtime class that can hold shared state, constructors, and concrete methods alongside `abstract` methods subclasses must implement.

| Feature | `interface` | `abstract class` |
| --- | --- | --- |
| Exists at runtime? | ❌ Erased during compilation | ✅ Yes (emits a JS class) |
| Can contain implementation/state? | ❌ Signatures only | ✅ Concrete methods, fields, constructor |
| Access modifiers (`protected`/`private`) | ❌ Public shape only | ✅ Full modifiers |
| Multiple inheritance on a class | `implements A, B, C` (many) | `extends Base` (only one) |
| Works with `instanceof` / DI tokens? | ❌ No | ✅ Yes (e.g., Angular DI token) |

```typescript
// Interface: pure compile-time contract
interface Disposable {
  dispose(): void;
}

// Abstract class: shared logic + required abstract method
abstract class BaseStore<T> implements Disposable {
  protected items: T[] = [];

  abstract load(): Promise<void>;

  getAll(): readonly T[] {
    return this.items;
  }

  dispose(): void {
    this.items = [];
  }
}

class UserStore extends BaseStore<{ id: string }> {
  async load(): Promise<void> {
    this.items = [{ id: "1" }];
  }
}
```

- **When to use which:** default to `interface` (or `type`) for data shapes and lightweight contracts. Use `abstract class` only when you genuinely need shared runtime implementation or a runtime token (like an Angular dependency injection token).

---

### 🟢 Q13. What does `"strict": true` enable, and what stricter flags live outside it?

**Answer:**
`"strict": true` in `tsconfig.json` turns on TypeScript's core family of safety checks (and became the default in TypeScript 6.0), catching the majority of `null`, `any`, and `this` bugs — while a few even stricter opt-in flags live outside it.

#### Enabled automatically by `"strict": true`
- **`strictNullChecks`** — `null` and `undefined` are distinct types, not silently assignable to every type (the single most impactful flag).
- **`noImplicitAny`** — errors whenever TypeScript cannot infer a type and would otherwise silently fall back to `any`.
- **`strictFunctionTypes`** — checks function parameters contravariantly instead of bivariantly (catches unsafe callback bugs; see Q33).
- **`strictBindCallApply`** — type-checks the arguments passed to `.bind()`, `.call()`, and `.apply()`.
- **`strictPropertyInitialization`** — ensures class properties are initialized in the constructor or at declaration (requires `strictNullChecks`).
- **`noImplicitThis`** — errors when `this` has an implicit `any` type.
- **`useUnknownInCatchVariables`** — types `catch (err)` as `unknown` instead of `any` (TS 4.4+).
- **`alwaysStrict`** — parses files in JS strict mode and emits `"use strict"`.
- **`strictBuiltinIteratorReturn`** — types built-in iterator `.next()` return values as `undefined` instead of `any` (TS 5.6+).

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

### 🟡 Q14. How do type narrowing and type guards work?

**Answer:**
**Type narrowing** is how TypeScript automatically refines a wide type (like `string | number | null`) into a more specific type inside conditional branches by tracking **type guards** through control-flow analysis.

#### Built-in type guards
- **`typeof x === "string"`** — narrows primitives (`string`, `number`, `boolean`, `bigint`, `symbol`, `undefined`, `function`).
- **`x instanceof Date`** — narrows class instances via prototype chain.
- **`"role" in user`** — narrows union members by checking if a property exists.
- **Equality & truthiness checks** — `if (x !== null)`, `if (x)`, `Array.isArray(x)`.
- **Discriminant checks** — `if (state.status === "success")` (see Q21).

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
    typeof (val as ApiError).code === "number"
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

### 🟡 Q15. What are generics, constraints (`extends`), and default type params?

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

- **Why `extends` is a constraint, not inheritance:** `<T extends { id: string }>` simply means "any type `T` that at least has an `id: string` property."
- **Real-world examples:** `Promise<T>`, `Array<T>`, `HttpClient.get<User[]>()`, `Signal<T>`, `useState<User | null>(null)`.
- **Bonus:** TypeScript 5.0+ also supports **`<const T>`** type parameters to preserve literal types without forcing callers to write `as const` (see Q35).

---

### 🟡 Q16. How do `keyof`, `typeof`, and indexed access types (`T[K]`) work together?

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

### 🟡 Q17. What are the key utility types, and how do `Omit` and `Exclude` differ?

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
| `NoInfer<T>` | Generic param | Blocks inference at a specific site (TS 5.4+; see Q35) |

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

### 🟡 Q18. What are mapped types, modifiers, and key remapping (`as`)?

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

type UserGetters = Getters<User>; // { getId: () => string; getName: () => string | undefined; getAge: () => number }
type UserStrings = StringFieldsOnly<User>; // { readonly id: string }
```

- **Why `string & K`?** Because `keyof T` can include `number` and `symbol` keys, and template literals like `Capitalize<...>` only accept `string` keys. Intersecting with `string` safely filters out symbol keys.

---

### 🟡 Q19. What are template literal types, and where are they useful?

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

### 🟡 Q20. What are conditional types, and how do distributive conditional types work?

**Answer:**
A **conditional type** is an `if/else` ternary for types (`T extends U ? X : Y`), and when `T` is a naked generic parameter holding a union, TypeScript **distributes** the check across every union member individually.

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
```

- **Why distribution matters in real life:** built-in `Exclude<T, U>` (`T extends U ? never : T`) and `NonNullable<T>` work *because* of distribution — each union member is tested one by one, and `never` drops out of the resulting union.
- **Classic gotcha:** `IsString<string | number>` evaluates to `boolean` (`true | false`), NOT `false`! Wrapping `[T] extends [string]` gives `false` when you want to test the entire union together.

---

### 🟡 Q21. What are discriminated unions, and how do you enforce exhaustive checking?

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

### 🟡 Q22. How does structural typing differ from nominal typing?

**Answer:**
TypeScript uses **structural typing** ("duck typing"), meaning two types are compatible if they have the same **shape** — not the same name — while **excess property checking** adds an extra guardrail that rejects unknown fields on fresh object literals.

- **Nominal typing (Java, C#):** compatibility depends on explicit declarations (`class A extends B` or `implements`). Two classes with identical fields are incompatible.
- **Structural typing (TypeScript):** if `A` has at least all the properties `B` requires, `A` is assignable to `B`, even with completely different names.
- **Excess property checking (the #1 follow-up):** passing a **fresh object literal** with an extra field fails, whereas storing it in a variable first succeeds because TypeScript treats the variable as a structural subtype!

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

---

### 🟡 Q23. How do index signatures, `Record<K, V>`, and `noUncheckedIndexedAccess` work?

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

### 🟡 Q24. How do `object`, `Object`, `{}`, and `Record<string, unknown>` differ?

**Answer:**
`{}` and `Object` accept **almost anything except `null` and `undefined`** (including numbers and strings!), `object` means any non-primitive, and **`Record<string, unknown>`** is what you usually want when you mean a plain key-value object.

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

- **Modern tip:** in TS 4.8+, `{}` is occasionally used intentionally inside generic intersections like `T & {}` to mean `NonNullable<T>` — outside that idiom, avoid `{}` and `Object` as parameter types!

---

### 🟡 Q25. How do TypeScript decorators work (standard ES decorators vs legacy)?

**Answer:**
**Decorators** are `@fn` annotations that wrap or inspect classes, methods, fields, or accessors at declaration time — and TypeScript supports **two different versions**: modern **ECMAScript Stage 3 decorators** (TS 5.0+, default) and **legacy `experimentalDecorators`**.

| Feature | Standard ES Decorators (TS 5.0+) | Legacy `experimentalDecorators` |
| --- | --- | --- |
| `tsconfig.json` flag needed? | None (enabled by default) | `"experimentalDecorators": true` |
| Signature | `(value, context: DecoratorContext)` | `(target, propertyKey, descriptor)` |
| Parameter decorators (`@Inject()`)? | ❌ Not part of Stage 3 spec | ✅ Supported |
| `emitDecoratorMetadata` (`reflect-metadata`)? | ❌ Not supported (uses `context.metadata`) | ✅ Supported (used by NestJS, TypeORM) |

```typescript
// ✅ Modern Standard ES Method Decorator (TS 5.0+, no compiler flag needed)
function logged<This, Args extends unknown[], Return>(
  originalMethod: (this: This, ...args: Args) => Return,
  context: ClassMethodDecoratorContext<This, (this: This, ...args: Args) => Return>,
) {
  const methodName = String(context.name);
  return function (this: This, ...args: Args): Return {
    console.log(`Calling ${methodName} with`, args);
    return originalMethod.call(this, ...args);
  };
}

class Calculator {
  @logged
  add(a: number, b: number): number {
    return a + b;
  }
}
```

- **Angular nuance interviewers check:** Angular still supports legacy decorators (`@Component`, `@Injectable`), and modern Angular (Ivy) compiles them **at build time** (`ngtsc`) rather than needing `reflect-metadata` at runtime in production. Meanwhile, Angular 17–20+ moved component APIs like inputs/outputs/queries toward signal functions (`input()`, `output()`, `viewChild()`) instead of decorators.

---

### 🟡 Q26. How do `.d.ts` declaration files, `declare`, and `@types/*` packages work?

**Answer:**
**Declaration files (`.d.ts`)** contain only type signatures — no runtime JavaScript — so TypeScript knows the shape of compiled JS libraries, globals, or non-code assets like CSS modules and SVGs.

- **`declare` keyword:** tells TypeScript "this value, variable, or module exists at runtime — don't emit code for it, just check types against it."
- **`@types/*` (DefinitelyTyped):** community-maintained `.d.ts` packages for JS libraries that don't ship their own types (e.g., `npm i -D @types/lodash`). Modern packages increasingly ship their own `.d.ts` files via `package.json` `"types"` / `"exports"`.
- **Generating your own `.d.ts`:** set `"declaration": true` (and `"declarationMap": true` for Go-to-Definition) in `tsconfig.json` when publishing a library.

```typescript
// env.d.ts — typing globals and bundler asset imports
declare global {
  interface Window {
    __APP_VERSION__: string;
  }
}

declare module "*.svg" {
  const src: string;
  export default src;
}

declare module "untyped-legacy-lib" {
  export function formatCurrency(amount: number, currency: string): string;
}

export {}; // Marks this file as a module so `declare global` works
```

- **Important rule:** a `.d.ts` file with no top-level `import` or `export` is treated as a **global script** (ambient). Adding `export {}` turns it into a module so declarations don't accidentally leak into the global scope.

---

### 🟡 Q27. What are declaration merging and module augmentation?

**Answer:**
**Declaration merging** is TypeScript's ability to combine multiple declarations with the same name (especially `interface`s), and **module augmentation** uses that feature to safely add custom properties to third-party libraries or browser globals without editing `node_modules`.

```typescript
// 1. Basic interface declaration merging
interface Metrics {
  pageViews: number;
}
interface Metrics {
  uniqueVisitors: number;
}
// Merged Metrics has both pageViews and uniqueVisitors

// 2. Module augmentation: extending a third-party library's types (e.g., Express)
import "express-serve-static-core";

declare module "express-serve-static-core" {
  interface Request {
    currentUser?: { id: string; role: "admin" | "user" };
  }
}

// 3. Global augmentation: adding custom fields to globalThis / Window
declare global {
  interface Window {
    analytics?: { track(event: string): void };
  }
}
export {};
```

- **Limitations of module augmentation:** you can merge new members into existing exported interfaces or namespaces, and declare new exports, **but** you cannot modify `type` aliases (they don't merge) and you cannot change the type of an existing property to an incompatible one.
- **Common real-world uses:** adding `req.user` in Express, custom theme tokens in MUI/styled-components, custom route meta fields in Vue/Angular Router, or custom matchers in Vitest/Jest.

---

### 🟡 Q28. How do `import type`, `verbatimModuleSyntax`, and `isolatedModules` work?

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

### 🟡 Q29. How do you safely validate untrusted runtime data (APIs, forms, storage)?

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

### 🟡 Q30. How do you properly type errors in `try/catch`, Promises, and `async/await`?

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

- **Why `Promise<T>` doesn't have a rejection generic (`Promise<T, E>`):** any runtime bug inside an `async` function (like `TypeError` or network failure) can reject a Promise with arbitrary errors, so TypeScript intentionally avoids checked exceptions. When callers *must* handle known error cases, return a typed **`Result<T, E>`** discriminated union instead of throwing!

---

### 🔴 Q31. How does the `infer` keyword work inside conditional types?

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

// 5. TS 4.7+: `infer` with `extends` constraints inside template literals
type ParseLeadingNumber<S extends string> =
  S extends `${infer N extends number}${string}` ? N : never;
type Code = ParseLeadingNumber<"404 Not Found">; // 404 (number literal!)
```

- **Where `infer` is allowed:** only inside the `extends` clause of a conditional type, and the inferred type variable is only in scope inside the **true** branch (`? ...`).
- **Multiple `infer` positions:** if the same `infer U` appears twice in covariant positions (like `[infer U, infer U]`), TypeScript infers a **union** (`string | number`); in contravariant positions (function parameters), it infers an **intersection**.

---

### 🔴 Q32. How do recursive types work (`DeepReadonly<T>` and `Path<T>`)?

**Answer:**
A **recursive type** references itself inside its own definition to walk nested structures of arbitrary depth — and the key to making them production-safe is handling **base cases** (primitives, functions, `Date`, arrays) and avoiding TypeScript's recursion-depth limit.

```typescript
// 1. Production-safe DeepReadonly<T>: preserves functions, Dates, RegExps, and handles arrays/Maps/Sets
type Primitive = string | number | boolean | bigint | symbol | undefined | null;

type DeepReadonly<T> = T extends Primitive | Function | Date | RegExp
  ? T
  : T extends ReadonlyMap<infer K, infer V>
    ? ReadonlyMap<DeepReadonly<K>, DeepReadonly<V>>
    : T extends ReadonlySet<infer V>
      ? ReadonlySet<DeepReadonly<V>>
      : T extends readonly (infer U)[]
        ? readonly DeepReadonly<U>[]
        : { readonly [K in keyof T]: DeepReadonly<T[K]> };

interface Config {
  db: { host: string; ports: number[] };
  createdAt: Date;
  onReady: () => void;
}
type FrozenConfig = DeepReadonly<Config>;
// FrozenConfig["db"]["ports"] is readonly number[]; Date & onReady stay intact!

// 2. Safe dot-path union Path<T>: stops at non-plain objects & prevents infinite recursion with a depth tuple
type PlainObject = Record<string, unknown>;
type PrevDepth = [never, 0, 1, 2, 3, 4, 5];

type Path<T, Depth extends number = 5> = Depth extends 0
  ? never
  : {
      [K in keyof T & string]: T[K] extends PlainObject
        ? T[K] extends readonly unknown[] | Date | Function
          ? K
          : K | `${K}.${Path<T[K], PrevDepth[Depth]>}`
        : K;
    }[keyof T & string];

type UserPaths = Path<{ id: string; address: { city: string; zip: string }; tags: string[] }>;
// "id" | "address" | "address.city" | "address.zip" | "tags"
```

- **Why naive `T[K] extends object` breaks `Path<T>`:** in TypeScript, arrays, `Date`, and `Function` all extend `object`, so recursing on them explodes into `"tags.map" | "createdAt.toISOString" | ...` or triggers `TS2589: Type instantiation is excessively deep and possibly infinite`.
- **Tail-recursion optimization (TS 4.5+):** conditional types that return a direct recursive call (like `DeepFlatten<T> = T extends readonly (infer E)[] ? DeepFlatten<E> : T`) get a much higher recursion limit (~1,000 levels vs ~50 for non-tail recursion).

---

### 🔴 Q33. How do covariance, contravariance, invariance, and bivariance work?

**Answer:**
**Variance** describes how subtyping of a generic type `Box<T>` relates to subtyping of `T`: if `Dog` is a subtype of `Animal`, can you pass `Box<Dog>` where `Box<Animal>` is expected?

| Variance | Direction (given `Dog extends Animal`) | Where it happens in TypeScript |
| --- | --- | --- |
| **Covariant** | `Box<Dog>` → `Box<Animal>` (same direction) | Return types, `readonly` properties/arrays, `Promise<T>` |
| **Contravariant** | `Fn<Animal>` → `Fn<Dog>` (reversed direction) | Function parameters under `strictFunctionTypes` |
| **Invariant** | Neither direction is allowed | Mutable read + write containers (`{ get(): T; set(v: T): void }`) |
| **Bivariant** | Both directions allowed (unsound!) | Method shorthand syntax (`handle(x: T): void`) |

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

### 🔴 Q34. How do you make invalid states unrepresentable in TypeScript?

**Answer:**
Making invalid states unrepresentable means designing your types so **impossible combinations fail to compile** instead of relying on runtime `if` checks and comments to prevent bugs.

#### Four high-leverage patterns interviewers look for
1. **Discriminated unions over boolean flags:** replace `{ isLoading: boolean; data?: T; error?: Error }` with explicit mutually exclusive states (see Q21).
2. **Mutually exclusive component props:** prevent callers from passing conflicting props (like both `href` and `onClick`, or `iconOnly` without `aria-label`).
3. **Non-empty arrays (`[T, ...T[]]`):** guarantee at least one element exists so `[0]` is never `undefined`.
4. **Branded types for validated/opaque values:** distinguish `UserId` from `OrderId`, or `Email` from raw `string` (see Q22).

```typescript
// Mutually exclusive UI props: a Button is EITHER a link OR a click action, never both
type ButtonProps =
  | { as: "link"; href: string; onClick?: never }
  | { as: "button"; onClick: () => void; href?: never };

// Accessible icon-only button: forces `aria-label` when there is no visible label
type IconButtonProps =
  | { label: string; "aria-label"?: string }
  | { label?: undefined; "aria-label": string };

// Non-empty tuple: guarantees items[0] is always T (never undefined)
type NonEmptyArray<T> = readonly [T, ...T[]];

function head<T>(items: NonEmptyArray<T>): T {
  return items[0]; // Always T, even with noUncheckedIndexedAccess!
}

head([10, 20]); // ✅ 10
// head([]);    // ❌ Compile error: source has 0 elements but target requires 1
```

- **Interview takeaway:** whenever you write defensive code like `if (a && b) throw new Error("cannot pass both")`, ask whether a union type can eliminate that bug at compile time instead.

---

### 🔴 Q35. What are `const` type parameters and `NoInfer<T>`, and when do you need them?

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

- **Why library & design-system authors love both:** `<const T>` removes boilerplate `as const` from caller code (great for router tables, schema builders, state machines), and `NoInfer<T>` enforces that one parameter is the **source of truth** while secondary parameters (defaults, initial selections, comparators) must conform to it.

---

### 🔴 Q36. How do you type HOFs, event emitters, and polymorphic UI components?

**Answer:**
Typing real frontend abstractions combines **generic constraints**, **`Parameters`/`ReturnType`**, **mapped event maps**, and **generic component props** so callers get full autocomplete with zero `any`.

#### 1. Higher-order function (preserving exact arguments)
```typescript
function debounce<TArgs extends unknown[]>(
  fn: (...args: TArgs) => void,
  delayMs: number,
): (...args: TArgs) => void {
  let timer: ReturnType<typeof setTimeout> | undefined;
  return (...args: TArgs) => {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), delayMs);
  };
}

const search = debounce((query: string, page: number) => {}, 300);
search("typescript", 1); // ✅ Full parameter inference!
```

#### 2. Strongly typed Event Emitter
```typescript
class TypedEmitter<Events extends Record<string, unknown>> {
  private listeners = new Map<keyof Events, Set<(payload: any) => void>>();

  on<K extends keyof Events>(event: K, handler: (payload: Events[K]) => void): void {
    const set = this.listeners.get(event) ?? new Set();
    set.add(handler);
    this.listeners.set(event, set);
  }

  emit<K extends keyof Events>(event: K, payload: Events[K]): void {
    this.listeners.get(event)?.forEach((fn) => fn(payload));
  }
}

type AppEvents = {
  login: { userId: string };
  logout: void;
};

const bus = new TypedEmitter<AppEvents>();
bus.on("login", (e) => console.log(e.userId)); // `e` is inferred as { userId: string }!
```

#### 3. Polymorphic UI component pattern (`as` prop)
```typescript
// Framework-agnostic idea (commonly asked in React / design-system interviews):
// Merge own props with the target element's native props, letting own props win on collisions
type PolymorphicProps<TElementProps, TOwnProps> = TOwnProps &
  Omit<TElementProps, keyof TOwnProps>;

interface AnchorProps {
  href: string;
  target?: string;
}
interface BoxOwnProps<E extends string> {
  as?: E;
  padding?: number;
}

type LinkBoxProps = PolymorphicProps<AnchorProps, BoxOwnProps<"a">>;
// Has `as?: "a"`, `padding?: number`, `href: string`, `target?: string`
```

- **Why `Omit<TElementProps, keyof TOwnProps>` matters:** if your custom component defines a prop like `color` or `size` that conflicts with an HTML attribute of the same name, `Omit` prevents an unusable intersection (`string & number` → `never`).

---

### 🔴 Q37. What are TypeScript mixins, and when should you prefer composition?

**Answer:**
A **mixin** is a factory function that takes a base class constructor and returns a new subclass adding extra fields or methods — letting you compose class behavior without multiple inheritance, though plain **composition** is usually simpler and safer.

```typescript
// Standard TypeScript mixin constructor type
type Constructor<T = object> = new (...args: any[]) => T;

function Timestamped<TBase extends Constructor>(Base: TBase) {
  return class extends Base {
    createdAt = new Date();
    updatedAt = new Date();

    touch(): void {
      this.updatedAt = new Date();
    }
  };
}

function Activatable<TBase extends Constructor>(Base: TBase) {
  return class extends Base {
    isActive = false;
    activate(): void {
      this.isActive = true;
    }
  };
}

class Document {
  constructor(public title: string) {}
}

const TrackedDocument = Activatable(Timestamped(Document));
const doc = new TrackedDocument("RFC-01");
doc.activate();
doc.touch();
```

- **TypeScript mixin requirement:** the mixin constructor parameter MUST be `...args: any[]` (TypeScript requires this for mixin classes).
- **When to prefer composition over mixins:** mixins can hide where methods came from, collide on property names, and produce verbose compiler types. In modern frontend apps (Angular DI services, React hooks, plain helper functions), **composition** (injecting collaborators or composing functions) is almost always cleaner unless you're building a class-based library (like Lit or Angular Material CDK).

---

### 🔴 Q38. How does TypeScript module resolution work (`bundler` vs `nodenext`)?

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

- **Why `"nodenext"` asks for `.js` in `.ts` imports:** historically `tsc` didn't rewrite import paths, so `import { x } from "./utils.js"` matched the emitted JS file at runtime. Since **TS 5.7**, enabling `"rewriteRelativeImportExtensions": true` lets you write `./utils.ts` and have `tsc` rewrite it to `./utils.js` during emit (and works seamlessly with Node's native TS runner).
- **Watch out for `paths` aliases (`@/*`):** `tsconfig.json` `paths` only tells TypeScript where to find types — it does **not** rewrite runtime JS imports! Your bundler (Vite/webpack) or `package.json` `#imports` must also be configured to resolve them.

---

### 🔴 Q39. How do Project References and `isolatedDeclarations` scale large monorepos?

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
- With `"isolatedDeclarations": true`, TypeScript requires explicit type annotations on **exported** functions and variables so fast non-TS tools (oxc, SWC, esbuild) can emit `.d.ts` files for every file **in parallel**, while full type-checking runs concurrently in CI.

---

### 🔴 Q40. How do you diagnose and fix slow TypeScript builds and IDE lag?

**Answer:**
Treat slow type-checking like any other performance issue: **measure first** with TypeScript's built-in profiler (`--extendedDiagnostics` and `--generateTrace`), then eliminate expensive type-level computations and overly broad file scans.

#### Step 1: Measure where time goes
```bash
# Prints check time, bind time, memory usage, and total instantiations
tsc --noEmit --extendedDiagnostics

# Generates a Chrome DevTools / Perfetto trace showing exact slow files & types
tsc --noEmit --generateTrace ./ts-trace
```

#### Step 2: Highest-impact fixes
- **Annotate exported function return types:** stops TypeScript from re-inferring massive return types across every file that imports the function.
- **Prefer `interface extends` over `&` intersections for large object types:** TypeScript caches `interface` relationships internally, whereas `&` intersections are frequently recomputed and flattened.
- **Tame giant unions & template literal explosions:** avoid crossing large unions (`${IconName}-${Size}-${Variant}`) or deep recursive conditional types on hot paths.
- **Tighten `include` / `exclude` and `types`:** prevent TS from scanning `dist/`, generated folders, or auto-loading dozens of unused `@types/*` packages (note: TS 6.0 defaults `"types": []` for this exact reason).
- **Use Project References + `incremental: true`** (see Q39) and `"skipLibCheck": true` to avoid re-checking third-party `node_modules/**/*.d.ts` files on every build.

---

### 🔴 Q41. How do you migrate a large JavaScript codebase to TypeScript safely?

**Answer:**
Never freeze feature work for a "big-bang rewrite" — add TypeScript beside JavaScript with `allowJs`, protect new code with strict rules right away, and convert existing files from the **leaves** (utilities/models) inward to the **roots** (pages/app shell).

#### Proven step-by-step migration playbook
1. **Set up dual-mode tooling:** add `tsconfig.json` with `"allowJs": true`, `"checkJs": false`, and `"noEmit": true` (if your bundler handles compilation). Run `tsc --noEmit` in CI immediately.
2. **Start with zero-risk wins:** add `// @ts-check` + JSDoc annotations to critical `.js` files first if you want type safety before renaming files.
3. **Require TypeScript for all NEW files:** enforce a lint/CI rule so the JS footprint only shrinks over time.
4. **Convert bottom-up (leaf → root):** migrate shared helpers, API types, and domain models first so every higher-level component you convert next immediately benefits from real types.
5. **Ratchet strictness upward instead of blocking on day 1:**
   - Start with `"strict": false` (or use a stricter `tsconfig.strict.json` for already-migrated folders).
   - Enable flags one by one as violations hit zero: `noImplicitThis` → `strictBindCallApply` → `noImplicitAny` → `strictNullChecks` → full `strict: true`.
   - Use `// @ts-expect-error` (not `// @ts-ignore`!) for temporary suppressions — `@ts-expect-error` automatically errors once the underlying issue is fixed, so dead suppressions get cleaned up!

---

### 🔴 Q42. What are the biggest modern TypeScript shifts (TS 5.5–7.0 & Go compiler)?

**Answer:**
Recent TypeScript releases (5.5 through 7.0) focus on **smarter inference**, **alignment with native JavaScript/Node.js type-stripping**, **stricter modern defaults**, and a **native Go rewrite of the compiler (`tsgo` / TypeScript 7.0)** for roughly 10x faster builds and IDE responsiveness.

| Version | Standout changes to know |
| --- | --- |
| **TS 5.5** | **Inferred type predicates** (`.filter((x) => x !== null)` narrows automatically!), **`isolatedDeclarations`** for parallel `.d.ts` emit, JSDoc `@import`, ES Set method types |
| **TS 5.6** | Disallowed always-truthy / always-nullish condition bugs, Iterator Helper types, `--noCheck` fast emit, `strictBuiltinIteratorReturn` |
| **TS 5.7** | **`rewriteRelativeImportExtensions`** (write `.ts` imports and emit `.js`), checks for never-initialized variables, ES2024 library types (`Promise.withResolvers`, `Object.groupBy`) |
| **TS 5.8** | **`--erasableSyntaxOnly`** — bans non-erasable constructs (`enum`, `namespace` with values, parameter properties) to match Node.js native type-stripping |
| **TS 5.9** | Support for ECMAScript **`import defer`** deferred module evaluation and refined Node/Buffer types |
| **TS 6.0** | Modernization bridge & final JS-based compiler release — **`strict: true` by default**, `"types": []` by default (faster startup), ES2025 library types (`RegExp.escape`) |
| **TS 7.0+** | **Native Go compiler & language service (Project Corsa)** — up to ~10x faster type-checking, build times, and editor startup with dramatically lower memory usage |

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

- **Why this matters in interviews:** showing you understand *why* teams avoid `enum`, prefer `verbatimModuleSyntax` + `erasableSyntaxOnly`, and prepare codebases for TS 6.0/7.0 signals genuine up-to-date senior awareness.
