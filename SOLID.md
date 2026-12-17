# 🚀 SOLID Principles Interview Preparation Guide
> 🟢 Easy | 🟡 Medium | 🔴 Advanced

Practical SOLID design questions for frontend engineers — from core definitions and Angular/TypeScript examples to DI tokens, type variance, plugin architectures, monorepo boundary enforcement, and knowing when *not* to over-abstract.

---

## Table of Contents

### 🟢 Easy (7)

- [🟢 Q1 - What does SOLID stand for, and what problem does each principle solve?](#-q1-what-does-solid-stand-for-and-what-problem-does-each-principle-solve)
- [🟢 Q2 - What is the Single Responsibility Principle (SRP), and what does "one reason to change" mean?](#-q2-what-is-the-single-responsibility-principle-srp-and-what-does-one-reason-to-change-mean)
- [🟢 Q3 - Show an SRP violation and fix in an Angular component.](#-q3-show-an-srp-violation-and-fix-in-an-angular-component)
- [🟢 Q4 - What is the Open/Closed Principle (OCP), and how do you apply it in TypeScript?](#-q4-what-is-the-openclosed-principle-ocp-and-how-do-you-apply-it-in-typescript)
- [🟢 Q5 - What is the Liskov Substitution Principle (LSP) in simple terms?](#-q5-what-is-the-liskov-substitution-principle-lsp-in-simple-terms)
- [🟢 Q6 - What is the Interface Segregation Principle (ISP), and how do you apply it in TypeScript?](#-q6-what-is-the-interface-segregation-principle-isp-and-how-do-you-apply-it-in-typescript)
- [🟢 Q7 - What is the Dependency Inversion Principle (DIP), and how does it differ from Dependency Injection (DI)?](#-q7-what-is-the-dependency-inversion-principle-dip-and-how-does-it-differ-from-dependency-injection-di)

### 🟡 Medium (8)

- [🟡 Q8 - How does Angular's Dependency Injection system embody Dependency Inversion (DIP)?](#-q8-how-does-angulars-dependency-injection-system-embody-dependency-inversion-dip)
- [🟡 Q9 - How do you apply the Open/Closed Principle (OCP) to UI components and dynamic forms?](#-q9-how-do-you-apply-the-openclosed-principle-ocp-to-ui-components-and-dynamic-forms)
- [🟡 Q10 - What are the most common LSP violations in TypeScript and frontend codebases?](#-q10-what-are-the-most-common-lsp-violations-in-typescript-and-frontend-codebases)
- [🟡 Q11 - How do you apply Interface Segregation (ISP) to Angular components, services, and state facades?](#-q11-how-do-you-apply-interface-segregation-isp-to-angular-components-services-and-state-facades)
- [🟡 Q12 - How does TypeScript's structural typing affect SOLID?](#-q12-how-does-typescripts-structural-typing-affect-solid)
- [🟡 Q13 - How do SOLID principles apply to functional code, hooks, and Angular Signals without classes?](#-q13-how-do-solid-principles-apply-to-functional-code-hooks-and-angular-signals-without-classes)
- [🟡 Q14 - How do SOLID principles reinforce — or conflict with — each other?](#-q14-how-do-solid-principles-reinforce--or-conflict-with--each-other)
- [🟡 Q15 - How does following SOLID directly improve unit testing and mocking?](#-q15-how-does-following-solid-directly-improve-unit-testing-and-mocking)

### 🔴 Advanced (7)

- [🔴 Q16 - Walk through refactoring a service that violates multiple SOLID principles.](#-q16-walk-through-refactoring-a-service-that-violates-multiple-solid-principles)
- [🔴 Q17 - How do you design a plugin architecture in Angular using OCP, DIP, and `multi: true` providers?](#-q17-how-do-you-design-a-plugin-architecture-in-angular-using-ocp-dip-and-multi-true-providers)
- [🔴 Q18 - How do SOLID principles map to Clean / Hexagonal Architecture on the frontend — and where should you stop?](#-q18-how-do-solid-principles-map-to-clean--hexagonal-architecture-on-the-frontend--and-where-should-you-stop)
- [🔴 Q19 - When should you intentionally violate SOLID, and how do you avoid over-engineering?](#-q19-when-should-you-intentionally-violate-solid-and-how-do-you-avoid-over-engineering)
- [🔴 Q20 - How do you enforce Dependency Inversion and architectural boundaries in a large monorepo?](#-q20-how-do-you-enforce-dependency-inversion-and-architectural-boundaries-in-a-large-monorepo)
- [🔴 Q21 - How do covariance, contravariance, and invariance enforce LSP in TypeScript?](#-q21-how-do-covariance-contravariance-and-invariance-enforce-lsp-in-typescript)
- [🔴 Q22 - How do SOLID principles relate to DRY, KISS, YAGNI, and the Law of Demeter in code reviews?](#-q22-how-do-solid-principles-relate-to-dry-kiss-yagni-and-the-law-of-demeter-in-code-reviews)

---

## Interview Questions

### 🟢 Q1. What does SOLID stand for, and what problem does each principle solve?

**Answer:**
**SOLID** is a set of five object-oriented and modular design principles popularized by Robert C. Martin to keep software maintainable, testable, and resilient to change:

| Letter | Principle | Core Rule | Problem It Prevents |
|---|---|---|---|
| **S** | **Single Responsibility Principle (SRP)** | A module or class should have one, and only one, reason to change. | God classes/components that break unrelated features whenever edited. |
| **O** | **Open/Closed Principle (OCP)** | Open for extension, closed for modification. | Endless `if/else` or `switch` edits that risk regressions in working code. |
| **L** | **Liskov Substitution Principle (LSP)** | Subtypes must be substitutable for their base types without breaking correctness. | Fragile inheritance hierarchies and unexpected runtime errors in callers. |
| **I** | **Interface Segregation Principle (ISP)** | Clients should not be forced to depend on interfaces they do not use. | Bloated contracts, dummy method stubs, and unnecessary coupling. |
| **D** | **Dependency Inversion Principle (DIP)** | High-level modules should not depend on low-level modules; both should depend on abstractions. | Tight coupling to concrete infrastructure (HTTP, storage, SDKs) that makes swapping or testing painful. |

**Interview tip:** Do not stop at reciting the acronym. Immediately tie each letter to a concrete frontend concern (components, services, TypeScript interfaces, DI tokens).

---

### 🟢 Q2. What is the Single Responsibility Principle (SRP), and what does "one reason to change" mean?

**Answer:**
SRP does **not** mean "a class or function should only do one tiny thing." That misconception leads to fragmented, unreadable code.

Robert C. Martin refined SRP as: **"A module should be responsible to one, and only one, actor (stakeholder/business concern)."**

- **Cohesion:** Group things that change *together* for the same reason.
- **Separation:** Split things that change for *different* reasons or on *different* schedules.

```typescript
// ❌ Violates SRP: changes if billing rules change, if PDF layout changes, OR if HTTP API changes
class InvoiceManager {
  calculateTax(items: LineItem[]): number { /* finance/billing team */ }
  renderPdf(invoice: Invoice): Blob { /* design/reporting team */ }
  saveToApi(invoice: Invoice): Promise<void> { /* backend API contract */ }
}

// ✅ Follows SRP: each unit has one owner / reason to change
class TaxCalculator {
  calculate(items: LineItem[]): number { /* ... */ }
}

class InvoicePdfRenderer {
  render(invoice: Invoice): Blob { /* ... */ }
}

class InvoiceApiClient {
  save(invoice: Invoice): Promise<void> { /* ... */ }
}
```

**Rule of thumb:** If you describe a component or service using multiple *"and"* clauses (*"it fetches users **and** exports CSVs **and** validates emails **and** formats dates"*), it almost certainly violates SRP.

---

### 🟢 Q3. Show an SRP violation and fix in an Angular component.

**Answer:**
In Angular, the most common SRP violation is a "God Component" that mixes UI rendering with HTTP requests, CSV export, date formatting, and validation logic.

```typescript
// ❌ Violation: UserComponent handles HTTP, CSV export, formatting, validation, AND UI
@Component({
  selector: 'app-users',
  template: `...`,
})
export class UserComponent {
  private http = inject(HttpClient);
  users = signal<User[]>([]);

  constructor() {
    this.http.get<User[]>('/api/users').subscribe((u) => this.users.set(u));
  }

  saveToCsv(): string { /* CSV serialization logic */ return ''; }
  formatDate(date: Date): string { /* date formatting logic */ return ''; }
  validateEmail(email: string): boolean { /* regex validation */ return true; }
}
```

```typescript
// ✅ Fixed: each building block owns one clear responsibility
@Injectable({ providedIn: 'root' })
export class UserApiService {
  private http = inject(HttpClient);
  getUsers(): Observable<User[]> {
    return this.http.get<User[]>('/api/users');
  }
}

@Injectable({ providedIn: 'root' })
export class CsvExportService {
  toCsv<T extends Record<string, unknown>>(rows: readonly T[]): string {
    /* CSV serialization */
    return '';
  }
}

@Pipe({ name: 'appDate' })
export class AppDatePipe implements PipeTransform {
  transform(date: Date): string {
    return new Intl.DateTimeFormat('en-US').format(date);
  }
}

@Component({
  selector: 'app-users',
  imports: [AppDatePipe],
  template: `
    @for (user of users(); track user.id) {
      <div>{{ user.name }} — {{ user.createdAt | appDate }}</div>
    }
    <button (click)="exportUsers()">Export CSV</button>
  `,
})
export class UserComponent {
  private userApi = inject(UserApiService);
  private csvExport = inject(CsvExportService);

  readonly users = toSignal(this.userApi.getUsers(), { initialValue: [] });

  exportUsers(): void {
    this.csvExport.toCsv(this.users());
  }
}
```

**Why this matters:** Now changing the API endpoint only touches `UserApiService`, changing CSV quoting only touches `CsvExportService`, and `UserComponent` stays focused on template coordination.

---

### 🟢 Q4. What is the Open/Closed Principle (OCP), and how do you apply it in TypeScript?

**Answer:**
OCP states that software entities should be **open for extension, but closed for modification**. You should be able to add new behavior (such as a new payment method, discount rule, or export format) without editing and re-testing existing core logic.

```typescript
// ❌ Violation: every new discount type forces editing DiscountCalculator
type DiscountType = 'percentage' | 'fixed' | 'vip';

class DiscountCalculator {
  apply(price: number, type: DiscountType, value: number): number {
    if (type === 'percentage') return price * (1 - value / 100);
    if (type === 'fixed') return Math.max(0, price - value);
    if (type === 'vip') return price * 0.8;
    // Adding 'seasonal' or 'bogo' requires modifying this tested class
    return price;
  }
}

// ✅ Follows OCP: define a stable contract and extend via new strategies
interface DiscountStrategy {
  apply(price: number): number;
}

class PercentageDiscount implements DiscountStrategy {
  constructor(private readonly percent: number) {}
  apply(price: number): number {
    return price * (1 - this.percent / 100);
  }
}

class FixedDiscount implements DiscountStrategy {
  constructor(private readonly amount: number) {}
  apply(price: number): number {
    return Math.max(0, price - this.amount);
  }
}

class CheckoutPricing {
  calculateTotal(price: number, discount: DiscountStrategy): number {
    return discount.apply(price);
  }
}
```

**Key nuance:** OCP does *not* mean "never edit a file" (bug fixes still modify code). It means isolating known **axes of variation** behind abstractions so adding a new variant is additive.

---

### 🟢 Q5. What is the Liskov Substitution Principle (LSP) in simple terms?

**Answer:**
LSP states that if `SubType` is a subtype of `BaseType`, you should be able to **replace `BaseType` with `SubType` anywhere in your program without breaking callers or surprising them**.

In practice, a subtype must preserve the **behavioral contract** of its parent:
1. **No stricter preconditions:** Do not reject inputs that the base type accepts.
2. **No weaker postconditions:** Deliver at least the guarantees the base type promises.
3. **Preserve invariants:** Never leave the object in an invalid state according to base rules.
4. **No unexpected exceptions:** Do not throw `NotImplementedError` for methods advertised on the base type.

```typescript
// ❌ Classic LSP violation: Rectangle vs Square
class Rectangle {
  constructor(public width: number, public height: number) {}
  setWidth(w: number) { this.width = w; }
  setHeight(h: number) { this.height = h; }
  area() { return this.width * this.height; }
}

class Square extends Rectangle {
  override setWidth(w: number) { this.width = w; this.height = w; }
  override setHeight(h: number) { this.width = h; this.height = h; }
}

// Caller expects width and height to be independent — breaks when given a Square!
function resize(rect: Rectangle) {
  rect.setWidth(5);
  rect.setHeight(4);
  console.assert(rect.area() === 20); // Fails for Square (returns 16)
}

// ✅ Fix: model both as implementations of a shared immutable Shape contract
interface Shape {
  area(): number;
}

class ImmutableRectangle implements Shape {
  constructor(readonly width: number, readonly height: number) {}
  area() { return this.width * this.height; }
}

class ImmutableSquare implements Shape {
  constructor(readonly side: number) {}
  area() { return this.side * this.side; }
}
```

---

### 🟢 Q6. What is the Interface Segregation Principle (ISP), and how do you apply it in TypeScript?

**Answer:**
ISP states that **clients should not be forced to depend on methods or properties they do not use**. Prefer several small, role-focused interfaces over one giant "kitchen-sink" interface.

```typescript
// ❌ Violation: Fat interface forces read-only services to implement write methods
interface Repository<T> {
  findById(id: string): Promise<T | null>;
  findAll(): Promise<T[]>;
  save(entity: T): Promise<void>;
  delete(id: string): Promise<void>;
}

// ✅ Segregated into focused capabilities
interface ReadableRepository<T> {
  findById(id: string): Promise<T | null>;
  findAll(): Promise<T[]>;
}

interface WritableRepository<T> {
  save(entity: T): Promise<void>;
  delete(id: string): Promise<void>;
}

// Full repositories can compose both; audit logs only implement ReadableRepository
type CrudRepository<T> = ReadableRepository<T> & WritableRepository<T>;

class AuditLogRepository implements ReadableRepository<AuditLog> {
  async findById(id: string) { /* ... */ return null; }
  async findAll() { /* ... */ return []; }
}
```

**Frontend win:** In TypeScript UI code, ISP also applies to component inputs/props — pass only the fields a component actually renders (`Pick<User, 'name' | 'avatarUrl'>` or a small local interface) instead of passing a 40-field API DTO.

---

### 🟢 Q7. What is the Dependency Inversion Principle (DIP), and how does it differ from Dependency Injection (DI)?

**Answer:**
Interviewers frequently test whether you confuse **DIP**, **IoC**, and **DI**:

| Concept | Category | What It Means |
|---|---|---|
| **DIP** (Dependency Inversion Principle) | **Design principle** | High-level policy and low-level details both depend on an **abstraction** (interface/token), not on each other's concrete classes. |
| **IoC** (Inversion of Control) | **Architectural pattern** | Control of object creation or execution flow is handed off to a framework or container instead of being manually wired by your code. |
| **DI** (Dependency Injection) | **Implementation technique** | Passing dependencies into a consumer (via constructor, `inject()`, or function parameters) instead of calling `new Dependency()` inside it. |

```typescript
// You can have DI WITHOUT DIP:
class OrderService {
  // Injected, yes — but still tightly coupled to concrete StripeGateway
  constructor(private gateway: StripeGateway) {}
}

// DI + DIP together:
interface PaymentGateway {
  charge(amountCents: number): Promise<string>;
}

class OrderServiceDip {
  // Depends on abstraction AND receives it via DI
  constructor(private gateway: PaymentGateway) {}
}
```

**Summary:** DIP tells you *what* to depend on (abstractions); DI is *how* you supply the concrete implementation at runtime.

---

### 🟡 Q8. How does Angular's Dependency Injection system embody Dependency Inversion (DIP)?

**Answer:**
Angular's DI container lets high-level components and services request an **abstraction** (`InjectionToken` or `abstract class`) while the application configuration decides *which* concrete implementation to provide — per environment, per route, or per unit test.

```typescript
// ❌ Without DIP: tightly coupled to a concrete implementation
class OrderService {
  private db = new IndexedDbStorage(); // Hardcoded low-level detail
  save(order: Order) {
    return this.db.insert(order);
  }
}

// ✅ With DIP in Angular: depend on an InjectionToken abstraction
export interface OrderStorage {
  insert(order: Order): Promise<void>;
  findAll(): Promise<Order[]>;
}

export const ORDER_STORAGE = new InjectionToken<OrderStorage>('ORDER_STORAGE');

@Injectable({ providedIn: 'root' })
export class OrderService {
  private readonly storage = inject(ORDER_STORAGE);

  save(order: Order): Promise<void> {
    return this.storage.insert(order);
  }
}

// Wire concrete implementations at the composition root (app.config.ts or TestBed)
export const appConfig: ApplicationConfig = {
  providers: [
    // Production: swap freely without touching OrderService
    { provide: ORDER_STORAGE, useClass: HttpOrderStorage },
    // Offline mode: { provide: ORDER_STORAGE, useClass: IndexedDbOrderStorage },
    // Unit test:    { provide: ORDER_STORAGE, useValue: inMemoryStorageStub },
  ],
};
```

**Why `InjectionToken` or `abstract class`?** TypeScript `interface` declarations are erased during compilation and do not exist at runtime. Angular needs a runtime token (`InjectionToken<T>` or an `abstract class`) as the lookup key in the injector.

**Follow-up:** *When would you prefer `abstract class` over `InjectionToken`?*
Use an `abstract class` when you want a single symbol that works as both the TypeScript type *and* the DI token (or when sharing small base helper logic). Use `InjectionToken` for pure interfaces, configuration objects, primitives, or `multi: true` extension points.

---

### 🟡 Q9. How do you apply the Open/Closed Principle (OCP) to UI components and dynamic forms?

**Answer:**
In frontend UI code, OCP violations show up as **boolean prop explosion** (`isPrimary`, `isDanger`, `hasIcon`, `showFooter`) or massive `@switch` blocks that grow every time a new widget or form field is added.

Three idiomatic ways to keep UI components open for extension and closed for modification:

1. **Content Projection (`<ng-content>`) / Composition:** Let callers inject custom headers, footers, or actions instead of adding conditional flags.
2. **Host Directives (`hostDirectives`):** Compose cross-cutting behaviors (tooltips, analytics tracking, keyboard shortcuts) onto components without editing their internals.
3. **Component Registry + `NgComponentOutlet`:** Map field types to components dynamically instead of maintaining a giant `@switch`.

```typescript
// Contract for all dynamic form fields
export interface DynamicFieldComponent {
  readonly config: InputSignal<FieldConfig>;
  readonly control: InputSignal<FormControl>;
}

export const FIELD_COMPONENTS = new InjectionToken<
  Record<string, Type<DynamicFieldComponent>>
>('FIELD_COMPONENTS');

// Closed for modification: never needs edits when new field types are added
@Component({
  selector: 'app-dynamic-field',
  imports: [NgComponentOutlet],
  template: `
    @if (componentType(); as cmp) {
      <ng-container *ngComponentOutlet="cmp; inputs: fieldInputs()" />
    }
  `,
})
export class DynamicFieldHostComponent {
  private registry = inject(FIELD_COMPONENTS);

  readonly config = input.required<FieldConfig>();
  readonly control = input.required<FormControl>();

  readonly componentType = computed(() => this.registry[this.config().type] ?? null);
  readonly fieldInputs = computed(() => ({
    config: this.config(),
    control: this.control(),
  }));
}
```

Adding a `DateRangeFieldComponent` now only requires creating the component and registering it in the provider — `DynamicFieldHostComponent` stays untouched.

---

### 🟡 Q10. What are the most common LSP violations in TypeScript and frontend codebases?

**Answer:**
Beyond the textbook Rectangle/Square example, frontend engineers hit LSP bugs in four real-world places:

1. **Stubbed / throwing methods in subclasses:**
   `ReadOnlyRepository extends BaseRepository` throwing `new Error('delete not supported')`. Any caller typed as `BaseRepository` crashes at runtime.
   *Fix:* Split into `ReadRepository` and `WriteRepository` (ISP + LSP).
2. **Breaking `ControlValueAccessor` or form control contracts:**
   A custom `<app-date-input>` that ignores `setDisabledState()` or silently mutates the value without calling `onChange` violates the contract Angular Reactive Forms expects from every `ControlValueAccessor`.
3. **Wrapper UI components that break native semantics:**
   A custom `<app-button>` that extends or wraps `<button>` but swallows `disabled`, keyboard `Enter`/`Space` handling, or `type="submit"` cannot be substituted safely where a standard button is expected.
4. **Silent no-op or type-narrowing overrides:**
   A cache implementation `NoOpCache implements Cache` is LSP-safe *only* if `Cache.get(key)` is documented to return `T | undefined` (cache misses are valid). If callers assume `set(k, v)` guarantees `get(k) === v`, a `NoOpCache` violates the behavioral contract.

```typescript
// ❌ LSP violation: caller expects every StorageAdapter.set() to succeed or throw QuotaExceededError,
//    but ReadOnlyStorage throws UnsupportedOperationError
interface StorageAdapter {
  get(key: string): string | null;
  set(key: string, value: string): void;
}

// ✅ LSP-safe: separate read and write contracts
interface ReadStorage {
  get(key: string): string | null;
}
interface WriteStorage {
  set(key: string, value: string): void;
}
```

---

### 🟡 Q11. How do you apply Interface Segregation (ISP) to Angular components, services, and state facades?

**Answer:**
ISP in frontend applications eliminates **hidden coupling** and **brittle test fixtures**.

#### 1. Component Inputs (Segregated View Models)
```typescript
interface UserDto {
  id: string;
  firstName: string;
  lastName: string;
  email: string;
  avatarUrl: string;
  roles: string[];
  jwtRefreshToken: string;
  lastLoginIso: string;
}

// ❌ Coupled to the entire 8-field backend DTO
@Component({ selector: 'app-user-avatar', template: `<img [src]="user().avatarUrl" [alt]="user().firstName">` })
export class UserAvatarBadComponent {
  readonly user = input.required<UserDto>();
}

// ✅ Segregated: accepts only what it actually renders
export type AvatarUser = Pick<UserDto, 'firstName' | 'avatarUrl'>;

@Component({ selector: 'app-user-avatar', template: `<img [src]="user().avatarUrl" [alt]="user().firstName">` })
export class UserAvatarComponent {
  readonly user = input.required<AvatarUser>();
}
```

Because TypeScript is structurally typed, a parent holding a `UserDto` can pass it directly to `UserAvatarComponent` with zero mapping boilerplate — yet `UserAvatarComponent` can also be reused for `Author`, `Reviewer`, or lightweight unit tests without mocking `jwtRefreshToken` or `roles`.

#### 2. Segregated Service / Facade Tokens
If a large `AuthService` exposes `currentUser`, `login()`, `logout()`, `refreshToken()`, and `hasPermission()`, components that only need to check permissions can depend on a narrow `PermissionChecker` token (`{ hasPermission(p: string): Signal<boolean> }`) via `useExisting: AuthService`.

---

### 🟡 Q12. How does TypeScript's structural typing affect SOLID?

**Answer:**
TypeScript uses **structural typing** (compatibility is determined by shape, not explicit `implements` declarations), which changes how SOLID feels compared to Java or C#:

1. **ISP becomes almost free:**
   A function or component can declare a narrow interface `{ id: string; name: string }` and any richer object (`User`, `TeamMember`) satisfies it automatically without needing `implements Nameable` everywhere.
2. **DIP requires runtime tokens in Angular:**
   Because TypeScript interfaces are erased at compile time, you cannot write `inject(PaymentGateway)` if `PaymentGateway` is an `interface`. You must pair it with an `InjectionToken<PaymentGateway>` or an `abstract class`.
3. **LSP is partially checked by the compiler:**
   With `strictFunctionTypes: true`, TypeScript checks parameter contravariance and return-type covariance on function types (catching invalid overrides at compile time), though it still cannot verify runtime behavioral invariants (like `Square` mutating both dimensions).
4. **Watch out for excess property checks vs structural widening:**
   Passing an object literal directly triggers excess property checking, while passing a typed variable allows extra properties — useful for ISP, but be careful not to accidentally spread unexpected fields onto DOM elements or API payloads.

---

### 🟡 Q13. How do SOLID principles apply to functional code, hooks, and Angular Signals without classes?

**Answer:**
SOLID is often mislabeled as "OOP-only," but every principle translates cleanly to **modules, functions, custom hooks, and Signals**:

| Principle | Class-Based OOP | Functional / Signals / Hooks Frontend |
|---|---|---|
| **SRP** | Focused service classes | Focused pure functions, custom hooks (`useDebounce`), or signal stores (`CartStore`) with one clear concern. |
| **OCP** | Subclasses / Strategy classes | Higher-order functions, callback parameters, RxJS custom operators (`pipe(retryWithBackoff())`), and composition. |
| **LSP** | Substitutable subclasses | Pure functions and hooks honoring the same input/output contract (e.g., any `Comparator<T>` returning `-1 | 0 | 1`). |
| **ISP** | Small interfaces | Small parameter objects / `Pick<T, ...>` props instead of passing an entire global store object to every helper. |
| **DIP** | DI containers & `InjectionToken` | Passing dependencies as function arguments (`createOrderRepo(fetcher)`), React Context, or Angular `inject()` in functional guards/interceptors. |

```typescript
// Functional DIP + OCP + SRP with zero classes
type Fetcher = (url: string) => Promise<Response>;

export function createUserFetcher(fetcher: Fetcher) {
  return async function getUser(id: string): Promise<User> {
    const res = await fetcher(`/api/users/${id}`);
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    return res.json();
  };
}

// Production uses window.fetch; tests inject a fake Fetcher with zero module mocking
const getUser = createUserFetcher(fetch);
```

---

### 🟡 Q14. How do SOLID principles reinforce — or conflict with — each other?

**Answer:**
SOLID principles are a **system**, not five isolated checkboxes:

**How they reinforce each other:**
- **SRP enables OCP:** You cannot keep a module closed for modification if it mixes three unrelated responsibilities — changes to one will constantly force edits to the file.
- **DIP powers OCP:** Depending on an abstraction lets you plug in new implementations (OCP) without modifying the high-level caller.
- **LSP protects OCP:** OCP relies on polymorphism; if a new subtype violates LSP, extending the system breaks existing callers.
- **ISP supports SRP and LSP:** Small, focused interfaces prevent classes from accumulating unrelated responsibilities or throwing `NotImplementedError`.

**Where tensions appear:**
- **SRP vs. Cohesion:** Splitting a cohesive domain workflow into 12 tiny single-method classes creates "shotgun surgery" — one logical change now requires editing 6 files.
- **OCP vs. Simplicity (KISS):** Making *every* `if` statement a Strategy pattern adds indirection for variations that never happen.
- **DIP vs. Pragmatism:** Wrapping stable standard library APIs (like `Math`, `Date`, or `Array`) in interfaces adds boilerplate with little benefit unless determinism in tests is genuinely needed (e.g., injecting a `Clock` token for time-sensitive logic).

---

### 🟡 Q15. How does following SOLID directly improve unit testing and mocking?

**Answer:**
Every SOLID principle maps directly to a pain point in frontend unit tests:

- **SRP → Small, focused test suites:** Testing a pure `TaxCalculator` takes 5 lines with zero DOM or `TestBed` setup, instead of spinning up a full component with 8 mocked services.
- **DIP → No fragile module mocking:** Instead of `vi.mock('./api.service')` hacks that break on refactors, you simply provide `{ provide: USER_REPO, useValue: fakeRepo }` or pass a fake function argument.
- **ISP → Tiny test fixtures:** When `UserAvatarComponent` accepts `Pick<User, 'firstName' | 'avatarUrl'>`, tests pass `{ firstName: 'Ada', avatarUrl: '/ada.png' }` instead of a 30-field mock factory.
- **LSP → Reusable contract tests:** You can run the exact same test suite against `InMemoryStorage`, `LocalStorageAdapter`, and `IndexedDbAdapter` to verify all implementations honor the same `StorageAdapter` contract.
- **OCP → Safe regression isolation:** Adding a new strategy or plugin only requires unit tests for the new unit + a wiring test, leaving existing tested strategies untouched.

---

### 🔴 Q16. Walk through refactoring a service that violates multiple SOLID principles.

**Answer:**
Consider a classic enterprise "God Service" that violates **SRP**, **OCP**, **ISP**, and **DIP**:

```typescript
// ❌ Before: violates SRP (CRUD + export + email + validation),
//    OCP (adding JSON export edits this class), DIP (hardcoded concrete dependencies),
//    and ISP (callers needing validation pull in HTTP and export logic).
@Injectable({ providedIn: 'root' })
export class UserService {
  private http = inject(HttpClient);

  getUsers(): Observable<User[]> {
    return this.http.get<User[]>('/api/users');
  }

  exportUsers(users: User[], format: 'csv' | 'pdf'): string {
    if (format === 'csv') return /* CSV logic */ '';
    if (format === 'pdf') return /* PDF logic */ '';
    throw new Error('Unsupported format');
  }

  sendWelcomeEmail(user: User): void {
    // Direct SMTP / third-party SDK call hardcoded here
  }

  validateUser(user: User): string[] {
    // Complex validation rules mixed with HTTP service
    return [];
  }
}
```

#### Step-by-step Refactoring:
1. **SRP:** Split into `UserRepository` (data access), `UserValidator` (domain rules), `WelcomeNotifier` (messaging), and `UserExporter` (export orchestration).
2. **OCP + DIP:** Define an `ExportStrategy` abstraction and register strategies via a `multi: true` `InjectionToken` so adding JSON or Excel export requires **zero** edits to `UserExporter`.
3. **ISP:** Each consumer injects only the narrow capability it needs.

```typescript
// ✅ After: clean separation of responsibilities + extensible export registry

// 1. Data access only (SRP)
@Injectable({ providedIn: 'root' })
export class UserApiService {
  private http = inject(HttpClient);

  getUsers(): Observable<User[]> {
    return this.http.get<User[]>('/api/users');
  }

  createUser(dto: CreateUserDto): Observable<User> {
    return this.http.post<User>('/api/users', dto);
  }
}

// 2. Pure domain validation — easy to unit test with zero TestBed (SRP)
export function validateUser(user: CreateUserDto): string[] {
  const errors: string[] = [];
  if (!user.email.includes('@')) errors.push('Invalid email');
  return errors;
}

// 3. Notification abstraction (DIP)
export interface UserNotifier {
  sendWelcome(user: User): Observable<void>;
}
export const USER_NOTIFIER = new InjectionToken<UserNotifier>('USER_NOTIFIER');

// 4. Extensible export strategies (OCP + DIP)
export interface UserExportStrategy {
  readonly format: string;
  export(users: readonly User[]): string;
}

export const USER_EXPORT_STRATEGIES = new InjectionToken<UserExportStrategy[]>(
  'USER_EXPORT_STRATEGIES',
);

@Injectable()
export class CsvExportStrategy implements UserExportStrategy {
  readonly format = 'csv';
  export(users: readonly User[]): string {
    return users.map((u) => `${u.id},${u.email}`).join('\n');
  }
}

@Injectable()
export class JsonExportStrategy implements UserExportStrategy {
  readonly format = 'json';
  export(users: readonly User[]): string {
    return JSON.stringify(users, null, 2);
  }
}

// Closed for modification: supports any registered strategy automatically
@Injectable({ providedIn: 'root' })
export class UserExportService {
  private readonly strategies = new Map(
    inject(USER_EXPORT_STRATEGIES).map((s) => [s.format, s]),
  );

  export(users: readonly User[], format: string): string {
    const strategy = this.strategies.get(format);
    if (!strategy) throw new Error(`No export strategy registered for "${format}"`);
    return strategy.export(users);
  }
}
```

**Interview talking point:** Notice that `validateUser` does not even need to be an `@Injectable()` class — making stateless domain logic a pure function keeps the design lean and avoids unnecessary DI boilerplate.

---

### 🔴 Q17. How do you design a plugin architecture in Angular using OCP, DIP, and `multi: true` providers?

**Answer:**
Angular's `multi: true` providers combined with `InjectionToken` and `provide*()` helper functions are the idiomatic way to build extensible plugin systems (analytics sinks, HTTP interceptors, dashboard widgets, command-palette actions, or custom validators).

```typescript
// 1. Plugin contract (DIP)
export interface AnalyticsSink {
  readonly name: string;
  track(event: string, payload: Record<string, unknown>): void;
}

export const ANALYTICS_SINKS = new InjectionToken<AnalyticsSink[]>('ANALYTICS_SINKS');

// 2. Ergonomic registration helper (follows Angular's modern provide* convention)
export function provideAnalyticsSink(sink: Type<AnalyticsSink>): Provider {
  return { provide: ANALYTICS_SINKS, useClass: sink, multi: true };
}

// 3. Core orchestrator (closed for modification — OCP)
@Injectable({ providedIn: 'root' })
export class AnalyticsService {
  private readonly sinks = inject(ANALYTICS_SINKS, { optional: true }) ?? [];

  track(event: string, payload: Record<string, unknown> = {}): void {
    for (const sink of this.sinks) {
      try {
        sink.track(event, payload);
      } catch (err) {
        // Isolate plugin failures so one broken sink does not break others
        console.error(`[Analytics:${sink.name}] failed`, err);
      }
    }
  }
}

// 4. Composition root (app.config.ts) — extend by adding providers only
export const appConfig: ApplicationConfig = {
  providers: [
    provideAnalyticsSink(Ga4AnalyticsSink),
    provideAnalyticsSink(PostHogAnalyticsSink),
  ],
};
```

**Staff-level details to mention:**
- Always inject with `{ optional: true }` so the app does not crash if zero plugins are registered.
- Isolate errors per plugin (defensive boundary) so a failing third-party sink never breaks the user flow.
- In lazy-loaded routes, `multi: true` providers provided at the route level create a new array for that route's `EnvironmentInjector` rather than merging automatically with root — document or handle hierarchical lookup explicitly if plugins span lazy boundaries.

---

### 🔴 Q18. How do SOLID principles map to Clean / Hexagonal Architecture on the frontend — and where should you stop?

**Answer:**
**Hexagonal Architecture (Ports & Adapters)** and **Clean Architecture** are architectural applications of **DIP** and **SRP**:

```text
[ UI Components / Templates ]   (Driving Adapters)
              │
              ▼
[ Application / Use Cases ]     (Orchestration, Facades, Signal Stores)
              │
              ▼
[ Domain Models & Pure Rules ]  (Zero framework imports)
              ▲
              │  (implements Port / InjectionToken)
[ Infrastructure Adapters ]     (HttpClient, LocalStorage, WebSockets)
```

- **Ports** = TypeScript interfaces + `InjectionToken`s owned by the domain/application layer (DIP).
- **Adapters** = concrete HTTP services, IndexedDB wrappers, or UI components that translate external formats to/from domain types.

**Where to stop (avoiding backend over-engineering on the frontend):**
- Most frontend apps are **UI & state synchronization layers**, not heavy domain engines.
- Blindly copying Java-style Clean Architecture (`ApiDto -> Mapper -> DomainEntity -> Mapper -> UseCase -> Mapper -> ViewModel -> Component`) means adding one field to a form requires touching 6 files.
- **Pragmatic rule:** Use strict Ports & Adapters only for **high-volatility or high-complexity boundaries** (e.g., offline-first sync engines, rich canvas editors, swappable payment/auth SDKs, or complex pricing calculators). For standard CRUD features, a clean **Feature-based layered structure** (`ui/`, `data-access/`, `util/`) gives 90% of the benefit at 20% of the ceremony.

---

### 🔴 Q19. When should you intentionally violate SOLID, and how do you avoid over-engineering?

**Answer:**
At Senior and Staff levels, interviewers *expect* you to recognize that **SOLID principles are heuristics, not laws**. Blind adherence causes **premature abstraction**, **indirection**, and **file sprawl**.

**When violating SOLID is the right engineering call:**
1. **Prototypes, spikes, and short-lived experiments:** Speed of learning beats architectural purity.
2. **Only one implementation exists (YAGNI):** Creating `IUserService` + `USER_SERVICE_TOKEN` + `UserServiceImpl` when you will only ever talk to one REST API adds indirection with zero payoff. Wait until a *second* implementation or genuine testing pain appears (**Rule of Three**).
3. **High cohesion in small components:** Splitting a 60-line component into 4 files (component, presenter, service, interface) makes it *harder* to read and debug.
4. **Performance-critical hot paths:** Tight rendering loops (canvas, WebGL, virtualization) may intentionally inline logic or mutate pre-allocated buffers rather than allocating strategy objects per frame.

**Diagnostic question for code reviews:**
*"What specific, likely change does this abstraction make easier — and is that benefit worth the extra indirection today?"* If you cannot name a concrete axis of change, keep it simple and refactor when the pain actually arrives.

---

### 🔴 Q20. How do you enforce Dependency Inversion and architectural boundaries in a large monorepo?

**Answer:**
Code reviews alone do not scale across 50+ engineers. In large TypeScript/Angular monorepos (Nx, Turborepo), you enforce SOLID boundaries **mechanically in CI**:

1. **Module Boundary Lint Rules (`@nx/enforce-module-boundaries` or `eslint-plugin-boundaries`):**
   Tag libraries by **layer** (`type:ui`, `type:feature`, `type:data-access`, `type:domain`, `type:util`) and **domain** (`scope:checkout`, `scope:catalog`).
   - `type:domain` can only depend on `type:util` (zero framework or HTTP imports → enforces DIP).
   - `type:ui` (presentational components) cannot depend on `type:data-access` (enforces SRP & ISP).
   - Cross-domain imports must go through an explicit public API (`scope:shared` or `type:api`).
2. **Strict Public Entry Points (`index.ts`):**
   Export only interfaces, `InjectionToken`s, and `provide*()` functions from a library's barrel file. Keep concrete implementation classes private to the library so other teams *cannot* import them directly.
3. **Architecture Fitness Tests:**
   For critical invariants (e.g., no `HttpClient` imports inside `*.component.ts` or `domain/`), add an ESLint `no-restricted-imports` rule so violations fail immediately in the IDE and CI.

```json
// Example Nx module boundary constraint enforcing DIP & layered SRP
{
  "@nx/enforce-module-boundaries": [
    "error",
    {
      "depConstraints": [
        { "sourceTag": "type:domain", "onlyDependOnLibsWithTags": ["type:util"] },
        { "sourceTag": "type:ui", "onlyDependOnLibsWithTags": ["type:ui", "type:util", "type:domain"] },
        { "sourceTag": "type:feature", "onlyDependOnLibsWithTags": ["type:ui", "type:data-access", "type:domain", "type:util"] },
        { "sourceTag": "type:data-access", "onlyDependOnLibsWithTags": ["type:domain", "type:util"] }
      ]
    }
  ]
}
```

---

### 🔴 Q21. How do covariance, contravariance, and invariance enforce LSP in TypeScript?

**Answer:**
Variance describes how subtyping of complex types (functions, generics, arrays) relates to subtyping of their type arguments — it is the **type-system formalization of LSP**:

Assuming `Admin` is a subtype of `User` (`Admin extends User`):
- **Covariant (outputs / return types):** `() => Admin` is assignable to `() => User`. Returning a *more specific* type is always safe for callers expecting `User`.
- **Contravariant (inputs / function parameters):** `(u: User) => void` is assignable to `(a: Admin) => void`. A handler that accepts *any* `User` can safely handle an `Admin`, but a handler requiring `Admin.permissions` **cannot** safely handle a plain `User`.
- **Invariant (mutable read + write):** `MutableBox<Admin>` is *neither* a subtype nor supertype of `MutableBox<User>` because reading requires covariance while writing requires contravariance.

```typescript
interface User { id: string; }
interface Admin extends User { permissions: string[]; }

// TypeScript 4.7+ explicit variance annotations
interface Producer<out T> { get(): T; }          // Covariant (output only)
interface Consumer<in T> { accept(v: T): void; } // Contravariant (input only)
interface Store<in out T> { get(): T; set(v: T): void; } // Invariant

// ⚠️ Classic TypeScript LSP pitfall: method syntax is BIVARIANT even with strictFunctionTypes!
interface HandlerUnsafe {
  handle(user: User): void; // Method shorthand: allows unsafe narrowing!
}

interface HandlerSafe {
  handle: (user: User) => void; // Property function syntax: enforces contravariance!
}

const adminOnly = (admin: Admin) => console.log(admin.permissions.length);

const unsafe: HandlerUnsafe = { handle: adminOnly }; // Compiles, but crashes if passed a plain User!
// const safe: HandlerSafe = { handle: adminOnly };  // ❌ Compile error: LSP violation caught!
```

**Why this comes up in senior interviews:** Knowing the difference between method shorthand (`handle(u: User): void`) and property function syntax (`handle: (u: User) => void`) under `strictFunctionTypes` shows deep mastery of TypeScript's type system and how it catches LSP violations before runtime.

---

### 🔴 Q22. How do SOLID principles relate to DRY, KISS, YAGNI, and the Law of Demeter in code reviews?

**Answer:**
Strong engineers balance SOLID against complementary design heuristics during code reviews:

| Principle | Core Idea | Relationship to SOLID |
|---|---|---|
| **DRY** (*Don't Repeat Yourself*) | Avoid duplicating *business knowledge*, not every two similar lines of code. | Over-applying DRY merges unrelated actors and **violates SRP**. Duplication is cheaper than the wrong abstraction. |
| **KISS** (*Keep It Simple*) | Prefer the simplest design that cleanly solves the problem. | Acts as a guardrail against **over-applying OCP/DIP** with unnecessary interfaces and factories. |
| **YAGNI** (*You Aren't Gonna Need It*) | Do not build extensibility hooks for hypothetical future requirements. | Tells you *when* to introduce OCP/DIP: when real variation exists, not on day one. |
| **Law of Demeter** (*Principle of Least Knowledge*) | Talk only to immediate collaborators (`order.total()` instead of `order.customer.billing.address.zip`). | Reinforces **ISP** and **encapsulation** by preventing deep structural coupling across object graphs. |

**Code review checklist:**
- Flag **SRP / Law of Demeter** violations early — they cause immediate maintenance and test pain.
- Flag **LSP** violations immediately — they cause subtle runtime bugs.
- Apply **OCP / DIP** selectively where requirements are actively varying or external infrastructure needs isolation, keeping **KISS** and **YAGNI** in the driver's seat.
