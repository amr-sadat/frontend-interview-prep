# 🚀 CSS Interview Preparation Guide

> 🟢 Easy | 🟡 Medium | 🔴 Advanced
> ⬜ Not Reviewed | ✅ Reviewed

---

## Table of Contents

### 🟢 Easy (16)

- [🟢 Q1 - What is the difference between `em`, `rem`, `px`, `%`, `vw`, and `vh`?](#-q1-what-is-the-difference-between-em-rem-px--vw-and-vh)
- [🟢 Q2 - Explain the CSS box model and `box-sizing: border-box`.](#-q2-explain-the-css-box-model-and-box-sizing-border-box)
- [🟢 Q3 - How does CSS specificity work?](#-q3-how-does-css-specificity-work)
- [🟢 Q4 - How do `relative`, `absolute`, `fixed`, and `sticky` positioning differ?](#-q4-how-do-relative-absolute-fixed-and-sticky-positioning-differ)
- [🟢 Q5 - What is the difference between Flexbox and CSS Grid?](#-q5-what-is-the-difference-between-flexbox-and-css-grid)
- [🟢 Q6 - How do alignment and centering work in Flexbox and Grid?](#-q6-how-do-alignment-and-centering-work-in-flexbox-and-grid)
- [🟢 Q7 - How do `display: none`, `visibility: hidden`, and `opacity: 0` differ?](#-q7-how-do-display-none-visibility-hidden-and-opacity-0-differ)
- [🟢 Q8 - What is the CSS cascade, and how is it different from specificity?](#-q8-what-is-the-css-cascade-and-how-is-it-different-from-specificity)
- [🟢 Q9 - What is the difference between `inline`, `inline-block`, and `block`?](#-q9-what-is-the-difference-between-inline-inline-block-and-block)
- [🟢 Q10 - What is the difference between pseudo-classes and pseudo-elements?](#-q10-what-is-the-difference-between-pseudo-classes-and-pseudo-elements)
- [🟢 Q11 - What is margin collapsing and how do you stop it?](#-q11-what-is-margin-collapsing-and-how-do-you-stop-it)
- [🟢 Q12 - What are CSS combinators and how do they work?](#-q12-what-are-css-combinators-and-how-do-they-work)
- [🟢 Q13 - What is a CSS reset or normalize.css, and why use one?](#-q13-what-is-a-css-reset-or-normalizecss-and-why-use-one)
- [🟢 Q14 - How do `overflow: hidden`, `clip`, `scroll`, and `auto` differ?](#-q14-how-do-overflow-hidden-clip-scroll-and-auto-differ)
- [🟢 Q15 - What is `aspect-ratio` and what problem does it solve?](#-q15-what-is-aspect-ratio-and-what-problem-does-it-solve)
- [🟢 Q16 - How do `:focus`, `:focus-visible`, and `:focus-within` differ?](#-q16-how-do-focus-focus-visible-and-focus-within-differ)

### 🟡 Medium (20)

- [🟡 Q17 - How do `flex-grow`, `flex-shrink`, `flex-basis`, and `min-width: 0` work?](#-q17-how-do-flex-grow-flex-shrink-flex-basis-and-min-width-0-work)
- [🟡 Q18 - What is a Block Formatting Context (BFC), and what problems does it solve?](#-q18-what-is-a-block-formatting-context-bfc-and-what-problems-does-it-solve)
- [🟡 Q19 - What is a stacking context and why does `z-index` sometimes not work?](#-q19-what-is-a-stacking-context-and-why-does-z-index-sometimes-not-work)
- [🟡 Q20 - How do `inherit`, `initial`, `unset`, `revert`, and `revert-layer` differ?](#-q20-how-do-inherit-initial-unset-revert-and-revert-layer-differ)
- [🟡 Q21 - How do CSS custom properties and `@property` work?](#-q21-how-do-css-custom-properties-and-property-work)
- [🟡 Q22 - How do BEM, Tailwind, and modern native CSS compare?](#-q22-how-do-bem-tailwind-and-modern-native-css-compare)
- [🟡 Q23 - How do CSS transitions, `@keyframes`, and JS animations compare?](#-q23-how-do-css-transitions-keyframes-and-js-animations-compare)
- [🟡 Q24 - How do media queries work, and what is mobile-first vs desktop-first CSS?](#-q24-how-do-media-queries-work-and-what-is-mobile-first-vs-desktop-first-css)
- [🟡 Q25 - How do `fr`, `minmax()`, and `auto-fit` vs `auto-fill` work in CSS Grid?](#-q25-how-do-fr-minmax-and-auto-fit-vs-auto-fill-work-in-css-grid)
- [🟡 Q26 - How do `clamp()`, `min()`, and `max()` help with responsive design?](#-q26-how-do-clamp-min-and-max-help-with-responsive-design)
- [🟡 Q27 - What are CSS logical properties, and why use them over physical ones?](#-q27-what-are-css-logical-properties-and-why-use-them-over-physical-ones)
- [🟡 Q28 - What is `will-change`, and when should you use (or avoid) it?](#-q28-what-is-will-change-and-when-should-you-use-or-avoid-it)
- [🟡 Q29 - What are `:is()`, `:where()`, and `:has()`?](#-q29-what-are-is-where-and-has)
- [🟡 Q30 - How does native CSS nesting differ from Sass nesting?](#-q30-how-does-native-css-nesting-differ-from-sass-nesting)
- [🟡 Q31 - What is CSS subgrid, and what problem does it solve?](#-q31-what-is-css-subgrid-and-what-problem-does-it-solve)
- [🟡 Q32 - How do container queries, container units, and style queries work?](#-q32-how-do-container-queries-container-units-and-style-queries-work)
- [🟡 Q33 - What are `svh`, `lvh`, and `dvh`, and why were they added?](#-q33-what-are-svh-lvh-and-dvh-and-why-were-they-added)
- [🟡 Q34 - How do you design for `prefers-color-scheme` and `prefers-reduced-motion`?](#-q34-how-do-you-design-for-prefers-color-scheme-and-prefers-reduced-motion)
- [🟡 Q35 - How do `oklch()`, `color-mix()`, relative colors, and `light-dark()` simplify theming?](#-q35-how-do-oklch-color-mix-relative-colors-and-light-dark-simplify-theming)
- [🟡 Q36 - How does web font loading affect performance and CLS?](#-q36-how-does-web-font-loading-affect-performance-and-cls)

### 🔴 Advanced (11)

- [🔴 Q37 - Explain the browser rendering pipeline: Layout, Paint, and Composite.](#-q37-explain-the-browser-rendering-pipeline-layout-paint-and-composite)
- [🔴 Q38 - What is CSS containment (`contain` and `content-visibility: auto`)?](#-q38-what-is-css-containment-contain-and-content-visibility-auto)
- [🔴 Q39 - How do cascade layers (`@layer`) interact with unlayered CSS and `!important`?](#-q39-how-do-cascade-layers-layer-interact-with-unlayered-css-and-important)
- [🔴 Q40 - How do you animate `display: none` and `height: auto` in modern CSS?](#-q40-how-do-you-animate-display-none-and-height-auto-in-modern-css)
- [🔴 Q41 - How do CSS scroll-driven animations work?](#-q41-how-do-css-scroll-driven-animations-work)
- [🔴 Q42 - What is CSS Anchor Positioning, and what does it replace?](#-q42-what-is-css-anchor-positioning-and-what-does-it-replace)
- [🔴 Q43 - How does the View Transitions API work?](#-q43-how-does-the-view-transitions-api-work)
- [🔴 Q44 - What is `@scope`, and what is a donut scope?](#-q44-what-is-scope-and-what-is-a-donut-scope)
- [🔴 Q45 - How do you architect a design token system without theme flash?](#-q45-how-do-you-architect-a-design-token-system-without-theme-flash)
- [🔴 Q46 - What is critical CSS, and how do you inline it for performance?](#-q46-what-is-critical-css-and-how-do-you-inline-it-for-performance)
- [🔴 Q47 - How do CSS Modules, CSS-in-JS, and Shadow DOM scoping compare?](#-q47-how-do-css-modules-css-in-js-and-shadow-dom-scoping-compare)

---

## Interview Questions

### 🟢 Q1. What is the difference between `em`, `rem`, `px`, `%`, `vw`, and `vh`?

> **Status:** ⬜ Not Reviewed

**Answer:**
Each CSS sizing unit measures against a different reference point — fixed pixels, font size, parent size, or the viewport.

| Unit | Relative to | Best for |
|---|---|---|
| `px` | Fixed CSS pixel (a device-independent reference pixel) | Borders, hairlines, exact icons |
| `em` | On `font-size`: **parent's** computed `font-size`. On everything else (`padding`, `margin`, `width`): **this element's** own computed `font-size` | Padding/margins that scale with a component's own text size (e.g. `padding: 0.5em 1em` on a button) |
| `rem` | Root `<html>` element's `font-size` | Default choice for typography and spacing — respects user settings without compounding |
| `%` | `font-size`: parent's `font-size`. `width`/`height`: containing block's dimension (`padding`/`margin` `%` always resolves against the containing block's **inline size** — width in horizontal writing modes) | Fluid, container-relative layouts |
| `vw` | 1% of viewport width | Full-width heroes, fluid type (paired with `clamp()`) |
| `vh` | 1% of viewport height (see Q33 for mobile `svh`/`lvh`/`dvh`) | Full-height sections |

**Watch out for:**
- **`em` compounding:** Nesting `.list { font-size: 1.2em }` three levels deep multiplies to `1.2³ = 1.728×` the base size. Use `rem` for `font-size`, and save `em` for local component spacing.
- **`px` vs accessibility settings:** Contrary to a common myth, `px` *does* scale with full-page zoom (`Ctrl`/`Cmd` + `+`). What it ignores is the user's **browser default font-size setting** (e.g. raising the default from `16px` to `24px`) and text-only zoom. Using `rem` respects that automatically.
- **`vmin` / `vmax`:** Equal 1% of the smaller or larger viewport side — handy for orientation-independent shapes:

```css
.responsive-square { width: 50vmin; height: 50vmin; }
```

*(See Q33 for mobile viewport units `svh`/`lvh`/`dvh` and Q32 for container query units `cqi`/`cqw`.)*

---

### 🟢 Q2. Explain the CSS box model and `box-sizing: border-box`.

> **Status:** ⬜ Not Reviewed

**Answer:**
Every HTML element renders as a rectangular box made of four layers from outside to inside: **margin**, **border**, **padding**, and **content**. `box-sizing: border-box` makes `width` and `height` include padding and border so boxes stay the exact size you ask for.

```text
+--------------- margin ----------------+
|  +------------ border -------------+  |
|  |  +--------- padding ---------+  |  |
|  |  |         content           |  |  |
|  |  +---------------------------+  |  |
|  +---------------------------------+  |
+---------------------------------------+

width: 200px; padding: 20px; border: 2px solid;
content-box: |2|20|======= 200px =======|20|2|  -> 244px total
border-box:  |2|20|==== 156px ====|20|2|        -> 200px total
```

- **Margin** — transparent outer space separating the box from neighbors. Never included in `width`/`height` in *either* mode.
- **Border** — visible edge around padding and content.
- **Padding** — inner space between the border and content.
- **Content** — the actual text, image, or children.

| | `content-box` (default) | `border-box` |
|---|---|---|
| `width: 200px` | Content is 200px; padding + border **add on top** | Content shrinks so `content + padding + border` = **200px** |
| Plus `padding: 20px; border: 2px solid` | Renders **244px** wide | Stays **200px** wide (content = 156px) |

```css
/* content-box: 200 + 40 + 4 = 244px total */
.box-default { box-sizing: content-box; width: 200px; padding: 20px; border: 2px solid; }

/* border-box: still 200px total */
.box-sane { box-sizing: border-box; width: 200px; padding: 20px; border: 2px solid; }
```

**Good to know:**
- Margin always sits outside the box — `border-box` only folds in padding and border.
- Standard reset every project starts with:

```css
*, *::before, *::after { box-sizing: border-box; }
```

---

### 🟢 Q3. How does CSS specificity work?

> **Status:** ⬜ Not Reviewed

**Answer:**
When two rules tie on cascade origin and `@layer` (see Q8, Q39), the browser picks the winner using **specificity** — a 3-column score `(ID, Class, Element)` compared strictly left to right, with inline `style` sitting above all selectors.

| Tier | What counts | Examples |
|---|---|---|
| Inline `style` | Beats any selector | `style="color: red"` |
| **A (ID)** | ID selectors | `#nav` |
| **B (Class)** | Classes, attributes, pseudo-classes | `.item`, `[type="text"]`, `:hover`, `:first-child` |
| **C (Element)** | Type selectors, pseudo-elements | `div`, `::before`, `::after` |

```css
/* (1,2,0) beats (0,3,0) — the ID column decides first */
#nav .item:hover { color: red; }
.foo .bar .baz   { color: blue; }
```

**Watch out for:**
- **Columns never carry over:** One ID `(1,0,0)` beats *any* number of classes — even `(0,50,0)`. That's why you shouldn't style with IDs — they're painful to override without another ID or `!important`.
- **Zero-specificity selectors:** `*`, combinators (`>`, `+`, `~`, space), and `:where(...)` add `(0,0,0)`. By contrast, `:is()`, `:not()`, and `:has()` take the specificity of their **most specific argument** (see Q29).
- **Pseudo-class vs pseudo-element:** `:hover` is a pseudo-class → column **B** `(0,1,0)`. `::before` is a pseudo-element → column **C** `(0,0,1)`.
- **Tiebreakers:** If specificity ties, **source order** wins (later rule wins). `!important` lives at the cascade origin/layer level, not inside specificity (see Q39).

---

### 🟢 Q4. How do `relative`, `absolute`, `fixed`, and `sticky` positioning differ?

> **Status:** ⬜ Not Reviewed

**Answer:**
`position` decides what an element is anchored to and whether it stays in normal document flow.

| Value | Anchored to (Containing Block) | Stays in document flow? |
|---|---|---|
| `static` (default) | Normal flow | Yes; `top`/`right`/`bottom`/`left`/`z-index` do nothing |
| `relative` | **Its own** normal position | Yes (original space stays reserved); offsets shift it visually |
| `absolute` | Nearest **positioned ancestor** (anything non-`static`), or initial containing block | No; anchored to that ancestor's padding box |
| `fixed` | The **viewport** (unless trapped — see below) | No; stays pinned while scrolling |
| `sticky` | Nearest scrolling ancestor (scrollport) | Acts `relative` until scroll hits its offset, then sticks within its parent's bounds |

**Watch out for:**
- **`relative` as an anchor:** Adding `position: relative` with no offsets simply creates the reference box for `position: absolute` children:

```css
.card { position: relative; }
.card__badge { position: absolute; inset-block-start: 8px; inset-inline-end: 8px; }
```

- **`fixed` can get trapped:** Any ancestor with `transform`, `filter`, `backdrop-filter`, `perspective`, `contain: layout`/`paint`, or `will-change` (for those properties) becomes a new containing block for `position: fixed` descendants — so your "fixed" element scrolls with that ancestor instead of the viewport.
- **Why `sticky` silently breaks:** `position: sticky` needs (1) an offset like `top: 0` and (2) **no ancestor with `overflow: hidden`, `scroll`, or `auto`** between it and the scroll container. To clip horizontal overflow without breaking `sticky`, use **`overflow: clip`** (see Q14):

```css
.page-wrapper { overflow-x: clip; } /* clips without creating a scroll container */
.header { position: sticky; top: 0; }
```

---

### 🟢 Q5. What is the difference between Flexbox and CSS Grid?

> **Status:** ⬜ Not Reviewed

**Answer:**
**Flexbox is 1D** (lays out items along a single row *or* column, driven by content), while **CSS Grid is 2D** (controls rows *and* columns together from a defined layout structure).

| | Flexbox | CSS Grid |
|---|---|---|
| Dimension | **1D** — one axis at a time (row **or** column) | **2D** — rows **and** columns at the same time |
| Mental model | **Content-first** — items size from their content and flex to fit | **Layout-first** — define tracks/areas, then place content inside |
| Wrapping | Wrapped lines are independent; columns don't line up across rows | Strict 2D track alignment across rows and columns (plus `subgrid`, Q31) |
| Best for | Navbars, button groups, toolbars, media objects | Page shells, dashboards, card grids, overlapping layers |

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

**Good to know:** They aren't rivals — use Grid for the macro page/card layout and Flexbox inside individual components like navbars and card headers.

---

### 🟢 Q6. How do alignment and centering work in Flexbox and Grid?

> **Status:** ⬜ Not Reviewed

**Answer:**
Both Flexbox and Grid share the same 2-axis × 3-target naming system: `justify-*` for the main/inline axis, `align-*` for the cross/block axis, and `place-*` as the shorthand (`<align-*> <justify-*>`).

```text
            Main / Inline axis: justify-*  ──▶
         +------------------------------------+
Cross /  |  [ item 1 ]   [ item 2 ]           |
Block    |                                    |
align-*  |  (Flex: flex-direction: column     |
   │     |   flips Main/Cross axes)           |
   ▼     +------------------------------------+
```

| Suffix | What it aligns | Flexbox | Grid |
|---|---|---|---|
| `*-content` | Distributes **extra container space** between/around tracks or wrapped lines | `justify-content`, `align-content` (multi-line only) | `justify-content`, `align-content` |
| `*-items` | Aligns **items inside their cells / flex line** (on container) | `align-items` only (`justify-items` is ignored) | `justify-items`, `align-items`, `place-items` |
| `*-self` | Overrides `*-items` for **one child** (on item) | `align-self` only (use `margin-inline: auto` in `row`, `margin-block: auto` in `column`, or `margin: auto`) | `justify-self`, `align-self`, `place-self` |

```css
/* 1. Grid one-liner (simplest for single or stacked children) */
.center-grid {
  display: grid;
  place-items: center; /* align-items: center + justify-items: center */
}

/* 2. Flexbox (great for multiple children with gap) */
.center-flex {
  display: flex;
  justify-content: center;
  align-items: center;
}

/* 3. Auto margins inside Flex/Grid (absorbs remaining space on either axis) */
.flex-container { display: flex; }
.push-right { margin-inline-start: auto; }
.center-child { margin: auto; } /* centers both horizontally AND vertically */
```

**Watch out for:** In Flexbox, `flex-direction: column` flips the axes — `justify-content` becomes vertical and `align-items` becomes horizontal. In Grid, `justify-*` is always inline and `align-*` is always block.

---

### 🟢 Q7. How do `display: none`, `visibility: hidden`, and `opacity: 0` differ?

> **Status:** ⬜ Not Reviewed

**Answer:**
All three hide an element visually, but they behave very differently for layout space, rendering cost, clicks, and screen readers (and `.sr-only` handles the opposite case: visually hidden *but* readable by screen readers).

| Technique | Keeps space? | Rendering stages triggered | Screen readers see it? | Clickable / focusable? | Children can override? |
|---|---|---|---|---|---|
| `display: none` | **No** | Layout + Paint + Composite | **No** | **No** | No |
| `visibility: hidden` | **Yes** | **Paint** + Composite (no reflow) | **No** | **No** | **Yes** (`visibility: visible`) |
| `opacity: 0` | **Yes** | **Composite** only | **Yes** | **Yes** (unless `pointer-events: none` / `inert`) | No (children stay `0`) |
| `.sr-only` | No visual space (1×1px clipped) | Static utility (toggling triggers Layout + Paint + Composite) | **Yes** (built for screen readers) | Yes (e.g. skip links) | — |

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

**2 gotchas interviewers love:**
- **`visibility: hidden` does NOT trigger Layout (reflow)** — the box stays in place, so only Paint/Composite runs. It also removes the element from keyboard focus; **`opacity: 0`** is the trap that leaves invisible buttons still clickable and tabbable.
- **You *can* animate `display: none` in modern CSS** using `transition-behavior: allow-discrete` and `@starting-style` (see Q40).

---

### 🟢 Q8. What is the CSS cascade, and how is it different from specificity?

> **Status:** ⬜ Not Reviewed

**Answer:**
The **cascade** is the full tie-breaking pipeline the browser runs when multiple rules target the same property on an element — **specificity** is just one late step inside it.

**Cascade priority (highest to lowest):**
1. **Origin & Importance** — Active CSS transitions > User-Agent `!important` > User `!important` > Author `!important` > CSS `@keyframes` animations > Author normal > User normal > User-Agent normal.
2. **Context (Element-attached inline `style=""`)** — Within the same origin and importance, the browser checks inline `style=""` *before* `@layer` and specificity. Normal inline styles beat all normal author stylesheets (layered or unlayered), and `!important` inline styles beat all `!important` author stylesheets.
3. **Cascade Layers (`@layer`)** — Normal unlayered CSS beats all layered CSS, and later layers beat earlier layers (for `!important`, layer order reverses — see Q39).
4. **Specificity** — ID > Class/Attribute/Pseudo-class > Element/Pseudo-element (see Q3).
5. **Scope proximity (`@scope`)** — When specificity ties, a closer scoping root beats a farther one (see Q44).
6. **Source order** — Last rule wins if everything above ties.

**Key takeaway:** Origin and `@layer` run *before* specificity. A plain `.btn` in unlayered CSS (or a later `@layer`) beats `#app .sidebar .btn.primary` in an earlier `@layer`.

---

### 🟢 Q9. What is the difference between `inline`, `inline-block`, and `block`?

> **Status:** ⬜ Not Reviewed

**Answer:**
They control whether an element starts on a new line and whether it respects `width`, `height`, and vertical spacing.

| | `inline` | `inline-block` | `block` |
|---|---|---|---|
| New line? | No | No | Yes (fills available inline width by default) |
| `width` / `height` respected? | **No** (except *replaced* elements like `<img>`, `<video>`, `<input>`) | Yes | Yes |
| Vertical `margin` (`top`/`bottom`) | **Ignored** | Respected | Respected |
| Vertical `padding` / `border` | Paints visually, but **doesn't** push surrounding lines away | Respected | Respected |
| Horizontal `margin` / `padding` | Respected | Respected | Respected |

```css
.inline       { display: inline; }       /* e.g., <span>, <a>, <strong>, <img> (replaced) */
.inline-block { display: inline-block; } /* e.g., <button> (in most UAs), custom badges */
.block        { display: block; }        /* e.g., <div>, <p>, <section>, <h1> */
```

**Watch out for:** `<img>` is `display: inline` by default, *not* `inline-block`. It respects `width`, `height`, and vertical margins only because it's a **replaced element** (external content with built-in dimensions).

---

### 🟢 Q10. What is the difference between pseudo-classes and pseudo-elements?

> **Status:** ⬜ Not Reviewed

**Answer:**
**Pseudo-classes (`:`)** match real DOM elements in a specific state or position, while **pseudo-elements (`::`)** target a sub-part of an element or generated content that isn't a real DOM node.

```css
/* Pseudo-classes (single colon) — state, position, or relationship */
a:hover { color: red; }
input:invalid { border-color: red; }
li:nth-child(odd) { background: #f8f8f8; }

/* Pseudo-elements (double colon) — sub-part or generated content */
p::first-line { font-weight: bold; }
.badge::before { content: ""; display: inline-block; }
input::placeholder { color: gray; }
dialog::backdrop { background: rgb(0 0 0 / 50%); }
```

**Good to know:**
- **Specificity:** Pseudo-classes count in the **class** column `(0,1,0)`; pseudo-elements count in the **element** column `(0,0,1)`.
- **Accessibility:** Text put in `::before`/`::after` via `content: "..."` isn't in the DOM, and screen readers announce it inconsistently. Don't put essential text there — and for decorative symbols, add empty CSS alt text (`content: "★" / ""`) so screen readers skip it.

---

### 🟢 Q11. What is margin collapsing and how do you stop it?

> **Status:** ⬜ Not Reviewed

**Answer:**
When two **block-level** elements' **vertical** (block-axis) margins touch in normal flow, they merge into a single margin instead of stacking. Horizontal margins never collapse.

**How the browser calculates the collapsed margin:**
- Both positive → **largest** wins (`30px` + `20px` = `30px`).
- One positive, one negative → **summed** (`30px` + `-10px` = `20px`).
- Both negative → **most negative** wins (`-30px` + `-10px` = `-30px`).

**3 places it happens:**
1. **Adjacent siblings:** `.a { margin-bottom: 30px }` above `.b { margin-top: 20px }` produces a `30px` gap.
2. **Parent and first/last child:** Without a border, padding, inline content, or BFC between them, the child's `margin-top` pokes out above the parent.
3. **Empty blocks:** A block with no height, padding, border, or content collapses its own `margin-top` and `margin-bottom`.

**How to stop it:**
- Add `display: flow-root` on the parent (creates a Block Formatting Context cleanly with zero side effects — see Q18).
- Add `padding` or `border` to the parent.
- Use Flexbox or Grid — margins **never collapse** inside flex or grid containers (and `gap` avoids margin spacing altogether).

```css
.parent { display: flow-root; } /* modern, side-effect-free fix */
```

---

### 🟢 Q12. What are CSS combinators and how do they work?

> **Status:** ⬜ Not Reviewed

**Answer:**
Combinators connect two selectors by their DOM relationship — and they add **zero** specificity.

| Combinator | Syntax | Matches |
|---|---|---|
| Descendant | `A B` | `B` anywhere inside `A` (any depth) |
| Child | `A > B` | `B` that is a **direct child** of `A` |
| Next-sibling (adjacent) | `A + B` | `B` **immediately after** `A` (same parent) |
| Subsequent-sibling (general) | `A ~ B` | Any `B` **anywhere after** `A` (same parent) |

```css
.nav li { }         /* any <li> inside .nav at any depth */
.nav > li { }       /* only direct <li> children of .nav */
h2 + p { }          /* the <p> directly after an <h2> */
h2 ~ p { }          /* all <p> siblings after an <h2> */
```

**Good to know:**
- The "lobotomized owl" selector `.stack > * + * { margin-block-start: 1rem; }` spaces every sibling except the first (though Flex/Grid `gap` is usually cleaner now).
- Paired with `:has()`, you can even style *previous* siblings (`label:has(+ input:focus)` — see Q29).

---

### 🟢 Q13. What is a CSS reset or normalize.css, and why use one?

> **Status:** ⬜ Not Reviewed

**Answer:**
Browsers ship slightly different default stylesheets (heading margins, list padding, `<button>` fonts, form controls), so a reset or normalize file gives you a clean, predictable starting point before your own CSS runs.

- **Classic Reset (e.g. Eric Meyer):** Wipes almost every default to zero so you style everything from scratch.
- **Normalize.css:** Keeps helpful semantic defaults (like heading sizes) while smoothing out cross-browser quirks.
- **Modern CSS Reset (e.g. Josh Comeau, Andy Bell, Tailwind Preflight):** A small set of targeted layout fixes, ideally wrapped in `@layer reset` (see Q39) so your component styles always beat it without specificity battles:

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

### 🟢 Q14. How do `overflow: hidden`, `clip`, `scroll`, and `auto` differ?

> **Status:** ⬜ Not Reviewed

**Answer:**
`overflow` decides what happens when content spills past an element's padding box — and the sneaky difference between `hidden` and `clip` is whether the box becomes a scroll container.

| Value | Clips overflow? | Shows scrollbars? | JS-scrollable (`scrollTop`)? | Creates BFC / breaks `position: sticky`? |
|---|---|---|---|---|
| `visible` (default) | No | No | No | No |
| `hidden` | Yes | No | **Yes** (still a scroll container) | **Yes** (breaks `sticky` inside) |
| `clip` | Yes | No | **No** (not a scroll container) | **No** (`sticky` still works!) |
| `scroll` | Yes | Always (on persistent-scrollbar OSes) | Yes | Yes |
| `auto` | Yes | Only when content overflows | Yes | Yes |

```css
.safe-clip {
  overflow-x: clip;         /* clips horizontal overflow without breaking sticky */
  overflow-clip-margin: 8px; /* optional: allow box-shadow bleed (note: lacks Safari support) */
}

/* Classic single-line & multi-line text truncation */
.truncate {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.clamp-2 {
  display: -webkit-box;
  -webkit-line-clamp: 2; /* unprefixed `line-clamp` is standardizing */
  -webkit-box-orient: vertical;
  overflow: hidden;
}
```

**Why `overflow: clip` is a modern must-know:**
- It blocks even programmatic scrolling and never creates a scroll container, so `position: sticky` children keep working (see Q4).
- You can mix `overflow-x: clip` with `overflow-y: visible` — whereas `overflow-x: hidden` forces `overflow-y: visible` to compute to `auto`.

---

### 🟢 Q15. What is `aspect-ratio` and what problem does it solve?

> **Status:** ⬜ Not Reviewed

**Answer:**
`aspect-ratio` locks an element to a preferred width-to-height ratio so the browser calculates the missing dimension automatically — replacing the old `padding-top: 56.25%` + `position: absolute` hack with one line.

```css
.video-wrapper { aspect-ratio: 16 / 9; }
.avatar { width: 80px; aspect-ratio: 1; object-fit: cover; }
```

**Good to know:**
- **Prevents CLS:** Reserves exact space before images, videos, or iframes finish loading.
- **Watch out for:** If you explicitly set *both* `width` and `height`, `aspect-ratio` is ignored. Also, if inner content is taller than the ratio box, the box grows by default unless you constrain it (`overflow: hidden` or `min-height: 0`).

---

### 🟢 Q16. How do `:focus`, `:focus-visible`, and `:focus-within` differ?

> **Status:** ⬜ Not Reviewed

**Answer:**
They all react to focus, but differ on *how* focus arrived and *which* element gets styled.

- **`:focus`** — Matches whenever an element has focus (mouse click, touch, or keyboard `Tab`). Often shows noisy focus rings on mouse clicks.
- **`:focus-visible`** — Matches only when the browser decides a visible ring is actually helpful (keyboard navigation, programmatic focus after keyboard use, or always on text `<input>`s), skipping mouse-click rings on buttons.
- **`:focus-within`** — Matches a **parent** whenever *any* descendant has focus — great for highlighting a whole form group or dropdown wrapper with zero JS.

```css
/* Custom ring for keyboard users, clean for mouse clicks */
button:focus-visible {
  outline: 2px solid #0066ff;
  outline-offset: 2px;
}

.form-group:focus-within {
  border-color: #0066ff;
}
```

**Watch out for:** Never strip `outline: none` on `:focus` without adding a high-contrast `:focus-visible` replacement — removing focus indicators breaks keyboard accessibility (WCAG 2.4.7 / 2.4.11).

---

### 🟡 Q17. How do `flex-grow`, `flex-shrink`, `flex-basis`, and `min-width: 0` work?

> **Status:** ⬜ Not Reviewed

**Answer:**
The `flex` shorthand sets three properties — `flex: <grow> <shrink> <basis>` — to control a flex item's starting size and how it expands or shrinks. Adding `min-width: 0` fixes the #1 Flexbox overflow bug.

- **`flex-basis`** — Starting size along the main axis *before* free space is divided (`auto` uses `width`/`height` or content size; `0%` ignores content size).
- **`flex-grow`** — Share of **extra** free space the item absorbs (default `0`: don't grow).
- **`flex-shrink`** — Share of **overflow** the item gives up when space is tight (default `1`: shrink proportionally).

| Shorthand | Expands to | Behavior |
|---|---|---|
| `flex: initial` (default) | `0 1 auto` | Sizes to content; can shrink, won't grow |
| `flex: 1` | `1 1 0%` | Ignores content width; splits space **equally** across `flex: 1` siblings |
| `flex: auto` | `1 1 auto` | Starts from content size, then splits leftover space |
| `flex: none` | `0 0 auto` | Rigid — never grows or shrinks (great for icons/fixed buttons) |

**Watch out for — the #1 Flexbox bug (`min-width: 0`):**
- Flex items default to `min-width: auto` (and `min-height: auto` in columns), which refuses to shrink below the item's **minimum content size** — breaking `text-overflow: ellipsis` or letting long URLs blow out the row.
- Set `min-width: 0` (or `overflow: hidden`) on the flex item to allow shrinking:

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

*(Same trap in CSS Grid: `1fr` means `minmax(auto, 1fr)` — use `minmax(0, 1fr)` or `min-width: 0`.)*

---

### 🟡 Q18. What is a Block Formatting Context (BFC), and what problems does it solve?

> **Status:** ⬜ Not Reviewed

**Answer:**
A **Block Formatting Context (BFC)** is a self-contained layout bubble where floats and vertical margins stay completely isolated from the rest of the page.

**3 classic problems it solves:**
1. **Stops parent–child margin collapsing** — a child's `margin-top` can't escape a BFC parent (see Q11).
2. **Contains internal floats** — a BFC parent expands to wrap floated children (replacing the old clearfix hack).
3. **Stops blocks from wrapping under a float** — a BFC sibling sits cleanly next to a floated box instead of flowing beneath it.

**How to create one:**
- **`display: flow-root`** — the **modern, purpose-built** way with zero side effects (no clipping, no scrollbars, no positioning changes).
- **Side-effect triggers:** `overflow` other than `visible`/`clip`, `position: absolute`/`fixed`, `display: inline-block`/`table-cell`, flex/grid items, `contain: layout`/`paint`/`content`/`strict`, and `float` (not `none`).

```css
/* Purpose-built BFC: wraps floats & prevents margin collapse with no clipping */
.card { display: flow-root; }
```

---

### 🟡 Q19. What is a stacking context and why does `z-index` sometimes not work?

> **Status:** ⬜ Not Reviewed

**Answer:**
A **stacking context** is a sealed painting group — `z-index` only compares elements inside the *same* group, so a child with `z-index: 9999` can never jump above a sibling whose parent has a higher stacking order.

```text
Top Layer (<dialog>.showModal(), [popover])  <- always above all
================================================================
Root Stacking Context:
+-- Sibling B (z-index: 2) ------------------+  <- paints ABOVE
+-- Parent A  (z-index: 1) ------------------+     Parent A & Child
|    +-- Child (z-index: 999) -- trapped! --+|
+--------------------------------------------+
```

**What creates a stacking context:**
- Root `<html>` element.
- `position: relative` or `absolute` with a non-`auto` `z-index`.
- **`position: fixed` or `sticky` — always**, even with `z-index: auto`.
- **Flex or Grid items** with a non-`auto` `z-index` (no `position` needed).
- `opacity < 1`, `transform`, `filter`, `backdrop-filter`, `clip-path`, `mask`, `perspective`, or non-`normal` `mix-blend-mode`.
- `isolation: isolate` (purpose-built, zero visual side effects).
- `contain: layout`, `paint`, `strict`, or `content`.
- `will-change` naming any property above (e.g. `will-change: transform`).

**Why `z-index` "doesn't work":**
1. The element is `position: static` (and not a flex/grid item), so `z-index` is ignored.
2. The two elements live in **different** stacking contexts, so the browser compares their ancestor contexts instead:

```css
.parent  { position: relative; z-index: 1; }   /* stacking context A */
.child   { position: absolute; z-index: 999; } /* trapped inside A */
.sibling { position: relative; z-index: 2; }   /* paints ABOVE .child */
```

**Good to know:** Native `<dialog>.showModal()` and `[popover]` render in the browser's **top layer**, which sits above *every* stacking context regardless of `z-index`.

---

### 🟡 Q20. How do `inherit`, `initial`, `unset`, `revert`, and `revert-layer` differ?

> **Status:** ⬜ Not Reviewed

**Answer:**
These five CSS-wide keywords work on *any* property to reset it or roll it back to an earlier point in the cascade.

| Keyword | What it sets | When to use |
|---|---|---|
| `inherit` | Parent's computed value (even for non-inherited properties like `border`) | Make `<button>`/`<input>` inherit `font` or `color` |
| `initial` | The **CSS spec's** initial value (*not* the browser default — e.g. `display: initial` turns a `<div>` into `inline`!) | Rarely what you want — common trap |
| `unset` | `inherit` if the property naturally inherits (`color`, `font`); `initial` otherwise (`margin`, `display`) | Wiping everything on a custom widget (`all: unset`) |
| `revert` | Rolls back to the **previous cascade origin** (usually the browser's user-agent stylesheet, so `<div>` stays `block` and `<ul>` keeps bullets) | Undo your own CSS while keeping sensible browser defaults |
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

**Watch out for:** `initial` resets to the *spec* default (`display: inline`, `color: CanvasText`), not the HTML tag's browser default. Reach for `revert` when you want browser defaults back.

---

### 🟡 Q21. How do CSS custom properties and `@property` work?

> **Status:** ⬜ Not Reviewed

**Answer:**
CSS custom properties (`--name: value`) are live, runtime variables that follow the cascade and inheritance — and `@property` gives them a real type so the browser can smoothly animate them.

```css
:root { --color-primary: #0066ff; }
.button { background: var(--color-primary, #0055cc); } /* fallback if unset */
```

**Watch out for:**
- **Case-sensitive:** `--Color` and `--color` are two different variables.
- **Inherited by default:** Setting `--accent: green` on `.card` cascades to descendants (unless registered with `inherits: false` via `@property`).
- **Nested & comma fallbacks:** `var(--a, var(--b, black))` works, and commas after the first belong to the fallback (`var(--font, Inter, sans-serif)`).
- **Invalid `var()` falls back to `unset`, not the prior declaration (IACVT):** If `--size: 20px` is used in `color: var(--size)`, the browser already discarded earlier `color` rules at parse time, so `color` resets to `unset` (inherited/initial) instead of falling back to the previous `color` declaration.
- **Animating variables with `@property` (Baseline):** Untyped custom properties snap between values because CSS sees them as raw text tokens. Registering a type lets the browser animate between values smoothly (like rotating a gradient):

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

### 🟡 Q22. How do BEM, Tailwind, and modern native CSS compare?

> **Status:** ⬜ Not Reviewed

**Answer:**
All three exist to stop global class collisions and specificity wars — BEM uses naming conventions, Tailwind uses atomic utility classes, and modern native CSS uses built-in scoping and layers.

| Approach | How it works | Strength | Trade-off |
|---|---|---|---|
| **BEM** | Flat single-class naming (`.block`, `.block__element`, `.block--modifier`) keeping specificity at `(0,1,0)` | Clean HTML/CSS separation; readable semantic names | Relies on team consistency; CSS grows with every component |
| **Utility-first (Tailwind)** | Composes single-purpose classes directly in markup (`flex items-center gap-3 p-4 rounded-lg`) | Fast iteration, tiny tree-shaken CSS, built-in design scale | Verbose markup; relies on framework components for reuse |
| **Modern native CSS (`@layer`, `@scope`, CSS Modules)** | Uses platform/bundler cascade layers and scoping so plain class names don't clash | Built-in scoping and cascade control | Less standardized than Tailwind's utility vocabulary |

**Watch out for (BEM rule):** Elements never mirror DOM nesting — always write `.card__title`, never `.card__body__title`, even when the title sits inside `.card__body`:

```html
<article class="card card--featured">
  <div class="card__body">
    <h2 class="card__title">Flat element naming</h2>
  </div>
</article>
```

---

### 🟡 Q23. How do CSS transitions, `@keyframes`, and JS animations compare?

> **Status:** ⬜ Not Reviewed

**Answer:**
CSS transitions/keyframes and the Web Animations API (`el.animate()`) can run off the main thread on the **compositor thread** for buttery smoothness, while JS `requestAnimationFrame` animations run on the **main thread** in exchange for full JS control.

| | CSS Transitions / `@keyframes` | JS (`requestAnimationFrame`, GSAP) | Web Animations API (`el.animate()`) |
|---|---|---|---|
| Thread | **Compositor thread** for `transform` and `opacity` (`clip-path`/`filter` acceleration is browser- and condition-dependent) | **Main thread** per frame (can jank under heavy JS) | **Compositor thread** for compositor-friendly properties |
| Control | Declarative; **transitions** handle 2-state changes (`start → end`, reversible on interrupt), **`@keyframes`** handle multi-step loops or auto-play | Full JS control (springs, physics, dynamic targets, scrubbing) | Native JS control (`play`, `pause`, `reverse`, `playbackRate`, `finished` Promise) |
| Best for | Hover/focus states, UI transitions, scroll-driven animations (Q41) | Complex timelines, physics, canvas/SVG morphing | Dynamic JS-triggered UI motion with zero library weight |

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

```js
// Web Animations API: JS control + compositor-thread performance
const anim = element.animate(
  [{ transform: 'translateX(0)' }, { transform: 'translateX(100px)' }],
  { duration: 300, easing: 'ease-out', fill: 'forwards' }
);
await anim.finished;
```

**Good to know:** Whether you use CSS or JS, stick to animating **`transform`** and **`opacity`** (reliably compositor-only) instead of `top`/`left`/`width`/`height` (which trigger Layout + Paint every frame — see Q37).

---

### 🟡 Q24. How do media queries work, and what is mobile-first vs desktop-first CSS?

> **Status:** ⬜ Not Reviewed

**Answer:**
Media queries apply CSS conditionally based on viewport size, device capabilities (`pointer: coarse`, `hover: hover`, `orientation`), or user preferences (`prefers-color-scheme`, `prefers-reduced-motion`). Modern CSS also supports clean **range syntax** (`width >= 768px`).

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

- **Mobile-first (`min-width` / `width >=`):** Base styles target small screens, then layer on multi-column layouts as screens widen. Cleaner overrides, prioritizes core content, and matches progressive enhancement.
- **Desktop-first (`max-width` / `width <=`):** Base styles target desktop, then tear down and stack for mobile — often forcing you to undo desktop rules back to defaults.

*(For components that adapt to their own parent instead of the viewport, use **Container Queries** — see Q32.)*

---

### 🟡 Q25. How do `fr`, `minmax()`, and `auto-fit` vs `auto-fill` work in CSS Grid?

> **Status:** ⬜ Not Reviewed

**Answer:**
Together they let you build responsive multi-column grids with **zero media queries** — `fr` divides leftover space, `minmax()` sets track floor/ceiling bounds, and `auto-fit`/`auto-fill` decide how many columns fit.

- **`fr` (fraction):** Splits **remaining free space** after fixed tracks and gaps take their share. (`1fr` is actually `minmax(auto, 1fr)` — use `minmax(0, 1fr)` so long content can't blow out a column.)
- **`minmax(min, max)`:** Clamps a track between a minimum and maximum size.
- **`auto-fit` vs `auto-fill`** (inside `repeat()`): Only differ when there are **fewer items than columns that could fit**:
  - **`auto-fill`** keeps empty implicit tracks open, so items stay at their track width instead of stretching.
  - **`auto-fit`** collapses empty tracks to `0px`, letting existing items stretch across the full row.

```css
/* Responsive card grid with zero media queries (safe on narrow screens via min()) */
.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(260px, 100%), 1fr));
  gap: 1.5rem;
}
```

**Good to know:** Wrapping the minimum in `min(260px, 100%)` prevents horizontal overflow when the container itself is narrower than `260px`.

---

### 🟡 Q26. How do `clamp()`, `min()`, and `max()` help with responsive design?

> **Status:** ⬜ Not Reviewed

**Answer:**
These CSS math functions compute fluid sizes dynamically in one line — no media-query breakpoints needed.

- **`clamp(min, preferred, max)`** — Scales smoothly with `preferred` while staying strictly between `min` and `max`:

```css
h1 {
  /* Scales smoothly between 1.5rem and 3rem; includes rem so browser zoom/font-size still works */
  font-size: clamp(1.5rem, 1rem + 2.5vw, 3rem);
}
```

- **`min(a, b, ...)`** — Picks the **smallest** value (sets a max cap):

```css
.container { width: min(90%, 72rem); margin-inline: auto; }
```

- **`max(a, b, ...)`** — Picks the **largest** value (sets a min floor):

```css
.section { padding-block: max(2rem, 5vh); }
```

**Watch out for (accessibility):** In `clamp()` typography, always mix a `rem` base with `vw` in the middle argument (e.g. `1rem + 2vw`, never pure `4vw`), otherwise zooming the page can fail to resize text for WCAG 1.4.4 (200% zoom).

---

### 🟡 Q27. What are CSS logical properties, and why use them over physical ones?

> **Status:** ⬜ Not Reviewed

**Answer:**
**Physical properties** (`margin-left`, `padding-top`, `width`, `top`/`left`) are locked to screen edges, while **logical properties** (`margin-inline-start`, `padding-block`, `inline-size`, `inset-inline`) automatically flip with the page's writing mode and text direction (like RTL Arabic or Hebrew).

- **Inline axis:** The direction text flows across a line (`margin-inline-start`, `padding-inline`, `inline-size`, `inset-inline`).
- **Block axis:** The direction blocks stack (`margin-block-end`, `padding-block`, `block-size`, `inset-block`).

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

**Good to know:** Even in LTR-only apps, logical shorthands are cleaner — `padding-inline: 1rem` (left + right), `margin-block: 2rem` (top + bottom), and `inset: 0` (all four sides = `0`).

---

### 🟡 Q28. What is `will-change`, and when should you use (or avoid) it?

> **Status:** ⬜ Not Reviewed

**Answer:**
`will-change` gives the browser a heads-up that a property is about to animate so it can pre-promote the element to its own **compositor layer**, avoiding first-frame stutter.

```css
.drawer.is-opening { will-change: transform, opacity; }
```

- **When to use it:** Only as a targeted fix after profiling (Chrome DevTools Performance / Layers panel) shows layer-creation jank right before an animation starts (e.g. a heavy slide-in drawer or modal).
- **When NOT to use it:**
  - **Never apply it broadly** (like `* { will-change: transform; }`) — every promoted layer eats GPU memory (VRAM) and can crash mobile tabs or make frame rates *worse*.
  - **Don't leave it on permanently** — toggle it on right before the interaction (e.g. on parent `:hover` or via JS) and reset to `auto` on `animationend`/`transitionend`.
  - **Watch out for side effects:** `will-change: transform` creates a new **stacking context** (Q19) and traps `position: fixed` descendants (Q4).

---

### 🟡 Q29. What are `:is()`, `:where()`, and `:has()`?

> **Status:** ⬜ Not Reviewed

**Answer:**
They're three modern functional pseudo-classes supported in all evergreen browsers: `:is()` groups selectors, `:where()` groups them with **zero specificity**, and `:has()` lets you style a parent or previous sibling based on what's inside or after it.

1. **`:is(selector-list)`** — Cuts down repetitive selectors and uses a **forgiving selector list** (one invalid selector inside won't break the whole rule). Takes the specificity of its **most specific argument**, even when a simpler one matched:

```css
/* Specificity = (1,0,1) even when matching <article> p, because #sidebar is in the list */
:is(#sidebar, article) p { line-height: 1.6; }
```

2. **`:where(selector-list)`** — Same grouping and forgiving behavior, but **always `(0,0,0)` specificity** — ideal for base/reset styles that component classes should easily override:

```css
:where(header, main, footer) p { color: #333; } /* specificity (0,0,1) for p only */
```

3. **`:has(relative-selector-list)`** — The **parent & previous-sibling selector**, letting you style an element based on its descendants or following siblings with zero JS:

```css
/* Parent styling: highlight a card only when it contains an image */
.card:has(img) { grid-template-columns: 200px 1fr; }

/* Previous-sibling styling: style a label when the following input is invalid */
label:has(+ input:user-invalid) { color: crimson; }

/* Quantity query: switch layout when a list has 4+ items */
.grid:has(> :nth-child(4)) { grid-template-columns: repeat(2, 1fr); }
```

**Watch out for:** `:has()` also takes the specificity of its most specific argument (just like `:is()`), and you can't nest `:has()` inside another `:has()`.

---

### 🟡 Q30. How does native CSS nesting differ from Sass nesting?

> **Status:** ⬜ Not Reviewed

**Answer:**
Native CSS nesting (including the relaxed syntax shipped across all modern browsers in late 2023) lets you nest rules and `@media`/`@container` queries directly in plain CSS — but it behaves differently from Sass under the hood.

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

**4 real differences from Sass:**
- **No BEM string joining:** Sass compiles `.card { &__title {} }` into `.card__title`. Native CSS **can't** do that — `&` represents the matched selector object, not a text prefix.
- **Specificity via `:is()`:** Native nesting wraps `&` in `:is()`, so `.card, #hero { & p {} }` becomes `:is(.card, #hero) p` (ID specificity even on `.card p`!). Sass compiles separate flat selectors (`.card p, #hero p`) with independent specificities.
- **Live CSSOM vs compiled output:** Native nested rules live in the browser's CSSOM with no build step; Sass flattens them at build time.
- **No preprocessor logic:** Native CSS still doesn't replace Sass mixins, loops, or build-time functions.

---

### 🟡 Q31. What is CSS subgrid, and what problem does it solve?

> **Status:** ⬜ Not Reviewed

**Answer:**
A regular nested grid creates its own isolated tracks, whereas **subgrid** (`grid-template-rows: subgrid` and/or `grid-template-columns: subgrid`) lets a nested grid **inherit the parent grid's tracks** so grandchildren line up cleanly across sibling cards.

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

**Why it matters:** If one card has a 3-line title and its neighbor has a 1-line title, `subgrid` automatically lines up every card's image, body, and footer across the row — no fixed heights or JS height-syncing needed.

---

### 🟡 Q32. How do container queries, container units, and style queries work?

> **Status:** ⬜ Not Reviewed

**Answer:**
`@media` queries check the **viewport**, while **Container Queries (`@container`)** check a **specific parent container's size or custom-property style** — so a component adapts automatically whether you drop it in a narrow sidebar or a wide main column.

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

- **Container Query Units (`cqw`, `cqh`, `cqi`, `cqb`, `cqmin`, `cqmax`):** `1cqi` = 1% of the nearest query container's inline size (width in horizontal text), letting typography and spacing scale to *the component itself*:

```css
.card__title {
  font-size: clamp(1rem, 4cqi, 1.75rem);
}
```

- **Style Queries (`@container style(...)`):** Query a container's computed **CSS custom property** without even setting `container-type` *(check MDN Baseline status and use as progressive enhancement)*:

```css
.card-wrapper { --variant: featured; }

@container style(--variant: featured) {
  .card { border: 2px solid gold; background: #fffbeb; }
}
```

**Watch out for:**
- A container **can't query itself** — `@container` rules only style its *descendants*.
- Prefer `container-type: inline-size` over `size`, because `size` applies full size containment and collapses the container's height to `0` unless you give it an explicit height.

---

### 🟡 Q33. What are `svh`, `lvh`, and `dvh`, and why were they added?

> **Status:** ⬜ Not Reviewed

**Answer:**
On mobile browsers, the address bar and bottom toolbar grow and shrink as you scroll, and classic `100vh` usually assumed the bars were hidden — clipping bottom buttons on initial load. `svh`, `lvh`, and `dvh` let you pick the exact viewport state you want (all also come in `w`, `i`, `b`, `min`, `max` variants).

```text
svh (UI expanded)           lvh (UI collapsed)
+------------------+        +------------------+
| [  address bar ] |        |                  |
+------------------+        |                  |
|                  |        |                  |
|   100svh area    |        |   100lvh area    |
|   (safe, no clip)|        |   (max height)   |
+------------------+        |                  |
| [ bottom bar   ] |        |                  |
+------------------+        +------------------+
(100dvh resizes live between svh and lvh on scroll)
```

| Unit | Measures viewport when browser UI is... | Best for |
|---|---|---|
| `svh` (Small) | **Fully expanded** (smallest visible area) | Full-screen heroes & CTAs that must **never clip** on load; zero scroll jank |
| `lvh` (Large) | **Fully collapsed** (largest visible area) | Background art meant to fill maximum expanded space |
| `dvh` (Dynamic) | **Live** as browser UI expands and collapses | App shells/modals that must match current visible height |

```css
.hero {
  min-height: 100vh;  /* legacy fallback */
  min-height: 100svh; /* safe, stable — never jumps during scroll */
}
.app-shell {
  min-height: 100dvh; /* adapts live as address bar hides/shows */
}
```

**Good to know:** Prefer `min-height: 100svh` over `height: 100dvh` on normal scrolling pages — `dvh` recalculates layout while the address bar animates, which can cause visible jumps.

---

### 🟡 Q34. How do you design for `prefers-color-scheme` and `prefers-reduced-motion`?

> **Status:** ⬜ Not Reviewed

**Answer:**
Both are user-preference media queries that read OS/browser settings so your UI automatically adapts to dark mode and motion sensitivity.

- **`prefers-color-scheme` (`light` | `dark`):** Switches your theme tokens to match the OS. Pair it with `color-scheme: light dark` so native scrollbars, form controls, and `light-dark()` (Q35) adapt automatically:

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

- **`prefers-reduced-motion` (`reduce` | `no-preference`):** Protects users with vestibular disorders or motion sensitivity (WCAG 2.3.3). Put big slides/zooms inside `no-preference`, and keep a gentle cross-fade as the baseline so users still get visual feedback:

```css
.modal { transition: opacity 150ms ease; }

@media (prefers-reduced-motion: no-preference) {
  .modal { transition: opacity 200ms ease, transform 200ms ease; }
}
```

**Good to know:** Also keep `prefers-contrast: more` and `forced-colors: active` (Windows High Contrast mode) on your radar.

---

### 🟡 Q35. How do `oklch()`, `color-mix()`, relative colors, and `light-dark()` simplify theming?

> **Status:** ⬜ Not Reviewed

**Answer:**
Modern CSS replaces legacy sRGB guesswork, Sass color helpers (`lighten()`, `darken()`, `rgba()`), and duplicated dark-mode blocks with a perceptually uniform color space and built-in color functions that work directly on live CSS variables.

| Feature | What it solves |
|---|---|
| **`oklch(L C H)`** | Perceptually uniform lightness (equal `L` = equal brightness across hues), vivid Display P3 colors, and clean gradients (`in oklch`). |
| **`color-mix()`** | Blends two colors in any space (`oklch`, `srgb`) for hover shades and transparent tints from a single token. |
| **Relative colors (`from`)** | Extracts channels from any color/variable so you can adjust lightness or alpha on the fly. |
| **`light-dark(a, b)`** | Picks light or dark automatically from `color-scheme` (root or per-subtree) without duplicating `@media` blocks. |

```css
:root {
  color-scheme: light dark;
  --brand: oklch(60% 0.18 255);
  --surface: light-dark(#ffffff, #141414);
  --brand-ghost: oklch(from var(--brand) l c h / 0.12);
}

.btn { background: var(--brand); }
.btn:hover { background: color-mix(in oklch, var(--brand) 85%, black); }
.force-dark { color-scheme: dark; } /* flips light-dark() inside automatically */
```

---

### 🟡 Q36. How does web font loading affect performance and CLS?

> **Status:** ⬜ Not Reviewed

**Answer:**
Browsers only fetch a custom web font once they see text using it, which can cause either invisible text (**FOIT**) or a jarring layout jump when the real font swaps in (**FOUT → CLS**).

- **FOIT (Flash of Invisible Text):** Text stays hidden while the font downloads (hurts LCP and perceived speed).
- **FOUT (Flash of Unstyled Text):** Fallback font renders first, then swaps to the web font — causing **Cumulative Layout Shift (CLS)** if the letter widths/heights don't match.

**3 main CSS fixes:**
- **`font-display`:**
  - `swap` — Shows fallback immediately and swaps whenever the web font arrives (great for LCP; pair with metric overrides to avoid CLS).
  - `optional` — Gives the font a tiny (~100ms) window; if it isn't ready/cached, sticks with the fallback for this page load (**zero CLS**, ideal for body text on strict Core Web Vitals budgets).
  - `fallback` — Middle ground: short block (~100ms) + short swap window (~3s).
- **Metric overrides (`size-adjust`, `ascent-override`, `descent-override`):** Tweak the fallback system font's dimensions to match the web font so swapping causes near-zero shift.
- **Variable fonts (`woff2`) & `unicode-range`:** Pack multiple weights/widths (`font-weight: 100 900`) into **one** `.woff2` file instead of 6 requests, and subset by script (e.g. Latin) so browsers only download characters they need.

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

### 🔴 Q37. Explain the browser rendering pipeline: Layout, Paint, and Composite.

> **Status:** ⬜ Not Reviewed

**Answer:**
Once the browser builds the DOM, CSSOM, and render tree, every frame runs through up to three stages — **Layout**, **Paint**, and **Composite** — and changing a CSS property only re-runs the *minimum* stages it affects.

```text
width/top/font-size:  [ Layout ] ──▶ [ Paint ] ──▶ [ Composite ]
color/bg/visibility:                 [ Paint ] ──▶ [ Composite ]
transform/opacity:                                 [ Composite ] (GPU)
```

1. **Layout (Reflow)** *(main thread)* — Figures out exact box positions and sizes (`width`, `height`, `x`, `y`, line wrapping) for every visible node.
2. **Paint** *(main thread → raster threads)* — Main thread records **display lists** (drawing instructions for text, colors, borders, shadows) per layer; **rasterization** turns those into bitmap tiles **off the main thread** on raster workers / GPU.
3. **Composite** *(compositor / GPU thread)* — Stacks rasterized layers together, applying transforms, opacity, clipping, and scrolling to produce the final frame.

| What you change | Stages re-run |
|---|---|
| `transform`, `opacity` (on a promoted layer) | **Composite only** — skips main-thread layout & paint |
| `color`, `background-color`, `box-shadow`, `visibility` | **Paint + Composite** (box geometry didn't change) |
| `width`, `height`, `margin`, `padding`, `font-size`, `top`/`left` | **Layout + Paint + Composite** (most expensive) |

**Watch out for — Layout thrashing (forced synchronous layout):**
Reading a layout measurement (`offsetWidth`, `clientHeight`, `getBoundingClientRect()`) right after writing a style forces the browser to run Layout immediately mid-JS instead of batching it at frame end:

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

**Good to know:** Stick to `transform`/`opacity` animations, use `content-visibility: auto` for long offscreen lists (Q38), batch DOM reads/writes (aligning writes with `requestAnimationFrame`), and use `will-change` sparingly (Q28).

---

### 🔴 Q38. What is CSS containment (`contain` and `content-visibility: auto`)?

> **Status:** ⬜ Not Reviewed

**Answer:**
CSS containment tells the browser that an element's subtree is independent from the rest of the page, so it can skip recalculating outside layout/paint — and `content-visibility: auto` takes that further by skipping rendering of offscreen sections completely until you scroll near them.

**`contain` values:**
- `layout` — Internal layout changes can't affect outside elements (and vice versa).
- `paint` — Descendants can't paint outside the box (clips them and creates a stacking context).
- `size` / `inline-size` — Computes the box size without laying out children (`inline-size` powers container queries, Q32).
- `style` — CSS counters and quotes stay scoped inside the subtree.
- `content` — Shorthand for **`layout style paint`** (safe when height depends on content).
- `strict` — Shorthand for **`size layout style paint`** (needs explicit dimensions).

**`content-visibility: auto` (biggest real-world win):**
Works like `loading="lazy"` for any DOM subtree — skips Layout and Paint while offscreen:

```css
.article-section {
  content-visibility: auto;
  contain-intrinsic-size: auto 500px; /* preserves estimated height to prevent scrollbar jumps; `auto` remembers real height once rendered */
}
```

**Good to know:** Offscreen sections still stay in the DOM and accessibility tree (so `Ctrl+F` finds them), with a tiny render cost when scrolled into view — great for long feeds, docs, and comment threads, overkill for small pages.

---

### 🔴 Q39. How do cascade layers (`@layer`) interact with unlayered CSS and `!important`?

> **Status:** ⬜ Not Reviewed

**Answer:**
`@layer` lets you group CSS into named priority buckets (like `reset`, `base`, `components`, `utilities`). **Layer order beats specificity** — so a simple class in a later layer overrides a high-specificity ID selector in an earlier layer.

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

**Author cascade order (highest → lowest):**

```text
HIGHEST  !important:  reset > base > components > utilities > unlayered
                      ▲ (earlier layers win)
---------------------┼-------------------------------------------------
                      ▼ (unlayered & later layers win)
LOWEST   Normal:      unlayered > utilities > components > base > reset
```

| Priority | Rule type |
|---|---|
| **1 (Highest)** | `!important` in the **earliest** `@layer` (`reset`) |
| **2** | `!important` in **later** `@layer`s (`components` → `utilities`) |
| **3** | `!important` in **unlayered** CSS |
| **4** | **Normal** rules in **unlayered** CSS *(beats ALL layered normal rules!)* |
| **5** | **Normal** rules in the **latest** `@layer` (`utilities`) |
| **6 (Lowest)** | **Normal** rules in **earlier** `@layer`s (`components` → `reset`) |

**2 rules interviewers always ask about:**
- **Normal unlayered CSS beats ALL `@layer` rules:** Wrapping a reset or vendor library in `@layer` guarantees your normal unlayered app CSS overrides it cleanly — and makes migrating legacy apps to `@layer` safe.
- **`!important` reverses layer order:** An `!important` in an *earlier* layer (like `reset` or `base`) beats `!important` in a *later* layer and beats unlayered `!important`, letting base or accessibility rules win no matter what.

---

### 🔴 Q40. How do you animate `display: none` and `height: auto` in modern CSS?

> **Status:** ⬜ Not Reviewed

**Answer:**
Modern CSS solves both classic pain points natively: `@starting-style` + `transition-behavior: allow-discrete` animate elements in and out of `display: none`, and `interpolate-size: allow-keywords` lets you transition smoothly to `height: auto`.

**1. Entry & exit with `display: none` (`@starting-style` + `allow-discrete`):**
- `transition-behavior: allow-discrete` flips discrete properties (`display`, `overlay`) at the **end** of an exit transition and **start** of an entry transition instead of snapping immediately.
- `@starting-style` defines the "before-first-frame" styles when an element appears from `display: none` → `display: block`, giving the browser a starting state to animate from:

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
Replaces `max-height` hacks and JS `scrollHeight` measurements — works on intrinsic keywords (`auto`, `min-content`, `max-content`), including `<details>::details-content`:

```css
:root {
  interpolate-size: allow-keywords; /* opt-in; progressive enhancement (check MDN Baseline status) */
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

**Good to know:** Need a cross-browser fallback for `height: auto` right now? Transition `grid-template-rows: 0fr` → `1fr` on a Grid wrapper with `overflow: hidden` on the inner child.

---

### 🔴 Q41. How do CSS scroll-driven animations work?

> **Status:** ⬜ Not Reviewed

**Answer:**
Scroll-driven animations tie a `@keyframes` animation's progress directly to **scroll position** instead of time — running on the **compositor thread** with zero JavaScript, no `scroll` listeners, and no `IntersectionObserver`.

1. **Scroll Progress Timeline (`scroll()`):** Scrubs from `0%` to `100%` as a container scrolls (e.g. a reading progress bar):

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

2. **View Progress Timeline (`view()`):** Scrubs as an element enters and leaves the scrollport (e.g. scroll-reveal cards or parallax), fine-tuned with `animation-range`:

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

**Good to know:**
- Wrap in `@media (prefers-reduced-motion: no-preference)` and `@supports (animation-timeline: view())` for progressive enhancement (check MDN Baseline status for your target browsers).
- Stick to compositor properties (`transform`/`scale`/`translate`/`opacity`) so animations stay off the main thread.

---

### 🔴 Q42. What is CSS Anchor Positioning, and what does it replace?

> **Status:** ⬜ Not Reviewed

**Answer:**
CSS Anchor Positioning lets you pin a floating element (tooltip, dropdown, popover) to any other element (**the anchor**) in the DOM with automatic viewport-edge flipping — replacing JS positioning libraries like Floating UI / Popper.js for many patterns.

```css
.trigger-btn {
  anchor-name: --menu-anchor;
}

@position-try --flip-to-top-left {
  position-area: block-start span-inline-start;
  margin-block-end: 8px;
}

.dropdown {
  position: fixed;
  position-anchor: --menu-anchor;
  /* Place below the anchor, centered horizontally */
  position-area: block-end center;
  margin-block-start: 8px;

  /* Try built-in flips first, then fall back to a custom @position-try rule */
  position-try-fallbacks: flip-block, flip-inline, --flip-to-top-left;
}
```

You can also align exact edges with `anchor()` and match the anchor's dimensions with `anchor-size()`:

```css
.dropdown-exact {
  position: fixed;
  position-anchor: --menu-anchor;
  top: anchor(bottom);
  left: anchor(left);
  min-width: anchor-size(width);
}
```

**Good to know:** Pair it with HTML's native **`popover` attribute** (which handles the top layer, light-dismiss, and Escape key) to get collision-aware tooltips and menus in 100% HTML + CSS. *(Check MDN Baseline status and gate with `@supports (anchor-name: --a)`.)*

---

### 🔴 Q43. How does the View Transitions API work?

> **Status:** ⬜ Not Reviewed

**Answer:**
The View Transitions API takes visual snapshots of the **old** and **new** DOM states and smoothly cross-fades or **morphs shared elements** between them using native browser pseudo-elements — working for both SPAs and multi-page sites.

1. **Same-document (SPA) transitions:** Wrap your DOM/router update in `document.startViewTransition()`:

```js
// Wrap any DOM or router update in startViewTransition()
if (document.startViewTransition) {
  document.startViewTransition(() => updateDOM());
} else {
  updateDOM();
}
```

2. **Cross-document (MPA) transitions (zero JS):** Add `@view-transition` to both same-origin pages:

```css
@view-transition {
  navigation: auto;
}
```

3. **Shared-element morphing (`view-transition-name`):** Give an element in the old view and its match in the new view the **same unique `view-transition-name`** so the browser automatically animates its position, size, and aspect ratio:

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

**Watch out for:**
- Every active `view-transition-name` on screen at the same time must be **unique** — duplicate names abort the transition.
- Respect `prefers-reduced-motion: reduce` (shorten or disable animations), and treat view transitions as progressive enhancement (guard `document.startViewTransition` and check MDN Baseline status for `@view-transition`).

---

### 🔴 Q44. What is `@scope`, and what is a donut scope?

> **Status:** ⬜ Not Reviewed

**Answer:**
`@scope` is native CSS scoping that limits rules to a specific DOM subtree — and with an optional `to (...)` boundary (**"donut scope"**), it stops before nested components so outer styles don't bleed inside them.

```text
+--- .card  (@scope root: styled) ---------------+
|   <a> styled by @scope                         |
|   +--- .widget  (to limit: EXCLUDED) ------+   |
|   |   <a> NOT styled by outer @scope       |   |
|   +----------------------------------------+   |
+------------------------------------------------+
```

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

**2 standout features:**
- **Donut scope (`to (<limit>)`):** Solves nested-component style leaks (like a `.dark-card` containing a `.light-card`) without BEM prefixes or Shadow DOM overhead.
- **Scope proximity in the cascade (see Q8):** When two `@scope` rules tie on specificity, the one whose **scoping root is closer** to the element in the DOM wins — regardless of stylesheet order.

**Good to know:** You can also drop `<style>@scope { p { color: red; } }</style>` directly inside an element (prelude-less `@scope`) to auto-scope styles to that parent without even adding a class name. *(Check MDN Baseline status and use progressive enhancement or `@supports` where needed.)*

---

### 🔴 Q45. How do you architect a design token system without theme flash?

> **Status:** ⬜ Not Reviewed

**Answer:**
Structure tokens in three layers (primitive → semantic → component), expose them as **runtime CSS custom properties**, and run a tiny inline `<script>` in `<head>` so the right theme is set *before* first paint.

**1. Three-tier token architecture:**
- **Primitive tokens** (raw palette/scale): `--blue-500: oklch(60% 0.18 255)`
- **Semantic tokens** (intent): `--color-action-primary: var(--blue-500)`, `--surface-page: light-dark(...)`
- **Component tokens** (optional overrides): `--btn-bg: var(--color-action-primary)`
- Components only read **semantic/component tokens**, so switching themes just remaps semantic tokens on `:root` or `[data-theme="dark"]`.

**2. Single source of truth + Style Dictionary:**
Author tokens in W3C JSON and compile with **Style Dictionary** to CSS custom properties (for runtime theme switching), TypeScript types, and native mobile outputs.

**3. Stopping SSR / hydration theme flash (FOUC):**
Set `data-theme` in a tiny synchronous `<head>` script *before* first paint instead of waiting for framework hydration:

```html
<script>
  (() => {
    let t; try { t = localStorage.getItem('theme'); } catch {}
    document.documentElement.dataset.theme =
      t || (matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light');
  })();
</script>
```

---

### 🔴 Q46. What is critical CSS, and how do you inline it for performance?

> **Status:** ⬜ Not Reviewed

**Answer:**
**Critical CSS** is the tiny slice of CSS needed to paint **above-the-fold** content — you inline it in a `<style>` tag in `<head>` so the browser renders the initial screen immediately instead of waiting on external stylesheets.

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

**Good to know:**
- **CSP caveat:** Strict Content Security Policies (no `'unsafe-inline'`) block inline `onload="..."` handlers on `<link rel="preload">`. Under a strict CSP, load non-critical stylesheets with a nonced/hashed script or just use normal `<link rel="stylesheet">` with HTTP/2+ prioritization.
- **Tooling:** `beasties` (the maintained fork of `critters`, used by Angular's `inlineCritical` build optimizer) or `critical` automate extraction at build/SSR time.
- **Trade-offs:** Adds build complexity and repeats a small chunk of uncached CSS in every HTML response. High value for SSR landing pages, marketing sites, and e-commerce chasing LCP; often overkill for cached SPAs with small stylesheets.

---

### 🔴 Q47. How do CSS Modules, CSS-in-JS, and Shadow DOM scoping compare?

> **Status:** ⬜ Not Reviewed

**Answer:**
All three stop global CSS collisions in component apps, but they do it at completely different layers — build-time class hashing, JS authoring, or native browser DOM isolation.

| Approach | How scoping works | Runtime cost | Theming / Escape hatches |
|---|---|---|---|
| **CSS Modules** (`*.module.css`) | **Build-time** bundler (Vite/webpack) hashes class names (`button_a3f8x`) and exports a JS map | **Zero** (plain CSS file) | `:global()`, CSS custom properties |
| **CSS-in-JS** (styled-components, Emotion vs zero-runtime Panda CSS / vanilla-extract) | Written in JS/TS; runtime libs inject `<style>` at runtime, while zero-runtime libs extract static CSS at build time | High for runtime libs (style recalc + hydration overhead); **Zero** for build-time libs | JS props/theme context or CSS custom properties |
| **Shadow DOM** (Web Components, Angular `ViewEncapsulation.ShadowDom`) | **Native browser** isolated DOM + style subtree — styles don't leak in or out | Native engine scoping | Inherited properties (`color`, `font`), CSS custom properties, and `::part()` |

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

**Good to know:** Modern teams strongly favor **zero-runtime** options (CSS Modules, Tailwind, vanilla-extract, native `@layer` + `@scope`) over runtime CSS-in-JS, especially with React Server Components and strict INP/hydration budgets.
