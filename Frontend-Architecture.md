# 🚀 Frontend Architecture Interview Preparation Guide
> 🟢 Easy | 🟡 Medium | 🔴 Advanced
> ⬜ Not Reviewed | ✅ Reviewed

Practical frontend and Angular architecture questions — covering codebase organization, Smart/Dumb components, Facades, rendering patterns (CSR, SSR, SSG, ISR, Islands), monorepos & module boundaries (Nx, Feature-Sliced Design), Micro-Frontends (Module Federation & Native Federation), BFF & API layers, Design Systems, security, resilience, real-time & offline-first apps, observability, legacy migrations, and system design.

---

## Table of Contents

### 🟢 Easy (8)

- [🟢 Q1 - What is frontend architecture, and what problems does good architecture solve?](#-q1-what-is-frontend-architecture-and-what-problems-does-good-architecture-solve)
- [🟢 Q2 - What is the difference between organizing a codebase by technical type vs. by feature/domain?](#-q2-what-is-the-difference-between-organizing-a-codebase-by-technical-type-vs-by-featuredomain)
- [🟢 Q3 - What is the Smart (Container) vs. Dumb (Presentational) component pattern, and how does it hold up with modern Signals/Hooks?](#-q3-what-is-the-smart-container-vs-dumb-presentational-component-pattern-and-how-does-it-hold-up-with-modern-signalshooks)
- [🟢 Q4 - What is the difference between SPA (CSR), MPA, SSR, SSG, and ISR?](#-q4-what-is-the-difference-between-spa-csr-mpa-ssr-ssg-and-isr)
- [🟢 Q5 - What is Separation of Concerns in frontend apps (UI, state, API/data access, domain logic)?](#-q5-what-is-separation-of-concerns-in-frontend-apps-ui-state-apidata-access-domain-logic)
- [🟢 Q6 - What is a Design System, and how do design tokens and component libraries work together?](#-q6-what-is-a-design-system-and-how-do-design-tokens-and-component-libraries-work-together)
- [🟢 Q7 - What is the difference between REST, GraphQL, and BFF (Backend for Frontend) from a frontend architecture perspective?](#-q7-what-is-the-difference-between-rest-graphql-and-bff-backend-for-frontend-from-a-frontend-architecture-perspective)
- [🟢 Q8 - What is the Frontend Testing Pyramid vs. Testing Trophy, and what should each layer test?](#-q8-what-is-the-frontend-testing-pyramid-vs-testing-trophy-and-what-should-each-layer-test)

### 🟡 Medium (10)

- [🟡 Q9 - What is the Facade pattern in frontend/Angular apps, and how do you avoid turning it into a "God Service"?](#-q9-what-is-the-facade-pattern-in-frontendangular-apps-and-how-do-you-avoid-turning-it-into-a-god-service)
- [🟡 Q10 - How do you structure a scalable monorepo (Nx / Turborepo) using library types (`feature`, `ui`, `data-access`, `util`) and enforced module boundaries?](#-q10-how-do-you-structure-a-scalable-monorepo-nx--turborepo-using-library-types-feature-ui-data-access-util-and-enforced-module-boundaries)
- [🟡 Q11 - What is Feature-Sliced Design (FSD), and how do its layers and import rules prevent spaghetti code?](#-q11-what-is-feature-sliced-design-fsd-and-how-do-its-layers-and-import-rules-prevent-spaghetti-code)
- [🟡 Q12 - What is Islands Architecture and Partial/Incremental Hydration, and when should you choose them over a traditional SPA?](#-q12-what-is-islands-architecture-and-partialincremental-hydration-and-when-should-you-choose-them-over-a-traditional-spa)
- [🟡 Q13 - How do you design a clean API & Data Access layer (DTOs vs. view models, interceptors, typed contracts, retries, and caching)?](#-q13-how-do-you-design-a-clean-api--data-access-layer-dtos-vs-view-models-interceptors-typed-contracts-retries-and-caching)
- [🟡 Q14 - How do you architect frontend security against XSS, CSRF, clickjacking, and supply-chain attacks (CSP, SRI, `HttpOnly` cookies)?](#-q14-how-do-you-architect-frontend-security-against-xss-csrf-clickjacking-and-supply-chain-attacks-csp-sri-httponly-cookies)
- [🟡 Q15 - How do you design error handling and resilience in a frontend app (error boundaries, fallbacks, chunk-load recovery, offline/retry)?](#-q15-how-do-you-design-error-handling-and-resilience-in-a-frontend-app-error-boundaries-fallbacks-chunk-load-recovery-offlineretry)
- [🟡 Q16 - How do Feature Flags, trunk-based development, and progressive rollouts work in frontend architecture?](#-q16-how-do-feature-flags-trunk-based-development-and-progressive-rollouts-work-in-frontend-architecture)
- [🟡 Q17 - How do you architect real-time features (WebSockets, SSE, short/long polling), and when do you pick each?](#-q17-how-do-you-architect-real-time-features-websockets-sse-shortlong-polling-and-when-do-you-pick-each)
- [🟡 Q18 - How do you design a multi-brand or white-label frontend (theming, CSS variables, design tokens, i18n/RTL, accessibility)?](#-q18-how-do-you-design-a-multi-brand-or-white-label-frontend-theming-css-variables-design-tokens-i18nrtl-accessibility)

### 🔴 Advanced (8)

- [🔴 Q19 - What are Micro-Frontends, when are they worth the complexity, and when should you stick to a Modular Monolith?](#-q19-what-are-micro-frontends-when-are-they-worth-the-complexity-and-when-should-you-stick-to-a-modular-monolith)
- [🔴 Q20 - How do Webpack Module Federation and Native Federation (esbuild/Vite) work, and how do you manage shared dependencies and version mismatches?](#-q20-how-do-webpack-module-federation-and-native-federation-esbuildvite-work-and-how-do-you-manage-shared-dependencies-and-version-mismatches)
- [🔴 Q21 - How do you handle routing, authentication, cross-app communication, and CSS isolation across Micro-Frontends?](#-q21-how-do-you-handle-routing-authentication-cross-app-communication-and-css-isolation-across-micro-frontends)
- [🔴 Q22 - How do you design an offline-first / PWA architecture (Service Workers, caching strategies, IndexedDB, Background Sync, conflict resolution)?](#-q22-how-do-you-design-an-offline-first--pwa-architecture-service-workers-caching-strategies-indexeddb-background-sync-conflict-resolution)
- [🔴 Q23 - How do you design frontend observability (structured logging, error tracking with source maps, RUM, distributed tracing)?](#-q23-how-do-you-design-frontend-observability-structured-logging-error-tracking-with-source-maps-rum-distributed-tracing)
- [🔴 Q24 - How do you plan a large-scale legacy frontend migration (Strangler Fig pattern, incremental rewrites, routing coexistence) without halting product delivery?](#-q24-how-do-you-plan-a-large-scale-legacy-frontend-migration-strangler-fig-pattern-incremental-rewrites-routing-coexistence-without-halting-product-delivery)
- [🔴 Q25 - How do you enforce architecture governance across multiple teams (ADRs, ESLint boundary rules, CI quality gates, bundle & performance budgets)?](#-q25-how-do-you-enforce-architecture-governance-across-multiple-teams-adrs-eslint-boundary-rules-ci-quality-gates-bundle--performance-budgets)
- [🔴 Q26 - How do you approach a Frontend System Design interview end to end (the RADIO framework + real-world example)?](#-q26-how-do-you-approach-a-frontend-system-design-interview-end-to-end-the-radio-framework--real-world-example)

---

## Interview Questions

### 🟢 Q1. What is frontend architecture, and what problems does good architecture solve?

> **Status:** ⬜ Not Reviewed

**Answer:**
**Frontend architecture** is the set of structural decisions that are hard to change later — how code is organized, how data flows, how pages are rendered, how teams share UI, and how the app is built, tested, secured, and deployed.

Good frontend architecture solves four everyday problems as an app grows:
1. **Change velocity:** Adding or modifying a feature shouldn't require touching 15 unrelated files or breaking another team's page.
2. **Team scalability:** Multiple developers (or squads) can work in parallel with clear ownership and minimal merge conflicts.
3. **Performance & reliability:** Fast load times, responsive interactions, graceful error handling, and predictable bundle sizes by default.
4. **Maintainability & onboarding:** A new engineer can open the repo, understand where code lives, and safely delete dead features.

**Rule of thumb:** Architecture is about **trade-offs**, not collecting buzzwords. A 3-person startup needs a clean modular monolith, not 8 micro-frontends.

---

### 🟢 Q2. What is the difference between organizing a codebase by technical type vs. by feature/domain?

> **Status:** ⬜ Not Reviewed

**Answer:**
Most small tutorials group files by **technical type** (`components/`, `services/`, `models/`, `guards/`). As soon as an app passes ~20–30 screens, that structure falls apart because one feature's files are scattered across five top-level folders.

```text
❌ By Technical Type (hard to scale)        ✅ By Feature / Domain (scales cleanly)
src/                                        src/
├── components/                             ├── features/
│   ├── cart-item.component.ts              │   ├── cart/
│   ├── checkout-form.component.ts          │   │   ├── cart-page.component.ts
│   └── user-profile.component.ts           │   │   ├── cart-item.component.ts
├── services/                               │   │   ├── cart.store.ts
│   ├── cart.service.ts                     │   │   └── cart.api.ts
│   └── user.service.ts                     │   └── checkout/
└── models/                                 │       └── ...
    ├── cart.model.ts                       └── shared/
    └── user.model.ts                           ├── ui/       (reusable buttons, modals)
                                                └── utils/    (date/currency formatters)
```

**Why feature/domain folders win:**
- **High cohesion:** Everything you need to change or delete a feature sits together in one folder.
- **Easy lazy loading:** Each feature folder maps naturally to a lazy-loaded route.
- **Clear ownership:** Squad A owns `features/checkout`, Squad B owns `features/catalog`.
- **Keep `shared/` strict:** Only move something to `shared/` when at least two features genuinely need it — otherwise `shared/` turns into a dumping ground.

---

### 🟢 Q3. What is the Smart (Container) vs. Dumb (Presentational) component pattern, and how does it hold up with modern Signals/Hooks?

> **Status:** ⬜ Not Reviewed

**Answer:**
The **Smart vs. Dumb** pattern splits components into two clear roles:

| | Smart (Container) Component | Dumb (Presentational) Component |
| --- | --- | --- |
| **Job** | Knows *how things work* (fetches data, talks to stores/services, handles routing) | Knows *how things look* (renders UI, emits user events) |
| **Dependencies** | Injects facades, stores, routers | Zero business/API services — inputs & outputs only |
| **Reusability** | Tied to one route or domain feature | Reusable anywhere (and trivial to preview in Storybook) |
| **Testing** | Needs mocked services/stores | Pure input → DOM / output tests |

```typescript
// ✅ Dumb (Presentational) component: pure inputs/outputs, no injected API services
@Component({
  selector: 'app-order-card',
  imports: [CurrencyPipe],
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <article>
      <h3>Order #{{ order().id }}</h3>
      <p>{{ order().total | currency }}</p>
      <button (click)="cancel.emit(order().id)">Cancel</button>
    </article>
  `,
})
export class OrderCardComponent {
  readonly order = input.required<Order>();
  readonly cancel = output<string>();
}
```

**How it holds up with modern Signals / Hooks:**
Signals and `inject()` make it *tempting* to inject stores into every leaf component. Avoid doing that for reusable UI components — it silently couples them to global state and makes them hard to reuse or test. Use smart containers at the page/section boundary to read signals from a store/facade, and pass plain values down to dumb UI components. (Only break the rule for deep, app-specific sub-trees where prop drilling becomes painful.)

---

### 🟢 Q4. What is the difference between SPA (CSR), MPA, SSR, SSG, and ISR?

> **Status:** ⬜ Not Reviewed

**Answer:**
These strategies decide **where and when HTML is built** and how navigation works:

```text
CSR:  Browser ─▶ Empty HTML ─▶ Download JS ─▶ Fetch API ─▶ Render
SSR:  Request ─▶ Server Renders HTML ─▶ Browser Paints ─▶ Hydrate JS
SSG:  Build Time ─▶ Pre-built HTML on CDN ─▶ Instant Paint ─▶ Hydrate
ISR:  Build/CDN ─▶ Serve Cached HTML ─▶ Revalidate in Background (TTL)
```

| Pattern | How it works | Pros | Cons | Best for |
| --- | --- | --- | --- | --- |
| **MPA** | Full HTML per navigation | Simple, great SEO, low JS | Full page reloads | Content sites, simple CRUD |
| **SPA / CSR** | Empty shell; browser renders via JS | Smooth UX, cheap static host | Slower LCP, weak SEO | Auth dashboards, SaaS |
| **SSR** | Server renders HTML per request + hydrate | Fast LCP, strong SEO, fresh data | Server cost, slower TTFB | Personalized pages, e-commerce |
| **SSG** | Pre-built HTML at deploy, served via CDN | Fastest TTFB/LCP, cheapest | Rebuild needed for updates | Blogs, docs, landing pages |
| **ISR** | Cached static HTML revalidated on TTL/webhook | SSG speed + fresh content | Cache invalidation complexity | Large catalogs, media sites |

**Modern reality:** Most serious frameworks (Angular SSR with `@angular/ssr` `RenderMode`, Next.js, Nuxt) let you **mix modes per route** — e.g., SSG for `/pricing`, SSR for `/products/:id`, and CSR for `/dashboard`.

---

### 🟢 Q5. What is Separation of Concerns in frontend apps (UI, state, API/data access, domain logic)?

> **Status:** ⬜ Not Reviewed

**Answer:**
**Separation of Concerns** means each layer has one clear responsibility instead of stuffing HTTP calls, business rules, data mapping, and DOM rendering inside one 800-line component.

```text
┌──────────────────────────────────────────────────────────┐
│  UI Layer (Components / Templates)                       │  Render data, capture user events
├──────────────────────────────────────────────────────────┤
│  State / Facade Layer (Stores, Signals)                  │  Hold UI/feature state, orchestrate flows
├──────────────────────────────────────────────────────────┤
│  Domain Logic (Pure TS functions / rules)                │  Pricing, validation, permissions (framework-free)
├──────────────────────────────────────────────────────────┤
│  Data Access Layer (API clients, DTO mappers, caching)   │  HTTP/GraphQL/WebSocket calls, error normalization
└──────────────────────────────────────────────────────────┘
```

**Why this pays off:**
- **Pure domain logic** (e.g., `calculateDiscount(cart, coupon)`) has zero framework imports — you can unit-test it in milliseconds and survive framework upgrades untouched.
- **Swapping a backend endpoint** only touches the Data Access layer, not 12 components.
- **Redesigning the UI** doesn't risk breaking business calculations or API contracts.

---

### 🟢 Q6. What is a Design System, and how do design tokens and component libraries work together?

> **Status:** ⬜ Not Reviewed

**Answer:**
A **Design System** is the single source of truth for how your product looks, behaves, and communicates — combining **design tokens**, **reusable UI components**, **accessibility rules**, and **usage guidelines**.

1. **Design Tokens:** Named, platform-agnostic variables for visual decisions (color, spacing, typography, radii, elevation), usually stored in JSON and compiled into CSS custom properties (`--color-surface-primary`, `--space-4`).
   - Use **semantic tokens** (`--color-text-danger`) instead of raw primitives (`--red-600`) in components so dark mode and rebranding work without touching component code.
2. **Component Library:** Reusable, accessible primitives (`Button`, `Dialog`, `Select`, `DataTable`) built on top of those tokens.
   - Modern teams often separate **headless behavior** (keyboard navigation, ARIA roles, focus trapping — e.g., Angular CDK, Radix UI) from **visual styling** so accessibility is never rebuilt from scratch.
3. **Distribution & Governance:** Shipped as a versioned package (in a monorepo or private npm registry) with SemVer, Storybook documentation, visual regression tests, and clear deprecation paths.

---

### 🟢 Q7. What is the difference between REST, GraphQL, and BFF (Backend for Frontend) from a frontend architecture perspective?

> **Status:** ⬜ Not Reviewed

**Answer:**
They solve different API ergonomics problems:

| Approach | How the frontend talks to it | Strengths | Watch-outs |
| --- | --- | --- | --- |
| **REST** | Resource-based URLs (`GET /orders/42`) | Simple, standard HTTP caching (CDN/browser), easy to debug | **Over-fetching** (huge payloads) or **under-fetching** (N+1 waterfall calls across endpoints) |
| **GraphQL** | Single endpoint; client declares exact fields needed | Eliminates over/under-fetching, strongly typed schema, great for complex nested graphs | Harder HTTP caching, query complexity/N+1 risk on the server, steeper tooling |
| **BFF (Backend for Frontend)** | A dedicated backend layer tailored to *one* client (e.g., Web BFF, Mobile BFF) | Aggregates multiple microservices into one screen-ready payload, hides internal service topology, handles auth cookies securely | Extra service to deploy, monitor, and keep from accumulating core business logic |

```text
Web Browser ──▶ Web BFF ──┬──▶ Users Service
                          ├──▶ Orders Service
                          └──▶ Inventory Service
```

**Interview tip:** BFF and REST/GraphQL aren't mutually exclusive — a Web BFF can expose REST *or* GraphQL to the browser while calling internal gRPC/REST microservices behind the scenes.

---

### 🟢 Q8. What is the Frontend Testing Pyramid vs. Testing Trophy, and what should each layer test?

> **Status:** ⬜ Not Reviewed

**Answer:**
Both models balance **confidence**, **speed**, and **maintenance cost**:

```text
   Testing Pyramid               Testing Trophy
         /\                           /  \
        /E2E\                        /E2E \
       /─────\                     ┌────────┐
      / Integ \                    │  Integ │ (biggest investment)
     /─────────\                   └────────┘
    /   Unit    \                   \ Unit /
   /─────────────\                 ┌────────┐
                                   │ Static │ (TS + ESLint)
                                   └────────┘
```

- **Testing Pyramid (classic):** Many fast unit tests at the bottom, fewer integration tests in the middle, very few slow E2E tests at the top.
- **Testing Trophy (modern frontend favorite, popularized by Kent C. Dodds):** Static analysis at the base, unit tests for pure logic, the **biggest investment in integration tests** (rendering real component trees with mocked network via MSW), and a thin layer of E2E tests (Playwright) for critical user journeys.

| Layer | Tools | What to test |
| --- | --- | --- |
| **Static Analysis** | TypeScript (`strict`), ESLint | Type mismatches, dead code, architectural import violations |
| **Unit Tests** | Vitest / Jest | Pure domain logic, pipes, reducers/selectors, complex utilities |
| **Integration Tests** | Testing Library / Angular TestBed + MSW | Component + store + template interactions as a user experiences them |
| **E2E Tests** | Playwright / Cypress | Critical money paths: login, checkout, core CRUD against a real backend/staging |

**Key rule:** Test **user-visible behavior** ("clicking Submit shows the confirmation banner"), not private implementation details ("`isSubmitting` became true"). Implementation-coupled tests break on every refactor and slow teams down.

---

### 🟡 Q9. What is the Facade pattern in frontend/Angular apps, and how do you avoid turning it into a "God Service"?

> **Status:** ⬜ Not Reviewed

**Answer:**
A **Facade** is a thin service that sits between UI components and complex state/data plumbing (NgRx Store, SignalStore, multiple HTTP services, WebSockets). Components talk only to the facade's clean, domain-oriented API.

```typescript
@Injectable() // Scoped to the Checkout route, not a giant global singleton
export class CheckoutFacade {
  private readonly store = inject(CheckoutStore);
  private readonly router = inject(Router);

  // Clean read-only signals for the UI
  readonly items = this.store.items;
  readonly total = this.store.total;
  readonly isSubmitting = this.store.isSubmitting;

  submitOrder(address: Address): void {
    this.store.submitOrder({
      address,
      onSuccess: (id) => this.router.navigate(['/orders', id]),
    });
  }
}
```

**Why it helps:** You can swap classic NgRx for SignalStore (or change API endpoints) behind the facade without rewriting components.

**How to avoid the "God Service" anti-pattern:**
1. **Scope facades by feature/use case** (`CheckoutFacade`, `CartFacade`), never one `AppFacade` for the entire application.
2. **Keep facades thin:** They coordinate calls and expose read-only state — they shouldn't contain complex domain calculations or raw `HttpClient` URL building.
3. **Skip the facade when it adds zero value:** If a feature already uses a clean `SignalStore` with simple methods and signals, wrapping it in a 1-to-1 pass-through facade is just boilerplate.

---

### 🟡 Q10. How do you structure a scalable monorepo (Nx / Turborepo) using library types (`feature`, `ui`, `data-access`, `util`) and enforced module boundaries?

> **Status:** ⬜ Not Reviewed

**Answer:**
In a large monorepo, folder conventions alone fail because deadlines make developers import whatever is closest. **Nx** solves this by splitting code into **domain-scoped libraries** and enforcing dependency rules in ESLint.

```text
apps/
  shop-web/                     # Thin shell: routing, global layout, providers
libs/
  orders/
    feature-order-list/         # scope:orders, type:feature (smart components, routes)
    ui-order-card/              # scope:orders, type:ui (dumb presentational components)
    data-access/                # scope:orders, type:data-access (stores, API services, models)
    util-pricing/               # scope:orders, type:util (pure functions, constants)
  shared/
    ui-design-system/           # scope:shared, type:ui
    util-dates/                 # scope:shared, type:util
```

**Allowed dependency rules (enforced via `@nx/enforce-module-boundaries`):**

```text
   ┌─────────┐
   │ feature │──────────┬──────────────┐
   └────┬────┘          ▼              ▼
        │          ┌─────────┐   ┌───────────┐
        ├─────────▶│   ui    │   │data-access│
        │          └────┬────┘   └─────┬─────┘
        │               │  (ui ✕ data-access)
        ▼               ▼              ▼
   ┌─────────────────────────────────────────┐
   │                  util                   │
   └─────────────────────────────────────────┘
```

- **By type (vertical):**
  - `feature` → can import `feature`, `ui`, `data-access`, `util`
  - `ui` → can import `ui`, `util` (never `data-access` or `feature`)
  - `data-access` → can import `data-access`, `util`
  - `util` → can import `util` only
- **By scope (horizontal):**
  - `scope:orders` → can import `scope:orders` and `scope:shared` (never reach directly into `scope:billing`'s internals unless exposed via a public API `index.ts`).

**Bonus monorepo benefit:** Because Nx/Turborepo understands the project graph, CI only lints, tests, and builds **affected** libraries (`nx affected -t test build`), keeping CI fast even with 100+ libraries.

---

### 🟡 Q11. What is Feature-Sliced Design (FSD), and how do its layers and import rules prevent spaghetti code?

> **Status:** ⬜ Not Reviewed

**Answer:**
**Feature-Sliced Design (FSD)** is a standardized architecture for organizing a single frontend app into strict **layers** (top-to-bottom), **slices** (business domains), and **segments** (`ui`, `model`, `api`, `lib`).

```text
src/
├── app/        # App bootstrap, global providers, routing, global styles
├── pages/      # Full screens composed of widgets and features
├── widgets/    # Independent UI blocks (Header, OrderSummaryPanel)
├── features/   # User interactions that deliver value (add-to-cart, filter-orders)
├── entities/   # Core business models & their minimal UI/data (user, product, order)
└── shared/     # Reusable UI kit, API client, utilities (zero business logic)
```

**Three strict rules that prevent spaghetti code:**

```text
  app       (bootstrap, router, providers)
   │
   ▼
  pages     (full screens)
   │
   ▼
  widgets   (composite UI blocks)
   │
   ▼
  features  [cart] ✕ [checkout]  (no sibling cross-imports)
   │
   ▼
  entities  (user, product, order)
   │
   ▼
  shared    (UI kit, API client, utils)
```

1. **Unidirectional layer imports:** A layer can **only** import from layers strictly **below** it (`pages` → `widgets` → `features` → `entities` → `shared`). A `shared` button can never import from `features/auth`.
2. **No cross-imports between sibling slices:** `features/cart` cannot import directly from `features/checkout`. Shared concepts either live lower in `entities/` or are composed higher up in `widgets/` or `pages/`.
3. **Public API rule:** Every slice exposes an `index.ts`; other slices can only import from that public entry point, never deep internal paths.

**When to use FSD:** Great for medium-to-large single-app codebases (React, Vue, or Angular) where you want strict structure without needing a full Nx multi-library setup.

---

### 🟡 Q12. What is Islands Architecture and Partial/Incremental Hydration, and when should you choose them over a traditional SPA?

> **Status:** ⬜ Not Reviewed

**Answer:**
In a classic SSR + SPA app, the browser gets HTML quickly, but still has to download, parse, and hydrate the **entire page's JavaScript** before anything becomes interactive — hurting INP on mobile devices.

- **Islands Architecture (e.g., Astro, Fresh):** Renders the whole page as zero-JS static HTML ("the ocean"), and ships JavaScript **only** for isolated interactive widgets ("islands" like a search bar, carousel, or cart drawer). Each island hydrates independently (on load, on idle, or when scrolled into view).
- **Partial / Incremental Hydration (e.g., Angular `@defer (hydrate on ...)` — enabled by default in `provideClientHydration()` as of Angular v22, or via `withIncrementalHydration()` in v19–21; React Server Components):** Keeps a single unified framework, renders HTML on the server, and skips hydrating off-screen or untouched sub-trees until a trigger fires (viewport, click, hover).

```text
┌────────────────────────────────────────────────────────┐
│  Static HTML Ocean (0 KB JS — header, copy, specs)     │
│  ┌──────────────────────┐  ┌────────────────────────┐  │
│  │ Island 1: Cart Btn   │  │ Island 2: Reviews      │  │
│  │ (hydrate on click)   │  │ (hydrate on viewport)  │  │
│  └──────────────────────┘  └────────────────────────┘  │
└────────────────────────────────────────────────────────┘
```

```html
<!-- Angular Incremental Hydration: SSR HTML renders immediately, JS loads & hydrates only when scrolled into view -->
@defer (hydrate on viewport) {
  <app-product-reviews [productId]="product().id" />
} @placeholder {
  <app-reviews-skeleton />
}
```

**When to choose them:**
- **Choose Islands / Incremental Hydration:** Content-heavy sites, e-commerce product pages, docs, and marketing portals where 80%+ of the page is read-only and Core Web Vitals directly drive SEO and conversion.
- **Stick to a standard SPA/CSR:** Highly interactive, auth-gated apps (Figma-like editors, internal admin consoles, trading terminals) where almost every pixel is stateful and SEO isn't needed.

---

### 🟡 Q13. How do you design a clean API & Data Access layer (DTOs vs. view models, interceptors, typed contracts, retries, and caching)?

> **Status:** ⬜ Not Reviewed

**Answer:**
Never scatter raw `fetch('/api/v1/orders')` calls or backend snake_case payloads across UI components. Centralize them in a dedicated **Data Access layer**:

1. **Typed API Contracts (Schema-First):** Generate TypeScript types (or clients) directly from OpenAPI/Swagger or GraphQL schemas in CI so backend breaking changes fail at compile time, not in production.
2. **DTOs vs. Domain/View Models (Anti-Corruption Layer):** Map raw backend DTOs into clean frontend models at the boundary. If the backend renames `cust_addr_line_1` to `street`, you fix one mapper function instead of 30 templates.
3. **Cross-Cutting Interceptors:** Handle auth headers, silent token refresh, correlation IDs, global error normalization, and transient retries (with exponential backoff for `502/503/504` on idempotent `GET` requests — never blindly retry `POST` payments!) in one place.
4. **Server-State Caching & Deduplication:** Use `httpResource` / TanStack Query / `shareReplay` so three widgets requesting `/me` on load fire **one** HTTP request, with clear `staleTime` and invalidation rules.

```typescript
// Mapper isolates the UI from backend quirks (snake_case, ISO strings, nullable fields)
export function mapOrderDto(dto: OrderDto): Order {
  return {
    id: dto.order_id,
    createdAt: new Date(dto.created_at),
    totalCents: dto.total_amount_cents ?? 0,
    status: dto.status,
  };
}
```

---

### 🟡 Q14. How do you architect frontend security against XSS, CSRF, clickjacking, and supply-chain attacks (CSP, SRI, `HttpOnly` cookies)?

> **Status:** ⬜ Not Reviewed

**Answer:**
Treat the browser as an **untrusted environment** — never rely on client-side checks for authorization, and design defense-in-depth at the architecture level:

| Threat | How it happens | Architectural defenses |
| --- | --- | --- |
| **XSS (Cross-Site Scripting)** | Attacker injects JS into your origin | Auto-escaping, DOMPurify, strict **CSP** (nonces, no `'unsafe-inline'`) |
| **Token Theft** | Injected script reads JWT from `localStorage` | **`HttpOnly; Secure; SameSite`** cookies via BFF |
| **CSRF** | Malicious site sends authenticated cross-origin requests | `SameSite=Lax/Strict`, `X-XSRF-TOKEN`, strict CORS |
| **Clickjacking** | Hidden `<iframe>` hijacks user clicks | `CSP: frame-ancestors 'none'` |
| **Supply-Chain / CDN** | Compromised npm package or CDN script | Lockfiles (`npm ci`), SCA scanning, **SRI** (`integrity`) |

---

### 🟡 Q15. How do you design error handling and resilience in a frontend app (error boundaries, fallbacks, chunk-load recovery, offline/retry)?

> **Status:** ⬜ Not Reviewed

**Answer:**
A failing widget or flaky 3G connection should **degrade gracefully**, not white-screen the whole application.

1. **Layered Error Handling:**
   - **Global handler (`ErrorHandler` in Angular / `window.onerror` + `unhandledrejection`):** Catches unexpected crashes, logs structured telemetry, and shows a friendly recovery UI.
   - **Localized Error Boundaries & `@defer @error`:** Wrap independent widgets so one failure shows a "Retry" card while the rest of the page stays up. Note that Angular `@defer @error` **only catches lazy chunk-load failures**; catching runtime render crashes requires **React Error Boundaries** or **Angular v22.2+ `@boundary` / `@error`**.
2. **Stale Chunk-Load Recovery (post-deploy bug):**
   - When you deploy a new build, users with an already-open tab may navigate to a lazy route whose old hashed chunk (`chunk-AB12.js`) no longer exists on the CDN, causing a `ChunkLoadError`.
   - **Fix:** Detect `ChunkLoadError` in the router error handler, guard against infinite loops with `sessionStorage`, and trigger a clean `window.location.reload()` to fetch the latest `index.html`.
3. **Network Resilience:**
   - Distinguish **user errors** (`400/422` → inline form feedback), **auth errors** (`401` → token refresh or login redirect), and **transient server/network errors** (`503`/offline → retry with exponential backoff + jitter, or show an offline banner).

---

### 🟡 Q16. How do Feature Flags, trunk-based development, and progressive rollouts work in frontend architecture?

> **Status:** ⬜ Not Reviewed

**Answer:**
**Feature flags** decouple **deployment** (pushing code to production) from **release** (turning a feature on for users).

**How they fit into frontend architecture:**
- **Trunk-Based Development:** Teams merge unfinished features behind a flag daily into `main`, eliminating painful long-lived feature branches and merge conflicts.
- **Progressive Rollouts & Kill Switches:** Enable a risky checkout rewrite for internal staff → 1% → 10% → 100% of users. If error rates spike in RUM, flip the flag off in seconds without a redeploy.
- **Clean Integration:** Read flags through a typed `FeatureFlagService` (backed by LaunchDarkly, Unleash, or your BFF) and use them at **coarse architectural seams** (route guards, lazy-loaded component swaps) rather than sprinkling `if (flag)` inside 40 small components.

**Common pitfalls to avoid:**
- **Flag debt:** Every temporary release flag needs an owner and an expiration date — clean up dead branches once rolled out to 100%.
- **Layout flicker:** Bootstrap critical flags before first paint (via SSR payload or initial config call) so the UI doesn't flash the old layout and jump to the new one.
- **Never hide security behind a client flag:** Anyone can inspect JS bundles or toggle client state; enforce permissions on the server.

---

### 🟡 Q17. How do you architect real-time features (WebSockets, SSE, short/long polling), and when do you pick each?

> **Status:** ⬜ Not Reviewed

**Answer:**
Pick the simplest transport that matches your data direction and scale:

| Pattern | Direction | Best for | Trade-offs |
| --- | --- | --- | --- |
| **Short Polling** | Client → Server (interval) | Low-frequency checks (job status every 30s) | Simplest to cache/scale; wastes bandwidth when idle |
| **Long Polling** | Client → Server (held open until event/timeout) | Near-real-time updates through strict proxies/firewalls where SSE/WS are blocked | Lower latency than short polling, standard HTTP; holds server connections open and re-establishes on every message |
| **SSE (Server-Sent Events)** | Server → Client (one-way HTTP stream) | Live notifications, stock tickers, **AI streaming responses** | Native auto-reconnect, works over HTTP/2, simpler than WebSockets; text-only, one-way |
| **WebSockets** | Full-duplex (two-way) | Chat, collaborative editors, multiplayer games, live auctions | Low latency, binary support; stateful servers, needs heartbeats, custom reconnect + backoff |

**Frontend architectural concerns for real-time apps:**
- **Throttle / batch UI updates:** If a stock feed pushes 100 messages/second, buffer them and flush to the UI once per animation frame (`requestAnimationFrame` or `auditTime(100)`) so you don't freeze the main thread.
- **Reconnect & resync:** On disconnect, reconnect with **exponential backoff + jitter** (to avoid thundering herds), and fetch missed events since `lastEventId` so state doesn't silently drift.
- **Centralize the connection:** Keep one shared socket service per app (or `SharedWorker` across tabs) instead of opening a new socket in every component.

---

### 🟡 Q18. How do you design a multi-brand or white-label frontend (theming, CSS variables, design tokens, i18n/RTL, accessibility)?

> **Status:** ⬜ Not Reviewed

**Answer:**
A white-label app serves multiple brands or tenants from **one codebase** without cloning repos or littering components with `if (brand === 'acme')`.

1. **Theming via Semantic CSS Custom Properties:**
   - Components reference only semantic tokens (`var(--color-primary)`, `var(--radius-button)`, `var(--font-heading)`).
   - Switching brands swaps a CSS theme file or sets `data-theme="brand-b"` on `<html>` — zero JS re-renders or component changes needed.
2. **Tenant Configuration at Runtime:**
   - Load a lightweight brand manifest (`logoUrl`, `brandName`, `enabledFeatures`, `locale`, `theme`) at bootstrap (or inject it via SSR/edge middleware) so **one build artifact** deploys to all tenants.
3. **i18n & RTL by Default:**
   - Never hardcode UI strings, date formats, or currency symbols — use `Intl.DateTimeFormat` / `Intl.NumberFormat` and externalized translation files.
   - Use **CSS Logical Properties** (`margin-inline-start`, `padding-inline-end`, `text-align: start`) instead of `left`/`right` so switching `<html dir="rtl">` for Arabic/Hebrew works automatically.
4. **Accessibility Built Into the Design System:**
   - Enforce contrast ratios per brand token palette in CI, keyboard navigation, and proper ARIA semantics inside shared primitives so every tenant stays WCAG AA compliant.

---

### 🔴 Q19. What are Micro-Frontends, when are they worth the complexity, and when should you stick to a Modular Monolith?

> **Status:** ⬜ Not Reviewed

**Answer:**
**Micro-Frontends (MFEs)** split a large web app into smaller, vertically sliced apps (owned by independent teams) that are built and **deployed independently**, then composed together in the browser (or on the server/edge).

```text
                ┌───────────────────────────┐
                │   Shell / Host App        │  (Global nav, auth, top-level router)
                └─────┬───────────────┬─────┘
                      │               │
        ┌─────────────▼─────┐   ┌─────▼─────────────┐
        │ Catalog Remote    │   │ Checkout Remote   │
        │ (Team A deploys)  │   │ (Team B deploys)  │
        └───────────────────┘   └───────────────────┘
```

**When Micro-Frontends are actually worth it:**
- **Organizational scale:** Multiple autonomous teams (often 30–50+ frontend engineers) tripping over each other's release schedules in a single deploy pipeline.
- **Independent deployment:** Team A must ship checkout fixes 5 times a day without waiting for Team B's regression suite.
- **Incremental legacy migration:** Coexisting an older Angular/React app alongside a modern stack during a multi-year rewrite.

**When to stick to a Modular Monolith (most companies!):**
- Small-to-medium teams (< 25 engineers) shipping on the same release cadence.
- MFEs introduce real costs: runtime overhead, shared dependency version headaches, harder E2E testing, duplicated bundles if misconfigured, and risk of building a **distributed monolith** (tightly coupled MFEs that still have to deploy together).
- **Rule of thumb:** Start with a **Modular Monolith** (Nx monorepo with strict library boundaries + lazy-loaded routes). Only split into MFEs when *team deployment friction* proves you need it.

---

### 🔴 Q20. How do Webpack Module Federation and Native Federation (esbuild/Vite) work, and how do you manage shared dependencies and version mismatches?

> **Status:** ⬜ Not Reviewed

**Answer:**
Both patterns enable **runtime composition**: a **Host (Shell)** dynamically loads exposed modules (routes or components) from independently deployed **Remotes** at runtime without rebuilding the host.

- **Webpack Module Federation:** Built into Webpack 5 (and evolved into Module Federation 2.0 with runtime plugins and TypeScript type generation). Remotes emit a `remoteEntry.js` manifest that the host loads dynamically.
- **Native Federation (popular in modern Angular with esbuild/Vite):** Bundler-agnostic implementation built on web standards — **ES Modules** and browser **Import Maps**. It works seamlessly with Angular's esbuild application builder without forcing you back onto Webpack.

**Managing shared dependencies (the #1 MFE pitfall):**
Frameworks like Angular (`@angular/core`, `@angular/router`, `rxjs`) or React **must** run as a single instance in memory — otherwise dependency injection, router state, or React hooks break.

```javascript
// Conceptual shared dependency config
shared: {
  '@angular/core':   { singleton: true, strictVersion: true, requiredVersion: '^19.0.0' },
  '@angular/router': { singleton: true, strictVersion: true, requiredVersion: '^19.0.0' },
  'rxjs':            { singleton: true, strictVersion: false, requiredVersion: '^7.8.0' },
}
```

- **`singleton: true`:** Guarantees only one copy is loaded at runtime (prevents duplicate bundles and broken DI/Context).
- **`strictVersion: true`:** Fails fast if a remote requires an incompatible major version instead of failing silently at runtime.
- **Version drift strategy:** Keep MFEs aligned on major framework versions (e.g., via a shared monorepo or renovate/automated upgrade policies), or if teams truly need different major versions/frameworks, isolate them via **Web Components** (Custom Elements) rather than sharing framework singletons.

---

### 🔴 Q21. How do you handle routing, authentication, cross-app communication, and CSS isolation across Micro-Frontends?

> **Status:** ⬜ Not Reviewed

**Answer:**
Getting these four boundaries right is what separates a clean MFE setup from a distributed monolith:

1. **Routing:**
   - The **Host (Shell)** owns top-level route prefixes (`/catalog/*`, `/checkout/*`) and lazy-loads the matching remote.
   - Each **Remote** owns its internal child routes (`/checkout/shipping`, `/checkout/payment`). Never let two MFEs fight over `window.history` independently.
2. **Authentication:**
   - The **Host** handles login/logout and session lifecycle (ideally via `HttpOnly` cookies shared across the same domain/BFF, so every remote's API calls are automatically authenticated without passing raw tokens around).
   - Pass lightweight, read-only user context (roles, user ID, locale) down to remotes via a small shared contract or host-provided token.
3. **Cross-MFE Communication:**
   - **Do NOT share a giant global Redux/NgRx store across MFEs** — that tightly couples every team's deployments.
   - Prefer **URL state** (query/route params) for navigation context, or a tiny, versioned **Custom Events / Pub-Sub event bus** (`window.dispatchEvent(new CustomEvent('cart:updated', { detail }))`) for loose notifications.
4. **CSS Isolation:**
   - Use framework view encapsulation (Angular Emulated/Shadow DOM), CSS Modules, or strict utility/class prefixes (`checkout-*`) so one team's global `.btn` rule never breaks another team's header.
   - Share visual consistency through a versioned **Design System** using CSS custom properties.

---

### 🔴 Q22. How do you design an offline-first / PWA architecture (Service Workers, caching strategies, IndexedDB, Background Sync, conflict resolution)?

> **Status:** ⬜ Not Reviewed

**Answer:**
An **offline-first** app treats network connectivity as an enhancement rather than a requirement — the UI loads instantly from local storage and syncs in the background.

1. **App Shell & Asset Caching (Service Worker):**

| Strategy | Behavior | Best for |
| --- | --- | --- |
| **Cache-First** | Serve cache immediately; fetch only on miss | Content-hashed JS/CSS bundles, fonts, icons |
| **Stale-While-Revalidate** | Serve cache instantly, refresh in background | Catalogs, user profile, semi-fresh API data |
| **Network-First** | Try network; fall back to cache offline | Account balance, latest feed, critical fresh data |

2. **Local Data Persistence (`IndexedDB`):** Store normalized records and an **outbox queue** of pending mutations in IndexedDB (async, large quota) — never `localStorage` (synchronous, ~5 MB cap).
3. **Background Sync:** Apply optimistic UI updates with a client **idempotency key** (UUID), then replay the outbox on `online` or via the **Background Sync API**.
4. **Conflict Resolution:** Pick up front — **Last-Write-Wins** (simplest), **Server-Side Merge** (field diff), **User Prompt**, or **CRDTs** (collaborative docs).

---

### 🔴 Q23. How do you design frontend observability (structured logging, error tracking with source maps, RUM, distributed tracing)?

> **Status:** ⬜ Not Reviewed

**Answer:**
Frontend code runs on thousands of devices and networks you don't control. Without observability, users silently abandon broken flows and you only hear about bugs from support tickets.

A complete frontend observability stack has **four pillars**:
1. **Error Tracking (Sentry, Datadog, Bugsnag):**
   - Capture unhandled exceptions, promise rejections, and caught boundary errors with context (release version, route, feature flags, user/session ID, breadcrumbs of recent clicks/API calls).
   - Upload **private source maps** in CI so minified stack traces resolve to exact TypeScript lines — never expose `.map` files publicly on your production CDN.
2. **Real User Monitoring (RUM):**
   - Collect field **Core Web Vitals** (LCP, INP, CLS, TTFB) segmented by route, device tier, and browser so you spot regressions on real mid-tier Android phones, not just your M4 MacBook.
3. **Distributed Tracing (Frontend → Backend):**
   - Attach W3C **`traceparent` / correlation ID** headers to outgoing API calls (OpenTelemetry Web SDK). When a checkout button takes 6 seconds, you can trace the exact click through the BFF, microservice, and slow SQL query in one waterfall.
4. **Actionable Alerts & Privacy:**
   - Alert on error-rate spikes per release (not single noisy errors from browser extensions), and **scrub PII** (emails, tokens, credit cards) before anything leaves the browser.

---

### 🔴 Q24. How do you plan a large-scale legacy frontend migration (Strangler Fig pattern, incremental rewrites, routing coexistence) without halting product delivery?

> **Status:** ⬜ Not Reviewed

**Answer:**
**Big-bang rewrites almost always fail** — they freeze product work for 12+ months, miss years of hidden edge cases, and fall behind the legacy app while it's still changing.

Use the **Strangler Fig pattern** to replace the old app piece by piece while shipping features:

```text
Browser ──▶ Edge Router / Proxy ──┬── /legacy/* ──▶ Old App (retiring)
                                  └── /orders/* ──▶ New App (growing)
```

1. **Draw the Seam (Route-Level or Widget-Level):**
   - **Route-level (easiest & cleanest):** Put a reverse proxy / edge router (Cloudflare, Nginx, CDN) in front. `/legacy/*` routes to the old app; `/orders/*` routes to the new app. Share auth cookies and a unified header/footer so the user barely notices the seam.
   - **Widget-level (when a single page must migrate gradually):** Mount new components inside the old page using Web Components (Angular Elements) or Module Federation.
2. **Establish Shared Foundations First:**
   - Align auth/session cookies, design tokens (so old and new pages look visually consistent), and analytics/observability before migrating business screens.
3. **Pick the Right First Vertical Slice:**
   - Choose a **medium-risk, high-value route** (not the trivial "About" page, and not the riskiest Checkout flow) to prove the pipeline, CI/CD, and patterns end to end.
4. **Stop the Bleeding:**
   - Enforce a rule: **all brand-new features go into the new architecture**; only critical bugfixes touch the legacy codebase. Track migration progress (% of routes/traffic migrated) and retire old code as soon as each slice hits 100%.

---

### 🔴 Q25. How do you enforce architecture governance across multiple teams (ADRs, ESLint boundary rules, CI quality gates, bundle & performance budgets)?

> **Status:** ⬜ Not Reviewed

**Answer:**
Documentation in a wiki gets ignored within two weeks. Good governance turns architectural rules into **automated guardrails** and **lightweight decision records**:

1. **ADRs (Architecture Decision Records):**
   - Short markdown files in the repo (`docs/adr/0012-use-signal-store.md`) capturing: *Context → Decision → Alternatives considered → Trade-offs*. Stops teams from re-debating the same decisions every 6 months.
2. **Automated Code Boundaries (Linting, not just PR nagging):**
   - Enforce module/layer import rules with `@nx/enforce-module-boundaries` or `eslint-plugin-boundaries` (or Sheriff in Angular). If a `ui` lib imports `data-access`, CI fails automatically.
3. **CI Quality & Performance Gates:**
   - Strict TypeScript (`strict: true`), unit/integration test suite, accessibility lint rules, **bundle size budgets** (`angular.json` budgets / PR bundle diff bot), and **Lighthouse CI** on key routes.
4. **Golden Paths & Generators:**
   - Provide CLI generators (`nx g @org/feature`) that scaffold new features with the right folders, tests, tags, and `OnPush`/Signals defaults — making the right architecture the *easiest* path for developers.
5. **Frontend Guild / RFC Process:**
   - Lightweight RFCs for cross-cutting changes (new state library, design system breaking change) so squads align without a slow ivory-tower committee.

---

### 🔴 Q26. How do you approach a Frontend System Design interview end to end (the RADIO framework + real-world example)?

> **Status:** ⬜ Not Reviewed

**Answer:**
In a 45-minute Frontend System Design interview (e.g., *"Design a real-time collaborative dashboard"* or *"Design an e-commerce catalog & checkout"*), interviewers test whether you **clarify requirements, structure trade-offs, and dive deep where it matters** — not whether you draw boxes fast.

Use the **RADIO** framework:

| Step | Time | What to cover |
| --- | --- | --- |
| **R — Requirements** | 5 min | Functional scope; non-functional: SEO, devices, scale, offline, a11y, i18n |
| **A — Architecture** | 10 min | CSR/SSR/ISR/Islands, client/BFF/CDN diagram, component tree, code-splitting |
| **D — Data Model** | 10 min | Client vs. server state, normalized entities, cursor pagination, optimistic UI |
| **I — Interface (API)** | 8 min | REST/GraphQL/SSE/WS contracts, payload shapes, retries, component props/events |
| **O — Optimizations** | 12 min | Virtualization, CWV (LCP/INP/CLS), batching, XSS/CSP, observability, a11y |

**Quick Example — "Design an Infinite Social Feed (like X/Instagram)":**
- **R:** Mobile-first, fast initial paint, smooth 60fps scrolling, likes/comments, offline read optional, a11y keyboard nav.
- **A:** SSR/streaming for initial top posts (fast LCP) + client hydration; CDN for media (AVIF/WebP + responsive `srcset`); BFF aggregating feed + author metadata.
- **D:** Normalized store (`postsById`, `usersById`, `feedIds[]`) so editing a user's avatar updates every post in O(1); **cursor-based pagination** (offset pagination breaks when new posts arrive at the top).
- **I:** `GET /feed?cursor=abc&limit=20`; `POST /posts/:id/like` with optimistic UI update + rollback on failure.
- **O:** Virtualized list (recycle DOM nodes so RAM doesn't grow forever), `IntersectionObserver` to prefetch the next page before reaching the bottom, image `aspect-ratio` to prevent CLS, and `fetchpriority="high"` on the first visible media card.
