# 🚀 HTML Interview Preparation Guide

> 🟢 Easy | 🟡 Medium | 🔴 Advanced

---

## Table of Contents

- [🟢 Q1 - What is `<!DOCTYPE html>` and why is it needed?](#-q1-what-is-doctype-html-and-why-is-it-needed)
- [🟢 Q2 - What is the difference between an HTML element, a tag, and void elements?](#-q2-what-is-the-difference-between-an-html-element-a-tag-and-void-elements)
- [🟢 Q3 - What is the difference between `id` and `class`?](#-q3-what-is-the-difference-between-id-and-class)
- [🟢 Q4 - What are block-level and inline elements, and how do `<div>` and `<span>` differ?](#-q4-what-are-block-level-and-inline-elements-and-how-do-div-and-span-differ)
- [🟢 Q5 - What are HTML5 sectioning and landmark elements?](#-q5-what-are-html5-sectioning-and-landmark-elements)
- [🟢 Q6 - What is the purpose of the `meta viewport` tag?](#-q6-what-is-the-purpose-of-the-meta-viewport-tag)
- [🟢 Q7 - What are the essential `<head>` and SEO meta tags?](#-q7-what-are-the-essential-head-and-seo-meta-tags)
- [🟢 Q8 - What is the difference between GET and POST?](#-q8-what-is-the-difference-between-get-and-post)
- [🟢 Q9 - What is the purpose of the `<label>` element?](#-q9-what-is-the-purpose-of-the-label-element)
- [🟢 Q10 - What are `disabled`, `readonly`, `required`, and `name` used for in forms?](#-q10-what-are-disabled-readonly-required-and-name-used-for-in-forms)
- [🟢 Q11 - Why is the `alt` attribute important?](#-q11-why-is-the-alt-attribute-important)
- [🟢 Q12 - What is web accessibility (a11y)?](#-q12-what-is-web-accessibility-a11y)
- [🟢 Q13 - What do `target="_blank"` and `rel="noopener noreferrer"` do on links?](#-q13-what-do-target_blank-and-relnoopener-noreferrer-do-on-links)
- [🟢 Q14 - What are `data-*` attributes and how does `dataset` work?](#-q14-what-are-data--attributes-and-how-does-dataset-work)
- [🟢 Q15 - How do you build an accessible HTML table?](#-q15-how-do-you-build-an-accessible-html-table)
- [🟢 Q16 - How do `<strong>`/`<b>`, `<em>`/`<i>`, and heading levels work?](#-q16-how-do-strongb-emi-and-heading-levels-work)
- [🟢 Q17 - What are `<figure>`, `<time>`, `<address>`, `<mark>`, and `<dl>` used for?](#-q17-what-are-figure-time-address-mark-and-dl-used-for)

- [🟡 Q18 - What are semantic HTML elements and why are they important?](#-q18-what-are-semantic-html-elements-and-why-are-they-important)
- [🟡 Q19 - What is the difference between `async` and `defer` on script tags?](#-q19-what-is-the-difference-between-async-and-defer-on-script-tags)
- [🟡 Q20 - What is the difference between `localStorage`, `sessionStorage`, and cookies?](#-q20-what-is-the-difference-between-localstorage-sessionstorage-and-cookies)
- [🟡 Q21 - How do you optimize image loading in HTML?](#-q21-how-do-you-optimize-image-loading-in-html)
- [🟡 Q22 - What is progressive enhancement vs graceful degradation?](#-q22-what-is-progressive-enhancement-vs-graceful-degradation)
- [🟡 Q23 - Why should you use `<button>` instead of a clickable `<div>`?](#-q23-why-should-you-use-button-instead-of-a-clickable-div)
- [🟡 Q24 - How does HTML form validation work?](#-q24-how-does-html-form-validation-work)
- [🟡 Q25 - What are the key HTML form attributes for UX and file uploads?](#-q25-what-are-the-key-html-form-attributes-for-ux-and-file-uploads)
- [🟡 Q26 - What is the difference between Canvas and SVG?](#-q26-what-is-the-difference-between-canvas-and-svg)
- [🟡 Q27 - What are `<audio>` and `<video>` used for?](#-q27-what-are-audio-and-video-used-for)
- [🟡 Q28 - What are `<picture>` and `srcset` used for?](#-q28-what-are-picture-and-srcset-used-for)
- [🟡 Q29 - How do you make an HTML form accessible?](#-q29-how-do-you-make-an-html-form-accessible)
- [🟡 Q30 - How do you make a website keyboard accessible?](#-q30-how-do-you-make-a-website-keyboard-accessible)
- [🟡 Q31 - What is the difference between `innerHTML`, `textContent`, and `innerText`?](#-q31-what-is-the-difference-between-innerhtml-textcontent-and-innertext)
- [🟡 Q32 - What are `<dialog>`, `popover`, `<details>`, and `inert` used for?](#-q32-what-are-dialog-popover-details-and-inert-used-for)
- [🟡 Q33 - What are HTML resource hints and `fetchpriority`?](#-q33-what-are-html-resource-hints-and-fetchpriority)
- [🟡 Q34 - What are the key HTML security features?](#-q34-what-are-the-key-html-security-features)
- [🟡 Q35 - What is the difference between HTML attributes and DOM properties?](#-q35-what-is-the-difference-between-html-attributes-and-dom-properties)
- [🟡 Q36 - How do you handle internationalization and RTL in HTML?](#-q36-how-do-you-handle-internationalization-and-rtl-in-html)

- [🔴 Q37 - How does the browser parse and render HTML (Critical Rendering Path)?](#-q37-how-does-the-browser-parse-and-render-html-critical-rendering-path)
- [🔴 Q38 - What are Web Components?](#-q38-what-are-web-components)
- [🔴 Q39 - How can you optimize HTML page performance?](#-q39-how-can-you-optimize-html-page-performance)
- [🔴 Q40 - What is ARIA and when should you use it?](#-q40-what-is-aria-and-when-should-you-use-it)
- [🔴 Q41 - What is the difference between semantic HTML and ARIA?](#-q41-what-is-the-difference-between-semantic-html-and-aria)
- [🔴 Q42 - What is the Accessibility Tree and how are accessible names computed?](#-q42-what-is-the-accessibility-tree-and-how-are-accessible-names-computed)
- [🔴 Q43 - How do SSR, CSR, streaming HTML, and hydration differ?](#-q43-how-do-ssr-csr-streaming-html-and-hydration-differ)

---

### 🟢 Q1. What is `<!DOCTYPE html>` and why is it needed?

**Answer:**
It tells the browser: "Render this page using modern HTML and CSS rules" (called **standards mode**).

HTML is a versionless Living Standard (WHATWG), so `<!DOCTYPE html>` doesn't pick a version number — it just prevents the browser from falling back to old, buggy rendering modes.

**Browser rendering modes:**
- **Standards mode** (`<!DOCTYPE html>`) — Follows modern, consistent W3C/WHATWG spec behavior.
- **Quirks mode** (doctype missing or certain old doctypes) — Mimics buggy 1990s browsers (like the IE5 box model, unitless CSS lengths, and case-insensitive class matching) so ancient sites still work.
- **Limited-quirks mode** (a few old HTML4/XHTML transitional doctypes) — Mostly standards mode, with a few legacy inline-box sizing quirks inside table cells.

**Good to know:**
- It's a declaration, not an HTML element — it has no closing tag, is case-insensitive, and appears in the DOM as a `DocumentType` node right before `<html>`.
- Always put it on line 1 before any whitespace or comments. Modern WHATWG parsers ignore leading ASCII whitespace and comments, though historically anything before the doctype triggered quirks mode in IE6–IE8.

---

### 🟢 Q2. What is the difference between an HTML element, a tag, and void elements?

**Answer:**
A **tag** is the angle-bracket syntax, an **element** is the whole thing (tags + attributes + content), and a **void element** is an element that can't hold content so it has no closing tag.

- **Tag** — Just the markup syntax itself, like `<p>` (opening tag) or `</p>` (closing tag).
- **Element** — The complete unit: opening tag, attributes, content, and closing tag. `<p>Hello</p>` is an element; `<p>` is just its opening tag.
- **Void elements** — Elements that cannot have children and never have a closing tag: `<img>`, `<br>`, `<hr>`, `<input>`, `<meta>`, `<link>`, `<source>`, `<track>`, `<wbr>`, `<area>`, `<base>`, `<col>`, `<embed>`.

**Watch out for self-closing slashes:**
- In HTML5, a trailing slash (`<br />`, `<input />`) is optional and ignored by the parser — `<br>` and `<input>` are standard.
- In XML/XHTML (and JSX), the trailing slash is required.
- Writing `<div />` in HTML does **not** self-close a non-void element — the browser treats it as an unclosed `<div>`.

---

### 🟢 Q3. What is the difference between `id` and `class`?

**Answer:**
An `id` uniquely names a single element on the page, while a `class` is a reusable label you can share across as many elements as you want.

| | `id` | `class` |
|---|---|---|
| Uniqueness | Must be unique per page (one element only) | Reusable across many elements |
| Count per element | One `id` per element | Multiple classes allowed (`class="card active"`) |
| CSS selector | `#myId` | `.myClass` |
| Specificity | Higher `(1,0,0)` — harder to override in CSS | Lower `(0,1,0)` |
| Typical use | JS hooks, anchor links (`#section`), `<label for>` / ARIA `aria-describedby` targets | Reusable styling patterns, JS hooks for groups |

**Rule of thumb:** Use `class` for styling and anything reusable (buttons, cards, layouts). Save `id` for truly unique targets like anchor links, `<label for>`, ARIA references, or a one-off JS hook — avoiding `id` in CSS keeps you out of specificity battles.

---

### 🟢 Q4. What are block-level and inline elements, and how do `<div>` and `<span>` differ?

**Answer:**
Block elements start on a new line and take up the full width, while inline elements sit right inside a line of text and only take up the space their content needs.

HTML5 technically replaced "block-level" and "inline" with **content categories** — mainly **flow content** (structural/block) and **phrasing content** (text-level/inline) — but developers still use "block" and "inline" to describe default layout.

**Block-level (flow) elements:**
- Start on a new line and stretch to fill the available width by default.
- Can hold other flow or phrasing elements (with exceptions like `<p>`, which can only hold phrasing content).
- Respect `width`, `height`, `margin`, and `padding` on all four sides.
- Examples: `<div>`, `<p>`, `<h1>`–`<h6>`, `<ul>`, `<li>`, `<section>`, `<form>`.

**Inline (phrasing) elements:**
- Flow within a line of text and only take up as much width as their content.
- Usually can't wrap block elements — one big HTML5 exception is `<a>`, which has a *transparent* content model and **can** wrap block elements like cards.
- **Non-replaced inline elements** (`<span>`, `<a>`, `<strong>`, `<em>`) ignore `width`/`height` and vertical `margin`; vertical `padding` shows up visually without pushing nearby lines away.
- **Replaced inline elements** (`<img>`, `<input>`, `<video>`, `<iframe>`) sit inline by default *and* **do** respect `width`, `height`, `margin`, and `padding`.

**`<div>` vs `<span>`:**
Both are plain, non-semantic wrappers used purely for styling or scripting:
- **`<div>`** is the generic **block-level (flow)** wrapper for grouping larger layout chunks.
- **`<span>`** is the generic **inline (phrasing)** wrapper for small pieces of text inside a line.

```html
<div>This is a block container.</div>
<p>Some text with a <span>highlighted word</span> inside it.</p>
```

**Good to know:** Block vs inline layout is just the browser's default stylesheet — CSS `display` (`block`, `inline`, `inline-block`, `flex`, `grid`) can override how an element renders, though it doesn't change HTML nesting rules. Always reach for a semantic tag before `<div>` or `<span>` when one fits (see Q5, Q18).

---

### 🟢 Q5. What are HTML5 sectioning and landmark elements?

**Answer:**
They are structural HTML tags that divide a page into clear regions so browsers and screen readers know where the header, navigation, main content, and footer live.

Most of them act as **landmarks**, letting screen reader users jump straight to a section without tabbing through the whole page.

| Element | Meaning / Role | Key Rules |
|---|---|---|
| `<header>` | Intro content (logo, title, tagline, search) | Exposed as `banner` landmark **only** when top-level (not nested inside `<article>`, `<section>`, `<aside>`, `<main>`, or `<nav>`). Can repeat per section/article. |
| `<nav>` | Major navigation blocks (primary menu, breadcrumbs, pagination) | Don't wrap every link group — reserve for major navigation. Use `aria-label` when multiple `<nav>`s exist on a page. |
| `<main>` | Primary, unique content of the page | Only **one visible** `<main>` per page (others must have the `hidden` attribute). Do not nest inside `<article>`, `<aside>`, `<header>`, `<footer>`, or `<nav>`. |
| `<search>` | Search or filtering controls (`search` landmark) | Standardized in 2023 (Baseline). Replaces wrapping a search `<form>` in `<div role="search">`. |
| `<article>` | Self-contained, independently distributable content | Blog post, news story, comment, product card. Quick test: *"Could this be syndicated via RSS or reused standalone?"* |
| `<section>` | Thematic grouping of content, typically with a heading | Chapters, tabbed panels, "Reviews" section. Only exposed as a `region` landmark if given an accessible name (`aria-label` / `aria-labelledby`). |
| `<aside>` | Content tangentially related to surrounding content | Sidebar, pull quote, related links, ads (`complementary` landmark). |
| `<footer>` | Closing info (copyright, author, contact, legal links) | Exposed as `contentinfo` landmark **only** when top-level. Can repeat per `<article>`/`<section>`. |
| `<div>` | Generic, non-semantic block container | Use strictly for layout/styling wrappers when no semantic element fits. |

```html
<header>
  <nav aria-label="Primary">...</nav>
  <search>
    <form action="/search" method="GET">
      <label for="site-search">Search</label>
      <input id="site-search" type="search" name="q">
      <button type="submit">Go</button>
    </form>
  </search>
</header>

<main>
  <article>
    <header>
      <h1>Blog Post Title</h1>
    </header>
    <p>Article body...</p>
    <section aria-labelledby="comments-heading">
      <h2 id="comments-heading">Comments</h2>
      ...
    </section>
  </article>
  <aside>Related posts...</aside>
</main>

<footer>© 2026 Example Inc.</footer>
```

**Rule of thumb:** If removing a wrapper would make the page outline harder for a screen reader to follow, use a semantic tag. If it only exists for CSS layout (like a flex wrapper), use `<div>`.

---

### 🟢 Q6. What is the purpose of the `meta viewport` tag?

**Answer:**
It tells mobile browsers to match the page width to the device's actual screen instead of shrinking a wide desktop layout down to fit.

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```

**Why you need it:**
- Without it, mobile browsers pretend the screen is ~980px wide and zoom out, making text tiny and unreadable.
- `width=device-width` matches the layout viewport to the device's screen width.
- `initial-scale=1` starts the page at a 1:1 zoom level.
- CSS media queries rely on this tag to trigger mobile breakpoints accurately.

**Watch out for:** Never block pinch-to-zoom with `user-scalable=no` or `maximum-scale=1`. Low-vision users need zoom to read content, and disabling it violates **WCAG 1.4.4 (Resize Text)** and fails Lighthouse accessibility checks.

---

### 🟢 Q7. What are the essential `<head>` and SEO meta tags?

**Answer:**
The `<head>` holds page metadata that tells browsers how to decode and display the page, and tells search engines and social apps how to index and preview it.

```html
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Page Title | Brand</title>
  <meta name="description" content="Concise 150–160 char summary for search snippets.">

  <!-- Prevent duplicate-content penalties across URL variants -->
  <link rel="canonical" href="https://example.com/article">

  <!-- Crawler instructions (default is index, follow) -->
  <meta name="robots" content="index, follow">

  <!-- Social previews (Open Graph & Twitter/X Cards) -->
  <meta property="og:title" content="Page Title">
  <meta property="og:description" content="Summary for link previews.">
  <meta property="og:image" content="https://example.com/og-cover.jpg">
  <meta property="og:type" content="article">
  <meta name="twitter:card" content="summary_large_image">

  <!-- Structured data for rich search results -->
  <script type="application/ld+json">
    { "@context": "https://schema.org", "@type": "Article", "headline": "Page Title" }
  </script>
</head>
```

**Key details:**
- **Put `<meta charset="UTF-8">` first** (within the first 1024 bytes) so the browser knows the encoding immediately and doesn't have to re-parse the page.
- **Keep `<title>` unique per page** — it's both a major SEO signal and the very first thing screen readers announce when a page loads.

---

### 🟢 Q8. What is the difference between GET and POST?

**Answer:**
**GET** sends form data right in the URL to fetch information, while **POST** sends it in the request body to create or update data on the server.

Both are HTTP methods used on `<form action="/endpoint" method="GET|POST">`. `action` sets the target URL, `method` defaults to `GET`, and forms inside `<dialog>` also support `method="dialog"` (see Q32).

| | GET | POST |
|---|---|---|
| Data location | Appended to URL as query string (`?name=value`) | Sent in the request body |
| Visibility | Visible in URL, browser history, server logs, `Referer` headers | Not visible in the URL |
| Data limit | Constrained by URL length (~2000–8000 chars depending on browser/server) | No practical URL limit (server-configured body limit) |
| Safe / Idempotent | Yes — should not change server state | No — typically creates/mutates state |
| Cacheable & Bookmarkable | Yes | No (by default) |
| File uploads | Not supported | Supported (with `enctype="multipart/form-data"`) |
| Use case | Search forms, filters, pagination | Login, registration, checkout, file uploads, mutations |

**Watch out for:** POST is **not** encrypted or automatically secure — on plain HTTP, anyone sniffing network traffic can read a POST body just as easily as a URL. **HTTPS (TLS)** is what protects data in transit; POST just keeps sensitive fields out of URLs, browser history, and proxy logs.

---

### 🟢 Q9. What is the purpose of the `<label>` element?

**Answer:**
`<label>` links a text description directly to a form control (`<input>`, `<textarea>`, `<select>`, etc.) so browsers, screen readers, and users know which label belongs to which field.

**Two ways to connect them:**
```html
<!-- Method 1: explicit for/id matching (preferred for widest assistive-tech support) -->
<label for="email">Email</label>
<input type="email" id="email" name="email">

<!-- Method 2: implicit wrapping -->
<label>
  Email
  <input type="email" name="email">
</label>
```

**Why it matters:**
- **Bigger click/tap area** — Clicking the label focuses the text box or toggles a checkbox/radio button.
- **Screen readers** — Read the label aloud when the field gets focus; without it, users just hear "edit text".
- **Voice control** — Users can say "Click Email" to jump straight to that field.

**Watch out for:** A `placeholder` is **not** a replacement for `<label>` — it vanishes as soon as you type, has low contrast by default, and isn't a reliable accessible name.

---

### 🟢 Q10. What are `disabled`, `readonly`, `required`, and `name` used for in forms?

**Answer:**
They control whether a user can edit a field, whether it must be filled out, and whether its value actually gets sent when the form submits.

| Attribute | Effect | Submitted with form? | User can focus/select? | Validated? |
|---|---|---|---|---|
| `disabled` | Field is completely inactive (greyed out, unclickable) | **No** | **No** | No |
| `readonly` | Value is visible/copyable but cannot be edited | **Yes** (if it has a `name`) | **Yes** | Skipped by constraint validation |
| `required` | Field must have a value before form submission | **Yes** (if it has a `name`) | **Yes** | Yes |
| `name` | Key used to identify the control's value in form submission / `FormData` | **Required** for submission | — | — |

```html
<label for="status">Status</label>
<input id="status" type="text" name="status" value="Locked" disabled> <!-- not submitted, not focusable -->

<label for="ref">Reference</label>
<input id="ref" type="text" name="ref" value="Fixed" readonly>        <!-- submitted as ref=Fixed, focusable/copyable, not editable -->

<label for="username">Username</label>
<input id="username" type="text" name="username" required>            <!-- must have a value to submit -->
```

**Key details:**
- **Why `name` matters:** Without `name`, a field's value is completely left out of form submission and `new FormData(form)` (for example, `name="username"` with `"alex"` sends `username=alex`).
- **`name` can repeat, `id` cannot:** Unlike `id` (which must be unique for CSS, JS, `<label for>`, and ARIA), radio buttons share the same `name` so only one option in the group can be picked:

```html
<label><input type="radio" name="plan" value="basic"> Basic</label>
<label><input type="radio" name="plan" value="pro"> Pro</label>
```

- **Watch out for `readonly`:** It only works on text-like inputs and `<textarea>` — **not** on `<select>`, checkboxes, or radio buttons. Use `readonly` for fixed values that still need to be submitted (like an order reference), and `disabled` for controls that don't apply right now.

---

### 🟢 Q11. Why is the `alt` attribute important?

**Answer:**
`alt` gives an `<img>` a text fallback that explains the image whenever someone can't see it.

```html
<img src="chart.png" alt="Bar chart showing revenue growth from $2M to $8M between 2022 and 2026">
```

**Why it matters:**
- **Screen readers** — Read the `alt` text aloud; without it, they may read out an ugly filename or URL.
- **Broken images / slow networks** — Shows up as fallback text if the image fails to load.
- **SEO** — Helps search engines understand the image for image search and page context.

**How to write good `alt` text:**
- Keep it clear and concise — skip phrases like "image of" or "picture of" since screen readers already announce it's an image.
- For **decorative** images, use `alt=""` (empty string, **never** omit the attribute) so screen readers skip them.
- For **clickable** images (inside a link or button), describe the action or destination (`alt="Go to homepage"`, not `alt="Company logo"`).

**Watch out for:** Leaving `alt` off altogether is an HTML validation error and hurts accessibility — always include it.

---

### 🟢 Q12. What is web accessibility (a11y)?

**Answer:**
Web accessibility (shortened to **a11y** — "a" + 11 letters + "y") means building websites that everyone can use, including people with visual, hearing, motor, or cognitive disabilities — as well as temporary or situational limits like a broken arm, bright sunlight, or a noisy room.

It's guided by the four **POUR** principles in **WCAG** (Web Content Accessibility Guidelines), which back legal standards like the ADA (US) and EN 301 549 / EAA (EU):
- **Perceivable** — Alt text for images, captions for videos, strong color contrast.
- **Operable** — Everything works with a keyboard, no keyboard traps, no seizure-inducing flashing.
- **Understandable** — Clear language, predictable layouts, helpful error messages.
- **Robust** — Clean, valid semantic HTML that works reliably with assistive tech.

**Good to know:** In HTML, most accessibility comes from the basics: semantic elements (Q5, Q18), `alt` text (Q11), proper form labels (Q9, Q29), keyboard support (Q30), and ARIA only when native HTML isn't enough (Q40, Q41).

---

### 🟢 Q13. What do `target="_blank"` and `rel="noopener noreferrer"` do on links?

**Answer:**
`target="_blank"` opens a link in a new tab, and `rel="noopener noreferrer"` protects your original tab from being hijacked and hides where the user came from.

- **`target="_blank"`** — Opens the link in a new tab or window. Historically, the new page got a `window.opener` reference back to your page and could redirect your original tab to a phishing site (*reverse tabnabbing*).
- **`rel="noopener"`** — Cuts off `window.opener` (sets it to `null`) and lets the new tab run in its own process. Modern browsers now apply `noopener` automatically for `target="_blank"`, but writing it explicitly keeps older browsers safe and your intent clear.
- **`rel="noreferrer"`** — Includes `noopener` **and** strips the `Referer` HTTP header so the destination site can't see which URL sent the user there.

```html
<a href="https://external.example.com" target="_blank" rel="noopener noreferrer">
  External Docs
</a>
```

**Other useful `<a>` attributes:**
- **`download="report.pdf"`** — Prompts the browser to download the file instead of opening it (only works for same-origin URLs or `blob:`/`data:` URLs).
- **`rel="nofollow"` / `rel="ugc"` / `rel="sponsored"`** — Tells search engines not to pass ranking credit (useful for user comments or paid links).
- **Accessibility tip:** Warn users when a link opens a new tab (visually or with screen-reader text) so the sudden switch isn't confusing.

---

### 🟢 Q14. What are `data-*` attributes and how does `dataset` work?

**Answer:**
`data-*` attributes let you attach your own custom metadata directly to HTML elements without making up invalid attributes or misusing `class` and `id`.

```html
<button data-product-id="42" data-in-stock="true">Add to Cart</button>
```

JavaScript reads and updates them through `element.dataset`, which automatically converts `kebab-case` attribute names to `camelCase` properties:

```js
const btn = document.querySelector('button');
btn.dataset.productId;        // "42" (always a string)
btn.dataset.inStock === 'true'; // true
btn.dataset.discount = '10';  // sets data-discount="10" in the DOM
delete btn.dataset.discount;  // removes the attribute
```

You can also style them in CSS with attribute selectors (`[data-in-stock="true"] { ... }`).

**Watch out for:**
- Everything is stored as a **string** — parse numbers, booleans, or JSON yourself.
- Never put secrets or auth tokens in `data-*` — anyone can read them in the DOM.
- Don't stuff huge JSON blobs into attributes; keep complex state in JS and use `data-*` for small IDs or styling hooks.

---

### 🟢 Q15. How do you build an accessible HTML table?

**Answer:**
Use tables strictly for tabular data — never for page layout (use Flexbox or Grid instead) — and pair `<caption>`, `<thead>`/`<tbody>`/`<tfoot>`, and `<th scope>` so screen readers can announce each cell's row and column headers.

```html
<table>
  <caption>Quarterly Revenue (in USD millions)</caption>
  <thead>
    <tr>
      <th scope="col">Quarter</th>
      <th scope="col">2025</th>
      <th scope="col">2026</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">Q1</th>
      <td>$4.2M</td>
      <td>$5.8M</td>
    </tr>
    <tr>
      <th scope="row">Q2</th>
      <td>$4.9M</td>
      <td>$6.4M</td>
    </tr>
  </tbody>
  <tfoot>
    <tr>
      <th scope="row">Total</th>
      <td>$9.1M</td>
      <td>$12.2M</td>
    </tr>
  </tfoot>
</table>
```

**Key details:**
- **`<caption>`** — Gives the table an accessible title (must be the very first child of `<table>`).
- **`<thead>`, `<tbody>`, `<tfoot>`** — Separate header, data, and summary rows cleanly (and enable scrollable bodies or repeated headers when printing).
- **`<th scope="col">` / `<th scope="row">`** — Links header cells to their column or row so a screen reader announces *"2026, Q1, $5.8M"* as the user moves through cells. For complex multi-level headers, put `id` on `<th>` and `headers="..."` on `<td>`.

---

### 🟢 Q16. How do `<strong>`/`<b>`, `<em>`/`<i>`, and heading levels work?

**Answer:**
`<strong>` and `<em>` add real semantic meaning (importance and vocal stress), while `<b>` and `<i>` are mostly visual — and heading tags (`<h1>`–`<h6>`) build the page's structural outline, not its font sizes.

**Semantic vs visual inline tags:**
- **`<strong>`** means strong **importance or urgency** (screen readers may emphasize it; browsers bold it by default). **`<b>`** just draws the eye without extra importance (like keywords in a summary or product names).
- **`<em>`** adds **stress emphasis** that changes how a sentence reads (*"I **did** send the email"*). **`<i>`** marks a different voice or mood (technical terms, foreign phrases, book titles, ship names) rather than emphasis.

**Heading hierarchy (`<h1>`–`<h6>`):**
Jumping from heading to heading is the #1 way screen reader users scan a page.
- Use **one `<h1>`** per page for the main topic (best practice for clarity and accessibility).
- **Don't skip levels** (like going from `<h2>` straight to `<h4>`) just to get smaller text — choose heading levels by outline structure, and style sizes with CSS.
- Never use `<h1>`–`<h6>` purely to make text big or bold.

---

### 🟢 Q17. What are `<figure>`, `<time>`, `<address>`, `<mark>`, and `<dl>` used for?

**Answer:**
They are built-in semantic tags for common content patterns — captioned media, machine-readable dates, contact info, highlighted text, and key-value lists.

- **`<figure>` & `<figcaption>`** — Groups self-contained media (images, diagrams, charts, code blocks) together with its caption.
- **`<time datetime="2026-12-16">December 16, 2026</time>`** — Shows human-friendly text while giving search engines, calendars, and assistive tech a machine-readable date/time.
- **`<address>`** — Contact info for the nearest `<article>` or `<body>` (email, author social link, physical address) — not for random street addresses in a paragraph.
- **`<mark>`** — Highlights text relevant to what the user is doing right now (like matched search terms).
- **`<dl>`, `<dt>`, `<dd>`** — Description list for term-and-definition or key-value pairs (glossaries, metadata, FAQs), distinct from bulleted (`<ul>`) and numbered (`<ol>`) lists.

```html
<figure>
  <img src="architecture.png" alt="Request flow from CDN to origin server">
  <figcaption>Figure 1: Edge caching flow.</figcaption>
</figure>
```

---

### 🟡 Q18. What are semantic HTML elements and why are they important?

**Answer:**
Semantic HTML elements describe *what* the content means — not just how it looks — so browsers, screen readers, search engines, and teammates can all understand the page structure.

Examples include landmarks (`<header>`, `<nav>`, `<main>`, `<search>`, `<article>`, `<section>`, `<aside>`, `<footer>` — see Q5), interactive controls (`<button>`, `<a>`, `<dialog>`), and content tags (`<figure>`, `<time>`, `<label>`), as opposed to generic `<div>`/`<span>` wrappers.

**Why they matter:**
1. **Accessibility** — Browsers map semantic tags straight to roles in the Accessibility Tree (see Q42), so screen reader users can jump to `<main>` or `<nav>` and use controls without extra ARIA.
2. **Built-in behavior** — `<button>`, `<a href>`, and `<details>` already include keyboard focus, Enter/Space activation, and native states out of the box (see Q23).
3. **SEO & machine readability** — Clear headings, `<main>`, `<time>`, and `<article>` help crawlers parse your structure and pull clean snippets (though tags alone won't outrank weak content).
4. **Maintainability** — `<nav>` and `<article>` tell you what's going on immediately, unlike nested `<div class="wrapper-2">` soup.
5. **Separation of concerns** — Keeping meaning in HTML and presentation in CSS makes redesigns and responsive layouts much easier.

---

### 🟡 Q19. What is the difference between `async` and `defer` on script tags?

**Answer:**
Both let the browser download external `<script src="...">` files in the background without stopping HTML parsing — the difference is **when** they run and in **what order**.

Without either attribute, the browser pauses HTML parsing, downloads the script, runs it, and only then continues parsing.

| | `async` | `defer` |
|---|---|---|
| Download | Parallel with HTML parsing | Parallel with HTML parsing |
| Execution | Immediately once downloaded (pauses HTML parsing) | After HTML is fully parsed, before `DOMContentLoaded` |
| Execution order | Not guaranteed — whichever downloads first runs first | Guaranteed document order |
| Use case | Independent third-party scripts (analytics, ads) | App scripts that depend on the DOM or on each other |

**Timeline comparison:**
```text
Default:
  HTML: [==parse==]               [==parse resumes==]
  JS:              [fetch][exec]

async:
  HTML: [====parse====]       [==parse resumes==]
  JS:     [===fetch===][exec]

defer:
  HTML: [========parse to completion========]                 → DOMContentLoaded
  JS:     [===fetch===]                       [exec in order]
```

**Key details:**
- Use `defer` for your app's scripts, especially if they touch the DOM or depend on each other.
- Use `async` only for standalone scripts that don't care about the DOM or execution order.
- Neither attribute does anything on inline classic `<script>` tags (without `src`) — those still run synchronously.
- `<script type="module">` is **deferred by default**, and you can still add `async` if you want it to run as soon as it's ready.

---

### 🟡 Q20. What is the difference between `localStorage`, `sessionStorage`, and cookies?

**Answer:**
All three store key-value data in the browser, but they differ in how long they last, how much they hold, and — most importantly — **cookies are automatically sent to the server on every matching HTTP request**, while Web Storage stays in the browser.

| Feature | `localStorage` | `sessionStorage` | Cookies |
|---|---|---|---|
| Expiry | Persists until explicitly cleared | Cleared when the tab/window closes | Set via `Expires`/`Max-Age`; session cookie if omitted |
| Capacity | ~5–10 MB per origin | ~5 MB per origin | ~4 KB per cookie |
| Sent to server | No — stays in browser | No — stays in browser | **Yes, automatically on every matching request** |
| Access | JS only | JS only | JS + Server (server-only if `HttpOnly`) |
| Scope | Per origin, shared across all tabs | Per tab **and** per origin (duplicating a tab copies its `sessionStorage`) | Per domain/path, configurable via attributes |
| Typical use | UI preferences, theme, non-sensitive cached state | Multi-step wizard drafts, per-tab state | Session/auth cookies, server-readable flags |

**Why "sent to server" is the big distinction:**
- Because the browser attaches cookies automatically, they power classic session auth — but that also opens them up to **CSRF** (cross-site requests can accidentally carry them).
- `localStorage` and `sessionStorage` never leave the browser unless JS explicitly sends them, so they avoid automatic CSRF, **but** any **XSS** bug on the page can read them directly (`localStorage.getItem('token')`).

**API basics:**
```js
// Web Storage — string-only values (use JSON.stringify / JSON.parse for objects)
localStorage.setItem('theme', 'dark');
localStorage.getItem('theme');   // 'dark'
localStorage.removeItem('theme');

sessionStorage.setItem('step', '2');

// Cookies — single semicolon-delimited string
document.cookie = 'theme=dark; max-age=3600; path=/; SameSite=Lax; Secure';
```

**Key cookie security attributes:**
- **`HttpOnly`** — Blocks JS (`document.cookie`) from reading the cookie, protecting tokens from XSS.
- **`Secure`** — Sends the cookie over HTTPS only.
- **`SameSite=Lax|Strict|None`** — Main defense against CSRF. `Lax` is the practical default for auth cookies (`Strict` breaks logged-in sessions when users click in from external links; `None` requires `Secure`).

**Rule of thumb:** Never put auth tokens or JWTs in `localStorage` or `sessionStorage`. Use `HttpOnly` + `Secure` + `SameSite=Lax` (or `Strict` + CSRF protection where needed) cookies for auth, and keep `localStorage` for non-sensitive UI state.

---

### 🟡 Q21. How do you optimize image loading in HTML?

**Answer:**
Image optimization comes down to three things: **shipping fewer bytes**, **matching the device's screen size and format**, and **preventing layout shift (CLS)** while images load.

1. **Use modern formats (`<picture>`)** — AVIF and WebP are usually 30–50% smaller than JPEG/PNG at the same quality. List `<source>` tags from smallest/newest (`image/avif`) down to the `<img>` fallback (see Q28 for full syntax).

2. **Serve the right resolution (`srcset` + `sizes`)** — Don't send a 2000px hero image to a 375px phone. Pair `srcset` width descriptors (`400w`, `800w`) with `sizes` so the browser picks the smallest sharp file before layout runs (see Q28).

3. **Lazy-load below the fold (`loading="lazy"`), prioritize above the fold** — Native lazy loading waits to fetch off-screen `<img>` and `<iframe>` elements until they're near the viewport (browsers adjust that threshold by connection speed — wider on slow 3G, tighter on fast Wi-Fi). **Never** lazy-load your hero/LCP image; instead, give it `fetchpriority="high"` (and optionally `<link rel="preload" as="image">`, see Q33) so it downloads immediately:

   ```html
   <!-- Above-the-fold hero (LCP candidate): default eager loading + high priority -->
   <img src="hero.avif" alt="Dashboard overview" width="1200" height="600" fetchpriority="high">

   <!-- Below-the-fold image & iframe: lazy-loaded + async decoding -->
   <img src="feature.avif" alt="Analytics chart" width="800" height="450" loading="lazy" decoding="async">
   <iframe src="https://maps.example.com/embed" title="Office map" loading="lazy"></iframe>
   ```

   - **Good to know:** Valid `loading` values are `eager` (default — fetch right away) and `lazy`. (`loading="auto"` was dropped from the spec and isn't valid.)

4. **Prevent layout shift with `width` and `height`** — Always set intrinsic `width` and `height` attributes, especially on lazy-loaded images so the browser can reserve space and calculate viewport distance accurately. Modern browsers turn those attributes into an automatic `aspect-ratio` before the image downloads, eliminating CLS. Pair them with responsive CSS:

   ```css
   img {
     max-width: 100%;
     height: auto;
   }
   ```

5. **Compress & use an image CDN** — Compress assets at build time (`sharp`, Squoosh) or use an image CDN (Cloudflare Images, Cloudinary, Imgix) to auto-resize and serve AVIF/WebP based on the `Accept` header.

**Good to know:** `loading="lazy"`, `fetchpriority`, `width`/`height`, and `srcset` are pure HTML with zero JS — you only need a build step or image CDN to generate the different sizes and formats.

---

### 🟡 Q22. What is progressive enhancement vs graceful degradation?

**Answer:**
Both deal with supporting different browsers and devices, but from opposite directions: **progressive enhancement** starts with a solid basic version and layers features on top, while **graceful degradation** builds the full version first and adds fallbacks for older browsers.

**Progressive Enhancement (PE):**
Start with a minimal, working baseline (semantic HTML, real links and forms that work with the server) that runs with *no* CSS, JS, or modern APIs. Then layer on CSS layout, JS interactivity, and newer APIs when the browser supports them.

```html
<!-- Baseline: works with JS disabled, screen readers, slow networks -->
<form id="search-form" action="/search" method="GET">
  <label for="search-q">Search</label>
  <input id="search-q" name="q" type="search">
  <button type="submit">Search</button>
</form>
```

```js
// Enhancement layer: intercept submit for instant results via fetch
const form = document.getElementById('search-form');
const input = document.getElementById('search-q');

form.addEventListener('submit', async (e) => {
  e.preventDefault();
  try {
    const query = encodeURIComponent(input.value);
    const res = await fetch(`/search?q=${query}`);
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    const results = await res.json();
    renderResults(results); // if JS never loads, the HTML form still works
  } catch {
    form.submit(); // fall back to native server submission on failure
  }
});
```

**Graceful Degradation (GD):**
Build the full modern experience first, then add fallbacks so older or less-capable browsers don't break.

```js
if (document.startViewTransition) {
  document.startViewTransition(() => updateDOM());
} else {
  // fallback: update DOM immediately without animated transition
  updateDOM();
}
```

**CSS supports PE too via `@supports`:**
```css
/* Baseline positioning, enhanced where CSS Anchor Positioning or :has() is supported */
@supports selector(:has(*)) {
  .card:has(img) { display: grid; grid-template-columns: 120px 1fr; }
}

@supports (anchor-name: --trigger) {
  .trigger { anchor-name: --trigger; }
  .tooltip { position-anchor: --trigger; top: anchor(bottom); }
}
```

**Key details:**
- **Core difference:** PE assumes nothing works until checked, so failures fall back *safely* to the baseline. GD assumes everything works and patches fallbacks on — miss one fallback and the feature breaks.
- **When to use which:** PE is more resilient, accessible, and lightweight, making it great for public consumer sites. GD is often faster to ship for internal or enterprise apps where >99% of users are on modern browsers.

---

### 🟡 Q23. Why should you use `<button>` instead of a clickable `<div>`?

**Answer:**
A `<button>` gives you keyboard support, screen reader semantics, form behavior, and built-in states for free — with a `<div>`, you'd have to rebuild all of that by hand in JavaScript and ARIA.

- **Keyboard accessibility** — `<button>` is focusable with `Tab` and activates on both `Enter` and `Space` automatically. A `<div>` needs `tabindex="0"`, `role="button"`, and custom `keydown` handlers for `Enter` and `Space` (plus preventing `Space` from scrolling the page).
- **Screen reader semantics** — `<button>` automatically announces itself as a button in the Accessibility Tree. A `<div>` announces nothing meaningful.
- **Form integration** — `<button type="submit">` submits forms natively, and `<button type="reset">` resets them.
- **Built-in states** — The native `disabled` attribute blocks clicks, removes the button from the tab order, and tells screen readers it's disabled. Pseudo-classes like `:focus-visible`, `:disabled`, and `:active` also work out of the box.

**Watch out for:** Inside a `<form>`, `<button>` defaults to `type="submit"`. Always write `type="button"` on non-submit buttons (like icon buttons or modal toggles) so they don't accidentally submit the form.

**Rule of thumb:** Rebuilding `<button>` behavior on a `<div>` is extra code that almost always misses edge cases — there's practically never a good reason to use a clickable `<div>`.

---

### 🟡 Q24. How does HTML form validation work?

**Answer:**
Browsers have built-in client-side validation powered by HTML attributes and the **Constraint Validation API**, so you can catch common input mistakes without writing any JavaScript.

**Common validation attributes:**
- `required` — Field can't be empty.
- `type="email"` / `type="url"` / `type="number"` — Checks the format or type.
- `min` / `max` / `step` — Sets numeric or date limits and increments.
- `minlength` / `maxlength` — Sets character length limits.
- `pattern` — Checks against a regex (automatically anchored to the whole value).

```html
<label for="user-email">Email</label>
<input id="user-email" name="email" type="email" required>

<label for="qty">Quantity</label>
<input id="qty" name="qty" type="number" min="1" max="10" step="1">

<label for="code">Code</label>
<input id="code" name="code" type="text" pattern="[A-Za-z]{3,}" minlength="3" title="At least 3 letters">
```

**How it runs:**
- When the user submits, the browser checks every field against its attributes.
- If any field fails, submission stops, focus jumps to the first invalid field, and a native error tooltip pops up.
- You can hook into this in JS using `checkValidity()`, `reportValidity()`, `setCustomValidity()`, and `element.validity` to build custom error UI (see Q25).

**Watch out for:**
- **Stuck custom errors:** Once you call `input.setCustomValidity('Message')`, you must clear it with `input.setCustomValidity('')` (for example, in an `input` listener), or the field stays invalid forever.
- **Never trust client-side validation for security:** Anyone can bypass it in DevTools or send a raw HTTP request. It's a UX convenience only — always re-validate on the server.

---

### 🟡 Q25. What are the key HTML form attributes for UX and file uploads?

**Answer:**
Attributes like `enctype`, `autocomplete`, `inputmode`, `novalidate`, and the CSS `:user-invalid` pseudo-class handle real-world form headaches — from file uploads and mobile keyboards to custom error styling.

- **`enctype`** (on `<form method="POST">`) — Sets how form data is encoded when sent:
  - `application/x-www-form-urlencoded` (default) — URL-encoded key-value pairs.
  - `multipart/form-data` — **Required** whenever the form has an `<input type="file">`.
  - `text/plain` — Rarely used (mostly for debugging).
- **`autocomplete`** — Tells browsers and password managers what to autofill (`name`, `email`, `new-password`, `current-password`, `one-time-code`, `cc-number`, `shipping street-address`). Big win for both conversion and accessibility (**WCAG 1.3.5 Identify Input Purpose**).
- **`inputmode`** — Picks the right mobile virtual keyboard without changing validation rules. For example, `<input type="text" inputmode="numeric" pattern="[0-9]*">` shows a number pad for ZIP codes or OTPs without `<input type="number">` quirks like scroll-wheel changes or stripping leading zeros.
- **`novalidate`** (on `<form>`) or **`formnovalidate`** (on a submit button) — Turns off the browser's default error popups so you can show your own accessible error messages while still using the Constraint Validation API (`checkValidity()` / `reportValidity()`).
- **`:user-invalid` / `:user-valid`** (CSS) — Unlike `:invalid` (which fires immediately on page load before the user types a single character), `:user-invalid` only triggers **after** the user interacts with the field or tries to submit.

```html
<form action="/upload" method="POST" enctype="multipart/form-data" novalidate>
  <label for="otp">One-time code</label>
  <input id="otp" type="text" name="otp" inputmode="numeric" autocomplete="one-time-code" required>

  <label for="avatar">Profile picture</label>
  <input id="avatar" type="file" name="avatar" accept="image/*">

  <button type="submit">Submit</button>
</form>
```

---

### 🟡 Q26. What is the difference between Canvas and SVG?

**Answer:**
**Canvas** draws flat pixels onto a single bitmap using JavaScript, while **SVG** draws scalable vector shapes that live as real elements right inside the DOM.

| | Canvas (`<canvas>`) | SVG (`<svg>`) |
|---|---|---|
| Type | Raster (pixel bitmap) | Vector (XML shape descriptions) |
| DOM presence | Single `<canvas>` element — drawn shapes aren't DOM nodes | Every shape (`<circle>`, `<path>`, `<rect>`) is a DOM node |
| Scaling | Pixelates when scaled up | Scales infinitely with crisp edges |
| Performance | Better for thousands of objects / high-FPS redraws (games, simulations) | Better for small-to-medium object counts; slows down with thousands of DOM nodes |
| Interactivity | Manual hit-testing in JS | Native DOM events and CSS styling per shape |
| Accessibility | Poor by default (pixels only — needs fallback content/ARIA) | Good — supports `<title>`, `<desc>`, and ARIA attributes |
| API style | Imperative JS (`ctx.fillRect(...)`) | Declarative markup, inspectable in DevTools |

**Rule of thumb:** Pick **SVG** for icons, logos, UI illustrations, and interactive charts. Pick **Canvas** (or WebGL) for games, particle effects, image/video editing, and dense real-time data visualizations.

---

### 🟡 Q27. What are `<audio>` and `<video>` used for?

**Answer:**
They let you embed native audio and video players right in HTML without needing third-party plugins.

```html
<video controls width="640" height="360" poster="thumbnail.jpg" preload="metadata" playsinline>
  <source src="movie.webm" type="video/webm">
  <source src="movie.mp4" type="video/mp4">
  <track kind="captions" src="captions-en.vtt" srclang="en" label="English" default>
  Your browser doesn't support HTML video.
</video>

<audio controls preload="none">
  <source src="song.ogg" type="audio/ogg">
  <source src="song.mp3" type="audio/mpeg">
</audio>
```

**Key attributes and child elements:**
- **`controls`** — Shows the browser's built-in play/pause, timeline, volume, and fullscreen controls.
- **`autoplay` + `muted`** — Browsers block unmuted autoplay; always add `muted` if you want a background or preview video to autoplay.
- **`playsinline`** — Keeps inline videos from jumping into fullscreen automatically on iOS Safari.
- **`preload`** — Controls how much to fetch upfront: `none` (wait until play), `metadata` (fetch duration and dimensions only — good default), or `auto`.
- **`poster`** (video only) — Preview image shown before the video starts playing.
- **`<source>`** — Lists format options in order; the browser picks the first one it can play.
- **`<track>`** — Adds WebVTT captions, subtitles, or audio descriptions (essential for **WCAG** accessibility).

**Good to know:** Both elements share the `HTMLMediaElement` JS API (`play()`, `pause()`, `currentTime`, and events like `timeupdate` and `ended`) when you want to build custom player controls.

---

### 🟡 Q28. What are `<picture>` and `srcset` used for?

**Answer:**
Both let you serve **responsive images** so the browser downloads the best file for the user's screen size, pixel density (DPR), and supported formats instead of one oversized image for everyone.

**1. `srcset` + `sizes` on `<img>` (resolution switching)**
Use this when you have the *same* image saved at multiple widths:

```html
<img
  src="photo-800.jpg"
  srcset="photo-400.jpg 400w, photo-800.jpg 800w, photo-1600.jpg 1600w"
  sizes="(max-width: 600px) 100vw, 50vw"
  alt="Mountain landscape">
```

**How it works:**
- `srcset` lists each file's real pixel width (`400w` = 400px wide).
- `sizes` tells the browser how wide the image will appear at each breakpoint *before* CSS layout finishes.
- The browser multiplies `sizes` by the device pixel ratio (like 2x Retina) and downloads the smallest file that will still look sharp.
- **Good to know:** For fixed-size icons or avatars, you can use simple `1x`/`2x` density descriptors instead of `w` + `sizes`. For lazy-loaded images, modern browsers also support `sizes="auto"` with `loading="lazy"`, letting the browser measure the rendered width automatically instead of writing media queries by hand.

**2. `<picture>` (format switching & art direction)**
Use `<picture>` when you want **modern formats** or **different crops** at different screen sizes. The browser reads `<source>` tags **top to bottom**, picks the **first** match, and falls back to `<img>`:

```html
<picture>
  <!-- Order matters: put the smallest/newest format (AVIF) first! -->
  <source srcset="photo.avif" type="image/avif">
  <source srcset="photo.webp" type="image/webp">
  <img src="photo.jpg" alt="Mountain landscape" width="800" height="500">
</picture>
```

For **art direction** (like a tall portrait crop on mobile and a wide landscape crop on desktop), add a `media` attribute — and put `width`/`height` on `<source>` too when the aspect ratio changes so you avoid layout shift (CLS):

```html
<picture>
  <source media="(max-width: 600px)" srcset="hero-portrait.jpg" width="400" height="600">
  <img src="hero-landscape.jpg" alt="Product showcase" width="1200" height="600">
</picture>
```

---

### 🟡 Q29. How do you make an HTML form accessible?

**Answer:**
Give every input a real label, group related choices together, link error messages directly to their fields, and make sure the whole form works smoothly with a keyboard and screen reader.

**Practical checklist:**
1. **Label every control explicitly** — Use `<label for="id">` (see Q9). Never rely on `placeholder` alone — it disappears when you type and isn't a reliable accessible name.
2. **Group related controls with `<fieldset>` and `<legend>`** — Essential for radio/checkbox groups and multi-part fields (like billing vs shipping address) so screen readers announce the group's question:
   ```html
   <fieldset>
     <legend>Preferred contact method</legend>
     <label><input type="radio" name="contact" value="email"> Email</label>
     <label><input type="radio" name="contact" value="phone"> Phone</label>
   </fieldset>
   ```
3. **Use semantic input types and `autocomplete`** — `type="email"`, `type="tel"`, and `autocomplete="email"` improve mobile keyboards, autofill, and cognitive accessibility (see Q25).
4. **Link inline errors programmatically** — Connect each field to its error message with `aria-describedby`, set `aria-invalid="true"`, and never rely on red color alone. Don't put static `role="alert"` on every field (multiple alerts interrupt each other); instead, use one live region or a focusable error summary on submit:
   ```html
   <label for="email">Email</label>
   <input type="email" id="email" aria-describedby="email-error" aria-invalid="true">
   <span id="email-error">Please enter a valid email address.</span>
   ```
5. **Announce dynamic feedback** — Use a single `aria-live="polite"` region (or `role="alert"` for urgent submit failures) for form-level status, and move focus to an error summary or the first invalid field when submission fails.
6. **Keep natural DOM/tab order** — Don't use positive `tabindex` values.
7. **Make click/tap targets big enough** — Pair checkboxes and radios with clickable labels. **WCAG 2.2 AA (SC 2.5.8)** requires at least **24×24 CSS px** (with 44×44 px recommended for AAA and mobile touch targets).

---

### 🟡 Q30. How do you make a website keyboard accessible?

**Answer:**
Make sure a user can reach, see, and operate every interactive control on the page using only the keyboard — no mouse required.

This is essential for people with motor disabilities, screen reader users, and keyboard power users.

**Core requirements:**
1. **Make every control reachable via `Tab`** — Stick to native interactive tags (`<button>`, `<a href>`, `<input>`, `<select>`). Custom widgets need `tabindex="0"`.
2. **Keep a logical focus order** — Match the DOM order to the visual reading order. Never use `tabindex > 0` (it scrambles natural tab order). Only use `tabindex="0"` (add to natural tab order) or `tabindex="-1"` (focusable via JS `.focus()`, skipped by `Tab`).
3. **Never hide focus outlines** — Don't write `outline: none` unless you replace it with a clear custom ring. Use `:focus-visible` so focus rings appear for keyboard navigation without showing on mouse clicks (see [CSS.md](CSS.md) Q16):
   ```css
   button:focus-visible {
     outline: 2px solid #005fcc;
     outline-offset: 2px;
   }
   ```
4. **Support expected keys** — `Enter` and `Space` for buttons, `Escape` to close modals/popovers/dropdowns, and arrow keys for composite widgets like tabs, menus, and radio groups.
5. **Add skip links** — Let keyboard users jump past long navbars straight to the main content:
   ```html
   <a href="#main" class="skip-link">Skip to main content</a>
   <main id="main" tabindex="-1">...</main>
   ```
6. **Manage focus when the UI changes** — When a modal opens, move focus inside and trap it there (native `<dialog>.showModal()` does this for you — see Q32); when it closes, send focus back to the button that opened it. On SPA route changes, move focus to the new page's main heading or announce the route change.
7. **Avoid keyboard traps** — Users must always be able to leave any widget with `Tab` or `Escape`.

**Real-world test:** Unplug your mouse and try completing every main user flow using only `Tab`, `Shift+Tab`, `Enter`, `Space`, arrow keys, and `Escape`.

---

### 🟡 Q31. What is the difference between `innerHTML`, `textContent`, and `innerText`?

**Answer:**
All three read or update an element's content, but `innerHTML` parses HTML markup (with XSS risk), `textContent` handles raw text super fast, and `innerText` reads only what's visibly rendered on screen (at the cost of a layout reflow).

**`innerHTML`**
- Reads/writes an **HTML string** and parses tags into live DOM nodes.
- **Performance:** Slow on writes — it re-parses the HTML and destroys/recreates child nodes and their event listeners.
- **Watch out for XSS:** Dropping unsanitized user input into `innerHTML` is a classic XSS hole. Even though **HTML5 blocks `<script>` tags inserted via `innerHTML` from running**, inline event handlers **do** run immediately:
  ```js
  // Dangerous with untrusted input:
  el.innerHTML = '<img src="x" onerror="stealSession()">'; // EXECUTES!
  ```
  Always sanitize untrusted HTML (for example, with **DOMPurify**) or use `textContent`.

**`textContent`**
- Reads/writes **plain text** — zero HTML parsing, so it's completely safe from HTML-injection XSS.
- **Ignores CSS:** Returns text from all child nodes, including `display: none` elements, `<style>`, and `<script>`, without applying CSS `text-transform` or visual line breaks.
- **Fastest:** Doesn't trigger style or layout calculations on read. **Best default** for plain text.

**`innerText`**
- Also doesn't parse HTML, but is **CSS and layout aware** — returns roughly what the user actually sees (skips `display: none`, applies `text-transform`, adds newlines for `<br>` and block elements).
- **Watch out for performance:** Because it has to check computed layout and visibility, reading `innerText` forces a synchronous **reflow** — avoid calling it inside loops.

| Goal | Best Choice |
|---|---|
| Insert or read plain text (especially user input) | `textContent` (safest, fastest) |
| Insert trusted or sanitized HTML markup | `innerHTML` (sanitize untrusted input with DOMPurify) |
| Read only visibly rendered text as displayed | `innerText` (aware of reflow cost) |

---

### 🟡 Q32. What are `<dialog>`, `popover`, `<details>`, and `inert` used for?

**Answer:**
They are modern, built-in HTML features for modals, popovers, accordions, and background disabling — patterns that used to require heavy JavaScript libraries and lots of manual accessibility work.

**1. `<dialog>` (modals and non-modal dialogs)**
- `.showModal()` opens it in the **top layer** (above every `z-index` stacking context), adds a `::backdrop` pseudo-element, automatically **traps focus** inside, makes the page behind it inert, and closes on `Escape`.
- `.show()` opens a non-modal dialog.
- `<form method="dialog">` closes the dialog on submit with no network request and saves the clicked button's value in `dialog.returnValue`.

```html
<dialog id="confirm-dialog">
  <form method="dialog">
    <p>Delete this item?</p>
    <button value="cancel">Cancel</button>
    <button value="confirm">Delete</button>
  </form>
</dialog>
```

**2. Popover API (`popover` attribute)**
Declarative top-layer UI for tooltips, dropdowns, and toasts — **zero JS needed**:
```html
<button popovertarget="menu">Options</button>
<div id="menu" popover>Menu items...</div>
```
- `popover="auto"` (default) gives you **light dismiss** (clicking outside or pressing `Escape` closes it) and automatically closes other open auto popovers.
- `popover="manual"` stays open until you explicitly close it.
- Unlike `<dialog>.showModal()`, popovers are **non-modal** — they don't block the rest of the page.

**3. `<details>` & `<summary>` (native disclosure / accordion)**
```html
<details name="faq">
  <summary>How does shipping work?</summary>
  <p>Orders ship within 2 business days.</p>
</details>
```
- Works with zero JS and built-in keyboard/screen-reader support.
- Giving sibling `<details>` elements the same `name` attribute turns them into an **exclusive accordion** (only one stays open at a time).

**4. `inert` attribute**
A boolean attribute that turns off an element and everything inside it: users can't click it, `Tab` skips it, and screen readers ignore it. Super handy for disabling the page behind a custom drawer or overlay.

---

### 🟡 Q33. What are HTML resource hints and `fetchpriority`?

**Answer:**
Resource hints give the browser a heads-up about important connections and files before normal HTML/CSS parsing would find them, and `fetchpriority` tells the browser which downloads should jump to the front of the line.

| Hint | What it does | Priority & Timing | Typical Use Case |
|---|---|---|---|
| `rel="preload"` | Forces early download of a **current-page** critical resource | High (current navigation) | Late-discovered LCP hero image, critical WOFF2 fonts (requires `as="..."` and `crossorigin` for fonts) |
| `rel="modulepreload"` | Fetches, parses, and compiles an ES module (and optionally its dependencies) | High (current navigation) | Critical JS entry modules in SPAs |
| `rel="prefetch"` | Speculatively fetches a resource for a **likely next navigation** | Lowest (idle time) | Next route's JS bundle or pagination page |
| `rel="preconnect"` | Opens early DNS + TCP + TLS handshake to a third-party origin | Early setup | Critical third-party origins (font CDN, API host, image CDN) |
| `rel="dns-prefetch"` | Resolves DNS only (cheaper than `preconnect`) | Low | Less-critical third-party domains or fallback for `preconnect` |

```html
<link rel="preconnect" href="https://cdn.example.com" crossorigin>
<link rel="preload" href="/fonts/inter.woff2" as="font" type="font/woff2" crossorigin>
<link rel="prefetch" href="/checkout.bundle.js" as="script">
```

**`fetchpriority` attribute (`"high"`, `"low"`, `"auto"`):**
Fine-tunes download priority on `<img>`, `<link>`, `<script>`, and `fetch()`:
- Put `fetchpriority="high"` on your LCP hero `<img>` so it loads ahead of other images.
- Put `fetchpriority="low"` on off-screen carousel slides or non-critical scripts so they don't compete with critical assets.

**Watch out for:** Overusing `preload` or `preconnect` (more than ~4–6 origins) actually slows things down by clogging bandwidth and delaying truly critical resources.

---

### 🟡 Q34. What are the key HTML security features?

**Answer:**
HTML and HTTP headers give you several built-in layers of defense against script injection, clickjacking, untrusted embeds, and tampered CDN files.

1. **XSS prevention** — Escape untrusted user data before putting it in HTML, default to `textContent` instead of `innerHTML` (see Q31), and sanitize any rich HTML with a trusted library like **DOMPurify**.
2. **Content Security Policy (CSP)** — Sent via an HTTP header (preferred) or `<meta http-equiv="Content-Security-Policy">`. It restricts which origins can load scripts, styles, images, and frames, and blocks inline scripts unless they carry a matching `nonce` or hash — your strongest backup defense against XSS.
   - **Watch out for:** Directives like `frame-ancestors` and `report-uri` are ignored inside `<meta>` tags and **must** be sent as HTTP response headers.
3. **`<iframe sandbox>`** — Locks down embedded third-party pages by blocking scripts, forms, and popups and putting the frame in a unique opaque origin. You then opt back in only to what's needed:
   ```html
   <iframe src="https://widget.example.com" sandbox="allow-scripts allow-forms" title="Widget"></iframe>
   ```
   - **Watch out for:** Never combine `allow-scripts` and `allow-same-origin` on an untrusted same-origin iframe — the frame can simply remove its own `sandbox` attribute.
   - **Preventing clickjacking:** To stop other sites from framing *your* site, send the `CSP frame-ancestors` HTTP response header (the modern replacement for `X-Frame-Options`; it does not work in `<meta>`).
4. **Subresource Integrity (SRI)** — Checks a cryptographic hash on third-party CDN scripts or stylesheets so the browser refuses to run them if the CDN was tampered with:
   ```html
   <script
     src="https://cdn.example.com/lib.js"
     integrity="sha384-oqVuAfXRKap7fdgcCY5uykM6+R9GqQ8K/uxy9rx7HNQlGYl1kPzQho1wx4JwY8wC"
     crossorigin="anonymous"></script>
   ```
5. **`crossorigin` attribute (`"anonymous"` or `"use-credentials"`)** — Turns on **CORS** for `<script>`, `<link>`, `<img>`, and `<video>` requests. You need it for SRI, for preloading fonts, for drawing cross-origin images onto `<canvas>` without tainting it, and for getting real JS error stack traces instead of a generic `"Script error."`.

---

### 🟡 Q35. What is the difference between HTML attributes and DOM properties?

**Answer:**
**HTML attributes** are the string values written in your HTML markup that set an element's initial state, while **DOM properties** are the live values on the JavaScript object in memory.

- **HTML attributes** live in the markup as strings. Read/write them with `el.getAttribute()` and `el.setAttribute()`.
- **DOM properties** live on the JS DOM node and can hold any type (booleans, numbers, objects, functions) representing the element's **current live state**.

**Classic interview example — `<input value>`:**
```html
<input id="name" type="text" value="Alice">
```
```js
const input = document.getElementById('name');
// User types "Bob" into the input:
input.value;                  // "Bob"   (live DOM property)
input.getAttribute('value');  // "Alice" (initial HTML attribute — unchanged!)
input.defaultValue;           // "Alice" (reflects the attribute)
```

**Watch out for these gotchas:**
- **Boolean attributes** (`disabled`, `checked`, `hidden`, `required`): In HTML, just being present means true — `<input disabled="false">` is **still disabled**! In JS, setting `input.disabled = false` enables the input and removes the attribute.
- **Different names:** Some attributes map to different JS property names (`class` → `className`, `for` → `htmlFor`, `readonly` → `readOnly`).
- **URL resolution:** `a.getAttribute('href')` gives you the raw string `"/about"`, while `a.href` gives you the full resolved URL `"https://example.com/about"`.

---

### 🟡 Q36. How do you handle internationalization and RTL in HTML?

**Answer:**
HTML gives you built-in attributes — `lang`, `dir`, `<bdi>`, and `hreflang` — so multilingual and right-to-left (RTL) sites like Arabic or Hebrew pronounce text correctly, flip layouts cleanly, and index properly in search engines.

1. **`lang` attribute** — Always set the page language on `<html lang="en">` (or `ar`, `ar-EG`, `fr`).
   - Tells screen readers which voice and pronunciation rules to use (**WCAG 3.1.1**).
   - Enables proper CSS hyphenation, quote marks, and spell-checking.
   - Add `lang` to inline elements whenever the language changes mid-page (**WCAG 3.1.2**): `<p>The Arabic word <span lang="ar" dir="rtl">مرحبا</span> means hello.</p>`.
2. **`dir` attribute (`ltr`, `rtl`, `auto`)** — Sets text and layout direction on `<html>` (like `<html lang="ar" dir="rtl">`) or on individual elements.
   - Use `dir="auto"` on user-generated content (comments, chat messages) so the browser detects direction from the first strong directional character.
   - Wrap mixed-direction inline snippets in `<bdi>` (Bidirectional Isolate) so punctuation or numbers don't get scrambled next to surrounding text.
   - Pair with CSS logical properties (`margin-inline-start`, `padding-block`) instead of physical `left`/`right` (see [CSS.md](CSS.md) Q28).
3. **`hreflang` (SEO)** — Tells search engines which translated URLs are versions of the same page:
   ```html
   <link rel="alternate" hreflang="en" href="https://example.com/en/page">
   <link rel="alternate" hreflang="ar" href="https://example.com/ar/page">
   <link rel="alternate" hreflang="x-default" href="https://example.com/en/page">
   ```

---

### 🔴 Q37. How does the browser parse and render HTML (Critical Rendering Path)?

**Answer:**
The **Critical Rendering Path (CRP)** is the pipeline the browser runs to turn raw HTML, CSS, and JavaScript bytes from the network into pixels painted on your screen.

1. **Bytes → Characters** — Raw network bytes are decoded using `<meta charset>` (like UTF-8) or the HTTP `Content-Type` header.
2. **Characters → Tokens** — The HTML5 tokenizer splits characters into start/end tags, attributes, text, and comments, using spec-defined error recovery for broken HTML.
3. **Tokens → Nodes → DOM** — Tokens become nodes in the DOM tree. At the same time, a **preload scanner** looks ahead in the HTML to start downloading `<link>`, `<script>`, and `<img>` assets early — which is why declaring critical resources in HTML (instead of injecting them late with JS) makes pages load faster.
4. **CSS → CSSOM** — CSS is parsed into the CSS Object Model. CSS is **render-blocking**: the browser waits for the CSSOM before painting so users don't see a flash of unstyled content (**FOUC**).
5. **JS execution (bidirectional blocking):**
   - Classic `<script>` tags are **parser-blocking** because JS can change the DOM (`async`/`defer` prevent this — see Q19).
   - Scripts are also **blocked by pending CSSOM**: if a `<script>` comes after a `<link rel="stylesheet">`, the browser waits for the CSSOM first in case the script reads computed styles.
6. **DOM + CSSOM → Render Tree** — Combines only visible nodes (`display: none`, `<head>`, and `<script>` are left out; `visibility: hidden` *stays* in because it still takes up space).
7. **Layout (Reflow)** — Calculates exact size and position for every node in the render tree. Reading layout metrics (`offsetHeight`, `getBoundingClientRect()`) right after writing to the DOM in a loop triggers **forced synchronous layout / layout thrashing**.
8. **Paint** — The main thread records **paint commands (display lists)** for text, colors, borders, and shadows into paint layers. Separate **raster/GPU threads** then turn those layers into pixel bitmaps (tiles).
9. **Composite** — The compositor thread combines rasterized layers on the GPU into the final frame. Animating `transform` and `opacity` happens only here (skipping Layout and Paint), which is why they stay smooth at 60–120fps.

**Good to know (minimum stages triggered by a CSS change):**
- `width` / `top` / `font-size` → **Layout + Paint + Composite**
- `color` / `background-color` / `box-shadow` → **Paint + Composite**
- `transform` / `opacity` → **Composite only**

*(See [CSS.md](CSS.md) Q42 for a deeper dive on Layout/Paint/Composite, and Q39 below for how to optimize each CRP bottleneck.)*

---

### 🔴 Q38. What are Web Components?

**Answer:**
Web Components are built-in browser APIs that let you create your own reusable HTML tags with isolated DOM and styles — no framework required.

**Three core specs:**

1. **Custom Elements** — Register a new tag name (must include a hyphen) backed by a JS class:
   ```js
   class UserCard extends HTMLElement {
     static get observedAttributes() { return ['name']; }

     constructor() {
       super();
       // Attach Shadow DOM in constructor(), NOT connectedCallback()
       // Guard with !this.shadowRoot so Declarative Shadow DOM doesn't throw on upgrade
       if (!this.shadowRoot) {
         this.attachShadow({ mode: 'open' });
       }
     }

     connectedCallback() { this.render(); }
     disconnectedCallback() { /* clean up listeners/timers */ }
     attributeChangedCallback(name, oldValue, newValue) {
       // Skip no-op updates and avoid double-rendering before initial mount
       if (oldValue === newValue || !this.isConnected) return;
       this.render();
     }

     render() {
       const p = document.createElement('p');
       p.textContent = `Hello, ${this.getAttribute('name') ?? 'Guest'}`;
       this.shadowRoot.replaceChildren(p);
     }
   }
   customElements.define('user-card', UserCard);
   ```

2. **Shadow DOM** — Attaches an encapsulated DOM subtree (`mode: 'open'` is reachable via `el.shadowRoot`; `'closed'` hides it). Component styles don't leak out, and page styles don't leak in (except inherited properties like `color`/`font-family` and CSS custom properties). *(See [CSS.md](CSS.md) Q52 for how Shadow DOM compares to CSS Modules and CSS-in-JS.)*

3. **HTML Templates & Slots** — `<template>` holds inert markup (parsed by the browser, not rendered until cloned via `tpl.content.cloneNode(true)`). `<slot>` projects light-DOM children into the shadow tree:
   ```html
   <template id="card-tpl">
     <style>p { color: navy; }</style>
     <p><slot name="username">Guest</slot></p>
   </template>
   ```

**Modern additions worth knowing:**
- **Declarative Shadow DOM (DSD)** — Fixes the old SSR limitation by letting servers stream Shadow DOM in plain HTML with zero JS needed for the first paint:
  ```html
  <user-card>
    <template shadowrootmode="open">
      <style>p { color: navy; }</style>
      <p>Hello, Alice</p>
    </template>
  </user-card>
  ```
- **Form-Associated Custom Elements (`ElementInternals`)** — Adding `static formAssociated = true` and calling `this.attachInternals()` lets a custom element work natively with `<form>` submission, validation (`setValidity()`), `FormData`, and default ARIA roles/states.

**Good to know (trade-offs & Angular):**
- Web Components shine for shared, cross-framework design systems (like Shoelace or Ionic), though they don't include built-in reactive state (many teams use a tiny library like Lit on top).
- Angular components aren't Web Components by default, but `@angular/elements` (`createCustomElement()`) can wrap an Angular component so it works in any HTML page or framework.

---

### 🔴 Q39. How can you optimize HTML page performance?

**Answer:**
Optimizing HTML performance means unblocking the initial render, shrinking media and assets, preventing layout jumps, and keeping the DOM lean — directly targeting the **Core Web Vitals** (**LCP**, **INP**, **CLS**) plus **FCP** and **TTFB**.

**1. Unblock the Critical Rendering Path (LCP & FCP)**
- Add `defer` or `async` to `<script>` tags so they don't freeze HTML parsing (see Q19).
- Inline **critical above-the-fold CSS** and defer non-critical stylesheets (see [CSS.md](CSS.md) Q51).
- Use resource hints (`preconnect`, `preload`, `fetchpriority="high"`) for the LCP hero image and critical fonts (see Q33).

**2. Shrink media and asset weight**
- Serve AVIF/WebP via `<picture>`, responsive widths via `srcset`/`sizes`, and `loading="lazy"` on below-the-fold images and iframes only (see Q21, Q28).
- Minify HTML/CSS/JS, turn on Brotli/gzip compression, set long-lived immutable cache headers on hashed files, and serve through a CDN.

**3. Prevent layout shifts (CLS)**
- Always set `width` and `height` (or CSS `aspect-ratio`) on images, videos, embeds, and ad slots.
- Don't inject banners or dynamic content above existing content after load, and use `font-display: swap` (with size-adjusted fallback fonts) to avoid invisible text or jarring font jumps.

**4. Keep the DOM lean & main thread fast (INP)**
- Avoid huge, deeply nested DOM trees (Lighthouse flags >1,400 nodes) — bloated DOMs slow down style recalculation and layout.
- Use `content-visibility: auto` on off-screen sections so the browser skips rendering them until the user scrolls close.
- Batch DOM reads and writes to avoid layout thrashing, and animate only `transform` and `opacity` (see Q37).

**Rule of thumb:** Always measure before optimizing — use the Chrome DevTools Performance panel, Lighthouse, and real-user monitoring (RUM / CrUX) to see whether TTFB, LCP, INP, or CLS is the real bottleneck.

---

### 🔴 Q40. What is ARIA and when should you use it?

**Answer:**
**ARIA** (Accessible Rich Internet Applications) is a set of HTML attributes that tell screen readers and assistive tech what a custom element is and what state it's in when native HTML doesn't have the right tag.

**Three building blocks:**
- **Roles** — What the element is (`role="tablist"`, `role="tab"`, `role="dialog"`, `role="alert"`).
- **Properties** — Relationships and labels (`aria-label`, `aria-labelledby`, `aria-describedby`, `aria-controls`, `aria-haspopup`).
- **States** — Live conditions updated by JS (`aria-expanded`, `aria-selected`, `aria-checked`, `aria-invalid`, `aria-hidden`).

```html
<button type="button" aria-expanded="false" aria-controls="dropdown-list">
  Filter results
</button>
<ul id="dropdown-list" hidden>...</ul>
```

**When to use it:**
1. **Custom composite widgets** that HTML doesn't have natively (tabs, comboboxes, tree views, custom menus) — following the **WAI-ARIA Authoring Practices Guide (APG)**.
2. **Enhancing native HTML** where needed:
   - `aria-label` on icon-only buttons (`<button aria-label="Close">×</button>`).
   - `aria-describedby` to link inputs to error or hint text (see Q29).
   - `aria-live="polite"` / `"assertive"` to announce dynamic status updates.
   - `aria-hidden="true"` to hide purely decorative icons from screen readers (**watch out:** never put `aria-hidden="true"` on a focusable element!).

**First Rule of ARIA:** If a native HTML tag or attribute already gives you the semantics and behavior you need, use it instead of bolting ARIA onto a `<div>` (see Q41).

---

### 🔴 Q41. What is the difference between semantic HTML and ARIA?

**Answer:**
Both feed information into the Accessibility Tree (see Q42), but **semantic HTML gives you meaning *and* built-in behavior**, while **ARIA only changes what assistive tech announces**.

| | Semantic HTML | ARIA |
|---|---|---|
| What it provides | Native role + built-in keyboard, focus, and state behavior | Role/state/property metadata exposed to assistive tech only |
| Behavior included? | **Yes** — Tab focus, Enter/Space, form submission, disabled state | **No** — you must wire up `tabindex`, keyboard handlers, and state updates in JS |
| Failure mode | Hard to get wrong; universally supported | Easy to misuse — broken ARIA actively harms assistive-tech users |

For example, `<button>` works with keyboards and screen readers right out of the box. `<div role="button">` only *sounds* like a button — it won't focus or respond to `Enter`/`Space` unless you code all of that yourself (see Q23).

**Golden rule:** **"No ARIA is better than bad ARIA."** Start with semantic HTML, reach for ARIA only to fill real gaps (custom widgets, `aria-live` updates, programmatic labels/descriptions), and always pair ARIA roles with the matching keyboard interactions.

---

### 🔴 Q42. What is the Accessibility Tree and how are accessible names computed?

**Answer:**
Alongside the DOM and Render Tree, the browser builds a simplified **Accessibility Tree** containing only meaningful UI nodes — each with a **role**, **name**, **description**, and **states** — which screen readers, voice control, and braille displays read through OS accessibility APIs.

**Key details:**
- Each node exposes a **role** (like `button`, `link`, `heading`), **name** (like `"Submit"`), **description**, and **states** (`expanded`, `disabled`, `checked`).
- Plain wrappers (`<div>`, `<span>`) map to the **`generic`** role, which browsers usually prune out when they have no attributes or focus.
- Hidden elements (`display: none`, `visibility: hidden`, `hidden`, `aria-hidden="true"`) are left out of the Accessibility Tree completely.

**Accessible Name Computation (W3C AccName priority, highest → lowest):**
When deciding *what* a screen reader announces for an element, the browser checks in this order:
1. **`aria-labelledby`** (wins over everything else, even if the referenced element has `display: none`).
2. **`aria-label`**.
3. **Native HTML labeling** — `<label for>`, `alt` on `<img>`, `<caption>` on `<table>`, `<legend>` on `<fieldset>`, `value` on `<input type="submit">`.
4. **Element's text content** (like the text inside `<button>` or `<a>`).
5. **Fallback attributes** — `title` or `placeholder` (lowest priority; unreliable as a primary label).

**Watch out for:** Putting `aria-label="Close"` on a button whose visible text says `"Save"` makes screen readers announce `"Close"` instead of `"Save"` — breaking **WCAG 2.5.3 (Label in Name)** for voice-control users. Always double-check computed names in Chrome DevTools' **Accessibility pane**.

---

### 🔴 Q43. How do SSR, CSR, streaming HTML, and hydration differ?

**Answer:**
They differ in *where* the HTML is built and *how* it's delivered to the browser — which directly controls TTFB, FCP, LCP, SEO, and how quickly the page becomes interactive.

| Strategy | What the server sends | Pros | Trade-offs |
|---|---|---|---|
| **CSR** (Client-Side Rendering) | Minimal HTML shell (`<div id="root"></div>`) + JS bundle | Cheap static hosting, fast subsequent navigations | Blank screen until JS downloads/runs; slower FCP/LCP; preload scanner can't discover images/text early |
| **SSR** (Server-Side Rendering) | Full HTML document rendered per request + JS for hydration | Immediate FCP/LCP, works for all crawlers & preload scanner | Slower TTFB (server must finish all data fetches before sending HTML); server compute cost |
| **SSG / ISR** (Static / Incremental) | Pre-built HTML files served from CDN | Fastest TTFB + FCP/LCP | Stale data until rebuild/revalidation; not suited for highly personalized pages |
| **Streaming SSR** | Sends `<head>` and shell immediately in chunks (HTTP/1.1 `Transfer-Encoding: chunked` or HTTP/2–3 streaming `DATA` frames), streaming slow sections as data resolves | Fast TTFB **and** fast FCP; browser starts parsing CSS/fonts immediately | Requires framework/runtime support; careful error/status-code handling once headers flush |

**How hydration fits in:**
- After SSR or streaming HTML paints on screen, the client JS downloads, attaches event listeners, and wires up component state onto the existing DOM nodes.
- **Watch out for:** Until hydration finishes, the page *looks* ready, but clicks do nothing — which hurts **INP**.
- Modern patterns like **selective/progressive hydration**, **Islands Architecture** (Astro), and **resumability** (Qwik) cut down how much JavaScript has to hydrate upfront.

---
