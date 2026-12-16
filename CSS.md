# 🚀 CSS Interview Preparation Guide

> 🟢 Easy | 🟡 Medium | 🔴 Advanced

---

## Table of Contents

- [🟢 Q1 - What is the difference between `em`, `rem`, `px`, `%`, `vw`, and `vh`?](#-q1-what-is-the-difference-between-em-rem-px--vw-and-vh)
- [🟢 Q2 - Explain the CSS box model and `box-sizing: border-box`.](#-q2-explain-the-css-box-model-and-box-sizing-border-box)
- [🟢 Q3 - How does CSS specificity work?](#-q3-how-does-css-specificity-work)
- [🟢 Q4 - What is the difference between `position: relative`, `absolute`, `fixed`, and `sticky`?](#-q4-what-is-the-difference-between-position-relative-absolute-fixed-and-sticky)
- [🟢 Q5 - What is the difference between Flexbox and CSS Grid?](#-q5-what-is-the-difference-between-flexbox-and-css-grid)
- [🟢 Q6 - How do alignment and centering work in Flexbox and Grid (`justify-*`, `align-*`, `place-*`)?](#-q6-how-do-alignment-and-centering-work-in-flexbox-and-grid-justify--align--place-)
- [🟢 Q7 - What is the difference between `display: none`, `visibility: hidden`, `opacity: 0`, and `.sr-only`?](#-q7-what-is-the-difference-between-display-none-visibility-hidden-opacity-0-and-sr-only)
- [🟢 Q8 - What is the CSS cascade, and how does it differ from specificity?](#-q8-what-is-the-css-cascade-and-how-does-it-differ-from-specificity)
- [🟢 Q9 - What is the difference between `inline`, `inline-block`, and `block` display values?](#-q9-what-is-the-difference-between-inline-inline-block-and-block-display-values)
- [🟢 Q10 - What are pseudo-classes vs pseudo-elements (`:hover` vs `::before`)?](#-q10-what-are-pseudo-classes-vs-pseudo-elements-hover-vs-before)
- [🟢 Q11 - What is margin collapsing and how does it work?](#-q11-what-is-margin-collapsing-and-how-does-it-work)
- [🟢 Q12 - What are CSS combinators (`>`, `+`, `~`, descendant space)?](#-q12-what-are-css-combinators----descendant-space)
- [🟢 Q13 - What is a CSS reset / normalize.css, and why use one?](#-q13-what-is-a-css-reset--normalizecss-and-why-use-one)
- [🟢 Q14 - What is the difference between `overflow: hidden`, `clip`, `scroll`, and `auto`?](#-q14-what-is-the-difference-between-overflow-hidden-clip-scroll-and-auto)
- [🟢 Q15 - What is `aspect-ratio` and what problem does it solve?](#-q15-what-is-aspect-ratio-and-what-problem-does-it-solve)
- [🟢 Q16 - What is the difference between `:focus`, `:focus-visible`, and `:focus-within`?](#-q16-what-is-the-difference-between-focus-focus-visible-and-focus-within)

- [🟡 Q17 - How do `flex-grow`, `flex-shrink`, `flex-basis` (`flex: 1` vs `auto` vs `none`), and `min-width: 0` work in Flexbox?](#-q17-how-do-flex-grow-flex-shrink-flex-basis-flex-1-vs-auto-vs-none-and-min-width-0-work-in-flexbox)
- [🟡 Q18 - What is a Block Formatting Context (BFC), and what problems does it solve?](#-q18-what-is-a-block-formatting-context-bfc-and-what-problems-does-it-solve)
- [🟡 Q19 - What is a stacking context and why does `z-index` sometimes "not work"?](#-q19-what-is-a-stacking-context-and-why-does-z-index-sometimes-not-work)
- [🟡 Q20 - How do `inherit`, `initial`, `unset`, `revert`, and `revert-layer` differ?](#-q20-how-do-inherit-initial-unset-revert-and-revert-layer-differ)
- [🟡 Q21 - What are CSS custom properties (and `@property` typed variables) and how do they work?](#-q21-what-are-css-custom-properties-and-property-typed-variables-and-how-do-they-work)
- [🟡 Q22 - What are CSS methodologies like BEM, utility-first (Tailwind), and modern native CSS (`@layer`/`@scope`)? How do they compare?](#-q22-what-are-css-methodologies-like-bem-utility-first-tailwind-and-modern-native-css-layerscope-how-do-they-compare)
- [🟡 Q23 - How does Angular's view encapsulation work?](#-q23-how-does-angulars-view-encapsulation-work)
- [🟡 Q24 - What is the difference between CSS animations and JS animations?](#-q24-what-is-the-difference-between-css-animations-and-js-animations)
- [🟡 Q25 - What is the difference between CSS transitions and CSS animations (`@keyframes`)?](#-q25-what-is-the-difference-between-css-transitions-and-css-animations-keyframes)
- [🟡 Q26 - How do media queries work, and what is mobile-first vs desktop-first CSS?](#-q26-how-do-media-queries-work-and-what-is-mobile-first-vs-desktop-first-css)
- [🟡 Q27 - What are CSS Grid's `fr` unit, `minmax()`, and `auto-fit` vs `auto-fill`?](#-q27-what-are-css-grids-fr-unit-minmax-and-auto-fit-vs-auto-fill)
- [🟡 Q28 - What are `clamp()`, `min()`, and `max()` used for in responsive design?](#-q28-what-are-clamp-min-and-max-used-for-in-responsive-design)
- [🟡 Q29 - What are CSS logical properties (`margin-inline`, `padding-block`) vs physical ones?](#-q29-what-are-css-logical-properties-margin-inline-padding-block-vs-physical-ones)
- [🟡 Q30 - What is `will-change` and when should (and shouldn't) you use it?](#-q30-what-is-will-change-and-when-should-and-shouldnt-you-use-it)
- [🟡 Q31 - What is `clip-path` and how does it differ from `mask`?](#-q31-what-is-clip-path-and-how-does-it-differ-from-mask)
- [🟡 Q32 - What are `:is()`, `:where()`, and `:has()`?](#-q32-what-are-is-where-and-has)
- [🟡 Q33 - What is native CSS nesting, and how does it differ from Sass nesting?](#-q33-what-is-native-css-nesting-and-how-does-it-differ-from-sass-nesting)
- [🟡 Q34 - What is CSS subgrid, and how does it differ from regular Grid?](#-q34-what-is-css-subgrid-and-how-does-it-differ-from-regular-grid)
- [🟡 Q35 - What are container queries (`@container`), container query units (`cqi`/`cqw`), and style queries?](#-q35-what-are-container-queries-container-container-query-units-cqicqw-and-style-queries)
- [🟡 Q36 - What are the viewport units `svh`, `lvh`, and `dvh`, and why were they introduced?](#-q36-what-are-the-viewport-units-svh-lvh-and-dvh-and-why-were-they-introduced)
- [🟡 Q37 - What is `scroll-snap`, and how do you build a snapping carousel with pure CSS?](#-q37-what-is-scroll-snap-and-how-do-you-build-a-snapping-carousel-with-pure-css)
- [🟡 Q38 - What are `prefers-color-scheme` and `prefers-reduced-motion`, and how do you design for them?](#-q38-what-are-prefers-color-scheme-and-prefers-reduced-motion-and-how-do-you-design-for-them)
- [🟡 Q39 - What are CSS color spaces like `oklch()` and `lab()`, and why are they replacing `rgb()`/`hsl()`?](#-q39-what-are-css-color-spaces-like-oklch-and-lab-and-why-are-they-replacing-rgbhsl)
- [🟡 Q40 - How do `color-mix()`, relative color syntax, and `light-dark()` simplify theming?](#-q40-how-do-color-mix-relative-color-syntax-and-light-dark-simplify-theming)
- [🟡 Q41 - What modern CSS properties solve classic layout and typography glitches (`text-wrap`, `scrollbar-gutter`, `overscroll-behavior`, `field-sizing`, individual transforms)?](#-q41-what-modern-css-properties-solve-classic-layout-and-typography-glitches-text-wrap-scrollbar-gutter-overscroll-behavior-field-sizing-individual-transforms)
- [🟡 Q42 - How does web font loading (`@font-face`, `font-display`, variable fonts, `size-adjust`) affect performance and CLS?](#-q42-how-does-web-font-loading-font-face-font-display-variable-fonts-size-adjust-affect-performance-and-cls)

- [🔴 Q43 - Explain the rendering pipeline: Layout, Paint, Composite.](#-q43-explain-the-rendering-pipeline-layout-paint-composite)
- [🔴 Q44 - What is CSS containment (`contain`, `content-visibility: auto`) and how does it improve performance?](#-q44-what-is-css-containment-contain-content-visibility-auto-and-how-does-it-improve-performance)
- [🔴 Q45 - What are CSS cascade layers (`@layer`), and how do they interact with unlayered CSS and `!important`?](#-q45-what-are-css-cascade-layers-layer-and-how-do-they-interact-with-unlayered-css-and-important)
- [🔴 Q46 - How do you animate to/from `display: none` and `height: auto` in modern CSS (`@starting-style`, `allow-discrete`, `interpolate-size`)?](#-q46-how-do-you-animate-tofrom-display-none-and-height-auto-in-modern-css-starting-style-allow-discrete-interpolate-size)
- [🔴 Q47 - What are CSS scroll-driven animations (`scroll()`, `view()`, `animation-range`)?](#-q47-what-are-css-scroll-driven-animations-scroll-view-animation-range)
- [🔴 Q48 - What is CSS Anchor Positioning (`anchor-name`, `anchor()`, `@position-try`)?](#-q48-what-is-css-anchor-positioning-anchor-name-anchor-position-try)
- [🔴 Q49 - How does the View Transitions API (`view-transition-name`, `::view-transition-*`, `@view-transition`) work?](#-q49-how-does-the-view-transitions-api-view-transition-name-view-transition--view-transition-work)
- [🔴 Q50 - What is `@scope` (native CSS scoping and donut scope)?](#-q50-what-is-scope-native-css-scoping-and-donut-scope)
- [🔴 Q51 - How do you architect a design token system (with Angular / SSR theme-flash handling)?](#-q51-how-do-you-architect-a-design-token-system-with-angular--ssr-theme-flash-handling)
- [🔴 Q52 - What is critical CSS, and how do you extract/inline it for performance?](#-q52-what-is-critical-css-and-how-do-you-extractinline-it-for-performance)
- [🔴 Q53 - What is the difference between CSS Modules, CSS-in-JS, and Shadow DOM scoping?](#-q53-what-is-the-difference-between-css-modules-css-in-js-and-shadow-dom-scoping)
- [🔴 Q54 - What are Scroll-State Container Queries (`container-type: scroll-state`)?](#-q54-what-are-scroll-state-container-queries-container-type-scroll-state)
- [🔴 Q55 - How do `linear()` spring easing and modern CSS math (`sin()`, `cos()`, `round()`, `progress()`) work?](#-q55-how-do-linear-spring-easing-and-modern-css-math-sin-cos-round-progress-work)
- [🔴 Q56 - How do customizable `<select>` (`appearance: base-select`) and pure-CSS carousels (`::scroll-button()`, `::scroll-marker`) work?](#-q56-how-do-customizable-select-appearance-base-select-and-pure-css-carousels-scroll-button-scroll-marker-work)
- [🔴 Q57 - What are CSS `if()`, typed `attr()`, `sibling-index()`, and custom `@function`?](#-q57-what-are-css-if-typed-attr-sibling-index-and-custom-function)
- [🔴 Q58 - What are native CSS Masonry (`display: grid-lanes`) and `reading-flow`?](#-q58-what-are-native-css-masonry-display-grid-lanes-and-reading-flow)
- [🔴 Q59 - How do `text-box-trim`, `contrast-color()`, `corner-shape`, and `clip-path: shape()` work?](#-q59-how-do-text-box-trim-contrast-color-corner-shape-and-clip-path-shape-work)
- [🔴 Q60 - What are the CSS Custom Highlight API (`::highlight()`) and the `:open` pseudo-class?](#-q60-what-are-the-css-custom-highlight-api-highlight-and-the-open-pseudo-class)

---

### 🟢 Q1. What is the difference between `em`, `rem`, `px`, `%`, `vw`, and `vh`?

**Answer:**
These are the core CSS units for sizing. Each resolves against a different reference.

| Unit | Relative to | Use case |
|---|---|---|
| `px` | Fixed — 1px is a CSS pixel (a device-independent reference pixel) | Borders, crisp hairlines, exact icon sizes. Scales with **page zoom**, but ignores the user's **browser default font-size preference** |
| `em` | On `font-size`: **parent's** computed `font-size`. On all other properties (`padding`, `margin`, `width`): **current element's** own computed `font-size` | Component padding/margins that should scale proportionally with the component's own text size |
| `rem` | The `font-size` of the root element (`<html>`) | Default for typography and spacing — respects user font-size settings with no compounding |
| `%` | `font-size`: parent's `font-size`. `width`/`height`: containing block's dimension (`padding`/`margin` % are always relative to containing block's **width**) | Flowing, container-relative layouts |
| `vw` | 1% of viewport width | Full-width hero sections, fluid type (paired with `clamp()`) |
| `vh` | 1% of viewport height (see Q36 for mobile `svh`/`lvh`/`dvh`) | Full-height layouts, viewport-aligned sections |

**Gotcha 1 — `em` compounding:** Because `em` on `font-size` resolves against the parent's computed `font-size`, nesting `.list { font-size: 1.2em }` three levels deep yields `1.2³ = 1.728×` the base size. Use `rem` for `font-size` to avoid compounding, and reserve `em` for element-local spacing (e.g., `padding: 0.5em 1em` on a button).

**Gotcha 2 — `px` vs accessibility settings:** A common myth is that `px` doesn't scale with browser zoom — it **does** scale with full-page zoom (`Ctrl`/`Cmd` + `+`). What `px` ignores is the user's **default browser font-size setting** (e.g., changing the browser default from `16px` to `24px`) or text-only zoom. Using `rem` for font sizes and spacing respects that preference automatically.

**Gotcha 3 — `vmin` / `vmax`:** Resolve to 1% of the smaller or larger viewport dimension respectively — handy for orientation-independent shapes:

```css
.responsive-square { width: 50vmin; height: 50vmin; }
```

*(See Q36 for modern mobile viewport units `svh`/`lvh`/`dvh` and Q35 for container query units `cqi`/`cqw`.)*

---

### 🟢 Q2. Explain the CSS box model and `box-sizing: border-box`.

**Answer:**
Every rendered element is a rectangular box made of four concentric layers, outside to inside:

- **Margin** — transparent outer space separating the box from neighbors. Never included in `width`/`height` under any `box-sizing` value.
- **Border** — the visible edge around padding and content.
- **Padding** — inner space between the border and the content.
- **Content** — the actual text, images, or child elements.

**`box-sizing` controls what `width` and `height` measure:**

| | `content-box` (default) | `border-box` |
|---|---|---|
| `width: 200px` | Content is 200px; padding + border **add on top** | Content shrinks so total (`content + padding + border`) = 200px |
| With `padding: 20px; border: 2px solid` | Renders **244px** wide | Stays **exactly 200px** wide (content = 156px) |

```css
/* content-box: 200 + 40 + 4 = 244px total */
.box-default { box-sizing: content-box; width: 200px; padding: 20px; border: 2px solid; }

/* border-box: still 200px total */
.box-sane { box-sizing: border-box; width: 200px; padding: 20px; border: 2px solid; }
```

**Critical caveat — margin is never included in either mode.** `border-box` only folds padding and border into `width`/`height`; margin always sits outside the box.

**Industry-standard reset:**

```css
*, *::before, *::after { box-sizing: border-box; }
```

---

### 🟢 Q3. How does CSS specificity work?

**Answer:**
When multiple rules match the same element and tie on cascade origin and layer (see Q8, Q45), the browser compares their **specificity** — a 3-column tuple `(ID, Class, Element)` (plus inline `style` sitting above selector specificity):

| Tier | Counts | Examples |
|---|---|---|
| Inline `style` | Highest (beats any selector) | `style="color: red"` |
| **A (ID)** | ID selectors | `#nav` |
| **B (Class)** | Classes, attributes, pseudo-classes | `.item`, `[type="text"]`, `:hover`, `:first-child` |
| **C (Element)** | Type selectors, pseudo-elements | `div`, `::before`, `::after` |

**Comparison is column by column, never summed.** A single ID `(1,0,0)` beats *any* number of classes: `(0,50,0)` still loses to `(1,0,0)`. This is why ID selectors are discouraged for styling — they're hard to override without another ID or `!important`.

```css
/* (1,1,0) wins over (0,3,0) — the ID column decides first */
#nav .item:hover { color: red; }
.foo .bar .baz   { color: blue; }
```

**Zero-specificity selectors:** `*` (universal), combinators (`>`, `+`, `~`, space), and `:where(...)` contribute `(0,0,0)` to specificity. Meanwhile `:is()`, `:not()`, and `:has()` take the specificity of their **most specific argument** (see Q32).

**Pseudo-class vs pseudo-element gotcha:** `:hover` is a pseudo-class → column **B** `(0,1,0)`. `::before` is a pseudo-element → column **C** `(0,0,1)`.

**Tiebreakers:** If specificity is identical, **source order** wins (the later rule in the stylesheet). `!important` operates at the cascade origin/layer level, not inside specificity (see Q45).

---

### 🟢 Q4. What is the difference between `position: relative`, `absolute`, `fixed`, and `sticky`?

**Answer:**

| Value | Reference (Containing Block) | Document Flow |
|---|---|---|
| `static` (default) | Normal document flow | In flow; `top`/`right`/`bottom`/`left`/`z-index` have no effect |
| `relative` | **Its own** normal position in flow | Stays in flow (original space reserved); offsets shift it visually |
| `absolute` | Nearest **positioned ancestor** (anything other than `static`), or initial containing block | Removed from flow; anchored to that ancestor's padding box |
| `fixed` | The **viewport** (unless trapped by an ancestor — see Gotcha 2) | Removed from flow; stays put while scrolling |
| `sticky` | Nearest scrolling ancestor (scrollport) | Acts `relative` until scroll crosses its offset threshold, then sticks within its parent's bounds |

**Gotcha 1 — `position: relative` as an anchor:** Setting `position: relative` with no offsets just establishes the containing block for `position: absolute` descendants:

```css
.card { position: relative; }
.card__badge { position: absolute; inset-block-start: 8px; inset-inline-end: 8px; }
```

**Gotcha 2 — `fixed` can be trapped:** An ancestor with `transform`, `filter`, `backdrop-filter`, `perspective`, `contain: layout`/`paint`, or `will-change` (for those properties) creates a new containing block for `position: fixed` descendants, causing a "fixed" element to scroll with that ancestor instead of staying pinned to the viewport.

**Gotcha 3 — Why `sticky` breaks (and the `overflow: clip` fix):** `position: sticky` requires (1) a threshold (`top: 0`, etc.) and (2) **no ancestor with `overflow: hidden`, `scroll`, or `auto`** between the sticky element and its scroll container. If you need to clip horizontal overflow on an ancestor without breaking `sticky`, use **`overflow: clip`** (see Q14):

```css
.page-wrapper { overflow-x: clip; } /* clips without creating a scroll container */
.header { position: sticky; top: 0; }
```

---

### 🟢 Q5. What is the difference between Flexbox and CSS Grid?

**Answer:**
Both are modern layout systems, designed for different dimensions and mental models:

| | Flexbox | CSS Grid |
|---|---|---|
| Dimension | **1D** — lays out along one axis at a time (row **or** column) | **2D** — controls rows **and** columns simultaneously |
| Mental model | **Content-driven** — items size from their content and flex to fit | **Layout-driven** — define tracks/areas first, then place content into them |
| Best for | Component-level UI: navbars, button groups, toolbars, media objects | Page/app shells, dashboards, card grids, overlapping layers |
| Wrapping | Wrapped lines are independent; columns don't align across wrapped rows | Full 2D track alignment across rows and columns (plus `subgrid`, Q34) |

**Rule of thumb:** Use Flexbox when you want items to flow and size along a single axis (even if they wrap). Use Grid when you need alignment across *both* axes, explicit column/row tracks, or named regions. They work great together — Grid for the overall page/card layout, Flexbox inside individual cards/navbars.

```css
/* Flexbox — 1D toolbar */
.toolbar { display: flex; gap: 8px; align-items: center; }

/* Grid — 2D page shell */
.dashboard {
  display: grid;
  grid-template-columns: 240px 1fr 1fr;
  grid-template-rows: auto 1fr;
  grid-template-areas:
    "sidebar main main"
    "sidebar footer footer";
}
```

---

### 🟢 Q6. How do alignment and centering work in Flexbox and Grid (`justify-*`, `align-*`, `place-*`)?

**Answer:**
CSS Box Alignment uses a consistent 2-axis × 3-target matrix across Flexbox and Grid:

| Prefix | Axis |
|---|---|
| `justify-*` | **Main / Inline axis** (horizontal in default LTR row layout) |
| `align-*` | **Cross / Block axis** (vertical in default LTR row layout) |
| `place-*` | Shorthand for `<align-*> <justify-*>` (e.g., `place-items: center`) |

| Suffix | What it aligns | Flexbox | Grid |
|---|---|---|---|
| `*-content` | Distributes **extra container space** between/around tracks or wrapped flex lines | `justify-content`, `align-content` (multi-line only) | `justify-content`, `align-content` |
| `*-items` | Aligns **items inside their cells / flex line** (set on container) | `align-items` only (`justify-items` is ignored in Flex) | `justify-items`, `align-items`, `place-items` |
| `*-self` | Overrides `*-items` for **one specific child** (set on item) | `align-self` only (use `margin-inline: auto` on main axis) | `justify-self`, `align-self`, `place-self` |

**Modern centering idioms:**

```css
/* 1. Grid one-liner (simplest for single or stacked children) */
.center-grid {
  display: grid;
  place-items: center; /* align-items: center + justify-items: center */
}

/* 2. Flexbox (great for multiple inline/column children with gap) */
.center-flex {
  display: flex;
  justify-content: center;
  align-items: center;
}

/* 3. Auto margins inside Flex/Grid (absorbs remaining space on either axis!) */
.flex-container { display: flex; }
.push-right { margin-inline-start: auto; }
.center-child { margin: auto; } /* centers both horizontally AND vertically */
```

**Gotcha:** In Flexbox, `flex-direction: column` swaps the axes — `justify-content` becomes vertical and `align-items` becomes horizontal. In Grid, `justify-*` is always inline and `align-*` is always block regardless of content.

---

### 🟢 Q7. What is the difference between `display: none`, `visibility: hidden`, `opacity: 0`, and `.sr-only`?

**Answer:**
Each hides an element differently across layout, rendering, pointer events, and accessibility:

| Property / Pattern | Occupies space? | Rendering stage triggered | In accessibility tree (screen readers)? | Focusable / clickable? | Children can override? |
|---|---|---|---|---|---|
| `display: none` | **No** | Layout + Paint + Composite | **No** | **No** | No |
| `visibility: hidden` | **Yes** | **Paint** + Composite (no Layout/Reflow) | **No** | **No** | **Yes** (`visibility: visible`) |
| `opacity: 0` | **Yes** | **Composite** only | **Yes** | **Yes** (unless `pointer-events: none` / `inert`) | No (children stay `0`) |
| `.sr-only` (visually hidden) | No visual space (1×1px clipped) | Paint | **Yes** (intended for screen readers) | Yes (if interactive, e.g. skip link) | — |

```css
/* Standard accessible visually-hidden utility (keeps text for screen readers) */
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip-path: inset(50%);
  white-space: nowrap;
  border: 0;
}
```

**Two common interview gotchas:**
1. **`visibility: hidden` does NOT cause a reflow** — the element's box geometry stays intact, so only Paint/Composite runs. And it *does* remove the element from the tab order; **`opacity: 0`** is the one that leaves invisible buttons still clickable and keyboard-focusable!
2. **Animating `display: none` is now possible in modern CSS** using `transition-behavior: allow-discrete` and `@starting-style` (see Q46).

---

### 🟢 Q8. What is the CSS cascade, and how does it differ from specificity?

**Answer:**
The **cascade** is the full algorithm browsers run to decide which declaration wins when multiple rules set the same property on an element. **Specificity** is only one late step inside that algorithm.

**Modern cascade priority (highest to lowest):**

1. **Origin & Importance** — Active CSS transitions > User-Agent `!important` > User `!important` > Author `!important` > CSS `@keyframes` animations > Author normal > User normal > User-Agent normal.
2. **Cascade Layers (`@layer`)** —
   - For **normal** author rules: **unlayered styles beat all layered styles**, and later layers beat earlier layers.
   - For **`!important`** author rules: the order **reverses** — earlier layers beat later layers, and all layered `!important` beats unlayered `!important` (see Q45).
3. **Scope proximity (`@scope`)** — Closer scoping root wins over farther scoping root (see Q50).
4. **Specificity** — Inline `style` > ID > Class/Attribute/Pseudo-class > Element/Pseudo-element (see Q3).
5. **Source order** — Last declared rule wins when everything above ties.

**Key takeaway:** Origin and `@layer` are evaluated **before** specificity. A simple `.btn` in an unlayered stylesheet (or a later `@layer`) beats `#app .sidebar .btn.primary` in an earlier `@layer`.

---

### 🟢 Q9. What is the difference between `inline`, `inline-block`, and `block` display values?

**Answer:**

| | `inline` | `inline-block` | `block` |
|---|---|---|---|
| Starts on a new line? | No | No | Yes (fills available inline width by default) |
| `width` / `height` respected? | **No** (except *replaced* inline elements like `<img>`, `<video>`, `<input>`) | Yes | Yes |
| Vertical `margin` (`top`/`bottom`) | **Completely ignored** | Fully respected | Fully respected |
| Vertical `padding` / `border` | Paints visually, but **does not** push surrounding lines away | Fully respected | Fully respected |
| Horizontal `margin` / `padding` | Fully respected | Fully respected | Fully respected |

```css
.inline       { display: inline; }       /* e.g., <span>, <a>, <strong>, <img> (replaced) */
.inline-block { display: inline-block; } /* e.g., <button> (in most UAs), custom badges */
.block        { display: block; }        /* e.g., <div>, <p>, <section>, <h1> */
```

**Replaced inline element gotcha:** `<img>` has `display: inline` by default, *not* `inline-block`. It respects `width`, `height`, and vertical margins only because it is a **replaced element** (external content with intrinsic dimensions).

---

### 🟢 Q10. What are pseudo-classes vs pseudo-elements (`:hover` vs `::before`)?

**Answer:**
- **Pseudo-classes (single colon `:`)** match real DOM elements based on **state, position, or relationship**:

```css
a:hover { color: red; }           /* user interaction state */
input:invalid { border-color: red; }
li:nth-child(odd) { background: #f8f8f8; }
```

- **Pseudo-elements (double colon `::`)** target a **sub-part of an element** or generated content that is not a real DOM node:

```css
p::first-line { font-weight: bold; }
.badge::before { content: ""; display: inline-block; }
input::placeholder { color: gray; }
dialog::backdrop { background: rgb(0 0 0 / 50%); }
```

**Key differences:**
- **Specificity:** Pseudo-classes count in the **class** column `(0,1,0)`; pseudo-elements count in the **element** column `(0,0,1)`.
- **Accessibility:** Content injected via `::before`/`::after` `content: "..."` is not in the DOM, and screen-reader announcement is inconsistent — avoid putting essential text in `content` (and if decorative, use CSS alt text: `content: "★" / ""` so screen readers ignore it).

---

### 🟢 Q11. What is margin collapsing and how does it work?

**Answer:**
When two **block-level** elements' **vertical** (block-axis) margins touch in normal flow, they collapse into a single margin rather than adding together. Horizontal margins never collapse.

**How the collapsed value is computed:**
- Both positive → **largest** wins (`30px` + `20px` = `30px`).
- One positive, one negative → **summed** (`30px` + `-10px` = `20px`).
- Both negative → **most negative** wins (`-30px` + `-10px` = `-30px`).

**Three scenarios where it occurs:**
1. **Adjacent siblings:** `.a { margin-bottom: 30px }` followed by `.b { margin-top: 20px }` → `30px` gap.
2. **Parent and first/last child:** If no border, padding, inline content, or BFC separates a parent from its first child, the child's `margin-top` escapes outside the parent.
3. **Empty blocks:** An element with no height, padding, border, or content collapses its own `margin-top` and `margin-bottom`.

**How to prevent it:**
- Put `display: flow-root` on the parent (creates a Block Formatting Context cleanly with zero side effects — see Q18).
- Add `padding` or `border` to the parent.
- Use Flexbox or Grid — margins **never collapse** inside flex or grid containers (and `gap` avoids margin spacing entirely).

```css
.parent { display: flow-root; } /* modern, side-effect-free fix */
```

---

### 🟢 Q12. What are CSS combinators (`>`, `+`, `~`, descendant space)?

**Answer:**
Combinators define the structural DOM relationship between two selectors (they contribute **zero** specificity):

| Combinator | Syntax | Matches |
|---|---|---|
| Descendant | `A B` | `B` anywhere inside `A` (any depth) |
| Child | `A > B` | `B` that is a **direct child** of `A` |
| Next-sibling (adjacent) | `A + B` | `B` **immediately following** `A` (same parent) |
| Subsequent-sibling (general) | `A ~ B` | Any `B` **anywhere after** `A` (same parent) |

```css
.nav li { }         /* any <li> inside .nav at any depth */
.nav > li { }       /* only direct <li> children of .nav */
h2 + p { }          /* the <p> directly after an <h2> */
h2 ~ p { }          /* all <p> siblings after an <h2> */
```

**Practical patterns:** The "lobotomized owl" selector `.stack > * + * { margin-block-start: 1rem; }` adds spacing between every sibling except the first (though Flexbox/Grid `gap` is often cleaner today). Combined with `:has()`, you can now even select *previous* siblings (`label:has(+ input:focus)` — see Q32).

---

### 🟢 Q13. What is a CSS reset / normalize.css, and why use one?

**Answer:**
Browsers ship different default (user-agent) stylesheets — varying heading margins, list padding, `<button>` fonts, and form control styles. A reset or normalize stylesheet creates a predictable baseline before your own CSS runs.

- **Classic Reset (e.g., Eric Meyer):** Strips almost all defaults to zero so you style everything from scratch.
- **Normalize.css:** Preserves useful semantic defaults (like heading hierarchy) while fixing cross-browser bugs and inconsistencies.
- **Modern CSS Reset (e.g., Josh Comeau / Andy Bell / Tailwind Preflight):** Lightweight, targeted fixes for known layout pain points, ideally wrapped in `@layer reset` (see Q45) so component styles always override it effortlessly:

```css
@layer reset {
  *, *::before, *::after { box-sizing: border-box; }
  * { margin: 0; }
  img, picture, video, canvas, svg { display: block; max-width: 100%; }
  input, button, textarea, select { font: inherit; }
  p, h1, h2, h3, h4, h5, h6 { overflow-wrap: break-word; }
}
```

---

### 🟢 Q14. What is the difference between `overflow: hidden`, `clip`, `scroll`, and `auto`?

**Answer:**
`overflow` controls what happens when content exceeds an element's padding box:

| Value | Clips overflow? | Scrollbars? | Scrollable via JS (`scrollTop`)? | Creates BFC / breaks `position: sticky`? |
|---|---|---|---|---|
| `visible` (default) | No | No | No | No |
| `hidden` | Yes | No | **Yes** (still a scroll container) | **Yes** (breaks `sticky` inside) |
| `clip` | Yes | No | **No** (not a scroll container) | **No** (`sticky` still works!) |
| `scroll` | Yes | Always shown (on platforms with persistent scrollbars) | Yes | Yes |
| `auto` | Yes | Only when content actually overflows | Yes | Yes |

```css
.safe-clip {
  overflow-x: clip;         /* clips horizontal overflow without breaking sticky */
  overflow-clip-margin: 8px; /* optional: allow box-shadow bleed outside clip edge */
}

/* Classic single-line & multi-line text truncation */
.truncate {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.clamp-2 {
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
```

**Why `overflow: clip` is a modern must-know:** Unlike `overflow: hidden`, `clip` forbids even programmatic scrolling, does *not* establish a scroll container, and allows `position: sticky` descendants to keep working (see Q4). You can also combine `overflow-x: clip` with `overflow-y: visible` — whereas setting `overflow-x: hidden` forces `overflow-y: visible` to compute to `auto`!

---

### 🟢 Q15. What is `aspect-ratio` and what problem does it solve?

**Answer:**
`aspect-ratio` declares a preferred width-to-height ratio so the browser calculates the missing dimension automatically:

```css
.video-wrapper { aspect-ratio: 16 / 9; }
.avatar { width: 80px; aspect-ratio: 1; object-fit: cover; }
```

**Problem it solves:** Previously, responsive aspect-ratio boxes (especially embedded iframes/videos) required the hacky `padding-top: 56.25%` + `position: absolute` wrapper pattern. `aspect-ratio` replaces it with one line, works on any element, and prevents **Cumulative Layout Shift (CLS)** by reserving space before images or embeds load.

**Subtle behavior:** If *both* `width` and `height` are explicitly set, `aspect-ratio` is ignored. Also, if content overflows the ratio box, the box will expand by default unless constrained (e.g., `overflow: hidden` or `min-height: 0`).

---

### 🟢 Q16. What is the difference between `:focus`, `:focus-visible`, and `:focus-within`?

**Answer:**
- **`:focus`** — Matches whenever an element has focus, regardless of input method (mouse click, touch, or keyboard `Tab`). Often causes unwanted focus rings on mouse clicks for buttons.
- **`:focus-visible`** — Matches only when the browser's heuristics determine a visible focus indicator is needed (keyboard navigation, programmatic focus after keyboard use, or always on text `<input>`s), suppressing noisy rings on mouse clicks.
- **`:focus-within`** — Matches a **parent** element when *any* descendant currently has focus — great for highlighting an entire form field or dropdown wrapper with zero JS.

```css
/* Good accessibility pattern: custom ring for keyboard, clean for mouse */
button:focus-visible {
  outline: 2px solid #0066ff;
  outline-offset: 2px;
}

.form-group:focus-within {
  border-color: #0066ff;
}
```

**Accessibility rule:** Never write `outline: none` on `:focus` without providing a high-contrast `:focus-visible` replacement — removing focus indicators breaks keyboard navigation (WCAG 2.4.7 / 2.4.11).

---

### 🟡 Q17. How do `flex-grow`, `flex-shrink`, `flex-basis` (`flex: 1` vs `auto` vs `none`), and `min-width: 0` work in Flexbox?

**Answer:**
The `flex` shorthand sets three properties: `flex: <flex-grow> <flex-shrink> <flex-basis>`:

- **`flex-basis`** — The item's ideal starting size along the main axis *before* free space is distributed (`auto` uses `width`/`height` or content size; `0%` ignores content size).
- **`flex-grow`** — Ratio for absorbing **extra** free space (default `0`: don't grow).
- **`flex-shrink`** — Ratio for shrinking when items **overflow** the container (default `1`: shrink proportionally).

**Common `flex` shorthand values:**

| Shorthand | Expands to | Behavior |
|---|---|---|
| `flex: initial` (default) | `0 1 auto` | Sizes to content; can shrink, won't grow |
| `flex: 1` | `1 1 0%` | Ignores content width; shares space **equally** among `flex: 1` siblings |
| `flex: auto` | `1 1 auto` | Starts from content size, then distributes remaining free space |
| `flex: none` | `0 0 auto` | Rigid — neither grows nor shrinks (ideal for icons/fixed buttons) |

**The #1 Flexbox interview bug — why `text-overflow: ellipsis` or long words overflow a flex item:**
Flex items default to `min-width: auto` (and `min-height: auto` in column direction), which prevents an item from shrinking smaller than its **minimum content size** (e.g., a long unbroken URL or `white-space: nowrap` text). Setting `min-width: 0` (or `overflow: hidden`) unlocks shrinking:

```css
.flex-row { display: flex; }
.flex-row__text {
  flex: 1;
  min-width: 0;            /* crucial: allows shrinking below content width */
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
```

*(The exact same `min-width: 0` gotcha applies to CSS Grid items using `1fr`, which defaults to `minmax(auto, 1fr)` — use `minmax(0, 1fr)` or `min-width: 0`.)*

---

### 🟡 Q18. What is a Block Formatting Context (BFC), and what problems does it solve?

**Answer:**
A **Block Formatting Context (BFC)** is an isolated mini-layout region where block boxes are laid out independently from the outside document flow. Floats and vertical margins inside a BFC cannot interact with elements outside it (and vice versa).

**Three classic problems a BFC solves:**
1. **Stops parent–child margin collapsing** — a child's `margin-top` can't escape a BFC parent (see Q11).
2. **Contains internal floats** — a BFC parent automatically expands its height to wrap floated children (modern replacement for the legacy clearfix hack).
3. **Prevents a block from wrapping under an adjacent float** — a BFC sibling sits neatly beside a floated element instead of flowing underneath it.

**How to create a BFC:**
- **`display: flow-root`** — the **modern, purpose-built** way with zero unintended side effects (no clipping, no scrollbars, no positioning changes).
- Other properties that create a BFC as a side effect: `overflow` other than `visible`/`clip`, `position: absolute`/`fixed`, `display: inline-block`/`table-cell`, flex/grid items, `contain: layout`/`paint`/`content`/`strict`, and `float` (not `none`).

```css
/* Purpose-built BFC: wraps floats & prevents margin collapse with no clipping */
.card { display: flow-root; }
```

---

### 🟡 Q19. What is a stacking context and why does `z-index` sometimes "not work"?

**Answer:**
`z-index` controls paint order **within the same stacking context**. A stacking context is an atomic painting group — all of its descendants are painted together as a single layer relative to outside siblings, so a child's `z-index: 9999` can never escape a lower-stacked ancestor.

**What creates a stacking context:**
- Root element (`<html>`)
- `position: relative` or `absolute` with `z-index` other than `auto`
- **`position: fixed` or `sticky` — always**, even with `z-index: auto`
- **Flex or Grid items** with `z-index` other than `auto` (no `position` needed!)
- `opacity < 1`, `transform`, `filter`, `backdrop-filter`, `clip-path`, `mask`, `perspective`, `mix-blend-mode` (non-`normal`)
- `isolation: isolate` (creates a stacking context with zero visual side effects)
- `contain: layout`, `paint`, `strict`, or `content`
- `will-change` specifying any property that would create a stacking context (e.g., `will-change: transform`)

**Why `z-index` "doesn't work":**
1. The element is `position: static` (and not a flex/grid item), so `z-index` is ignored.
2. The competing elements live in **different** stacking contexts — the browser compares their ancestor contexts instead:

```css
.parent  { position: relative; z-index: 1; }   /* stacking context A */
.child   { position: absolute; z-index: 999; } /* trapped inside A */
.sibling { position: relative; z-index: 2; }   /* paints ABOVE .child */
```

**Modern escape hatch:** Native `<dialog>.showModal()` and `[popover]` render in the browser's **top layer**, which sits above every stacking context regardless of `z-index`.

---

### 🟡 Q20. How do `inherit`, `initial`, `unset`, `revert`, and `revert-layer` differ?

**Answer:**
These CSS-wide keywords work on **any** property to reset or control how it participates in the cascade:

| Keyword | What it resolves to | Practical use case |
|---|---|---|
| `inherit` | Parent element's computed value (even for non-inherited properties like `border`) | Make `<button>`/`<input>` inherit `font` or `color` |
| `initial` | The **CSS specification's** initial value (NOT the browser default! e.g. `display: initial` on a `<div>` becomes `inline`!) | Rarely what you actually want — common trap |
| `unset` | `inherit` if the property is naturally inherited (`color`, `font`); `initial` otherwise (`margin`, `display`) | Resetting everything inside a custom widget (`all: unset`) |
| `revert` | Rolls back to the **previous cascade origin** (usually the browser's user-agent stylesheet, so `<div>` stays `block` and `<ul>` keeps bullets) | Undo author styles while keeping sensible browser defaults |
| `revert-layer` | Rolls back to the **previous `@layer`** (or earlier origin if no prior layer set it) | Let a component/utility opt back into the base layer's value |

```css
/* Remove author button overrides while keeping UA defaults */
.plain-button { all: revert; }

@layer base {
  .btn { background: blue; }
}
@layer theme {
  .btn { background: purple; }
  .btn.reset-bg { background: revert-layer; } /* falls back to blue! */
}
```

**Interview gotcha:** `initial` resets to the *spec* initial value (`display: inline`, `color: CanvasText`), **not** the browser's default styling for that HTML tag. Use `revert` when you want browser defaults back.

---

### 🟡 Q21. What are CSS custom properties (and `@property` typed variables) and how do they work?

**Answer:**
Custom properties (`--name: value`) are native CSS variables that participate in the **cascade, inheritance, and media/container queries at runtime** — unlike Sass variables, which vanish at build time.

```css
:root {
  --color-primary: #0066ff;
  --spacing-md: 1rem;
}

.button {
  background: var(--color-primary, #0055cc); /* fallback if unset */
  padding: var(--spacing-md);
}
```

**Key rules & gotchas:**
- **Case-sensitive:** Unlike standard CSS properties, `--Color` and `--color` are two different variables.
- **Inherited by default:** Setting `--accent: green` on a `.card` cascades to all descendants (unless registered with `inherits: false` via `@property`).
- **Fallback syntax:** `var(--a, var(--b, black))` supports nested fallbacks. Commas after the first are part of the fallback (so `var(--font, Inter, sans-serif)` works).
- **Invalid at computed-value time (IACVT):** If `--size: 20px` is used in `color: var(--size)`, the browser has already discarded earlier `color` fallbacks at parse time, so `color` falls back to `unset` (inherited/initial), *not* the previous `color` declaration!
- **Animating custom properties with `@property` (Baseline):** Plain custom properties snap between values because CSS treats them as untyped token streams. Registering a type via `@property` unlocks smooth interpolation (e.g., animating gradient angles or colors):

```css
@property --angle {
  syntax: '<angle>';
  inherits: false;
  initial-value: 0deg;
}

.gradient-border {
  background: conic-gradient(from var(--angle), #0066ff, #ff0080, #0066ff);
  transition: --angle 600ms ease;
}
.gradient-border:hover {
  --angle: 180deg; /* smoothly rotates the gradient! */
}
```

---

### 🟡 Q22. What are CSS methodologies like BEM, utility-first (Tailwind), and modern native CSS (`@layer`/`@scope`)? How do they compare?

**Answer:**
CSS methodologies prevent global naming collisions and specificity wars in large codebases:

- **BEM (Block, Element, Modifier)** — Flat, single-class naming convention: `.block`, `.block__element`, `.block--modifier`. Keeps specificity at `(0,1,0)` and avoids deep descendant selectors.
  - **Key BEM rule:** Elements do **not** mirror DOM nesting — write `.card__title`, never `.card__body__title`, even if the title is nested inside `.card__body`.

```html
<article class="card card--featured">
  <div class="card__body">
    <h2 class="card__title">Flat element naming</h2>
  </div>
</article>
```

- **Utility-First (Tailwind CSS)** — Composes single-purpose atomic classes directly in markup (`<div class="flex items-center gap-3 p-4 rounded-lg">`). Eliminates naming bikeshedding, enforces a design scale, and tree-shakes unused CSS.
- **Modern Native CSS (`@layer`, `@scope`, CSS Modules)** — Uses built-in cascade layers and component scoping so plain semantic class names don't collide.

| Approach | Strength | Trade-off |
|---|---|---|
| **BEM** | Clean separation of HTML and CSS; readable semantic classes | Manual naming discipline; CSS grows with every component |
| **Utility-first (Tailwind)** | Fast iteration, tiny production CSS, built-in design tokens | Verbose markup; requires component abstraction in framework |
| **Modern native CSS (`@layer`, `@scope`, CSS Modules)** | Enforced scoping & cascade control built into the platform/bundler | Less standardized than Tailwind's utility vocabulary |

---

### 🟡 Q23. How does Angular's view encapsulation work?

**Answer:**
Angular's `ViewEncapsulation` controls how a component's styles are scoped to its template:

```ts
@Component({
  selector: 'app-card',
  encapsulation: ViewEncapsulation.Emulated, // default
  styles: [`:host { display: block; }`]
})
export class CardComponent {}
```

| Strategy | Mechanism | Isolation |
|---|---|---|
| `Emulated` (default) | Rewrites selectors with unique attributes (`[_ngcontent-xxx]`) and stamps them on template elements | Scopes component styles out; global styles still cascade in |
| `ShadowDom` | Attaches a native Shadow Root to the host element | True two-way isolation (except inherited props & CSS custom properties) |
| `None` | Injects styles into `<head>` globally | No scoping at all |

**Special selectors & escaping encapsulation:**
- **`:host`** — Styles the component's own host element (`:host(.compact) { ... }`).
- **`:host-context(.dark-theme)`** — Styles the host when any *ancestor* matches `.dark-theme` (works in `Emulated` mode; **not** supported in Firefox/Safari native Shadow DOM).
- **`::ng-deep` (deprecated)** — Pierces encapsulation to style descendant components. Avoid it because it leaks globally unless prefixed with `:host`.
- **Modern way to theme child components:** Expose **CSS custom properties** (`--card-bg`, `--card-padding`) which naturally pierce both Emulated and Shadow DOM boundaries, use **`::part()`** for Shadow DOM components, or place intentional overrides in a layered global stylesheet (`@layer`).

```css
/* Child component exposes styling hooks via custom properties */
:host {
  display: block;
  background: var(--card-bg, white);
}
```

---

### 🟡 Q24. What is the difference between CSS animations and JS animations?

**Answer:**

| | CSS Transitions / `@keyframes` | JS (`requestAnimationFrame`, GSAP) | Web Animations API (`el.animate()`) |
|---|---|---|---|
| Execution thread | **Compositor thread** for `transform`/`opacity`/`clip-path`/`filter` (smooth even if main thread is busy) | **Main thread** per frame (can jank under heavy JS) | **Compositor thread** for compositor-friendly properties |
| Control | Declarative; limited mid-flight control | Full imperative control (physics, springs, dynamic targets, scrubbing) | Native imperative control (`play`, `pause`, `reverse`, `playbackRate`, `finished` Promise) |
| Best for | Hover/focus states, simple UI transitions, scroll-driven animations (Q47) | Complex timelines, spring physics, canvas/SVG morphing | Dynamic JS-triggered UI motion without shipping a library |

```js
// Web Animations API: JS control + compositor-thread performance
const anim = element.animate(
  [{ transform: 'translateX(0)' }, { transform: 'translateX(100px)' }],
  { duration: 300, easing: 'ease-out', fill: 'forwards' }
);
await anim.finished;
```

**Performance rule:** Regardless of CSS vs JS, stick to animating **`transform`** and **`opacity`** (compositor-only) rather than `top`/`left`/`width`/`height` (which trigger Layout + Paint every frame — see Q43).

---

### 🟡 Q25. What is the difference between CSS transitions and CSS animations (`@keyframes`)?

**Answer:**

| | CSS Transitions | CSS Animations (`@keyframes`) |
|---|---|---|
| Trigger | Requires a **property value change** (`:hover`, `:focus`, class toggle, inline style) | Can start **automatically** on render or via class/scroll timeline |
| States | Two states (**start → end**) | **Multi-step** (`0%`, `50%`, `100%`, etc.) |
| Looping / Direction | Runs once per state change (reverses smoothly if interrupted) | Supports `infinite`, `alternate`, `animation-play-state`, `animation-fill-mode` |

```css
/* Transition: smooth 2-state interaction */
.button { transition: background-color 200ms ease, transform 200ms ease; }
.button:hover { background-color: #0055cc; transform: translateY(-1px); }

/* Keyframe animation: looping, multi-step, no trigger needed */
@keyframes pulse {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.08); }
}
.badge { animation: pulse 2s infinite ease-in-out; }
```

**Rule of thumb:** Transitions for reactive UI state changes (interruption-friendly); `@keyframes` for multi-step choreography, loops, entrance animations, or scroll-driven timelines (Q47).

---

### 🟡 Q26. How do media queries work, and what is mobile-first vs desktop-first CSS?

**Answer:**
Media queries apply styles conditionally based on viewport dimensions, device capabilities (`pointer: coarse`, `hover: hover`, `orientation`), or user preferences (`prefers-color-scheme`, `prefers-reduced-motion`). Modern CSS also supports clean **range syntax** (`width >= 768px`):

```css
/* Mobile-first (progressive enhancement) */
.grid { display: grid; grid-template-columns: 1fr; }

@media (width >= 768px) {          /* modern equivalent of min-width: 768px */
  .grid { grid-template-columns: repeat(2, 1fr); }
}
@media (768px <= width < 1024px) { /* range syntax works on both bounds */
  .grid { gap: 1rem; }
}
```

- **Mobile-first (`min-width` / `width >=`):** Base styles target small screens, then layer on multi-column layouts for larger viewports. Produces leaner overrides, prioritizes core content, and aligns with progressive enhancement.
- **Desktop-first (`max-width` / `width <=`):** Base styles target desktop, then tear down/stack for smaller screens. Often leads to resetting desktop rules back to defaults on mobile.

*(For component-level responsiveness independent of the viewport, prefer **Container Queries** — see Q35.)*

---

### 🟡 Q27. What are CSS Grid's `fr` unit, `minmax()`, and `auto-fit` vs `auto-fill`?

**Answer:**
- **`fr` (fraction unit):** Distributes **remaining free space** proportionally after fixed tracks and gaps are allocated. (`1fr` is shorthand for `minmax(auto, 1fr)` — use `minmax(0, 1fr)` to prevent long content from blowing out a column.)
- **`minmax(min, max)`:** Clamps a track between a floor and ceiling size.
- **`auto-fit` vs `auto-fill`** (inside `repeat()`): Both create as many tracks as fit without media queries; they only differ when there are **fewer items than tracks that could fit in a row**:
  - **`auto-fill`:** Keeps empty implicit tracks open, so items stay at their track width instead of stretching across the whole row.
  - **`auto-fit`:** Collapses empty tracks to `0px`, letting existing items stretch to fill the remaining row space.

```css
/* Responsive card grid with zero media queries (safe on narrow screens via min()) */
.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(260px, 100%), 1fr));
  gap: 1.5rem;
}
```

**Pro tip:** Wrapping the minimum in `min(260px, 100%)` prevents horizontal overflow if the container itself is narrower than `260px`.

---

### 🟡 Q28. What are `clamp()`, `min()`, and `max()` used for in responsive design?

**Answer:**
CSS comparison math functions compute fluid values dynamically without media query breakpoints:

- **`clamp(min, preferred, max)`** — Fluidly scales with `preferred` while staying strictly between `min` and `max`:

```css
h1 {
  /* Scales smoothly between 1.5rem and 3rem; includes rem so browser zoom/font-size still works */
  font-size: clamp(1.5rem, 1rem + 2.5vw, 3rem);
}
```

- **`min(a, b, ...)`** — Picks the **smallest** value (sets an upper bound):

```css
.container { width: min(90%, 72rem); margin-inline: auto; }
```

- **`max(a, b, ...)`** — Picks the **largest** value (sets a lower bound):

```css
.section { padding-block: max(2rem, 5vh); }
```

**Accessibility gotcha with `clamp()` typography:** Always combine a `rem` base with `vw` in the middle argument (e.g., `1rem + 2vw`, not pure `4vw`), so zooming the page still scales text smoothly for WCAG 1.4.4 (200% resize).

---

### 🟡 Q29. What are CSS logical properties (`margin-inline`, `padding-block`) vs physical ones?

**Answer:**
- **Physical properties** are locked to screen edges: `margin-left`, `padding-top`, `border-right`, `width`, `top`/`left`.
- **Logical properties** are relative to the content's **writing mode and text direction**:
  - **Inline axis** = direction text flows within a line (`margin-inline-start`, `padding-inline`, `inline-size`, `inset-inline`).
  - **Block axis** = direction blocks stack (`margin-block-end`, `padding-block`, `block-size`, `inset-block`).

```css
/* Physical — breaks in RTL (Arabic, Hebrew) without manual overrides */
.card { margin-left: 16px; border-left: 3px solid blue; text-align: left; }

/* Logical — flips automatically when dir="rtl" is set */
.card {
  margin-inline-start: 16px;
  border-inline-start: 3px solid blue;
  text-align: start;
}
```

**Shorthands that save time even in LTR-only apps:** `padding-inline: 1rem` (left + right), `margin-block: 2rem` (top + bottom), and `inset: 0` (top + right + bottom + left = `0`).

---

### 🟡 Q30. What is `will-change` and when should (and shouldn't) you use it?

**Answer:**
`will-change` hints to the browser that specific properties are about to animate, allowing it to pre-promote the element to its own **compositor layer** ahead of time so the first frame of the animation doesn't stutter:

```css
.drawer.is-opening { will-change: transform, opacity; }
```

**When to use it:** Only as a targeted fix when profiling (Chrome DevTools Performance / Layers panel) reveals layer-creation jank right before an animation starts (e.g., a heavy slide-in drawer or modal).

**When NOT to use it (the more important half):**
- **Never apply it broadly** (e.g., `* { will-change: transform; }`) — every promoted layer consumes GPU memory (VRAM) and can crash mobile tabs or *degrade* frame rates.
- **Don't leave it on permanently** — toggle it on right before the interaction (e.g., on `:hover` of a parent or via JS) and reset to `auto` on `animationend`/`transitionend`.
- **Remember side effects:** `will-change: transform` creates a new **stacking context** (Q19) and a containing block for `position: fixed` descendants (Q4).

---

### 🟡 Q31. What is `clip-path` and how does it differ from `mask`?

**Answer:**
- **`clip-path`** crops an element to a **geometric vector boundary** (`circle()`, `ellipse()`, `inset()`, `polygon()`, `path()`, `shape()`). Visibility is binary — inside is 100% visible, outside is 100% hidden (and pointer events outside the clipped shape are ignored).

```css
.avatar { clip-path: circle(50%); }
.chevron { clip-path: polygon(0 0, 85% 0, 100% 50%, 85% 100%, 0 100%); }
```

- **`mask` (`mask-image`)** uses an **image, CSS gradient, or SVG** as an alpha/luminance transparency map — supporting **soft, partial, graduated transparency** (feathered fade-outs, textures, multi-layer compositing):

```css
.scroll-fade {
  mask-image: linear-gradient(to bottom, black 80%, transparent 100%);
}
```

**Key difference:** Choose `clip-path` for sharp geometric shapes and cheap compositor-friendly reveal animations (`clip-path: inset(...)`); choose `mask` when you need soft alpha gradients, feathered edges, or image-based transparency.

---

### 🟡 Q32. What are `:is()`, `:where()`, and `:has()`?

**Answer:**
Three modern functional pseudo-classes supported across all evergreen browsers:

1. **`:is(selector-list)`** — Groups selectors to reduce repetition. Takes the specificity of its **most specific argument** (even when a simpler argument actually matched!) and uses a **forgiving selector list** (one invalid/unsupported selector inside doesn't invalidate the whole rule).

```css
/* Specificity = (1,0,1) even when matching <article> p, because #sidebar is in the list */
:is(#sidebar, article) p { line-height: 1.6; }
```

2. **`:where(selector-list)`** — Identical grouping and forgiving behavior, but **always `(0,0,0)` specificity**. Ideal for base/reset styles that component classes should effortlessly override:

```css
:where(header, main, footer) p { color: #333; } /* specificity (0,0,1) for p only */
```

3. **`:has(relative-selector-list)`** — The long-awaited **parent & previous-sibling selector**. Styles an element based on its descendants or following siblings without JS:

```css
/* Parent styling: highlight a card only when it contains an image */
.card:has(img) { grid-template-columns: 200px 1fr; }

/* Previous-sibling styling: style a label when the following input is invalid */
label:has(+ input:user-invalid) { color: crimson; }

/* Quantity query: switch layout when a list has 4+ items */
.grid:has(> :nth-child(4)) { grid-template-columns: repeat(2, 1fr); }
```

**Nuance:** `:has()` also takes the specificity of its most specific argument (same as `:is()`), and you cannot nest `:has()` inside another `:has()`.

---

### 🟡 Q33. What is native CSS nesting, and how does it differ from Sass nesting?

**Answer:**
Native CSS nesting (including the **relaxed syntax** shipped across all modern browsers in late 2023) lets you nest rules and `@media`/`@container` queries directly in plain CSS without a preprocessor:

```css
.card {
  padding: 1rem;

  /* Bare element selectors work directly (relaxed syntax) */
  h2 {
    font-size: 1.25rem;
  }

  /* Use & for compound selectors, pseudo-classes, or inverting context */
  &.featured { border: 2px solid gold; }
  &:hover { box-shadow: 0 4px 12px rgb(0 0 0 / 10%); }
  .dark & { background: #1a1a1a; }

  @media (width >= 768px) {
    padding: 2rem;
  }
}
```

**Real differences from Sass nesting:**
1. **No BEM string concatenation:** Sass lets you write `.card { &__title { } }` to compile `.card__title`. Native CSS **cannot** do this — `&` represents the matched parent selector object, not a text string.
2. **Specificity via `:is()`:** Native nesting desugars `&` using `:is()`, so `.card, #hero { & p {} }` evaluates as `:is(.card, #hero) p` (ID specificity even on `.card p`!). Sass compiles separate selectors (`.card p, #hero p`) with independent specificities.
3. **Live CSSOM vs build-time flat CSS:** Native nested rules exist directly in the browser's CSSOM (no build step), whereas Sass compiles away into flat rules before shipping.
4. **No Sass logic:** Native CSS still doesn't replace Sass mixins, loops, or compile-time functions.

---

### 🟡 Q34. What is CSS subgrid, and how does it differ from regular Grid?

**Answer:**
With a **regular nested grid**, placing `display: grid` on a grid item creates an independent track system that knows nothing about the outer grid's row or column sizes.

With **Subgrid** (`grid-template-rows: subgrid` and/or `grid-template-columns: subgrid`), the nested grid **inherits the parent grid's tracks** across the cells it spans, so grandchildren align cleanly with sibling cards:

```css
.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 1.5rem;
}

.card {
  display: grid;
  grid-row: span 3;             /* reserve 3 tracks: image, title, footer */
  grid-template-rows: subgrid;  /* share row heights across all cards in the row */
  gap: 0.5rem;                  /* subgrid can override parent gap */
}
```

**Why it matters:** If one card's heading wraps to 3 lines while its neighbor's heading is 1 line, `subgrid` automatically aligns every card's image, body, and footer across the entire row — something that previously required fixed heights or JS height-syncing.

---

### 🟡 Q35. What are container queries (`@container`), container query units (`cqi`/`cqw`), and style queries?

**Answer:**
While `@media` queries respond to the **viewport**, **Container Queries (`@container`)** respond to a **specific ancestor container's size or style**, making components truly portable whether placed in a narrow sidebar or a wide main column:

```css
.card-wrapper {
  container-type: inline-size; /* enables inline-axis size queries (preferred over `size`) */
  container-name: card;
  /* shorthand: container: card / inline-size; */
}

@container card (width >= 420px) {
  .card {
    display: grid;
    grid-template-columns: 160px 1fr;
  }
}
```

**Container Query Units (`cqw`, `cqh`, `cqi`, `cqb`, `cqmin`, `cqmax`):**
- `1cqi` = 1% of the nearest query container's **inline size** (width in horizontal writing modes). Lets a component's typography and padding scale fluidly to *its own container*, not the viewport:

```css
.card__title {
  font-size: clamp(1rem, 4cqi, 1.75rem);
}
```

**Container Style Queries (`@container style(...)`):**
Query the computed value of a **CSS custom property** on a container (supported in Chromium & Safari; rolling out in Firefox) — no `container-type` needed:

```css
.card-wrapper { --variant: featured; }

@container style(--variant: featured) {
  .card { border: 2px solid gold; background: #fffbeb; }
}
```

**Gotcha:** A container **cannot query itself** — `@container` rules must target *descendants* of the container element. Also prefer `container-type: inline-size` over `size`, because `size` applies full size containment and collapses an element's height to `0` unless you set an explicit height.

---

### 🟡 Q36. What are the viewport units `svh`, `lvh`, and `dvh`, and why were they introduced?

**Answer:**
On mobile browsers, dynamic chrome (address bar and bottom toolbar) expands and collapses as the user scrolls. Classic `100vh` was typically locked to the *largest* viewport (bars hidden), causing bottom CTAs or fixed footers to be clipped behind mobile browser UI on initial load.

Modern CSS introduced three explicit viewport families (each available in `h`, `w`, `i` inline, `b` block, `min`, `max`):

| Unit | Meaning | Best for |
|---|---|---|
| `svh` (Small) | Viewport height with browser UI **fully expanded** (smallest area) | Full-screen heroes & CTAs that must **never be clipped** on load; zero scroll jank |
| `lvh` (Large) | Viewport height with browser UI **fully collapsed** (largest area) | Background imagery meant to fill maximum expanded space |
| `dvh` (Dynamic) | **Live** viewport height as browser UI expands/collapses | App shells/modals that must match current visible height |

```css
.hero {
  min-height: 100vh;  /* legacy fallback */
  min-height: 100svh; /* safe, stable — never jumps during scroll */
}
.app-shell {
  min-height: 100dvh; /* adapts live as address bar hides/shows */
}
```

**Performance tip:** Prefer `min-height: 100svh` over `height: 100dvh` for normal scroll pages — `dvh` recalculates layout as the address bar animates, which can cause visible jank or content jumps during scroll.

---

### 🟡 Q37. What is `scroll-snap`, and how do you build a snapping carousel with pure CSS?

**Answer:**
CSS Scroll Snap locks scroll positions to defined snap points using native touch, trackpad, and keyboard scrolling — no JS carousel library needed for basic snapping:

```css
.carousel {
  display: flex;
  overflow-x: auto;
  gap: 1rem;
  scroll-snap-type: x mandatory;
  scroll-padding-inline: 1rem; /* aligns snap edge with container padding */
  overscroll-behavior-x: contain;
}

.carousel__slide {
  flex: 0 0 80%;
  scroll-snap-align: start;
  scroll-snap-stop: always; /* prevents fast swipes from skipping slides */
}
```

**Key properties:**
- **`scroll-snap-type` (container):** Axis (`x`, `y`, `inline`, `block`, `both`) + strictness (`mandatory` always snaps; `proximity` snaps only when close).
- **`scroll-snap-align` (child):** Alignment point (`start`, `center`, `end`).
- **`scroll-padding` / `scroll-margin`:** Offsets snap targets (also great on `html { scroll-padding-top: 80px; }` so `#anchor` jumps don't hide headings under a sticky header!).

---

### 🟡 Q38. What are `prefers-color-scheme` and `prefers-reduced-motion`, and how do you design for them?

**Answer:**
Both are user-preference media queries reflecting OS/browser settings:

1. **`prefers-color-scheme` (`light` | `dark`):** Automatically adapts your palette to the user's OS theme. Pair with `color-scheme: light dark` so native scrollbars, form controls, and `light-dark()` (Q40) adapt too:

```css
:root {
  color-scheme: light dark;
  --bg: #ffffff;
  --text: #111111;
}

@media (prefers-color-scheme: dark) {
  :root { --bg: #121212; --text: #f0f0f0; }
}
```

2. **`prefers-reduced-motion` (`reduce` | `no-preference`):** Respects users with vestibular disorders or motion sensitivity (WCAG 2.3.3). **Best practice:** write motion *inside* `no-preference` or replace large sliding/zooming transforms with subtle cross-fades instead of removing all visual feedback:

```css
.modal { transition: opacity 150ms ease; }

@media (prefers-reduced-motion: no-preference) {
  .modal { transition: opacity 200ms ease, transform 200ms ease; }
}
```

*(Also worth knowing: `prefers-contrast: more` and `forced-colors: active` for Windows High Contrast mode.)*

---

### 🟡 Q39. What are CSS color spaces like `oklch()` and `lab()`, and why are they replacing `rgb()`/`hsl()`?

**Answer:**
`oklch()` (Oklab Lightness, Chroma, Hue) and `lab()` are **perceptually uniform, wide-gamut** color spaces supported across all modern browsers:

```css
:root {
  --brand-500: oklch(60% 0.18 255); /* L (0–100%), C (saturation), H (0–360deg) */
  --brand-600: oklch(50% 0.18 255); /* predictably darker by the exact same perceived step */
}
```

**Why `oklch()` beats `hsl()` and `rgb()`:**
1. **Perceptual uniformity:** In `hsl()`, `hsl(60 100% 50%)` (yellow) looks drastically brighter than `hsl(240 100% 50%)` (blue) even though both claim `50%` lightness. In `oklch()`, equal `L` means equal **perceived brightness** across every hue — making accessible contrast ratios and design-system ramps predictable.
2. **Wide gamut (Display P3):** `rgb()` and `hsl()` are capped at legacy sRGB; `oklch()` accesses vivid P3 colors on modern displays (browsers automatically gamut-map gracefully on sRGB screens).
3. **Cleaner gradients:** Interpolating gradients in `oklch` (`linear-gradient(in oklch, blue, yellow)`) avoids the muddy gray midpoint common in sRGB gradients.

---

### 🟡 Q40. How do `color-mix()`, relative color syntax, and `light-dark()` simplify theming?

**Answer:**
Modern CSS eliminates the need for Sass `lighten()`/`darken()`/`rgba()` helpers or duplicated dark-mode blocks with three native functions:

1. **`color-mix()`** — Blends two colors in any color space (e.g., `oklch` or `srgb`), ideal for hover states and semi-transparent tints from a single token:

```css
.btn {
  background: var(--brand);
}
.btn:hover {
  /* Mix 85% brand with 15% black in perceptual oklch space */
  background: color-mix(in oklch, var(--brand) 85%, black);
}
.badge {
  /* 15% opacity tint without splitting hex into R,G,B variables */
  background: color-mix(in srgb, var(--brand) 15%, transparent);
}
```

2. **Relative Color Syntax (`from <color>`)** — Deconstructs any existing color (including a CSS variable!) into channels and modifies them on the fly:

```css
:root {
  --brand: #0b6cff;
  /* Generate a lighter shade & translucent variant directly from --brand */
  --brand-light: oklch(from var(--brand) calc(l + 0.15) c h);
  --brand-ghost: oklch(from var(--brand) l c h / 0.12);
}
```

3. **`light-dark(lightColor, darkColor)`** — Picks the light or dark value automatically based on the element's `color-scheme` (which can follow `prefers-color-scheme` or be toggled per subtree via a class!):

```css
:root {
  color-scheme: light dark;
  --surface: light-dark(#ffffff, #141414);
  --text: light-dark(#1a1a1a, #f5f5f5);
}
.force-dark { color-scheme: dark; } /* flips all light-dark() tokens inside automatically */
```

---

### 🟡 Q41. What modern CSS properties solve classic layout and typography glitches (`text-wrap`, `scrollbar-gutter`, `overscroll-behavior`, `field-sizing`, individual transforms)?

**Answer:**
Several compact modern CSS properties eliminate classic JS workarounds and UI papercuts:

| Property | Problem it solves | Example |
|---|---|---|
| `text-wrap: balance` / `pretty` | Prevents awkward single-word "orphan" last lines in headings (`balance`) or paragraphs (`pretty`) | `h1, h2 { text-wrap: balance; }` |
| `scrollbar-gutter: stable` | Prevents horizontal layout shift when a scrollbar appears/disappears (e.g., opening a modal or expanding content) | `html { scrollbar-gutter: stable; }` |
| `overscroll-behavior: contain` | Stops **scroll chaining** (scrolling inside a modal/drawer won't scroll the background page behind it) | `.modal-body { overscroll-behavior: contain; }` |
| `accent-color` | Styles native `<input type="checkbox">`, radio, range, and `<progress>` in one line | `:root { accent-color: var(--brand); }` |
| `field-sizing: content` | Auto-grows `<textarea>` and `<input>` to fit typed text with zero JS *(Chromium/Safari; progressive enhancement)* | `textarea { field-sizing: content; min-height: 3lh; }` |
| Individual transforms (`translate`, `rotate`, `scale`) | Animate or override one transform independently without repeating/clobbering the whole `transform` shorthand | `.card:hover { scale: 1.03; }` |

```css
/* Individual transforms compose cleanly without overwriting each other */
.card {
  translate: 0 0;
  scale: 1;
  transition: translate 200ms ease, scale 200ms ease;
}
.card:hover { translate: 0 -4px; }
.card:active { scale: 0.98; } /* keeps the hover translate intact! */
```

---

### 🟡 Q42. How does web font loading (`@font-face`, `font-display`, variable fonts, `size-adjust`) affect performance and CLS?

**Answer:**
Custom web fonts are fetched lazily (only when the browser finds text using that `font-family`), which creates two classic UX problems:
- **FOIT (Flash of Invisible Text):** Browser hides text until the font finishes downloading (bad for LCP/perceived speed).
- **FOUT (Flash of Unstyled Text):** Browser renders a fallback font first, then swaps to the web font — causing **Cumulative Layout Shift (CLS)** if metrics differ.

**Key CSS levers:**
1. **`font-display`:**
   - `swap` — Renders fallback immediately, swaps whenever web font arrives (good for LCP; pair with metric overrides to prevent CLS).
   - `optional` — Gives the font a tiny (~100ms) block period; if not cached/fast, keeps fallback for this page load (**zero CLS**, best for body copy on strict Core Web Vitals budgets).
   - `fallback` — Short block (~100ms) + short swap (~3s) compromise.
2. **Metric overrides (`size-adjust`, `ascent-override`, `descent-override`):** Tune the fallback system font's glyph width/height to match the web font so swapping causes near-zero layout shift.
3. **Variable fonts (`woff2`):** Pack multiple weights/widths (e.g., `font-weight: 100 900`) into a **single** `.woff2` file instead of 6 separate requests, plus `unicode-range` subsetting so browsers only download needed scripts (e.g., Latin).

```css
@font-face {
  font-family: 'Inter';
  src: url('/fonts/inter-var.woff2') format('woff2');
  font-weight: 100 900;
  font-display: swap;
}

/* Fallback font adjusted to match Inter's metrics and prevent CLS */
@font-face {
  font-family: 'Inter Fallback';
  src: local('Arial');
  size-adjust: 107%;
  ascent-override: 90%;
}

body { font-family: 'Inter', 'Inter Fallback', sans-serif; }
```

---

### 🔴 Q43. Explain the rendering pipeline: Layout, Paint, Composite.

**Answer:**
After the browser parses HTML + CSS into the DOM and CSSOM and builds the render tree, each frame passes through up to three rendering stages — and a property change only re-runs the **minimum** required stages:

1. **Layout (Reflow)** *(main thread)* — Computes exact box geometry (`width`, `height`, `x`, `y`, line wrapping) for every visible render-tree node.
2. **Paint** *(main thread → raster threads)* — Main thread records **display lists** (drawing instructions for text, colors, borders, shadows) per layer; **rasterization** converts those instructions into bitmap tiles **off the main thread** on raster worker threads / GPU.
3. **Composite** *(compositor / GPU thread)* — Assembles rasterized layers in stacking order, applying transforms, opacity, clipping, and scrolling to output the final frame.

| You change... | Stages re-run |
|---|---|
| `transform`, `opacity` (on a promoted layer) | **Composite only** — skips main-thread layout & paint |
| `color`, `background-color`, `box-shadow`, `visibility` | **Paint + Composite** (geometry unchanged) |
| `width`, `height`, `margin`, `padding`, `font-size`, `top`/`left` | **Layout + Paint + Composite** (most expensive) |

**Layout thrashing (forced synchronous layout):** Reading a layout property (`offsetWidth`, `clientHeight`, `getBoundingClientRect()`) immediately after writing a style forces the browser to flush Layout synchronously mid-JS instead of batching at frame end:

```js
// Bad — interleaved write/read triggers forced reflow per element
elements.forEach(el => {
  el.style.width = '100px';
  console.log(el.offsetWidth); // forces synchronous layout!
});

// Good — batch all reads, then batch all writes
const widths = elements.map(el => el.offsetWidth);
elements.forEach((el, i) => { el.style.width = `${widths[i] + 10}px`; });
```

**Performance levers:** Animate `transform`/`opacity`, use `content-visibility: auto` for offscreen subtrees (Q44), batch DOM reads/writes (aligning writes with `requestAnimationFrame`), and apply `will-change` sparingly (Q30).

---

### 🔴 Q44. What is CSS containment (`contain`, `content-visibility: auto`) and how does it improve performance?

**Answer:**
CSS containment (`contain`) promises the browser that an element's subtree is independent from the rest of the document, letting the engine limit style, layout, and paint recalculations to that boundary.

**`contain` values:**
- `layout` — Internal layout changes can't affect outside boxes (and vice versa).
- `paint` — Descendants cannot paint outside the element's bounds (clipped; creates stacking context).
- `size` / `inline-size` — Box size is computed without laying out children (`inline-size` is what powers container queries, Q35).
- `style` — CSS counters and quotes don't leak out of the subtree.
- `content` — Shorthand for **`layout style paint`** (safe when height depends on content).
- `strict` — Shorthand for **`size layout style paint`** (requires explicit dimensions).

**`content-visibility: auto` (the highest-impact real-world lever):**
Automatically applies containment and **skips Layout and Paint entirely for offscreen sections** until they approach the viewport (similar in spirit to `loading="lazy"`, but for arbitrary DOM subtrees):

```css
.article-section {
  content-visibility: auto;
  contain-intrinsic-size: auto 500px; /* preserves estimated height to prevent scrollbar jumps; `auto` remembers real height once rendered */
}
```

**Trade-off:** Offscreen elements remain in the DOM and accessibility tree (searchable via `Ctrl+F`), but incur a small render cost when scrolled into view — ideal for long feeds, docs, and comment threads, not tiny DOMs.

---

### 🔴 Q45. What are CSS cascade layers (`@layer`), and how do they interact with unlayered CSS and `!important`?

**Answer:**
`@layer` groups stylesheets and rules into explicit priority tiers evaluated **before** specificity. Within normal (non-`!important`) declarations, a rule in a higher-priority layer beats a higher-specificity rule in a lower-priority layer:

```css
/* Declare layer order upfront (lowest → highest priority for normal rules) */
@layer reset, third-party, base, components, utilities;

@import url('vendor-ui.css') layer(third-party);

@layer components {
  #app .card .btn.primary { background: blue; } /* high specificity */
}
@layer utilities {
  .bg-red { background: red; } /* lower specificity, but WINS because utilities > components */
}
```

**Exact cascade precedence (highest → lowest) for author styles:**

| Priority | Rule type |
|---|---|
| **1 (Highest)** | `!important` in the **earliest** `@layer` (`reset`) |
| **2** | `!important` in **later** `@layer`s (`components` → `utilities`) |
| **3** | `!important` in **unlayered** CSS |
| **4** | **Normal** declarations in **unlayered** CSS *(beats ALL layered normal rules!)* |
| **5** | **Normal** declarations in the **latest** `@layer` (`utilities`) |
| **6 (Lowest)** | **Normal** declarations in **earlier** `@layer`s (`components` → `reset`) |

**Two critical rules interviewers test:**
1. **Normal unlayered CSS beats ALL `@layer` rules** — That's why wrapping a CSS reset or third-party library in `@layer` guarantees your normal unlayered app CSS overrides it effortlessly, and why migrating a legacy app incrementally to `@layer` is safe.
2. **`!important` reverses layer order** — An `!important` in an *earlier* layer (like `reset` or `base`) beats `!important` in a *later* layer (and beats unlayered `!important`). This lets a base/accessibility layer enforce hard invariants that downstream layers can't casually break.

---

### 🔴 Q46. How do you animate to/from `display: none` and `height: auto` in modern CSS (`@starting-style`, `allow-discrete`, `interpolate-size`)?

**Answer:**
Two of CSS's oldest pain points — fading a `<dialog>`/`[popover]` in & out of `display: none` and transitioning an accordion from `height: 0` to `height: auto` — now have pure-CSS solutions:

**1. Animating entry & exit with `display: none` (`@starting-style` + `transition-behavior: allow-discrete`):**
- `transition-behavior: allow-discrete` tells CSS to flip discrete properties (`display`, `overlay`) at the **end** of an exit transition (and **start** of an entry transition) instead of immediately.
- `@starting-style` defines the initial "before-change" styles for an element's very first render frame (when going from `display: none` → `display: block`), giving the transition a starting point to interpolate from:

```css
dialog {
  opacity: 0;
  transform: translateY(12px);
  transition: opacity 250ms ease, transform 250ms ease,
              display 250ms allow-discrete, overlay 250ms allow-discrete;
}

dialog[open] {
  opacity: 1;
  transform: translateY(0);

  @starting-style {
    opacity: 0;
    transform: translateY(12px);
  }
}
```

**2. Animating to `height: auto` (`interpolate-size: allow-keywords` & `calc-size()`):**
Traditionally CSS couldn't interpolate between `0` and `auto` (requiring `max-height` hacks or JS `scrollHeight`). Opting into `interpolate-size: allow-keywords` unlocks smooth transitions to intrinsic keywords (`auto`, `min-content`, `max-content`) — including `<details>::details-content`:

```css
:root {
  interpolate-size: allow-keywords; /* opt-in; progressive enhancement (Chromium, rolling out elsewhere) */
}

.accordion-panel {
  height: 0;
  overflow: hidden;
  transition: height 300ms ease;
}
.accordion-panel.is-open {
  height: auto; /* smoothly transitions to the real content height! */
}
```

*(Cross-browser fallback for `height: auto` today: animate `grid-template-rows: 0fr` → `1fr` on a CSS Grid wrapper with `overflow: hidden` on the inner child.)*

---

### 🔴 Q47. What are CSS scroll-driven animations (`scroll()`, `view()`, `animation-range`)?

**Answer:**
CSS Scroll-Driven Animations bind a `@keyframes` animation's progress directly to **scroll position** instead of wall-clock time — running smoothly on the **compositor thread** with zero JavaScript, no `scroll` event listeners, and no `IntersectionObserver`:

1. **Scroll Progress Timeline (`scroll()`):** Tracks a scroll container's scroll offset from `0%` to `100%` (e.g., reading progress bar):

```css
@keyframes grow-bar {
  from { scale: 0 1; }
  to   { scale: 1 1; }
}

.reading-progress {
  position: fixed;
  inset: 0 0 auto 0;
  height: 4px;
  transform-origin: left;
  animation: grow-bar linear;
  animation-timeline: scroll(root block); /* tracks document vertical scroll */
}
```

2. **View Progress Timeline (`view()`):** Tracks an element's visibility as it enters and exits the scrollport (e.g., scroll-reveal cards or parallax):

```css
@keyframes reveal {
  from { opacity: 0; translate: 0 40px; }
  to   { opacity: 1; translate: 0 0; }
}

.card {
  animation: reveal linear both;
  animation-timeline: view();
  animation-range: entry 0% cover 30%; /* starts on enter, finishes at 30% visible */
}
```

**Key details:**
- Wrap in `@media (prefers-reduced-motion: no-preference)` and `@supports (animation-timeline: view())` for clean progressive enhancement (supported in Chromium & Safari; behind/rolling out in Firefox).
- Always animate compositor properties (`transform`/`scale`/`translate`/`opacity`) so the animation stays off the main thread.

---

### 🔴 Q48. What is CSS Anchor Positioning (`anchor-name`, `anchor()`, `@position-try`)?

**Answer:**
CSS Anchor Positioning lets you tether one positioned element (tooltip, dropdown, popover) directly to another element (**the anchor**) anywhere in the DOM, with automatic viewport-edge collision flipping — replacing libraries like Floating UI / Popper.js for many UI patterns:

```css
.trigger-btn {
  anchor-name: --menu-anchor;
}

.dropdown {
  position: fixed;
  position-anchor: --menu-anchor;
  /* Place below the anchor, centered horizontally */
  position-area: block-end center;
  margin-block-start: 8px;

  /* Automatically flip above or shift if it overflows the viewport */
  position-try-fallbacks: flip-block, flip-inline;
}
```

You can also position edges precisely with `anchor()` and match the anchor's width with `anchor-size()`:

```css
.dropdown-exact {
  position: fixed;
  position-anchor: --menu-anchor;
  top: anchor(bottom);
  left: anchor(left);
  min-width: anchor-size(width);
}
```

**Why it's huge:** Pairs seamlessly with HTML's native **`popover` attribute** (which promotes menus to the top layer with light-dismiss and Escape handling) — giving you fully positioned, collision-aware tooltips and menus in 100% HTML + CSS. *(Supported in Chromium & Safari; rolling out in Firefox.)*

---

### 🔴 Q49. How does the View Transitions API (`view-transition-name`, `::view-transition-*`, `@view-transition`) work?

**Answer:**
The View Transitions API captures visual snapshots of the **old** and **new** DOM states and smoothly cross-fades or **morphs shared elements** between them using native browser pseudo-elements:

**1. Same-document (SPA) transitions:**

```js
// Wrap any DOM or router update in startViewTransition()
if (document.startViewTransition) {
  document.startViewTransition(() => updateDOM());
} else {
  updateDOM();
}
```

**2. Cross-document (MPA) transitions (zero JS!):**
Add `@view-transition` to both same-origin pages:

```css
@view-transition {
  navigation: auto;
}
```

**3. Shared-element morphing (`view-transition-name`):**
Give an element in the old view and its counterpart in the new view the **same unique `view-transition-name`**, and the browser automatically interpolates its position, size, and aspect ratio:

```css
.product-thumb { view-transition-name: hero-product; }
.product-hero  { view-transition-name: hero-product; }

/* Customize the transition via generated pseudo-elements */
::view-transition-old(hero-product),
::view-transition-new(hero-product) {
  animation-duration: 300ms;
  animation-timing-function: cubic-bezier(0.2, 0, 0, 1);
}
```

**Important constraint:** Every active `view-transition-name` on screen at the same time must be **unique** (duplicate names abort the transition). Respect `prefers-reduced-motion: reduce` by disabling or shortening transition animations.

---

### 🔴 Q50. What is `@scope` (native CSS scoping and donut scope)?

**Answer:**
`@scope` is native CSS scoping that limits selectors to a specific DOM subtree — and optionally stops before an inner boundary (**"donut scope"**) so styles don't bleed into nested components:

```css
/* Applies to .card descendants, but STOPS at any nested .card or .widget */
@scope (.card) to (.card, .widget) {
  :scope {
    padding: 1rem;
    border: 1px solid #ddd;
  }
  a {
    color: var(--brand);
  }
}
```

**Two game-changing features of `@scope`:**
1. **Donut scope (`to (<limit>)`):** Solves the classic nested-component leak problem (e.g., a `.dark-card` containing a `.light-card`) without BEM prefixes or Shadow DOM overhead.
2. **Scope proximity in the cascade (see Q8):** When two `@scope` rules have equal specificity, the rule whose **scoping root is closer** to the matched element in the DOM wins — regardless of stylesheet order!

**Inline prelude-less `@scope`:** Putting `<style>@scope { p { color: red; } }</style>` directly inside an element automatically scopes styles to that parent element without even needing a class name. *(Supported in Chromium & Safari; rolling out in Firefox.)*

---

### 🔴 Q51. How do you architect a design token system (with Angular / SSR theme-flash handling)?

**Answer:**
A design token system centralizes design decisions (colors, spacing, typography, radii, elevation) into a single source of truth consumed across themes and components.

**1. Three-tier token architecture:**
- **Primitive tokens** (raw palette/scale): `--blue-500: oklch(60% 0.18 255)`
- **Semantic tokens** (intent): `--color-action-primary: var(--blue-500)`, `--surface-page: light-dark(...)`
- **Component tokens** (optional overrides): `--btn-bg: var(--color-action-primary)`
Components consume **semantic/component tokens only**, so theming is just remapping semantic tokens on `:root` or `[data-theme="dark"]`.

**2. Runtime CSS custom properties + Style Dictionary:**
Define tokens in JSON (W3C Design Tokens format) and compile with **Style Dictionary** into CSS custom properties (`:root`), TypeScript types, and native iOS/Android outputs. Keep web consumption in **CSS custom properties** (not only TS constants) so themes switch at runtime without rebuilding.

**3. Preventing SSR / hydration theme flash (FOUC — e.g., Angular SSR / Next.js):**
Framework bootstrap runs *after* first paint, so applying `data-theme` in Angular's `AppComponent` or `APP_INITIALIZER` causes a visible flash of the wrong theme. Instead, place a tiny synchronous inline script in `<head>` of `index.html` to set `data-theme` **before** first paint, and keep Angular in sync afterward via a theme service:

```html
<!-- index.html <head>: executes before first paint -->
<script>
  const theme = localStorage.getItem('theme')
    || (matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light');
  document.documentElement.dataset.theme = theme;
</script>
```

---

### 🔴 Q52. What is critical CSS, and how do you extract/inline it for performance?

**Answer:**
**Critical CSS** is the minimal CSS required to render **above-the-fold** content, inlined directly inside `<style>` in `<head>` so the browser can paint the initial viewport immediately without waiting for external render-blocking stylesheets.

**Typical implementation:**

```html
<head>
  <style>
    /* Minimal above-the-fold styles (target < 14KB compressed) */
    body { margin: 0; font-family: system-ui, sans-serif; }
    .header { display: flex; padding: 1rem; }
  </style>
  <link rel="preload" href="main.css" as="style" onload="this.onload=null;this.rel='stylesheet'">
  <noscript><link rel="stylesheet" href="main.css"></noscript>
</head>
```

**Tooling:** `beasties` (the maintained fork of `critters`, used by Angular's `inlineCritical` build optimizer) or `critical` automate extraction at build/SSR time.

**Trade-offs:** Adds build complexity and duplicates a small subset of CSS across HTML responses (uncached per route). Worthwhile for marketing pages, e-commerce, and SSR landing pages optimizing LCP; often unnecessary for cached SPAs with small stylesheets.

---

### 🔴 Q53. What is the difference between CSS Modules, CSS-in-JS, and Shadow DOM scoping?

**Answer:**
All three solve global CSS collisions in component architectures, via very different mechanisms:

| Approach | How scoping works | Runtime cost | Theming / Escape hatches |
|---|---|---|---|
| **CSS Modules** (`*.module.css`) | **Build-time** bundler (Vite/webpack) hashes class names (`button_a3f8x`) and exports a JS mapping object | **Zero** (plain CSS file) | `:global()`, CSS custom properties |
| **CSS-in-JS** (styled-components, Emotion vs zero-runtime Panda CSS / vanilla-extract) | Styles authored in JS/TS; classic libs inject `<style>` at runtime, while modern zero-runtime libs extract static CSS at build time | High for runtime libs (style recalc + hydration overhead); **Zero** for build-time libs | Direct JS props/theme context or CSS custom properties |
| **Shadow DOM** (Web Components, Angular `ViewEncapsulation.ShadowDom`) | **Native browser** isolated DOM + style subtree; styles can't leak out and global styles can't leak in | Native engine scoping | Inherited properties (`color`, `font`), CSS custom properties, and `::part()` |

```js
class MyButton extends HTMLElement {
  constructor() {
    super();
    // Always attach Shadow DOM in constructor(), NOT connectedCallback()
    this.attachShadow({ mode: 'open' });
    this.shadowRoot.innerHTML = `
      <style>button { background: var(--btn-bg, #0066ff); color: white; }</style>
      <button part="button"><slot></slot></button>
    `;
  }
}
```

**Architectural trend:** Modern teams increasingly favor **zero-runtime** solutions (CSS Modules, Tailwind, vanilla-extract, native `@layer` + `@scope`) over runtime CSS-in-JS, especially with React Server Components and strict INP/hydration budgets.

---

### 🔴 Q54. What are Scroll-State Container Queries (`container-type: scroll-state`)?

**Answer:**
Scroll-state container queries extend `@container` (see Q35) so descendants can react to an ancestor's **runtime scroll state** — without `IntersectionObserver` sentinels or `scroll` event listeners:

- **`stuck`** — Detects when a `position: sticky` container is actively stuck (`top`, `bottom`, `left`, `right`, `inset-block-start`, etc.).
- **`snapped`** — Detects which item is currently snapped inside a `scroll-snap` container (`x`, `y`, `inline`, `block`, `both`).
- **`scrollable`** — Detects whether a scroll container has overflow remaining in a given direction (`top`, `bottom`, `left`, `right`) — ideal for showing scroll-fade shadows only when content can scroll.

```css
/* 1. Add a drop shadow to a sticky header ONLY while it is stuck */
.sticky-wrapper {
  position: sticky;
  top: 0;
  container-type: scroll-state;
}

@container scroll-state(stuck: top) {
  .sticky-wrapper > header {
    box-shadow: 0 4px 16px rgb(0 0 0 / 12%);
    backdrop-filter: blur(8px);
  }
}

/* 2. Highlight the currently snapped carousel slide */
.slide-wrapper {
  scroll-snap-align: center;
  container-type: scroll-state;
}

@container scroll-state(snapped: inline) {
  .slide { scale: 1.05; opacity: 1; }
}
```

**Support & progressive enhancement:** Shipped first in Chromium and rolling out across engines; because visual enhancements like sticky shadows or active-slide highlights degrade gracefully, it's safe to adopt today as progressive enhancement.

---

### 🔴 Q55. How do `linear()` spring easing and modern CSS math (`sin()`, `cos()`, `round()`, `progress()`) work?

**Answer:**
Modern CSS adds math and easing primitives that replace JS animation curves and layout calculations:

1. **`linear()` easing (Baseline):** Classic `cubic-bezier()` is mathematically limited to a single curve and cannot bounce or oscillate. `linear()` accepts a sequence of stop points (generated from real spring physics — mass, stiffness, damping) that run natively on the **compositor thread** with zero JS runtime overhead:

```css
.button:active {
  scale: 0.94;
  transition: scale 500ms linear(
    0, 0.009, 0.035 2.1%, 0.141, 0.281 6.7%, 0.723 12.9%,
    0.938 16.7%, 1.017, 1.077, 1.121, 1.149 24.3%,
    1.159, 1.163, 1.161, 1.154 29.9%, 1.129 32.8%,
    1.051 39.6%, 1.017 43.1%, 0.991, 0.977 51%,
    0.974 53.8%, 0.975 57.1%, 0.997 69.8%, 1.003 76.9%, 1
  );
}
```

2. **Trigonometric & stepped math (`sin()`, `cos()`, `tan()`, `round()`, `mod()`, `rem()` — Baseline):** Unlock radial/circular layouts, wave offsets, and grid-snapped sizing directly in CSS:

```css
/* Place items evenly around a circle using sin()/cos() */
.orbit-item {
  --angle: calc(360deg / var(--total) * var(--i));
  translate: calc(cos(var(--angle)) * 120px) calc(sin(var(--angle)) * 120px);
}

/* Snap a fluid width to exact 8px increments */
.box { width: round(nearest, 30vw, 8px); }
```

3. **`progress(value, start, end)` (emerging):** Returns a normalized `0`–`1` number showing where `value` sits between `start` and `end`, making fluid viewport/container interpolation clean without manual slope algebra.

---

### 🔴 Q56. How do customizable `<select>` (`appearance: base-select`) and pure-CSS carousels (`::scroll-button()`, `::scroll-marker`) work?

**Answer:**
Two major Chromium-led platform additions replace two of the heaviest JS UI widget categories while preserving native keyboard and screen-reader accessibility:

**1. Customizable `<select>` (`appearance: base-select`):**
Opting both `<select>` and its dropdown popover `::picker(select)` into `appearance: base-select` lets you put rich HTML (icons, avatars, descriptions) inside `<option>`, style the popup in the browser's top layer, and customize the selected display (`<selectedcontent>`) and checkmark (`option::checkmark`) — while older browsers gracefully fall back to the native OS `<select>`:

```css
select,
::picker(select) {
  appearance: base-select;
}

::picker(select) {
  border-radius: 12px;
  border: 1px solid #ddd;
  box-shadow: 0 8px 24px rgb(0 0 0 / 12%);
}

option::checkmark {
  content: "✓";
  color: var(--brand);
}
```

**2. Pure-CSS Carousels (`::scroll-button()` & `::scroll-marker`):**
Extends `scroll-snap` (see Q37) by letting the browser generate focusable prev/next buttons (which automatically become `:disabled` at scroll boundaries) and pagination dots (`::scroll-marker-group`, `:target-current`):

```css
.carousel {
  display: flex;
  overflow-x: auto;
  scroll-snap-type: x mandatory;
  scroll-marker-group: after; /* renders dot group after the carousel */
}

.carousel::scroll-button(left)  { content: "‹" / "Previous"; }
.carousel::scroll-button(right) { content: "›" / "Next"; }
.carousel::scroll-button(*):disabled { opacity: 0.3; }

.carousel > li::scroll-marker {
  content: "";
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: #ccc;
}
.carousel > li::scroll-marker:target-current {
  background: var(--brand);
}
```

---

### 🔴 Q57. What are CSS `if()`, typed `attr()`, `sibling-index()`, and custom `@function`?

**Answer:**
These CSS Values & Functions Level 5 features bring declarative logic and dynamic DOM-driven values directly into CSS:

1. **Inline `if()` function:** Branches a single property value using `style()`, `media()`, or `supports()` conditions (note: **no space** between `if` and `(`):

```css
.callout {
  border: 2px solid if(
    style(--tone: danger): oklch(60% 0.22 28);
    style(--tone: success): oklch(60% 0.18 145);
    else: #ccc
  );
  padding: if(media(width < 600px): 0.75rem; else: 1.5rem);
}
```

2. **Typed `attr()`:** Historically `attr()` only returned strings inside `content`. Modern typed `attr()` parses HTML attributes into `<length>`, `<color>`, `<percentage>`, `<number>`, etc. on **any** property:

```html
<div class="progress-bar" data-pct="72"></div>
```
```css
.progress-bar {
  width: attr(data-pct type(<percentage>), 0%);
}
```

3. **`sibling-index()` & `sibling-count()`:** Return an element's 1-based position among siblings and total sibling count — eliminating JS-injected `--index` variables for staggered animations or radial layouts:

```css
.list-item {
  animation: fade-in 300ms both;
  animation-delay: calc((sibling-index() - 1) * 60ms);
}
```

4. **Custom `@function`:** Defines reusable parameterized value functions natively in CSS (reducing reliance on Sass functions):

```css
@function --fluid(--min <length>, --max <length>) returns <length> {
  result: clamp(var(--min), 1rem + 2vw, var(--max));
}
```

**Support reality:** Emerging / Chromium-first specs — always provide fallback declarations or gate with `@supports` when targeting all browsers.

---

### 🔴 Q58. What are native CSS Masonry (`display: grid-lanes`) and `reading-flow`?

**Answer:**
Two modern layout & accessibility specs solve long-standing CSS Grid/Flexbox gaps:

**1. Native Masonry (`display: grid-lanes`):**
Packs variable-height cards tightly into columns (or rows) without vertical gaps — previously impossible without JS layout engines (Masonry.js) or brittle CSS `columns` (which order items top-to-bottom instead of left-to-right):

```css
.gallery {
  display: grid-lanes;
  grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
  gap: 1.25rem;
  flow-tolerance: 24px; /* avoids jarring jumps for tiny height differences */
}
```

**2. `reading-flow` (Visual-to-Accessibility Order Sync):**
When CSS `order`, `flex-direction: row-reverse`, or explicit Grid placement visually rearranges elements, keyboard `Tab` focus and screen readers still follow **DOM source order** — creating a confusing focus-jump accessibility bug. `reading-flow` aligns focus/reading order with the **visual** layout:

```css
.dashboard {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  reading-flow: grid-rows; /* Tab & screen readers follow visual rows, not DOM order */
}
```

*(Supported values include `flex-visual`, `flex-flow`, `grid-rows`, `grid-columns`, and `grid-order`. Currently rolling out via the Interop track — still keep DOM order logical as a baseline.)*

---

### 🔴 Q59. How do `text-box-trim`, `contrast-color()`, `corner-shape`, and `clip-path: shape()` work?

**Answer:**
Four modern visual-precision properties solve stubborn design-system papercuts:

1. **`text-box-trim` / `text-box-edge` (shorthand `text-box`):** Fonts include invisible top/bottom half-leading inside their line box, causing text inside buttons or badges to look slightly off-center vertically. `text-box` trims that excess space cleanly to the cap height and baseline:

```css
.pill-badge {
  padding-block: 6px;
  text-box: trim-both cap alphabetic; /* true optical vertical centering! */
}
```

2. **`contrast-color()`:** Automatically computes an accessible foreground color (`black` or `white`) against any dynamic or user-selected background color (great for tag/badge systems):

```css
.tag {
  background: var(--tag-bg);
  color: contrast-color(var(--tag-bg));
}
```

3. **`corner-shape` (`squircle`, `bevel`, `scoop`, `notch`, `superellipse()`):** Extends `border-radius` beyond circular arcs to native Apple-style squircles, chamfered bevels, and ticket-style scoops without SVG masks:

```css
.app-icon {
  border-radius: 28px;
  corner-shape: squircle;
}
```

4. **`clip-path: shape()`:** Unlike `path()` (which is locked to fixed SVG pixel coordinates and doesn't scale responsively), `shape()` uses real CSS units (`%`, `rem`, `calc()`, custom properties) for responsive curves and cutouts:

```css
.curved-hero {
  clip-path: shape(
    from 0% 0%, hline to 100%, vline to 85%,
    curve to 0% 85% with 50% 100%, close
  );
}
```

*(These are actively rolling out across engines via Interop 2025–2026 — treat `corner-shape` and `text-box` as clean progressive enhancements and guard `contrast-color()` / `shape()` with `@supports` where needed.)*

---

### 🔴 Q60. What are the CSS Custom Highlight API (`::highlight()`) and the `:open` pseudo-class?

**Answer:**
Both are **Baseline** features that replace clumsy DOM-mutation and class-toggling patterns:

**1. CSS Custom Highlight API (`CSS.highlights` + `::highlight()`):**
Lets JavaScript register arbitrary text `Range` objects and style them directly with CSS **without wrapping text in `<mark>` or `<span>` elements** — avoiding expensive DOM mutations, broken text nodes, and layout thrashing in search-in-page, spellcheckers, or code editors:

```js
const range = new Range();
range.setStart(textNode, 0);
range.setEnd(textNode, 12);
CSS.highlights.set('search-results', new Highlight(range));
```
```css
::highlight(search-results) {
  background-color: oklch(90% 0.16 95);
  color: #111;
}
```

**2. The `:open` pseudo-class:**
Matches any native HTML element that has an open/expanded state (`<dialog open>`, `<details open>`, open `<select>` pickers, `<input type="date">` pickers) consistently with one selector instead of juggling attributes and JS classes:

```css
details:open summary::marker { color: var(--brand); }
select:open { border-color: var(--brand); }
```
