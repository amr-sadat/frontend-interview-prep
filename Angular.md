# 🚀 Angular Interview Preparation Guide
> 🟢 Easy | 🟡 Medium | 🔴 Advanced
> ⬜ Not Reviewed | ✅ Reviewed

Angular interview questions with plain-English explanations and modern TypeScript examples — covering components, templates, signals, DI, routing, forms, zoneless change detection, Ivy, SSR/incremental hydration, design patterns, and large-scale architecture.

---

## Table of Contents

### 🟢 Easy (12)

- [🟢 Q1 - What is Angular, and what makes it an opinionated full-featured framework?](#-q1-what-is-angular-and-what-makes-it-an-opinionated-full-featured-framework)
- [🟢 Q2 - What is a component in Angular, and what are standalone components?](#-q2-what-is-a-component-in-angular-and-what-are-standalone-components)
- [🟢 Q3 - How do data binding and templates work in Angular?](#-q3-how-do-data-binding-and-templates-work-in-angular)
- [🟢 Q4 - How do built-in control flow (`@if`, `@for`, `@switch`) and legacy structural directives compare?](#-q4-how-do-built-in-control-flow-if-for-switch-and-legacy-structural-directives-compare)
- [🟢 Q5 - How do component inputs, outputs, and two-way binding (`input()`, `output()`, `model()`) work?](#-q5-how-do-component-inputs-outputs-and-two-way-binding-input-output-model-work)
- [🟢 Q6 - What are Angular lifecycle hooks and render callbacks (`afterNextRender`, `afterEveryRender`)?](#-q6-what-are-angular-lifecycle-hooks-and-render-callbacks-afternextrender-aftereveryrender)
- [🟢 Q7 - What are directives in Angular, and how do `hostDirectives` work?](#-q7-what-are-directives-in-angular-and-how-do-hostdirectives-work)
- [🟢 Q8 - What are pipes in Angular, and how do pure vs impure pipes differ?](#-q8-what-are-pipes-in-angular-and-how-do-pure-vs-impure-pipes-differ)
- [🟢 Q9 - How does View Encapsulation work (`Emulated`, `None`, `ShadowDom`)?](#-q9-how-does-view-encapsulation-work-emulated-none-shadowdom)
- [🟢 Q10 - What is the typical Angular project structure, and how do smart vs dumb components differ?](#-q10-what-is-the-typical-angular-project-structure-and-how-do-smart-vs-dumb-components-differ)
- [🟢 Q11 - How do services, the Singleton pattern, and `inject()` work in Angular?](#-q11-how-do-services-the-singleton-pattern-and-inject-work-in-angular)
- [🟢 Q12 - How do Template-Driven Forms, Reactive Forms, and Signal Forms compare?](#-q12-how-do-template-driven-forms-reactive-forms-and-signal-forms-compare)

### 🟡 Medium (14)

- [🟡 Q13 - How does Angular's DI hierarchy (`ElementInjector` vs `EnvironmentInjector`), modifiers, and `providers` vs `viewProviders` work?](#-q13-how-does-angulars-di-hierarchy-elementinjector-vs-environmentinjector-modifiers-and-providers-vs-viewproviders-work)
- [🟡 Q14 - How do `InjectionToken`, provider recipes (`useClass`, `useValue`, `useFactory`, `useExisting`), and `multi` providers work?](#-q14-how-do-injectiontoken-provider-recipes-useclass-usevalue-usefactory-useexisting-and-multi-providers-work)
- [🟡 Q15 - What are Angular Signals (`signal`, `computed`, `effect`), and when should you use `linkedSignal`?](#-q15-what-are-angular-signals-signal-computed-effect-and-when-should-you-use-linkedsignal)
- [🟡 Q16 - How do `toSignal()` and `toObservable()` bridge RxJS and Signals, and how do you prevent memory leaks?](#-q16-how-do-tosignal-and-toobservable-bridge-rxjs-and-signals-and-how-do-you-prevent-memory-leaks)
- [🟡 Q17 - How does Angular's Change Detection work (`Default` vs `OnPush`), and what triggers a check?](#-q17-how-does-angulars-change-detection-work-default-vs-onpush-and-what-triggers-a-check)
- [🟡 Q18 - What is the difference between `viewChild` and `contentChild`, and how does content projection (`<ng-content>`) work?](#-q18-what-is-the-difference-between-viewchild-and-contentchild-and-how-does-content-projection-ng-content-work)
- [🟡 Q19 - How does Angular Router handle lazy loading (`loadComponent`, `loadChildren`), preloading, and input binding?](#-q19-how-does-angular-router-handle-lazy-loading-loadcomponent-loadchildren-preloading-and-input-binding)
- [🟡 Q20 - How do functional route guards (`CanActivateFn`, `CanMatchFn`, `CanDeactivateFn`) and resolvers (`ResolveFn`) work?](#-q20-how-do-functional-route-guards-canactivatefn-canmatchfn-candeactivatefn-and-resolvers-resolvefn-work)
- [🟡 Q21 - How do `HttpClient`, functional interceptors, `HttpContextToken`, and `resource` / `httpResource` work?](#-q21-how-do-httpclient-functional-interceptors-httpcontexttoken-and-resource--httpresource-work)
- [🟡 Q22 - How do typed Reactive Forms, custom/async validators, `FormArray`, and `ControlValueAccessor` work?](#-q22-how-do-typed-reactive-forms-customasync-validators-formarray-and-controlvalueaccessor-work)
- [🟡 Q23 - What are `@defer` deferrable views, their triggers, and layout-stability best practices?](#-q23-what-are-defer-deferrable-views-their-triggers-and-layout-stability-best-practices)
- [🟡 Q24 - What is the Facade pattern in Angular, and when should you use it?](#-q24-what-is-the-facade-pattern-in-angular-and-when-should-you-use-it)
- [🟡 Q25 - How do you implement the Repository and Strategy patterns in Angular with DI?](#-q25-how-do-you-implement-the-repository-and-strategy-patterns-in-angular-with-di)
- [🟡 Q26 - What is the difference between `CoreModule` and `SharedModule`, and how does standalone Angular replace them?](#-q26-what-is-the-difference-between-coremodule-and-sharedmodule-and-how-does-standalone-angular-replace-them)

### 🔴 Advanced (20)

- [🔴 Q27 - How does Zone.js work under the hood, and how does Zoneless Angular replace it?](#-q27-how-does-zonejs-work-under-the-hood-and-how-does-zoneless-angular-replace-it)
- [🔴 Q28 - How does Angular's Ivy compiler work (locality, incremental DOM, tree-shaking, AOT vs JIT)?](#-q28-how-does-angulars-ivy-compiler-work-locality-incremental-dom-tree-shaking-aot-vs-jit)
- [🔴 Q29 - How do SSR, hybrid rendering (`ServerRoute`), non-destructive hydration, and incremental hydration work?](#-q29-how-do-ssr-hybrid-rendering-serverroute-non-destructive-hydration-and-incremental-hydration-work)
- [🔴 Q30 - How do you write SSR-safe Angular code (browser APIs, request tokens, HTTP transfer cache, `PendingTasks`)?](#-q30-how-do-you-write-ssr-safe-angular-code-browser-apis-request-tokens-http-transfer-cache-pendingtasks)
- [🔴 Q31 - What causes `ExpressionChangedAfterItHasBeenCheckedError` (`NG0100`), and how do you fix it properly?](#-q31-what-causes-expressionchangedafterithasbeencheckederror-ng0100-and-how-do-you-fix-it-properly)
- [🔴 Q32 - How do `InjectionContext`, `runInInjectionContext`, and `EnvironmentInjector` work?](#-q32-how-do-injectioncontext-runininjectioncontext-and-environmentinjector-work)
- [🔴 Q33 - How do `afterRenderEffect` render phases prevent layout thrashing with third-party DOM libraries?](#-q33-how-do-afterrendereffect-render-phases-prevent-layout-thrashing-with-third-party-dom-libraries)
- [🔴 Q34 - How would you architect a large-scale Angular application with domain layers and an Nx monorepo?](#-q34-how-would-you-architect-a-large-scale-angular-application-with-domain-layers-and-an-nx-monorepo)
- [🔴 Q35 - How do Micro Frontends work in Angular (Module Federation / Native Federation), and what are the trade-offs?](#-q35-how-do-micro-frontends-work-in-angular-module-federation--native-federation-and-what-are-the-trade-offs)
- [🔴 Q36 - How would you implement the Command pattern for undo/redo in Angular with Signals?](#-q36-how-would-you-implement-the-command-pattern-for-undoredo-in-angular-with-signals)
- [🔴 Q37 - How does Angular's Signals reactive graph work under the hood (push-pull, glitch-free, custom `equal`)?](#-q37-how-does-angulars-signals-reactive-graph-work-under-the-hood-push-pull-glitch-free-custom-equal)
- [🔴 Q38 - How do the Bridge pattern (`InjectionToken` + `useExisting`) and Lightweight Injection Tokens work?](#-q38-how-do-the-bridge-pattern-injectiontoken--useexisting-and-lightweight-injection-tokens-work)
- [🔴 Q39 - How do you render Dynamic Components at runtime (`createComponent`, `NgComponentOutlet`, bindings)?](#-q39-how-do-you-render-dynamic-components-at-runtime-createcomponent-ngcomponentoutlet-bindings)
- [🔴 Q40 - How does `RouteReuseStrategy` work for caching detached route views, and what are its memory pitfalls?](#-q40-how-does-routereusestrategy-work-for-caching-detached-route-views-and-what-are-its-memory-pitfalls)
- [🔴 Q41 - How do template `@boundary`/`@error` boundaries, `ErrorHandler`, and zoneless global error listeners work?](#-q41-how-do-template-boundaryerror-boundaries-errorhandler-and-zoneless-global-error-listeners-work)
- [🔴 Q42 - How do you profile and optimize a sluggish enterprise Angular dashboard?](#-q42-how-do-you-profile-and-optimize-a-sluggish-enterprise-angular-dashboard)
- [🔴 Q43 - How do Signal Forms (`@angular/forms/signals`) work in depth (`FormField` vs `FieldState`, schemas, `validateAsync`)?](#-q43-how-do-signal-forms-angularformssignals-work-in-depth-formfield-vs-fieldstate-schemas-validateasync)
- [🔴 Q44 - What is Angular Aria (`@angular/aria`), and how do headless accessible directives work with CSS and Signal Forms?](#-q44-what-is-angular-aria-angulararia-and-how-do-headless-accessible-directives-work-with-css-and-signal-forms)
- [🔴 Q45 - How does modern zoneless unit testing work (Vitest, `fixture.whenStable()`, Component Harnesses, `RouterTestingHarness`)?](#-q45-how-does-modern-zoneless-unit-testing-work-vitest-fixturewhenstable-component-harnesses-routertestingharness)
- [🔴 Q46 - What are the biggest shifts across Angular v17–v22, and how do you migrate a legacy app incrementally?](#-q46-what-are-the-biggest-shifts-across-angular-v17v22-and-how-do-you-migrate-a-legacy-app-incrementally)

---

## Interview Questions

### 🟢 Q1. What is Angular, and what makes it an opinionated full-featured framework?

> **Status:** ⬜ Not Reviewed

**Answer:**
Angular is a TypeScript-first web framework maintained by Google. Unlike UI libraries that focus mostly on rendering views, Angular ships with a built-in, first-party toolkit for building full production apps:

- **Built-in platform pieces:** Component model, fine-grained reactivity (**Signals**), hierarchical **Dependency Injection (DI)**, **Router**, **Forms**, **HttpClient**, **SSR & Hydration**, **i18n**, and **Angular CLI** (scaffolding, builds, automated code migrations).
- **TypeScript & AOT compilation:** Angular type-checks and compiles templates ahead of time (AOT) into fast DOM instructions, catching typos and binding mismatches at build time.
- **Consistency at scale:** Opinionated conventions keep large multi-team codebases consistent, making them easier to onboard onto and maintain.

| Area | AngularJS (1.x, EOL Dec 2021) | Modern Angular (2+ / v17–v22+) |
| --- | --- | --- |
| Language | JavaScript | TypeScript |
| Architecture | MVC (`$scope`, controllers) | Component-based (standalone by default) |
| Reactivity / CD | Dirty checking (`$digest` loop) | Signals + Zoneless (or Zone.js + `OnPush`) |
| Compiler / Rendering | Runtime DOM parsing | Ivy AOT compiler + Incremental DOM |
| DI | Name-based / string annotations | Hierarchical DI with TypeScript tokens & `inject()` |

---

### 🟢 Q2. What is a component in Angular, and what are standalone components?

> **Status:** ⬜ Not Reviewed

**Answer:**
A **component** is the core UI building block in Angular. It pairs a TypeScript class (state and logic) with an HTML template and scoped CSS styles, wired together by the `@Component` decorator.

**Standalone components** (added in Angular 14 and the **default since Angular 19**, so you don't need `standalone: true`) list their own template dependencies directly in `imports: [...]`, removing `NgModule` boilerplate.

```typescript
import { ChangeDetectionStrategy, Component, input, output } from "@angular/core";
import { DatePipe } from "@angular/common";

export interface User {
  id: string;
  name: string;
  joinedAt: Date;
}

@Component({
  selector: "app-user-card",
  imports: [DatePipe],
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <article class="card">
      <h3>{{ user().name }}</h3>
      <p>Joined {{ user().joinedAt | date: "mediumDate" }}</p>
      <button type="button" (click)="selected.emit(user())">Select</button>
    </article>
  `,
})
export class UserCard {
  readonly user = input.required<User>();
  readonly selected = output<User>();
}
```

```typescript
// Bootstrapping a standalone app (main.ts)
import { bootstrapApplication } from "@angular/platform-browser";
import { provideRouter } from "@angular/router";
import { provideHttpClient } from "@angular/common/http";
import { App } from "./app/app";
import { routes } from "./app/app.routes";

bootstrapApplication(App, {
  providers: [provideRouter(routes), provideHttpClient()],
});
```

- **Why standalone won:** Less boilerplate, explicit per-component dependencies, better tree-shaking, simpler lazy loading (`loadComponent`), and a requirement for `@defer` code splitting.
- **Note:** Prefer `host: { ... }` metadata in `@Component` over `@HostBinding`/`@HostListener` for setting host attributes, classes, and events.

---

### 🟢 Q3. How do data binding and templates work in Angular?

> **Status:** ⬜ Not Reviewed

**Answer:**
Data binding connects component state to the DOM in four ways:

1. **Interpolation `{{ expr }}`** — Renders a value as text (one-way: component → DOM). Angular automatically sanitizes values to prevent XSS.
2. **Property binding `[prop]="expr"`** — Binds a DOM property, component input, or directive input (one-way: component → DOM). Use `[attr.aria-label]`, `[class.active]`, and `[style.width.px]` for attributes, classes, and styles.
3. **Event binding `(event)="handler($event)"`** — Listens to DOM events or component outputs (one-way: DOM → component). Supports key filters like `(keydown.enter)="submit()"`.
4. **Two-way binding `[(prop)]="value"`** — "Banana in a box" syntax combining `[prop]="value"` and `(propChange)="value = $event"` (used with `[(ngModel)]` or signal `model()` inputs).

```html
<!-- Interpolation -->
<h2>{{ title() }}</h2>

<!-- Property, attribute, class, and style bindings -->
<button
  type="button"
  [disabled]="isSaving()"
  [attr.aria-busy]="isSaving()"
  [class.is-loading]="isSaving()"
  (click)="save($event)"
>
  Save
</button>

<!-- Two-way binding with a model() input -->
<app-counter [(value)]="count" />
```

- **Property vs Attribute:** HTML attributes initialize DOM properties; after creation, `[value]` updates the live DOM property while `[attr.colspan]` updates the HTML attribute (needed for attributes with no matching DOM property, such as `aria-*`, `data-*`, or `colspan`).

---

### 🟢 Q4. How do built-in control flow (`@if`, `@for`, `@switch`) and legacy structural directives compare?

> **Status:** ⬜ Not Reviewed

**Answer:**
Angular 17 introduced **built-in template control flow** (`@if`, `@for`, `@switch`), which compiles directly into Ivy instructions without importing `CommonModule` or creating extra `<ng-template>` wrappers.

```html
@if (user(); as currentUser) {
  <h2>Welcome, {{ currentUser.name }}</h2>
} @else {
  <p>Please sign in.</p>
}

@for (item of items(); track item.id) {
  <li>{{ $index + 1 }}. {{ item.name }}</li>
} @empty {
  <li>No items found.</li>
}

@switch (status()) {
  @case ("loading") {
    <app-spinner />
  }
  @case ("error") {
    <p>Something went wrong.</p>
  }
  @default {
    <app-results />
  }
}
```

| Feature | Legacy (`*ngIf`, `*ngFor`, `*ngSwitch`) | Built-in (`@if`, `@for`, `@switch`) |
| --- | --- | --- |
| Imports needed | `CommonModule` or individual directives | None (built into the template compiler) |
| `track` in loops | Optional (`trackBy` function) — easy to forget | **Mandatory** (`track item.id` or `track $index`) |
| Empty list state | Manual `*ngIf="items.length === 0"` | Built-in `@empty` block |
| Type narrowing | Limited in `*ngSwitchCase` | Full TypeScript narrowing in `@if` and `@switch` |
| Performance | Extra directive/view overhead | Faster diffing algorithm, smaller runtime footprint |

- **Why `track` matters in `@for`:** It gives each item a stable identity so Angular reuses existing DOM nodes (preserving focus, input state, and animations) instead of destroying and recreating rows on list updates. Use a unique ID (`track item.id`), and only fall back to `track $index` for static lists that never reorder or mutate.

---

### 🟢 Q5. How do component inputs, outputs, and two-way binding (`input()`, `output()`, `model()`) work?

> **Status:** ⬜ Not Reviewed

**Answer:**
Modern Angular gives you signal-based component APIs that replace `@Input()` and `@Output()` decorators with better type safety and built-in reactivity:

- **`input()` / `input.required<T>()`:** Returns a read-only `InputSignal<T>`. Because it's a signal, you can derive values directly with `computed()` instead of writing `ngOnChanges` boilerplate. Supports `transform` (e.g., `booleanAttribute`, `numberAttribute`) and `alias`.
- **`output<T>()`:** Emits events to parent components via `.emit(value)`. It's lighter than `EventEmitter` (it doesn't extend RxJS `Subject`) and can still bridge to RxJS via `outputToObservable()` / `outputFromObservable()`.
- **`model<T>()`:** A writable signal that automatically pairs an input and a `<name>Change` output for two-way binding (`[(value)]="..."`).

```typescript
import {
  booleanAttribute,
  ChangeDetectionStrategy,
  Component,
  computed,
  input,
  model,
  output,
} from "@angular/core";

@Component({
  selector: "app-quantity-picker",
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <button type="button" [disabled]="disabled() || quantity() <= 1" (click)="step(-1)">-</button>
    <span>{{ label() }}</span>
    <button type="button" [disabled]="disabled()" (click)="step(1)">+</button>
  `,
})
export class QuantityPicker {
  readonly itemName = input.required<string>();
  readonly disabled = input(false, { transform: booleanAttribute });
  readonly quantity = model(1); // supports [(quantity)]="cartQty"
  readonly limitReached = output<number>();

  protected readonly label = computed(() => `${this.itemName()}: ${this.quantity()}`);

  protected step(delta: number): void {
    const next = Math.max(1, this.quantity() + delta);
    this.quantity.set(next);
    if (next >= 10) this.limitReached.emit(next);
  }
}
```

- **Watch out:** Keep `transform` functions pure, and avoid naming inputs after native DOM properties (`title`, `id`, `hidden`) to prevent attribute/property collisions.

---

### 🟢 Q6. What are Angular lifecycle hooks and render callbacks (`afterNextRender`, `afterEveryRender`)?

> **Status:** ⬜ Not Reviewed

**Answer:**
Lifecycle hooks let you run code at specific moments from component creation to destruction.

**Execution order:**

```text
Create:  constructor ──▶ ngOnChanges* ──▶ ngOnInit (once)
                             │
Every CD:  ngDoCheck ──▶ ngAfterContentChecked ──▶ ngAfterViewChecked
             (init once: ngAfterContentInit / ngAfterViewInit)
                             │
Browser:   afterNextRender (once) / afterEveryRender (every render)
                             │
Destroy:   ngOnDestroy / DestroyRef.onDestroy (once)
```

1. **`constructor`** — Class instantiation and `inject()` calls. Inputs aren't bound yet.
2. **`ngOnChanges`** — Runs whenever a decorator `@Input()` changes (including once before `ngOnInit`). *With signal `input()`, prefer `computed()` instead.*
3. **`ngOnInit`** — Runs once after initial inputs are set. Good for one-time initialization.
4. **`ngDoCheck`** — Runs on every change detection cycle for custom change detection. Avoid heavy work here.
5. **`ngAfterContentInit`** — Runs once after projected content (`<ng-content>`) is initialized.
6. **`ngAfterContentChecked`** — Runs after every check of projected content.
7. **`ngAfterViewInit`** — Runs once after the component's own view and child views are initialized.
8. **`ngAfterViewChecked`** — Runs after every check of the component's view.
9. **`ngOnDestroy`** — Runs right before the component is destroyed (cleanup timers, listeners, subscriptions; or use `DestroyRef.onDestroy()`).

**Browser-only render callbacks (Angular 17+):**
- **`afterNextRender()`** — Runs **once** in the browser after the next DOM render finishes. Great for initializing third-party DOM, canvas, or chart libraries — and SSR-safe because it never runs on the server.
- **`afterEveryRender()`** — Runs in the browser after **every** render cycle. Supports phased callbacks (`earlyRead`, `write`, `read`) to avoid layout thrashing (see Q33).

```typescript
import { afterNextRender, Component, ElementRef, viewChild } from "@angular/core";

@Component({
  selector: "app-search-box",
  template: `<input #box type="search" />`,
})
export class SearchBox {
  private readonly box = viewChild.required<ElementRef<HTMLInputElement>>("box");

  constructor() {
    // Runs once on the client after the DOM is painted (SSR-safe)
    afterNextRender(() => {
      this.box().nativeElement.focus();
    });
  }
}
```

---

### 🟢 Q7. What are directives in Angular, and how do `hostDirectives` work?

> **Status:** ⬜ Not Reviewed

**Answer:**
Directives attach reusable behavior or DOM transformations to elements:

1. **Components** — Directives with a template.
2. **Attribute directives** — Change the appearance or behavior of an existing element (e.g., `RouterLink`, `[ngClass]`, custom `[appTooltip]`).
3. **Structural directives** — Add, remove, or repeat DOM views via `TemplateRef` and `ViewContainerRef` (e.g., `*appHasPermission="'admin'"`). For standard conditionals/loops, prefer built-in `@if`/`@for`/`@switch`.

**Directive Composition API (`hostDirectives`):**
Instead of using deep class inheritance to share behavior, `hostDirectives` lets you attach standalone directives directly to a component or directive's host element and pick which inputs and outputs to expose.

```typescript
import { Component, Directive, input, output } from "@angular/core";

@Directive({
  selector: "[appTrackClick]",
  host: { "(click)": "tracked.emit(eventName())" },
})
export class TrackClick {
  readonly eventName = input.required<string>();
  readonly tracked = output<string>();
}

@Component({
  selector: "app-cta-button",
  template: `<button type="button"><ng-content /></button>`,
  hostDirectives: [
    {
      directive: TrackClick,
      inputs: ["eventName: trackEvent"],
      outputs: ["tracked"],
    },
  ],
})
export class CtaButton {}
```

- **Why `hostDirectives` matters:** Composition over inheritance — you can attach tooltip, focus-trap, analytics, or disabled behavior cleanly without polluting the component's class hierarchy.

---

### 🟢 Q8. What are pipes in Angular, and how do pure vs impure pipes differ?

> **Status:** ⬜ Not Reviewed

**Answer:**
A **pipe** formats or transforms values right in a template (`{{ price() | currency: 'USD' }}`). Built-in pipes include `DatePipe`, `CurrencyPipe`, `DecimalPipe`, `PercentPipe`, `UpperCasePipe`, `JsonPipe`, and `AsyncPipe`.

| Aspect | Pure Pipe (`pure: true`, default) | Impure Pipe (`pure: false`) |
| --- | --- | --- |
| When `transform()` runs | Only when an input primitive changes or an object **reference** changes | On **every** change detection cycle (mouse move, timer, any event) |
| Performance | Fast (memoized by Angular) | Expensive if the work is heavy |
| Mutating an array in place | Does **not** re-run (`items.push(x)`) | Re-runs (detects in-place mutation) |
| Example | `DatePipe`, `CurrencyPipe`, custom formatters | `AsyncPipe` (must react to async emissions) |

```typescript
import { Pipe, PipeTransform } from "@angular/core";

@Pipe({ name: "truncate", pure: true })
export class TruncatePipe implements PipeTransform {
  transform(value: string, maxLength = 80): string {
    return value.length > maxLength ? `${value.slice(0, maxLength)}…` : value;
  }
}
```

- **Best practices:**
  - Keep custom pipes **pure** and return new array/object references when data changes (or derive filtered/sorted lists with `computed()` instead of impure pipes).
  - Avoid calling heavy component methods directly in templates; use a `computed()` signal or a pure pipe instead.
  - Outside templates, share a plain TypeScript utility function rather than injecting a pipe class to call `.transform()`.

---

### 🟢 Q9. How does View Encapsulation work (`Emulated`, `None`, `ShadowDom`)?

> **Status:** ⬜ Not Reviewed

**Answer:**
View Encapsulation controls how a component's CSS is scoped so styles don't accidentally leak across the app.

| Mode | How it works | Scoping | Trade-offs |
| --- | --- | --- | --- |
| `ViewEncapsulation.Emulated` (**default**) | Angular rewrites selectors with unique attributes (`_ngcontent-xxx`) | Component styles stay scoped; global styles still cascade in | Works everywhere, no Shadow DOM quirks |
| `ViewEncapsulation.ShadowDom` | Attaches a native browser Shadow Root to the host element | Strict two-way isolation (global styles don't leak in either) | Great for Web Components (`@angular/elements`), but global utility CSS (e.g. Tailwind) won't apply inside unless imported |
| `ViewEncapsulation.None` | Injects styles globally into `<head>` without scoping | None — styles apply app-wide | Easy to cause collisions; use only for global themes or third-party style overrides |

- **`:host` selector:** Targets the component's own host element (e.g., `:host { display: block; }` or `:host(.active) { border-color: blue; }`).
- **Avoid `::ng-deep`:** It's deprecated because it breaks encapsulation and leaks styles globally unless scoped under `:host`. Use CSS custom properties (`--card-bg`) to style child internals cleanly.

---

### 🟢 Q10. What is the typical Angular project structure, and how do smart vs dumb components differ?

> **Status:** ⬜ Not Reviewed

**Answer:**
A clean Angular app separates app-wide infrastructure, reusable UI primitives, and domain features:

```text
src/app/
├── core/                  # App-wide singletons: auth, interceptors, guards, layout shell
├── shared/                # Stateless reusable UI components, directives, pipes
├── features/              # Lazy-loaded business domains
│   ├── orders/
│   │   ├── data-access/   # API services, stores, models
│   │   ├── ui/            # Presentational (dumb) components
│   │   ├── pages/         # Container (smart) route components
│   │   └── orders.routes.ts
│   └── users/
├── app.config.ts          # Root providers (router, HTTP, hydration, zoneless)
├── app.routes.ts          # Top-level lazy routes
└── app.ts                 # Root shell component
```

**Smart (Container) vs Dumb (Presentational) components:**

| Aspect | Smart (Container) Component | Dumb (Presentational) Component |
| --- | --- | --- |
| Responsibility | Handles data fetching, state, routing, and side effects | Renders UI and emits user intent |
| Dependencies | Injects facades, services, stores, `Router` | Zero service/store dependencies — only `input()` and `output()` |
| Reusability | Tied to a specific route or feature | Highly reusable across features |
| Testing | Needs mocked services/router | Easy to unit test (pass inputs, check DOM and outputs) |

```typescript
// Smart container
@Component({
  selector: "app-users-page",
  imports: [UserList],
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `<app-user-list [users]="users()" (selected)="openUser($event)" />`,
})
export class UsersPage {
  private readonly facade = inject(UsersFacade);
  private readonly router = inject(Router);

  protected readonly users = this.facade.users;

  protected openUser(user: User): void {
    this.router.navigate(["/users", user.id]);
  }
}
```

---

### 🟢 Q11. How do services, the Singleton pattern, and `inject()` work in Angular?

> **Status:** ⬜ Not Reviewed

**Answer:**
A **service** is a class (marked with `@Injectable`) that holds business logic, data fetching, or shared state outside your components.

- **Singleton pattern via `providedIn: 'root'`:** Registers the service with the root `EnvironmentInjector`. Angular creates **one shared instance** for the entire app, and if nothing injects it, the bundler **tree-shakes** it out of the build.
- **Component-scoped instance:** Listing a service in `@Component({ providers: [FormWizardStore] })` creates a fresh instance per component instance and destroys it when the component is destroyed.
- **`inject()` function (preferred over constructor injection):**
  - Works in class field initializers, constructors, functional route guards, functional HTTP interceptors, and factory functions.
  - Preserves exact TypeScript types (even with `InjectionToken<T>` and `{ optional: true }`).
  - Removes `super(...)` parameter forwarding when extending a base class.

```typescript
import { Injectable, signal } from "@angular/core";

@Injectable({ providedIn: "root" })
export class AuthService {
  private readonly _currentUser = signal<User | null>(null);

  readonly currentUser = this._currentUser.asReadonly();

  logout(): void {
    this._currentUser.set(null);
  }
}

// Inject anywhere in an injection context:
// private readonly auth = inject(AuthService);
```

---

### 🟢 Q12. How do Template-Driven Forms, Reactive Forms, and Signal Forms compare?

> **Status:** ⬜ Not Reviewed

**Answer:**
Angular supports three form approaches depending on complexity and Angular version:

| Aspect | Template-Driven (`FormsModule`) | Reactive Forms (`ReactiveFormsModule`) | Signal Forms (`@angular/forms/signals`) |
| --- | --- | --- | --- |
| Model & Reactivity | Template (`ngModel`), async control creation | TypeScript (`FormGroup`/`FormControl`), RxJS streams | Signal model (`form(model, schema)`), synchronous Signals |
| Validation | HTML attributes & directives | Pure functions (`Validators.required`, custom fns) | Declarative schema rules (`required`, `email`, `validateAsync`) |
| Best for | Very simple forms (login, newsletter) | Complex enterprise forms in existing apps | Modern greenfield Angular apps (v21+ / stable in v22+) |

```typescript
// Typed Reactive Form
@Component({
  selector: "app-login-form",
  imports: [ReactiveFormsModule],
  template: `
    <form [formGroup]="form" (ngSubmit)="submit()">
      <input type="email" formControlName="email" />
      <input type="password" formControlName="password" />
      <button type="submit" [disabled]="form.invalid">Sign in</button>
    </form>
  `,
})
export class LoginForm {
  private readonly fb = inject(NonNullableFormBuilder);
  protected readonly form = this.fb.group({
    email: ["", [Validators.required, Validators.email]],
    password: ["", [Validators.required, Validators.minLength(8)]],
  });

  protected submit(): void {
    if (this.form.invalid) return;
    const { email, password } = this.form.getRawValue(); // typed as { email: string; password: string }
  }
}
```

---

### 🟡 Q13. How does Angular's DI hierarchy (`ElementInjector` vs `EnvironmentInjector`), modifiers, and `providers` vs `viewProviders` work?

> **Status:** ⬜ Not Reviewed

**Answer:**
Angular uses **two parallel injector hierarchies**:

1. **`ElementInjector` hierarchy:** Mirrors the DOM / component tree. Configured via `providers` or `viewProviders` on `@Component` / `@Directive`.
2. **`EnvironmentInjector` hierarchy:** Root injector (`providedIn: 'root'`, `appConfig.providers`) plus route-level `providers` on lazy-loaded routes (`{ path: 'admin', providers: [AdminService] }`).

**Resolution order when a component calls `inject(Token)`:**

```text
ElementInjector Tree (DOM)          EnvironmentInjector Tree
┌─────────────────────────┐         ┌──────────────────────────────┐
│ Child  (self / skipSelf)│         │ Route Injector (lazy route)  │
│   ▲                     │         │   ▲                          │
│ Parent (host boundary)  │         │ Root Injector (providedIn)   │
│   ▲                     │         │   ▲                          │
│ Root Component ─────────┼────────▶│ Platform ──▶ NullInjector    │
└─────────────────────────┘ fallback└──────────────────────────────┘
```

1. Walk **up** the `ElementInjector` tree from the requesting element to the root component.
2. If not found, walk **up** the `EnvironmentInjector` tree (closest route injector → root injector → platform injector → `NullInjector`).
3. If still not found, throw `NullInjectorError` (unless `{ optional: true }`).

**Resolution modifiers (options object in `inject()`):**
- `{ optional: true }` — Return `null` instead of throwing if not found.
- `{ self: true }` — Only check the current element's injector; never walk up.
- `{ skipSelf: true }` — Skip the current element and start looking at its parent (useful for decorating/wrapping a parent service).
- `{ host: true }` — Stop searching at the host component's view boundary.

**`providers` vs `viewProviders`:**
- **`providers`:** Visible to the component, its template children, **and** projected content (`<ng-content>`).
- **`viewProviders`:** Visible to the component and its template children, **NOT** to projected content. Use this to keep an internal service private so projected components can't accidentally inject or override it.

```typescript
const logger = inject(LoggerService, { optional: true });
const parentTracker = inject(TrackerService, { skipSelf: true, optional: true });
```

---

### 🟡 Q14. How do `InjectionToken`, provider recipes (`useClass`, `useValue`, `useFactory`, `useExisting`), and `multi` providers work?

> **Status:** ⬜ Not Reviewed

**Answer:**
Because TypeScript interfaces are erased at runtime, you can't use an `interface` as a DI token. Instead, use an **`InjectionToken<T>`** for non-class dependencies (config objects, interfaces, feature flags, browser globals).

**Provider recipes:**
- **`useClass`:** Creates an instance of a specific class (swap implementations for testing or environments).
- **`useValue`:** Provides a static value or config object.
- **`useFactory`:** Builds a dependency dynamically at runtime (use `inject()` inside the factory — no `deps: [...]` array needed).
- **`useExisting`:** Aliases one token to an already-provided token (shares the exact same instance, unlike `useClass` which creates a second instance).
- **`multi: true`:** Registers multiple providers under one token; injecting it returns an array `T[]` (used by `NG_VALIDATORS`, `NG_VALUE_ACCESSOR`, plugin registries; note `provideAppInitializer()` replaced deprecated `APP_INITIALIZER` in v19).

```typescript
import { inject, InjectionToken, Provider } from "@angular/core";

export interface ApiConfig {
  baseUrl: string;
  timeoutMs: number;
}

export const API_CONFIG = new InjectionToken<ApiConfig>("API_CONFIG");
export const ANALYTICS_SINKS = new InjectionToken<AnalyticsSink[]>("ANALYTICS_SINKS");

export const appProviders: Provider[] = [
  { provide: API_CONFIG, useValue: { baseUrl: "/api/v2", timeoutMs: 5000 } },
  {
    provide: StorageService,
    useFactory: () => {
      const cfg = inject(API_CONFIG);
      return new HttpStorageService(cfg.baseUrl);
    },
  },
  // Multi-provider: injecting ANALYTICS_SINKS returns [ConsoleSink, SentrySink]
  { provide: ANALYTICS_SINKS, useClass: ConsoleSink, multi: true },
  { provide: ANALYTICS_SINKS, useClass: SentrySink, multi: true },
];
```

---

### 🟡 Q15. What are Angular Signals (`signal`, `computed`, `effect`), and when should you use `linkedSignal`?

> **Status:** ⬜ Not Reviewed

**Answer:**
Signals are Angular's synchronous, fine-grained reactive primitives. A signal holds a value and notifies only the exact consumers (templates, `computed`s, `effect`s) that read it.

- **`signal(initial)`:** Writable state container (`.set()`, `.update()`, `.asReadonly()`).
- **`computed(() => ...)`:** Read-only derived state. Evaluated lazily, memoized, and automatically tracks every signal you read inside it.
- **`linkedSignal(...)`:** Writable derived state. Resets automatically when its source signal changes, **while still allowing manual `.set()` / `.update()` overrides** in between.
- **`effect((onCleanup) => ...)`:** Runs a side effect (analytics, `localStorage` sync, imperative APIs) when tracked signals change. **Never use `effect()` to copy/sync state into another signal** — use `computed()` or `linkedSignal()` instead.

```typescript
import { computed, effect, linkedSignal, signal } from "@angular/core";

interface ShippingOption {
  id: string;
  label: string;
}

const options = signal<ShippingOption[]>([
  { id: "std", label: "Standard" },
  { id: "exp", label: "Express" },
]);

// Writable derived state: preserves previous choice if still valid, else resets to first
const selectedOption = linkedSignal<ShippingOption[], ShippingOption>({
  source: options,
  computation: (nextOptions, previous) =>
    nextOptions.find((o) => o.id === previous?.value.id) ?? nextOptions[0],
});

const summary = computed(() => `Shipping: ${selectedOption().label}`);

// Side effect with cleanup
effect((onCleanup) => {
  const id = selectedOption().id;
  const timer = setTimeout(() => console.log("Analytics:", id), 300);
  onCleanup(() => clearTimeout(timer));
});
```

- **Key interview distinction:** `computed()` is strictly read-only; `linkedSignal()` is writable and resets when its source changes (classic examples: resetting `currentPage` to `1` when search filters change, or resetting a selected option when the available list changes).
- **`untracked(() => sig())`:** Reads a signal inside a `computed` or `effect` without creating a dependency on it.

---

### 🟡 Q16. How do `toSignal()` and `toObservable()` bridge RxJS and Signals, and how do you prevent memory leaks?

> **Status:** ⬜ Not Reviewed

**Answer:**
Signals and RxJS solve different problems and complement each other:
- **Signals:** Synchronous UI state, derived state (`computed`), template rendering.
- **RxJS:** Asynchronous event streams, race conditions (`switchMap`, `exhaustMap`), debouncing (`debounceTime`), retries, WebSockets.

**Bridging with `@angular/core/rxjs-interop`:**
- **`toSignal(obs$, { initialValue })`:** Subscribes to an `Observable` and exposes its latest value as a read-only `Signal`. Automatically unsubscribes when the injection context (component/service) is destroyed.
  - Without `initialValue` (or `requireSync: true` for synchronous `BehaviorSubject`s), its type is `Signal<T | undefined>`.
  - Subscribes **eagerly** (unlike `async` pipe, which subscribes when rendered).
- **`toObservable(sig)`:** Converts a `Signal` into an `Observable` (uses an internal `effect`, so rapid synchronous signal updates are **coalesced/batched** and only the stabilized value is emitted).

```typescript
import { Component, inject, signal } from "@angular/core";
import { toObservable, toSignal } from "@angular/core/rxjs-interop";
import { debounceTime, distinctUntilChanged, switchMap } from "rxjs";

@Component({ selector: "app-user-search", template: `...` })
export class UserSearch {
  private readonly api = inject(UsersApi);
  readonly query = signal("");

  // Signal → RxJS for debounce + switchMap cancellation → Signal for template
  readonly results = toSignal(
    toObservable(this.query).pipe(
      debounceTime(250),
      distinctUntilChanged(),
      switchMap((q) => this.api.search(q)),
    ),
    { initialValue: [] },
  );
}
```

**Preventing memory leaks:**
1. Prefer `toSignal()`, `httpResource()`, or the `async` pipe so you rarely call `.subscribe()` manually.
2. When you have to subscribe manually, pipe **`takeUntilDestroyed()`** (inside an injection context, or pass `this.destroyRef = inject(DestroyRef)` outside one).
3. Use `DestroyRef.onDestroy(() => ...)` for cleaning up non-RxJS resources (event listeners, `ResizeObserver`, timers).

---

### 🟡 Q17. How does Angular's Change Detection work (`Default` vs `OnPush`), and what triggers a check?

> **Status:** ⬜ Not Reviewed

**Answer:**
Change detection keeps the DOM in sync with your component state.

```text
Default (checks all)    OnPush (checks path)     Signal Local CD (v17+)
       [App]*                 [App]*                   [App] (path)
      /      \               /      \                 /      \
   [A]*      [B]*         [A]       [B]*           [A]       [B] (path)
   /  \      /  \         / \       /  \           / \       /  \
 [C]*[D]*  [E]*[F]*     [C] [D]  [E]* [F]*       [C] [D]   [E]  [F]*
                                  (dirty!)                    (signal!)
 * = template bindings re-checked
```

- **`ChangeDetectionStrategy.Default`:** On every CD cycle, Angular walks the entire component tree top-down and re-checks bindings in every component (unless an `OnPush` ancestor skips it).
- **`ChangeDetectionStrategy.OnPush`:** Angular skips checking the component subtree unless one of these happens:
  1. An **input reference** changes (`@Input()` or signal `input()`).
  2. A **template event** fires in the component or one of its children.
  3. An **`async` pipe** inside the template emits a new value.
  4. A **Signal read in the template** notifies a change (in Angular 17+, this enables **local change detection** — Angular marks only the affected view and walks the path to it without checking dirty siblings!).
  5. `ChangeDetectorRef.markForCheck()` is called manually.

**`markForCheck()` vs `detectChanges()`:**
- `markForCheck()` marks the component and its ancestors as dirty so they get checked on the **next** scheduled CD cycle (safe and the default choice).
- `detectChanges()` runs change detection synchronously right away on this component and its children (useful for detached views or tests, but easy to overuse and hurt performance).

- **Best practice:** Use `ChangeDetectionStrategy.OnPush` on every component, treat inputs as immutable, and use Signals so your app is ready for **Zoneless** mode (see Q27).

---

### 🟡 Q18. What is the difference between `viewChild` and `contentChild`, and how does content projection (`<ng-content>`) work?

> **Status:** ⬜ Not Reviewed

**Answer:**
- **View queries (`viewChild`, `viewChildren`):** Search elements, directives, or components defined inside the component's **own template**.
- **Content queries (`contentChild`, `contentChildren`):** Search elements, directives, or components **projected into** the component by its parent via `<ng-content>`.

Modern Angular has signal-based queries (`viewChild()`, `contentChildren()`) that return read-only `Signal`s, so you don't need `@ViewChild` + `ngAfterViewInit` boilerplate.

```typescript
import { Component, computed, contentChildren, ElementRef, viewChild } from "@angular/core";

@Component({
  selector: "app-card",
  template: `
    <section #container class="card">
      <header>
        <ng-content select="[card-title]">Untitled Card</ng-content>
      </header>
      <div class="body">
        <ng-content />
      </div>
    </section>
  `,
})
export class Card {
  // Own template query (required throws NG0951 if read before view exists or inside false @if)
  readonly container = viewChild.required<ElementRef<HTMLElement>>("container");

  // Projected content query (pass { descendants: true } to match nested projected items)
  readonly actions = contentChildren(CardAction, { descendants: true });
  readonly hasActions = computed(() => this.actions().length > 0);
}
```

**Content projection gotchas interviewers love:**
- **Multi-slot projection:** Use `select="[card-title]"` (prefer attribute selectors over unknown element tags).
- **Fallback content (Angular 18+):** Content inside `<ng-content select="[card-title]">Default</ng-content>` renders automatically when the parent provides no match.
- **Conditional/repeated projection:** Don't wrap `<ng-content>` in `@if` or `@for` expecting it to render lazily — Angular always creates projected content in the parent. Instead, accept an `<ng-template>`, query it with `contentChild(TemplateRef)`, and render it conditionally with `NgTemplateOutlet`.

---

### 🟡 Q19. How does Angular Router handle lazy loading (`loadComponent`, `loadChildren`), preloading, and input binding?

> **Status:** ⬜ Not Reviewed

**Answer:**
The Angular Router maps URLs to components, manages nested `<router-outlet>` views, and supports route-level code splitting so users only download JavaScript for routes they visit.

```typescript
// app.routes.ts
import { Routes } from "@angular/router";

export const routes: Routes = [
  { path: "", loadComponent: () => import("./home/home").then((m) => m.Home) },
  {
    path: "orders",
    loadChildren: () => import("./orders/orders.routes").then((m) => m.orderRoutes),
    providers: [OrdersStore], // Route-scoped EnvironmentInjector!
  },
  {
    path: "users/:id",
    loadComponent: () => import("./users/user-detail").then((m) => m.UserDetail),
  },
  { path: "**", redirectTo: "" },
];
```

```typescript
// app.config.ts
import { provideRouter, withComponentInputBinding, withPreloading, PreloadAllModules } from "@angular/router";

export const appConfig = {
  providers: [
    provideRouter(
      routes,
      withComponentInputBinding(),       // Binds :id, query params, route data directly to input()
      withPreloading(PreloadAllModules), // Downloads lazy chunks in the background after initial load
    ),
  ],
};
```

- **`loadComponent` vs `loadChildren`:** `loadComponent` lazy-loads a single standalone component; `loadChildren` lazy-loads an entire child `Routes` array (or legacy `NgModule`).
- **Component input binding (`withComponentInputBinding()`):** Route params (`:id`), query params, and resolver data bind directly to `input()` signals (`readonly id = input.required<string>()`), removing `ActivatedRoute.paramMap` subscription boilerplate.
- **Route-level `providers`:** Services provided on a route live in a child `EnvironmentInjector` created for that route subtree and its children.
- **Custom preloading:** Implement `PreloadingStrategy` (e.g., check `route.data['preload']` or network quality via `navigator.connection`) to preload likely next routes without wasting mobile bandwidth.

---

### 🟡 Q20. How do functional route guards (`CanActivateFn`, `CanMatchFn`, `CanDeactivateFn`) and resolvers (`ResolveFn`) work?

> **Status:** ⬜ Not Reviewed

**Answer:**
Modern Angular uses **functional guards and resolvers** (plain functions that use `inject()`), replacing deprecated class-based guard interfaces. Guards return `boolean | UrlTree | RedirectCommand` (synchronously or via `Promise`/`Observable`).

| Hook | Purpose | Common Use Case |
| --- | --- | --- |
| `canMatch` (`CanMatchFn`) | Decides whether a route **matches at all** (before downloading lazy chunk) | Feature flags, role-based alternative dashboards on the same path |
| `canActivate` (`CanActivateFn`) | Decides whether a matched route can be entered | Authentication check, redirecting to `/login` via `router.createUrlTree()` |
| `canActivateChild` (`CanActivateChildFn`) | Guards all child routes under a parent | Protecting an entire `/admin/*` section |
| `canDeactivate` (`CanDeactivateFn`) | Decides whether the user can leave the current route | Unsaved form changes confirmation |
| `resolve` (`ResolveFn`) | Prefetches data before activating the route | Ensuring critical metadata is ready before rendering |

```typescript
import { inject } from "@angular/core";
import { CanActivateFn, CanMatchFn, ResolveFn, Router } from "@angular/router";

export const authGuard: CanActivateFn = (_route, state) => {
  const auth = inject(AuthService);
  const router = inject(Router);
  return auth.isAuthenticated()
    ? true
    : router.createUrlTree(["/login"], { queryParams: { returnUrl: state.url } });
};

export const betaFeatureGuard: CanMatchFn = () => inject(FeatureFlags).isEnabled("new-checkout");

export const userResolver: ResolveFn<User> = (route) =>
  inject(UsersApi).getById(route.paramMap.get("id")!);
```

- **Key distinction (`canMatch` vs `canActivate`):** `canMatch` prevents a lazy chunk from even being fetched and lets the router continue checking subsequent routes with the same path; `canActivate` runs after a route is matched and blocks or redirects navigation.
- **Resolver trade-off:** Resolvers hold up navigation until the data arrives, which makes route transitions feel slow if the API lags. Usually it's better to render the route right away with a skeleton state and `httpResource`, unless the page genuinely can't render without that data.

---

### 🟡 Q21. How do `HttpClient`, functional interceptors, `HttpContextToken`, and `resource` / `httpResource` work?

> **Status:** ⬜ Not Reviewed

**Answer:**
Angular's HTTP layer integrates with DI, interceptors, XSRF protection, and SSR transfer caching.

**1. `HttpClient` + Functional Interceptors + `HttpContextToken`:**
- `HttpClient` returns **cold `Observable`s** (no request is sent until subscribed; each subscription triggers a new request).
- Functional interceptors (`HttpInterceptorFn`) run in registration order via `provideHttpClient(withInterceptors([...]))`. Requests are immutable — always call `req.clone(...)`.
- **`HttpContextToken`:** Passes per-request metadata to interceptors (e.g., `SKIP_AUTH`) without leaking custom HTTP headers to the backend.

```typescript
import { HttpContext, HttpContextToken, HttpInterceptorFn } from "@angular/common/http";
import { inject } from "@angular/core";

export const SKIP_AUTH = new HttpContextToken<boolean>(() => false);

export const authInterceptor: HttpInterceptorFn = (req, next) => {
  if (req.context.get(SKIP_AUTH)) return next(req);
  const token = inject(AuthService).token();
  return next(token ? req.clone({ setHeaders: { Authorization: `Bearer ${token}` } }) : req);
};

// Usage: http.get('/api/public', { context: new HttpContext().set(SKIP_AUTH, true) })
```

**2. Async Reactivity with `resource()` and `httpResource()`:**
- **`resource({ params, loader })`:** Runs an async loader (e.g., `fetch` with `abortSignal`) whenever signals inside `params` change, automatically aborting stale in-flight requests and exposing `value()`, `hasValue()`, `isLoading()`, `error()`, `status()`, and `.reload()`.
- **`httpResource()`:** Specialized wrapper over `HttpClient` (so it participates in interceptors and transfer cache). Fetches automatically whenever its reactive inputs change and cancels stale in-flight requests.

```typescript
// Auto-fetches & cancels stale requests when userId() changes; return undefined to stay 'idle'
readonly userId = input.required<string>();
protected readonly user = httpResource<User>(() =>
  this.userId() ? `/api/users/${this.userId()}` : undefined,
);
// Guard value() with hasValue() — value() throws when status() === 'error'
protected readonly displayName = computed(() =>
  this.user.hasValue() ? this.user.value().name : "Loading...",
);
```

- **Rule of thumb:** Use `httpResource` for reactive **reads** (`GET`), and use `HttpClient` directly for **mutations** (`POST`, `PUT`, `PATCH`, `DELETE`).

---

### 🟡 Q22. How do typed Reactive Forms, custom/async validators, `FormArray`, and `ControlValueAccessor` work?

> **Status:** ⬜ Not Reviewed

**Answer:**
Beyond basic inputs, interviews often test how you handle real-world form complexity:

1. **Strictly Typed Forms & `NonNullableFormBuilder`:** Since Angular 14, `FormControl<string>` is typed. By default, `.reset()` sets controls to `null`; injecting `NonNullableFormBuilder` makes `.reset()` restore the initial non-null value instead.
2. **Custom & Cross-Field Validators:** Plain functions returning `ValidationErrors | null`. Attach cross-field validators (like password confirmation) to the parent `FormGroup`.
3. **Async Validators:** Return `Observable<ValidationErrors | null>` (e.g., checking username availability). Only run after synchronous validators pass; debounce and complete the stream (e.g., `first()`).
4. **`FormArray`:** Manages dynamic lists of controls or groups (e.g., line items, tags).
5. **`ControlValueAccessor` (CVA):** Bridges a custom Angular component to `formControlName` / `ngModel` by implementing `writeValue`, `registerOnChange`, `registerOnTouched`, and optional `setDisabledState`, registered under `NG_VALUE_ACCESSOR` (`multi: true`).

```typescript
import { AbstractControl, ValidationErrors, ValidatorFn } from "@angular/forms";

// Cross-field validator attached to a FormGroup
export const passwordsMatch: ValidatorFn = (group: AbstractControl): ValidationErrors | null => {
  const password = group.get("password")?.value;
  const confirm = group.get("confirmPassword")?.value;
  return password && confirm && password !== confirm ? { passwordMismatch: true } : null;
};
```

- **Tip:** For reactive form state in signal-based components, convert `form.valueChanges` or `form.statusChanges` with `toSignal(..., { initialValue: form.getRawValue() })` — or use **Signal Forms** in newer Angular projects (see Q12).

---

### 🟡 Q23. What are `@defer` deferrable views, their triggers, and layout-stability best practices?

> **Status:** ⬜ Not Reviewed

**Answer:**
`@defer` lets you **lazy-load a chunk of a template** (and its standalone component/directive/pipe dependencies) at the view level without needing a route boundary.

```html
@defer (on viewport; prefetch on idle) {
  <app-revenue-chart [data]="metrics()" />
} @placeholder (minimum 200ms) {
  <div class="chart-skeleton" aria-hidden="true"></div>
} @loading (after 100ms; minimum 200ms) {
  <p role="status">Loading chart...</p>
} @error {
  <p role="alert">Could not load chart.</p>
}
```

**Built-in triggers:**
- `on idle` (default) — When the browser is idle (`requestIdleCallback`).
- `on viewport` — When the placeholder (or referenced element) enters the viewport (`IntersectionObserver`).
- `on interaction` / `on hover` — When the user clicks/focuses/hovers the placeholder.
- `on immediate` / `on timer(500ms)` — Immediately or after a delay.
- `when condition` — Boolean expression (one-way: once loaded, it stays loaded even if `condition` later turns false).
- `prefetch on ...` — Downloads the JS bundle ahead of time before the main trigger renders it.

**Requirements & pitfalls:**
- Deferred components/directives/pipes **must be standalone** and **must not** be referenced eagerly elsewhere in the same file (including via `viewChild` or barrel re-exports that pull them in).
- Dependencies used inside `@placeholder`, `@loading`, and `@error` are loaded **eagerly** — keep them lightweight.
- **Layout stability (CLS):** Never defer above-the-fold LCP content, give `@placeholder` the same height/aspect ratio as the loaded component, and use `after`/`minimum` on `@loading` to prevent spinner flicker on fast connections.

---

### 🟡 Q24. What is the Facade pattern in Angular, and when should you use it?

> **Status:** ⬜ Not Reviewed

**Answer:**
A **Facade** is a service that sits between smart components and complex state or data layers (like an NgRx store, multiple HTTP services, or caching), giving components a clean, simple API.

```typescript
import { inject, Injectable } from "@angular/core";
import { Store } from "@ngrx/store";
import { UsersActions, selectAllUsers, selectUsersLoading } from "./users.store";

@Injectable({ providedIn: "root" })
export class UsersFacade {
  private readonly store = inject(Store);

  // Components read clean signals — unaware whether state lives in NgRx, SignalStore, or a service
  readonly users = this.store.selectSignal(selectAllUsers);
  readonly loading = this.store.selectSignal(selectUsersLoading);

  load(): void {
    this.store.dispatch(UsersActions.load());
  }

  remove(id: string): void {
    this.store.dispatch(UsersActions.remove({ id }));
  }
}
```

**Benefits:**
- Decouples UI components from state-management mechanics (you can migrate from NgRx to `@ngrx/signals` or plain signal services without touching component code).
- Simplifies component unit tests (mock one facade instead of `Store`, `HttpClient`, and 3 services).

**When NOT to use it:** Don't wrap a single CRUD service in a thin pass-through facade when there's nothing to coordinate — that just adds boilerplate.

---

### 🟡 Q25. How do you implement the Repository and Strategy patterns in Angular with DI?

> **Status:** ⬜ Not Reviewed

**Answer:**
Angular's DI and `InjectionToken` make both patterns easy to wire up and swap per environment, route, or test.

**1. Repository Pattern (abstracting the data layer):**
Separates domain logic from HTTP/GraphQL/IndexedDB storage details.

```typescript
import { inject, Injectable, InjectionToken } from "@angular/core";
import { HttpClient } from "@angular/common/http";
import { Observable } from "rxjs";

export interface UserRepository {
  findAll(): Observable<User[]>;
  save(user: User): Observable<User>;
}

export const USER_REPOSITORY = new InjectionToken<UserRepository>("USER_REPOSITORY");

@Injectable()
export class HttpUserRepository implements UserRepository {
  private readonly http = inject(HttpClient);
  findAll(): Observable<User[]> {
    return this.http.get<User[]>("/api/users");
  }
  save(user: User): Observable<User> {
    return user.id
      ? this.http.put<User>(`/api/users/${user.id}`, user)
      : this.http.post<User>("/api/users", user);
  }
}

// Swap in app.config.ts or TestBed:
// { provide: USER_REPOSITORY, useClass: HttpUserRepository }
```

**2. Strategy Pattern (interchangeable algorithms via DI or runtime selection):**
Useful for export formats (CSV/PDF/Excel), sorting/pricing rules, payment gateways, or auth flows.

```typescript
export interface ExportStrategy {
  readonly format: "csv" | "json";
  export(rows: readonly Record<string, unknown>[]): Blob;
}

export const EXPORT_STRATEGIES = new InjectionToken<ExportStrategy[]>("EXPORT_STRATEGIES");

@Injectable({ providedIn: "root" })
export class ExportService {
  private readonly strategies = inject(EXPORT_STRATEGIES);

  download(format: ExportStrategy["format"], rows: readonly Record<string, unknown>[]): Blob {
    const strategy = this.strategies.find((s) => s.format === format);
    if (!strategy) throw new Error(`Unsupported format: ${format}`);
    return strategy.export(rows);
  }
}
```

- Using a `multi: true` `InjectionToken` follows the **Open/Closed Principle**: adding a new export format only requires registering another provider, with zero changes to `ExportService`.

---

### 🟡 Q26. What is the difference between `CoreModule` and `SharedModule`, and how does standalone Angular replace them?

> **Status:** ⬜ Not Reviewed

**Answer:**
In legacy `NgModule`-based Angular apps, `CoreModule` and `SharedModule` were conventions to prevent accidental duplicate service instances:

- **`CoreModule`:** Held app-wide singleton services, layout shell, and HTTP interceptors. Imported **once** in `AppModule` (often guarded with `@Optional() @SkipSelf() parent: CoreModule` to throw if imported in a lazy module).
- **`SharedModule`:** Held reusable components, pipes, and directives imported by many feature modules. **Never** put `providers: [...]` in `SharedModule`, because importing it into a lazy-loaded module created a separate duplicate instance of that service.

**How standalone Angular replaces them:**
- **`CoreModule` → `app.config.ts` + `providedIn: 'root'`:** Register global features with `provideRouter(...)`, `provideHttpClient(...)`, and `providedIn: 'root'` services. Duplicate module imports are no longer possible.
- **`SharedModule` → Direct standalone imports:** Each component imports only the exact standalone UI components/pipes/directives it uses (`imports: [Button, CurrencyPipe]`), improving tree-shaking and getting rid of giant barrel modules.

---

### 🔴 Q27. How does Zone.js work under the hood, and how does Zoneless Angular replace it?

> **Status:** ⬜ Not Reviewed

**Answer:**
```text
Zone.js:  Async API (patched) ─▶ NgZone ─▶ Top-down CD on whole tree
Zoneless: Signal / Event / markForCheck ─▶ Scheduler ─▶ Only dirty views
```

**How Zone.js works:**
Zone.js monkey-patches asynchronous browser APIs (`setTimeout`, `Promise`, `addEventListener`, `fetch`, `XMLHttpRequest`, `requestAnimationFrame`). Whenever any patched async task finishes, Zone.js notifies Angular (`NgZone.onMicrotaskEmpty`), which triggers a **top-down change detection pass** across the app — even if the async event didn't change any state or only affected one leaf component.

- **Legacy optimization:** Wrap high-frequency or non-UI async work (scroll listeners, canvas loops, WebSocket heartbeats) in `ngZone.runOutsideAngular(() => ...)` and re-enter with `ngZone.run(() => ...)` only when UI state actually changes.

**How Zoneless Angular works:**
Zoneless removes `zone.js` completely (`provideExperimentalZonelessChangeDetection()` in Angular 18–19, stabilized and renamed to `provideZonelessChangeDetection()` in v20, and the **default for new apps in Angular 21+**). Instead of guessing when state *might* have changed, Angular schedules change detection **only** on explicit notifications:
1. A **Signal** read in a template changes.
2. A **template event listener** fires.
3. An **`AsyncPipe`** emits or **`ChangeDetectorRef.markForCheck()`** is called.
4. A component is attached/detached or an input changes via `ComponentRef.setInput()`.

```typescript
// app.config.ts (v20+; built-in default in v21+)
import { ApplicationConfig, provideZonelessChangeDetection } from "@angular/core";

export const appConfig: ApplicationConfig = {
  providers: [provideZonelessChangeDetection()],
};
```

**Benefits & migration trade-off:**
- **Benefits:** Smaller bundle (~15 KB gzipped saved), faster startup, native `async`/`await` (Zone.js couldn't patch native async/await without downleveling), cleaner stack traces, and zero wasted CD cycles from third-party timers/analytics.
- **Gotcha:** Mutating a plain class property inside `setTimeout` or a third-party callback will **not** update the DOM in zoneless mode — state must live in Signals (or explicitly call `markForCheck()`).

---

### 🔴 Q28. How does Angular's Ivy compiler work (locality, incremental DOM, tree-shaking, AOT vs JIT)?

> **Status:** ⬜ Not Reviewed

**Answer:**
**Ivy** (Angular's rendering and compilation engine since Angular 9) compiles every component's template and metadata into compact, self-contained TypeScript/JavaScript instructions.

1. **Locality:** Each component is compiled using only its own decorator metadata and class — without needing global metadata across the entire app. That makes incremental rebuilds much faster and makes standalone components possible.
2. **Incremental DOM (vs Virtual DOM):** Instead of building a new Virtual DOM tree on every render and diffing it in memory, Ivy compiles templates into two instruction phases (`rf & 1` **Create** and `rf & 2` **Update**) that update the real DOM directly. That cuts memory allocations and garbage collection pauses.
3. **Tree-shakability:** Ivy instructions (`ɵɵelementStart`, `ɵɵtextInterpolate`, etc.) are modular functions. Features your app doesn't use (e.g., i18n, animations, unused directives) are dropped by the bundler.
4. **AOT vs JIT:**
   - **AOT (Ahead-of-Time, default):** Compiles templates during the build (`ng build`). Ships no compiler to the browser, gives full template type-checking, faster startup, and prevents template injection attacks.
   - **JIT (Just-in-Time):** Compiles templates in the browser at runtime — larger bundle, slower startup, rarely used in production.

```typescript
// Conceptual Ivy compiled output for `<p>{{ name() }}</p>`
ɵɵdefineComponent({
  selectors: [["app-greeting"]],
  template: (rf, ctx) => {
    if (rf & 1) { // Create phase (runs once)
      ɵɵelementStart(0, "p");
      ɵɵtext(1);
      ɵɵelementEnd();
    }
    if (rf & 2) { // Update phase (runs on change detection)
      ɵɵadvance(1);
      ɵɵtextInterpolate(ctx.name());
    }
  },
});
```

---

### 🔴 Q29. How do SSR, hybrid rendering (`ServerRoute`), non-destructive hydration, and incremental hydration work?

> **Status:** ⬜ Not Reviewed

**Answer:**
Modern Angular supports **hybrid rendering**, letting you pick **CSR**, **SSG (prerendering)**, or **SSR** per route using `ServerRoute`:

```typescript
import { inject } from "@angular/core";
import { PrerenderFallback, RenderMode, ServerRoute } from "@angular/ssr";

export const serverRoutes: ServerRoute[] = [
  { path: "dashboard/**", renderMode: RenderMode.Client }, // Authenticated CSR
  {
    path: "products/:id",
    renderMode: RenderMode.Prerender, // Build-time SSG
    fallback: PrerenderFallback.Server, // SSR for IDs not prerendered at build time
    async getPrerenderParams() {
      const catalog = inject(ProductCatalog);
      const ids = await catalog.getTopProductIds();
      return ids.map((id) => ({ id }));
    },
  },
  { path: "**", renderMode: RenderMode.Server }, // Dynamic SSR
];
```

**Evolution of Hydration:**

```text
Destructive:     SSR HTML ──▶ Destroy DOM ──▶ Rebuild on Client (flicker)
Non-Destructive: SSR HTML ──▶ Reuse DOM + Event Replay ──▶ Interactive
Incremental:     SSR HTML ──▶ Reuse DOM ──▶ @defer (hydrate on trigger)
```

1. **Destructive (legacy Angular Universal):** Browser threw away the server-rendered DOM and re-rendered the app from scratch — causing visible flicker and poor CLS.
2. **Non-Destructive Hydration (`provideClientHydration()`):** Angular maps the existing server-rendered DOM nodes directly, attaches event listeners, and replays early user clicks (**Event Replay**) that happened before JS finished booting.
3. **Incremental Hydration (`@defer (hydrate on ...)`):** The server renders the full HTML for SEO and instant paint, but the browser **delays downloading and hydrating** heavy subtrees until a trigger fires (`hydrate on viewport`, `hydrate on interaction`, `hydrate on hover`, `hydrate on idle`, `hydrate never`).

```html
@defer (on viewport; hydrate on interaction) {
  <app-product-reviews />
} @placeholder {
  <div class="reviews-placeholder"></div>
}
```

- **Why incremental hydration is huge:** It cuts way down on initial main-thread JS work and noticeably improves **INP (Interaction to Next Paint)** and **TTI** on heavy, content-rich pages.

---

### 🔴 Q30. How do you write SSR-safe Angular code (browser APIs, request tokens, HTTP transfer cache, `PendingTasks`)?

> **Status:** ⬜ Not Reviewed

**Answer:**
During SSR, Angular runs your components on the server (Node.js or Edge), where `window`, `document`, `localStorage`, and layout APIs don't exist.

**Key SSR production rules (`Rule → Why`):**
1. **Browser-only DOM/storage inside `afterNextRender()` / `afterRenderEffect()`** → Runs client-only without causing `isPlatformBrowser()` template mismatches that break hydration.
2. **Inject `DOCUMENT` from `@angular/core` (v20+)** → Avoids touching global `document`, which doesn't exist on the server.
3. **Inject nullable `REQUEST` / `RESPONSE_INIT` / `REQUEST_CONTEXT` (never module globals)** → Prevents leaking one user's per-request data into another user's SSR response.
4. **Rely on HTTP Transfer Cache (exclude sensitive routes via `transferCache: false`)** → Serializes server `GET`/`HEAD` responses into HTML to prevent duplicate client fetches on hydration.
5. **Wrap custom async work in `inject(PendingTasks).run(...)`** → Ensures SSR waits for non-`HttpClient` async tasks (WebSockets, SDKs) before serializing HTML.

```typescript
import { Component, inject, REQUEST, signal } from "@angular/core";

@Component({ selector: "app-locale-banner", template: `<p>Locale: {{ locale() }}</p>` })
export class LocaleBanner {
  private readonly req = inject(REQUEST, { optional: true });
  protected readonly locale = signal(
    this.req?.headers.get("accept-language")?.split(",")[0] ?? "en-US",
  );
}
```

---

### 🔴 Q31. What causes `ExpressionChangedAfterItHasBeenCheckedError` (`NG0100`), and how do you fix it properly?

> **Status:** ⬜ Not Reviewed

**Answer:**
In **development mode**, Angular runs a second check right after every change detection cycle to enforce **unidirectional data flow** (parent → child). If a template binding evaluates to a different value during the verification pass than during the first pass, Angular throws `NG0100`.

**Common causes:**
1. A child component (or `ngAfterViewInit`) synchronously mutates a **parent's** bound property during the same CD cycle.
2. Calling a function in a template that returns a different value on every call (`{{ Math.random() }}` or `{{ new Date() }}`).
3. Using `effect()` to write back to another signal read higher in the tree.

**Proper fixes (in order of preference):**
1. **Derive state declaratively with `computed()` or `linkedSignal()`** instead of mutating state inside `ngAfterViewInit` or `effect()`.
2. **Lift state up** or compute initial state during `constructor` / `ngOnInit` rather than `ngAfterViewInit`.
3. **Never call impure functions in templates** — store the value in a signal or property.
4. For genuinely DOM-dependent measurements (e.g., reading element width after render), use **`afterNextRender()`** or **`afterRenderEffect()`** instead of `ngAfterViewInit` + `setTimeout(..., 0)` hacks.

- **Why `setTimeout(..., 0)` is a code smell:** It hides the real bug by scheduling a second full CD cycle, causing extra renders and visible UI jumps.

---

### 🔴 Q32. How do `InjectionContext`, `runInInjectionContext`, and `EnvironmentInjector` work?

> **Status:** ⬜ Not Reviewed

**Answer:**
`inject()` can only be called inside an active **Injection Context**:
- A class `constructor` or field initializer of an Angular-instantiated class (component, directive, pipe, service).
- Factory functions (`useFactory`), functional guards, resolvers, and HTTP interceptors.
- Inside `runInInjectionContext(injector, fn)`.

Calling `inject()` inside a click handler, `ngOnInit`, or after an `await` throws **`NG0203: inject() must be called from an injection context`**.

**Practical use cases:**
1. **Reusable composable functions (Angular "hooks"):** Call `assertInInjectionContext(useWindowWidth)` so callers get a clear error if misused.
2. **Deferred DI outside constructors:** Capture `private readonly injector = inject(Injector)` (or `EnvironmentInjector`), then call `runInInjectionContext(this.injector, () => ...)` when initializing something lazily (e.g., creating an `effect()` or `toSignal()` on demand).
3. **Dynamic component creation:** Pass `environmentInjector` to `createComponent()` or `ViewContainerRef.createComponent()` so dynamically created components resolve route/environment providers properly.

```typescript
import { assertInInjectionContext, DestroyRef, inject, signal, Signal } from "@angular/core";

export function useOnlineStatus(): Signal<boolean> {
  assertInInjectionContext(useOnlineStatus);
  const destroyRef = inject(DestroyRef);
  const online = signal(typeof navigator !== "undefined" ? navigator.onLine : true);

  if (typeof window !== "undefined") {
    const update = () => online.set(navigator.onLine);
    window.addEventListener("online", update);
    window.addEventListener("offline", update);
    destroyRef.onDestroy(() => {
      window.removeEventListener("online", update);
      window.removeEventListener("offline", update);
    });
  }

  return online.asReadonly();
}
```

---

### 🔴 Q33. How do `afterRenderEffect` render phases prevent layout thrashing with third-party DOM libraries?

> **Status:** ⬜ Not Reviewed

**Answer:**
Mixing DOM reads (`getBoundingClientRect()`, `offsetWidth`) and DOM writes (`style.width = ...`) back and forth across components forces the browser to recalculate layout over and over (**forced synchronous layout / layout thrashing**).

Standard `effect()` runs **before** Angular finishes updating the DOM. **`afterRenderEffect()`** runs **after** Angular renders the DOM (client-only, SSR-safe) and splits work into ordered phases across all components in a single frame:

```text
All Components Batched Per Frame:
[earlyRead] ──▶ [write] ──▶ [mixedReadWrite] ──▶ [read] ──▶ 1 Layout Pass
 (measure)      (mutate)     (3rd-party escape)  (final)    (no thrashing)
```

1. **`earlyRead`** — Read DOM geometry before any writes happen.
2. **`write`** — Mutate the DOM (never read layout here). Receives the previous phase's result as a `Signal`.
3. **`mixedReadWrite`** — Escape hatch for third-party libraries that mix reads and writes (avoid when possible).
4. **`read`** — Read final layout after all writes complete (never write here).

```typescript
import { afterRenderEffect, Component, ElementRef, input, viewChild } from "@angular/core";

@Component({
  selector: "app-sparkline",
  template: `<canvas #canvas></canvas>`,
})
export class Sparkline {
  readonly points = input.required<number[]>();
  private readonly canvas = viewChild.required<ElementRef<HTMLCanvasElement>>("canvas");

  constructor() {
    afterRenderEffect({
      earlyRead: () => this.canvas().nativeElement.parentElement?.clientWidth ?? 300,
      write: (width) => {
        const el = this.canvas().nativeElement;
        el.width = width();
        drawSparkline(el, this.points());
      },
    });
  }
}
```

- Because Angular batches every component's `earlyRead` before any component's `write`, even 50 chart components on a page trigger only **one** browser layout pass instead of 50.

---

### 🔴 Q34. How would you architect a large-scale Angular application with domain layers and an Nx monorepo?

> **Status:** ⬜ Not Reviewed

**Answer:**
Large Angular apps stay manageable when you split them into **Domain-Driven Design (DDD)** slices and enforce import boundaries in an **Nx monorepo**:

```text
apps/
  customer-portal/
  admin-portal/
libs/
  shared/
    ui/                 # Design system (dumb components, zero business logic)
    util-format/        # Pure utilities & types
  orders/
    domain/             # Entities, interfaces, pure business rules
    data-access/        # API repositories, SignalStore/NgRx state, facades
    ui/                 # Order-specific dumb components
    feature-list/       # Smart container pages & lazy routes
    feature-detail/
```

**Architectural rules enforced via ESLint (`@nx/enforce-module-boundaries`):**
- **Layer direction:** `feature` → `ui`, `data-access`, `domain`; `ui` → `domain` only (never `data-access`); `domain` → zero external dependencies.
- **Domain isolation:** `orders/*` can't import directly from `billing/data-access` — cross-domain communication goes through an explicit public `api` library or shared domain events.
- **Nx scaling benefits:**
  - **Project graph & affected commands:** `nx affected -t test,build` only runs CI on projects affected by a PR.
  - **Computation caching (local & remote):** Reuses build/test artifacts across developers and CI runners.
  - **Generators:** Standardize library creation, lint rules, and folder structure across teams.

---

### 🔴 Q35. How do Micro Frontends work in Angular (Module Federation / Native Federation), and what are the trade-offs?

> **Status:** ⬜ Not Reviewed

**Answer:**
**Micro Frontends (MFEs)** split a large app into independently built and deployed verticals (e.g., `orders`, `billing`, `catalog`) composed at runtime inside a **Host (Shell)** app.

- **Module Federation (Webpack 5)** / **Native Federation (`@angular-architects/native-federation` for esbuild/Vite):** The shell dynamically loads remote routes at runtime while sharing singleton dependencies (`@angular/core`, `@angular/router`, `rxjs`) so Angular isn't bundled multiple times.

```typescript
// Shell route loading a remote MFE lazily
export const routes: Routes = [
  {
    path: "orders",
    loadChildren: () =>
      loadRemoteModule("mfe-orders", "./Routes").then((m) => m.ORDER_ROUTES),
  },
];
```

**Production trade-offs to watch out for:**
- **Singleton version skew:** `@angular/core` and `@angular/router` must be shared singletons. Major Angular version mismatches across MFEs can break things at runtime unless teams upgrade together (or isolate remotes with Web Components / `@angular/elements`).
- **Cross-MFE communication:** Keep coupling loose — prefer URL state, a thin shared shell contract/event bus, or `CustomEvent` / `BroadcastChannel` rather than sharing a giant global store.
- **Operational overhead:** Independent CI/CD pipelines, versioning, observability, and extra runtime network requests.
- **When NOT to use MFEs:** If one team or a small org owns the app, a **well-structured Nx monorepo with lazy-loaded libraries** gives almost all the modularity benefits without runtime federation complexity.

---

### 🔴 Q36. How would you implement the Command pattern for undo/redo in Angular with Signals?

> **Status:** ⬜ Not Reviewed

**Answer:**
The **Command pattern** wraps each user action in an object with `execute()` and `undo()` methods. Keeping the undo/redo stacks in **Signals** (instead of plain mutable arrays) makes sure `canUndo` and `canRedo` update automatically in zoneless and `OnPush` templates.

```typescript
export interface Command {
  readonly label: string;
  execute(): void;
  undo(): void;
}

@Injectable() // Scoped per editor component
export class CommandHistory {
  private readonly undoStack = signal<readonly Command[]>([]);
  private readonly redoStack = signal<readonly Command[]>([]);

  readonly canUndo = computed(() => this.undoStack().length > 0);
  readonly canRedo = computed(() => this.redoStack().length > 0);

  execute(cmd: Command): void {
    cmd.execute();
    this.undoStack.update((s) => [...s, cmd]);
    this.redoStack.set([]); // New branch invalidates redo history
  }

  undo(): void {
    const cmd = this.undoStack().at(-1);
    if (!cmd) return;
    cmd.undo();
    this.undoStack.update((s) => s.slice(0, -1));
    this.redoStack.update((r) => [...r, cmd]);
  }

  redo(): void {
    const cmd = this.redoStack().at(-1);
    if (!cmd) return;
    cmd.execute();
    this.redoStack.update((r) => r.slice(0, -1));
    this.undoStack.update((s) => [...s, cmd]);
  }
}
```

- **Important detail:** Notice `undoStack` and `redoStack` are updated **immutably** (`[...stack, command]`, `stack.slice(0, -1)`). Mutating a plain array with `.push()` / `.pop()` wouldn't notify `computed()` signals!
- **Production enhancement:** Cap the stack size (e.g., max 100 entries) so memory doesn't grow forever, and group rapid keystrokes into a single command (e.g., within 300 ms).

---

### 🔴 Q37. How does Angular's Signals reactive graph work under the hood (push-pull, glitch-free, custom `equal`)?

> **Status:** ⬜ Not Reviewed

**Answer:**
Angular Signals use a **push-pull hybrid reactive graph** made of **Producer** nodes (`signal`, `computed`) and **Consumer** nodes (`computed`, `effect`, template views):

```text
         [A] (signal changes: push "dirty" + bump version)
        /   \
       ▼     ▼
     [B]     [C]  (computed: lazy — not recalculated yet)
        \   /
         ▼ ▼
         [D]      (pull on read: checks B & C first → computes once)
```

1. **Push phase (dirty marking):** When a writable `signal` changes, it increments its internal **version counter** and pushes a "possibly dirty" notification to its live consumers — **without** immediately recalculating any `computed` values.
2. **Pull phase (lazy memoized evaluation):** A `computed` signal only recomputes when someone actually reads it (`total()`). Before recomputing, it checks its producers' version counters. If none changed, it returns the cached value in $O(1)$ time.
3. **Glitch-free diamond dependencies:** Suppose `b = computed(() => a() * 2)`, `c = computed(() => a() + 1)`, and `d = computed(() => b() + c())`. When `a` changes, `d` never sees a half-updated state where `b` is new and `c` is stale — Angular checks both `b` and `c` first, then computes `d` once.
4. **Dynamic dependency tracking:** Dependencies are tracked per execution. Inside `computed(() => show() ? expensiveA() : expensiveB())`, when `show()` is `false`, `expensiveA()` is no longer tracked, so updates to `expensiveA` won't even mark the computed dirty.
5. **Custom equality (`equal`):** By default, Signals compare values with `Object.is`. For objects or arrays where a new reference can still hold the same data, pass a custom `equal` function to skip unnecessary downstream recomputations:

```typescript
const filters = signal(
  { page: 1, query: "" },
  { equal: (a, b) => a.page === b.page && a.query === b.query },
);
```

---

### 🔴 Q38. How do the Bridge pattern (`InjectionToken` + `useExisting`) and Lightweight Injection Tokens work?

> **Status:** ⬜ Not Reviewed

**Answer:**
Both patterns show up all the time in component libraries and large Angular apps:

**1. Polymorphic DI / Bridge Pattern (`InjectionToken` + `useExisting`):**
Decouples a container component (like a dashboard or tab group) from concrete child widget classes. Each widget provides itself under a shared `WIDGET` token using `useExisting`, so the container queries `contentChildren(WIDGET)` without importing any concrete widget class.

```typescript
import { Component, contentChildren, forwardRef, InjectionToken } from "@angular/core";

export interface DashboardWidget {
  refresh(): void;
}

export const WIDGET = new InjectionToken<DashboardWidget>("WIDGET");

@Component({
  selector: "app-sales-widget",
  template: `<p>Sales</p>`,
  providers: [{ provide: WIDGET, useExisting: forwardRef(() => SalesWidget) }],
})
export class SalesWidget implements DashboardWidget {
  refresh(): void {
    console.log("Refreshing sales...");
  }
}

@Component({
  selector: "app-dashboard-shell",
  template: `<button (click)="refreshAll()">Refresh</button><ng-content />`,
})
export class DashboardShell {
  private readonly widgets = contentChildren(WIDGET);
  refreshAll(): void {
    this.widgets().forEach((w) => w.refresh());
  }
}
```

**2. Lightweight Injection Tokens (tree-shaking optimization for libraries):**
If a parent library component queries an optional child component class directly (`contentChild(HeavyCardHeader)`), the bundler **can't tree-shake** `HeavyCardHeader` even if the app never uses it — because the parent still references that class at runtime.

- **Fix:** Create a tiny `abstract class CardHeaderToken {}`, have `HeavyCardHeader` extend it and provide `{ provide: CardHeaderToken, useExisting: forwardRef(() => HeavyCardHeader) }`, and have the parent query `contentChild(CardHeaderToken)`. Now `HeavyCardHeader` is **100% tree-shaken** whenever the consumer omits it.

---

### 🔴 Q39. How do you render Dynamic Components at runtime (`createComponent`, `NgComponentOutlet`, bindings)?

> **Status:** ⬜ Not Reviewed

**Answer:**
When the component type isn't known at compile time (modals, toast notifications, CMS page blocks, plugin dashboards), Angular offers two main APIs:

1. **Declarative (`NgComponentOutlet`):** Best when rendering a single dynamic component directly inside a template with optional `inputs` and `injector`.
2. **Imperative (`ViewContainerRef.createComponent`):** Best for overlays, dialogs, or programmatic lifecycle control. Use `componentRef.setInput('name', val)` (which triggers `OnPush` and signal `input()` updates) — **never** mutate `componentRef.instance.prop = val` directly.
3. **Signal bindings (Angular 20+):** `createComponent` accepts a `bindings` array (`inputBinding`, `outputBinding`, `twoWayBinding`) so dynamic components stay reactively wired to signals and outputs.

```typescript
import {
  Component,
  ComponentRef,
  inject,
  inputBinding,
  outputBinding,
  signal,
  Type,
  ViewContainerRef,
} from "@angular/core";

@Component({ selector: "app-modal-host", template: `` })
export class ModalHost {
  private readonly vcr = inject(ViewContainerRef);
  private activeRef?: ComponentRef<unknown>;
  private readonly title = signal("Confirm Action");

  open(component: Type<unknown>): void {
    this.close();
    this.activeRef = this.vcr.createComponent(component, {
      bindings: [
        inputBinding("title", this.title),
        outputBinding("closed", () => this.close()),
      ],
    });
  }

  close(): void {
    this.activeRef?.destroy();
    this.activeRef = undefined;
  }
}
```

- Always call `componentRef.destroy()` (or `vcr.clear()`) when dismissing dynamic views to avoid leaking DOM nodes, subscriptions, and injectors.

---

### 🔴 Q40. How does `RouteReuseStrategy` work for caching detached route views, and what are its memory pitfalls?

> **Status:** ⬜ Not Reviewed

**Answer:**
By default, Angular destroys a routed component when you navigate away and recreates it when you return. Extending **`RouteReuseStrategy`** lets you detach, cache, and reattach live `DetachedRouteHandle`s — great for multi-tab workspaces or keeping heavy search results and scroll position intact.

**The 5 hooks:**
1. `shouldDetach(route)` — Return `true` to cache this route when leaving.
2. `store(route, handle)` — Save the `DetachedRouteHandle` (e.g., in a `Map<string, DetachedRouteHandle>`).
3. `shouldAttach(route)` — Return `true` if a cached handle exists for the incoming route.
4. `retrieve(route)` — Return the cached `DetachedRouteHandle` to reattach.
5. `shouldReuseRoute(future, curr)` — Controls whether navigating between params on the same route reuses the active component instance.

**Critical memory & lifecycle pitfalls:**
- **Memory leaks:** Detached components stay alive in memory along with their DOM, RxJS subscriptions, and route injectors. Always cap cache size (LRU eviction) and call `(handle as { componentRef?: ComponentRef<unknown> }).componentRef?.destroy()` when evicting or on user logout!
- **Active subscriptions keep running:** A detached component's timers or WebSocket subscriptions continue firing in the background unless paused/resumed explicitly.
- **Route injector cleanup:** Implement `shouldDestroyInjector(route)` (or configure router injector cleanup) so abandoned lazy route `EnvironmentInjector`s are destroyed when no longer needed.

---

### 🔴 Q41. How do template `@boundary`/`@error` boundaries, `ErrorHandler`, and zoneless global error listeners work?

> **Status:** ⬜ Not Reviewed

**Answer:**
Production Angular apps combine **template-scoped**, **HTTP-level**, and **app-wide** error handling:

1. **Template Error Boundaries (`@boundary` / `@error`, Angular v22.2+):** Isolate a risky component subtree in the template so a render or change-detection error shows a fallback UI instead of crashing the whole page. Exposes `$error` and `$reset()` to retry rendering, and supports conditional `when` clauses for specific error types.
   - **Content projection caveat:** Projected content belongs to the declaring parent template — wrap the host and its projected content in the parent's `@boundary`, not around `<ng-content>` inside the child.
2. **Global `ErrorHandler`:** Override Angular's default `ErrorHandler` to report unhandled exceptions to Sentry/OpenTelemetry. `@boundary` does **not** replace `ErrorHandler`.
3. **`provideBrowserGlobalErrorListeners()` (essential in Zoneless apps):** Without Zone.js intercepting errors, unhandled `window` `'error'` events and `'unhandledrejection'` promises bypass Angular unless you register `provideBrowserGlobalErrorListeners()` in `app.config.ts`.
4. **HTTP Error Interceptor:** Centralize `HttpErrorResponse` handling (status `0` network errors, `401` token refresh, `403` redirects) while handling expected feature failures locally with `httpResource.error()` or `@defer ... @error`.

```html
@boundary {
  <app-analytics-widget />
} @error (let err; reset = $reset; when isNetworkError(err)) {
  <p>Network error: {{ err.message }}</p>
  <button type="button" (click)="reset()">Retry</button>
} @error {
  <p>Widget unavailable.</p>
  <button type="button" (click)="$reset()">Try again</button>
}
```

```typescript
import { ApplicationConfig, ErrorHandler, Injectable, provideBrowserGlobalErrorListeners } from "@angular/core";

@Injectable()
export class GlobalErrorHandler implements ErrorHandler {
  handleError(error: unknown): void {
    console.error("[GlobalErrorHandler]", error);
  }
}

export const appConfig: ApplicationConfig = {
  providers: [
    provideBrowserGlobalErrorListeners(),
    { provide: ErrorHandler, useClass: GlobalErrorHandler },
  ],
};
```

---

### 🔴 Q42. How do you profile and optimize a sluggish enterprise Angular dashboard?

> **Status:** ⬜ Not Reviewed

**Answer:**
Always **measure first, then optimize**:

1. **Profile before touching code:**
   - **Angular DevTools Profiler:** Record a flamegraph to see which components re-rendered, how many milliseconds each CD cycle took, and what triggered it (timer, scroll, click, signal).
   - **Chrome DevTools Performance tab:** Spot long tasks (>50 ms), forced reflows (layout thrashing), and GC spikes.
2. **Cut down unnecessary Change Detection:**
   - Use `ChangeDetectionStrategy.OnPush` on every component and move template state to **Signals** (enabling local CD and **Zoneless** mode).
   - Replace expensive template method calls with `computed()` signals or pure pipes.
   - If still on Zone.js, move high-frequency listeners (scroll, mousemove, WebSocket streams) into `ngZone.runOutsideAngular()`.
3. **Control DOM size & diffing:**
   - Use **`@angular/cdk/scrolling`** (`cdk-virtual-scroll-viewport`) for tables/lists with hundreds or thousands of rows so only visible rows exist in the DOM.
   - Always use a stable unique ID in `@for (row of rows(); track row.id)`.
4. **Optimize initial load & interactivity:**
   - Lazy-load routes (`loadComponent` / `loadChildren`) and defer below-the-fold heavy widgets/charts with **`@defer (on viewport)`** (and `hydrate on interaction` in SSR).
   - Use `NgOptimizedImage` (`ngSrc` + `priority` for LCP images) and enforce `budgets` in `angular.json` to catch bundle regressions in CI.

---

### 🔴 Q43. How do Signal Forms (`@angular/forms/signals`) work in depth (`FormField` vs `FieldState`, schemas, `validateAsync`)?

> **Status:** ⬜ Not Reviewed

**Answer:**
**Signal Forms** (experimental in v21, **stable in Angular v22+**) are Angular's signal-native, model-driven form system that replaces `FormGroup`/`FormControl`/`FormArray` and `ControlValueAccessor` boilerplate.

**Core mental model:**
1. **Model-driven (`FormField` vs `FieldState`):** Pass a writable `signal({...})` to `form(model, schema)`. Navigating the tree (`signupForm.email`) returns a `FormField`; calling it (`signupForm.email()`) returns its `FieldState` signals (`value()`, `invalid()`, `touched()`, `pending()`, `errors()`). *(Array length is structural: `orderForm.items.length`.)*
2. **Declarative schema rules:** Inside `form(model, (s) => ...)`, `s` is a path object supporting `required`, `email`, `debounce`, `disabled`, `hidden`, `applyWhen`, `applyEach`, cross-field `valueOf(s.other)`, and `resource()`-backed `validateAsync`.
3. **Submission (`submit()`):** Marks all fields touched and runs the async callback only when the form is valid.

```typescript
@Component({
  selector: "app-signup-form",
  imports: [FormField],
  template: `
    <form (submit)="onSubmit(); $event.preventDefault()">
      <input [formField]="signupForm.username" />
      <input type="email" [formField]="signupForm.email" />
      <button type="submit" [disabled]="signupForm().invalid() || signupForm().pending()">
        Sign up
      </button>
    </form>
  `,
})
export class SignupForm {
  protected readonly model = signal({ username: "", email: "" });

  protected readonly signupForm = form(this.model, (s) => {
    required(s.username, { message: "Username is required" });
    debounce(s.username, 300);
    validateAsync(s.username, {
      params: ({ value }) => value(),
      factory: (u) => resource({ params: u, loader: ({ params, abortSignal }) => checkUsername(params, abortSignal) }),
      onSuccess: (res) => (res.taken ? { kind: "taken", message: "Username taken" } : undefined),
      onError: () => ({ kind: "network", message: "Could not verify username" }),
    });
    required(s.email);
    email(s.email, { message: "Invalid email" });
  });

  protected onSubmit(): void {
    submit(this.signupForm, async () => saveSignup(this.model()));
  }
}
```

- **Common pitfalls:** Never bind `[value]`, `[disabled]`, `[readonly]`, `min`, or `max` on an element that uses `[formField]` (control those in the schema; static `value` on radio/checkbox is the only exception), and update values by mutating the **model signal** (`this.model.update(...)`), not `form.field.set(...)`.

---

### 🔴 Q44. What is Angular Aria (`@angular/aria`), and how do headless accessible directives work with CSS and Signal Forms?

> **Status:** ⬜ Not Reviewed

**Answer:**
**Angular Aria (`@angular/aria`)** (preview in v21, **stable in Angular v22**) is Google's first-party library of **headless, WAI-ARIA-compliant directives** for complex interactive widgets: **Accordion, Listbox, Combobox, Menu/Menubar, Tabs, Toolbar, Tree, and Grid**.

- **Headless by design:** The directives handle keyboard navigation (arrow keys, roving `tabindex` / `aria-activedescendant`, Escape/Home/End), focus management, screen reader roles, and ARIA states — while **you own 100% of the HTML structure and CSS** (great for custom design systems and Tailwind CSS).
- **CSS styling via ARIA state attributes:** Style active/open/selected states directly with `[aria-expanded="true"]`, `[aria-selected="true"]`, `[aria-disabled="true"]`, and `:focus-visible`.
- **Lazy panel rendering:** Pair structural directives like `ngTabContent`, `ngAccordionContent`, and `ngComboboxPopup` with `<ng-template>` so hidden panels aren't instantiated until opened.
- **Zero-boilerplate Signal Forms integration:** Because Angular Aria directives expose `model()` signals (e.g., `value`), `[formField]` binds directly to `ngCombobox` or `ngListbox` without writing a custom `ControlValueAccessor`!

```html
<div ngTabs>
  <ul ngTabList [(selectedTab)]="activeTab" class="tab-list">
    <li ngTab value="profile" class="tab-btn">Profile</li>
    <li ngTab value="billing" class="tab-btn">Billing</li>
  </ul>

  <div ngTabPanel value="profile">
    <ng-template ngTabContent><app-profile-settings /></ng-template>
  </div>
  <div ngTabPanel value="billing">
    <ng-template ngTabContent><app-billing-settings /></ng-template>
  </div>
</div>
```

---

### 🔴 Q45. How does modern zoneless unit testing work (Vitest, `fixture.whenStable()`, Component Harnesses, `RouterTestingHarness`)?

> **Status:** ⬜ Not Reviewed

**Answer:**
Starting in **Angular v21+**, **Vitest** replaced Karma as the default unit test runner, and tests run **zoneless** by default — which changes how you write component tests:

1. **Act → `await fixture.whenStable()` → Assert:** In zoneless tests, signal updates and input changes schedule rendering asynchronously. **Avoid calling `fixture.detectChanges()`** (it bypasses zoneless scheduling and won't refresh `OnPush` views if nothing marked them dirty) — instead, update signals/inputs (`fixture.componentRef.setInput(...)`) or dispatch DOM events, then `await fixture.whenStable()` (or `TestBed.tick()`) so signal/scheduled CD runs properly.
2. **Component Harnesses (`@angular/cdk/testing`):** Keep tests decoupled from brittle CSS selectors and internal DOM markup. Both Angular Material and `@angular/aria` ship official harnesses (e.g., `AccordionHarness`, `ListboxHarness`) via `TestbedHarnessEnvironment.loader(fixture)`.
3. **`RouterTestingHarness`:** Tests routed components, guards, resolvers, and `withComponentInputBinding()` cleanly in a real navigation cycle (`await RouterTestingHarness.create('/users/42')`).

```typescript
import { TestBed } from "@angular/core/testing";
import { Counter } from "./counter";

describe("Counter", () => {
  it("increments when clicked", async () => {
    const fixture = TestBed.createComponent(Counter);
    fixture.componentRef.setInput("step", 2);
    await fixture.whenStable();

    fixture.nativeElement.querySelector("button").click();
    await fixture.whenStable();

    expect(fixture.nativeElement.textContent).toContain("2");
  });
});
```

---

### 🔴 Q46. What are the biggest shifts across Angular v17–v22, and how do you migrate a legacy app incrementally?

> **Status:** ⬜ Not Reviewed

**Answer:**
Angular went through a major modernization from v17 to v22. Knowing what changed — and how to migrate a real app without a risky rewrite — comes up often in senior interviews:

| Era | Landmark Shifts |
| --- | --- |
| **v17–v18** | Built-in control flow (`@if`/`@for`/`@switch`), `@defer`, esbuild/Vite builder, `afterNextRender`, `<ng-content>` fallback, `withEventReplay()`, `@let` (v18.1), experimental Zoneless. |
| **v19–v20** | **Standalone by default** (v19), `linkedSignal`, `resource`/`rxResource`, `httpResource` (experimental in v19.2, expanded in v20), `afterRenderEffect`, incremental hydration preview, Zoneless Developer Preview (`provideZonelessChangeDetection()`), `createComponent` signal bindings, Vitest preview. |
| **v21–v22** | **Zoneless & Vitest defaults** (v21), `HttpClient` provided by default, **Signal Forms** & **Angular Aria** (preview v21 → stable v22), `@Service()` (v22), incremental hydration + event replay enabled by default in `provideClientHydration()`, **`@boundary` / `@error`** template error boundaries (v22.2). |

**Incremental migration playbook for a legacy `NgModule` + `Zone.js` enterprise app:**
1. **Upgrade Angular major versions one at a time** (`ng update @angular/core @angular/cli`) and switch to the esbuild application builder.
2. **Run official automated schematics** feature-by-feature (in separate reviewable PRs):
   - `ng generate @angular/core:standalone` (convert components → bootstrapApplication)
   - `ng generate @angular/core:control-flow` (`*ngIf`/`*ngFor` → `@if`/`@for`)
   - `ng generate @angular/core:inject` (constructor DI → `inject()`)
   - `ng generate @angular/core:signal-input-migration` & `signal-queries-migration`
   - `ng generate @schematics/angular:refactor-jasmine-vitest` (Karma/Jasmine → Vitest)
3. **Prepare for Zoneless:** Audit every component for `ChangeDetectionStrategy.OnPush`, replace plain mutable state read in templates with Signals, and remove any code that relies on `NgZone.onMicrotaskEmpty` or `onStable`.
4. **Flip the switch:** Enable `provideZonelessChangeDetection()` + `provideBrowserGlobalErrorListeners()`, test thoroughly, then drop `zone.js` from `angular.json` and `package.json`.
