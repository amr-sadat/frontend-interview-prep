# 🚀 Object-Oriented Programming (OOP) Interview Preparation Guide
> 🟢 Easy | 🟡 Medium | 🔴 Advanced

Concept, design, and practical OOP questions for frontend engineers — from the four pillars, access modifiers, and prototypes to SOLID, classic design patterns, TypeScript class pitfalls, and combining OOP with modern reactive frontend architecture.

---

## Table of Contents

### 🟢 Easy (12)

- [🟢 Q1 - What is Object-Oriented Programming (OOP), and what are its four pillars?](#-q1-what-is-object-oriented-programming-oop-and-what-are-its-four-pillars)
- [🟢 Q2 - What is the difference between a class, an object, and a constructor?](#-q2-what-is-the-difference-between-a-class-an-object-and-a-constructor)
- [🟢 Q3 - What is encapsulation, and how do getters and setters protect state?](#-q3-what-is-encapsulation-and-how-do-getters-and-setters-protect-state)
- [🟢 Q4 - How do `public`, `private`, `protected`, `readonly`, and `#private` differ?](#-q4-how-do-public-private-protected-readonly-and-private-differ)
- [🟢 Q5 - What is abstraction, and how does it differ from encapsulation?](#-q5-what-is-abstraction-and-how-does-it-differ-from-encapsulation)
- [🟢 Q6 - What is the difference between an `interface` and an `abstract class`?](#-q6-what-is-the-difference-between-an-interface-and-an-abstract-class)
- [🟢 Q7 - What is inheritance (`extends`, `super`), and how does method overriding work?](#-q7-what-is-inheritance-extends-super-and-how-does-method-overriding-work)
- [🟢 Q8 - What is polymorphism, and what types exist in TypeScript?](#-q8-what-is-polymorphism-and-what-types-exist-in-typescript)
- [🟢 Q9 - What is the difference between `static` and instance members?](#-q9-what-is-the-difference-between-static-and-instance-members)
- [🟢 Q10 - What is the difference between method overloading and method overriding?](#-q10-what-is-the-difference-between-method-overloading-and-method-overriding)
- [🟢 Q11 - What are Association, Aggregation, and Composition?](#-q11-what-are-association-aggregation-and-composition)
- [🟢 Q12 - What is the difference between coupling and cohesion?](#-q12-what-is-the-difference-between-coupling-and-cohesion)

### 🟡 Medium (15)

- [🟡 Q13 - Why do engineers say "favor composition over inheritance"?](#-q13-why-do-engineers-say-favor-composition-over-inheritance)
- [🟡 Q14 - What are the pitfalls of deep inheritance and the Diamond Problem?](#-q14-what-are-the-pitfalls-of-deep-inheritance-and-the-diamond-problem)
- [🟡 Q15 - How does prototype-based OOP in JavaScript differ from class-based OOP?](#-q15-how-does-prototype-based-oop-in-javascript-differ-from-class-based-oop)
- [🟡 Q16 - Why do class methods lose `this` in callbacks, and how do you fix it?](#-q16-why-do-class-methods-lose-this-in-callbacks-and-how-do-you-fix-it)
- [🟡 Q17 - What is the subclass initialization order trap in JavaScript/TypeScript?](#-q17-what-is-the-subclass-initialization-order-trap-in-javascripttypescript)
- [🟡 Q18 - How do structural typing and `instanceof` affect OOP in TypeScript?](#-q18-how-do-structural-typing-and-instanceof-affect-oop-in-typescript)
- [🟡 Q19 - How do SOLID principles connect to and reinforce OOP?](#-q19-how-do-solid-principles-connect-to-and-reinforce-oop)
- [🟡 Q20 - Explain the Liskov Substitution Principle (LSP) with real-world violations.](#-q20-explain-the-liskov-substitution-principle-lsp-with-real-world-violations)
- [🟡 Q21 - What are Dependency Injection (DI) and Inversion of Control (IoC)?](#-q21-what-are-dependency-injection-di-and-inversion-of-control-ioc)
- [🟡 Q22 - What are the Law of Demeter and "Tell, Don't Ask"?](#-q22-what-are-the-law-of-demeter-and-tell-dont-ask)
- [🟡 Q23 - What are Value Objects vs Entities, and how do you build immutable classes?](#-q23-what-are-value-objects-vs-entities-and-how-do-you-build-immutable-classes)
- [🟡 Q24 - When should you use Factory, Abstract Factory, and Builder patterns?](#-q24-when-should-you-use-factory-abstract-factory-and-builder-patterns)
- [🟡 Q25 - How do Adapter, Decorator, Facade, and Proxy patterns differ?](#-q25-how-do-adapter-decorator-facade-and-proxy-patterns-differ)
- [🟡 Q26 - How do Strategy and State patterns differ?](#-q26-how-do-strategy-and-state-patterns-differ)
- [🟡 Q27 - How do you implement the Observer pattern, and how does it compare to Pub/Sub and RxJS?](#-q27-how-do-you-implement-the-observer-pattern-and-how-does-it-compare-to-pubsub-and-rxjs)

### 🔴 Advanced (11)

- [🔴 Q28 - What are TypeScript mixins, and when should you avoid them?](#-q28-what-are-typescript-mixins-and-when-should-you-avoid-them)
- [🔴 Q29 - Why is Singleton often considered an anti-pattern, and what replaces it?](#-q29-why-is-singleton-often-considered-an-anti-pattern-and-what-replaces-it)
- [🔴 Q30 - How do the Repository and Service Layer patterns structure frontend data access?](#-q30-how-do-the-repository-and-service-layer-patterns-structure-frontend-data-access)
- [🔴 Q31 - How does Template Method compare to Strategy, and when is an abstract base class justified?](#-q31-how-does-template-method-compare-to-strategy-and-when-is-an-abstract-base-class-justified)
- [🔴 Q32 - How do Command and Memento patterns power undo/redo in frontend apps?](#-q32-how-do-command-and-memento-patterns-power-undoredo-in-frontend-apps)
- [🔴 Q33 - How do you spot and fix classic OOP anti-patterns in code reviews?](#-q33-how-do-you-spot-and-fix-classic-oop-anti-patterns-in-code-reviews)
- [🔴 Q34 - How do you reconcile stateful OOP domain models with immutable UI state?](#-q34-how-do-you-reconcile-stateful-oop-domain-models-with-immutable-ui-state)
- [🔴 Q35 - How do OOP and Functional Programming (FP) compare, and how do you combine them?](#-q35-how-do-oop-and-functional-programming-fp-compare-and-how-do-you-combine-them)
- [🔴 Q36 - When are classes a bad choice in modern frontend applications?](#-q36-when-are-classes-a-bad-choice-in-modern-frontend-applications)
- [🔴 Q37 - Why does `res.json() as User` break class methods, and how do you hydrate DTOs safely?](#-q37-why-does-resjson-as-user-break-class-methods-and-how-do-you-hydrate-dtos-safely)
- [🔴 Q38 - How do you approach an Object-Oriented Design (OOD / LLD) interview question?](#-q38-how-do-you-approach-an-object-oriented-design-ood--lld-interview-question)

---

## Interview Questions

### 🟢 Q1. What is Object-Oriented Programming (OOP), and what are its four pillars?

**Answer:**
Object-Oriented Programming organizes software around **objects** that bundle state (data) together with the behavior (methods) that operates on that state, built on four foundational pillars: **Encapsulation**, **Abstraction**, **Inheritance**, and **Polymorphism**.

1. **Encapsulation** — Bundle data and methods inside a unit and hide internal details behind a controlled public API (`private`, `protected`, `#field`).
2. **Abstraction** — Expose *what* an object can do while hiding *how* it does it (interfaces, abstract classes).
3. **Inheritance** — Reuse and specialize behavior by letting a child class extend a parent class (`extends`).
4. **Polymorphism** — Treat different concrete types uniformly through a shared interface or base type, letting each type supply its own behavior.

```typescript
// All four pillars in one example
abstract class NotificationChannel {
  // Abstraction: defines the contract without forcing one delivery mechanism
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

// Polymorphic usage: caller does not care which channel it has
const channels: NotificationChannel[] = [
  new EmailChannel("ada@example.com"),
  new SmsChannel("+15550100"),
];
channels.forEach((channel) => channel.send("Your order has shipped!"));
```

- **Frontend reality check:** In modern TypeScript/Angular/React apps, **Encapsulation**, **Abstraction**, and **Polymorphism** are used every day (services, interfaces, DI, strategies), while **Inheritance** is used sparingly in favor of composition (see Q13).

---

### 🟢 Q2. What is the difference between a class, an object, and a constructor?

**Answer:**
A **class** is a blueprint describing the properties and methods something should have, an **object (instance)** is a concrete copy created from that blueprint with its own independent state, and a **constructor** is the special method that runs automatically when `new` creates an instance to initialize it into a valid state.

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

- **Good constructor hygiene:** Keep constructors lightweight and synchronous — validate arguments and set up invariants, but avoid triggering network calls or heavy side effects inside a constructor (use a static `async` factory method instead; see Q9).
- **Modern TS note:** Parameter properties (`constructor(private x: number)`) generate runtime JS and are rejected under TypeScript 5.8's `--erasableSyntaxOnly` (see `TypeScript.md` Q42). Declaring explicit class fields works everywhere.

---

### 🟢 Q3. What is encapsulation, and how do getters and setters protect state?

**Answer:**
**Encapsulation** protects an object's internal state from invalid direct mutations by keeping fields private and exposing controlled methods or `get`/`set` accessors that enforce **invariants** (rules that must always remain true).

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
  - **Safe refactoring:** you could switch `#celsius` internally to `#kelvin` without breaking a single caller.
  - **Watch out for reference leaks:** returning a private array directly (`get items() { return this.#items; }`) lets callers call `obj.items.push(...)` and bypass encapsulation! Return a copy (`[...this.#items]`) or `readonly T[]`.

---

### 🟢 Q4. How do `public`, `private`, `protected`, `readonly`, and `#private` differ?

**Answer:**
Access modifiers control **who can read or mutate class members**, with one critical TypeScript catch: `public`, `private`, `protected`, and `readonly` are enforced **only at compile time**, whereas JavaScript's `#private` fields are enforced **at runtime** by the JS engine.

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

- **Interview gotcha:** Remember that `#private` fields are **not** accessible in subclasses (there is no `#protected`), and `JSON.stringify` or object spread `{ ...instance }` will silently ignore `#private` fields.

---

### 🟢 Q5. What is abstraction, and how does it differ from encapsulation?

**Answer:**
**Abstraction** is about **designing a simple, high-level contract** ("*what* an object does, hiding unnecessary complexity"), whereas **encapsulation** is about **data hiding and access control** ("*how* the internal state is protected from direct tampering").

| Dimension | Abstraction | Encapsulation |
| --- | --- | --- |
| Primary goal | Reduce cognitive complexity for callers | Protect internal state & enforce invariants |
| Focus | External contract (*what* it does) | Internal implementation (*how* it's stored & guarded) |
| TypeScript tools | `interface`, `abstract class`, public method signatures | `private`, `protected`, `#field`, closures, getters/setters |
| Analogy | A car's steering wheel & pedals | Locking the engine under the hood so drivers can't poke pistons |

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

- **How they work together:** Encapsulation is often the *mechanism* that makes an abstraction safe — hiding the messy internals so callers can only interact through the clean abstract interface.

---

### 🟢 Q6. What is the difference between an `interface` and an `abstract class`?

**Answer:**
An **`interface`** is a pure compile-time contract with zero runtime output (and a class can implement many), whereas an **`abstract class`** compiles to a real JavaScript class that can hold shared state, constructors, and concrete helper methods (but a class can only extend one).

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

- **Why `override` + `noImplicitOverride: true` is a must-know in TypeScript:** if a teammate renames `Logger.log` to `Logger.write`, without `override` your subclass method silently becomes an unused method instead of overriding anything. With `override`, TypeScript catches the mismatch immediately at compile time.
- **Constructor rule:** in JavaScript/TypeScript, a derived class constructor **must** call `super(...)` before touching `this`, because the parent constructor is what allocates and initializes the instance.

---

### 🟢 Q8. What is polymorphism, and what types exist in TypeScript?

**Answer:**
**Polymorphism** ("many forms") lets a single piece of code work uniformly with values of different types. In TypeScript OOP, three main kinds show up in interviews:

1. **Subtype (Runtime) Polymorphism** — Different subclasses or interface implementations override the same method; the right implementation is chosen at runtime via dynamic dispatch.
2. **Parametric Polymorphism (Generics)** — One function or class works across arbitrary types `<T>` while preserving type safety.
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

- **Why polymorphism matters:** it eliminates sprawling `if (type === 'A') ... else if (type === 'B') ...` chains across your codebase and lets you add new behaviors without modifying existing callers (Open/Closed Principle).

---

### 🟢 Q9. What is the difference between `static` and instance members?

**Answer:**
**Instance members** live on each object created with `new` (or on `Class.prototype`) and have access to `this` as that specific object, whereas **`static` members** belong to the **class constructor itself** — shared across all instances and accessed as `ClassName.member`.

```typescript
class User {
  static readonly MAX_NAME_LENGTH = 50;
  private static createdCount = 0;

  // ES2022 static initialization block (runs once when the class is evaluated)
  static {
    User.createdCount = 0;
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
  - **Named factory methods** (`User.fromJSON(dto)`, `Money.fromCents(500)`, `Connection.connect()` for `async` construction since constructors cannot be `async`).
  - **Class constants** and pure helpers tightly tied to the class.
- **When to avoid `static`:** avoid storing mutable global state or hardcoding `ApiService.fetch()` static calls inside business logic — static calls can't easily be swapped or mocked via Dependency Injection.

---

### 🟢 Q10. What is the difference between method overloading and method overriding?

**Answer:**
**Method overriding** happens across an inheritance hierarchy when a subclass replaces a parent's method implementation (resolved at **runtime**), while **method overloading** lets the same method/function name accept different argument shapes (resolved at **compile time** in TypeScript).

| Dimension | Method Overriding | Method Overloading |
| --- | --- | --- |
| Where it happens | Parent class + Subclass | Same class or function |
| Signature | Same name & compatible signature | Same name, different parameter lists / return types |
| Resolution time | Runtime (dynamic dispatch) | Compile-time (TS type checker only) |
| Runtime bodies in JS/TS | Separate method on child prototype | **Only ONE** implementation body in JS! |

```typescript
// Overloading in TypeScript: multiple type signatures, ONE runtime implementation
class QueryBuilder {
  where(field: string, value: string): this;
  where(conditions: Record<string, string>): this;
  where(fieldOrMap: string | Record<string, string>, value?: string): this {
    if (typeof fieldOrMap === "string") {
      console.log(`WHERE ${fieldOrMap} = ${value}`);
    } else {
      console.log("WHERE", fieldOrMap);
    }
    return this;
  }
}

// Overriding: child replaces parent behavior at runtime
class BaseParser {
  parse(raw: string): unknown {
    return raw.trim();
  }
}
class JsonParser extends BaseParser {
  override parse(raw: string): unknown {
    return JSON.parse(super.parse(raw) as string);
  }
}
```

- **Common interview gotcha:** unlike Java or C#, JavaScript has **no** runtime method overloading by argument type — if you declare two method bodies with the same name in JS, the second simply overwrites the first. TypeScript overload signatures are erased at compile time and you still must narrow arguments inside the single implementation.

---

### 🟢 Q11. What are Association, Aggregation, and Composition?

**Answer:**
All three describe "has-a" / "uses-a" relationships between objects — the difference is **ownership strength** and whether the child's lifecycle depends on the parent.

| Relationship | Meaning | Lifecycle coupled? | Example |
| --- | --- | --- | --- |
| **Association** | "uses-a" — independent objects interact | ❌ No | `CheckoutService` uses `PaymentGateway` |
| **Aggregation** | "has-a" (weak) — container holds references to objects created outside | ❌ No (parts outlive container) | `Playlist` holds `Song[]` (deleting playlist keeps songs) |
| **Composition** | "owns-a" (strong) — parent creates and owns parts | ✅ Yes (parts die with parent) | `Order` creates and owns `OrderLineItem[]` |

```typescript
// Aggregation: songs exist independently and are passed in
class Song {
  constructor(public readonly title: string) {}
}
class Playlist {
  constructor(private songs: Song[] = []) {}
  add(song: Song): void {
    this.songs.push(song);
  }
}

// Composition: Order creates & owns its LineItems — they don't exist outside Order
class LineItem {
  constructor(
    public readonly sku: string,
    public readonly qty: number,
  ) {}
}
class Order {
  private readonly items: LineItem[] = [];

  addItem(sku: string, qty: number): void {
    this.items.push(new LineItem(sku, qty));
  }
}
```

- **Note on interview terminology:** in casual conversation ("favor composition over inheritance"), people use "composition" broadly to mean **both** aggregation (DI / passing collaborators in) and strict composition (creating owned parts inside). Knowing the precise UML distinction earns instant credibility in senior design rounds.

---

### 🟢 Q12. What is the difference between coupling and cohesion?

**Answer:**
**Cohesion** measures how tightly related the responsibilities *inside* a single class or module are (you want **high cohesion**), while **coupling** measures how heavily separate classes or modules depend on each other's internals (you want **loose coupling**).

- **High cohesion (good):** everything inside `CartPricingService` exists to calculate cart totals, taxes, and discounts.
- **Low cohesion (bad):** a `Utils` or `UserManager` class that handles auth tokens, date formatting, email templates, and CSV exports.
- **Loose coupling (good):** `OrderService` depends on a small `PaymentGateway` interface, so swapping Stripe for Adyen touches zero lines in `OrderService`.
- **Tight coupling (bad):** `OrderService` directly instantiates `new StripeClient(...)`, reads private fields, and assumes Stripe's exact response shape.

```typescript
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

### 🟡 Q13. Why do engineers say "favor composition over inheritance"?

**Answer:**
Inheritance locks classes into a rigid, compile-time **"is-a"** hierarchy that tightly couples subclasses to parent internals, whereas **composition** builds behavior by combining small, swappable **"has-a"** collaborators that can even change at runtime.

```typescript
// ❌ Inheritance leads to combinatorial explosion:
// AuthHttpClient, CachedHttpClient, RetryHttpClient, AuthCachedRetryHttpClient...

// ✅ Composition: inject small, independent behaviors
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

- **Why composition wins in frontend apps:**
  - **No class explosion:** 3 orthogonal features (logging, caching, retries) take 3 small classes instead of `2^3 = 8` subclasses.
  - **Runtime flexibility:** swap a `MemoryCache` for a `LocalStorageCache` or a mock in tests without changing `UserService`.
  - **Matches modern frameworks:** Angular components compose injected services and host directives (`hostDirectives`); React composes hooks and child components — neither encourages deep component inheritance.
- **When inheritance IS appropriate:** small, shallow (1–2 levels), genuinely stable **"is-a"** hierarchies where the base class owns a fixed skeleton (e.g., custom `Error` subclasses like `HttpError extends Error`, or a tiny Template Method base class).

---

### 🟡 Q14. What are the pitfalls of deep inheritance and the Diamond Problem?

**Answer:**
Deep inheritance hierarchies make code fragile and hard to reason about because every subclass silently depends on the internal implementation of every ancestor above it.

#### Key pitfalls of deep inheritance
1. **Fragile Base Class Problem:** an innocent tweak to a base method (e.g., calling `this.add()` inside `addAll()`) can accidentally double-count or break subclasses that overrode `add()`.
2. **Rigid taxonomies (Gorilla-Banana Problem):** you wanted one method from a parent class, but you inherit its entire state, dependencies, and ancestor chain along with it.
3. **LSP violations:** forced overrides where a child class throws `"Not supported"` because the hierarchy doesn't truly fit (see Q20).
4. **Harder debugging:** tracing what `this.save()` actually does requires jumping up 4–5 files in an inheritance chain.

#### The Diamond Problem
In languages with **multiple inheritance** (like C++), if both `B` and `C` inherit from `A` and override `A.run()`, and `D` inherits from both `B` and `C`, which `run()` does `D` inherit?

```text
      A (run)
     / \
    B   C  (both override run)
     \ /
      D    (ambiguous: B.run or C.run?)
```

- **How JavaScript / TypeScript avoids it:** JS/TS allows **single class inheritance only** (`class D extends B`) plus **multiple interface implementation** (`implements B, C`) — interfaces carry no implementation, so there is no runtime conflict. When horizontal code reuse is needed, use **composition** (or ordered mixins, where the outermost mixin explicitly wins; see Q28).

---

### 🟡 Q15. How does prototype-based OOP in JavaScript differ from class-based OOP?

**Answer:**
Under the hood, JavaScript has **no true classical classes** — it uses **prototypal delegation**, where every object has an internal `[[Prototype]]` link to another object. ES6 `class` syntax is mostly clean syntactic sugar over constructor functions and prototype chains (with a few stricter semantics like mandatory `new`, TDZ, and non-enumerable methods).

```javascript
// Prototype-based delegation directly (what JS actually does)
const animalProto = {
  breathe() {
    return `${this.name} breathes`;
  },
};

const dog = Object.create(animalProto);
dog.name = "Rex";
dog.breathe(); // "Rex breathes" (delegated up [[Prototype]] to animalProto)

// Class syntax: creates the exact same prototype lookup under the hood
class Animal {
  constructor(name) {
    this.name = name;
  }
  breathe() {
    return `${this.name} breathes`;
  }
}
const cat = new Animal("Whiskers");
Object.getPrototypeOf(cat) === Animal.prototype; // true
```

| Difference | Classical OOP (Java / C#) | JavaScript Prototype OOP |
| --- | --- | --- |
| Inheritance model | Class copies/extends class layout at compile time | Live object-to-object `[[Prototype]]` delegation chain |
| Runtime mutability | Class layout is fixed | Prototype properties can be added/changed dynamically (avoid mutating built-ins!) |
| Performance model | Fixed vtables & offsets | V8 creates **Hidden Classes (Shapes)** dynamically — consistent property init order keeps property access fast |
| `class` quirks vs functions | True language primitive | `class` is not hoisted (TDZ), runs in strict mode, requires `new`, methods are non-enumerable |

- **Senior performance tip:** Always initialize all instance properties in the constructor in the **same order** (even if `null` or `undefined`) so V8 reuses one Hidden Class instead of de-optimizing into slow dictionary mode.

---

### 🟡 Q16. Why do class methods lose `this` in callbacks, and how do you fix it?

**Answer:**
In JavaScript, regular class methods live on the prototype and determine `this` dynamically **at call time** — so passing `controller.handleClick` as a callback detaches the function from its instance, making `this` become `undefined` (since class bodies run in strict mode).

```typescript
class SearchController {
  private query = "";

  // ❌ Regular prototype method: loses `this` if passed detached
  handleInput(value: string): void {
    this.query = value; // TypeError: Cannot set properties of undefined!
  }

  // ✅ Fix 1: Arrow function class field (lexically captures `this` per instance)
  onInput = (value: string): void => {
    this.query = value;
  };
}

const ctrl = new SearchController();

// Passing detached method breaks:
const detached = ctrl.handleInput;
// detached("ts"); // 💥 TypeError

// Passing arrow class field works:
const bound = ctrl.onInput;
bound("ts"); // ✅ works

// ✅ Fix 2: Wrap at the call site (keeps method on the prototype!)
inputEl.addEventListener("input", (e) => ctrl.handleInput((e.target as HTMLInputElement).value));
```

- **Subtle trade-off interviewers love:**
  - **Prototype method + call-site wrapper** (`() => ctrl.handleInput()`) shares **one** function across all instances and is easy to `super.method()` or spy on via `SearchController.prototype`.
  - **Arrow class field** (`onInput = () => ...`) allocates a **new closure per instance**, cannot be called via `super.onInput()`, and is slightly harder to mock on the prototype — great for singletons/controllers, wasteful if you create 100,000 instances.
- **TypeScript safety net:** annotate `handleInput(this: SearchController, value: string)` so TypeScript flags detached calls at compile time!

---

### 🟡 Q17. What is the subclass initialization order trap in JavaScript/TypeScript?

**Answer:**
When a subclass extends a parent class, **the parent constructor finishes running *before* the subclass's class field initializers execute** — so if a parent constructor calls an overridden method that reads a subclass field, that field is still `undefined`!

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
1. Parent class fields initialize (`this.name = "Base"`).
2. Parent constructor body runs (`this.render()` invokes `ProfileComponent.prototype.render`, while `this.items` is still `undefined`!).
3. Subclass class fields initialize (`this.name = "Profile"`, `this.items = [...]`).
4. Subclass constructor body runs.

- **How to avoid this trap:**
  - **Never call overridable methods inside a constructor.** Use a separate lifecycle method (`init()`, `ngOnInit()`) or a static factory method (`Component.create()`) that runs setup *after* construction completes.
  - **Bonus TS config gotcha:** `"useDefineForClassFields": true` (default for `target: ES2022+`) matches the JS spec where uninitialized subclass fields like `name: string;` overwrite parent-assigned values with `undefined` — use `declare name: string;` if you only want to narrow the type without re-initializing it.

---

### 🟡 Q18. How do structural typing and `instanceof` affect OOP in TypeScript?

**Answer:**
TypeScript is **structurally typed** ("if two classes have the same public shape, they are compatible"), whereas `instanceof` is a **runtime prototype-chain check** — and the mismatch between them creates several classic interview traps.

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
- **Serialized JSON objects** (see Q37).

- **Rule of thumb:** use `instanceof` for classes you instantiate inside the same runtime realm (like custom `AppError` subclasses), and use **discriminated unions** or custom type predicates (`isUser(x): x is User`) for cross-boundary or serialized data.

---

### 🟡 Q19. How do SOLID principles connect to and reinforce OOP?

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

### 🟡 Q20. Explain the Liskov Substitution Principle (LSP) with real-world violations.

**Answer:**
**LSP** states that if code works with a base type `T`, you must be able to substitute **any subtype `S`** without breaking behavior, assumptions, or throwing unexpected errors. Type-signature compatibility is not enough — **behavioral** compatibility is what counts.

#### Real-world violation: `ReadOnlyDocument extends Document`
```typescript
// ❌ Violates LSP: callers expecting a Document assume save() works
class Document {
  constructor(public content: string) {}
  save(): void {
    console.log("Saved:", this.content);
  }
}

class ReadOnlyDocument extends Document {
  override save(): void {
    // 💥 Breaks any caller looping over Document[] and calling doc.save()!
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

### 🟡 Q21. What are Dependency Injection (DI) and Inversion of Control (IoC)?

**Answer:**
**Inversion of Control (IoC)** is the broad principle where a framework or caller controls object creation and flow instead of the class doing it itself; **Dependency Injection (DI)** is the primary OOP technique for achieving IoC — **passing dependencies in** (usually via the constructor) rather than constructing them inside the class with `new`.

```typescript
interface AnalyticsClient {
  track(event: string, props?: Record<string, unknown>): void;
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

- **How Angular's DI system applies this:** you define an `InjectionToken<AnalyticsClient>` (or an `abstract class AnalyticsClient`), register `{ provide: AnalyticsClient, useClass: SegmentAnalytics }` in `app.config.ts`, and request it via `inject(AnalyticsClient)` — achieving **Dependency Inversion (DIP)** with zero manual plumbing.
- **Constructor vs Setter vs Method injection:** prefer **constructor injection** for required dependencies (guarantees a valid object from line 1), and method/optional parameters only for truly optional per-call collaborators.

---

### 🟡 Q22. What are the Law of Demeter and "Tell, Don't Ask"?

**Answer:**
Both principles keep encapsulation healthy by preventing objects from reaching deep into other objects' internals.

- **Law of Demeter ("Only talk to your immediate friends"):** avoid "train wreck" chains like `order.getCustomer().getWallet().deduct(total)`. Reaching through multiple getters tightly couples your class to the internal object graph of `Order` and `Customer`.
- **Tell, Don't Ask:** instead of pulling raw data out of an object to make decisions on its behalf, **tell the object what operation to perform** so the rules live next to the data.

```typescript
// ❌ Violates Law of Demeter & "Ask, don't tell"
function chargeOrder(order: Order, total: number) {
  const wallet = order.getCustomer().getWallet();
  if (wallet.balance >= total) {
    wallet.balance -= total; // Caller manipulates someone else's state!
  }
}

// ✅ "Tell, Don't Ask" + Law of Demeter
class Wallet {
  constructor(private balanceCents: number) {}

  debit(amountCents: number): void {
    if (amountCents > this.balanceCents) {
      throw new Error("Insufficient funds");
    }
    this.balanceCents -= amountCents;
  }
}

class Customer {
  constructor(private readonly wallet: Wallet) {}

  pay(amountCents: number): void {
    this.wallet.debit(amountCents);
  }
}

// Caller only talks to its immediate collaborator:
customer.pay(total);
```

- **Important exception:** Fluent builders (`query.where(...).limit(10).execute()`) and pure data pipelines (`items.filter(...).map(...)`) are **not** Law of Demeter violations — they return the same abstraction or transformed collections rather than drilling through unrelated domain objects.

---

### 🟡 Q23. What are Value Objects vs Entities, and how do you build immutable classes?

**Answer:**
In domain-oriented OOP, an **Entity** is defined by its **unique identity** that persists across mutations (two users named "Alex" with different IDs are different people), while a **Value Object** is defined purely by its **attributes** and should always be **immutable** (two `$10 USD` values are completely interchangeable).

| Dimension | Entity | Value Object |
| --- | --- | --- |
| Identity | Has a persistent ID (`userId`, `orderId`) | No ID — defined entirely by its field values |
| Equality | Same ID → same entity | Same values → equal (`a.equals(b)`) |
| Mutability | State can evolve over time via methods | **Immutable** — operations return a new instance |
| Examples | `User`, `Order`, `ShoppingCart` | `Money`, `EmailAddress`, `DateRange`, `Coordinates` |

```typescript
// Immutable Value Object
class Money {
  private constructor(
    public readonly cents: number,
    public readonly currency: "USD" | "EUR",
  ) {
    Object.freeze(this); // runtime shallow freeze on top of TS `readonly`
  }

  static of(cents: number, currency: "USD" | "EUR"): Money {
    if (!Number.isInteger(cents)) {
      throw new Error("Money must be an integer number of cents");
    }
    return new Money(cents, currency);
  }

  // Returns a NEW instance instead of mutating `this`
  add(other: Money): Money {
    if (this.currency !== other.currency) {
      throw new Error(`Currency mismatch: ${this.currency} vs ${other.currency}`);
    }
    return new Money(this.cents + other.cents, this.currency);
  }

  equals(other: Money): boolean {
    return this.cents === other.cents && this.currency === other.currency;
  }
}

const subtotal = Money.of(1999, "USD");
const total = subtotal.add(Money.of(500, "USD")); // subtotal is still 1999
```

- **Checklist for an immutable class in TS:** mark fields `readonly`, expose no setters, defensively clone mutable inputs/outputs (like `Date` or arrays), and return new instances from transformation methods.

---

### 🟡 Q24. When should you use Factory, Abstract Factory, and Builder patterns?

**Answer:**
All three are **Creational patterns** that decouple *how* objects are constructed from *where* they are used — each solves a different construction problem.

| Pattern | Problem it solves | Frontend example |
| --- | --- | --- |
| **Factory Method** | Caller shouldn't know which concrete subclass to instantiate | Creating `ToastNotification` vs `BannerNotification` from a type config |
| **Abstract Factory** | Creating **families** of related objects that must match each other | Theme / design-system kit producing matching `Button` + `Modal` + `Input` |
| **Builder** | Constructing a complex object with many optional settings step-by-step | `HttpRequestBuilder` or `QueryBuilder` (avoids 8-argument constructors) |

```typescript
// 1. Factory: centralizes conditional instantiation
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
  createButton(): ButtonWidget {
    return { render: (label) => `<button class="btn-light">${label}</button>` };
  }
  createModal(): ModalWidget {
    return { render: (title) => `<dialog class="modal-light">${title}</dialog>` };
  }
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

### 🟡 Q25. How do Adapter, Decorator, Facade, and Proxy patterns differ?

**Answer:**
All four are **Structural patterns** that wrap another object, so interviewers love asking how to tell them apart — the difference is **intent and interface**:

| Pattern | Same interface? | Core intent | Frontend example |
| --- | --- | --- | --- |
| **Adapter** | ❌ Changes interface | Make an incompatible API match what your code expects | Wrapping a legacy XML/third-party SDK into your `PaymentGateway` interface |
| **Decorator** | ✅ Same interface | Layer extra **behavior** dynamically around an object | Adding logging, caching, or retry behavior around an `HttpClient` |
| **Facade** | ❌ Simpler interface | Hide a **complex subsystem** behind one clean entry point | Angular `UserFacade` hiding NgRx store + HTTP + router coordination |
| **Proxy** | ✅ Same interface | Control **access** (lazy-loading, auth, caching, reactivity) | `LazyImageProxy`, Vue 3 reactive `Proxy`, rate-limited API proxy |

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
    if (!this.cache.has(id)) {
      this.cache.set(id, this.inner.fetchUser(id));
    }
    return this.cache.get(id)!;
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

  // The page calls one method instead of coordinating three services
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

- **Decorator vs Proxy:** the code looks the same. The difference is intent: a Decorator *adds* behavior (caching, logging), a Proxy *controls access* (auth, lazy loading, rate limits).

- **Quick memory hook:** **Adapter** translates, **Decorator** enhances, **Facade** simplifies, **Proxy** gatekeeps.

---

### 🟡 Q26. How do Strategy and State patterns differ?

**Answer:**
Structurally, **Strategy** and **State** look almost identical (a context delegates work to a composed object behind an interface), but their **intent and ownership of transitions** are completely different:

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

- **Modern TypeScript note:** for pure data-driven UI flows (like a checkout form), a **discriminated union + reducer** often models states more concisely than separate classes. The OOP State pattern shines when each state carries substantial polymorphic behavior.

---

### 🟡 Q27. How do you implement the Observer pattern, and how does it compare to Pub/Sub and RxJS?

**Answer:**
The **Observer pattern** defines a one-to-many dependency where a subject maintains a list of subscribers and notifies them whenever state changes — forming the conceptual foundation of DOM events, RxJS `Subject`, and reactive signals.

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
import { Injectable, Component, inject } from "@angular/core";
import { takeUntilDestroyed } from "@angular/core/rxjs-interop";
import { Subject } from "rxjs";

export type UserEvent =
  | { type: "login"; userId: string }
  | { type: "logout" };

@Injectable({ providedIn: "root" })
export class UserEventBus {
  // Keep the Subject private so only the bus can emit (encapsulation)
  readonly #events = new Subject<UserEvent>();
  readonly events$ = this.#events.asObservable();

  emit(event: UserEvent): void {
    this.#events.next(event);
  }
}

@Component({ selector: "app-header", template: `{{ status }}` })
export class HeaderComponent {
  status = "Signed out";

  constructor() {
    inject(UserEventBus)
      .events$.pipe(takeUntilDestroyed()) // auto-unsubscribes when the component is destroyed
      .subscribe((event) => {
        this.status = event.type === "login" ? `Hi ${event.userId}` : "Signed out";
      });
  }
}
```

- **Why `asObservable()`:** components can listen but cannot call `next()`. Only the service decides when events happen.
- **`takeUntilDestroyed()`** must be called in an injection context (constructor or field initializer). Outside one, pass a `DestroyRef`: `takeUntilDestroyed(this.destroyRef)`.

#### Observer vs Pub/Sub vs RxJS
| Pattern | Coupling | Communication |
| --- | --- | --- |
| **Observer** | Subject directly holds references to its observers | Direct, usually synchronous (`subject.notify()`) |
| **Pub/Sub** | Publishers and subscribers never see each other — they talk through a central **Message Broker / Event Bus** by topic | Decoupled by channel/topic, often async |
| **RxJS (`Subject` / `Observable`)** | Observer + Iterator + functional operators (`map`, `switchMap`, `takeUntilDestroyed`) | Supports completion, error channels, and composable async streams |

- **Production trap:** forgotten subscriptions are the #1 cause of memory leaks in SPA frontends. Always return an unsubscribe handle or tie subscriptions to a component lifecycle (`DestroyRef` / `AbortSignal`).

---

### 🔴 Q28. What are TypeScript mixins, and when should you avoid them?

**Answer:**
A **mixin** is a function that takes a base class constructor and returns a new subclass adding extra state or methods — letting you compose horizontal class behaviors without multiple inheritance.

```typescript
// TypeScript requires `...args: any[]` on mixin constructor types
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

// Constrained mixin: only applies to classes that already have `id: string`
function Loggable<TBase extends Constructor<{ id: string }>>(Base: TBase) {
  return class extends Base {
    log(action: string): void {
      console.log(`[${this.id}] ${action}`);
    }
  };
}

class Entity {
  constructor(public readonly id: string) {}
}

const TrackedEntity = Loggable(Timestamped(Entity));
const item = new TrackedEntity("doc_1");
item.touch();
item.log("updated");
```

#### Angular example: a `Destroyable` mixin (legacy pattern)
Before Angular 16, teams often used a mixin so every component got a `destroy$` stream for `takeUntil` cleanup:

```typescript
import { Directive, OnDestroy } from "@angular/core";
import { Subject } from "rxjs";

function Destroyable<TBase extends Constructor>(Base: TBase) {
  @Directive()
  class DestroyableBase extends Base implements OnDestroy {
    protected readonly destroy$ = new Subject<void>();

    ngOnDestroy(): void {
      this.destroy$.next();
      this.destroy$.complete();
    }
  }
  return DestroyableBase;
}

// Usage: class OrdersComponent extends Destroyable(Object) { ... }
// then: this.orders$.pipe(takeUntil(this.destroy$)).subscribe(...)
```

- **Modern replacement:** `DestroyRef` + `takeUntilDestroyed()` (Angular 16+) does the same job with no base class or mixin (see Q27). If a subclass also defines `ngOnDestroy`, it must call `super.ngOnDestroy()`, which is exactly the kind of hidden coupling that makes mixins fragile.
- **When mixins are genuinely useful:** class-based UI libraries that add opt-in capabilities to custom elements (e.g., **Lit** web components). Angular Material used mixins like `mixinDisabled` in older versions but has since moved away from them.
- **See also:** [TypeScript.md Q37](TypeScript.md#-q37-what-are-typescript-mixins-and-when-should-you-prefer-composition) covers the TypeScript typing rules for mixins.
- **When to avoid them:**
  - **Silent property collisions:** two mixins defining `reset()` or `state` overwrite each other with no obvious warning.
  - **Opaque lineage & complex `.d.ts` types:** makes debugging and `isolatedDeclarations` painful.
  - **Better defaults in apps:** Angular DI services + `hostDirectives` (Angular 15+), React hooks, or plain **object composition** are almost always clearer and easier to test.

---

### 🔴 Q29. Why is Singleton often considered an anti-pattern, and what replaces it?

**Answer:**
The classic GoF **Singleton** (`MyService.getInstance()`) solves a simple problem ("only one instance") by introducing **global mutable state** and **hidden dependencies**, which severely hurts testability, modularity, and even **SSR security**.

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
  // Hidden dependency! Caller cannot tell CheckoutController touches CartStore,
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

### 🔴 Q30. How do the Repository and Service Layer patterns structure frontend data access?

**Answer:**
The **Repository pattern** abstracts *where and how* data is fetched or persisted (REST, GraphQL, IndexedDB, in-memory test double), while the **Service Layer** coordinates business workflows across repositories — keeping UI components completely decoupled from transport details.

```typescript
// 1. Domain contract (no HTTP, no Angular/React imports)
interface UserRepository {
  findById(id: string): Promise<User | null>;
  save(user: User): Promise<void>;
}

// 2. Infrastructure implementation (REST)
class HttpUserRepository implements UserRepository {
  constructor(private readonly baseUrl: string) {}

  async findById(id: string): Promise<User | null> {
    const res = await fetch(`${this.baseUrl}/users/${id}`);
    if (res.status === 404) return null;
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    return User.fromDTO(await res.json()); // hydrate DTO -> Domain model
  }

  async save(user: User): Promise<void> {
    await fetch(`${this.baseUrl}/users/${user.id}`, {
      method: "PUT",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify(user.toDTO()),
    });
  }
}

// 3. Fast, deterministic test double
class InMemoryUserRepository implements UserRepository {
  private store = new Map<string, User>();
  async findById(id: string) { return this.store.get(id) ?? null; }
  async save(user: User) { this.store.set(user.id, user); }
}

// 4. Service layer orchestrating domain rules
class AccountService {
  constructor(private readonly users: UserRepository) {}

  async renameUser(id: string, newName: string): Promise<void> {
    const user = await this.users.findById(id);
    if (!user) throw new Error("User not found");
    user.rename(newName);
    await this.users.save(user);
  }
}
```

- **When it's worth it:** mid-to-large apps with complex domain rules, offline-first sync, or backend migrations (e.g., REST → GraphQL). For tiny CRUD widgets, a thin API client + TanStack Query / Angular `httpResource` avoids unnecessary boilerplate.

---

### 🔴 Q31. How does Template Method compare to Strategy, and when is an abstract base class justified?

**Answer:**
Both patterns let you vary parts of an algorithm without duplicating the surrounding logic, but **Template Method** uses **inheritance** (a parent class fixes the overall step sequence and subclasses fill in specific hooks), whereas **Strategy** uses **composition** (swapping entire algorithms via an interface).

```typescript
// Template Method: parent owns the invariant workflow skeleton
abstract class ReportExporter {
  // Intended as "final": subclasses override the steps, not the pipeline order.
  // TypeScript has no `final` keyword, so this is a convention (enforce it in code review).
  async export(records: readonly Record<string, unknown>[]): Promise<Blob> {
    this.validate(records);
    const body = this.serialize(records);
    return new Blob([body], { type: this.mimeType });
  }

  protected validate(records: readonly Record<string, unknown>[]): void {
    if (records.length === 0) throw new Error("No records to export");
  }

  protected abstract readonly mimeType: string;
  protected abstract serialize(records: readonly Record<string, unknown>[]): string;
}

class CsvExporter extends ReportExporter {
  protected readonly mimeType = "text/csv";
  protected override serialize(records: readonly Record<string, unknown>[]): string {
    const keys = Object.keys(records[0]);
    const rows = records.map((r) => keys.map((k) => String(r[k] ?? "")).join(","));
    return [keys.join(","), ...rows].join("\n");
  }
}
```

| Choose **Template Method (`abstract class`)** when… | Choose **Strategy (composition)** when… |
| --- | --- |
| The step sequence is **invariant** and must never be reordered by subclasses | The algorithm needs to change **at runtime** |
| Subclasses only customize 1–2 small hooks | Multiple independent axes vary (format + compression + destination) |
| Hierarchy stays **1 level deep** | You want to test or reuse the algorithm independently of the host class |

---

### 🔴 Q32. How do Command and Memento patterns power undo/redo in frontend apps?

**Answer:**
Rich interactive apps (design tools, text editors, Kanban boards) implement undo/redo using **Command** (encapsulating each user action as an object with `execute()` and `undo()`) and/or **Memento** (capturing opaque state snapshots so an object can restore itself without exposing its private fields).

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
    if (!cmd) return;
    cmd.undo();
    this.redoStack.push(cmd);
  }

  redo(): void {
    const cmd = this.redoStack.pop();
    if (!cmd) return;
    cmd.execute();
    this.undoStack.push(cmd);
  }
}
```

#### Memento: snapshot private state without exposing it
```typescript
// The memento is opaque: callers can store it but can't read or edit it
class EditorMemento {
  readonly #text: string;
  readonly #cursor: number;

  constructor(text: string, cursor: number) {
    this.#text = text;
    this.#cursor = cursor;
  }

  // Only the editor knows how to restore from a memento
  restoreInto(apply: (text: string, cursor: number) => void): void {
    apply(this.#text, this.#cursor);
  }
}

class TextEditor {
  #text = "";
  #cursor = 0;

  type(chars: string): void {
    this.#text = this.#text.slice(0, this.#cursor) + chars + this.#text.slice(this.#cursor);
    this.#cursor += chars.length;
  }

  save(): EditorMemento {
    return new EditorMemento(this.#text, this.#cursor);
  }

  restore(memento: EditorMemento): void {
    memento.restoreInto((text, cursor) => {
      this.#text = text;
      this.#cursor = cursor;
    });
  }

  get text(): string {
    return this.#text;
  }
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
  - **Command (deltas):** very memory-efficient (stores only `dx, dy` instead of the whole canvas), supports macro recording and syncing operations over WebSockets, but every command needs an accurate inverse `undo()`.
  - **Memento (snapshots):** trivially restores complex/irreversible mutations (e.g., "apply blur filter"), but full snapshots consume memory unless capped or backed by structural sharing (like Immer patches). Many real editors combine both!

---

### 🔴 Q33. How do you spot and fix classic OOP anti-patterns in code reviews?

**Answer:**
Strong senior engineers recognize OOP **code smells** early — before they turn into unmaintainable rewrites:

| Anti-pattern / Smell | What it looks like | How to refactor it |
| --- | --- | --- |
| **God Object** | A 2,000-line `AppManager` or `DashboardComponent` doing auth, caching, formatting, and API calls | Split by responsibility (SRP) into cohesive services/facades |
| **Anemic Domain Model** | Classes with only dumb getters/setters while all business rules scatter across 10 external `*Helper` files | Move invariants and behavior onto the domain class ("Tell, Don't Ask") |
| **Primitive Obsession** | Passing `string` for `userId`, `email`, `currency`, and `number` for cents/dollars interchangeably | Introduce Value Objects (`Money`, `Email`) or TS branded types |
| **Refused Bequest** | Subclass overrides parent methods to throw `"Unsupported"` or do nothing | Break inheritance (LSP); extract smaller interfaces + compose |
| **Speculative Generality** | `AbstractPaymentFactoryProviderImpl` when there is only one payment provider and zero plans for a second | YAGNI — start with a simple concrete class or interface; extract patterns when the 2nd/3rd real variation arrives |
| **Feature Envy** | Method on Class A constantly reads 5 getters from Class B to compute a result | Move the method onto Class B where the data lives |

- **Interview takeaway:** knowing **when NOT to add an abstraction** (avoiding Speculative Generality) is just as important at senior level as knowing every GoF pattern.

---

### 🔴 Q34. How do you reconcile stateful OOP domain models with immutable UI state?

**Answer:**
Traditional OOP mutates encapsulated state in place (`cart.addItem(sku)`), whereas modern reactive UIs (React, Redux, Angular `OnPush` / Signals) rely on **immutable references** to detect changes cleanly. Trying to mutate a class instance directly inside UI state causes stale renders, broken memoization, and unserializable DevTools state.

#### The hybrid architecture that works in production
1. **Keep the UI store / Signals immutable and serializable:** store plain data snapshots (DTOs / Value records) in React state, Redux, or NgRx so change detection, time-travel debugging, and SSR hydration stay effortless.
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

### 🔴 Q35. How do OOP and Functional Programming (FP) compare, and how do you combine them?

**Answer:**
**OOP** organizes code around **nouns** (encapsulated objects combining state and behavior) and excels at adding new **types** polymorphically; **FP** organizes code around **verbs** (pure functions transforming immutable data) and excels at adding new **operations** cleanly.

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

// FP: pure function that validates untrusted JSON (no unchecked `get<T>` cast; see Q37)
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

- **Senior principle:** OOP and FP are not rivals in TypeScript — use **OOP in the large** (architectural boundaries, DI services, plugins, lifecycles) and **FP in the small** (pure calculations, immutable state updates, UI projections).

---

### 🔴 Q36. When are classes a bad choice in modern frontend applications?

**Answer:**
Classes are great for stateful services, custom errors, and domain entities, but forcing classes everywhere in frontend JavaScript/TypeScript creates real performance, ergonomics, and bundler problems:

1. **Worse tree-shaking:** bundlers (esbuild, Rollup, webpack) remove unused *exports*, but they generally can't remove unused *methods* from a class that is used. A "utility class" with 30 static methods usually ships most or all of them even if you call one. Standalone exported functions tree-shake cleanly.
2. **Serialization friction:** `JSON.stringify`, `structuredClone`, `postMessage` (Web Workers), SSR hydration, and Redux DevTools strip prototypes and `#private` fields, turning class instances back into plain objects (see Q37).
3. **React & Signals ergonomics:** mutating a class instance in place keeps the same reference, so change detection that compares references misses it (see Q34 for the fix).
4. **Unnecessary boilerplate for pure data/logic:** wrapping stateless helpers (`DateUtils`, `MathHelper`) in a class adds noise with zero encapsulation benefit.
5. **TS erasable-syntax friction:** parameter properties (`constructor(private x: number)`) don't work with `--erasableSyntaxOnly` (see the note in Q2).

- **Rule of thumb:**
  - Use **plain objects + interfaces + pure functions** for DTOs, UI props, config, and utilities.
  - Use **classes** when you actually need **encapsulated internal state**, **lifecycle management** (connections, caches, subscriptions), **Angular DI services**, or **custom `Error` hierarchies**.

---

### 🔴 Q37. Why does `res.json() as User` break class methods, and how do you hydrate DTOs safely?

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

### 🔴 Q38. How do you approach an Object-Oriented Design (OOD / LLD) interview question?

**Answer:**
Senior interviews often ask open-ended Low-Level Design prompts (*"Design a notification system"*, *"Design a plugin-based form validator"*, *"Design a rate-limited cache"*). Jumping straight into classes is the #1 mistake — follow a structured 5-step process:

1. **Clarify scope & constraints (2–3 min):** What are the core use cases? Sync or async? Browser-only or SSR? Expected scale & extensibility points?
2. **Identify core domain entities & invariants:** Name the key nouns, their state, and rules that must never be violated.
3. **Define clean interfaces & boundaries first:** Apply **ISP** and **DIP** — draw contracts between components before writing implementations.
4. **Choose relationships & patterns intentionally:** Default to **composition**; only introduce a pattern (Strategy, Observer, Decorator, State) when it directly solves a stated requirement — explain *why*.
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

// Orchestrator: composition + fault isolation across channels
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
