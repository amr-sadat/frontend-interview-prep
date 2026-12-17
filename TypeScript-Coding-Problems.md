# 🚀 TypeScript Coding Interview Problems

> 🔴 Advanced & Tricky Only — Real-World Production Problems
> ⬜ Not Reviewed | ✅ Reviewed

Hands-on, senior-level TypeScript coding and type-design problems drawn from real production frontend applications — typed REST clients, typed routers, typed i18n engines, form controllers, design-system components, TanStack-style table columns, fluent plugin composers, and runtime schema validation. For conceptual TypeScript questions, see [TypeScript.md](TypeScript.md).

---

## Table of Contents

### 🔴 API Contracts, Routers & Runtime Boundaries (5)

- [🔴 P1 - Typed REST API client from an endpoint contract map](#-p1-typed-rest-api-client-from-an-endpoint-contract-map)
- [🔴 P2 - Typed URL router and link builder (`buildUrl`)](#-p2-typed-url-router-and-link-builder-buildurl)
- [🔴 P3 - Typed i18n engine (`t("checkout.greeting", { name, count })`)](#-p3-typed-i18n-engine-tcheckoutgreeting--name-count-)
- [🔴 P4 - Backend `snake_case` to frontend `camelCase` API mapper](#-p4-backend-snake_case-to-frontend-camelcase-api-mapper)
- [🔴 P5 - Mini Zod runtime schema validator with `Infer<S>`](#-p5-mini-zod-runtime-schema-validator-with-infers)

### 🔴 UI Components, Forms & State Modeling (5)

- [🔴 P6 - Typed nested form controller (`getValue`, `setValue`, `patch`)](#-p6-typed-nested-form-controller-getvalue-setvalue-patch)
- [🔴 P7 - Polymorphic design-system component (`<Button as="a">`)](#-p7-polymorphic-design-system-component-button-asa)
- [🔴 P8 - Multi-step checkout state machine and exhaustive reducer](#-p8-multi-step-checkout-state-machine-and-exhaustive-reducer)
- [🔴 P9 - Typed data table column builder (`ColumnDef<Row>`)](#-p9-typed-data-table-column-builder-columndefrow)
- [🔴 P10 - Typed analytics and event tracker (`track` with optional payloads)](#-p10-typed-analytics-and-event-tracker-track-with-optional-payloads)

### 🔴 SDKs & Fluent Architecture (1)

- [🔴 P11 - Type-safe fluent plugin and middleware composer](#-p11-type-safe-fluent-plugin-and-middleware-composer)

---

## Coding Problems

### 🔴 P1. Typed REST API client from an endpoint contract map

> **Status:** ⬜ Not Reviewed

**Problem:** Define your backend API endpoints once (`"GET /orgs/:orgId/users/:userId"`, `"POST /orders"`), then build an `apiRequest` helper that automatically enforces URL path params, request body, return type, and runtime response validation (no unsafe `as` casts).

**Answer:**
```typescript
type ApiEndpoints = {
  "GET /orgs/:orgId/users/:userId": {
    response: { id: string; email: string; role: "admin" | "member" };
  };
  "POST /orders": {
    body: { items: { sku: string; qty: number }[]; couponCode?: string };
    response: { orderId: string; totalCents: number };
  };
};

type ExtractPath<K extends string> = K extends `${string} ${infer Path}` ? Path : never;

type PathParamNames<P extends string> =
  P extends `${string}:${infer Param}/${infer Rest}`
    ? Param | PathParamNames<Rest>
    : P extends `${string}:${infer Param}`
      ? Param
      : never;

type RequestOptions<K extends keyof ApiEndpoints & string> = ([
  PathParamNames<ExtractPath<K>>,
] extends [never]
  ? {}
  : { params: Record<PathParamNames<ExtractPath<K>>, string> }) &
  (ApiEndpoints[K] extends { body: infer B } ? { body: B } : {}) & {
    validate: (raw: unknown) => ApiEndpoints[K]["response"];
  };

async function apiRequest<K extends keyof ApiEndpoints & string>(
  endpoint: K,
  options: RequestOptions<K>,
): Promise<ApiEndpoints[K]["response"]> {
  const [method, rawPath] = endpoint.split(" ") as [string, string];
  const params = "params" in options ? (options.params as Record<string, string>) : {};
  const url = rawPath.replace(/:(\w+)/g, (_, key) => encodeURIComponent(params[key] ?? ""));
  const body = "body" in options ? JSON.stringify(options.body) : undefined;

  const res = await fetch(url, {
    method,
    headers: body ? { "Content-Type": "application/json" } : undefined,
    body,
  });
  if (!res.ok) throw new Error(`HTTP ${res.status}`);

  const json: unknown = await res.json();
  return options.validate(json); // validate at the runtime boundary!
}

// Usage: compile-time autocomplete & checks on endpoint, params, body, AND response:
// await apiRequest("GET /orgs/:orgId/users/:userId", {
//   params: { orgId: "acme", userId: "u_42" },
//   validate: parseUser,
// });
// await apiRequest("POST /orders", {
//   body: { items: [{ sku: "KB-01", qty: 1 }] },
//   validate: parseOrderResponse,
// });
```

**Why it's tricky & edge cases:**
- **Conditional required fields:** wrapping `[PathParamNames<...>] extends [never]` prevents distribution over `never`, so endpoints without `:param` don't demand a `params` object, while parameterized routes *require* every single param key.
- **Zero blind `as` casts:** pairing `const json: unknown = await res.json()` with a `validate` function guarantees backend schema drift is caught cleanly at the network boundary.

---

### 🔴 P2. Typed URL router and link builder (`buildUrl`)

> **Status:** ⬜ Not Reviewed

**Problem:** Build a `buildUrl(pattern, params)` helper for an app router that parses required (`:orgId`) and optional (`:tab?`) route parameters from the URL string, requiring `params` only when the route has at least one required param.

**Answer:**
```typescript
type Prettify<T> = { [K in keyof T]: T[K] } & {};

type PathSegments<P extends string> =
  P extends `${infer Head}/${infer Tail}` ? Head | PathSegments<Tail> : P;

type RequiredParamKeys<P extends string> =
  PathSegments<P> extends infer Seg
    ? Seg extends `:${infer Name}`
      ? Name extends `${string}?`
        ? never
        : Name
      : never
    : never;

type OptionalParamKeys<P extends string> =
  PathSegments<P> extends infer Seg
    ? Seg extends `:${infer Name}?`
      ? Name
      : never
    : never;

type RouteParams<P extends string> = Prettify<
  { [K in RequiredParamKeys<P>]: string } & {
    [K in OptionalParamKeys<P>]?: string;
  }
>;

type BuildUrlArgs<P extends string> = [RequiredParamKeys<P>] extends [never]
  ? [OptionalParamKeys<P>] extends [never]
    ? [] // Static route like "/settings" -> no 2nd arg needed
    : [params?: RouteParams<P>] // Only optional params -> 2nd arg optional
  : [params: RouteParams<P>]; // Has required params -> 2nd arg required

function buildUrl<P extends string>(pattern: P, ...args: BuildUrlArgs<P>): string {
  const params = (args[0] ?? {}) as Record<string, string | undefined>;
  return pattern
    .replace(/:(\w+)\??/g, (_, key) => {
      const value = params[key];
      return value !== undefined ? encodeURIComponent(value) : "";
    })
    .replace(/\/+/g, "/")
    .replace(/\/$/, "") || "/";
}

const u1 = buildUrl("/settings"); // ✅ no params arg required
const u2 = buildUrl("/orgs/:orgId/users/:userId/:tab?", { orgId: "acme", userId: "42" }); // ✅ tab is optional
const u3 = buildUrl("/orgs/:orgId/users/:userId/:tab?", { orgId: "acme", userId: "42", tab: "billing" }); // ✅
// buildUrl("/orgs/:orgId/users/:userId", { orgId: "acme" }); // ❌ Compile error: missing `userId`!
```

**Why it's tricky & edge cases:**
- **Three argument modes via variadic tuples (`BuildUrlArgs`):** static routes take 1 argument, optional-only routes take an optional 2nd argument, and routes with required params force callers to pass all required keys.
- **URL encoding & trailing slash cleanup:** `encodeURIComponent` stops parameter values containing `/` or `?` from corrupting the URL path.

---

### 🔴 P3. Typed i18n engine (`t("checkout.greeting", { name, count })`)

> **Status:** ⬜ Not Reviewed

**Problem:** Build a real-world localization helper `t(key, vars)` that autocompletes valid dot-notation keys from a nested translation object, extracts `{{placeholder}}` variable names from the matched string, and requires `{ ...vars }` **only** when the translation contains placeholders.

**Answer:**
```text
enMessages (as const)
  └─▶ LeafPaths    ──▶ "common.save" | "checkout.greeting" | ...
  └─▶ Lookup<K>    ──▶ "Hi {{name}}, you have {{count}} items..."
  └─▶ ExtractVars  ──▶ "name" | "count"
  └─▶ TranslateArgs ─▶ [vars: { name: str|num; count: str|num }] | []
```

```typescript
const enMessages = {
  common: {
    save: "Save changes",
  },
  checkout: {
    greeting: "Hi {{name}}, you have {{count}} items in your cart.",
    confirm: "Charge {{amount}} to card ending in {{last4}}?",
  },
} as const;

type Messages = typeof enMessages;

// 1. All leaf dot-paths in nested translation JSON
type LeafPaths<T> = {
  [K in keyof T & string]: T[K] extends string
    ? K
    : T[K] extends Record<string, unknown>
      ? `${K}.${LeafPaths<T[K]>}`
      : never;
}[keyof T & string];

// 2. Resolve the exact literal string at dot-path P
type Lookup<T, P extends string> = P extends `${infer Head}.${infer Rest}`
  ? Head extends keyof T
    ? Lookup<T[Head], Rest>
    : never
  : P extends keyof T
    ? T[P]
    : never;

// 3. Extract all `{{varName}}` placeholders from a template string
type ExtractVars<S extends string> =
  S extends `${string}{{${infer Var}}}${infer Rest}`
    ? Var | ExtractVars<Rest>
    : never;

type TranslateArgs<K extends LeafPaths<Messages>> = [
  ExtractVars<Lookup<Messages, K> & string>,
] extends [never]
  ? []
  : [vars: Record<ExtractVars<Lookup<Messages, K> & string>, string | number>];

function t<K extends LeafPaths<Messages>>(key: K, ...args: TranslateArgs<K>): string {
  const template = key.split(".").reduce<any>((obj, part) => obj[part], enMessages) as string;
  const vars = (args[0] ?? {}) as Record<string, string | number>;
  return template.replace(/\{\{(\w+)\}\}/g, (_, name) => String(vars[name] ?? ""));
}

t("common.save"); // ✅ no vars needed!
t("checkout.greeting", { name: "Ada", count: 3 }); // ✅ exact vars enforced!
// t("checkout.greeting", { name: "Ada" }); // ❌ Error: missing `count`!
// t("checkout.typo"); // ❌ Error: invalid translation key!
```

**Why it's tricky & edge cases:**
- **`as const` on `enMessages` is essential:** without `as const`, TypeScript widens `"Hi {{name}}..."` to `string`, so `ExtractVars` can't inspect the placeholders!
- **Combining 3 type-level primitives in one real feature:** recursive `LeafPaths` + recursive `Lookup` + template-literal `ExtractVars` + conditional variadic tuple args.

---

### 🔴 P4. Backend `snake_case` to frontend `camelCase` API mapper

> **Status:** ⬜ Not Reviewed

**Problem:** Convert raw backend `snake_case` JSON responses (with nested objects and arrays) into `camelCase` frontend models at **both** the type level and runtime without losing `Date`s or array element types.

**Answer:**
```typescript
type CamelCase<S extends string> =
  S extends `${infer Head}_${infer Tail}`
    ? `${Lowercase<Head>}${Capitalize<CamelCase<Tail>>}`
    : Lowercase<S>;

type DeepCamelCaseKeys<T> = T extends readonly (infer U)[]
  ? DeepCamelCaseKeys<U>[]
  : T extends Date | RegExp | Function
    ? T
    : T extends object
      ? {
          [K in keyof T as K extends string ? CamelCase<K> : K]: DeepCamelCaseKeys<T[K]>;
        }
      : T;

function toCamel(str: string): string {
  return str
    .toLowerCase()
    .replace(/_+([a-z0-9]?)/g, (_, ch: string) => ch.toUpperCase());
}

function camelizeKeys<T>(input: T): DeepCamelCaseKeys<T> {
  if (Array.isArray(input)) {
    return input.map((item) => camelizeKeys(item)) as DeepCamelCaseKeys<T>;
  }
  if (input === null || typeof input !== "object" || input instanceof Date || input instanceof RegExp) {
    return input as DeepCamelCaseKeys<T>;
  }
  const out: Record<string, unknown> = {};
  for (const [k, v] of Object.entries(input)) {
    out[toCamel(k)] = camelizeKeys(v);
  }
  return out as DeepCamelCaseKeys<T>;
}

const rawOrder = {
  order_id: "ord_9",
  shipping_address: { postal_code: "10001" },
  line_items: [{ unit_price: 2500, item_sku: "KB-01" }],
};

const order = camelizeKeys(rawOrder);
// Type: { orderId: string; shippingAddress: { postalCode: string }; lineItems: { unitPrice: number; itemSku: string }[] }
```

**Why it's tricky & edge cases:**
- **Order of conditional checks matters:** checking `readonly (infer U)[]` and `Date | RegExp | Function` *before* `T extends object` stops arrays and `Date`s from being mapped like plain objects while still recursing cleanly into TypeScript `interface`s (which don't extend `Record<string, unknown>`).
- **Type + runtime parity:** using `/_+([a-z0-9]?)/g` in `toCamel()` matches `CamelCase<S>` even on consecutive (`foo__bar`), leading (`_foo`), and trailing (`foo_`) underscores so runtime keys always agree with the static type.

---

### 🔴 P5. Mini Zod runtime schema validator with `Infer<S>`

> **Status:** ⬜ Not Reviewed

**Problem:** Build a runtime boundary validator (`s.object`, `s.string`, `s.number`, `s.array`, `s.optional`) for API responses and form submissions that validates untrusted `unknown` data at runtime **and** derives exact TypeScript types (with true `?` optional properties).

**Answer:**
```typescript
interface Schema<T> {
  readonly _type: T; // phantom field used purely for static inference
  parse(input: unknown, path?: string): T;
}

type Infer<S extends Schema<any>> = S["_type"];

type OptionalKeysOf<Shape extends Record<string, Schema<any>>> = {
  [K in keyof Shape]: undefined extends Infer<Shape[K]> ? K : never;
}[keyof Shape];

type ObjectInfer<Shape extends Record<string, Schema<any>>> = {
  [K in Exclude<keyof Shape, OptionalKeysOf<Shape>>]: Infer<Shape[K]>;
} & {
  [K in OptionalKeysOf<Shape>]?: Infer<Shape[K]>;
} extends infer O
  ? { [K in keyof O]: O[K] }
  : never;

const makeSchema = <T>(parse: Schema<T>["parse"]): Schema<T> =>
  ({ _type: undefined as unknown as T, parse });

const s = {
  string: () =>
    makeSchema<string>((input, path = "value") => {
      if (typeof input !== "string") throw new TypeError(`${path}: expected string`);
      return input;
    }),
  number: () =>
    makeSchema<number>((input, path = "value") => {
      if (typeof input !== "number" || !Number.isFinite(input)) {
        throw new TypeError(`${path}: expected finite number`);
      }
      return input;
    }),
  array: <T>(item: Schema<T>) =>
    makeSchema<T[]>((input, path = "value") => {
      if (!Array.isArray(input)) throw new TypeError(`${path}: expected array`);
      return input.map((v, i) => item.parse(v, `${path}[${i}]`));
    }),
  optional: <T>(inner: Schema<T>) =>
    makeSchema<T | undefined>((input, path = "value") =>
      input === undefined ? undefined : inner.parse(input, path),
    ),
  object: <Shape extends Record<string, Schema<any>>>(shape: Shape) =>
    makeSchema<ObjectInfer<Shape>>((input, path = "value") => {
      if (typeof input !== "object" || input === null || Array.isArray(input)) {
        throw new TypeError(`${path}: expected object`);
      }
      const out: Record<string, unknown> = {};
      for (const [key, fieldSchema] of Object.entries(shape)) {
        out[key] = fieldSchema.parse((input as Record<string, unknown>)[key], `${path}.${key}`);
      }
      return out as ObjectInfer<Shape>;
    }),
};

const CheckoutSchema = s.object({
  email: s.string(),
  items: s.array(s.object({ sku: s.string(), qty: s.number() })),
  couponCode: s.optional(s.string()),
});

type CheckoutPayload = Infer<typeof CheckoutSchema>;
// { email: string; items: { sku: string; qty: number }[]; couponCode?: string | undefined }
const validated = CheckoutSchema.parse({ email: "ada@example.com", items: [{ sku: "KB-01", qty: 2 }] });
```

**Why it's tricky & edge cases:**
- **Making optional fields truly `?`:** a naive mapped type `{ [K in keyof Shape]: Infer<Shape[K]> }` generates `{ couponCode: string | undefined }`, which still forces callers to pass the key! Separating `OptionalKeysOf` produces `{ couponCode?: string | undefined }`.
- **Actionable error paths:** threading `path` (`value.items[0].qty`) makes runtime validation errors easy to debug right from production logs.

---

### 🔴 P6. Typed nested form controller (`getValue`, `setValue`, `patch`)

> **Status:** ⬜ Not Reviewed

**Problem:** Build a form controller (like React Hook Form / Angular Reactive Forms) where `getValue("shipping.address.city")` returns `string`, `setValue("shipping.zip", 123)` fails because `zip` is a `string`, and `patch(...)` accepts a deep partial update.

**Answer:**
```typescript
type NonPlainObj = readonly unknown[] | Date | RegExp | Function;
type PrevDepth = [never, 0, 1, 2, 3, 4, 5];

type FieldPath<T, Depth extends number = 5> = Depth extends 0
  ? never
  : {
      [K in keyof T & string]: NonNullable<T[K]> extends object
        ? NonNullable<T[K]> extends NonPlainObj
          ? K
          : K | `${K}.${FieldPath<NonNullable<T[K]>, PrevDepth[Depth]>}`
        : K;
    }[keyof T & string];

type PathValue<T, P extends string> = P extends `${infer Head}.${infer Rest}`
  ? Head extends keyof T
    ? [Extract<T[Head], null | undefined>] extends [never]
      ? PathValue<NonNullable<T[Head]>, Rest>
      : PathValue<NonNullable<T[Head]>, Rest> | undefined
    : never
  : P extends keyof T
    ? T[P]
    : never;

type DeepPartial<T> = T extends NonPlainObj
  ? T
  : T extends object
    ? { [K in keyof T]?: DeepPartial<T[K]> }
    : T;

class FormController<T extends object> {
  private values: T;
  private dirtyFields = new Set<string>();

  constructor(initialValues: T) {
    this.values = structuredClone(initialValues);
  }

  getValue<P extends FieldPath<T>>(path: P): PathValue<T, P> {
    return path.split(".").reduce<any>((acc, k) => acc?.[k], this.values);
  }

  setValue<P extends FieldPath<T>>(path: P, value: PathValue<T, P>): void {
    const keys = path.split(".");
    let cur: any = this.values;
    for (let i = 0; i < keys.length - 1; i++) {
      cur[keys[i]] ??= {};
      cur = cur[keys[i]];
    }
    cur[keys[keys.length - 1]] = value;
    this.dirtyFields.add(path);
  }

  patch(partial: DeepPartial<T>): void {
    const isPlain = (v: unknown): v is Record<string, unknown> =>
      typeof v === "object" && v !== null && !Array.isArray(v) && !(v instanceof Date) && !(v instanceof RegExp);
    const apply = (target: any, src: any, prefix = "") => {
      for (const [k, v] of Object.entries(src)) {
        if (v === undefined) continue;
        const full = prefix ? `${prefix}.${k}` : k;
        if (isPlain(v)) apply((target[k] = isPlain(target[k]) ? target[k] : {}), v, full);
        else { target[k] = v; this.dirtyFields.add(full); }
      }
    };
    apply(this.values, partial);
  }

  isDirty(path?: FieldPath<T>): boolean {
    return path ? this.dirtyFields.has(path) : this.dirtyFields.size > 0;
  }
}

const form = new FormController({
  email: "ada@example.com",
  shipping: { city: "London", zip: "E1 6AN" },
});
const city = form.getValue("shipping.city"); // string
form.setValue("shipping.zip", "10001"); // ✅
form.patch({ shipping: { city: "Cairo" } }); // ✅ DeepPartial
// form.setValue("shipping.zip", 10001); // ❌ Error: number is not assignable to string!
```

**Why it's tricky & edge cases:**
- **Supporting `interface`s & optional parents:** constraining `T extends object` (excluding `NonPlainObj`) works for both `interface` and `type` models, `PathValue` keeps `| undefined` whenever an intermediate parent is optional, and `patch()` creates missing nested objects instead of crashing.
- **Depth cap (`PrevDepth`) & skipping `Date`/arrays:** stops TypeScript from hitting `TS2589: excessively deep` and prevents `"createdAt.toISOString"` from leaking into valid form field names.

---

### 🔴 P7. Polymorphic design-system component (`<Button as="a">`)

> **Status:** ⬜ Not Reviewed

**Problem:** Type a reusable design-system component (`Button` / `Box`) that defaults to `"button"`, switches its allowed native HTML props when given `as="a"` or `as="div"`, and lets custom design-system props (like `size` or `color`) cleanly override colliding HTML attributes.

**Answer:**
```typescript
// Minimal HTML element map (in React, use React.ElementType & React.ComponentPropsWithoutRef<E>)
interface HtmlElements {
  button: { type?: "button" | "submit" | "reset"; disabled?: boolean; name?: string };
  a: { href: string; target?: "_blank" | "_self"; rel?: string };
  div: { role?: string; tabIndex?: number };
}

type AllowedTag = keyof HtmlElements;

interface ButtonOwnProps<E extends AllowedTag> {
  as?: E;
  variant?: "primary" | "ghost" | "danger";
  size?: "sm" | "md" | "lg"; // collides with native `size?: number` on inputs/selects!
  label: string;
}

// Own props win on key collisions via `Omit`
type PolymorphicProps<E extends AllowedTag, OwnProps> = OwnProps &
  Omit<HtmlElements[E], keyof OwnProps>;

function renderButton<E extends AllowedTag = "button">(
  props: PolymorphicProps<E, ButtonOwnProps<E>>,
) {
  return props;
}

renderButton({ label: "Save", type: "submit", variant: "primary" }); // ✅ defaults to <button>
renderButton({ as: "a", label: "Docs", href: "/docs", target: "_blank" }); // ✅ requires `href`!
// renderButton({ as: "button", label: "Bad", href: "/docs" }); // ❌ Error: `href` invalid on button
// renderButton({ as: "a", label: "Missing href" });            // ❌ Error: `href` required on anchor
```

**Why it's tricky & edge cases:**
- **Why `Omit<HtmlElements[E], keyof OwnProps>` is critical:** intersecting custom `size?: "sm" | "md" | "lg"` with native HTML `size?: number` collapses `size` to `never`! `Omit` lets design-system props override native attributes cleanly.
- **Default type parameter (`= "button"`):** without a default, calling `renderButton({ label: "Save" })` widens `E` to the union of all tags instead of defaulting to `<button>`.

---

### 🔴 P8. Multi-step checkout state machine and exhaustive reducer

> **Status:** ⬜ Not Reviewed

**Problem:** Model an e-commerce checkout flow (`cart` → `shipping` → `payment` → `submitting` → `confirmed` | `failed`) so impossible combinations (like showing a confirmation receipt without an `orderId`, or paying without an address) are compile errors — and adding a new step forces every handler to update.

**Answer:**
```text
[cart] ──▶ [shipping] ──▶ [payment] ──▶ [submitting] ──▶ [confirmed]
                              ▲               │
                              └──(retry)── [failed]
```

```typescript
interface CartItem {
  sku: string;
  qty: number;
  priceCents: number;
}
interface Address {
  line1: string;
  city: string;
  zip: string;
}

type CheckoutState =
  | { step: "cart"; items: CartItem[] }
  | { step: "shipping"; items: CartItem[] }
  | { step: "payment"; items: CartItem[]; address: Address }
  | { step: "submitting"; items: CartItem[]; address: Address; paymentToken: string }
  | { step: "confirmed"; orderId: string; totalCents: number }
  | { step: "failed"; items: CartItem[]; address: Address; reason: string };

type CheckoutAction =
  | { type: "PROCEED_TO_SHIPPING" }
  | { type: "SAVE_ADDRESS"; address: Address }
  | { type: "SUBMIT_PAYMENT"; paymentToken: string }
  | { type: "PAYMENT_SUCCEEDED"; orderId: string; totalCents: number }
  | { type: "PAYMENT_FAILED"; reason: string }
  | { type: "RETRY_PAYMENT" };

function checkoutReducer(state: CheckoutState, action: CheckoutAction): CheckoutState {
  switch (action.type) {
    case "PROCEED_TO_SHIPPING":
      return state.step === "cart" && state.items.length > 0
        ? { step: "shipping", items: state.items }
        : state;
    case "SAVE_ADDRESS":
      return state.step === "shipping"
        ? { step: "payment", items: state.items, address: action.address }
        : state;
    case "SUBMIT_PAYMENT":
      return state.step === "payment"
        ? { step: "submitting", items: state.items, address: state.address, paymentToken: action.paymentToken }
        : state;
    case "PAYMENT_SUCCEEDED":
      return state.step === "submitting"
        ? { step: "confirmed", orderId: action.orderId, totalCents: action.totalCents }
        : state;
    case "PAYMENT_FAILED":
      return state.step === "submitting"
        ? { step: "failed", items: state.items, address: state.address, reason: action.reason }
        : state;
    case "RETRY_PAYMENT":
      return state.step === "failed"
        ? { step: "payment", items: state.items, address: state.address }
        : state;
    default: {
      const _exhaustive: never = action;
      throw new Error(`Unhandled checkout action: ${JSON.stringify(_exhaustive)}`);
    }
  }
}
```

**Why it's tricky & edge cases:**
- **Guarded transitions stop double-charges:** if the user clicks "Pay" twice while `state.step === "submitting"`, `SUBMIT_PAYMENT` safely ignores the duplicate click because it only transitions out of `step === "payment"`.
- **No nullable baggage:** inside `step === "confirmed"`, `orderId` is guaranteed `string` (never `string | undefined`), so you don't need defensive `if (!state.orderId)` checks across your UI components.

---

### 🔴 P9. Typed data table column builder (`ColumnDef<Row>`)

> **Status:** ⬜ Not Reviewed

**Problem:** Model a real TanStack-Table-style column array (`ColumnDef<Order>[]`) where each column picks an `accessorKey` from `Order` and its `cell(value, row)` renderer automatically infers the **exact type of that single column** (e.g., `number` for `totalCents`, `Date` for `createdAt`) — NOT the union of every field on `Order`!

**Answer:**
```typescript
// Distributive mapped union: generates one specific ColumnDef variant per key K!
type AccessorColumnDef<Row> = {
  [K in keyof Row]: {
    header: string;
    accessorKey: K;
    cell?: (value: Row[K], row: Row) => string;
  };
}[keyof Row];

// Also support computed/action columns that don't bind to a single field
type DisplayColumnDef<Row> = {
  id: string;
  header: string;
  accessorKey?: never;
  cell: (row: Row) => string;
};

type ColumnDef<Row> = AccessorColumnDef<Row> | DisplayColumnDef<Row>;

// Helper preserves exact key inference when defining columns inline
function defineColumns<Row>(columns: ColumnDef<Row>[]): ColumnDef<Row>[] {
  return columns;
}

interface OrderRow {
  id: string;
  totalCents: number;
  status: "paid" | "refunded";
  createdAt: Date;
}

const orderColumns = defineColumns<OrderRow>([
  {
    header: "Total",
    accessorKey: "totalCents",
    cell: (value) => `$${(value / 100).toFixed(2)}`, // `value` is inferred as `number`!
  },
  {
    header: "Created",
    accessorKey: "createdAt",
    cell: (value) => value.toISOString().slice(0, 10), // `value` is inferred as `Date`!
  },
  {
    id: "summary",
    header: "Summary",
    cell: (row) => `${row.id} (${row.status})`, // Display column receives full `OrderRow`
  },
]);
```

**Why it's tricky & edge cases:**
- **Why naive `{ accessorKey: keyof Row; cell?: (value: Row[keyof Row]) => string }` fails:** `value` collapses to `string | number | Date` (the union of *all* fields), forcing ugly casts inside every cell renderer!
- **The indexed mapped-union trick (`{ [K in keyof Row]: { ... } }[keyof Row]`):** turns `accessorKey` into a **discriminant**, so TypeScript narrows `cell`'s `value` parameter to the exact `Row[K]` for each column object in the array!

---

### 🔴 P10. Typed analytics and event tracker (`track` with optional payloads)

> **Status:** ⬜ Not Reviewed

**Problem:** Build a product analytics SDK (`track(event, payload)`) where events with no properties (`"user_logged_out"`) require **1 argument**, while parameterized events (`"purchase_completed"`) strictly enforce their exact property object.

**Answer:**
```typescript
type AnalyticsEvents = {
  page_viewed: { path: string; referrer?: string };
  purchase_completed: { orderId: string; totalCents: number; currency: "USD" | "EUR" };
  user_logged_out: void;
  session_heartbeat: never;
};

type PayloadArgs<Payload> = [Payload] extends [never]
  ? []
  : [Payload] extends [void]
    ? []
    : [properties: Payload];

class AnalyticsTracker<Events extends object> {
  private subscribers = new Map<keyof Events, Set<Function>>();

  on<K extends keyof Events>(
    event: K,
    handler: [Events[K]] extends [never] | [void] ? () => void : (props: Events[K]) => void,
  ): () => void {
    const set = this.subscribers.get(event) ?? new Set();
    set.add(handler);
    this.subscribers.set(event, set);
    return () => set.delete(handler);
  }

  track<K extends keyof Events>(event: K, ...args: PayloadArgs<Events[K]>): void {
    const [properties] = args;
    for (const fn of [...(this.subscribers.get(event) ?? [])]) {
      fn(properties);
    }
  }
}

const analytics = new AnalyticsTracker<AnalyticsEvents>();
analytics.track("purchase_completed", { orderId: "ord_1", totalCents: 4900, currency: "USD" }); // ✅
analytics.track("user_logged_out"); // ✅ no 2nd argument needed!
analytics.track("session_heartbeat"); // ✅
// analytics.track("purchase_completed"); // ❌ Compile error: expected 2 arguments!
```

**Why it's tricky & edge cases:**
- **Keeping `event: K` as the first parameter:** putting `K` inside a conditional rest tuple (`...args: TrackArgs<Events, K>`) blocks TypeScript from inferring `K` cleanly. Separating `event: K` lets TS infer `K` immediately and then resolve `PayloadArgs<Events[K]>`.
- **Preventing `never` distribution:** `[Payload] extends [never]` must be wrapped in tuples — naked `Payload extends never` evaluates to `never` instead of `[]`.

---

### 🔴 P11. Type-safe fluent plugin and middleware composer

> **Status:** ⬜ Not Reviewed

**Problem:** Build a fluent server/frontend SDK builder (`.use(authPlugin).use(loggerPlugin).run(ctx => ...)`) where each `.use()` call merges the plugin's new properties into `ctx`, catches duplicate key collisions at compile time, and gives `.run()` full autocomplete.

**Answer:**
```text
AppPipeline<{}>
  └─ .use(+user) ──▶ AppPipeline<{ user }>
  └─ .use(+log)  ──▶ AppPipeline<{ user; log }>  (blocks duplicate keys)
  └─ .run(ctx)   ──▶ Result                      (full autocomplete)
```

```typescript
type Prettify<T> = { [K in keyof T]: T[K] } & {};

type Plugin<ExistingCtx, AddedCtx extends Record<string, unknown>> = (
  ctx: ExistingCtx,
) => AddedCtx;

type CollisionCheck<ExistingCtx, AddedCtx> = [keyof AddedCtx & keyof ExistingCtx] extends [never]
  ? []
  : [collision: `Duplicate context key: ${Extract<keyof AddedCtx & keyof ExistingCtx, string>}`];

class AppPipeline<Ctx extends Record<string, unknown> = {}> {
  constructor(
    private readonly plugins: ReadonlyArray<(ctx: any) => Record<string, unknown>> = [],
  ) {}

  use<Added extends Record<string, unknown>>(
    plugin: Plugin<Ctx, Added>,
    ..._check: CollisionCheck<Ctx, Added>
  ): AppPipeline<Prettify<Ctx & Added>> {
    return new AppPipeline<Prettify<Ctx & Added>>([...this.plugins, plugin]);
  }

  run<Result>(handler: (ctx: Ctx) => Result): Result {
    let ctx: Record<string, unknown> = {};
    for (const plugin of this.plugins) {
      ctx = { ...ctx, ...plugin(ctx) };
    }
    return handler(ctx as Ctx);
  }
}

const response = new AppPipeline()
  .use(() => ({ user: { id: "u_42", role: "admin" as const } }))
  .use((ctx) => ({
    // Previous plugin's `ctx.user` is already typed here!
    log: (msg: string) => `[${ctx.user.id}] ${msg}`,
  }))
  // .use(() => ({ user: "overwrite" })) // ❌ Compile error: Duplicate context key: user
  .run((ctx) => ctx.log(`Logged in as ${ctx.user.role}`));
// response is inferred as `string`!
```

**Why it's tricky & edge cases:**
- **Keeping `Added` inferable in `.use()`:** wrapping `Added` inside a conditional type on the `plugin` parameter itself (`Plugin<Ctx, NoKeyCollision<Ctx, Added>>`) breaks generic inference. Keeping `plugin: Plugin<Ctx, Added>` clean lets TS infer `Added` and type `ctx` from context, while the trailing `..._check: CollisionCheck<Ctx, Added>` rest tuple blocks key collisions.
- **Context flows step-by-step:** plugin #2 receives `ctx` already typed with plugin #1's `user`, and `.run()` receives the merged `Prettify<Ctx & Added>` of all plugins.
