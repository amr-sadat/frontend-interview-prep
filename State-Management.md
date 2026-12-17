# 🚀 State Management Interview Preparation Guide
> 🟢 Easy | 🟡 Medium | 🔴 Advanced

A practical frontend & Angular state management interview guide — covering core principles, native Angular Signals, **NgRx SignalStore** (`@ngrx/signals`, `rxMethod`, `withLinkedState`, `withEntities`, `signalStoreFeature`, Events plugin), classic **NgRx Store** & `@ngrx/entity`, server vs. client state, optimistic updates, SSR hydration, and enterprise monorepo architecture.

---

## Table of Contents

### 🟢 Easy (8)

- [🟢 Q1 - What is state management in frontend applications, and what are the main categories of state?](#-q1-what-is-state-management-in-frontend-applications-and-what-are-the-main-categories-of-state)
- [🟢 Q2 - What is Unidirectional Data Flow (Flux/Redux pattern), and why does immutability matter?](#-q2-what-is-unidirectional-data-flow-fluxredux-pattern-and-why-does-immutability-matter)
- [🟢 Q3 - What are the core concepts of NgRx Store (Actions, Reducers, Selectors, Effects, Store)?](#-q3-what-are-the-core-concepts-of-ngrx-store-actions-reducers-selectors-effects-store)
- [🟢 Q4 - What is the difference between local component state, feature state, and global application state?](#-q4-what-is-the-difference-between-local-component-state-feature-state-and-global-application-state)
- [🟢 Q5 - What is derived state, and why should you compute it instead of storing it?](#-q5-what-is-derived-state-and-why-should-you-compute-it-instead-of-storing-it)
- [🟢 Q6 - How do you manage simple shared state in Angular using a Signal-based service (without external libraries)?](#-q6-how-do-you-manage-simple-shared-state-in-angular-using-a-signal-based-service-without-external-libraries)
- [🟢 Q7 - What is NgRx SignalStore (`@ngrx/signals`), and what are its core building blocks?](#-q7-what-is-ngrx-signalstore-ngrxsignals-and-what-are-its-core-building-blocks)
- [🟢 Q8 - How does `patchState` work in NgRx SignalStore, and what is `protectedState`?](#-q8-how-does-patchstate-work-in-ngrx-signalstore-and-what-is-protectedstate)

### 🟡 Medium (10)

- [🟡 Q9 - What are the alternatives to classic NgRx Store, and how do you choose the right one?](#-q9-what-are-the-alternatives-to-classic-ngrx-store-and-how-do-you-choose-the-right-one)
- [🟡 Q10 - How do NgRx Store, NgRx ComponentStore, and NgRx SignalStore compare?](#-q10-how-do-ngrx-store-ngrx-componentstore-and-ngrx-signalstore-compare)
- [🟡 Q11 - How do you handle asynchronous side effects in NgRx SignalStore with `rxMethod` and `tapResponse`?](#-q11-how-do-you-handle-asynchronous-side-effects-in-ngrx-signalstore-with-rxmethod-and-tapresponse)
- [🟡 Q12 - How do `withProps`, `withLinkedState`, and `withHooks` work in NgRx SignalStore?](#-q12-how-do-withprops-withlinkedstate-and-withhooks-work-in-ngrx-signalstore)
- [🟡 Q13 - How do you build reusable, composable store features with `signalStoreFeature`?](#-q13-how-do-you-build-reusable-composable-store-features-with-signalstorefeature)
- [🟡 Q14 - How do memoized selectors (`createSelector`, `createFeature`) work in NgRx Store vs `withComputed` in SignalStore?](#-q14-how-do-memoized-selectors-createselector-createfeature-work-in-ngrx-store-vs-withcomputed-in-signalstore)
- [🟡 Q15 - What is Server State vs Client State, and why shouldn't everything live in a global store?](#-q15-what-is-server-state-vs-client-state-and-why-shouldnt-everything-live-in-a-global-store)
- [🟡 Q16 - What is Action Hygiene in NgRx, and why should actions model events rather than setters?](#-q16-what-is-action-hygiene-in-ngrx-and-why-should-actions-model-events-rather-than-setters)
- [🟡 Q17 - How do you manage normalized collections in NgRx SignalStore using `@ngrx/signals/entities`?](#-q17-how-do-you-manage-normalized-collections-in-ngrx-signalstore-using-ngrxsignalsentities)
- [🟡 Q18 - How do you test NgRx Store (reducers, selectors, effects) and NgRx SignalStore?](#-q18-how-do-you-test-ngrx-store-reducers-selectors-effects-and-ngrx-signalstore)

### 🔴 Advanced (8)

- [🔴 Q19 - How do you implement normalized state with `@ngrx/entity` (and when should you normalize)?](#-q19-how-do-you-implement-normalized-state-with-ngrxentity-and-when-should-you-normalize)
- [🔴 Q20 - How does the NgRx SignalStore Events plugin (`@ngrx/signals/events`) enable decoupled, event-driven architecture?](#-q20-how-does-the-ngrx-signalstore-events-plugin-ngrxsignalsevents-enable-decoupled-event-driven-architecture)
- [🔴 Q21 - How do you implement optimistic updates with rollback and prevent race conditions?](#-q21-how-do-you-implement-optimistic-updates-with-rollback-and-prevent-race-conditions)
- [🔴 Q22 - How do you choose between `switchMap`, `concatMap`, `exhaustMap`, and `mergeMap` in Effects and `rxMethod`?](#-q22-how-do-you-choose-between-switchmap-concatmap-exhaustmap-and-mergemap-in-effects-and-rxmethod)
- [🔴 Q23 - How do you handle state persistence, SSR hydration (`TransferState`), and cross-tab synchronization?](#-q23-how-do-you-handle-state-persistence-ssr-hydration-transferstate-and-cross-tab-synchronization)
- [🔴 Q24 - How do you design state architecture for a large enterprise / Nx monorepo (Facades, feature boundaries, cross-feature communication)?](#-q24-how-do-you-design-state-architecture-for-a-large-enterprise--nx-monorepo-facades-feature-boundaries-cross-feature-communication)
- [🔴 Q25 - What are Meta-Reducers, Runtime Checks, and DevTools integration in NgRx Store vs SignalStore?](#-q25-what-are-meta-reducers-runtime-checks-and-devtools-integration-in-ngrx-store-vs-signalstore)
- [🔴 Q26 - What are the most common state management anti-patterns and performance pitfalls in Angular apps?](#-q26-what-are-the-most-common-state-management-anti-patterns-and-performance-pitfalls-in-angular-apps)

---

## Interview Questions

### 🟢 Q1. What is state management in frontend applications, and what are the main categories of state?

**Answer:**
**State** is any data that changes over time and affects what the UI shows or how the app behaves. **State management** is how you store, update, derive, and sync that data predictably.

Before picking a tool, sort your state by **who owns it and how long it lives**:

| Category | Examples | Best Home |
|---|---|---|
| **Local UI State** | Accordion open/closed, active tab, hover, modal visibility | Component `signal()` |
| **Form State** | Input values, dirty/touched flags, validation errors | Angular Reactive Forms / Signal Forms |
| **URL / Router State** | Active route, `:id` params, `?page=2&sort=asc` query params | Angular Router (`withComponentInputBinding()`) |
| **Server / Remote Cache State** | Users list, product details, paginated orders from APIs | `httpResource` / TanStack Query / SignalStore + `rxMethod` |
| **Global Client State** | Authenticated user, theme, locale, feature flags, cart | Root Signal Service / SignalStore / NgRx Store |
| **Feature / Scoped State** | Multi-step wizard draft, dashboard filters shared by sibling widgets | Route- or component-provided SignalStore |

**Key takeaway:** Don't dump everything into a global store. Keep state as **close to where it's used** as possible, and only lift it up when unrelated components need to share it.

---

### 🟢 Q2. What is Unidirectional Data Flow (Flux/Redux pattern), and why does immutability matter?

**Answer:**
**Unidirectional Data Flow** means data always moves in one predictable loop:

```text
User / API Event ──▶ Action / Store Method ──▶ State Update (Immutable) ──▶ Derived Selectors / Computed ──▶ View Re-renders
```

Components never mutate shared state directly in place; they trigger an intent (dispatch an action or call a store method), the store produces a new state snapshot, and the UI reacts to the updated state.

**Why immutability matters:**
1. **Fast change detection (`OnPush` & Signals):** Comparing object references (`prev === next` via `Object.is`) is O(1) instead of deep-diffing nested trees.
2. **Memoization:** Selectors and `computed()` signals rely on reference equality to skip recalculating when inputs haven't changed.
3. **Predictability & debugging:** You won't get surprise bugs from mutating an object another component is reading, and it unlocks undo/redo and Redux DevTools time-travel debugging.

```typescript
// ❌ Mutation: reference stays the same — OnPush, signals, and selectors miss it
state.items.push(newItem);

// ✅ Immutable update: new array reference triggers reactive updates cleanly
const nextItems = [...state.items, newItem];
```

---

### 🟢 Q3. What are the core concepts of NgRx Store (Actions, Reducers, Selectors, Effects, Store)?

**Answer:**
Classic **NgRx Store** implements the Redux pattern on top of RxJS and Angular DI:

1. **Actions** — Plain objects describing *what happened* (events, not commands). Modern NgRx uses `createActionGroup` to cut boilerplate.
2. **Reducers** — Pure, synchronous functions `(state, action) => newState` that compute the next state immutably.
3. **Selectors** — Pure, memoized functions that slice and derive data from the store.
4. **Effects** — Handle async side effects (HTTP, storage, routing, WebSockets) by listening to `Actions` and returning new actions.
5. **Store** — The single immutable state container where components dispatch actions and read state via `selectSignal()` (modern) or `select()` (Observable).

```typescript
import { createActionGroup, createFeature, createReducer, emptyProps, on, props } from '@ngrx/store';
import { Actions, createEffect, ofType } from '@ngrx/effects';
import { inject } from '@angular/core';
import { catchError, map, of, switchMap } from 'rxjs';

// 1. ACTIONS: describe what happened
export const UsersActions = createActionGroup({
  source: 'Users',
  events: {
    'Load Users': emptyProps(),
    'Load Users Success': props<{ users: User[] }>(),
    'Load Users Failure': props<{ error: string }>(),
  },
});

// 2. REDUCER + AUTO-GENERATED SELECTORS via createFeature
export interface UsersState {
  users: User[];
  loading: boolean;
  error: string | null;
}

const initialState: UsersState = { users: [], loading: false, error: null };

export const usersFeature = createFeature({
  name: 'users',
  reducer: createReducer(
    initialState,
    on(UsersActions.loadUsers, (state) => ({ ...state, loading: true, error: null })),
    on(UsersActions.loadUsersSuccess, (state, { users }) => ({
      ...state,
      users,
      loading: false,
    })),
    on(UsersActions.loadUsersFailure, (state, { error }) => ({
      ...state,
      loading: false,
      error,
    })),
  ),
});

// 3. SELECTORS (auto-generated by createFeature)
export const { selectUsers, selectLoading, selectError } = usersFeature;

// 4. FUNCTIONAL EFFECT (modern NgRx — no class needed)
export const loadUsersEffect = createEffect(
  (actions$ = inject(Actions), userApi = inject(UserApiService)) =>
    actions$.pipe(
      ofType(UsersActions.loadUsers),
      switchMap(() =>
        userApi.getAll().pipe(
          map((users) => UsersActions.loadUsersSuccess({ users })),
          catchError((err: Error) => of(UsersActions.loadUsersFailure({ error: err.message }))),
        ),
      ),
    ),
  { functional: true },
);

// 5. STORE usage in a component
@Component({ /* ... */ })
export class UsersComponent {
  private readonly store = inject(Store);
  readonly users = this.store.selectSignal(selectUsers);
  readonly loading = this.store.selectSignal(selectLoading);

  reload(): void {
    this.store.dispatch(UsersActions.loadUsers());
  }
}
```

---

### 🟢 Q4. What is the difference between local component state, feature state, and global application state?

**Answer:**
The main difference is **who can see the state and how long it lives**:

| Scope | Lifetime | Where It Lives | Examples |
|---|---|---|---|
| **Local Component State** | Created and destroyed with the component instance | Component `signal()`, `linkedSignal()` | Dropdown open, search input text, hover state |
| **Feature / Route State** | Lives while a feature route or host component is active; destroyed on navigation away | Route `providers: [CheckoutStore]` or component `providers: [FilterStore]` | Multi-step checkout wizard, table filters + selection, editor undo stack |
| **Global Application State** | Lives for the entire browser session | `{ providedIn: 'root' }` SignalStore / Service / NgRx Root Store | Auth session & permissions, theme, locale, notifications, shopping cart |

**Why scoping matters:** Putting feature state in the root store leaks memory and causes stale data bugs when a user leaves a page and comes back later (forcing manual `reset()` actions). Providing a `SignalStore` at the **route or component level** lets Angular's DI clean it up automatically when the user navigates away.

---

### 🟢 Q5. What is derived state, and why should you compute it instead of storing it?

**Answer:**
**Derived state** is any value you can calculate from existing state — like `filteredUsers`, `cartTotal`, `selectedCount`, or `hasError`.

**Don't store derived state separately** — it creates **two sources of truth** that will eventually drift out of sync.

```typescript
// ❌ Anti-pattern: storing derived values manually
interface BadCartState {
  items: CartItem[];
  totalPrice: number; // Easy to forget to update when removing or editing an item
  itemCount: number;
}

// ✅ Best practice: store minimal source of truth, derive the rest with computed()
readonly items = signal<CartItem[]>([]);
readonly itemCount = computed(() => this.items().reduce((sum, i) => sum + i.qty, 0));
readonly totalPrice = computed(() =>
  this.items().reduce((sum, i) => sum + i.price * i.qty, 0),
);
```

Because `computed()` (and NgRx `createSelector`) is **lazy and memoized**, derived values only recalculate when their underlying source signals actually change — giving you both correctness and performance.

---

### 🟢 Q6. How do you manage simple shared state in Angular using a Signal-based service (without external libraries)?

**Answer:**
For small-to-medium apps or isolated global concerns (like theme, auth session, or toast notifications), an injectable service with **private writable signals** and **public read-only signals** (`asReadonly()`) is often all you need:

```typescript
import { Injectable, computed, signal } from '@angular/core';

export interface CartItem {
  id: string;
  name: string;
  price: number;
  qty: number;
}

@Injectable({ providedIn: 'root' })
export class CartService {
  // Private mutable source of truth
  private readonly _items = signal<CartItem[]>([]);

  // Public read-only view
  readonly items = this._items.asReadonly();
  readonly count = computed(() => this._items().reduce((sum, item) => sum + item.qty, 0));
  readonly total = computed(() =>
    this._items().reduce((sum, item) => sum + item.price * item.qty, 0),
  );

  // Explicit state transitions
  addItem(item: Omit<CartItem, 'qty'>): void {
    this._items.update((items) => {
      const existing = items.find((i) => i.id === item.id);
      if (existing) {
        return items.map((i) => (i.id === item.id ? { ...i, qty: i.qty + 1 } : i));
      }
      return [...items, { ...item, qty: 1 }];
    });
  }

  removeItem(id: string): void {
    this._items.update((items) => items.filter((i) => i.id !== id));
  }

  clear(): void {
    this._items.set([]);
  }
}
```

**When to graduate to NgRx SignalStore:** Once you need composable reusable features (pagination, loading/error status, entities), `rxMethod` for RxJS cancellation, deep nested signal slices, or event-driven cross-store coordination.

---

### 🟢 Q7. What is NgRx SignalStore (`@ngrx/signals`), and what are its core building blocks?

**Answer:**
**NgRx SignalStore** (`@ngrx/signals`) is a modern, lightweight, signal-native state management library from the NgRx team. It replaces Redux boilerplate with a **composable, functional builder** (`signalStore(...)`) that generates an injectable Angular service with fine-grained signals.

**Core building blocks:**
1. **`withState(initialState)`** — Defines state slices and automatically creates **deep signals** for every top-level and nested object property (e.g., `store.filter.query()`).
2. **`withComputed(store => ...)`** — Adds memoized derived signals based on state or other computed signals.
3. **`withMethods(store => ...)`** — Adds synchronous and asynchronous methods (`patchState`, `async/await`, or `rxMethod`).
4. **`withHooks({ onInit, onDestroy })`** — Runs lifecycle logic when the store is instantiated or destroyed.
5. **`withProps(store => ...)`** — Attaches injected services, Observables, or read-only helpers to the store.
6. **`withLinkedState(store => ...)`** — Adds state slices backed by Angular's `linkedSignal()` that auto-reset when dependencies change.

```typescript
import { computed, inject } from '@angular/core';
import { patchState, signalStore, withComputed, withHooks, withMethods, withState } from '@ngrx/signals';

interface BooksState {
  books: Book[];
  isLoading: boolean;
  filter: { query: string; order: 'asc' | 'desc' };
}

const initialState: BooksState = {
  books: [],
  isLoading: false,
  filter: { query: '', order: 'asc' },
};

export const BooksStore = signalStore(
  { providedIn: 'root' }, // Omit to scope to a component or route!
  withState(initialState),
  withComputed(({ books, filter }) => ({
    booksCount: computed(() => books().length),
    filteredBooks: computed(() => {
      const q = filter.query().toLowerCase(); // Deep signal access!
      const dir = filter.order() === 'asc' ? 1 : -1;
      return books()
        .filter((b) => b.title.toLowerCase().includes(q))
        .sort((a, b) => a.title.localeCompare(b.title) * dir);
    }),
  })),
  withMethods((store, booksApi = inject(BooksApiService)) => ({
    updateQuery(query: string): void {
      patchState(store, (state) => ({ filter: { ...state.filter, query } }));
    },
    async loadAll(): Promise<void> {
      patchState(store, { isLoading: true });
      const books = await booksApi.getAllPromise();
      patchState(store, { books, isLoading: false });
    },
  })),
  withHooks({
    onInit(store) {
      store.loadAll();
    },
  }),
);
```

---

### 🟢 Q8. How does `patchState` work in NgRx SignalStore, and what is `protectedState`?

**Answer:**
`patchState(store, ...updaters)` updates one or more slices of a SignalStore **immutably and atomically** — notifying only the signals whose values actually changed.

It accepts:
- **Partial state objects:** `patchState(store, { isLoading: true })`
- **Updater functions:** `patchState(store, (state) => ({ count: state.count + 1 }))`
- **Multiple updaters in one call** (applied sequentially in a single batch, great for `@ngrx/signals/entities`):
  ```typescript
  patchState(store, setAllEntities(users), { isLoading: false });
  ```

**What is `protectedState`?**
By default (`protectedState: true`), **you can only call `patchState` from *inside* the store** (inside `withMethods`, `withHooks`, or custom features). Calling `patchState(booksStore, ...)` from a component triggers a TypeScript compile error (and a runtime error), keeping state updates encapsulated and unidirectional.

```typescript
// Default (recommended): state is protected from external mutation
export const SafeStore = signalStore(
  { protectedState: true }, // default
  withState({ count: 0 }),
);

// Opt-out (rare, e.g., quick prototypes or special testing helpers):
export const OpenStore = signalStore(
  { protectedState: false },
  withState({ count: 0 }),
);
```

---

### 🟡 Q9. What are the alternatives to classic NgRx Store, and how do you choose the right one?

**Answer:**
You don't need classic NgRx Store for most Angular apps anymore — pick the lightest tool that fits your state's scope and complexity:

| Solution | Paradigm | Boilerplate | Best For |
|---|---|---|---|
| **Native Angular Signals (`signal`/`computed`/`httpResource`)** | Push-pull fine-grained reactivity | Very Low | Local component state, simple shared services, modern Angular 19–21+ apps |
| **NgRx SignalStore (`@ngrx/signals`)** | Composable functional Signal store | Low | Default choice for most modern Angular feature & global state; scales from small to enterprise |
| **Classic NgRx Store (`@ngrx/store`)** | Strict Redux (Actions, Reducers, Effects) | High | Large teams that need strict event audit trails, Redux DevTools time-travel, or are maintaining existing NgRx apps |
| **NgRx ComponentStore** | Observable-based local store | Medium | Legacy RxJS-heavy apps (largely superseded by SignalStore for new code) |
| **TanStack Query (Angular) / `httpResource`** | Declarative server-state cache | Low | API caching, background refetching, deduplication, pagination, stale-while-revalidate |
| **NGXS** | Class/decorator-based Redux | Medium | Teams preferring OOP/decorator syntax over functional reducers |
| **Elf / Akita** | Modular RxJS stores | Low–Medium | RxJS-first entity stores (Akita is in maintenance mode; Elf is its successor) |
| **`BehaviorSubject` Service** | Manual RxJS streams | Very Low | Pre-Signals Angular codebases or tiny apps |

**Modern Angular recommendation:**
1. Start with **component `signal()` / `computed()`** for local UI state.
2. Use **`httpResource` or TanStack Query** for pure read/cache server state.
3. Use **NgRx SignalStore** for complex feature state, shared client state, or composable domain stores (add `@ngrx/signals/events` if you need Redux-style decoupling).
4. Reach for **classic NgRx Store** only when you specifically need a single global Redux tree, meta-reducers, or strict Redux DevTools action replay across a large team.

---

### 🟡 Q10. How do NgRx Store, NgRx ComponentStore, and NgRx SignalStore compare?

**Answer:**
All three come from the NgRx team, but they differ in scope, primitives, and how much boilerplate they require:

| Dimension | NgRx Store (Global) | NgRx ComponentStore | NgRx SignalStore |
|---|---|---|---|
| **Primary Primitive** | RxJS Observables (`selectSignal` adapter available) | RxJS Observables | Angular Signals (native, zoneless-ready) |
| **Scope** | Always global singleton | Local (component/route) | **Both** (`providedIn: 'root'` OR component/route `providers`) |
| **Architecture** | Strict Redux (Actions → Reducers / Effects) | Imperative methods (`updater`, `effect`) | Composable functional features (`withState`, `withMethods`, optional Events plugin) |
| **Extensibility** | Meta-reducers, Store enhancers | Class inheritance (limited) | `signalStoreFeature(...)` (clean functional composition) |
| **Deep Reactivity** | Selectors re-run per slice | Observable per selector | Automatic deep signals (`store.user.address.city()`) |
| **Async Handling** | `@ngrx/effects` (`createEffect`) | `this.effect(...)` | `async/await` OR `rxMethod(...)` OR `withEffects` (Events plugin) |
| **Entity Support** | `@ngrx/entity` | Manual or adapter | `@ngrx/signals/entities` (`withEntities`) |
| **Boilerplate** | High (multiple files/symbols) | Medium | Low (often one clean file) |

**Interview insight:** The NgRx team built SignalStore to combine the simplicity of ComponentStore with the scalability of global Store — designed natively for Angular Signals and zoneless change detection.

---

### 🟡 Q11. How do you handle asynchronous side effects in NgRx SignalStore with `rxMethod` and `tapResponse`?

**Answer:**
For simple one-shot calls, `async/await` inside `withMethods` works fine. But `async/await` **can't cancel in-flight requests**, debounce keystrokes, or queue requests in order.

For real-world async flows, `@ngrx/signals/rxjs-interop` provides **`rxMethod`**, which:
- Accepts a **static value**, a **Signal**, a **computation function**, or an **Observable** as input.
- Automatically **tracks Signal changes** when passed a Signal (no manual `effect()` needed).
- Automatically **unsubscribes** when the store is destroyed (preventing memory leaks).
- Pairs with **`tapResponse`** (from `@ngrx/operators`) so errors are caught **inside the inner Observable** without killing the outer `rxMethod` stream.

```typescript
import { inject } from '@angular/core';
import { debounceTime, distinctUntilChanged, pipe, switchMap, tap } from 'rxjs';
import { patchState, signalStore, withMethods, withState } from '@ngrx/signals';
import { rxMethod } from '@ngrx/signals/rxjs-interop';
import { tapResponse } from '@ngrx/operators';

export const SearchStore = signalStore(
  withState({ query: '', results: [] as Product[], loading: false, error: null as string | null }),
  withMethods((store, api = inject(ProductApiService)) => ({
    updateQuery(query: string): void {
      patchState(store, { query });
    },

    // Reactive method: cancels stale requests on every new query
    searchByQuery: rxMethod<string>(
      pipe(
        debounceTime(300),
        distinctUntilChanged(),
        tap(() => patchState(store, { loading: true, error: null })),
        switchMap((query) =>
          api.search(query).pipe(
            tapResponse({
              next: (results) => patchState(store, { results, loading: false }),
              error: (err: Error) =>
                patchState(store, { error: err.message, loading: false }),
            }),
          ),
        ),
      ),
    ),
  })),
);

// Usage: pass a Signal directly — searchByQuery auto-re-runs whenever store.query changes!
// Inside withHooks({ onInit(store) { store.searchByQuery(store.query); } })
```

**Critical detail:** Never put `catchError` on the *outer* pipe of `rxMethod` — if the outer stream errors or completes, future calls to `store.searchByQuery(...)` stop working. Always handle errors inside `switchMap`/`exhaustMap` using `tapResponse`.

---

### 🟡 Q12. How do `withProps`, `withLinkedState`, and `withHooks` work in NgRx SignalStore?

**Answer:**
These three features handle sharing dependencies, resettable state, and store lifecycle:

1. **`withProps`** — Attaches injected services, Observables, or static/read-only helpers to the store so downstream features (`withComputed`, `withMethods`, `withHooks`) don't repeatedly call `inject(...)`. Prefixing a prop with `_` (e.g., `_api`) keeps it private to the store's internals.
2. **`withLinkedState`** — Creates state slices backed by Angular's `linkedSignal()`. They reset automatically whenever a source signal changes, **but you can still update them manually with `patchState`**.
3. **`withHooks`** — Runs `onInit(store)` when the store is created and `onDestroy(store)` when its injector is destroyed (great for kicking off initial fetches or closing WebSockets).

```typescript
import { inject } from '@angular/core';
import {
  patchState,
  signalStore,
  withHooks,
  withLinkedState,
  withMethods,
  withProps,
  withState,
} from '@ngrx/signals';

export const CategoryProductsStore = signalStore(
  withState({
    categories: ['Books', 'Electronics', 'Clothing'],
    selectedCategory: 'Books',
    pageSize: 20,
  }),
  // 1. Share injected dependencies privately across features
  withProps(() => ({
    _api: inject(CatalogApiService),
    _analytics: inject(AnalyticsService),
  })),
  // 2. Auto-reset currentPage to 1 whenever selectedCategory changes,
  //    but still allow patchState(store, { currentPage: 2 })!
  withLinkedState(({ selectedCategory }) => ({
    currentPage: () => {
      selectedCategory(); // track dependency
      return 1;
    },
  })),
  withMethods((store) => ({
    selectCategory(selectedCategory: string): void {
      patchState(store, { selectedCategory }); // currentPage resets to 1 automatically
      store._analytics.track('category_changed', { selectedCategory });
    },
    nextPage(): void {
      patchState(store, (s) => ({ currentPage: s.currentPage + 1 }));
    },
  })),
  // 3. Lifecycle hooks
  withHooks({
    onInit(store) {
      store._analytics.track('catalog_opened');
    },
    onDestroy(store) {
      store._analytics.track('catalog_closed');
    },
  }),
);
```

---

### 🟡 Q13. How do you build reusable, composable store features with `signalStoreFeature`?

**Answer:**
One of SignalStore's biggest advantages over class-based stores is **composition via `signalStoreFeature`**. Instead of duplicating `loading / error / loaded` state or pagination logic across 20 stores, you extract it into a typed, reusable feature.

```typescript
import { computed } from '@angular/core';
import {
  PartialStateUpdater,
  signalStoreFeature,
  type,
  withComputed,
  withState,
} from '@ngrx/signals';

export type CallState = 'init' | 'loading' | 'loaded' | { error: string };

// 1. Standalone reusable feature
export function withCallState() {
  return signalStoreFeature(
    withState<{ callState: CallState }>({ callState: 'init' }),
    withComputed(({ callState }) => ({
      isLoading: computed(() => callState() === 'loading'),
      isLoaded: computed(() => callState() === 'loaded'),
      error: computed(() => {
        const state = callState();
        return typeof state === 'object' ? state.error : null;
      }),
    })),
  );
}

// Helper updaters to pair with patchState
export const setLoading = (): PartialStateUpdater<{ callState: CallState }> => ({
  callState: 'loading',
});
export const setLoaded = (): PartialStateUpdater<{ callState: CallState }> => ({
  callState: 'loaded',
});
export const setError = (error: string): PartialStateUpdater<{ callState: CallState }> => ({
  callState: { error },
});

// 2. Feature that requires input state from the host store (compile-time checked!)
export function withPagination<T>() {
  return signalStoreFeature(
    { state: type<{ items: T[] }>() }, // Host store MUST have an `items: T[]` slice
    withState({ page: 1, pageSize: 10 }),
    withComputed(({ items, page, pageSize }) => ({
      paginatedItems: computed(() => {
        const start = (page() - 1) * pageSize();
        return items().slice(start, start + pageSize());
      }),
      totalPages: computed(() => Math.max(1, Math.ceil(items().length / pageSize()))),
    })),
  );
}

// 3. Compose into any store cleanly
export const OrdersStore = signalStore(
  withState({ items: [] as Order[] }),
  withCallState(),
  withPagination<Order>(),
);
```

Notice `{ state: type<{ items: T[] }>() }`: TypeScript enforces at **compile time** that any store using `withPagination()` already provides an `items` state slice.

---

### 🟡 Q14. How do memoized selectors (`createSelector`, `createFeature`) work in NgRx Store vs `withComputed` in SignalStore?

**Answer:**
Both avoid unnecessary recalculations, but they track dependencies differently:

| Aspect | NgRx Store `createSelector` | SignalStore `withComputed` |
|---|---|---|
| **Memoization Cache** | Caches the **last** input arguments & result (cache size = 1 by default) | Angular Signals dependency graph (push-pull dirty marking + memoization) |
| **Input Tracking** | Static — declared upfront as arguments to `createSelector(s1, s2, projector)` | **Dynamic** — tracks only signals actually read during the last execution |
| **Parameterized Queries** | Factory selector `selectById(id)` creates a new selector instance per call (beware cache thrashing if shared!) | `computed()` inside a component or `withMethods` helper returning a `computed()` |
| **Granularity** | Runs projector whenever any input selector reference changes | Only re-evaluates when a read signal's value fails `Object.is` (or custom `equal`) |
| **Boilerplate** | `createFeature` auto-generates top-level selectors; derived ones use `createSelector` | Inline `computed(() => ...)` directly inside `withComputed` |

```typescript
// Classic NgRx: createSelector
const selectActiveUsers = createSelector(
  selectUsers,
  selectSearchQuery,
  (users, query) => users.filter((u) => u.active && u.name.includes(query)),
);

// SignalStore: dynamic tracking inside withComputed
withComputed(({ users, query, showAll }) => ({
  visibleUsers: computed(() => {
    // If showAll() is true, `query()` is NOT even tracked as a dependency!
    if (showAll()) return users();
    return users().filter((u) => u.active && u.name.includes(query()));
  }),
}));
```

---

### 🟡 Q15. What is Server State vs Client State, and why shouldn't everything live in a global store?

**Answer:**
They have completely different owners and lifecycles, which is why you shouldn't manage them the same way:

- **Client State** is **owned by the browser**, synchronous, always up to date, and only changes when the user or app changes it (e.g., sidebar collapsed, selected rows, dark mode, draft wizard form).
- **Server State** is **owned by a remote backend**, asynchronous, shared with other users, and **can become stale the moment it arrives**. It requires caching, deduplication, background revalidation, pagination, retries, and cache invalidation.

**Why stuffing all API data into a manual global store hurts:**
1. You end up hand-rolling a fragile cache (`isLoading`, `isLoaded`, `lastFetchedAt`, `error`, deduplication flags) for every single endpoint.
2. Stale data accumulates in memory across routes the user already left.
3. Mutations require manually keeping multiple normalized/denormalized slices in sync.

**Modern approach:**
- Use **server-state tools** (`httpResource` in Angular 19.2+, or `@tanstack/angular-query-experimental`) for remote data fetching, caching, and invalidation.
- Keep **NgRx SignalStore / NgRx Store** focused on **client state**, complex cross-component workflows, optimistic UI coordination, and domain state that genuinely outlives a single API query.

```typescript
// Angular 19.2+ httpResource: declarative server state without manual store boilerplate
readonly userId = input.required<string>();
readonly userResource = httpResource<User>(() => `/api/users/${this.userId()}`);
// Exposes: userResource.value(), userResource.isLoading(), userResource.error(), userResource.reload()
```

---

### 🟡 Q16. What is Action Hygiene in NgRx, and why should actions model events rather than setters?

**Answer:**
**Action Hygiene** (coined by Mike Ryan) means treating actions as **unique historical events** describing *what happened* in the application — **never** as generic imperative setters or commands.

| ❌ Bad (Command / Setter) | ✅ Good (Unique Event) |
|---|---|
| `setUsers({ users })` | `[Users API] Load Users Success` |
| `setLoading({ loading: true })` | `[Users Page] Opened` |
| `updateFilter({ query })` | `[Users Filter Bar] Search Query Changed` |

**Why it matters:**
1. **Single source, multiple reactions:** One event (`[Checkout Page] Order Submitted`) can simultaneously update `CartReducer`, `OrdersReducer`, `AnalyticsEffect`, and `ToastEffect` without the component knowing about any of them.
2. **Traceability in DevTools:** Seeing `[Users Page] Opened` vs `[Users Header] Refresh Clicked` immediately tells you *where* and *why* a state change happened.
3. **Avoid action reuse:** Never reuse the same action across two different screens — if one screen's behavior diverges later, you have to untangle both.

*(Note: This exact same philosophy carries over into `@ngrx/signals/events` with `eventGroup`!)*

---

### 🟡 Q17. How do you manage normalized collections in NgRx SignalStore using `@ngrx/signals/entities`?

**Answer:**
`@ngrx/signals/entities` brings normalized entity management directly into SignalStore with zero adapter boilerplate. `withEntities<T>()` adds `entityMap`, `ids`, and `entities` signals automatically, and provides pure updater functions (`setAllEntities`, `addEntity`, `updateEntity`, `removeEntity`, `upsertEntities`) that plug straight into `patchState`.

It also supports **named entity collections** (`entityConfig`) so a single store can hold multiple entity types (e.g., `users` and `roles`) without naming collisions.

```typescript
import { inject } from '@angular/core';
import { patchState, signalStore, type, withMethods } from '@ngrx/signals';
import {
  addEntity,
  entityConfig,
  removeEntity,
  setAllEntities,
  updateEntity,
  withEntities,
} from '@ngrx/signals/entities';

interface Todo {
  id: string;
  title: string;
  completed: boolean;
}

// Basic entity store
export const TodoStore = signalStore(
  { providedIn: 'root' },
  withEntities<Todo>(), // adds: ids(), entityMap(), entities()
  withMethods((store) => ({
    loadAll(todos: Todo[]): void {
      patchState(store, setAllEntities(todos));
    },
    add(todo: Todo): void {
      patchState(store, addEntity(todo));
    },
    toggle(id: string): void {
      patchState(
        store,
        updateEntity({
          id,
          changes: (todo) => ({ completed: !todo.completed }),
        }),
      );
    },
    remove(id: string): void {
      patchState(store, removeEntity(id));
    },
  })),
);

// Named entity collection (custom id key + prefix)
const userConfig = entityConfig({
  entity: type<User>(),
  collection: 'user',
  selectId: (user) => user.uuid,
});

export const TeamStore = signalStore(
  withEntities(userConfig), // adds: userIds(), userEntityMap(), userEntities()
  withMethods((store) => ({
    setUsers(users: User[]): void {
      patchState(store, setAllEntities(users, userConfig));
    },
  })),
);
```

---

### 🟡 Q18. How do you test NgRx Store (reducers, selectors, effects) and NgRx SignalStore?

**Answer:**
Classic NgRx splits testing across pure functions and mock providers, while SignalStore tests just like any regular Angular service.

**1. Classic NgRx Store:**
- **Reducers & Selectors:** Pure functions — test directly with plain unit tests (no `TestBed` needed). Use `selector.projector(...)` to unit-test derived selectors in isolation.
- **Effects:** Use `provideMockActions(() => actions$)` and test emitted actions with `firstValueFrom` or RxJS marble testing (`TestScheduler`).
- **Components:** Use `provideMockStore({ initialState, selectors: [...] })` and spy on `store.dispatch`.

**2. NgRx SignalStore:**
Because a `SignalStore` is just a regular Angular injectable class, testing is much simpler — inject it via `TestBed.inject(MyStore)` with mocked APIs, call its methods, and check the signal values directly:

```typescript
import { TestBed } from '@angular/core/testing';
import { of } from 'rxjs';
import { BooksStore } from './books.store';
import { BooksApiService } from './books-api.service';

describe('BooksStore', () => {
  it('loads books and updates filteredBooks computed signal', async () => {
    const apiMock = {
      getAllPromise: jasmine.createSpy().and.resolveTo([
        { id: '1', title: 'Angular Signals' },
        { id: '2', title: 'RxJS Deep Dive' },
      ]),
    };

    TestBed.configureTestingModule({
      providers: [
        BooksStore,
        { provide: BooksApiService, useValue: apiMock },
      ],
    });

    const store = TestBed.inject(BooksStore);
    await store.loadAll();

    expect(store.booksCount()).toBe(2);

    store.updateQuery('signal');
    expect(store.filteredBooks().map((b) => b.id)).toEqual(['1']);
  });
});
```

**Tip for testing `withProtectedState: true` stores:** Test through the store's public methods (black-box) rather than patching internal state directly. For custom `signalStoreFeature` units, create a minimal test store `signalStore(withCallState())` inside the spec.

---

### 🔴 Q19. How do you implement normalized state with `@ngrx/entity` (and when should you normalize)?

**Answer:**
**Normalized state** stores collections like a relational database table — a flat dictionary keyed by ID plus an ordered `ids` array (`{ ids: string[], entities: Record<string, T> }`) — instead of deeply nested arrays.

**Benefits:**
- **O(1) lookups, updates, and deletes** by ID (vs. O(n) array scans).
- **Single source of truth** — updating a `User` updates it everywhere it's referenced by `userId` (no stale copies nested inside `orders` or `comments`).
- **Optional automatic sorting** via `sortComparer`.

```typescript
import { createEntityAdapter, EntityAdapter, EntityState } from '@ngrx/entity';
import { createFeature, createReducer, createSelector, on } from '@ngrx/store';

export interface UsersState extends EntityState<User> {
  loading: boolean;
  selectedId: string | null;
}

export const usersAdapter: EntityAdapter<User> = createEntityAdapter<User>({
  selectId: (user) => user.id,
  sortComparer: (a, b) => a.name.localeCompare(b.name),
});

const initialState: UsersState = usersAdapter.getInitialState({
  loading: false,
  selectedId: null,
});

export const usersFeature = createFeature({
  name: 'users',
  reducer: createReducer(
    initialState,
    on(UsersActions.loadSuccess, (state, { users }) =>
      usersAdapter.setAll(users, { ...state, loading: false }),
    ),
    on(UsersActions.addUser, (state, { user }) => usersAdapter.addOne(user, state)),
    on(UsersActions.updateUser, (state, { update }) => usersAdapter.updateOne(update, state)),
    on(UsersActions.deleteUser, (state, { id }) => usersAdapter.removeOne(id, state)),
  ),
  extraSelectors: ({ selectUsersState, selectSelectedId }) => {
    const { selectAll, selectEntities, selectIds, selectTotal } =
      usersAdapter.getSelectors(selectUsersState);

    const selectSelectedUser = createSelector(
      selectEntities,
      selectSelectedId,
      (entities, id) => (id ? entities[id] ?? null : null),
    );

    return { selectAll, selectEntities, selectIds, selectTotal, selectSelectedUser };
  },
});
```

**When NOT to normalize:** Small, flat, read-only lists (e.g., dropdown options, static menus, or a 10-item feed with no individual mutations or cross-references) don't benefit from normalization — a plain array is simpler and faster to read.

---

### 🔴 Q20. How does the NgRx SignalStore Events plugin (`@ngrx/signals/events`) enable decoupled, event-driven architecture?

**Answer:**
Standard SignalStore uses **direct method calls** (`store.loadBooks()`). That's great for local or feature stores, but in large apps it can create **tight coupling**: one component ends up injecting 3 stores and calling 3 methods, or Store A injects Store B (risking circular dependencies).

The **`@ngrx/signals/events`** plugin brings Flux/Redux event-driven decoupling directly into SignalStore:
- **`eventGroup`** — Declares typed events (`type<T>()`).
- **`injectDispatch()`** — Dispatches events from components without knowing *which* stores react to them.
- **`withReducer` + `on()`** — Pure synchronous state transitions reacting to events.
- **`withEffects` + `Events`** — RxJS side effects listening to `events.on(...)` and emitting follow-up events.

```typescript
import { inject } from '@angular/core';
import { signalStore, type, withState } from '@ngrx/signals';
import {
  Events,
  eventGroup,
  injectDispatch,
  on,
  withEffects,
  withReducer,
} from '@ngrx/signals/events';
import { exhaustMap } from 'rxjs';
import { mapResponse } from '@ngrx/operators';

// 1. Define Events
export const usersPageEvents = eventGroup({
  source: 'Users Page',
  events: {
    opened: type<void>(),
    refreshed: type<void>(),
  },
});

export const usersApiEvents = eventGroup({
  source: 'Users API',
  events: {
    loadedSuccess: type<User[]>(),
    loadedFailure: type<string>(),
  },
});

// 2. React to events in one (or multiple!) SignalStores
export const UsersStore = signalStore(
  { providedIn: 'root' },
  withState({ users: [] as User[], loading: false, error: null as string | null }),
  withReducer(
    on(usersPageEvents.opened, usersPageEvents.refreshed, () => ({
      loading: true,
      error: null,
    })),
    on(usersApiEvents.loadedSuccess, ({ payload: users }) => ({
      users,
      loading: false,
    })),
    on(usersApiEvents.loadedFailure, ({ payload: error }) => ({
      error,
      loading: false,
    })),
  ),
  withEffects((store, events = inject(Events), api = inject(UserApiService)) => ({
    loadUsers$: events
      .on(usersPageEvents.opened, usersPageEvents.refreshed)
      .pipe(
        exhaustMap(() =>
          api.getAll().pipe(
            mapResponse({
              next: (users) => usersApiEvents.loadedSuccess(users),
              error: (err: Error) => usersApiEvents.loadedFailure(err.message),
            }),
          ),
        ),
      ),
  })),
);

// 3. Component dispatches events without knowing which stores react
@Component({ /* ... */ })
export class UsersPageComponent {
  private readonly dispatch = injectDispatch(usersPageEvents);
  readonly store = inject(UsersStore);

  ngOnInit(): void {
    this.dispatch.opened();
  }
}
```

**When to use it:** When multiple stores must react to the same business event (e.g., `authEvents.loggedOut` clearing `CartStore`, `OrdersStore`, and `NotificationsStore` simultaneously) without any store injecting another.

---

### 🔴 Q21. How do you implement optimistic updates with rollback and prevent race conditions?

**Answer:**
An **optimistic update** updates the UI immediately *before* the server responds (making toggles, likes, and drag-and-drop feel instant), then **rolls back** cleanly if the HTTP request fails.

**Two traps interviewers look for:**
1. **Stale snapshot rollback:** If you blindly restore the entire old array on failure, you wipe out *other* updates that succeeded in the meantime. Roll back only the **specific item** that failed (or reconcile by ID).
2. **Out-of-order responses (race conditions):** Clicking a like button rapidly (`like` → `unlike`) can return responses out of order unless you serialize per item (`concatMap` / `groupBy` + `switchMap`) or drop stale responses with a version/request token.

```typescript
import { inject } from '@angular/core';
import { concatMap, pipe, tap } from 'rxjs';
import { patchState, signalStore, withMethods } from '@ngrx/signals';
import { updateEntity, withEntities } from '@ngrx/signals/entities';
import { rxMethod } from '@ngrx/signals/rxjs-interop';
import { tapResponse } from '@ngrx/operators';

interface Task {
  id: string;
  title: string;
  done: boolean;
}

export const TasksStore = signalStore(
  withEntities<Task>(),
  withMethods((store, api = inject(TaskApiService), toast = inject(ToastService)) => ({
    toggleTask: rxMethod<string>(
      pipe(
        // concatMap queues rapid clicks in order instead of racing
        concatMap((id) => {
          const previous = store.entityMap()[id];
          if (!previous) return [];

          const nextDone = !previous.done;

          // 1. Optimistic UI update immediately
          patchState(store, updateEntity({ id, changes: { done: nextDone } }));

          // 2. Persist to server, rolling back ONLY this item's field on error
          return api.updateTask(id, { done: nextDone }).pipe(
            tapResponse({
              next: (serverTask) =>
                patchState(store, updateEntity({ id, changes: serverTask })),
              error: () => {
                patchState(store, updateEntity({ id, changes: { done: previous.done } }));
                toast.error('Could not update task. Changes reverted.');
              },
            }),
          );
        }),
      ),
    ),
  })),
);
```

---

### 🔴 Q22. How do you choose between `switchMap`, `concatMap`, `exhaustMap`, and `mergeMap` in Effects and `rxMethod`?

**Answer:**
Choosing the wrong flattening operator in an Effect or `rxMethod` is one of the most common sources of production bugs (dropped writes, duplicate payments, stale UI).

| Operator | Concurrency Strategy | State Management Use Case | Danger If Misused |
|---|---|---|---|
| **`switchMap`** | **Cancels** previous in-flight request | **Read / Search / Route load** (latest query/filter wins) | **Never use for mutations (POST/PUT/DELETE)** — canceling the HTTP request in the browser doesn't guarantee the server didn't already save it! |
| **`concatMap`** | **Queues** requests sequentially in order | **Ordered writes** (step-by-step saves, toggling a checkbox, drag-and-drop reorder) | Can feel sluggish if many independent items queue behind one slow request |
| **`exhaustMap`** | **Ignores** new triggers while one is in flight | **Submit / Payment / Login / Refresh button** (prevents double-submit) | Drops legitimate updates if the user changed inputs while a request was pending |
| **`mergeMap`** | Runs all requests **in parallel** | **Independent mutations** (deleting multiple distinct items by ID, uploading multiple files) | Out-of-order responses can overwrite newer state if mutations target the *same* entity |

**Pro tip for per-entity concurrency:** If users can toggle *different* rows in parallel without blocking each other, but rapid clicks on the *same* row must be ordered, combine `groupBy((item) => item.id)` with `mergeMap((group$) => group$.pipe(concatMap(...)))`.

---

### 🔴 Q23. How do you handle state persistence, SSR hydration (`TransferState`), and cross-tab synchronization?

**Answer:**
All three come down to keeping client state in sync across page reloads, server-to-browser handoffs, and multiple open tabs:

**1. State Persistence (`localStorage` / `sessionStorage`):**
- Persist **only** small, non-sensitive client preferences (theme, layout, draft filters, cart ID) — never secrets/JWTs or huge API caches.
- Always **version** persisted payloads (`{ version: 2, data: ... }`) and validate/migrate on load so schema changes don't crash returning users.
- In SignalStore, wrap persistence in a reusable `withStorageSync(key)` feature using `effect()` + `isPlatformBrowser(platformId)` (safe for SSR!).

**2. SSR Hydration (`TransferState`):**
During Angular SSR, if a store fetches data on the server and re-fetches it on the browser, users get a double API call and UI flicker.
- For standard `HttpClient` GET calls, Angular's `withHttpTransferCacheOptions()` caches responses automatically.
- For custom store state computed on the server, serialize it into `TransferState` on the server and read/remove it on the client in `onInit`:

```typescript
const STATE_KEY = makeStateKey<AppConfig>('APP_CONFIG');

withHooks({
  onInit(store) {
    const transferState = inject(TransferState);
    const platformId = inject(PLATFORM_ID);

    if (isPlatformBrowser(platformId) && transferState.hasKey(STATE_KEY)) {
      const hydrated = transferState.get(STATE_KEY, null);
      transferState.remove(STATE_KEY);
      if (hydrated) patchState(store, { config: hydrated });
      return;
    }

    // Otherwise fetch; on the server, store result in transferState.set(STATE_KEY, data)
  },
});
```

**3. Cross-Tab Synchronization:**
When a user logs out or updates their cart in Tab A, Tab B should react immediately:
- **`BroadcastChannel('app-state')`**: Clean, modern pub/sub between same-origin tabs (supports structured clone, works even without touching `localStorage`).
- **`window.addEventListener('storage', ...)`**: Fires in *other* tabs whenever `localStorage` changes (great fallback paired with storage persistence).

---

### 🔴 Q24. How do you design state architecture for a large enterprise / Nx monorepo (Facades, feature boundaries, cross-feature communication)?

**Answer:**
In a multi-team Nx monorepo (e.g., `libs/orders/feature`, `libs/orders/data-access`, `libs/orders/ui`), state architecture is about **boundaries and ownership**:

```text
libs/
├── shared/
│   ├── auth/data-access/      ← Root AuthStore + public auth events
│   └── ui/                    ← Pure presentational components (zero store imports!)
├── orders/
│   ├── feature-list/          ← Smart components; injects OrdersStore / Facade
│   ├── data-access/           ← OrdersStore, API service, DTO→Domain mappers
│   └── ui/                    ← Dumb components (input() / output() only)
```

**Key architectural rules:**
1. **Enforce boundaries with `@nx/enforce-module-boundaries`:**
   - `type:ui` libraries **can't** import `type:data-access` (keeps UI components reusable and store-agnostic).
   - `scope:orders` can't import internal state from `scope:billing` — cross-domain communication goes through **public contracts** (shared events or explicit `data-access` public APIs).
2. **Smart vs. Dumb (Container vs. Presentational) split:** Only smart/feature components inject stores. Presentational components receive signals via `input()` and emit via `output()`.
3. **Facade Pattern — when to use it and when to skip it:**
   - **Useful** with classic NgRx Store to shield components from action/selector boilerplate or during a migration from NgRx Store → SignalStore.
   - **Often redundant** with SignalStore because a `SignalStore` *already is* a clean, encapsulated facade (unless you need to aggregate multiple stores behind one domain API).
4. **Cross-feature coordination:** Prefer **event-driven decoupling** (`@ngrx/signals/events` or NgRx Actions) over injecting Store B directly into Store A, which creates tangled dependency graphs.

---

### 🔴 Q25. What are Meta-Reducers, Runtime Checks, and DevTools integration in NgRx Store vs SignalStore?

**Answer:**
Classic NgRx gives you built-in middleware, dev-mode safety checks, and Redux DevTools out of the box, while SignalStore stays minimal and relies on plugins plus Angular DevTools.

**1. Classic NgRx Store:**
- **Meta-Reducers** are wrapper functions around the root reducer (`(reducer) => (state, action) => nextState`) — great for app-wide hooks like **clearing all state on logout**, logging, or rehydrating from `localStorage`.
- **Runtime Checks** (enabled by default in dev mode) catch subtle bugs immediately:
  - `strictStateImmutability` & `strictActionImmutability` (throws if state/action is mutated)
  - `strictStateSerializability` & `strictActionSerializability` (warns against storing `Date`, `Map`, class instances, or functions in the store)
  - `strictActionWithinNgZone` & `strictActionTypeUniqueness`
- **DevTools:** `@ngrx/store-devtools` (`provideStoreDevtools({ maxAge: 25, logOnly: !isDevMode() })`) gives full action log, state diffing, and time-travel debugging.

```typescript
// Classic NgRx Meta-Reducer: reset entire store on logout
export function clearStateOnLogout(reducer: ActionReducer<AppState>): ActionReducer<AppState> {
  return (state, action) => {
    if (action.type === AuthActions.logout.type) {
      return reducer(undefined, action); // resets every slice to initialState
    }
    return reducer(state, action);
  };
}
```

**2. NgRx SignalStore:**
- SignalStore doesn't ship built-in Redux DevTools in `@ngrx/signals` core (to stay tiny and tree-shakable), but you can add Redux DevTools per store with **`withDevtools('books')`** from `@angular-architects/ngrx-toolkit` (or write a small custom `signalStoreFeature` using `watchState(store, ...)`).
- Immutability is encouraged via `protectedState: true` and `patchState`, and Angular DevTools' **Signal Graph** lets you inspect live signal dependencies and recomputations visually.

---

### 🔴 Q26. What are the most common state management anti-patterns and performance pitfalls in Angular apps?

**Answer:**
Most state bugs and slowdowns in Angular apps come from putting state in the wrong scope, mutating it in place, or misusing RxJS operators:

| Anti-Pattern | Why It Hurts | Fix |
|---|---|---|
| **1. Putting everything in the global store** | Bloats root bundle, leaks stale feature state across navigations, slows down every action | Keep UI state local (`signal`), server cache in `httpResource`/Query, and scope feature stores to routes |
| **2. Storing derived state** | Sync bugs when one source changes and a manual flag isn't updated | Compute dynamically with `computed()` or `createSelector` |
| **3. Using `effect()` to sync state to another signal** | Causes extra change detection passes, glitchy intermediate states, and infinite loops | Use `computed()` for read-only derived values or `linkedSignal()` / `withLinkedState` for resettable state |
| **4. Using `switchMap` for HTTP mutations** | Cancels client subscription while backend still processes the write — leading to silent data loss or state drift | Use `concatMap` (ordered), `exhaustMap` (prevent double-submit), or `mergeMap` (parallel independent writes) |
| **5. Catching errors on the outer Effect / `rxMethod` stream** | Completing or erroring the outer stream permanently kills the effect for the rest of the session | Always handle errors inside the inner pipe (`catchError` / `tapResponse`) |
| **6. Mutating objects inside a Signal / Store** | `Object.is(prev, next)` returns `true` — UI and `computed()` never update | Always produce new references (`patchState`, spread, `map`/`filter`, or Immer for deeply nested updates) |
| **7. Fat God Stores** | One 1,500-line store owning unrelated domains becomes a merge-conflict magnet and violates SRP | Split by domain feature and compose shared behavior with `signalStoreFeature` |
| **8. Subscribing in Effects/Components without cleanup** | Memory leaks and duplicate handlers firing on every navigation | Use `rxMethod`, `takeUntilDestroyed()`, `toSignal()`, or route-scoped stores with `onDestroy` |
