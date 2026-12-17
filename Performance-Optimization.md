# 🚀 Performance Optimization Interview Preparation Guide
> 🟢 Easy | 🟡 Medium | 🔴 Advanced
> ⬜ Not Reviewed | ✅ Reviewed

Practical frontend and Angular performance questions — covering Core Web Vitals (LCP, INP, CLS, TTFB), loading and asset optimization, rendering and layout stability, bundle size, Angular Signals/Zoneless/`@defer`, profiling, memory leaks, and real-world monitoring.

---

## Table of Contents

### 🟢 Easy (8)

- [🟢 Q1 - What are Core Web Vitals (LCP, INP, CLS) and TTFB, and what are their target scores?](#-q1-what-are-core-web-vitals-lcp-inp-cls-and-ttfb-and-what-are-their-target-scores)
- [🟢 Q2 - What is the Critical Rendering Path, and what blocks first paint?](#-q2-what-is-the-critical-rendering-path-and-what-blocks-first-paint)
- [🟢 Q3 - How do you optimize images and fonts for faster loading and zero layout shift?](#-q3-how-do-you-optimize-images-and-fonts-for-faster-loading-and-zero-layout-shift)
- [🟢 Q4 - What is lazy loading (routes, components, images), and when should you avoid it?](#-q4-what-is-lazy-loading-routes-components-images-and-when-should-you-avoid-it)
- [🟢 Q5 - What is tree-shaking and code splitting, and how do they shrink your JS bundle?](#-q5-what-is-tree-shaking-and-code-splitting-and-how-do-they-shrink-your-js-bundle)
- [🟢 Q6 - What is `track` in `@for` (formerly `trackBy`), and why does it matter for list rendering?](#-q6-what-is-track-in-for-formerly-trackby-and-why-does-it-matter-for-list-rendering)
- [🟢 Q7 - How do debounce and throttle help frontend performance, and when do you use each?](#-q7-how-do-debounce-and-throttle-help-frontend-performance-and-when-do-you-use-each)
- [🟢 Q8 - How does HTTP caching (`Cache-Control`, `ETag`, content hashing) speed up repeat visits?](#-q8-how-does-http-caching-cache-control-etag-content-hashing-speed-up-repeat-visits)

### 🟡 Medium (9)

- [🟡 Q9 - How do you optimize LCP (Largest Contentful Paint) in a real frontend or Angular app?](#-q9-how-do-you-optimize-lcp-largest-contentful-paint-in-a-real-frontend-or-angular-app)
- [🟡 Q10 - How do you optimize INP (Interaction to Next Paint) and eliminate Long Tasks (> 50ms)?](#-q10-how-do-you-optimize-inp-interaction-to-next-paint-and-eliminate-long-tasks--50ms)
- [🟡 Q11 - How do you prevent CLS (Cumulative Layout Shift) across images, fonts, ads, and dynamic UI?](#-q11-how-do-you-prevent-cls-cumulative-layout-shift-across-images-fonts-ads-and-dynamic-ui)
- [🟡 Q12 - What are `@defer` deferrable views in Angular, and how do triggers and `prefetch` cut initial bundle size?](#-q12-what-are-defer-deferrable-views-in-angular-and-how-do-triggers-and-prefetch-cut-initial-bundle-size)
- [🟡 Q13 - How do `OnPush`, Signals, and Zoneless Angular reduce change detection work?](#-q13-how-do-onpush-signals-and-zoneless-angular-reduce-change-detection-work)
- [🟡 Q14 - What is layout thrashing (forced synchronous layout), and how do you avoid it?](#-q14-what-is-layout-thrashing-forced-synchronous-layout-and-how-do-you-avoid-it)
- [🟡 Q15 - How does virtual scrolling (`@angular/cdk/scrolling`) work, and when should you use it?](#-q15-how-does-virtual-scrolling-angularcdkscrolling-work-and-when-should-you-use-it)
- [🟡 Q16 - What are resource hints (`preconnect`, `preload`, `prefetch`, `fetchpriority`) and compression (Brotli, Gzip, HTTP/2 & HTTP/3)?](#-q16-what-are-resource-hints-preconnect-preload-prefetch-fetchpriority-and-compression-brotli-gzip-http2--http3)
- [🟡 Q17 - How do you prevent redundant network requests (request deduplication, `shareReplay`, client caching)?](#-q17-how-do-you-prevent-redundant-network-requests-request-deduplication-sharereplay-client-caching)

### 🔴 Advanced (7)

- [🔴 Q18 - How do you profile and fix a performance regression step by step (DevTools, Lighthouse, Angular DevTools)?](#-q18-how-do-you-profile-and-fix-a-performance-regression-step-by-step-devtools-lighthouse-angular-devtools)
- [🔴 Q19 - How do you find and fix memory leaks in JavaScript and Angular apps?](#-q19-how-do-you-find-and-fix-memory-leaks-in-javascript-and-angular-apps)
- [🔴 Q20 - How do you break up heavy main-thread work (`scheduler.yield()`, `requestAnimationFrame`, Web Workers)?](#-q20-how-do-you-break-up-heavy-main-thread-work-scheduleryield-requestanimationframe-web-workers)
- [🔴 Q21 - How do SSR, prerendering (SSG), streaming, and incremental hydration affect TTFB, LCP, and INP?](#-q21-how-do-ssr-prerendering-ssg-streaming-and-incremental-hydration-affect-ttfb-lcp-and-inp)
- [🔴 Q22 - How do you analyze and enforce bundle budgets in CI (esbuild metafile, `source-map-explorer`, `angular.json` budgets)?](#-q22-how-do-you-analyze-and-enforce-bundle-budgets-in-ci-esbuild-metafile-source-map-explorer-angularjson-budgets)
- [🔴 Q23 - What is the difference between lab data (Lighthouse) and field data (RUM / CrUX), and why do they disagree?](#-q23-what-is-the-difference-between-lab-data-lighthouse-and-field-data-rum--crux-and-why-do-they-disagree)
- [🔴 Q24 - How do you optimize a sluggish data-heavy enterprise dashboard end to end?](#-q24-how-do-you-optimize-a-sluggish-data-heavy-enterprise-dashboard-end-to-end)

---

## Interview Questions

### 🟢 Q1. What are Core Web Vitals (LCP, INP, CLS) and TTFB, and what are their target scores?

> **Status:** ⬜ Not Reviewed

**Answer:**
**Core Web Vitals** are Google's three user-facing metrics for loading speed, responsiveness, and visual stability. **TTFB** isn't one of the three Core Web Vitals, but it's a key supporting metric because slow server responses delay everything after them.

| Metric | What it measures | Good | Needs Improvement | Poor |
| --- | --- | --- | --- | --- |
| **LCP** (Largest Contentful Paint) | When the biggest above-the-fold image or text block finishes rendering | ≤ 2.5 s | 2.5 s – 4.0 s | > 4.0 s |
| **INP** (Interaction to Next Paint) | Near-worst (~98th-percentile) delay from a click, tap, or keypress to the next visual paint (replaced FID) | ≤ 200 ms | 200 ms – 500 ms | > 500 ms |
| **CLS** (Cumulative Layout Shift) | How much visible elements unexpectedly jump around during the page's life | ≤ 0.1 | 0.1 – 0.25 | > 0.25 |
| **TTFB** (Time to First Byte) | Time from navigation start until the browser receives the first byte of HTML | ≤ 800 ms | 800 ms – 1.8 s | > 1.8 s |

**Good to know:** Core Web Vitals are scored at the **75th percentile (p75)** of real user visits — meaning at least 75% of your users need to hit the "Good" threshold on both mobile and desktop.

---

### 🟢 Q2. What is the Critical Rendering Path, and what blocks first paint?

> **Status:** ⬜ Not Reviewed

**Answer:**
The **Critical Rendering Path** is the sequence of steps the browser takes to turn HTML, CSS, and JavaScript into actual pixels on the screen:

```text
HTML ──▶ DOM ──┐
               ├──▶ Render Tree ──▶ Layout (Reflow) ──▶ Paint ──▶ Composite
CSS  ──▶ CSSOM ┘
```

**What blocks first paint:**
1. **CSS is render-blocking:** The browser won't paint until it downloads and parses all stylesheets in `<head>` (otherwise you'd see a flash of unstyled content). Keep critical CSS small and split non-critical styles by media query (`media="print"`).
2. **Classic `<script>` tags are parser-blocking:** Without `defer` or `async`, the browser stops parsing HTML to download and run the script. Always use `defer` or `<script type="module">` (which defers by default).
3. **Large JS bundles in SPAs:** In a client-rendered app, nothing meaningful shows up until the main JS bundle downloads, parses, executes, and renders the first component.

---

### 🟢 Q3. How do you optimize images and fonts for faster loading and zero layout shift?

> **Status:** ⬜ Not Reviewed

**Answer:**
Images and fonts are usually the heaviest assets on a page and the #1 cause of slow LCP and layout jumps.

**Images:**
- **Use modern formats:** Serve **AVIF** or **WebP** instead of PNG/JPEG (often 30–50% smaller).
- **Size images properly:** Serve responsive sizes with `srcset` / `sizes` so mobile devices don't download 4K desktop images.
- **Reserve space:** Always set `width` and `height` (or CSS `aspect-ratio`) so the layout doesn't jump when the image loads.
- **Prioritize the hero, lazy-load the rest:** Put `fetchpriority="high"` on your LCP hero image and `loading="lazy"` on below-the-fold images. In Angular, use `NgOptimizedImage`:

```html
<!-- LCP hero image: eager + high priority + preconnect warning -->
<img ngSrc="hero.webp" width="1200" height="600" priority alt="Dashboard preview" />

<!-- Below-the-fold image: lazy-loaded by default with NgOptimizedImage -->
<img ngSrc="feature.webp" width="600" height="400" alt="Feature card" />
```

**Fonts:**
- **Use WOFF2 and subset characters** (e.g., Latin only) to keep font files tiny.
- **Self-host fonts** when possible to skip extra DNS/TLS handshakes to third-party domains.
- **Set `font-display: swap`** (or `optional` for body text) so text stays readable while the font downloads.
- **Match fallback metrics** (`size-adjust`, `ascent-override`) so swapping from the fallback font to the web font doesn't shift the layout.

---

### 🟢 Q4. What is lazy loading (routes, components, images), and when should you avoid it?

> **Status:** ⬜ Not Reviewed

**Answer:**
**Lazy loading** means holding off on downloading code or media until the user actually needs it, which shrinks the initial page load.

**Where to use it:**
- **Routes:** Load feature pages only when the user navigates there (`loadComponent` / `loadChildren` in Angular Router, or `React.lazy`).
- **Heavy below-the-fold widgets:** Defer charts, rich-text editors, and modals with Angular's `@defer (on viewport)` or dynamic `import()`.
- **Below-the-fold images & iframes:** Use native `loading="lazy"`.

**When NOT to lazy-load:**
- **Never lazy-load your LCP image or above-the-fold hero content** — delaying it directly hurts LCP.
- **Don't over-split tiny components** — dozens of 1 KB chunks add network overhead and waterfalls without saving meaningful parse time.
- **Don't lazy-load critical UI needed on every page** (header, navigation, core layout).

---

### 🟢 Q5. What is tree-shaking and code splitting, and how do they shrink your JS bundle?

> **Status:** ⬜ Not Reviewed

**Answer:**
**Tree-shaking** deletes unused code from your bundle at build time, while **code splitting** breaks your bundle into smaller chunks that load on demand.

- **Tree-shaking:** Bundlers (esbuild, Rollup, webpack) analyze static ES module `import`/`export` statements and drop exports nothing uses.
  - **What breaks it:** CommonJS (`require()`), importing whole libraries (`import _ from 'lodash'` instead of `lodash-es` or direct imports), and files with top-level side effects (unless `"sideEffects": false` is set in `package.json`).
  - **Angular tip:** `providedIn: 'root'` services are tree-shakable; services listed in an `NgModule`'s `providers` array are not.
- **Code splitting:** Splits your app at dynamic `import()` boundaries (lazy routes, `@defer` blocks, on-demand libraries like PDF/Excel exporters) so users on `/login` never download the code for `/analytics`.

```typescript
// Code splitting a heavy library only when the user clicks "Export"
async function exportToExcel(rows: Row[]): Promise<void> {
  const { utils, writeFile } = await import("xlsx");
  const sheet = utils.json_to_sheet(rows);
  const book = utils.book_new();
  utils.book_append_sheet(book, sheet, "Report");
  writeFile(book, "report.xlsx");
}
```

---

### 🟢 Q6. What is `track` in `@for` (formerly `trackBy`), and why does it matter for list rendering?

> **Status:** ⬜ Not Reviewed

**Answer:**
`track` tells Angular how to identify each item in a list by a unique key. Without a stable key, replacing the array forces Angular to destroy and recreate every DOM node in the list instead of just updating the items that changed.

```html
<!-- Modern Angular (@for requires track) -->
@for (user of users(); track user.id) {
  <li>{{ user.name }}</li>
}

<!-- Legacy *ngFor syntax -->
<li *ngFor="let user of users; trackBy: trackByUserId">{{ user.name }}</li>
```

**Why it matters:**
- If you refresh a 200-row list and only 1 row changed, `track user.id` reuses the other 199 DOM nodes — preserving scroll position, input focus, and CSS transitions.
- **Avoid `track $index`** for lists that can be reordered, filtered, or have items inserted at the top — index tracking shifts every row's identity and causes unnecessary DOM updates (or wrong form state attached to the wrong row). Only use `track $index` for static lists that never reorder.

---

### 🟢 Q7. How do debounce and throttle help frontend performance, and when do you use each?

> **Status:** ⬜ Not Reviewed

**Answer:**
Both limit how often a function runs in response to high-frequency events (typing, scrolling, resizing), saving CPU work and network calls — they just differ in *when* they fire:

```text
Events:    ─a─b─c─d───────e─f────────────────▶ time
Debounce:  ───────────d─────────f────────────▶ (fires after N ms quiet)
Throttle:  ─a─────d───────e──────────────────▶ (at most once per N ms)
```

| Technique | How it works | Best for |
| --- | --- | --- |
| **Debounce** | Waits until the event stops firing for `N` ms, then runs once | Search-as-you-type API calls, form validation, window resize end |
| **Throttle** | Runs at most once every `N` ms while events keep firing | Scroll handlers, drag/mousemove updates, infinite-scroll checks |

```typescript
// RxJS / Angular search input: wait 300ms after typing stops, cancel stale requests
searchControl.valueChanges.pipe(
  debounceTime(300),
  distinctUntilChanged(),
  switchMap((query) => this.api.search(query)),
);
```

**Good to know:** For visual scroll/drag updates (like moving an element), prefer `requestAnimationFrame` over a fixed-ms throttle so updates align with the browser's 60/120 Hz paint cycle.

---

### 🟢 Q8. How does HTTP caching (`Cache-Control`, `ETag`, content hashing) speed up repeat visits?

> **Status:** ⬜ Not Reviewed

**Answer:**
HTTP caching lets the browser (and CDNs) reuse files it already downloaded instead of fetching them over the network again.

```text
main.a1b2c3.js (immutable) ──▶ Browser Cache HIT (0ms, no network)
index.html (no-cache)      ──▶ Server If-None-Match: ETag
                               ├─ Same    ──▶ 304 Not Modified (tiny)
                               └─ Changed ──▶ 200 OK (new HTML + hashes)
```

**The gold-standard caching strategy for SPAs (like Angular):**
1. **Versioned static assets (`main.a1b2c3d4.js`, `styles.9f8e7d6c.css`, images):**
   - Angular CLI automatically adds content hashes to filenames on production builds.
   - Serve with: `Cache-Control: public, max-age=31536000, immutable` (cache for 1 year; when you deploy new code, the filename hash changes so browsers fetch the new file immediately).
2. **`index.html` (the entry point):**
   - Never cache `index.html` for a long time, or users stay stuck on old JS hashes.
   - Serve with: `Cache-Control: no-cache` (meaning: *revalidate with the server via `ETag` before using the cached copy* — if unchanged, the server returns a tiny `304 Not Modified`).
3. **API responses:**
   - Use `Cache-Control: private, max-age=60` (or `stale-while-revalidate=300`) for cacheable user data, and `no-store` for sensitive data (banking, auth tokens).

---

### 🟡 Q9. How do you optimize LCP (Largest Contentful Paint) in a real frontend or Angular app?

> **Status:** ⬜ Not Reviewed

**Answer:**
LCP breaks down into four phases — **TTFB → Resource load delay → Resource load duration → Element render delay** — so you fix whichever phase is the bottleneck:

```text
|<- TTFB ->|<- Load Delay ->|<- Load Duration ->|<- Render Delay ->|
0ms                                                               LCP
```

1. **Speed up TTFB:** Use SSR/prerendering (`@angular/ssr`), put static pages and assets behind a CDN, and avoid slow blocking API calls before sending HTML.
2. **Make the LCP resource discoverable immediately:**
   - Put the hero `<img>` directly in the initial HTML (not injected late via JS or hidden behind a client-side API call).
   - Never put `loading="lazy"` or `@defer` on the LCP element.
   - Add `fetchpriority="high"` (or `priority` on Angular's `NgOptimizedImage`).
3. **Shrink the LCP resource:** Compress hero images with AVIF/WebP, serve responsive `srcset` sizes, and use an image CDN.
4. **Cut render delay:** Keep `<head>` CSS small, defer non-critical scripts, and avoid blocking the main thread with huge JS bundles before first paint.

---

### 🟡 Q10. How do you optimize INP (Interaction to Next Paint) and eliminate Long Tasks (> 50ms)?

> **Status:** ⬜ Not Reviewed

**Answer:**
**INP** measures the full time from when a user clicks, taps, or presses a key until the browser paints the updated frame. Anything blocking the main thread for more than **50ms** (a **Long Task**) delays that response.

An interaction has three parts: **Input delay** (waiting for an already-running task to finish) + **Processing duration** (your event handler) + **Presentation delay** (layout & paint).

```text
Click/Key                                                    Next Paint
|<- Input Delay ->|<- Processing Duration ->|<- Presentation ->|
|◀──────────────────────── INP (≤ 200ms) ─────────────────────▶|
```

**How to bring INP under 200ms:**
1. **Cut input delay:** Break up long initialization/hydration tasks (use incremental hydration in Angular, lazy-load heavy features, and yield to the main thread).
2. **Keep event handlers fast:**
   - Update only what's needed — use `OnPush`, Signals, and Zoneless Angular so a single click doesn't re-check the entire component tree.
   - Move expensive computations (sorting thousands of rows, parsing CSVs, image processing) into a **Web Worker**.
   - Avoid reading layout properties (`offsetHeight`, `getBoundingClientRect()`) right after writing styles inside click/input handlers.
3. **Keep the DOM small:** Giant DOM trees (> 1,500 nodes) make style recalculation and layout slow on every interaction. Use virtual scrolling for long lists and `content-visibility: auto` for off-screen sections.

---

### 🟡 Q11. How do you prevent CLS (Cumulative Layout Shift) across images, fonts, ads, and dynamic UI?

> **Status:** ⬜ Not Reviewed

**Answer:**
Layout shifts happen when visible elements move unexpectedly after the user has already started looking at or clicking the page. The fix is almost always **reserving space up front**.

| Common Cause of CLS | Fix |
| --- | --- |
| Images/videos without dimensions | Always set `width` and `height` attributes (or CSS `aspect-ratio`). |
| Late-loading banners, ads, or async widgets | Reserve a fixed `min-height` container or skeleton placeholder matching the final height. |
| Angular `@defer` blocks | Give `@placeholder` the same height/aspect ratio as the deferred component. |
| Web fonts swapping in with different widths | Use `font-display: optional` or match fallback metrics with `size-adjust` / `ascent-override`. |
| Inserting notifications/banners at the top of the page | Overlay toasts (`position: fixed`) instead of pushing page content down. |
| Animating `top`, `left`, `width`, `height` | Animate `transform` and `opacity` instead — they run on the compositor without triggering layout. |

---

### 🟡 Q12. What are `@defer` deferrable views in Angular, and how do triggers and `prefetch` cut initial bundle size?

> **Status:** ⬜ Not Reviewed

**Answer:**
`@defer` lets you lazy-load a part of a template — and all standalone components, directives, and pipes inside it — into a separate JS chunk that only downloads when a trigger fires.

```html
@defer (on viewport; prefetch on idle) {
  <app-heavy-chart [data]="chartData()" />
} @placeholder {
  <!-- Shown before the trigger fires; match final height to prevent CLS -->
  <div class="chart-skeleton" style="height: 360px"></div>
} @loading (after 100ms; minimum 300ms) {
  <!-- Avoids a quick spinner flash if the chunk loads in < 100ms -->
  <app-spinner />
} @error {
  <p>Couldn't load the chart.</p>
}
```

**Built-in triggers:**
- `on viewport` — When the placeholder enters the viewport (`IntersectionObserver`).
- `on interaction` — When the user clicks or focuses the placeholder.
- `on hover` — On `mouseenter` or `focusin`.
- `on idle` — When the browser is idle (`requestIdleCallback`).
- `on timer(2s)` — After a delay.
- `when condition()` — When a signal or boolean expression becomes truthy.

**Why `prefetch on idle` is so useful:** It downloads the JS chunk quietly while the browser is idle, so when the user scrolls down or clicks, the component renders with zero network wait.

---

### 🟡 Q13. How do `OnPush`, Signals, and Zoneless Angular reduce change detection work?

> **Status:** ⬜ Not Reviewed

**Answer:**
Default Zone.js change detection checks the **entire component tree** from top to bottom on every async event (clicks, timers, HTTP, mousemove). `OnPush`, Signals, and Zoneless narrow that down to only the components whose data actually changed.

```text
Default (checks whole tree)      OnPush + Signals (local CD)
        [App] *                          [App] (skip)
       /     \                          /     \
  [Nav] *   [List] *              [Nav]       [List] (skip)
              |                   (skip)        |
           [Row] *                           [Row] * (signal changed)
```

1. **`ChangeDetectionStrategy.OnPush`:** Skips an entire subtree unless an input reference changes, a DOM event fires inside it, an `async` pipe emits, or a Signal read in its template changes.
2. **Signals (`signal`, `computed`):** Angular knows *exactly* which component templates read which signals. When a signal updates, Angular marks only that component dirty — skipping ancestors and siblings that use `OnPush` (or Zoneless with `OnPush`) via local change detection.
3. **Zoneless Angular (`provideZonelessChangeDetection()`):** Removes Zone.js completely (~15–30 KB saved, zero monkey-patching of browser APIs, cleaner stack traces). Change detection runs only when Angular is explicitly notified (signal updates, template events, `async` pipe, `markForCheck()`).

```typescript
// ❌ Slow: getter runs on every change detection cycle
get activeUsers() {
  return this.users.filter((u) => u.active);
}

// ✅ Fast: computed() only recalculates when users() actually changes
readonly activeUsers = computed(() =>
  this.users().filter((u) => u.active),
);
```

---

### 🟡 Q14. What is layout thrashing (forced synchronous layout), and how do you avoid it?

> **Status:** ⬜ Not Reviewed

**Answer:**
**Layout thrashing** happens when JavaScript reads a geometric layout property (like `offsetHeight` or `getBoundingClientRect()`) right after changing a style, inside a loop. That forces the browser to pause JS and recalculate layout immediately — over and over in the same frame.

```text
Thrashing: [Write]─▶[Read]─▶(Reflow)─▶[Write]─▶[Read]─▶(Reflow) ...
Batched:   [Read]─▶[Read]─▶[Write]─▶[Write]─▶(1 Reflow at frame end)
```

```typescript
// ❌ Layout thrashing: write → read → write → read forces layout on every iteration
for (const card of cards) {
  card.style.width = `${card.offsetWidth + 10}px`; // Read forces layout after previous write
}

// ✅ Fixed: batch all reads first, then batch all writes
const widths = cards.map((card) => card.offsetWidth);
cards.forEach((card, i) => {
  card.style.width = `${widths[i] + 10}px`;
});
```

**In Angular:** Use **`afterRenderEffect`** (or `afterEveryRender`) with explicit `earlyRead` and `write` phases when integrating third-party DOM libraries (charts, tooltips, masonry grids) so Angular batches all reads before all writes across components automatically.

---

### 🟡 Q15. How does virtual scrolling (`@angular/cdk/scrolling`) work, and when should you use it?

> **Status:** ⬜ Not Reviewed

**Answer:**
**Virtual scrolling** renders only the rows currently visible in the viewport (plus a small buffer), recycling DOM nodes as the user scrolls. A 10,000-row table might only keep ~25 DOM elements alive instead of 10,000.

```html
<cdk-virtual-scroll-viewport itemSize="48" class="list-viewport">
  <div *cdkVirtualFor="let item of items(); trackBy: trackById" class="row">
    {{ item.name }}
  </div>
</cdk-virtual-scroll-viewport>
```

**When to use it:**
- Lists or tables with **hundreds or thousands** of rows where rendering all DOM nodes causes slow initial render, high memory usage, or janky scrolling.

**Trade-offs to mention in an interview:**
- Breaks native browser `Ctrl+F` find-in-page for off-screen rows (you'll need a custom search/filter input).
- Works easiest with fixed row heights (`itemSize`); variable row heights need measurement/autosize strategies.
- For smaller lists (under ~100–200 simple rows), pagination or CSS `content-visibility: auto` is simpler and has fewer edge cases.

---

### 🟡 Q16. What are resource hints (`preconnect`, `preload`, `prefetch`, `fetchpriority`) and compression (Brotli, Gzip, HTTP/2 & HTTP/3)?

> **Status:** ⬜ Not Reviewed

**Answer:**
Resource hints tell the browser what to fetch early (or later), and modern compression/protocols shrink what travels over the wire.

| Hint / Feature | What it does | Best use |
| --- | --- | --- |
| `<link rel="preconnect" href="...">` | Opens DNS + TCP + TLS connection early | Critical third-party origins (API, CDN, fonts) — limit to 2–4 origins |
| `<link rel="preload" as="image" href="...">` | Downloads a high-priority resource for the **current** page immediately | LCP hero image discovered late in CSS, critical font |
| `<link rel="prefetch" href="...">` | Downloads a low-priority resource for a **likely next** navigation while idle | Next page's JS chunk or data |
| `fetchpriority="high"` / `"low"` | Hints relative download priority to the browser | `high` on LCP hero `<img>`; `low` on carousel slides off-screen |

**Compression & transport:**
- **Brotli (`br`):** 15–25% smaller than Gzip for JS, CSS, and HTML. Serve pre-compressed `.br` assets from your CDN with Gzip as fallback.
- **HTTP/2 & HTTP/3:** Multiplex many requests over one connection (so you don't need old hacks like domain sharding or CSS sprites). HTTP/3 (QUIC) also reduces connection setup time and avoids head-of-line blocking on lossy mobile networks.

---

### 🟡 Q17. How do you prevent redundant network requests (request deduplication, `shareReplay`, client caching)?

> **Status:** ⬜ Not Reviewed

**Answer:**
When multiple components mount at once and each asks for the same data (like `/api/me` or `/api/config`), you can easily fire duplicate HTTP calls unless you deduplicate and cache them.

```typescript
@Injectable({ providedIn: "root" })
export class ConfigService {
  private readonly http = inject(HttpClient);

  // Deduplicates concurrent subscribers and caches the response
  readonly config$ = this.http.get<AppConfig>("/api/config").pipe(
    shareReplay({ bufferSize: 1, refCount: false }),
  );
}
```

**Other ways to cut redundant calls:**
- **Stale-while-revalidate / query caching:** Use TanStack Query or a SignalStore cache so navigating back to a screen shows cached data immediately and refreshes only when stale.
- **Cancel superseded requests:** Use `switchMap` (RxJS) or `AbortController` (`fetch`) so rapid filter/search changes cancel in-flight requests you no longer need.
- **Angular SSR Transfer Cache:** `provideClientHydration()` enables GET/HEAD transfer caching by default (reusing server-fetched responses during hydration); use `withHttpTransferCacheOptions()` to customize it (e.g., include POST or headers).
- **Watch out for `shareReplay` on error:** If a `shareReplay(1)` observable errors, it replays the error to future subscribers unless you catch/reset it.

---

### 🔴 Q18. How do you profile and fix a performance regression step by step (DevTools, Lighthouse, Angular DevTools)?

> **Status:** ⬜ Not Reviewed

**Answer:**
Always **measure first, change one thing at a time, and re-measure** — guessing wastes time and often adds complexity without fixing the real bottleneck.

**Step 1 — Reproduce under realistic conditions:**
- Test a **production build** (`ng build`, never `ng serve` dev mode — dev mode skips optimizations and runs double checks).
- Use **Incognito** (no browser extensions) with **4x CPU throttling** and **Slow 4G** in DevTools to mimic mid-tier mobile devices.

**Step 2 — Pick the right profiler:**

| Tool | What to look for |
| --- | --- |
| **Lighthouse** | Baseline LCP, CLS, TBT (lab proxy for INP), unused JS/CSS, unoptimized images. |
| **Chrome Performance tab** | Red-flagged Long Tasks (> 50ms), purple Layout spikes (thrashing), and slow JS flamegraphs. |
| **Angular DevTools Profiler** | Which components ran change detection, ms per cycle, and what triggered it. |
| **Chrome Memory tab** | Heap snapshots before/after repeating an action to spot detached DOM nodes or leaks. |

**Step 3 — Fix the biggest bottleneck & guard against regressions:**
- Fix the #1 item on the flamegraph (usually excessive CD, a huge unsplit library, a heavy template expression, or an unindexed list).
- Re-run the same trace to verify the win, then lock it in with CI bundle budgets or Lighthouse CI.

---

### 🔴 Q19. How do you find and fix memory leaks in JavaScript and Angular apps?

> **Status:** ⬜ Not Reviewed

**Answer:**
A memory leak happens when objects you no longer need stay reachable in memory, so the garbage collector can't free them. In long-lived SPAs, leaks slowly bloat RAM and trigger frequent GC pauses that make the UI stutter.

**Top culprits in Angular & JS apps:**
1. **Forgotten RxJS subscriptions** (long-lived streams like `Subject`, `interval`, router events, WebSockets):
   - Fix with `takeUntilDestroyed()`, `toSignal()`, or the `async` pipe.
2. **Global event listeners & timers:** `window.addEventListener`, `ResizeObserver`, `setInterval` not cleaned up in `DestroyRef.onDestroy()`.
3. **Detached DOM nodes held in JS closures or third-party widgets** (charts, maps, editors not `.destroy()`ed on component destroy).
4. **Unbounded in-memory caches:** Maps/arrays or `RouteReuseStrategy` handles that grow forever without LRU eviction.

**How to hunt a leak in Chrome DevTools:**
1. Open **Memory → Heap snapshot** and take **Snapshot 1** on Page A.
2. Navigate to Page B and back to Page A 3–5 times, click **Collect garbage** (trash icon), and take **Snapshot 2**.
3. Switch to **Comparison**, filter by `Detached` or your component class name, and inspect **Retainers** to find the reference keeping it alive.

---

### 🔴 Q20. How do you break up heavy main-thread work (`scheduler.yield()`, `requestAnimationFrame`, Web Workers)?

> **Status:** ⬜ Not Reviewed

**Answer:**
The browser's main thread handles JS execution, user input, layout, and painting all in one queue. If a JS function runs for 300ms straight, clicks and animations freeze for 300ms. You have three main tools to keep the UI responsive:

1. **Yield between chunks with `scheduler.yield()`:**
   - Splits a long loop into smaller chunks so the browser can handle pending user clicks and paint frames in between, then resumes your work with priority.

```typescript
const yieldToMain = () =>
  (globalThis as any).scheduler?.yield
    ? (globalThis as any).scheduler.yield()
    : new Promise((r) => setTimeout(r, 0));

async function processItems(items: Item[]): Promise<void> {
  let deadline = performance.now() + 40;
  for (const item of items) {
    heavyTransform(item);
    if (performance.now() >= deadline) {
      await yieldToMain();
      deadline = performance.now() + 40;
    }
  }
}
```

2. **Offload pure CPU work to a Web Worker:**
   - Runs on a separate OS thread so it **never** blocks the main thread (great for CSV/JSON parsing, full-text search, encryption, image/PDF generation).
   - **Trade-off:** Workers can't touch the DOM, and passing huge objects via `postMessage` has structured-clone cost (use `Transferable` `ArrayBuffer`s for large binary data).
3. **Sync visual DOM updates with `requestAnimationFrame`:**
   - Schedule animations or scroll-driven measurements right before the next paint instead of firing on every raw event.

---

### 🔴 Q21. How do SSR, prerendering (SSG), streaming, and incremental hydration affect TTFB, LCP, and INP?

> **Status:** ⬜ Not Reviewed

**Answer:**
Rendering strategy directly trades off server cost, freshness, and Core Web Vitals:

```text
CSR:        [TTFB][===JS + API===][LCP + Interactive]
SSR:        [==Server==][TTFB][LCP][===Full Hydrate===][Interactive]
Streaming:  [TTFB][Shell][Chunk 2..N LCP][==Hydrate==][Interactive]
Incr. Hydr: [==Server==][TTFB][LCP][Core Ready]  ...hydrate on demand
```

| Strategy | TTFB | LCP | INP (during load) | Best for |
| --- | --- | --- | --- | --- |
| **CSR (SPA)** | Fast (static shell) | Slow (waits for JS + API) | Delayed until bundle executes | Auth-gated dashboards, internal tools |
| **SSG / Prerendering** | Fastest (CDN edge) | Fastest | Good (still needs hydration) | Marketing pages, docs, blogs |
| **SSR** | Slower (server renders per request) | Fast (HTML arrives ready) | Can suffer if full-page hydration blocks main thread | Dynamic, SEO-critical pages |
| **Streaming SSR** | Fast (flushes `<head>` + shell immediately) | Fast (slow chunks stream as data resolves) | Better than blocking SSR (still needs hydration) | Data-heavy pages with slow secondary sections |
| **SSR + Incremental Hydration** | Same as SSR | Fast | Much better — only hydrates interactive islands on demand | Large, content + interactive Angular apps |

**Why Streaming SSR & Incremental Hydration (`withIncrementalHydration()` in Angular) matter:**
- **Streaming SSR** avoids holding back the entire HTML response for one slow API call: the server flushes `<head>` and the page shell immediately (cutting TTFB) and streams deferred sections as data resolves.
- **Incremental Hydration** pairs `@defer (hydrate on viewport)` or `@defer (hydrate on interaction)` so server-rendered HTML stays visible immediately while Angular skips downloading and hydrating off-screen or untouched widgets until the user actually interacts with them — keeping INP low.

---

### 🔴 Q22. How do you analyze and enforce bundle budgets in CI (esbuild metafile, `source-map-explorer`, `angular.json` budgets)?

> **Status:** ⬜ Not Reviewed

**Answer:**
Performance degrades quietly one PR at a time (someone imports `moment.js` or a full icon pack and adds 200 KB). The fix is making bundle size visible and failing CI when it regresses.

**1. Inspect what's actually inside your bundle:**
- **Angular (esbuild / application builder):** Run `ng build --stats-json` to emit an esbuild metafile at `dist/<app>/stats.json`, then inspect it in **esbuild Bundle Size Analyzer** (not `webpack-bundle-analyzer`, which expects webpack stats). Alternatively, build with `ng build --source-map` and run `npx source-map-explorer dist/<app>/browser/*.js`.

**2. Enforce hard limits in `angular.json`:**
```json
"budgets": [
  {
    "type": "initial",
    "maximumWarning": "300kb",
    "maximumError": "500kb"
  },
  {
    "type": "anyComponentStyle",
    "maximumWarning": "4kb",
    "maximumError": "8kb"
  }
]
```

**3. Automate in CI:**
- Fail the PR build if `ng build` exceeds `maximumError`.
- Run **Lighthouse CI** or a bundle-diff GitHub Action that comments `+42 KB (+8%)` directly on the PR so reviewers catch regressions before merge.

---

### 🔴 Q23. What is the difference between lab data (Lighthouse) and field data (RUM / CrUX), and why do they disagree?

> **Status:** ⬜ Not Reviewed

**Answer:**
**Lab data** is a controlled test run on one simulated device/network (like Lighthouse or WebPageTest). **Field data** (RUM — Real User Monitoring, or Google's **CrUX** dataset) measures what actual users experience across real devices, networks, and caches.

| | Lab Data (Lighthouse / WebPageTest) | Field Data (RUM / CrUX) |
| --- | --- | --- |
| **Environment** | Fixed simulated CPU & network | Real mix of low-end phones, flaky 4G, high-end laptops |
| **User interactions** | Only loads the page (can't measure real INP — uses TBT instead) | Measures real clicks, typing, scrolling (real INP & full-session CLS) |
| **Cache & auth** | Usually cold cache, logged-out page | Mix of warm caches, logged-in states, third-party scripts/A-B tests |
| **Best for** | Debugging locally and catching regressions in CI | Knowing how users actually experience your site & SEO ranking |

**Why they often disagree:**
- A page can score **95 in Lighthouse** and still fail Core Web Vitals in the field if real users interact with a slow dropdown (bad INP), scroll down to shifting lazy widgets (bad CLS), or load personalized data behind login that Lighthouse never saw.
- **Rule of thumb:** Use **field data** (e.g., `web-vitals` JS library sent to your analytics + Search Console CrUX) to decide *what* to fix, and **lab data** to debug *why* it's slow and verify the fix.

---

### 🔴 Q24. How do you optimize a sluggish data-heavy enterprise dashboard end to end?

> **Status:** ⬜ Not Reviewed

**Answer:**
Tackle it in order of impact — **measure → rendering → DOM → network → bundle**:

1. **Measure first:** Profile a production build with Chrome Performance + Angular DevTools to pinpoint LCP, INP, or memory leaks (see Q18, Q19).
2. **Stop wasted re-renders:** Use `OnPush` + Signals/Zoneless, replace template getters with `computed()`/pure pipes, and run high-frequency listeners outside Angular if still on Zone.js (see Q13).
3. **Cut DOM size:** Virtualize large tables/lists with `@angular/cdk/scrolling` and use stable unique IDs in `@for (...; track row.id)` (see Q6, Q15).
4. **Cut JS & network payload:** Lazy-load routes and `@defer` heavy widgets, deduplicate shared API calls, paginate/filter server-side, and serve Brotli (see Q4, Q12, Q16, Q17).
5. **Prevent regressions:** Enforce `angular.json` bundle budgets in CI and track real-user p75 LCP/INP/CLS with RUM (see Q22, Q23).
