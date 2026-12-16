# 🚀 TypeScript Coding Interview Problems

> 🔴 Advanced & Tricky Only — Real-World Production Problems

Hands-on, senior-level TypeScript coding and type-design problems drawn from real production frontend applications — typed REST clients, typed routers, typed i18n engines, form controllers, design-system components, TanStack-style table columns, branded domain types, and runtime schema validation. For conceptual TypeScript questions, see [TypeScript.md](TypeScript.md).

---

## Table of Contents

### 🔴 API Contracts, Routers & Runtime Boundaries (5)

- [🔴 P1 - Typed REST API client from an endpoint contract map](#-p1-typed-rest-api-client-from-an-endpoint-contract-map)
- [🔴 P2 - Typed URL router and link builder (`buildUrl`)](#-p2-typed-url-router-and-link-builder-buildurl)
- [🔴 P3 - Typed i18n engine (`t("checkout.greeting", { name, count })`)](#-p3-typed-i18n-engine-tcheckoutgreeting--name-count-)
- [🔴 P4 - Backend `snake_case` to frontend `camelCase` API mapper](#-p4-backend-snake_case-to-frontend-camelcase-api-mapper)
- [🔴 P5 - Mini Zod runtime schema validator with `Infer<S>`](#-p5-mini-zod-runtime-schema-validator-with-infers)

### 🔴 UI Components, Forms & State Modeling (6)

- [🔴 P6 - Typed nested form controller (`getValue`, `setValue`, `patch`)](#-p6-typed-nested-form-controller-getvalue-setvalue-patch)
- [🔴 P7 - Polymorphic design-system component (`<Button as="a">`)](#-p7-polymorphic-design-system-component-button-asa)
- [🔴 P8 - Mutually exclusive component props (`Button`, `Modal`, `IconButton`)](#-p8-mutually-exclusive-component-props-button-modal-iconbutton)
- [🔴 P9 - Multi-step checkout state machine and exhaustive reducer](#-p9-multi-step-checkout-state-machine-and-exhaustive-reducer)
- [🔴 P10 - Typed data table column builder (`ColumnDef<Row>`)](#-p10-typed-data-table-column-builder-columndefrow)
- [🔴 P11 - Typed analytics and event tracker (`track` with optional payloads)](#-p11-typed-analytics-and-event-tracker-track-with-optional-payloads)

### 🔴 Domain Safety, SDKs & Production TS Traps (4)

- [🔴 P12 - Domain-safe branded types (`UserId`, `Cents`, `ValidatedEmail`)](#-p12-domain-safe-branded-types-userid-cents-validatedemail)
- [🔴 P13 - Immutable store, config merger, and union DTOs](#-p13-immutable-store-config-merger-and-union-dtos)
- [🔴 P14 - Type-safe fluent plugin and middleware composer](#-p14-type-safe-fluent-plugin-and-middleware-composer)
- [🔴 P15 - Parallel dashboard loader and `Object.keys` security trap](#-p15-parallel-dashboard-loader-and-objectkeys-security-trap)

---

## Coding Problems

### 🔴 P1. Typed REST API client from an endpoint contract map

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
  ("body" extends keyof ApiEndpoints[K] ? { body: ApiEndpoints[K]["body"] } : {}) & {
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

**Problem:** Build a real-world localization helper `t(key, vars)` that autocompletes valid dot-notation keys from a nested translation object, extracts `{{placeholder}}` variable names from the matched string, and requires `{ ...vars }` **only** when the translation contains placeholders.

**Answer:**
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
    : T extends Record<string, unknown>
      ? {
          [K in keyof T as K extends string ? CamelCase<K> : K]: DeepCamelCaseKeys<T[K]>;
        }
      : T;

function toCamel(str: string): string {
  return str.toLowerCase().replace(/_([a-z0-9])/g, (_, ch: string) => ch.toUpperCase());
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
- **Order of conditional checks matters:** checking `readonly (infer U)[]` and `Date | RegExp | Function` *before* `Record<string, unknown>` stops arrays and `Date`s from being mapped like plain objects.
- **Type + runtime parity:** both `CamelCase<S>` and `toCamel()` must lowercase the prefix and handle consecutive/leading underscores consistently so runtime keys always match the static type.

---

### 🔴 P5. Mini Zod runtime schema validator with `Infer<S>`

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

const s = {
  string: (): Schema<string> => ({
    _type: undefined as unknown as string,
    parse(input, path = "value") {
      if (typeof input !== "string") throw new TypeError(`${path}: expected string`);
      return input;
    },
  }),
  number: (): Schema<number> => ({
    _type: undefined as unknown as number,
    parse(input, path = "value") {
      if (typeof input !== "number" || Number.isNaN(input)) {
        throw new TypeError(`${path}: expected finite number`);
      }
      return input;
    },
  }),
  array: <T>(item: Schema<T>): Schema<T[]> => ({
    _type: undefined as unknown as T[],
    parse(input, path = "value") {
      if (!Array.isArray(input)) throw new TypeError(`${path}: expected array`);
      return input.map((v, i) => item.parse(v, `${path}[${i}]`));
    },
  }),
  optional: <T>(inner: Schema<T>): Schema<T | undefined> => ({
    _type: undefined as unknown as T | undefined,
    parse(input, path = "value") {
      return input === undefined ? undefined : inner.parse(input, path);
    },
  }),
  object: <Shape extends Record<string, Schema<any>>>(shape: Shape): Schema<ObjectInfer<Shape>> => ({
    _type: undefined as unknown as ObjectInfer<Shape>,
    parse(input, path = "value") {
      if (typeof input !== "object" || input === null || Array.isArray(input)) {
        throw new TypeError(`${path}: expected object`);
      }
      const out: Record<string, unknown> = {};
      for (const [key, fieldSchema] of Object.entries(shape)) {
        out[key] = fieldSchema.parse((input as Record<string, unknown>)[key], `${path}.${key}`);
      }
      return out as ObjectInfer<Shape>;
    },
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
- **Actionable error paths:** threading `path` (`value.items[0].qty`) makes runtime validation errors immediately debuggable in production logs.

---

### 🔴 P6. Typed nested form controller (`getValue`, `setValue`, `patch`)

**Problem:** Build a form controller (like React Hook Form / Angular Reactive Forms) where `getValue("shipping.address.city")` returns `string`, `setValue("shipping.zip", 123)` fails because `zip` is a `string`, and `patch(...)` accepts a deep partial update.

**Answer:**
```typescript
type PlainObj = Record<string, unknown>;
type PrevDepth = [never, 0, 1, 2, 3, 4, 5];

type FieldPath<T, Depth extends number = 5> = Depth extends 0
  ? never
  : {
      [K in keyof T & string]: T[K] extends PlainObj
        ? T[K] extends readonly unknown[] | Date | Function
          ? K
          : K | `${K}.${FieldPath<T[K], PrevDepth[Depth]>}`
        : K;
    }[keyof T & string];

type PathValue<T, P extends string> = P extends `${infer Head}.${infer Rest}`
  ? Head extends keyof T
    ? PathValue<NonNullable<T[Head]>, Rest>
    : never
  : P extends keyof T
    ? T[P]
    : never;

type DeepPartial<T> = T extends Date | RegExp | Function | readonly unknown[]
  ? T
  : T extends PlainObj
    ? { [K in keyof T]?: DeepPartial<T[K]> }
    : T;

class FormController<T extends PlainObj> {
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
      cur = cur[keys[i]];
    }
    cur[keys[keys.length - 1]] = value;
    this.dirtyFields.add(path);
  }

  patch(partial: DeepPartial<T>): void {
    const apply = (target: any, src: any, prefix = "") => {
      for (const [k, v] of Object.entries(src)) {
        if (v === undefined) continue;
        const full = prefix ? `${prefix}.${k}` : k;
        if (v !== null && typeof v === "object" && !Array.isArray(v) && !(v instanceof Date)) {
          apply(target[k], v, full);
        } else {
          target[k] = v;
          this.dirtyFields.add(full);
        }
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
- **Depth cap (`PrevDepth`):** stops TypeScript from hitting `TS2589: excessively deep` on complex or recursive models.
- **Skipping `Date`/arrays in `FieldPath` and `DeepPartial`:** prevents `"createdAt.toISOString"` from leaking into valid form field names and keeps arrays cleanly replaceable.

---

### 🔴 P7. Polymorphic design-system component (`<Button as="a">`)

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

### 🔴 P8. Mutually exclusive component props (`Button`, `Modal`, `IconButton`)

**Problem:** Enforce three real-world design-system prop constraints at compile time: (1) a link button forbids `onClick`, (2) a confirmation modal requires `onConfirm` whenever `confirmLabel` is provided, and (3) an icon-only button requires `aria-label` for accessibility.

**Answer:**
```typescript
// 1. Button: EITHER a navigation link OR an interactive action, never both
type ActionButtonProps = {
  label: string;
  href?: never;
  external?: never;
  onClick: () => void;
};
type LinkButtonProps = {
  label: string;
  href: string;
  external?: boolean;
  onClick?: never;
};
type SmartButtonProps = ActionButtonProps | LinkButtonProps;

// 2. Modal: `confirmLabel` and `onConfirm` must be provided together (all-or-nothing)
type ModalConfirmProps =
  | { confirmLabel: string; onConfirm: () => void }
  | { confirmLabel?: never; onConfirm?: never };

type ModalProps = { title: string; open: boolean; onClose: () => void } & ModalConfirmProps;

// 3. Accessible IconButton: if there's no visible `label`, `aria-label` becomes mandatory!
type IconButtonProps = { icon: string; onClick: () => void } & (
  | { label: string; "aria-label"?: string }
  | { label?: undefined; "aria-label": string }
);

const okModal: ModalProps = { title: "Delete?", open: true, onClose: () => {}, confirmLabel: "Delete", onConfirm: () => {} };
const okIconBtn: IconButtonProps = { icon: "trash", "aria-label": "Delete item", onClick: () => {} };
// const badModal: ModalProps = { title: "Delete?", open: true, onClose: () => {}, confirmLabel: "Delete" }; // ❌ missing onConfirm!
// const badIconBtn: IconButtonProps = { icon: "trash", onClick: () => {} }; // ❌ accessibility bug caught at compile time!
```

**Why it's tricky & edge cases:**
- **Why `?: never` matters:** omitting `onClick?: never` on `LinkButtonProps` can let callers pass both `href` and `onClick` depending on how props are spread. Explicitly typing forbidden props as `?: never` guarantees mutual exclusion.
- **Shift-left accessibility:** catching missing `aria-label` on icon-only buttons at compile time beats discovering it later in an audit.

---

### 🔴 P9. Multi-step checkout state machine and exhaustive reducer

**Problem:** Model an e-commerce checkout flow (`cart` → `shipping` → `payment` → `submitting` → `confirmed` | `failed`) so impossible combinations (like showing a confirmation receipt without an `orderId`, or paying without an address) are compile errors — and adding a new step forces every handler to update.

**Answer:**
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
- **No nullable baggage:** inside `step === "confirmed"`, `orderId` is guaranteed `string` (never `string | undefined`), eliminating defensive `if (!state.orderId)` checks across UI components.

---

### 🔴 P10. Typed data table column builder (`ColumnDef<Row>`)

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

### 🔴 P11. Typed analytics and event tracker (`track` with optional payloads)

**Problem:** Build a product analytics SDK (`track(event, payload)`) where events with no properties (`"user_logged_out"`) require **1 argument**, while parameterized events (`"purchase_completed"`) strictly enforce their exact property object.

**Answer:**
```typescript
type AnalyticsEvents = {
  page_viewed: { path: string; referrer?: string };
  purchase_completed: { orderId: string; totalCents: number; currency: "USD" | "EUR" };
  user_logged_out: void;
  session_heartbeat: never;
};

type TrackArgs<Events, K extends keyof Events> = [Events[K]] extends [never]
  ? [event: K]
  : [Events[K]] extends [void]
    ? [event: K]
    : [event: K, properties: Events[K]];

class AnalyticsTracker<Events extends Record<string, unknown>> {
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

  track<K extends keyof Events>(...args: TrackArgs<Events, K>): void {
    const [event, properties] = args;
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
- **Preventing `never` distribution:** `[Events[K]] extends [never]` must be wrapped in tuples — naked `Events[K] extends never` evaluates to `never` instead of `[event: K]`.
- **Single schema prevents analytics drift:** adding or renaming a property in `AnalyticsEvents` immediately flags every outdated `track(...)` call across the entire codebase.

---

### 🔴 P12. Domain-safe branded types (`UserId`, `Cents`, `ValidatedEmail`)

**Problem:** Prevent real-world production bugs — like passing a `ProductId` into `deleteUser(id)` or accidentally adding `Dollars` to `Cents` — using zero-runtime-overhead branded types and validated smart constructors.

**Answer:**
```typescript
declare const brand: unique symbol;
type Brand<T, Tag extends string> = T & { readonly [brand]: Tag };

type UserId = Brand<string, "UserId">;
type OrderId = Brand<string, "OrderId">;
type Cents = Brand<number, "Cents">;
type ValidatedEmail = Brand<string, "ValidatedEmail">;

// Smart constructors validate once at the system boundary
function parseEmail(raw: string): ValidatedEmail {
  const normalized = raw.trim().toLowerCase();
  if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(normalized)) {
    throw new Error(`Invalid email: ${raw}`);
  }
  return normalized as ValidatedEmail;
}

function toCents(dollars: number): Cents {
  return Math.round(dollars * 100) as Cents;
}

function addCents(a: Cents, b: Cents): Cents {
  return (a + b) as Cents;
}

function sendReceipt(userId: UserId, email: ValidatedEmail, total: Cents): void {
  console.log({ userId, email, total });
}

const userId = "usr_101" as UserId;
const orderId = "ord_999" as OrderId;
const email = parseEmail("Ada@Example.com");
const total = addCents(toCents(19.99), toCents(5));

sendReceipt(userId, email, total); // ✅
// sendReceipt(orderId, email, total); // ❌ Error: OrderId is not assignable to UserId!
// sendReceipt(userId, "unvalidated", total); // ❌ Error: raw string rejected!
// sendReceipt(userId, email, 24.99); // ❌ Error: raw dollars number rejected!
```

**Why it's tricky & edge cases:**
- **Zero runtime cost:** `unique symbol` brands disappear completely after compilation — at runtime, `Cents` is still a plain `number` and `UserId` is a plain `string`.
- **Why `unique symbol` beats `{ _brand: "UserId" }`:** string-keyed brands show fake `_brand` properties in IDE autocomplete and can collide with real API fields.

---

### 🔴 P13. Immutable store, config merger, and union DTOs

**Problem:** Solve three real architecture tasks using advanced mapped & conditional types: (1) deeply freeze a nested store state without breaking `Date`/functions (`DeepReadonly`), (2) safely merge default + environment config objects (`DeepMerge`), and (3) strip server-generated fields (`id`, `createdAt`) from a discriminated-union `PaymentMethod` without collapsing its variants (`DistributiveOmit`).

**Answer:**
```typescript
type Builtin = string | number | boolean | bigint | symbol | undefined | null | Function | Date | RegExp;
type PlainObj = Record<string, unknown>;

// 1. DeepReadonly preserving functions, Dates, and tuple lengths
type DeepReadonly<T> = T extends Builtin
  ? T
  : { readonly [K in keyof T]: DeepReadonly<T[K]> };

// 2. DeepMerge: recurses ONLY when both A[K] and B[K] are plain objects
type IsPlainObj<T> = T extends PlainObj
  ? T extends readonly unknown[] | Function | Date | RegExp
    ? false
    : true
  : false;

type DeepMerge<A, B> = {
  [K in keyof A | keyof B]: K extends keyof B
    ? K extends keyof A
      ? IsPlainObj<A[K]> extends true
        ? IsPlainObj<B[K]> extends true
          ? DeepMerge<A[K], B[K]>
          : B[K]
        : B[K]
      : B[K]
    : K extends keyof A
      ? A[K]
      : never;
};

// 3. DistributiveOmit: built-in Omit destroys discriminated unions!
type DistributiveOmit<T, K extends PropertyKey> = T extends unknown ? Omit<T, K> : never;

type PaymentMethod =
  | { id: string; createdAt: Date; type: "card"; last4: string }
  | { id: string; createdAt: Date; type: "bank_transfer"; iban: string };

type CreatePaymentInput = DistributiveOmit<PaymentMethod, "id" | "createdAt">;
// { type: "card"; last4: string } | { type: "bank_transfer"; iban: string }
// (Built-in Omit<PaymentMethod, "id" | "createdAt"> would have wiped out `last4` and `iban`!)

type ProdConfig = DeepMerge<
  { api: { host: string; timeoutMs: number }; features: string[] },
  { api: { timeoutMs: number; retries: number }; features: string[] }
>;
// { api: { host: string; timeoutMs: number; retries: number }; features: string[] }
```

**Why it's tricky & edge cases:**
- **Why built-in `Omit` breaks `PaymentMethod`:** `keyof (A | B)` only keeps keys common to *every* variant (`id`, `createdAt`, `type`), silently deleting `last4` and `iban`. Wrapping in `T extends unknown ? Omit<T, K> : never` distributes `Omit` across each variant individually.
- **Homomorphic mapping in `DeepReadonly`:** `{ readonly [K in keyof T]: ... }` automatically preserves tuple shapes (`[string, number]` → `readonly [string, number]`) without needing a separate array branch.

---

### 🔴 P14. Type-safe fluent plugin and middleware composer

**Problem:** Build a fluent server/frontend SDK builder (`.use(authPlugin).use(loggerPlugin).handle(ctx => ...)`) where each `.use()` call merges the plugin's contributed properties into `ctx`, catches duplicate key collisions at compile time, and gives `.handle()` full autocomplete.

**Answer:**
```typescript
type Prettify<T> = { [K in keyof T]: T[K] } & {};

type Plugin<ExistingCtx, AddedCtx extends Record<string, unknown>> = (
  ctx: ExistingCtx,
) => AddedCtx;

// Reject any plugin whose keys already exist on ExistingCtx
type NoKeyCollision<ExistingCtx, AddedCtx> = keyof AddedCtx & keyof ExistingCtx extends never
  ? AddedCtx
  : never;

class AppPipeline<Ctx extends Record<string, unknown> = {}> {
  private plugins: Array<(ctx: any) => Record<string, unknown>> = [];

  use<Added extends Record<string, unknown>>(
    plugin: Plugin<Ctx, NoKeyCollision<Ctx, Added>>,
  ): AppPipeline<Prettify<Ctx & Added>> {
    this.plugins.push(plugin);
    return this as unknown as AppPipeline<Prettify<Ctx & Added>>;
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
  .run((ctx) => ctx.log(`Logged in as ${ctx.user.role}`));
// response is inferred as `string`!
```

**Why it's tricky & edge cases:**
- **Context flows step-by-step:** plugin #2 receives `ctx` already typed with plugin #1's `user`, and `.run()` receives the merged `Prettify<Ctx & Added>` of all plugins.
- **Catching key collisions:** `keyof AddedCtx & keyof ExistingCtx extends never` prevents two plugins from silently overwriting each other's `ctx.user` with incompatible types.

---

### 🔴 P15. Parallel dashboard loader and `Object.keys` security trap

**Problem:** Solve three daily senior TypeScript challenges in one dashboard module: (1) preserve exact heterogeneous tuple types in a custom `promiseAll`, (2) write a zero-`any` `pick(user, ["id", "email"])` + `.filter()` type guard, and (3) explain why blindly casting `Object.keys(publicUser)` can leak sensitive fields like `passwordHash` at runtime.

**Answer:**
```typescript
// 1. Tuple-preserving promiseAll (uses TS 5.0+ `<const T>` so literals don't widen to array unions)
function promiseAll<const T extends readonly unknown[]>(
  values: T,
): Promise<{ -readonly [K in keyof T]: Awaited<T[K]> }> {
  return Promise.all(values) as Promise<{ -readonly [K in keyof T]: Awaited<T[K]> }>;
}

async function loadDashboard(
  fetchProfile: () => Promise<{ id: string; name: string }>,
  fetchUnreadCount: () => Promise<number>,
) {
  const [profile, unreadCount, defaultTheme] = await promiseAll([
    fetchProfile(),
    fetchUnreadCount(),
    "dark",
  ]);
  // profile: { id: string; name: string }, unreadCount: number, defaultTheme: "dark"
  return { profile, unreadCount, defaultTheme };
}

// 2. Type-safe runtime `pick` (explicit allow-list prevents leaking extra DB columns!)
function pick<T extends object, const K extends keyof T>(
  obj: T,
  keys: readonly K[],
): Pick<T, K> {
  const out = {} as Pick<T, K>;
  for (const key of keys) {
    if (key in obj) out[key] = obj[key];
  }
  return out;
}

// 3. Reusable type-guard predicate for .filter()
function isPresent<T>(value: T): value is NonNullable<T> {
  return value !== null && value !== undefined;
}
const activeEmails = ["ada@example.com", null, "grace@example.com"].filter(isPresent); // string[]

// 4. Why Object.keys(publicUser) returns `string[]` — and the real security risk!
interface PublicUser {
  id: string;
  email: string;
}
const dbRow = { id: "u_1", email: "ada@example.com", passwordHash: "$2b$10$secret" };
const publicUser: PublicUser = dbRow; // ✅ Valid structural subtype in TypeScript!

// ❌ Dangerous: Object.keys(publicUser) returns ["id", "email", "passwordHash"] at runtime!
// Casting `Object.keys(publicUser) as (keyof PublicUser)[]` hides the extra `passwordHash` key!
// ✅ Safe: explicitly allow-list with `pick(publicUser, ["id", "email"])` before serializing.
const safeResponse = pick(publicUser, ["id", "email"]);
```

**Why it's tricky & edge cases:**
- **Structural typing + `Object.keys` security leak:** TypeScript intentionally types `Object.keys(obj)` as `string[]` because structural subtypes can carry extra runtime keys (like `passwordHash` or internal DB fields). Using an explicit allow-list (`pick`) is both type-safe and security-safe.
- **Why `<const T>` + `-readonly` in `promiseAll`:** `<const T>` keeps `[Promise<Profile>, Promise<number>, "dark"]` as a tuple instead of widening to an array union, while `-readonly` returns a normal mutable tuple.
