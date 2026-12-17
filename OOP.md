# 🚀 Object-Oriented Programming (OOP) Interview Preparation Guide
> 🟢 Easy | 🟡 Medium | 🔴 Advanced
> ⬜ Not Reviewed | ✅ Reviewed

Concept, design, and practical OOP questions for frontend engineers — from the four pillars, access modifiers, and prototypes to SOLID, classic design patterns, TypeScript class pitfalls, and combining OOP with modern reactive frontend architecture.

---

## Table of Contents

### 🟢 Easy (10)

- [🟢 Q1 - What is Object-Oriented Programming (OOP), and what are its four pillars?](#-q1-what-is-object-oriented-programming-oop-and-what-are-its-four-pillars)
- [🟢 Q2 - What is the difference between a class, an object, and a constructor?](#-q2-what-is-the-difference-between-a-class-an-object-and-a-constructor)
- [🟢 Q3 - What is encapsulation, and how do getters and setters protect state?](#-q3-what-is-encapsulation-and-how-do-getters-and-setters-protect-state)
- [🟢 Q4 - How do `public`, `private`, `protected`, `readonly`, and `#private` differ?](#-q4-how-do-public-private-protected-readonly-and-private-differ)
- [🟢 Q5 - What is abstraction, and how does it differ from encapsulation?](#-q5-what-is-abstraction-and-how-does-it-differ-from-encapsulation)
- [🟢 Q6 - What is the difference between an `interface` and an `abstract class`?](#-q6-what-is-the-difference-between-an-interface-and-an-abstract-class)
- [🟢 Q7 - What is inheritance (`extends`, `super`), and how does method overriding work?](#-q7-what-is-inheritance-extends-super-and-how-does-method-overriding-work)
- [🟢 Q8 - What is polymorphism, and what types exist in TypeScript?](#-q8-what-is-polymorphism-and-what-types-exist-in-typescript)
- [🟢 Q9 - What is the difference between `static` and instance members?](#-q9-what-is-the-difference-between-static-and-instance-members)
- [🟢 Q10 - What is the difference between coupling and cohesion?](#-q10-what-is-the-difference-between-coupling-and-cohesion)

### 🟡 Medium (10)

- [🟡 Q11 - Why do engineers say "favor composition over inheritance"?](#-q11-why-do-engineers-say-favor-composition-over-inheritance)
- [🟡 Q12 - What is the subclass initialization order trap in JavaScript/TypeScript?](#-q12-what-is-the-subclass-initialization-order-trap-in-javascripttypescript)
- [🟡 Q13 - How do structural typing and `instanceof` affect OOP in TypeScript?](#-q13-how-do-structural-typing-and-instanceof-affect-oop-in-typescript)
- [🟡 Q14 - How do SOLID principles connect to and reinforce OOP?](#-q14-how-do-solid-principles-connect-to-and-reinforce-oop)
- [🟡 Q15 - Explain the Liskov Substitution Principle (LSP) with real-world violations.](#-q15-explain-the-liskov-substitution-principle-lsp-with-real-world-violations)
- [🟡 Q16 - What are Dependency Injection (DI) and Inversion of Control (IoC)?](#-q16-what-are-dependency-injection-di-and-inversion-of-control-ioc)
- [🟡 Q17 - When should you use Factory, Abstract Factory, and Builder patterns?](#-q17-when-should-you-use-factory-abstract-factory-and-builder-patterns)
- [🟡 Q18 - How do Adapter, Decorator, Facade, and Proxy patterns differ?](#-q18-how-do-adapter-decorator-facade-and-proxy-patterns-differ)
- [🟡 Q19 - How do Strategy and State patterns differ?](#-q19-how-do-strategy-and-state-patterns-differ)
- [🟡 Q20 - How do you implement the Observer pattern, and how does it compare to Pub/Sub and RxJS?](#-q20-how-do-you-implement-the-observer-pattern-and-how-does-it-compare-to-pubsub-and-rxjs)

### 🔴 Advanced (8)

- [🔴 Q21 - Why is Singleton often considered an anti-pattern, and what replaces it?](#-q21-why-is-singleton-often-considered-an-anti-pattern-and-what-replaces-it)
- [🔴 Q22 - How do Command and Memento patterns power undo/redo in frontend apps?](#-q22-how-do-command-and-memento-patterns-power-undoredo-in-frontend-apps)
- [🔴 Q23 - How do you spot and fix classic OOP anti-patterns in code reviews?](#-q23-how-do-you-spot-and-fix-classic-oop-anti-patterns-in-code-reviews)
- [🔴 Q24 - How do you reconcile stateful OOP domain models with immutable UI state?](#-q24-how-do-you-reconcile-stateful-oop-domain-models-with-immutable-ui-state)
- [🔴 Q25 - How do OOP and Functional Programming (FP) compare, and how do you combine them?](#-q25-how-do-oop-and-functional-programming-fp-compare-and-how-do-you-combine-them)
- [🔴 Q26 - When are classes a bad choice in modern frontend applications?](#-q26-when-are-classes-a-bad-choice-in-modern-frontend-applications)
- [🔴 Q27 - Why does `res.json() as User` break class methods, and how do you hydrate DTOs safely?](#-q27-why-does-resjson-as-user-break-class-methods-and-how-do-you-hydrate-dtos-safely)
- [🔴 Q28 - How do you approach an Object-Oriented Design (OOD / LLD) interview question?](#-q28-how-do-you-approach-an-object-oriented-design-ood--lld-interview-question)

---

## Interview Questions

### 🟢 Q1. What is Object-Oriented Programming (OOP), and what are its four pillars?

> **Status:** ⬜ Not Reviewed

**Answer:**
Object-Oriented Programming organizes code around **objects** that bundle data (state) with the methods (behavior) that work on it. It rests on four pillars: **Encapsulation**, **Abstraction**, **Inheritance**, and **Polymorphism**.

1. **Encapsulation** — Bundle data and methods inside a unit and hide internal details behind a controlled public API (`private`, `protected`, `#field`).
2. **Abstraction** — Expose *what* an object can do while hiding *how* it does it (interfaces, abstract classes).
3. **Inheritance** — Reuse and specialize behavior by letting a child class extend a parent class (`extends`).
4. **Polymorphism** — Use different concrete types through the same interface or base class, letting each type run its own behavior.

```typescript
// All four pillars in one example
abstract class NotificationChannel {
  // Abstraction: defines the contract without locking in how messages are sent
  constructor(protected readonly recipient: string) {} // Encapsulation: protected state

  abstract send(message: string): void;

  formatHeader(): string {
    return `[To: ${this.recipient}]`;
  }
}

class EmailChannel extends NotificationChannel {
  // Inheritance
  override send(message: string): void {
    // Polymorphism: Email-specific implementation
    console.log(`Email ${this.formatHeader()} ${message}`);
  }
}

class SmsChannel extends NotificationChannel {
  // Inheritance
  override send(message: string): void {
    // Polymorphism: SMS-specific implementation
    console.log(`SMS ${this.formatHeader()} ${message}`);
  }
}

// Polymorphic usage: caller doesn't care which channel it has
const channels: NotificationChannel[] = [
  new EmailChannel("ada@example.com"),
  new SmsChannel("+15550100"),
];
channels.forEach((channel) => channel.send("Your order has shipped!"));
```

- **Frontend reality check:** In modern TypeScript, Angular, and React apps, you use **Encapsulation**, **Abstraction**, and **Polymorphism** every day (services, interfaces, DI, strategies). You rarely use **Inheritance**, preferring composition instead (see Q11).

---

### 🟢 Q2. What is the difference between a class, an object, and a constructor?

> **Status:** ⬜ Not Reviewed

**Answer:**
A **class** is a blueprint that defines properties and methods. An **object (instance)** is a concrete copy built from that blueprint with its own state, and a **constructor** is the special method that runs automatically with `new` to put that instance into a valid starting state.

```typescript
class BankAccount {
  private balance: number;

  // Constructor runs on `new BankAccount(...)`
  // TypeScript parameter property `public readonly owner` declares & assigns automatically
  constructor(
    public readonly owner: string,
    initialBalance: number,
  ) {
    if (initialBalance < 0) {
      throw new Error("Initial balance cannot be negative");
    }
    this.balance = initialBalance;
  }

  deposit(amount: number): void {
    if (amount <= 0) throw new Error("Amount must be positive");
    this.balance += amount;
  }

  getBalance(): number {
    return this.balance;
  }
}

// Two separate objects with independent state, sharing the same prototype methods
const alice = new BankAccount("Alice", 1000);
const bob = new BankAccount("Bob", 500);

alice.deposit(250);
alice.getBalance(); // 1250 — bob is still 500
```

- **Good constructor hygiene:** Keep constructors fast and synchronous. Validate arguments and set up your initial state, but don't trigger network calls or heavy side effects in a constructor — use a static `async` factory method instead (see Q9).
- **Modern TS note:** Parameter properties (`constructor(private x: number)`) generate runtime JS and are rejected under TypeScript 5.8's `--erasableSyntaxOnly` (see `TypeScript.md` Q35). Declaring explicit class fields works everywhere.

---

### 🟢 Q3. What is encapsulation, and how do getters and setters protect state?

> **Status:** ⬜ Not Reviewed

**Answer:**
**Encapsulation** hides an object's internal fields and exposes controlled methods or `get`/`set` accessors instead. That stops outside code from putting the object into an invalid state and enforces **invariants** (rules that must always hold true).

```typescript
class Temperature {
  #celsius: number;

  constructor(celsius: number) {
    this.#celsius = 0;
    this.celsius = celsius; // reuse setter validation
  }

  get celsius(): number {
    return this.#celsius;
  }

  // Controlled write access with invariant validation
  set celsius(value: number) {
    if (value < -273.15) {
      throw new RangeError("Temperature cannot be below absolute zero (-273.15°C)");
    }
    this.#celsius = value;
  }

  // Computed property: callers don't know whether fahrenheit is stored or calculated
  get fahrenheit(): number {
    return (this.#celsius * 9) / 5 + 32;
  }
}

const temp = new Temperature(100);
temp.fahrenheit;   // 212
temp.celsius = -300; // RangeError!
```

- **Why it matters:**
  - **Enforces invariants in one place:** no caller can accidentally put the object into an impossible state.
  - **Safe refactoring:** you can switch `#celsius` to `#kelvin` internally without breaking any callers.
  - **Watch out for reference leaks:** returning a private array directly (`get items() { return this.#items; }`) lets callers call `obj.items.push(...)` and bypass encapsulation! Return a copy (`[...this.#items]`) or `readonly T[]`.

---

### 🟢 Q4. How do `public`, `private`, `protected`, `readonly`, and `#private` differ?

> **Status:** ⬜ Not Reviewed

**Answer:**
Access modifiers control **who can read or change class members**. The big TypeScript catch is that `public`, `private`, `protected`, and `readonly` only exist **at compile time**, while JavaScript's `#private` fields are enforced **at runtime** by the JS engine.

| Modifier | Same class | Subclass | Outside | Runtime enforced? |
| --- | --- | --- | --- | --- |
| `public` (default) | ✅ | ✅ | ✅ | N/A |
| `protected` | ✅ | ✅ | ❌ | ❌ Compile-time only |
| `private` | ✅ | ❌ | ❌ | ❌ Compile-time only |
| `#private` (ES2022) | ✅ | ❌ | ❌ | ✅ Hard runtime privacy |
| `readonly` | Assign in declaration/constructor | Read only | Read only | ❌ Compile-time only |

```typescript
class AuthSession {
  public readonly userId: string;
  protected expiresAt: number;
  private tsSecret = "visible-in-js-at-runtime";
  #runtimeToken: string; // truly hidden even from Object.keys / Reflect / bracket access

  constructor(userId: string, token: string, ttlMs: number) {
    this.userId = userId;
    this.#runtimeToken = token;
    this.expiresAt = Date.now() + ttlMs;
  }

  getAuthHeader(): string {
    return `Bearer ${this.#runtimeToken}`;
  }
}

const session = new AuthSession("u_1", "tok_live_123", 60_000);
// (session as any)["tsSecret"]  -> "visible-in-js-at-runtime" (bypassable!)
// (session as any)["#runtimeToken"] -> undefined (truly private!)
```

- **Interview gotcha:** `#private` fields aren't accessible in subclasses (there's no `#protected`), and `JSON.stringify` or object spread `{ ...instance }` silently skips them. (See `JavaScript.md` for `#private` runtime details.)

---

### 🟢 Q5. What is abstraction, and how does it differ from encapsulation?

> **Status:** ⬜ Not Reviewed

**Answer:**
**Abstraction** is about **exposing a simple, high-level contract** (*what* an object does, hiding the complex details). **Encapsulation** is about **hiding and protecting internal state** (*how* the data is stored and guarded from direct tampering).

| Dimension | Abstraction | Encapsulation |
| --- | --- | --- |
| Primary goal | Keep things simple for callers | Protect internal state & enforce invariants |
| Focus | External contract (*what* it does) | Internal implementation (*how* it's stored & guarded) |
| TypeScript tools | `interface`, `abstract class`, public method signatures | `private`, `protected`, `#field`, closures, getters/setters |
| Analogy | A car's steering wheel & pedals | Locking the engine under the hood so drivers can't poke pistons |

```text
┌── Abstraction (outer public contract: charge()) ──────────┐
│  ┌── Encapsulation (inner hidden state & helpers) ─────┐  │
│  │  #apiKey, #post(), retry logic                      │  │
│  └─────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────┘
```

```typescript
// ABSTRACTION: callers only depend on this simple contract
interface PaymentGateway {
  charge(amountCents: number, currency: string): Promise<{ transactionId: string }>;
}

// ENCAPSULATION: StripeGateway hides its API key, retry logic, and HTTP plumbing
class StripeGateway implements PaymentGateway {
  #apiKey: string;

  constructor(apiKey: string) {
    this.#apiKey = apiKey;
  }

  async charge(amountCents: number, currency: string) {
    const res = await this.#post("/v1/charges", { amount: amountCents, currency });
    return { transactionId: res.id };
  }

  async #post(path: string, body: unknown): Promise<{ id: string }> {
    const res = await fetch(`https://api.stripe.com${path}`, {
      method: "POST",
      headers: { Authorization: `Bearer ${this.#apiKey}` },
      body: JSON.stringify(body),
    });
    return res.json();
  }
}
```

- **How they work together:** Encapsulation is usually what keeps an abstraction safe — it hides the messy internals so callers can only go through the clean interface.

---

### 🟢 Q6. What is the difference between an `interface` and an `abstract class`?

> **Status:** ⬜ Not Reviewed

**Answer:**
An **`interface`** is a pure compile-time contract with zero runtime output, and a class can implement as many as it needs. An **`abstract class`** compiles to a real JavaScript class that can hold shared state, constructors, and helper methods, but a class can only extend one.

| Feature | `interface` | `abstract class` |
| --- | --- | --- |
| Runtime JavaScript output | None (completely erased) | Real JS class emitted |
| Concrete method bodies & state | ❌ No | ✅ Yes |
| Constructors & access modifiers | ❌ No | ✅ Yes (`protected`, `private`, `#field`) |
| Multiple inheritance / implementation | `implements A, B, C` | `extends` only **one** base class |
| Angular Dependency Injection token | ❌ Erased (needs `InjectionToken`) | ✅ Works directly as a DI token! |

```typescript
// Pure contract: zero runtime cost, composable
interface Serializable {
  serialize(): string;
}

// Partial implementation: shared helper + required abstract hook
abstract class BaseWidget {
  constructor(protected readonly id: string) {}

  abstract render(): string; // Subclasses MUST implement this

  logMount(): void {
    // Shared concrete behavior
    console.log(`[${this.constructor.name}#${this.id}] mounted`);
  }
}

class MetricCard extends BaseWidget implements Serializable {
  override render(): string {
    return `<section id="${this.id}">42</section>`;
  }

  serialize(): string {
    return JSON.stringify({ id: this.id });
  }
}
```

- **Rule of thumb:** Default to `interface` for contracts and DTOs. Reach for an `abstract class` only when multiple closely related classes genuinely share state/lifecycle logic — or in Angular when you want a single type to act as both the contract and the runtime DI token.

---

### 🟢 Q7. What is inheritance (`extends`, `super`), and how does method overriding work?

> **Status:** ⬜ Not Reviewed

**Answer:**
**Inheritance** lets a subclass reuse properties and methods from a parent class via `extends`, call the parent's constructor or methods with `super`, and replace parent behavior through **method overriding**.

```typescript
class Logger {
  constructor(protected readonly prefix: string) {}

  log(message: string): string {
    return `[${this.prefix}] ${message}`;
  }
}

class TimestampLogger extends Logger {
  constructor(
    prefix: string,
    private readonly clock: () => Date = () => new Date(),
  ) {
    super(prefix); // MUST be called before accessing `this`
  }

  // `override` tells TypeScript to verify the parent actually has `log`
  override log(message: string): string {
    return `${this.clock().toISOString()} ${super.log(message)}`;
  }
}

const logger = new TimestampLogger("API");
logger.log("Started"); // "2026-12-17T13:00:00.000Z [API] Started"
```

- **Why `override` + `noImplicitOverride: true` matters:** if a teammate renames `Logger.log` to `Logger.write`, your subclass method silently stops overriding anything and turns into dead code. With `override`, TypeScript catches the mismatch right away at compile time.
- **Constructor rule:** in JS/TS, a subclass constructor **must** call `super(...)` before touching `this`, because the parent constructor creates and sets up the instance.

---

### 🟢 Q8. What is polymorphism, and what types exist in TypeScript?

> **Status:** ⬜ Not Reviewed

**Answer:**
**Polymorphism** ("many forms") lets the same code work with different types without knowing their exact details. In TypeScript OOP, three kinds come up in interviews:

1. **Subtype (Runtime) Polymorphism** — Different subclasses or implementations define the same method, and JS picks the right one at runtime (dynamic dispatch).
2. **Parametric Polymorphism (Generics)** — One function or class works with any type `<T>` while keeping type safety.
3. **Ad-hoc Polymorphism (Overloading)** — One function name accepts multiple distinct parameter/return signatures.

```typescript
// 1. Subtype (runtime) polymorphism
interface DiscountRule {
  apply(priceCents: number): number;
}
class PercentOff implements DiscountRule {
  constructor(private percent: number) {}
  apply(priceCents: number): number {
    return Math.round(priceCents * (1 - this.percent / 100));
  }
}
class FlatOff implements DiscountRule {
  constructor(private offCents: number) {}
  apply(priceCents: number): number {
    return Math.max(0, priceCents - this.offCents);
  }
}

function checkout(price: number, rule: DiscountRule): number {
  return rule.apply(price); // Dynamic dispatch based on the concrete object
}

// 2. Parametric polymorphism (generics)
class Box<T> {
  constructor(public readonly value: T) {}
}

// 3. Ad-hoc polymorphism (TypeScript overload signatures -> single runtime body)
function format(value: Date): string;
function format(value: number, decimals: number): string;
function format(value: Date | number, decimals = 2): string {
  return value instanceof Date ? value.toISOString() : value.toFixed(decimals);
}
```

- **Why it matters:** it replaces long `if (type === 'A') ... else if (type === 'B') ...` chains and lets you add new behaviors without editing existing callers (Open/Closed Principle).

---

### 🟢 Q9. What is the difference between `static` and instance members?

> **Status:** ⬜ Not Reviewed

**Answer:**
**Instance members** live on each object created with `new` (or on `Class.prototype`), where `this` points to that specific object. **`static` members** belong to the **class itself** — shared across all instances and accessed as `ClassName.member`.

```typescript
class User {
  static #maxNameLength: number;
  private static createdCount = 0;

  // ES2022 static initialization block (runs once when the class is evaluated)
  static {
    const configuredMax = 50; // e.g., loaded from runtime config
    if (configuredMax < 1) {
      throw new RangeError("MAX_NAME_LENGTH must be positive");
    }
    User.#maxNameLength = configuredMax;
  }

  static get MAX_NAME_LENGTH(): number {
    return User.#maxNameLength;
  }

  private constructor(
    public readonly id: string,
    public readonly name: string,
  ) {
    User.createdCount++;
  }

  // Static factory method: clearer name, can validate or be async!
  static create(name: string): User {
    const trimmed = name.trim();
    if (!trimmed || trimmed.length > User.MAX_NAME_LENGTH) {
      throw new Error("Invalid user name");
    }
    return new User(crypto.randomUUID(), trimmed);
  }

  static getTotalCreated(): number {
    return User.createdCount;
  }
}

const u = User.create("Ada");
User.getTotalCreated(); // 1
```

- **Best uses for `static`:**
  - **Named factory methods** (`User.fromJSON(dto)`, `Money.fromCents(500)`, `Connection.connect()` for `async` construction since constructors can't be `async`).
  - **Class constants** and pure helpers tightly tied to the class.
- **When to avoid `static`:** avoid storing mutable global state or hardcoding `ApiService.fetch()` static calls inside business logic — static calls can't easily be swapped or mocked via Dependency Injection.

---

### 🟢 Q10. What is the difference between coupling and cohesion?

> **Status:** ⬜ Not Reviewed

**Answer:**
**Cohesion** is how closely related the things *inside* a single class or module are — you want **high cohesion**. **Coupling** is how tightly separate classes depend on each other's internals — you want **loose coupling**.

- **High cohesion (good):** everything inside `CartPricingService` exists to calculate cart totals, taxes, and discounts.
- **Low cohesion (bad):** a `Utils` or `UserManager` class that handles auth tokens, date formatting, email templates, and CSV exports.
- **Loose coupling (good):** `OrderService` depends on a small `PaymentGateway` interface, so swapping Stripe for Adyen touches zero lines in `OrderService`.
- **Tight coupling (bad):** `OrderService` directly instantiates `new StripeClient(...)`, reads private fields, and assumes Stripe's exact response shape.

```typescript
declare class StripeClient {
  constructor(apiKey: string);
  createPaymentIntent(opts: { amount: number }): Promise<void>;
}

// ❌ Tight coupling: OrderService is welded to concrete StripeClient
class TightOrderService {
  private stripe = new StripeClient("sk_live_...");
  pay(total: number) {
    return this.stripe.createPaymentIntent({ amount: total });
  }
}

// ✅ Loose coupling: depends only on a focused contract
interface PaymentProcessor {
  charge(amountCents: number): Promise<void>;
}
class OrderService {
  constructor(private readonly payments: PaymentProcessor) {}
  pay(total: number) {
    return this.payments.charge(total);
  }
}
```

- **Mental model:** almost every OOP best practice (encapsulation, SOLID, Dependency Injection, design patterns) boils down to the same two goals: **increase cohesion** and **reduce coupling**.

---

### 🟡 Q11. Why do engineers say "favor composition over inheritance"?

> **Status:** ⬜ Not Reviewed

**Answer:**
Inheritance locks classes into a rigid **"is-a"** hierarchy that ties subclasses to their parent's internals. **Composition** builds behavior by plugging together small, swappable **"has-a"** parts that you can even change at runtime.

```text
Inheritance (2^n explosion):          Composition (plug-in parts):
     [HttpClient]                           [UserService]
     /    |     \                            ├──▶ [Logger]
  Auth  Cached  Retry                        └──▶ [CacheStore]
     \    |     /
 AuthCachedRetryClient ... (2^n)
```

```typescript
// ❌ Inheritance leads to a class explosion:
// AuthHttpClient, CachedHttpClient, RetryHttpClient, AuthCachedRetryHttpClient...

// ✅ Composition: inject small, independent behaviors
interface User {
  id: string;
  name: string;
}
interface Logger {
  log(msg: string): void;
}
interface CacheStore {
  get<T>(key: string): T | undefined;
  set<T>(key: string, value: T): void;
}

class UserService {
  constructor(
    private readonly logger: Logger,
    private readonly cache: CacheStore,
  ) {}

  async getUser(id: string): Promise<User> {
    const cached = this.cache.get<User>(id);
    if (cached) return cached;

    this.logger.log(`Fetching user ${id}`);
    const user = await fetch(`/api/users/${id}`).then((r) => r.json());
    this.cache.set(id, user);
    return user;
  }
}
```

- **Why composition wins:** 3 independent features take 3 small classes instead of `2^3 = 8` subclasses, can be swapped at runtime or mocked in tests, and match modern frameworks (Angular DI / `hostDirectives`, React hooks).
- **Deep-inheritance pitfalls:** *Fragile Base Class* (parent changes break overriding subclasses), *Gorilla-Banana / LSP traps* (inheriting unwanted methods or throwing `"Unsupported"`), and the *Diamond Problem* (which JS/TS avoids by allowing only one `extends` + multiple `implements`).
- **When inheritance makes sense:** shallow (1–2 level), stable "is-a" hierarchies like custom `Error` subclasses (`HttpError extends Error`) or a small Template Method base class.
- **See also:** `JavaScript.md` for `[[Prototype]]` delegation and detached-method `this` binding.

---

### 🟡 Q12. What is the subclass initialization order trap in JavaScript/TypeScript?

> **Status:** ⬜ Not Reviewed

**Answer:**
When a subclass extends a parent class, **the parent constructor finishes *before* the subclass's field initializers run**. If the parent constructor calls an overridden method that reads a subclass field, that field is still `undefined`.

```typescript
class BaseComponent {
  name = "Base";

  constructor() {
    // ⚠️ Dangerous: calls an overridden method before subclass fields exist!
    this.render();
  }

  render(): void {
    console.log(`Rendering ${this.name}`);
  }
}

class ProfileComponent extends BaseComponent {
  // Runs AFTER super() returns!
  override name = "Profile";
  private items: string[] = ["bio", "avatar"];

  override render(): void {
    console.log(this.name);         // "Base" (not "Profile" yet!)
    console.log(this.items.length); // 💥 TypeError: Cannot read properties of undefined!
  }
}

new ProfileComponent();
```

#### Exact execution order during `new ProfileComponent()`
```text
1. Parent fields ─▶ 2. Parent ctor ─▶ 3. Subclass fields ─▶ 4. Sub ctor
                         │
                 ⚠ overridden method runs HERE
                   before subclass fields exist!
```
1. Parent class fields initialize (`this.name = "Base"`).
2. Parent constructor body runs (`this.render()` invokes `ProfileComponent.prototype.render`, while `this.items` is still `undefined`!).
3. Subclass class fields initialize (`this.name = "Profile"`, `this.items = [...]`).
4. Subclass constructor body runs.

- **How to avoid this trap:**
  - **Never call overridable methods inside a constructor.** Use a separate lifecycle method (`init()`, `ngOnInit()`) or a static factory method (`Component.create()`) that runs setup *after* construction completes.
  - **Bonus TS config gotcha:** `"useDefineForClassFields": true` (default for `target: ES2022+`) matches the JS spec where uninitialized subclass fields like `name: string;` overwrite parent-assigned values with `undefined` — use `declare name: string;` if you only want to narrow the type without re-initializing it.

---

### 🟡 Q13. How do structural typing and `instanceof` affect OOP in TypeScript?

> **Status:** ⬜ Not Reviewed

**Answer:**
TypeScript is **structurally typed** (if two classes have the same public shape, they're compatible), while `instanceof` checks the **runtime prototype chain**. That mismatch causes a few classic interview traps.

#### 1. Structural compatibility between unrelated classes
```typescript
class Dog {
  speak() { return "woof"; }
}
class Speaker {
  speak() { return "beep"; }
}

const pet: Dog = new Speaker(); // ✅ Compiles! Same public shape
pet instanceof Dog;             // ❌ false at runtime!
```

#### 2. Private/protected fields make a class *nominally* typed in TS!
```typescript
class UserId {
  private readonly _nominal = true;
  constructor(public readonly value: string) {}
}
class OrderId {
  private readonly _nominal = true;
  constructor(public readonly value: string) {}
}

// const id: UserId = new OrderId("123"); // ❌ Compile error: separate declarations of `_nominal`
```

#### 3. When `instanceof` fails at runtime
- **Across realms** (iframes, Web Workers, VM contexts): an `Array` or `Error` created inside an iframe has a different prototype, so `val instanceof Error` can return `false` (`Array.isArray()` and custom type guards are safer).
- **Duplicate bundled copies** of the same library class in a monorepo/micro-frontend.
- **Serialized JSON objects** (see Q27).

- **Rule of thumb:** use `instanceof` for classes you instantiate inside the same runtime realm (like custom `AppError` subclasses), and use **discriminated unions** or custom type predicates (`isUser(x): x is User`) for cross-boundary or serialized data.

---

### 🟡 Q14. How do SOLID principles connect to and reinforce OOP?

> **Status:** ⬜ Not Reviewed

**Answer:**
The four OOP pillars give you the building blocks, and **SOLID** tells you how to assemble them without creating rigid, tangled class hierarchies. Each principle directly guards one or more OOP pillars:

| SOLID Principle | OOP Pillar Reinforced | Core Rule |
| --- | --- | --- |
| **S**ingle Responsibility (SRP) | Encapsulation | One class = one actor / one cohesive reason to change |
| **O**pen/Closed (OCP) | Polymorphism | Add new behavior by adding classes/strategies, not editing `if/else` chains |
| **L**iskov Substitution (LSP) | Inheritance | A subclass must honor the parent's behavioral contract everywhere |
| **I**nterface Segregation (ISP) | Abstraction | Many small, role-specific interfaces beat one giant "fat" interface |
| **D**ependency Inversion (DIP) | Abstraction + Polymorphism | High-level business logic depends on interfaces, not low-level concrete implementations |

```typescript
// ❌ Violates SRP, OCP, and DIP all at once
class UserManager {
  createUser(email: string) {
    // saves to fetch('/api'), sends welcome email, logs analytics, formats CSV...
  }
}

// ✅ SOLID-compliant OOP
class User {
  private constructor(public readonly email: string) {}

  static create(email: string): User {
    if (!email.includes("@")) throw new Error("Invalid email");
    return new User(email.trim().toLowerCase());
  }
}

interface UserRepository {
  save(user: User): Promise<void>;
}
interface Mailer {
  sendWelcome(email: string): Promise<void>;
}

class UserRegistrationService {
  constructor(
    private readonly users: UserRepository, // DIP + ISP
    private readonly mailer: Mailer,        // DIP + ISP
  ) {}

  async register(email: string): Promise<User> {
    const user = User.create(email);
    await this.users.save(user);            // SRP: delegates persistence
    await this.mailer.sendWelcome(email);   // SRP: delegates notification
    return user;
  }
}
```

- **Key nuance (SRP vs ISP):** SRP is from the **class implementer's** view (don't mix unrelated responsibilities in one class); ISP is from the **consumer's** view (don't force callers or implementers to depend on interface methods they don't need).

---

### 🟡 Q15. Explain the Liskov Substitution Principle (LSP) with real-world violations.

> **Status:** ⬜ Not Reviewed

**Answer:**
**LSP** says that if code works with a base type `T`, you should be able to drop in **any subtype `S`** without breaking behavior or throwing unexpected errors. Matching the type signature isn't enough — **behavior** has to match too.

#### Real-world violation: `ReadOnlyDocument extends TextDocument`
```typescript
// ❌ Violates LSP: callers expecting a TextDocument assume save() works
class TextDocument {
  constructor(public content: string) {}
  save(): void {
    console.log("Saved:", this.content);
  }
}

class ReadOnlyDocument extends TextDocument {
  override save(): void {
    // 💥 Breaks any caller looping over TextDocument[] and calling doc.save()!
    throw new Error("Cannot save a read-only document");
  }
}
```

#### Fix: split the abstraction instead of forcing inheritance
```typescript
// ✅ Honors LSP: only writable documents expose save()
interface ReadableDocument {
  readonly content: string;
}

interface WritableDocument extends ReadableDocument {
  save(): void;
}

class ArchiveDocument implements ReadableDocument {
  constructor(public readonly content: string) {}
}

class EditableDocument implements WritableDocument {
  constructor(public content: string) {}
  save(): void {
    console.log("Saved:", this.content);
  }
}

function saveAll(docs: WritableDocument[]): void {
  docs.forEach((doc) => doc.save()); // Guaranteed safe!
}
```

- **Three classic LSP red flags in code reviews:**
  1. Overridden methods that throw `NotImplementedError` or are empty no-ops.
  2. Callers checking `if (doc instanceof ReadOnlyDocument) continue;` before calling a base method.
  3. Subclass **strengthening preconditions** (rejecting inputs the parent accepted) or **weakening postconditions** (returning `null` when the parent promised a value).

---

### 🟡 Q16. What are Dependency Injection (DI) and Inversion of Control (IoC)?

> **Status:** ⬜ Not Reviewed

**Answer:**
**Inversion of Control (IoC)** is the broader idea of letting a framework or caller control object creation and flow instead of the class doing it itself. **Dependency Injection (DI)** is the main way to do that in OOP: you **pass dependencies in** (usually through the constructor) instead of creating them inside the class with `new`.

```typescript
interface AnalyticsClient {
  track(event: string, props?: Record<string, unknown>): void;
}

class SegmentAnalytics implements AnalyticsClient {
  track(event: string, props?: Record<string, unknown>): void {
    console.log("[Segment]", event, props);
  }
}

class CheckoutService {
  // Constructor Injection: dependencies are explicit and swappable
  constructor(private readonly analytics: AnalyticsClient) {}

  completeOrder(orderId: string): void {
    // ...checkout logic
    this.analytics.track("order_completed", { orderId });
  }
}

// Production wiring (manual or via Angular DI container):
const prodCheckout = new CheckoutService(new SegmentAnalytics());

// Unit test wiring — zero network calls, zero module monkey-patching:
const tracked: string[] = [];
const testCheckout = new CheckoutService({
  track: (event) => tracked.push(event),
});
testCheckout.completeOrder("ord_1");
```

- **How Angular's DI applies this:** define an `InjectionToken<AnalyticsClient>` (or an `abstract class AnalyticsClient`), register `{ provide: AnalyticsClient, useClass: SegmentAnalytics }` in `app.config.ts`, and pull it in with `inject(AnalyticsClient)`. You get **Dependency Inversion (DIP)** with zero manual wiring.
- **Constructor vs Setter vs Method injection:** use **constructor injection** for required dependencies so the object is valid from line 1. Save method or optional parameters for things that are genuinely optional per call.

---

### 🟡 Q17. When should you use Factory, Abstract Factory, and Builder patterns?

> **Status:** ⬜ Not Reviewed

**Answer:**
All three are **Creational patterns** that separate *how* objects are built from *where* they're used. Each solves a different setup problem:

| Pattern | Problem it solves | Frontend example |
| --- | --- | --- |
| **Factory (Simple / Method)** | Caller shouldn't know which concrete class to instantiate | Creating `ToastNotification` vs `BannerNotification` from a type config |
| **Abstract Factory** | Creating **families** of related objects that must match each other | Theme / design-system kit producing matching `Button` + `Modal` + `Input` |
| **Builder** | Constructing a complex object with many optional settings step-by-step | `HttpRequestBuilder` or `QueryBuilder` (avoids 8-argument constructors) |

```typescript
// 1. Simple Factory: centralizes conditional instantiation
// (GoF Factory Method is the subclass-based variant where subclasses override a factory method)
interface StorageAdapter {
  get(key: string): string | null;
  set(key: string, val: string): void;
}
function createStorage(kind: "local" | "memory"): StorageAdapter {
  if (kind === "local" && typeof localStorage !== "undefined") {
    // Browser `Storage` uses getItem/setItem, so adapt it to our interface
    return {
      get: (k) => localStorage.getItem(k),
      set: (k, v) => localStorage.setItem(k, v),
    };
  }
  const map = new Map<string, string>();
  return {
    get: (k) => map.get(k) ?? null,
    set: (k, v) => {
      map.set(k, v);
    },
  };
}

// 2. Abstract Factory: one factory produces a whole matching family
interface ButtonWidget {
  render(label: string): string;
}
interface ModalWidget {
  render(title: string): string;
}
interface ThemeFactory {
  createButton(): ButtonWidget;
  createModal(): ModalWidget;
}

class DarkThemeFactory implements ThemeFactory {
  createButton(): ButtonWidget {
    return { render: (label) => `<button class="btn-dark">${label}</button>` };
  }
  createModal(): ModalWidget {
    return { render: (title) => `<dialog class="modal-dark">${title}</dialog>` };
  }
}

class LightThemeFactory implements ThemeFactory {
  createButton(): ButtonWidget { return { render: (l) => `<button class="btn-light">${l}</button>` }; }
  createModal(): ModalWidget { return { render: (t) => `<dialog class="modal-light">${t}</dialog>` }; }
}

// The caller can never mix a dark button with a light modal
function renderConfirmDialog(theme: ThemeFactory): string {
  return theme.createModal().render("Delete?") + theme.createButton().render("OK");
}

// 3. Builder: readable step-by-step construction with validation in build()
class RequestBuilder {
  private headers: Record<string, string> = {};
  private timeoutMs = 5000;
  private method: "GET" | "POST" = "GET";

  constructor(private readonly url: string) {}

  withMethod(method: "GET" | "POST"): this {
    this.method = method;
    return this;
  }

  withHeader(key: string, value: string): this {
    this.headers[key] = value;
    return this;
  }

  withTimeout(ms: number): this {
    this.timeoutMs = ms;
    return this;
  }

  build() {
    if (!this.url.trim()) throw new Error("Request URL is required");
    if (this.timeoutMs <= 0) throw new RangeError("timeoutMs must be positive");
    return { url: this.url, method: this.method, headers: { ...this.headers }, timeoutMs: this.timeoutMs };
  }
}

const req = new RequestBuilder("/api/orders")
  .withMethod("POST")
  .withHeader("X-Trace-Id", "abc")
  .withTimeout(3000)
  .build();
```

- **Pragmatic TS tip:** in JavaScript/TypeScript, an options object (`createRequest({ url, timeoutMs = 5000 })`) often replaces a simple Builder. Use a real `Builder` class when construction is multi-step, conditional, or benefits from a fluent chainable API.

---

### 🟡 Q18. How do Adapter, Decorator, Facade, and Proxy patterns differ?

> **Status:** ⬜ Not Reviewed

**Answer:**
All four are **Structural patterns** that wrap another object, so telling them apart comes down to **intent and interface**:

| Pattern | Same interface? | Core intent | Frontend example |
| --- | --- | --- | --- |
| **Adapter** | ❌ Changes interface | Make an incompatible API match what your code expects | Wrapping a legacy XML/third-party SDK into your `PaymentGateway` interface |
| **Decorator** | ✅ Same interface | Layer extra **behavior** dynamically around an object | Adding logging, caching, or retry behavior around an `HttpClient` |
| **Facade** | ❌ Simpler interface | Hide a **complex subsystem** behind one clean entry point | Angular `UserFacade` hiding NgRx store + HTTP + router coordination |
| **Proxy** | ✅ Same interface | Control **access** (lazy-loading, auth, caching, reactivity) | `LazyImageProxy`, Vue 3 reactive `Proxy`, rate-limited API proxy |

```text
Adapter:    Client ─(A)─▶ [Adapter]   ─(B)─▶ LegacySdk   (translates)
Decorator:  Client ─(A)─▶ [Decorator] ─(A)─▶ Service     (enhances)
Proxy:      Client ─(A)─▶ [Proxy]     ─(A)─▶ Service     (gatekeeps)
Facade:     Client ─(S)─▶ [Facade]    ────▶ A + B + C    (simplifies)
```

```typescript
interface User {
  id: string;
  name: string;
}

interface DataFetcher {
  fetchUser(id: string): Promise<User>;
}

// Decorator: SAME interface, adds caching behavior transparently
class CachedFetcher implements DataFetcher {
  private cache = new Map<string, Promise<User>>();

  constructor(private readonly inner: DataFetcher) {}

  fetchUser(id: string): Promise<User> {
    const existing = this.cache.get(id);
    if (existing) return existing;

    const pending = this.inner.fetchUser(id).catch((err) => {
      this.cache.delete(id); // evict rejected promises so transient/auth errors aren't cached forever
      throw err;
    });
    this.cache.set(id, pending);
    return pending;
  }
}

// Adapter: DIFFERENT interface -> adapts legacy callback SDK to Promise interface
class LegacySdkAdapter implements DataFetcher {
  constructor(private readonly legacySdk: { getUserById(id: string, cb: (u: User) => void): void }) {}

  fetchUser(id: string): Promise<User> {
    return new Promise((resolve) => this.legacySdk.getUserById(id, resolve));
  }
}

// Proxy: SAME interface, controls ACCESS (here: blocks calls until the user is signed in)
class AuthGuardFetcher implements DataFetcher {
  constructor(
    private readonly inner: DataFetcher,
    private readonly isSignedIn: () => boolean,
  ) {}

  fetchUser(id: string): Promise<User> {
    if (!this.isSignedIn()) {
      return Promise.reject(new Error("Not signed in"));
    }
    return this.inner.fetchUser(id);
  }
}

// Facade: SIMPLER interface over several collaborators
class ProfilePageFacade {
  constructor(
    private readonly users: DataFetcher,
    private readonly analytics: { track(event: string): void },
    private readonly toasts: { error(msg: string): void },
  ) {}

  async open(userId: string): Promise<User | null> {
    try {
      const user = await this.users.fetchUser(userId);
      this.analytics.track("profile_opened");
      return user;
    } catch {
      this.toasts.error("Could not load profile");
      return null;
    }
  }
}

// Layers compose freely because Decorator and Proxy keep the same interface:
// new CachedFetcher(new AuthGuardFetcher(new LegacySdkAdapter(sdk), () => auth.ok))
```

- **Quick memory hook:** **Adapter** translates, **Decorator** enhances, **Facade** simplifies, **Proxy** gatekeeps.

---

### 🟡 Q19. How do Strategy and State patterns differ?

> **Status:** ⬜ Not Reviewed

**Answer:**
In code, **Strategy** and **State** look almost identical — both delegate work to a swapped-in object behind an interface. The difference is **intent and who controls transitions**:

- **Strategy:** the **caller chooses** an interchangeable algorithm up front (sorting strategy, pricing strategy, auth provider). Strategies don't know about each other and don't swap themselves.
- **State:** an object's behavior changes automatically based on its **internal lifecycle state**, and the states (or context) manage **valid transitions** (`Draft → Submitted → Shipped`).

```typescript
// STATE PATTERN: each state enforces what transitions are legal
interface OrderState {
  readonly name: string;
  pay(order: OrderContext): void;
  ship(order: OrderContext): void;
}

class OrderContext {
  constructor(private state: OrderState = new DraftState()) {}
  setState(next: OrderState): void {
    this.state = next;
  }
  get status(): string {
    return this.state.name;
  }
  pay(): void {
    this.state.pay(this);
  }
  ship(): void {
    this.state.ship(this);
  }
}

class DraftState implements OrderState {
  readonly name = "draft";
  pay(order: OrderContext): void {
    order.setState(new PaidState());
  }
  ship(): void {
    throw new Error("Cannot ship an unpaid order");
  }
}

class PaidState implements OrderState {
  readonly name = "paid";
  pay(): void {
    throw new Error("Order is already paid");
  }
  ship(order: OrderContext): void {
    order.setState(new ShippedState());
  }
}

class ShippedState implements OrderState {
  readonly name = "shipped";
  pay(): void { throw new Error("Already paid"); }
  ship(): void { throw new Error("Already shipped"); }
}
```

- **Modern TypeScript note:** for data-driven UI flows (like a checkout form), a **discriminated union + reducer** is usually cleaner than separate classes. The OOP State pattern shines when each state has a lot of its own behavior.

---

### 🟡 Q20. How do you implement the Observer pattern, and how does it compare to Pub/Sub and RxJS?

> **Status:** ⬜ Not Reviewed

**Answer:**
In the **Observer pattern**, a subject keeps a list of subscribers and notifies all of them whenever something changes. It's the core idea behind DOM events, RxJS `Subject`, and reactive signals.

```typescript
interface Observer<T> {
  update(event: T): void;
}

class ObservableSubject<T> {
  private observers = new Set<Observer<T>>();

  subscribe(observer: Observer<T>): () => void {
    this.observers.add(observer);
    // Return a cleanup function to prevent memory leaks!
    return () => this.observers.delete(observer);
  }

  notify(event: T): void {
    // Snapshot or iterate safely in case an observer unsubscribes during notify
    for (const observer of [...this.observers]) {
      observer.update(event);
    }
  }
}

// Usage
const bus = new ObservableSubject<{ userId: string }>();
const unsubscribe = bus.subscribe({
  update: ({ userId }) => console.log("User logged in:", userId),
});

bus.notify({ userId: "u_42" });
unsubscribe(); // Crucial on component destroy (e.g., ngOnDestroy / DestroyRef)
```

#### In Angular: the same pattern with RxJS `Subject`
In real Angular apps you rarely hand-roll the observer list. A `Subject` *is* the subject, and each `subscribe()` call registers an observer.

```typescript
import { Injectable, Component, inject, signal } from "@angular/core";
import { takeUntilDestroyed } from "@angular/core/rxjs-interop";
import { Subject } from "rxjs";

export type UserEvent = { type: "login"; userId: string } | { type: "logout" };

@Injectable({ providedIn: "root" })
export class UserEventBus {
  readonly #events = new Subject<UserEvent>();
  readonly events$ = this.#events.asObservable(); // read-only stream for consumers
  emit(event: UserEvent): void { this.#events.next(event); }
}

@Component({ selector: "app-header", template: `{{ status() }}` })
export class HeaderComponent {
  readonly status = signal("Signed out");

  constructor() {
    inject(UserEventBus)
      .events$.pipe(takeUntilDestroyed())
      .subscribe((e) => this.status.set(e.type === "login" ? `Hi ${e.userId}` : "Signed out"));
  }
}
```

- **Why `asObservable()`:** components can listen, but they can't call `next()`. Only the service decides when events happen.
- **`takeUntilDestroyed()`** must be called in an injection context (constructor or field initializer). Outside one, pass a `DestroyRef`: `takeUntilDestroyed(this.destroyRef)`.

#### Observer vs Pub/Sub vs RxJS
```text
Observer:  [Subject] ───────────────▶ [Observer A], [Observer B]
Pub/Sub:   [Publisher] ─▶ [Broker] ──▶ [Subscriber A], [Subscriber B]
```
| Pattern | Coupling | Communication |
| --- | --- | --- |
| **Observer** | Subject directly holds references to its observers | Direct, usually synchronous (`subject.notify()`) |
| **Pub/Sub** | Publishers and subscribers never see each other — they talk through a central **Message Broker / Event Bus** by topic | Decoupled by channel/topic, often async |
| **RxJS (`Subject` / `Observable`)** | Observer + Iterator + functional operators (`map`, `switchMap`, `takeUntilDestroyed`) | Supports completion, error channels, and composable async streams |

- **Production trap:** forgotten subscriptions are the #1 cause of memory leaks in SPA frontends. Always return an unsubscribe handle or tie subscriptions to a component lifecycle (`DestroyRef` / `AbortSignal`).

---

### 🔴 Q21. Why is Singleton often considered an anti-pattern, and what replaces it?

> **Status:** ⬜ Not Reviewed

**Answer:**
The classic GoF **Singleton** (`MyService.getInstance()`) solves a simple problem ("only one instance") by adding **global mutable state** and **hidden dependencies**. That hurts testing, modularity, and even **SSR security**.

```typescript
// ❌ Classic Singleton anti-pattern
class CartStore {
  private static instance: CartStore;
  items: string[] = [];
  private constructor() {}

  static getInstance(): CartStore {
    return (CartStore.instance ??= new CartStore());
  }
}

class CheckoutController {
  // Hidden dependency! Caller can't tell CheckoutController touches CartStore,
  // and tests bleed state into each other unless manually reset.
  checkout() {
    const items = CartStore.getInstance().items;
    /* ... */
  }
}
```

#### Why classic Singletons hurt modern frontend apps
1. **Test pollution:** one unit test mutates global state and causes unrelated tests to flake when run in parallel.
2. **Hidden dependencies:** constructors lie about what a class actually needs.
3. **SSR cross-user data leaks (critical!):** in Angular SSR / Next.js Node servers, a module-level singleton is shared across **every concurrent HTTP request** — storing user session or cart state in a global singleton can leak User A's data to User B!
4. **Hard to evolve:** the day "there will only ever be one" becomes "we need two tabs/tenants," refactoring is painful.

#### The modern replacement: DI-managed scoping
Keep the class normal (no `getInstance()`), inject it through constructors, and let your **DI container or app root** decide its lifetime:
- **Angular:** `@Injectable({ providedIn: 'root' })` creates one instance **per injector/SSR request**, stays tree-shakable, and can be swapped with a mock in `TestBed`.
- **Framework-agnostic:** instantiate once in your composition root (`main.ts`) or per-request factory and pass it down via constructor injection or Context.

---

### 🔴 Q22. How do Command and Memento patterns power undo/redo in frontend apps?

> **Status:** ⬜ Not Reviewed

**Answer:**
Apps like design tools, text editors, and Kanban boards usually build undo/redo with **Command** (wrapping each user action in an object with `execute()` and `undo()`), **Memento** (saving opaque state snapshots so an object can restore itself without exposing private fields), or both.

```typescript
interface Command {
  execute(): void;
  undo(): void;
}

class MoveShapeCommand implements Command {
  constructor(
    private readonly shape: { x: number; y: number },
    private readonly dx: number,
    private readonly dy: number,
  ) {}

  execute(): void {
    this.shape.x += this.dx;
    this.shape.y += this.dy;
  }

  undo(): void {
    this.shape.x -= this.dx;
    this.shape.y -= this.dy;
  }
}

class HistoryStack {
  private undoStack: Command[] = [];
  private redoStack: Command[] = [];

  run(cmd: Command): void {
    cmd.execute();
    this.undoStack.push(cmd);
    this.redoStack = []; // new action clears redo branch
  }
  undo(): void {
    const cmd = this.undoStack.pop();
    if (cmd) { cmd.undo(); this.redoStack.push(cmd); }
  }
  redo(): void {
    const cmd = this.redoStack.pop();
    if (cmd) { cmd.execute(); this.undoStack.push(cmd); }
  }
}
```

#### Memento: snapshot private state without exposing it
```typescript
// Module-private WeakMap keeps snapshot state opaque to outside callers
const mementoState = new WeakMap<EditorMemento, { readonly text: string; readonly cursor: number }>();

export class EditorMemento {
  readonly #brand = Symbol("EditorMemento");
}

export class TextEditor {
  #text = "";
  #cursor = 0;

  type(chars: string): void {
    this.#text = this.#text.slice(0, this.#cursor) + chars + this.#text.slice(this.#cursor);
    this.#cursor += chars.length;
  }

  save(): EditorMemento {
    const m = new EditorMemento();
    mementoState.set(m, { text: this.#text, cursor: this.#cursor });
    return m;
  }

  restore(m: EditorMemento): void {
    const state = mementoState.get(m);
    if (!state) throw new Error("Unknown memento");
    this.#text = state.text;
    this.#cursor = state.cursor;
  }

  get text(): string { return this.#text; }
}

const editor = new TextEditor();
const history: EditorMemento[] = [];

history.push(editor.save());
editor.type("Hello");
history.push(editor.save());
editor.type(" world");

editor.restore(history.pop()!); // back to "Hello"
```

- **Command vs Memento trade-off:**
  - **Command (deltas):** uses very little memory (stores only `dx, dy` instead of the whole canvas) and works well for macros or WebSocket sync, but every command needs an exact `undo()` inverse.
  - **Memento (snapshots):** makes it easy to undo complex or one-way changes (like applying a blur filter), but full snapshots eat up memory unless you cap history or use structural sharing (like Immer patches). Many real editors combine both.

---

### 🔴 Q23. How do you spot and fix classic OOP anti-patterns in code reviews?

> **Status:** ⬜ Not Reviewed

**Answer:**
Spot these classic OOP **code smells** early in code reviews before they turn into painful rewrites:

| Anti-pattern / Smell | What it looks like | How to refactor it |
| --- | --- | --- |
| **God Object** | A 2,000-line `AppManager` or `DashboardComponent` doing auth, caching, formatting, and API calls | Split by responsibility (SRP) into cohesive services/facades |
| **Anemic Domain Model** | Classes with only dumb getters/setters while all business rules scatter across 10 external `*Helper` files | Move invariants and behavior onto the domain class ("Tell, Don't Ask") |
| **Primitive Obsession** | Passing `string` for `userId`, `email`, `currency`, and `number` for cents/dollars interchangeably | Introduce Value Objects (`Money`, `Email`) or TS branded types |
| **Refused Bequest** | Subclass overrides parent methods to throw `"Unsupported"` or do nothing | Break inheritance (LSP); extract smaller interfaces + compose |
| **Speculative Generality** | `AbstractPaymentFactoryProviderImpl` when there's only one payment provider and zero plans for a second | YAGNI — start with a simple concrete class or interface; extract patterns when the 2nd/3rd real variation arrives |
| **Feature Envy** | Method on Class A constantly reads 5 getters from Class B to compute a result | Move the method onto Class B where the data lives |

- **Interview takeaway:** knowing **when not to add an abstraction** (avoiding Speculative Generality) matters just as much as knowing every GoF pattern.

---

### 🔴 Q24. How do you reconcile stateful OOP domain models with immutable UI state?

> **Status:** ⬜ Not Reviewed

**Answer:**
Classic OOP mutates internal state in place (`cart.addItem(sku)`), while reactive UIs (React, Redux, Angular `OnPush` / Signals) rely on **new immutable references** to spot changes. Mutating a class instance directly inside UI state leads to stale renders, broken memoization, and DevTools state that won't serialize.

#### The hybrid architecture that works in production
```text
[ Stateful OOP Store ] ──(immutable snapshot)──▶ [ Reactive UI ]
   (mutates #items,        Object.freeze /          (OnPush / React /
    guards invariants)     Signals / Selector        memoization safe)
```
1. **Keep the UI store / Signals immutable and serializable:** store plain data snapshots (DTOs or value records) in React state, Redux, or NgRx so change detection, time-travel debugging, and SSR hydration just work.
2. **Use OOP at the Domain & Service boundaries:**
   - **Immutable Value Objects / Rich Domain Models** whose methods return new instances (`cart.withItem(item)`), OR
   - **Stateful OOP Service / Store Facade** that encapsulates mutations internally and emits **fresh immutable snapshots** to the UI via Signals or `BehaviorSubject`.

```typescript
// Stateful OOP facade internally -> immutable snapshot outwardly for UI
interface CartSnapshot {
  readonly items: readonly { sku: string; qty: number }[];
  readonly totalQty: number;
}

class CartStore {
  #items = new Map<string, number>();
  #listeners = new Set<(snap: CartSnapshot) => void>();

  addItem(sku: string, qty = 1): void {
    if (qty <= 0) throw new Error("Quantity must be positive");
    this.#items.set(sku, (this.#items.get(sku) ?? 0) + qty);
    this.#emit();
  }

  getSnapshot(): CartSnapshot {
    const items = [...this.#items.entries()].map(([sku, qty]) => Object.freeze({ sku, qty }));
    const totalQty = items.reduce((sum, i) => sum + i.qty, 0);
    // Object.freeze is shallow, so freeze the array and each item too
    return Object.freeze({ items: Object.freeze(items), totalQty });
  }

  subscribe(listener: (snap: CartSnapshot) => void): () => void {
    this.#listeners.add(listener);
    return () => this.#listeners.delete(listener);
  }

  #emit(): void {
    const snap = this.getSnapshot();
    this.#listeners.forEach((fn) => fn(snap));
  }
}
```

- **Why this answer matters:** it explains *why* naive OOP clashes with `OnPush` and React reconciliation, and how to keep both benefits: invariants guarded inside the class, and predictable immutable data for rendering.

---

### 🔴 Q25. How do OOP and Functional Programming (FP) compare, and how do you combine them?

> **Status:** ⬜ Not Reviewed

**Answer:**
**OOP** organizes code around **nouns** (objects that bundle state and behavior) and makes it easy to add new **types**. **FP** organizes code around **verbs** (pure functions transforming immutable data) and makes it easy to add new **operations**.

| Dimension | Object-Oriented Programming (OOP) | Functional Programming (FP) |
| --- | --- | --- |
| Primary unit | Objects & classes (state + methods) | Pure functions & immutable data structures |
| State handling | Encapsulated state (often mutated via methods) | Immutable transformations (`map`, `filter`, `reduce`) |
| Polymorphism style | Interfaces / subclasses (dynamic dispatch) | Discriminated unions + pattern matching / higher-order functions |
| Best at adding… | New **data types** (implementing an existing interface) | New **operations** (writing a new function over a closed union) |
| Frontend sweet spot | DI services, SDK/API clients, WebSocket/cache managers, rich domain models | UI rendering (components), state reducers, selectors, data pipelines, utilities |

```typescript
// Pragmatic hybrid in an Angular service:
import { Injectable, inject } from "@angular/core";
import { HttpClient } from "@angular/common/http";
import { firstValueFrom } from "rxjs";

interface ProductSummary {
  id: string;
  label: string;
}

// FP: pure function that validates untrusted JSON (no unchecked `get<T>` cast; see Q27)
function toActiveProductSummaries(raw: unknown): ProductSummary[] {
  if (!Array.isArray(raw)) throw new Error("Expected a product array");
  return raw
    .filter(
      (p): p is { id: string; name: string; priceCents: number; inStock: boolean } =>
        typeof p?.id === "string" &&
        typeof p?.name === "string" &&
        typeof p?.priceCents === "number" &&
        p?.inStock === true &&
        p.priceCents > 0,
    )
    .map((p) => ({ id: p.id, label: `${p.name} ($${(p.priceCents / 100).toFixed(2)})` }))
    .sort((a, b) => a.label.localeCompare(b.label)); // safe: .map() already returned a new array
}

// OOP: stateful service boundary (DI, lifecycle, resource management)
@Injectable({ providedIn: "root" })
export class SearchService {
  private readonly http = inject(HttpClient);

  async searchActiveProducts(query: string): Promise<ProductSummary[]> {
    // HttpClient returns an Observable; firstValueFrom turns it into a Promise
    const raw = await firstValueFrom(
      this.http.get<unknown>("/products", { params: { q: query } }),
    );
    return toActiveProductSummaries(raw);
  }
}
```

- **Why split it this way:** `toActiveProductSummaries` is a pure function, so you can unit-test it with plain arrays and no `TestBed`. The class only handles what classes are good at: dependency injection and talking to the outside world.

- **Rule of thumb:** OOP and FP aren't rivals in TypeScript. Use **OOP in the large** (service boundaries, DI, plugins, lifecycles) and **FP in the small** (pure calculations, immutable state updates, UI transforms).

---

### 🔴 Q26. When are classes a bad choice in modern frontend applications?

> **Status:** ⬜ Not Reviewed

**Answer:**
Classes work well for stateful services, custom errors, and domain entities, but forcing them everywhere in frontend JS/TS causes real bundle-size and ergonomics headaches:

1. **Worse tree-shaking:** bundlers (esbuild, Rollup, webpack) drop unused *exports*, but usually can't strip unused *methods* from a class that's imported. A "utility class" with 30 static methods ships almost all of them even if you only call one, while standalone exported functions tree-shake cleanly.
2. **Serialization friction:** `JSON.stringify`, `structuredClone`, `postMessage` (Web Workers), SSR hydration, and Redux DevTools strip prototypes and `#private` fields, turning class instances back into plain objects (see Q27).
3. **React & Signals ergonomics:** mutating a class instance in place keeps the same reference, so change detection that compares references misses it (see Q24 for the fix).
4. **Unnecessary boilerplate for pure data/logic:** wrapping stateless helpers (`DateUtils`, `MathHelper`) in a class adds noise with zero encapsulation benefit.
5. **TS erasable-syntax friction:** parameter properties (`constructor(private x: number)`) don't work with `--erasableSyntaxOnly` (see the note in Q2).

- **Rule of thumb:**
  - Use **plain objects + interfaces + pure functions** for DTOs, UI props, config, and utilities.
  - Use **classes** when you actually need **encapsulated internal state**, **lifecycle management** (connections, caches, subscriptions), **Angular DI services**, or **custom `Error` hierarchies**.

---

### 🔴 Q27. Why does `res.json() as User` break class methods, and how do you hydrate DTOs safely?

> **Status:** ⬜ Not Reviewed

**Answer:**
A TypeScript type assertion (`as User`) is **completely erased at runtime** — `await res.json()` always returns a plain JavaScript object (`Object.prototype`), **never** a `User` instance. Calling any class method on it crashes at runtime with `TypeError: user.getFullName is not a function`!

```typescript
class User {
  constructor(
    public readonly id: string,
    public readonly firstName: string,
    public readonly lastName: string,
    public readonly createdAt: Date,
  ) {}

  getFullName(): string {
    return `${this.firstName} ${this.lastName}`;
  }

  // ✅ Explicit hydration boundary: validates & converts raw JSON DTO -> real User instance
  static fromDTO(raw: unknown): User {
    if (!raw || typeof raw !== "object") {
      throw new Error("Invalid User DTO");
    }
    const dto = raw as Record<string, unknown>;
    if (
      typeof dto.id !== "string" ||
      typeof dto.first_name !== "string" ||
      typeof dto.last_name !== "string" ||
      typeof dto.created_at !== "string"
    ) {
      throw new Error("Malformed User DTO fields");
    }
    return new User(dto.id, dto.first_name, dto.last_name, new Date(dto.created_at));
  }

  toDTO() {
    return {
      id: this.id,
      first_name: this.firstName,
      last_name: this.lastName,
      created_at: this.createdAt.toISOString(),
    };
  }
}

// ❌ Bug: compiles cleanly, crashes at runtime!
// const broken = (await res.json()) as User;
// broken.getFullName(); // 💥 TypeError: broken.getFullName is not a function
// broken.createdAt.getFullYear(); // 💥 createdAt is a string, not a Date!

// ✅ Safe: real instance with prototype methods AND real Date object
const res = await fetch("/api/users/42");
const user = User.fromDTO(await res.json());
user.getFullName(); // Works!
```

- **Why this question catches so many candidates:** `HttpClient.get<User>('/api/user')` in Angular has the exact same trap — the generic `<User>` is only a compile-time hint, not a constructor call! Always map API DTOs explicitly (with `fromDTO()` or a schema library like Zod) if you rely on class methods or `Date` instances.

---

### 🔴 Q28. How do you approach an Object-Oriented Design (OOD / LLD) interview question?

> **Status:** ⬜ Not Reviewed

**Answer:**
Interviews often include open-ended Low-Level Design prompts like *"Design a notification system"*, *"Design a plugin-based form validator"*, or *"Design a rate-limited cache"*. Jumping straight into writing classes is the #1 mistake — use a 5-step approach instead:

1. **Clarify scope & constraints (2–3 min):** What are the core use cases? Sync or async? Browser-only or SSR? Where does it need to be extensible?
2. **Identify core entities & invariants:** Name the main nouns, their state, and the rules that must never break.
3. **Define clean interfaces & boundaries first:** Apply **ISP** and **DIP** — draw contracts between components before writing implementations.
4. **Pick relationships & patterns on purpose:** Default to **composition**. Only reach for a pattern (Strategy, Observer, Decorator, State) when it directly solves a requirement, and explain *why*.
5. **Walk through edge cases & extensibility:** Error handling, retries, memory cleanup/unsubscribe, testability, and how adding a new requirement stays Open/Closed.

#### Mini walkthrough: Extensible Frontend Notification System
```typescript
// Step 3: Focused contracts (ISP + DIP)
interface NotificationPayload {
  readonly id: string;
  readonly message: string;
  readonly severity: "info" | "warning" | "error";
}

interface DeliveryChannel {
  readonly name: string;
  supports(payload: NotificationPayload): boolean;
  deliver(payload: NotificationPayload): Promise<void>;
}

// Step 4: Concrete strategies (OCP: add Slack/Push without editing dispatcher)
class ToastChannel implements DeliveryChannel {
  readonly name = "toast";
  supports(): boolean { return true; }
  async deliver(payload: NotificationPayload): Promise<void> {
    console.log(`[Toast:${payload.severity}] ${payload.message}`);
  }
}

class ErrorTelemetryChannel implements DeliveryChannel {
  readonly name = "telemetry";
  supports(payload: NotificationPayload): boolean {
    return payload.severity === "error";
  }
  async deliver(payload: NotificationPayload): Promise<void> {
    console.log(`[Sentry] ${payload.id}: ${payload.message}`);
  }
}

// Dispatcher: composes channels and isolates failures
class NotificationDispatcher {
  constructor(private readonly channels: readonly DeliveryChannel[]) {}

  async dispatch(payload: NotificationPayload): Promise<PromiseSettledResult<void>[]> {
    const targets = this.channels.filter((ch) => ch.supports(payload));
    // Step 5: Edge case — one failing channel must NOT block the others!
    return Promise.allSettled(targets.map((ch) => ch.deliver(payload)));
  }
}
```

- **Trade-offs to say out loud:** `Promise.allSettled` stops one failing channel from blocking the others. A `RateLimitedChannel` decorator can wrap any channel without touching `NotificationDispatcher`. Because every channel is injected, each piece can be unit-tested on its own.
