# 🚀 HTML Interview Preparation Guide

> 🟢 Easy | 🟡 Medium | 🔴 Advanced

---

## Table of Contents

- [🟢 Q1 - What is HTML and how does it work?](#-q1-what-is-html-and-how-does-it-work)
- [🟢 Q2 - What is `<!DOCTYPE html>` and why is it needed?](#-q2-what-is-doctype-html-and-why-is-it-needed)
- [🟢 Q3 - What is the difference between an HTML element, a tag, and void elements?](#-q3-what-is-the-difference-between-an-html-element-a-tag-and-void-elements)
- [🟢 Q4 - What is the difference between `id` and `class`?](#-q4-what-is-the-difference-between-id-and-class)
- [🟢 Q5 - What is the difference between `<div>` and `<span>`?](#-q5-what-is-the-difference-between-div-and-span)
- [🟢 Q6 - What are block-level and inline elements?](#-q6-what-are-block-level-and-inline-elements)
- [🟢 Q7 - What are HTML5 sectioning and landmark elements (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`, `<div>`)?](#-q7-what-are-html5-sectioning-and-landmark-elements-header-nav-main-section-article-aside-footer-div)
- [🟢 Q8 - What is the purpose of the `meta viewport` tag?](#-q8-what-is-the-purpose-of-the-meta-viewport-tag)
- [🟢 Q9 - What are the essential `<head>` and SEO meta tags?](#-q9-what-are-the-essential-head-and-seo-meta-tags)
- [🟢 Q10 - What is the difference between `<input type="button">` and `<button>`?](#-q10-what-is-the-difference-between-input-typebutton-and-button)
- [🟢 Q11 - What is the difference between GET and POST?](#-q11-what-is-the-difference-between-get-and-post)
- [🟢 Q12 - What are `action` and `method` in a form?](#-q12-what-are-action-and-method-in-a-form)
- [🟢 Q13 - What is the purpose of the `<label>` element?](#-q13-what-is-the-purpose-of-the-label-element)
- [🟢 Q14 - What is the difference between `disabled`, `readonly`, and `required`?](#-q14-what-is-the-difference-between-disabled-readonly-and-required)
- [🟢 Q15 - What is the `name` attribute used for in form inputs?](#-q15-what-is-the-name-attribute-used-for-in-form-inputs)
- [🟢 Q16 - Why is the `alt` attribute important?](#-q16-why-is-the-alt-attribute-important)
- [🟢 Q17 - What is web accessibility (a11y)?](#-q17-what-is-web-accessibility-a11y)
- [🟢 Q18 - What are `target="_blank"`, `rel="noopener noreferrer"`, and other link attributes used for?](#-q18-what-are-target_blank-relnoopener-noreferrer-and-other-link-attributes-used-for)
- [🟢 Q19 - What are `data-*` attributes and how does `dataset` work?](#-q19-what-are-data--attributes-and-how-does-dataset-work)
- [🟢 Q20 - How do you build an accessible HTML table?](#-q20-how-do-you-build-an-accessible-html-table)
- [🟢 Q21 - What is the difference between `<strong>`/`<b>`, `<em>`/`<i>`, and how should heading levels (`<h1>`–`<h6>`) be structured?](#-q21-what-is-the-difference-between-strongb-emi-and-how-should-heading-levels-h1h6-be-structured)
- [🟢 Q22 - What are semantic text and grouping elements like `<figure>`, `<time>`, `<address>`, `<mark>`, and `<dl>` used for?](#-q22-what-are-semantic-text-and-grouping-elements-like-figure-time-address-mark-and-dl-used-for)

- [🟡 Q23 - What are semantic HTML elements and why are they important?](#-q23-what-are-semantic-html-elements-and-why-are-they-important)
- [🟡 Q24 - What is the difference between `async` and `defer` on script tags?](#-q24-what-is-the-difference-between-async-and-defer-on-script-tags)
- [🟡 Q25 - What is the difference between `localStorage`, `sessionStorage`, and cookies?](#-q25-what-is-the-difference-between-localstorage-sessionstorage-and-cookies)
- [🟡 Q26 - How do you optimize image loading in HTML?](#-q26-how-do-you-optimize-image-loading-in-html)
- [🟡 Q27 - What is progressive enhancement vs graceful degradation?](#-q27-what-is-progressive-enhancement-vs-graceful-degradation)
- [🟡 Q28 - Why should you use `<button>` instead of a clickable `<div>`?](#-q28-why-should-you-use-button-instead-of-a-clickable-div)
- [🟡 Q29 - How does HTML form validation work?](#-q29-how-does-html-form-validation-work)
- [🟡 Q30 - What are `enctype`, `autocomplete`, `inputmode`, `novalidate`, and `:user-invalid` in HTML forms?](#-q30-what-are-enctype-autocomplete-inputmode-novalidate-and-user-invalid-in-html-forms)
- [🟡 Q31 - What are the major features introduced in HTML5?](#-q31-what-are-the-major-features-introduced-in-html5)
- [🟡 Q32 - What is the difference between Canvas and SVG?](#-q32-what-is-the-difference-between-canvas-and-svg)
- [🟡 Q33 - What are `<audio>` and `<video>` used for?](#-q33-what-are-audio-and-video-used-for)
- [🟡 Q34 - What are `<picture>` and `srcset` used for?](#-q34-what-are-picture-and-srcset-used-for)
- [🟡 Q35 - What is lazy loading and how does `loading="lazy"` work?](#-q35-what-is-lazy-loading-and-how-does-loadinglazy-work)
- [🟡 Q36 - How do you make an HTML form accessible?](#-q36-how-do-you-make-an-html-form-accessible)
- [🟡 Q37 - How do you make a website keyboard accessible?](#-q37-how-do-you-make-a-website-keyboard-accessible)
- [🟡 Q38 - What is the difference between `innerHTML`, `textContent`, and `innerText`?](#-q38-what-is-the-difference-between-innerhtml-textcontent-and-innertext)
- [🟡 Q39 - What are `<dialog>`, the Popover API (`popover`), `<details>`/`<summary>`, and `inert`?](#-q39-what-are-dialog-the-popover-api-popover-detailssummary-and-inert)
- [🟡 Q40 - What are resource hints (`preload`, `prefetch`, `preconnect`, `dns-prefetch`, `modulepreload`) and `fetchpriority`?](#-q40-what-are-resource-hints-preload-prefetch-preconnect-dns-prefetch-modulepreload-and-fetchpriority)
- [🟡 Q41 - What are the key HTML security features (XSS, CSP, `<iframe sandbox>`, SRI, `crossorigin`)?](#-q41-what-are-the-key-html-security-features-xss-csp-iframe-sandbox-sri-crossorigin)
- [🟡 Q42 - What is the difference between HTML attributes and DOM properties?](#-q42-what-is-the-difference-between-html-attributes-and-dom-properties)
- [🟡 Q43 - How do you handle internationalization (`lang`, `dir="rtl"`, `hreflang`) in HTML?](#-q43-how-do-you-handle-internationalization-lang-dirrtl-hreflang-in-html)

- [🔴 Q44 - How does the browser parse and render HTML? Explain the critical rendering path.](#-q44-how-does-the-browser-parse-and-render-html-explain-the-critical-rendering-path)
- [🔴 Q45 - What are Web Components (including Declarative Shadow DOM and `ElementInternals`)?](#-q45-what-are-web-components-including-declarative-shadow-dom-and-elementinternals)
- [🔴 Q46 - How can you optimize HTML page performance?](#-q46-how-can-you-optimize-html-page-performance)
- [🔴 Q47 - What is ARIA and when should you use it?](#-q47-what-is-aria-and-when-should-you-use-it)
- [🔴 Q48 - What is the difference between semantic HTML and ARIA?](#-q48-what-is-the-difference-between-semantic-html-and-aria)
- [🔴 Q49 - What is the Accessibility Tree and how does accessible name computation work?](#-q49-what-is-the-accessibility-tree-and-how-does-accessible-name-computation-work)
- [🔴 Q50 - How do SSR, CSR, streaming HTML, and hydration differ from an HTML delivery perspective?](#-q50-how-do-ssr-csr-streaming-html-and-hydration-differ-from-an-html-delivery-perspective)

---

### 🟢 Q1. What is HTML and how does it work?

**Answer:**
HTML (HyperText Markup Language) is the markup language that defines the structure and content of web pages. It's not a programming language — no logic, loops, or variables — just a system of tags that describe what content is (a heading, a paragraph, a list, an image).

How it works: you write elements in a text file (`.html`), a browser parses that file top to bottom, builds a tree structure called the DOM (Document Object Model), and renders it visually. CSS then styles that DOM, and JavaScript can manipulate it dynamically. So HTML = structure, CSS = presentation, JS = behavior.

```html
<h1>Title</h1>
<p>Some text.</p>
```

The browser reads this and knows "Title" is a top-level heading, "Some text" is a paragraph — and applies default styling and semantics accordingly.

---

### 🟢 Q2. What is `<!DOCTYPE html>` and why is it needed?

**Answer:**
`<!DOCTYPE html>` is a declaration at the very top of an HTML file whose sole purpose in modern browsers is to switch on **standards mode**. HTML is now a versionless Living Standard (WHATWG), so `<!DOCTYPE html>` doesn't select a version number — it simply signals that the document should be rendered according to modern HTML/CSS specifications.

**Browser rendering modes:**
- **Standards mode** (`<!DOCTYPE html>`) — Follows modern, consistent W3C/WHATWG spec behavior.
- **Quirks mode** (doctype omitted or certain legacy doctypes) — Mimics buggy 1990s browser behavior (e.g., IE5 box model, unitless CSS lengths, case-insensitive class matching) for backward compatibility.
- **Limited-quirks mode** (a few transitional HTML4/XHTML doctypes) — Mostly standards mode, with a few legacy inline-box sizing quirks for table cells.

It's not an HTML element (no closing tag, represented as a `DocumentType` node before `<html>`) — always place it on the very first line, before any whitespace or comments. It is case-insensitive.

---

### 🟢 Q3. What is the difference between an HTML element, a tag, and void elements?

**Answer:**
- **Tag** — The markup syntax itself: the angle-bracket notation like `<p>` (opening tag) or `</p>` (closing tag).
- **Element** — The complete unit: opening tag, attributes, content, and closing tag. `<p>Hello</p>` is an element; `<p>` is just its opening tag.
- **Void elements** — Elements that cannot have child content and therefore have **no closing tag**: `<img>`, `<br>`, `<hr>`, `<input>`, `<meta>`, `<link>`, `<source>`, `<track>`, `<wbr>`, `<area>`, `<base>`, `<col>`, `<embed>`.

**HTML5 vs XHTML self-closing syntax:**
In HTML5, the trailing slash (`<br />`, `<input />`) is optional and ignored by the HTML parser — `<br>` and `<input>` are standard. In XML/XHTML (and JSX), the trailing slash is required. Note that writing `<div />` in HTML does **not** self-close a non-void element; the browser treats it as an unclosed `<div>`.

---

### 🟢 Q4. What is the difference between `id` and `class`?

**Answer:**

| | `id` | `class` |
|---|---|---|
| Uniqueness | Must be unique per page (one element only) | Reusable across many elements |
| Count per element | One `id` per element | Multiple classes allowed (`class="card active"`) |
| CSS selector | `#myId` | `.myClass` |
| Specificity | Higher `(1,0,0)` — harder to override in CSS | Lower `(0,1,0)` |
| Typical use | JS hooks, anchor links (`#section`), `<label for>` / ARIA `aria-describedby` targets | Reusable styling patterns, JS hooks for groups |

**Rule of thumb:** use `class` for anything reusable (buttons, cards, layout patterns). Use `id` for a genuinely unique element — a fragment link, a `<label for>` or ARIA association, or a unique JS target. Avoid using `id` for styling so you don't run into specificity battles later.

---

### 🟢 Q5. What is the difference between `<div>` and `<span>`?

**Answer:**
Both are generic, non-semantic containers with no inherent meaning — they exist purely for grouping content so you can style or script it.

- **`<div>`** — Block-level. Takes up the full width available, starts on a new line, used to group larger structural chunks (sections, containers, layout wrappers).
- **`<span>`** — Inline. Only as wide as its content, doesn't break the line, used to wrap small bits of text or inline content for styling (e.g., highlighting one word in a sentence).

```html
<div>This is a block container.</div>
<p>Some text with a <span>highlighted word</span> inside it.</p>
```

Neither carries semantic meaning — prefer semantic tags (see Q7, Q23) when a more meaningful element fits.

---

### 🟢 Q6. What are block-level and inline elements?

**Answer:**
**Block-level elements:**
- Start on a new line and stretch to fill available width by default
- Can contain other block or inline elements (with exceptions like `<p>`, which can only contain phrasing/inline content)
- Respect `width`, `height`, `margin`, and `padding` on all sides
- Examples: `<div>`, `<p>`, `<h1>`–`<h6>`, `<ul>`, `<li>`, `<section>`, `<form>`

**Inline elements:**
- Flow within a line of text and only take up as much width as their content
- Generally cannot contain block-level elements (notable HTML5 exception: `<a>` has a *transparent* content model and **can** wrap block elements like cards)
- **Non-replaced inline elements** (`<span>`, `<a>`, `<strong>`, `<em>`) ignore `width`/`height` and vertical `margin`; vertical `padding` paints visually without pushing adjacent lines away
- **Replaced inline elements** (`<img>`, `<input>`, `<video>`, `<iframe>`) flow inline by default *and* **do** respect `width`, `height`, `margin`, and `padding`

**Note:** This is only the browser's default user-agent stylesheet behavior — the CSS `display` property (`block`, `inline`, `inline-block`, `flex`, `grid`) overrides how any element renders visually (though not its HTML content-model rules).

---

### 🟢 Q7. What are HTML5 sectioning and landmark elements (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`, `<div>`)?

**Answer:**
These elements define the structural regions of a page. Most of them are exposed to assistive technologies as navigable **landmarks** so screen reader users can jump straight to a region.

| Element | Meaning / Role | Key Rules |
|---|---|---|
| `<header>` | Intro content (logo, title, tagline, search) | Exposed as `banner` landmark **only** when top-level (not nested inside `<article>`, `<section>`, `<aside>`, `<main>`, or `<nav>`). Can repeat per section/article. |
| `<nav>` | Major navigation blocks (primary menu, breadcrumbs, pagination) | Don't wrap every link group — reserve for major navigation. Use `aria-label` when multiple `<nav>`s exist on a page. |
| `<main>` | Primary, unique content of the page | Only **one visible** `<main>` per page (others must have the `hidden` attribute). Do not nest inside `<article>`, `<aside>`, `<header>`, `<footer>`, or `<nav>`. |
| `<article>` | Self-contained, independently distributable content | Blog post, news story, comment, product card. Quick test: *"Could this be syndicated via RSS or reused standalone?"* |
| `<section>` | Thematic grouping of content, typically with a heading | Chapters, tabbed panels, "Reviews" section. Only exposed as a `region` landmark if given an accessible name (`aria-label` / `aria-labelledby`). |
| `<aside>` | Content tangentially related to surrounding content | Sidebar, pull quote, related links, ads (`complementary` landmark). |
| `<footer>` | Closing info (copyright, author, contact, legal links) | Exposed as `contentinfo` landmark **only** when top-level. Can repeat per `<article>`/`<section>`. |
| `<div>` | Generic, non-semantic block container | Use strictly for layout/styling wrappers when no semantic element fits. |

```html
<header>
  <nav aria-label="Primary">...</nav>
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

**Quick rule of thumb:** If removing the wrapper would make the document outline harder for a screen reader to understand, use a semantic element; if it exists purely for CSS layout (like a flexbox wrapper), use `<div>`.

---

### 🟢 Q8. What is the purpose of the `meta viewport` tag?

**Answer:**
```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```
Without it, mobile browsers render the page at a typical desktop width (~980px) and scale it down to fit the screen, making text tiny. The viewport meta tag tells the browser to:
- Match the layout viewport width to the device's screen width (`width=device-width`).
- Start at a 1:1 zoom ratio (`initial-scale=1`).

This is required for CSS media queries to work accurately on mobile devices.

**Accessibility warning:** Never disable pinch-to-zoom with `user-scalable=no` or `maximum-scale=1`. Low-vision users rely on zooming to read content, and blocking zoom violates WCAG 1.4.4 (Resize Text) and fails Lighthouse accessibility audits.

---

### 🟢 Q9. What are the essential `<head>` and SEO meta tags?

**Answer:**
The `<head>` holds metadata that controls decoding, rendering, social previews, and search engine indexing:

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

**Why order matters:** Put `<meta charset="UTF-8">` first (within the first 1024 bytes) so the browser doesn't have to re-parse the document after discovering the encoding. Keep `<title>` unique per page — it's both a top SEO signal and the first thing screen readers announce on navigation.

---

### 🟢 Q10. What is the difference between `<input type="button">` and `<button>`?

**Answer:**
- **`<input type="button">`** — Void element; its label comes from the `value` attribute, so it cannot contain HTML markup (no icons, spans, or formatted text).
- **`<button>`** — Container element; can hold HTML (SVG icons, `<span>`, images) and supports `type="submit"`, `type="reset"`, and `type="button"`. More flexible and easier to style.

**Common gotcha:** The default `type` of `<button>` is **always `submit`** (per the HTML spec), whether or not it's inside a form — though it only triggers submission when associated with a `<form>`. Always specify `type="button"` on non-submit buttons so you don't accidentally submit a form when someone clicks an icon or modal toggle.

---

### 🟢 Q11. What is the difference between GET and POST?

**Answer:**
Both are HTTP methods used to submit form data or request resources, with fundamentally different semantics:

| | GET | POST |
|---|---|---|
| Data location | Appended to URL as query string (`?name=value`) | Sent in the request body |
| Visibility | Visible in URL, browser history, server logs, `Referer` headers | Not visible in the URL |
| Data limit | Constrained by URL length (~2000–8000 chars depending on browser/server) | No practical URL limit (server-configured body limit) |
| Safe / Idempotent | Yes — should not change server state | No — typically creates/mutates state |
| Cacheable & Bookmarkable | Yes | No (by default) |
| File uploads | Not supported | Supported (with `enctype="multipart/form-data"`) |
| Use case | Search forms, filters, pagination | Login, registration, checkout, file uploads, mutations |

**Security nuance:** POST is **not** inherently encrypted or secure — anyone inspecting network traffic on plain HTTP can read a POST body just as easily as a URL. **HTTPS (TLS)** is what secures data in transit; POST simply keeps sensitive data out of URLs, browser history, and proxy logs.

---

### 🟢 Q12. What are `action` and `method` in a form?

**Answer:**
Both are attributes on `<form>` that control where and how data is submitted.

- **`action`** — The URL the form data is sent to. If omitted, it defaults to the current page URL.
- **`method`** — The HTTP method used to send the data — `GET` (default) or `POST` (see Q11). (Note: HTML `<form>` also supports `method="dialog"` when inside a `<dialog>` element; see Q39.)

```html
<form action="/submit-login" method="POST">
  <input type="text" name="username">
  <input type="password" name="password">
  <button type="submit">Log in</button>
</form>
```

On submit, the browser sends a `POST` request to `/submit-login` with the form's input values in the request body, keyed by each input's `name` attribute (see Q15).

---

### 🟢 Q13. What is the purpose of the `<label>` element?

**Answer:**
`<label>` creates a programmatic association between descriptive text and a form control (`<input>`, `<textarea>`, `<select>`, etc.).

**Two ways to associate:**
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
- **Larger click/tap target** — Clicking the label focuses the input or toggles a checkbox/radio button.
- **Screen readers** — Announce the label when the control receives focus; without it, a user hears only "edit text".
- **Voice control** — Users can say "Click Email" to focus the field.

A `placeholder` is **not** a substitute for `<label>` — it disappears as soon as the user types, fails contrast checks by default, and isn't a reliable accessible name.

---

### 🟢 Q14. What is the difference between `disabled`, `readonly`, and `required`?

**Answer:**

| Attribute | Effect | Submitted with form? | User can focus/select? | Validated? |
|---|---|---|---|---|
| `disabled` | Field is completely inactive (greyed out, unclickable) | **No** | **No** | No |
| `readonly` | Value is visible/copyable but cannot be edited | **Yes** | **Yes** | Skipped by constraint validation |
| `required` | Field must have a value before form submission | **Yes** | **Yes** | Yes |

```html
<input type="text" value="Locked" disabled>   <!-- not submitted, not focusable -->
<input type="text" value="Fixed" readonly>    <!-- submitted, focusable/copyable, not editable -->
<input type="text" required>                  <!-- must have a value to submit -->
```

**Note:** `readonly` only applies to text-like inputs and `<textarea>` — it does **not** work on `<select>`, checkboxes, or radio buttons. Use `readonly` for fixed reference numbers that must still be submitted; use `disabled` for controls that are irrelevant in the current state.

---

### 🟢 Q15. What is the `name` attribute used for in form inputs?

**Answer:**
`name` is the key used to identify each control's value when the form is submitted (or read via `new FormData(form)`). Without a `name`, an input's value is **excluded** from form submission entirely.

```html
<input type="text" name="username" value="alex">
```

On submit, this serializes as `username=alex`.

**Distinction from `id`:** `id` must be unique per page (used for CSS, JS, `<label for>`, and ARIA). `name` is for form data and *can* repeat — most importantly, radio buttons share the same `name` to form a mutually exclusive group:

```html
<input type="radio" name="plan" value="basic"> Basic
<input type="radio" name="plan" value="pro"> Pro
```

---

### 🟢 Q16. Why is the `alt` attribute important?

**Answer:**
`alt` provides a text alternative for an `<img>`, conveying the image's meaning when it cannot be seen.

```html
<img src="chart.png" alt="Bar chart showing revenue growth from $2M to $8M between 2022 and 2026">
```

**Why it matters:**
- **Screen readers** — Read `alt` aloud; without it, they may announce the raw filename or URL.
- **Broken images / slow networks** — Displays as fallback text if the image fails to load.
- **SEO** — Gives search engines context for image search indexing and page relevance.

**Writing good `alt` text:**
- Describe the content and purpose concisely — skip "image of" or "picture of" (screen readers already announce the image role).
- For **purely decorative** images, use `alt=""` (empty string, **never** omitted) so screen readers skip them completely.
- For **functional** images (inside a link or button), describe the action or destination (`alt="Go to homepage"` rather than `alt="Company logo"`).

Omitting `alt` altogether is an HTML validation error and degrades accessibility — always include the attribute.

---

### 🟢 Q17. What is web accessibility (a11y)?

**Answer:**
Web accessibility (a11y — "a" + 11 letters + "y") is the practice of building websites so people with disabilities (visual, auditory, motor, or cognitive) — as well as people with temporary or situational limitations (broken arm, bright sunlight, noisy room) — can perceive, understand, navigate, and interact with them.

It's organized around the four **POUR** principles of **WCAG** (Web Content Accessibility Guidelines), which underpin legal standards like the ADA (US) and EN 301 549 / EAA (EU):
- **Perceivable** — Alt text for images, captions for video, sufficient color contrast.
- **Operable** — Full keyboard access, no keyboard traps, no seizure-inducing flashing.
- **Understandable** — Clear language, predictable navigation, helpful form errors.
- **Robust** — Valid semantic markup that works reliably across assistive technologies.

In HTML, accessibility starts with semantic elements (Q7, Q23), `alt` text (Q16), proper form labels (Q13, Q36), keyboard operability (Q37), and ARIA only where native semantics fall short (Q47, Q48).

---

### 🟢 Q18. What are `target="_blank"`, `rel="noopener noreferrer"`, and other link attributes used for?

**Answer:**
- **`target="_blank"`** opens a link in a new tab/window. Historically, the opened page received a reference to `window.opener` and could redirect your original tab to a phishing site (*reverse tabnabbing*).
- **`rel="noopener"`** severs `window.opener` (sets it to `null`) and lets the new tab run in a separate process. Modern browsers now imply `noopener` automatically for `target="_blank"`, but keeping it explicit ensures backward compatibility and clarity.
- **`rel="noreferrer"`** implies `noopener` **and** omits the `Referer` HTTP header so the destination site doesn't see which URL the user came from.

```html
<a href="https://external.example.com" target="_blank" rel="noopener noreferrer">
  External Docs
</a>
```

**Other useful `<a>` attributes and `rel` values:**
- **`download="report.pdf"`** — Prompts the browser to download the linked resource instead of navigating to it (only honored for same-origin URLs or `blob:`/`data:` URLs).
- **`rel="nofollow"` / `rel="ugc"` / `rel="sponsored"`** — Signals to search engines not to pass ranking credit (e.g., user-generated comments or paid links).
- **Accessibility tip:** Let users know when a link opens a new tab (visually or via screen-reader text) so the sudden context switch isn't disorienting.

---

### 🟢 Q19. What are `data-*` attributes and how does `dataset` work?

**Answer:**
`data-*` attributes let you embed custom, non-visible metadata directly on HTML elements in a spec-compliant way without inventing non-standard attributes or abusing `class`/`id`.

```html
<button data-product-id="42" data-in-stock="true">Add to Cart</button>
```

JavaScript reads and writes them via the `element.dataset` object, which automatically converts `kebab-case` names to `camelCase`:

```js
const btn = document.querySelector('button');
btn.dataset.productId;        // "42" (always a string)
btn.dataset.inStock === 'true'; // true
btn.dataset.discount = '10';  // sets data-discount="10" in the DOM
delete btn.dataset.discount;  // removes the attribute
```

You can also target them in CSS (`[data-in-stock="true"] { ... }`).

**Caveats:**
- All values are stored as **strings** (parse numbers/booleans/JSON explicitly).
- Never store sensitive data (tokens, secrets) in `data-*` — it's visible in the DOM.
- Avoid dumping huge JSON blobs into attributes; keep state in JS and use `data-*` for small identifiers or styling hooks.

---

### 🟢 Q20. How do you build an accessible HTML table?

**Answer:**
HTML tables are strictly for **tabular data** — never for page layout (use Flexbox/Grid instead), because screen readers announce table rows, columns, and cell coordinates.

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

**Key pieces:**
- **`<caption>`** — Provides the table's accessible title (must be the first child of `<table>`).
- **`<thead>`, `<tbody>`, `<tfoot>`** — Group header, body, and summary rows cleanly (and allow scrolling bodies or repeated print headers).
- **`<th scope="col">` / `<th scope="row">`** — Explicitly ties header cells to their column or row so screen readers announce e.g. *"2026, Q1, $5.8M"* as users navigate cells. For complex multi-level headers, use `id` on `<th>` and `headers="..."` on `<td>`.

---

### 🟢 Q21. What is the difference between `<strong>`/`<b>`, `<em>`/`<i>`, and how should heading levels (`<h1>`–`<h6>`) be structured?

**Answer:**
**Semantic vs presentational inline tags:**
- **`<strong>`** conveys strong **importance or urgency** (screen readers may emphasize it; browsers render it bold by default). **`<b>`** draws visual attention without extra importance (e.g., keywords in a summary, product names).
- **`<em>`** conveys **stress emphasis** that changes a sentence's meaning (*"I **did** send the email"*). **`<i>`** marks an alternate voice or mood (technical terms, foreign phrases, book titles, ship names) — not emphasis.

**Heading hierarchy (`<h1>`–`<h6>`):**
Headings create the document outline that screen reader users rely on to scan a page (jumping heading-to-heading is the #1 screen reader navigation method).
- Use **one `<h1>`** per page describing the main topic (best practice for clarity and accessibility).
- **Don't skip levels** (e.g., jumping from `<h2>` directly to `<h4>`) just to get a smaller font size — pick the heading level by document structure, and control visual size with CSS.
- Never use `<h1>`–`<h6>` purely to make text bold or large.

---

### 🟢 Q22. What are semantic text and grouping elements like `<figure>`, `<time>`, `<address>`, `<mark>`, and `<dl>` used for?

**Answer:**
Beyond page landmarks, HTML provides focused semantic elements for common content patterns:

- **`<figure>` & `<figcaption>`** — Self-contained media (image, diagram, chart, code block) paired with its caption.
- **`<time datetime="2026-12-16">December 16, 2026</time>`** — Machine-readable dates/times for search engines, calendars, and assistive tech while displaying human-friendly text.
- **`<address>`** — Contact information for the nearest `<article>` or `<body>` (email, author social link, physical address) — not for arbitrary postal addresses in prose.
- **`<mark>`** — Highlights text relevant to the user's current context (e.g., matched search terms).
- **`<dl>`, `<dt>`, `<dd>`** — Description list for key-value pairs (glossaries, metadata, FAQ items), distinct from unordered (`<ul>`) and ordered (`<ol>`) lists.

```html
<figure>
  <img src="architecture.png" alt="Request flow from CDN to origin server">
  <figcaption>Figure 1: Edge caching flow.</figcaption>
</figure>
```

---

### 🟡 Q23. What are semantic HTML elements and why are they important?

**Answer:**
Semantic HTML elements describe the **meaning and role** of their content to browsers, assistive technologies, and developers — unlike generic `<div>`/`<span>` containers. Examples include landmarks (`<header>`, `<nav>`, `<main>`, `<article>`, `<section>`, `<aside>`, `<footer>` — see Q7), interactive controls (`<button>`, `<a>`, `<dialog>`), and content tags (`<figure>`, `<time>`, `<label>`).

**Why they matter:**
1. **Accessibility** — Browsers map semantic elements directly to roles in the Accessibility Tree (see Q49), letting screen reader users jump to `<main>` or `<nav>` and operate controls without extra ARIA.
2. **Built-in behavior** — `<button>`, `<a href>`, and `<details>` come with keyboard focus, Enter/Space handling, and native states out of the box (see Q28).
3. **SEO & machine readability** — Clear headings, `<main>`, `<time>`, and `<article>` help search crawlers parse document structure and extract snippets cleanly (though semantic tags alone aren't a magic ranking boost over good content).
4. **Maintainability** — `<nav>` and `<article>` are self-documenting compared to nested `<div class="wrapper-2">` soup.
5. **Separation of concerns** — Decoupling document meaning from CSS presentation makes redesigns and responsive layouts far easier.

---

### 🟡 Q24. What is the difference between `async` and `defer` on script tags?

**Answer:**
Both are boolean attributes on external `<script src="...">` tags that prevent scripts from blocking HTML parsing while downloading. Without either, the browser stops parsing HTML, fetches the script, executes it, and only then resumes parsing.

| | `async` | `defer` |
|---|---|---|
| Download | Parallel with HTML parsing | Parallel with HTML parsing |
| Execution | Immediately once downloaded (pauses HTML parsing) | After HTML is fully parsed, before `DOMContentLoaded` |
| Execution order | Not guaranteed — whichever downloads first runs first | Guaranteed document order |
| Use case | Independent third-party scripts (analytics, ads) | App scripts that depend on the DOM or on each other |

**Timeline comparison:**
```text
Default:  [--parse--][fetch][exec][--parse resumes--]
async:    [--parse--------][fetch]
                                  [exec, parse paused][--parse resumes--]
defer:    [--parse to completion--][exec in order] → DOMContentLoaded
```

**Key rules:**
- Use `defer` for application scripts, especially multiple scripts with dependencies or DOM access.
- Use `async` only for standalone scripts with no DOM or script-order dependencies.
- Neither attribute has any effect on inline classic `<script>` blocks (no `src`) — those still execute synchronously.
- `<script type="module">` scripts are **deferred by default** (and can be opted into `async` if desired).

---

### 🟡 Q25. What is the difference between `localStorage`, `sessionStorage`, and cookies?

**Answer:**
All three store key-value data in the browser, but they differ in lifetime, capacity, scope, and — most importantly — whether the browser automatically attaches them to HTTP requests.

| Feature | `localStorage` | `sessionStorage` | Cookies |
|---|---|---|---|
| Expiry | Persists until explicitly cleared | Cleared when the tab/window closes | Set via `Expires`/`Max-Age`; session cookie if omitted |
| Capacity | ~5–10 MB per origin | ~5 MB per origin | ~4 KB per cookie |
| Sent to server | No — stays in browser | No — stays in browser | **Yes, automatically on every matching request** |
| Access | JS only | JS only | JS + Server (server-only if `HttpOnly`) |
| Scope | Per origin, shared across all tabs | Per tab **and** per origin (note: duplicating a tab copies its `sessionStorage`) | Per domain/path, configurable via attributes |
| Typical use | UI preferences, theme, non-sensitive cached state | Multi-step wizard drafts, per-tab state | Session/auth cookies, server-readable flags |

**Why "sent to server" matters most:** Cookies are attached automatically by the browser on matching HTTP requests, which is how classic session auth works — and why cookies are exposed to **CSRF** (cross-site requests can carry them). `localStorage`/`sessionStorage` never leave the browser unless JS reads and sends them, so they avoid automatic CSRF, but any **XSS** vulnerability on the page can read them directly (`localStorage.getItem('token')`).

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
- **`HttpOnly`** — Blocks JS (`document.cookie`) from reading the cookie; defends against XSS token theft.
- **`Secure`** — Sent only over HTTPS.
- **`SameSite=Lax|Strict|None`** — Primary defense against CSRF. `Lax` is the practical default for auth cookies (`Strict` breaks logged-in sessions when users arrive via external links; `None` requires `Secure`).

**Security rule:** Never store auth tokens or JWTs in `localStorage`/`sessionStorage`. Use `HttpOnly` + `Secure` + `SameSite=Lax` (or `Strict` + CSRF protection where needed) cookies for authentication, and reserve `localStorage` for non-sensitive UI state.

---

### 🟡 Q26. How do you optimize image loading in HTML?

**Answer:**
Image optimization targets three goals: **fewer bytes**, **right resolution/format for the device**, and **zero layout shift (CLS)** while images load.

1. **Serve modern formats (`<picture>`)** — AVIF and WebP are typically 30–50% smaller than JPEG/PNG at equivalent quality. Use `<picture>` with `<source>` elements ordered from smallest/newest (`image/avif`) to fallback (`<img>`) — see Q34 for full syntax.

2. **Serve the right resolution (`srcset` + `sizes`)** — Avoid shipping a 2000px hero image to a 375px phone. Pair `srcset` width descriptors (`400w`, `800w`) with `sizes` so the browser picks the smallest sharp candidate before layout — see Q34.

3. **Defer below-the-fold images, prioritize above-the-fold** — Add `loading="lazy"` to off-screen images (see Q35). **Never** lazy-load the hero/LCP image — instead, use `fetchpriority="high"` (and optionally `<link rel="preload" as="image">`, see Q40) so the browser fetches it immediately:

   ```html
   <!-- Above-the-fold hero (LCP candidate): no loading="lazy" -->
   <img src="hero.avif" alt="Dashboard overview" width="1200" height="600" fetchpriority="high" />

   <!-- Below-the-fold image: lazy-loaded + async decoding -->
   <img src="feature.avif" alt="Analytics chart" width="800" height="450" loading="lazy" decoding="async" />
   ```

4. **Prevent layout shift with `width` and `height`** — Always set intrinsic `width` and `height` attributes. Modern browsers automatically map these attributes to an internal `aspect-ratio` before the image downloads, reserving the exact space and preventing CLS. Pair with standard responsive CSS:

   ```css
   img {
     max-width: 100%;
     height: auto;
   }
   ```

5. **Compression & Image CDNs** — Compress assets at build time (`sharp`, Squoosh) or use an image CDN (Cloudflare Images, Cloudinary, Imgix) to auto-resize and negotiate AVIF/WebP via the `Accept` header.

**Interview nuance:** `loading="lazy"`, `fetchpriority`, `width`/`height`, and `srcset` are pure declarative HTML (zero JS). Generating multi-format/multi-size variants requires either a build pipeline or an image CDN.

---

### 🟡 Q27. What is progressive enhancement vs graceful degradation?

**Answer:**
Both describe how to handle varying browser capabilities, network conditions, and assistive tech — but they start from opposite ends and build (or fall back) in opposite directions.

**Progressive Enhancement (PE)** — Start with a minimal, functional baseline (semantic HTML, working links/forms with real server round-trips) that works with *no* CSS, JS, or modern APIs. Then layer enhancements (CSS layout, JS interactivity, modern APIs) for browsers that support them.

```html
<!-- Baseline: works with JS disabled, screen readers, slow networks -->
<form action="/search" method="GET">
  <input name="q" />
  <button type="submit">Search</button>
</form>
```

```js
// Enhancement layer: intercept submit for instant results via fetch
form.addEventListener('submit', async (e) => {
  e.preventDefault();
  const query = encodeURIComponent(input.value);
  const results = await fetch(`/search?q=${query}`).then(r => r.json());
  renderResults(results); // if JS never loads, the HTML form still works
});
```

**Graceful Degradation (GD)** — Build the full-featured experience for modern browsers first, then add fallbacks so older or less-capable browsers don't break.

```js
if ('IntersectionObserver' in window) {
  // modern lazy-loading behavior
} else {
  // fallback: load all images upfront
  images.forEach(img => { img.src = img.dataset.src; });
}
```

**Core difference:** PE assumes nothing works until proven otherwise (failures fail *safely* to the baseline). GD assumes everything works and retrofits fallbacks (forgetting one fallback breaks the experience).

**CSS also supports PE via `@supports`:**
```css
.grid { display: block; }
@supports (display: grid) {
  .grid { display: grid; grid-template-columns: repeat(3, 1fr); }
}
```

**Trade-off:** PE is more resilient, accessible, and lightweight by default, making it ideal for public consumer sites. GD is often faster to ship for internal/enterprise apps where >99% of users run up-to-date browsers.

---

### 🟡 Q28. Why should you use `<button>` instead of a clickable `<div>`?

**Answer:**
A `<div>` with a `click` listener looks like a button visually but lacks everything browsers give `<button>` for free:

- **Keyboard accessibility** — `<button>` is focusable via `Tab` and activatable with both `Enter` and `Space` by default. A `<div>` requires manually adding `tabindex="0"`, `role="button"`, and `keydown` handlers for `Enter` and `Space` (plus preventing Space from scrolling the page).
- **Screen reader semantics** — `<button>` automatically announces itself as a button in the Accessibility Tree. A `<div>` is silent generic container markup.
- **Form integration** — `<button type="submit">` submits forms natively; `<button type="reset">` resets them.
- **Built-in states** — Native `disabled` attribute (blocks clicks, removes from tab order, exposes disabled state) and `:focus-visible`, `:disabled`, `:active` pseudo-classes work out of the box.

Rebuilding all of that on a `<div>` is more code, fragile, and almost always misses edge cases — there is virtually no valid reason to use a clickable `<div>`.

---

### 🟡 Q29. How does HTML form validation work?

**Answer:**
Modern browsers provide built-in client-side validation via HTML attributes backed by the **Constraint Validation API** — no JavaScript required for standard cases.

**Common validation attributes:**
- `required` — Field must have a value
- `type="email"` / `type="url"` / `type="number"` — Enforces format/type
- `min` / `max` / `step` — Numeric or date range and increments
- `minlength` / `maxlength` — Character length bounds
- `pattern` — Regular expression match (implicitly anchored to the full value)

```html
<input type="email" required>
<input type="number" min="1" max="10" step="1">
<input type="text" pattern="[A-Za-z]{3,}" minlength="3" title="At least 3 letters">
```

**How it works:** On form submit, the browser validates each control against its constraints. If any fail, submission is blocked, focus moves to the first invalid control, and a native error tooltip is shown. You can hook into this via JS (`checkValidity()`, `reportValidity()`, `setCustomValidity()`, and `element.validity`) for custom error UI (see Q30).

**Critical caveat:** Client-side validation is a **UX convenience, never a security boundary**. Anyone can bypass it with DevTools or direct HTTP requests — always re-validate on the server.

---

### 🟡 Q30. What are `enctype`, `autocomplete`, `inputmode`, `novalidate`, and `:user-invalid` in HTML forms?

**Answer:**
These form attributes and states solve common real-world UX and submission issues:

- **`enctype`** (on `<form method="POST">`) — Controls how form data is encoded:
  - `application/x-www-form-urlencoded` (default) — URL-encoded key-value pairs.
  - `multipart/form-data` — **Required** whenever a form includes `<input type="file">`.
  - `text/plain` — Rarely used (debugging only).
- **`autocomplete`** — Tells browsers and password managers what data to autofill (`name`, `email`, `new-password`, `current-password`, `one-time-code`, `cc-number`, `shipping street-address`). Huge conversion and accessibility win (WCAG 1.3.5 Identify Input Purpose).
- **`inputmode`** — Hints which virtual keyboard to show on mobile without changing validation rules (e.g., `<input type="text" inputmode="numeric" pattern="[0-9]*">` gives a number pad for ZIP codes or OTPs without `<input type="number">` quirks like scroll-wheel increments or stripping leading zeros).
- **`novalidate`** (on `<form>`) or **`formnovalidate`** (on a submit button) — Disables the browser's native validation popups so you can render custom, accessible error messages while still using the Constraint Validation API (`checkValidity()` / `reportValidity()`).
- **`:user-invalid` / `:user-valid`** (CSS) — Unlike `:invalid` (which fires immediately on page load before the user types anything), `:user-invalid` only matches **after** the user has interacted with the field or attempted to submit.

```html
<form action="/upload" method="POST" enctype="multipart/form-data" novalidate>
  <input type="text" name="otp" inputmode="numeric" autocomplete="one-time-code" required>
  <input type="file" name="avatar" accept="image/*">
  <button type="submit">Submit</button>
</form>
```

---

### 🟡 Q31. What are the major features introduced in HTML5?

**Answer:**
HTML5 (finalized in 2014, now maintained as the WHATWG HTML Living Standard) was a major shift away from plugins like Flash toward native browser capabilities:

- **Semantic elements** — `<header>`, `<nav>`, `<main>`, `<article>`, `<section>`, `<aside>`, `<footer>`, `<figure>`, `<time>`
- **Native media** — `<audio>` and `<video>` with `<source>` and `<track>` (no plugins required)
- **Graphics** — `<canvas>` (2D/WebGL raster drawing) and inline `<svg>` integration
- **Richer forms** — New input types (`email`, `date`, `number`, `range`, `color`, `tel`, `search`) and validation attributes (`required`, `pattern`, `placeholder`, `autocomplete`)
- **Client storage** — `localStorage`, `sessionStorage` (and IndexedDB alongside the platform)
- **Web platform APIs** — Web Workers (background threads), Geolocation, Drag and Drop (`draggable`), `contenteditable`, History API (`history.pushState()` / `history.replaceState()` + the `popstate` event for SPA routing), and Service Workers (which replaced the deprecated Application Cache)
- **Simpler doctype** — `<!DOCTYPE html>` replacing verbose HTML4/XHTML doctypes

---

### 🟡 Q32. What is the difference between Canvas and SVG?

**Answer:**
Both render graphics in the browser, but with fundamentally different models:

| | Canvas (`<canvas>`) | SVG (`<svg>`) |
|---|---|---|
| Type | Raster (pixel bitmap) | Vector (XML shape descriptions) |
| DOM presence | Single `<canvas>` element — drawn shapes aren't DOM nodes | Every shape (`<circle>`, `<path>`, `<rect>`) is a DOM node |
| Scaling | Pixelates when scaled up | Scales infinitely with crisp edges |
| Performance | Better for thousands of objects / high-FPS redraws (games, simulations) | Better for small-to-medium object counts; slows down with thousands of DOM nodes |
| Interactivity | Manual hit-testing in JS | Native DOM events and CSS styling per shape |
| Accessibility | Poor by default (pixels only — needs fallback content/ARIA) | Good — supports `<title>`, `<desc>`, and ARIA attributes |
| API style | Imperative JS (`ctx.fillRect(...)`) | Declarative markup, inspectable in DevTools |

**Rule of thumb:** Use **SVG** for icons, logos, UI illustrations, and interactive charts. Use **Canvas** (or WebGL) for games, particle systems, image/video manipulation, and dense real-time data visualizations.

---

### 🟡 Q33. What are `<audio>` and `<video>` used for?

**Answer:**
Native HTML elements for embedding audio and video without third-party plugins.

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
- **`controls`** — Renders native play/pause, scrub bar, volume, and fullscreen UI.
- **`autoplay` + `muted`** — Browsers block unmuted autoplay; set `muted` if autoplaying background/preview videos.
- **`playsinline`** — Prevents iOS Safari from forcing fullscreen playback on inline videos.
- **`preload`** — `none` (don't fetch until play), `metadata` (fetch duration/dimensions only — good default), or `auto`.
- **`poster`** (video only) — Placeholder image shown before playback begins.
- **`<source>`** — Fallback chain; the browser picks the first format it supports.
- **`<track>`** — Supplies WebVTT captions, subtitles, or audio descriptions (essential for WCAG accessibility).

Both expose the `HTMLMediaElement` JS API (`play()`, `pause()`, `currentTime`, events like `timeupdate`, `ended`) for custom players.

---

### 🟡 Q34. What are `<picture>` and `srcset` used for?

**Answer:**
Both implement **responsive images** — letting the browser download the most appropriate image file based on screen size, pixel density (DPR), or format support.

**1. `srcset` + `sizes` on `<img>` (resolution switching)**
Best when the *same* image is served at multiple widths:

```html
<img
  src="photo-800.jpg"
  srcset="photo-400.jpg 400w, photo-800.jpg 800w, photo-1600.jpg 1600w"
  sizes="(max-width: 600px) 100vw, 50vw"
  alt="Mountain landscape">
```

`srcset` declares each file's intrinsic width (`400w` = 400px wide). `sizes` tells the browser how wide the image will render at each breakpoint *before* CSS layout finishes. Combining `sizes` with device pixel ratio (e.g., 2x Retina), the browser picks the smallest file that stays sharp. (For fixed-size icons/avatars, you can use `1x`/`2x` density descriptors instead of `w` + `sizes`.)

**2. `<picture>` (format switching & art direction)**
Best when you need **modern formats** or **different crops** per breakpoint. The browser evaluates `<source>` elements **top to bottom** and uses the **first** one that matches, falling back to `<img>`:

```html
<picture>
  <!-- Order matters: put the smallest/newest format (AVIF) first! -->
  <source srcset="photo.avif" type="image/avif">
  <source srcset="photo.webp" type="image/webp">
  <img src="photo.jpg" alt="Mountain landscape" width="800" height="500">
</picture>
```

For **art direction** (e.g., portrait crop on mobile, landscape on desktop), add a `media` attribute to `<source>`:
```html
<picture>
  <source media="(max-width: 600px)" srcset="hero-portrait.jpg">
  <img src="hero-landscape.jpg" alt="Product showcase">
</picture>
```

---

### 🟡 Q35. What is lazy loading and how does `loading="lazy"` work?

**Answer:**
Lazy loading defers fetching off-screen images and iframes until they approach the viewport, reducing initial page weight and saving bandwidth for content the user may never scroll to.

```html
<img src="photo.jpg" alt="Description" width="800" height="500" loading="lazy">
<iframe src="https://maps.example.com/embed" title="Office map" loading="lazy"></iframe>
```

**Valid values for `loading`:**
- **`eager`** (default) — Fetch immediately, regardless of viewport position.
- **`lazy`** — Defer fetching until the element is within a browser-determined distance of the viewport (this distance adapts to connection speed — larger on slow 3G, tighter on fast Wi-Fi).

*(Note: `loading="auto"` was dropped from the spec and is not a valid value.)*

**Important caveat:** Never put `loading="lazy"` on above-the-fold images (especially the hero / LCP image) — it delays discovery and hurts Largest Contentful Paint. Also always include `width` and `height` on lazy images so the browser can reserve layout space and accurately calculate distance from the viewport.

---

### 🟡 Q36. How do you make an HTML form accessible?

**Answer:**
A practical checklist:

1. **Label every control explicitly** — Use `<label for="id">` (see Q13). Never rely on `placeholder` alone — it disappears on input and isn't a reliable accessible name.
2. **Group related controls with `<fieldset>` and `<legend>`** — Essential for radio/checkbox groups and multi-part fields (e.g., billing vs shipping address) so screen readers announce the group's context:
   ```html
   <fieldset>
     <legend>Preferred contact method</legend>
     <label><input type="radio" name="contact" value="email"> Email</label>
     <label><input type="radio" name="contact" value="phone"> Phone</label>
   </fieldset>
   ```
3. **Use semantic input types and `autocomplete`** — `type="email"`, `type="tel"`, `autocomplete="email"` improve mobile keyboards, autofill, and cognitive accessibility (see Q30).
4. **Associate errors programmatically** — Link error text with `aria-describedby`, mark invalid controls with `aria-invalid="true"`, and never rely on red color alone:
   ```html
   <label for="email">Email</label>
   <input type="email" id="email" aria-describedby="email-error" aria-invalid="true">
   <span id="email-error" role="alert">Please enter a valid email address.</span>
   ```
5. **Announce dynamic feedback** — Use an `aria-live="polite"` region (or `role="alert"` for urgent errors) for async submit errors/confirmations, and move focus to an error summary or the first invalid field on submit.
6. **Keep natural DOM/tab order** — Avoid positive `tabindex` values.
7. **Adequate target size** — Pair checkboxes/radios with clickable labels; WCAG 2.2 AA (SC 2.5.8) requires at least **24×24 CSS px** (with 44×44 px recommended at AAA / mobile touch guidelines).

---

### 🟡 Q37. How do you make a website keyboard accessible?

**Answer:**
Many users (motor impairments, screen reader users, power users) navigate entirely without a mouse. Core requirements:

1. **Make all interactive controls reachable via `Tab`** — Prefer native elements (`<button>`, `<a href>`, `<input>`, `<select>`). Custom widgets need `tabindex="0"`.
2. **Keep a logical focus order** — Match visual reading order in the DOM. Never use `tabindex > 0` (it breaks natural order). Only use `tabindex="0"` (join natural tab order) or `tabindex="-1"` (programmatically focusable via `.focus()`, skipped by `Tab`).
3. **Preserve visible focus indicators** — Never write `outline: none` without a clear custom replacement. Use `:focus-visible` to show focus rings for keyboard users without showing them on mouse clicks (see [CSS.md](CSS.md) Q41):
   ```css
   button:focus-visible {
     outline: 2px solid #005fcc;
     outline-offset: 2px;
   }
   ```
4. **Support full keyboard interaction** — `Enter`/`Space` for buttons, `Escape` to close modals/popovers/dropdowns, arrow keys for composite widgets (tabs, menus, radio groups).
5. **Provide skip links** — Let keyboard users bypass repetitive headers:
   ```html
   <a href="#main" class="skip-link">Skip to main content</a>
   <main id="main" tabindex="-1">...</main>
   ```
6. **Manage focus on dynamic changes** — When a modal opens, move focus into it and trap focus inside (native `<dialog>.showModal()` handles this automatically — see Q39); when it closes, return focus to the trigger. On SPA route transitions, move focus to the new page's main heading or announce the route change.
7. **No keyboard traps** — Users must always be able to exit any widget via `Tab` or `Escape`.

**Real-world test:** Unplug your mouse and complete every core user flow using only `Tab`, `Shift+Tab`, `Enter`, `Space`, arrow keys, and `Escape`.

---

### 🟡 Q38. What is the difference between `innerHTML`, `textContent`, and `innerText`?

**Answer:**
All three read or write an element's content, but they differ in HTML parsing, CSS awareness, performance, and XSS risk.

**`innerHTML`**
- Gets/sets an **HTML string** — parses tags into live DOM nodes.
- **Performance:** Expensive on writes (re-parses HTML, destroys/recreates child nodes and their event listeners).
- **XSS risk:** Inserting unsanitized user input is a classic XSS vector. Note an important spec detail: **HTML5 prevents `<script>` tags inserted via `innerHTML` from executing**, *but* inline event-handler attributes **do** execute immediately:
  ```js
  // Dangerous with untrusted input:
  el.innerHTML = '<img src="x" onerror="stealSession()">'; // EXECUTES!
  ```
  Always sanitize untrusted HTML (e.g., with DOMPurify) or use `textContent`.

**`textContent`**
- Gets/sets **raw text** — no HTML parsing at all, so it's immune to HTML-injection XSS.
- **Ignores CSS:** Returns text of all descendants, including `display: none` elements, `<style>`, and `<script>` tags, without respecting CSS `text-transform` or line breaks.
- **Fastest:** Doesn't trigger style/layout recalculation on reads. **Best default** for plain text.

**`innerText`**
- Also does not parse HTML, but is **layout/CSS-aware** — returns roughly what a user visually sees (skips `display: none`, applies `text-transform`, inserts newlines for `<br>` and block boundaries).
- **Triggers a reflow on read:** Because it needs computed layout/visibility, reading `innerText` forces a synchronous layout calculation — avoid it inside loops.

| Goal | Best Choice |
|---|---|
| Insert or read plain text (especially user input) | `textContent` (safest, fastest) |
| Insert trusted or sanitized HTML markup | `innerHTML` (sanitize untrusted input with DOMPurify) |
| Read only visibly rendered text as displayed | `innerText` (aware of reflow cost) |

---

### 🟡 Q39. What are `<dialog>`, the Popover API (`popover`), `<details>`/`<summary>`, and `inert`?

**Answer:**
Modern HTML provides native, accessible primitives for UI patterns that previously required heavy JS libraries:

**1. `<dialog>` (modals and non-modal dialogs)**
- `.showModal()` opens it in the **top layer** (above all `z-index` stacking contexts), renders a `::backdrop` pseudo-element, automatically **traps focus** inside, makes the background inert, and closes on `Escape`.
- `.show()` opens a non-modal dialog.
- `<form method="dialog">` closes the dialog on submit without making a network request and sets `dialog.returnValue`.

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
Declarative top-layer UI for tooltips, dropdowns, and toast notifications — **zero JS needed**:
```html
<button popovertarget="menu">Options</button>
<div id="menu" popover>Menu items...</div>
```
- `popover="auto"` (default) supports **light dismiss** (clicking outside or pressing `Escape` closes it) and auto-closes other open auto popovers.
- `popover="manual"` stays open until explicitly closed.
- Unlike `<dialog>.showModal()`, popovers are **non-modal** (they don't block the rest of the page).

**3. `<details>` & `<summary>` (native disclosure / accordion)**
```html
<details name="faq">
  <summary>How does shipping work?</summary>
  <p>Orders ship within 2 business days.</p>
</details>
```
Works with zero JS, full keyboard/screen-reader support, and adding the same `name` attribute to sibling `<details>` creates an **exclusive accordion** (only one open at a time).

**4. `inert` attribute**
A boolean attribute that makes an element and its entire subtree non-interactive: unclickable, unfocusable via `Tab`, and hidden from assistive technologies. Ideal for disabling background content behind custom drawers or overlays.

---

### 🟡 Q40. What are resource hints (`preload`, `prefetch`, `preconnect`, `dns-prefetch`, `modulepreload`) and `fetchpriority`?

**Answer:**
Resource hints tell the browser's preload scanner about important connections and assets earlier than normal HTML/CSS parsing would discover them.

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

**`fetchpriority` attribute** (`"high"`, `"low"`, `"auto"`)
Fine-tunes the browser's internal download priority on `<img>`, `<link>`, `<script>`, and `fetch()`:
- `fetchpriority="high"` on the LCP hero `<img>` boosts it ahead of other images.
- `fetchpriority="low"` on below-the-fold carousel slides or non-critical scripts keeps them out of the way.

**Caveat:** Overusing `preload` or `preconnect` (more than ~4–6 origins) backfires by competing for bandwidth and delaying truly critical assets.

---

### 🟡 Q41. What are the key HTML security features (XSS, CSP, `<iframe sandbox>`, SRI, `crossorigin`)?

**Answer:**
Several security defenses live directly in HTML markup and headers:

1. **XSS prevention** — Escape untrusted data before rendering into HTML, prefer `textContent` over `innerHTML` (see Q38), and sanitize rich HTML with a vetted library (e.g., DOMPurify).
2. **Content Security Policy (CSP)** — Delivered via HTTP header (preferred) or `<meta http-equiv="Content-Security-Policy">`. Restricts which origins can load scripts, styles, images, and frames, and blocks inline scripts unless a matching `nonce` or hash is present — the strongest defense-in-depth against XSS.
3. **`<iframe sandbox>`** — Strips privileges from embedded third-party content (blocks scripts, form submission, popups, and puts it in a unique opaque origin). Opt back in only to what's needed:
   ```html
   <iframe src="https://widget.example.com" sandbox="allow-scripts allow-forms" title="Widget"></iframe>
   ```
   *(Never combine `allow-scripts` and `allow-same-origin` on untrusted same-origin frames — the iframe can remove its own `sandbox` attribute.)*
   To prevent *your* site from being clickjacked in someone else's iframe, set the `CSP frame-ancestors` directive (modern replacement for `X-Frame-Options`).
4. **Subresource Integrity (SRI)** — Ensures a third-party CDN script/stylesheet hasn't been tampered with by checking its cryptographic hash:
   ```html
   <script
     src="https://cdn.example.com/lib.js"
     integrity="sha384-oqVuAfXRKap7fdgcCY5uykM6+R9GqQ8K/uxy9rx7HNQlGYl1kPzQho1wx4JwY8wC"
     crossorigin="anonymous"></script>
   ```
5. **`crossorigin` attribute** (`"anonymous"` or `"use-credentials"`) — Enables CORS on `<script>`, `<link>`, `<img>`, and `<video>` requests. Required for SRI, for preloading fonts, for drawing cross-origin images onto `<canvas>` without tainting it, and for getting detailed JS error stacks instead of `"Script error."`.

---

### 🟡 Q42. What is the difference between HTML attributes and DOM properties?

**Answer:**
- **HTML attributes** live in the **HTML markup** (serialized strings). They initialize the element when the HTML is parsed. Read/written via `el.getAttribute()` / `el.setAttribute()`.
- **DOM properties** live on the **JavaScript DOM node object** in memory. They can be any JS type (booleans, numbers, objects, functions) and represent the element's **live state**.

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

**Other important differences:**
- **Boolean attributes** (`disabled`, `checked`, `hidden`, `required`): In HTML, mere *presence* means true — `<input disabled="false">` is **still disabled**! In JS, `input.disabled = false` actually enables it and removes the attribute.
- **Name mapping:** Some attributes map to differently named properties (`class` → `className`, `for` → `htmlFor`, `readonly` → `readOnly`).
- **URL resolution:** `a.getAttribute('href')` returns `"/about"`, while `a.href` returns the resolved absolute URL `"https://example.com/about"`.

---

### 🟡 Q43. How do you handle internationalization (`lang`, `dir="rtl"`, `hreflang`) in HTML?

**Answer:**
HTML provides built-in hooks for multilingual and right-to-left (RTL) sites like Arabic or Hebrew:

1. **`lang` attribute** — Always declare the document language on `<html lang="en">` (or `ar`, `ar-EG`, `fr`).
   - Tells screen readers which voice and pronunciation rules to use (critical for accessibility — WCAG 3.1.1).
   - Enables correct CSS hyphenation, quotation marks, and spell-checking.
   - Use `lang` on inline elements whenever the language switches mid-page (WCAG 3.1.2): `<p>The Arabic word <span lang="ar" dir="rtl">مرحبا</span> means hello.</p>`.
2. **`dir` attribute (`ltr`, `rtl`, `auto`)** — Sets text and layout direction on `<html>` (e.g., `<html lang="ar" dir="rtl">`) or on specific elements.
   - Use `dir="auto"` on user-generated content (comments, chat messages) so the browser detects direction from the first strong directional character.
   - Wrap mixed-direction inline snippets in `<bdi>` (Bidirectional Isolate) so punctuation or numbers don't scramble neighboring text.
   - Pair with CSS logical properties (`margin-inline-start`, `padding-block`) instead of physical `left`/`right` (see [CSS.md](CSS.md) Q23).
3. **`hreflang` (SEO)** — Tells search engines which localized URLs correspond to each other:
   ```html
   <link rel="alternate" hreflang="en" href="https://example.com/en/page">
   <link rel="alternate" hreflang="ar" href="https://example.com/ar/page">
   <link rel="alternate" hreflang="x-default" href="https://example.com/en/page">
   ```

---

### 🔴 Q44. How does the browser parse and render HTML? Explain the critical rendering path.

**Answer:**
The **Critical Rendering Path (CRP)** is the sequence of steps the browser takes to convert HTML, CSS, and JS into pixels on screen.

1. **Bytes → Characters** — Raw network bytes are decoded using `<meta charset>` (e.g., UTF-8) or the HTTP `Content-Type` header.
2. **Characters → Tokens** — The HTML5 tokenizer breaks characters into start/end tags, attributes, text, and comments, with spec-defined error recovery for malformed HTML.
3. **Tokens → Nodes → DOM** — Tokens become DOM nodes in a tree. In parallel, a **preload scanner** peeks ahead in the HTML to speculatively fetch `<link>`, `<script>`, and `<img>` assets — which is why declaring critical resources in HTML (not injecting them late via JS) speeds up loading.
4. **CSS → CSSOM** — Parsed into the CSS Object Model. CSS is **render-blocking**: the browser waits for the CSSOM before painting so it doesn't flash unstyled content (FOUC).
5. **JS execution — bidirectional blocking:**
   - Classic `<script>` tags are **parser-blocking** because scripts can mutate the DOM (`async`/`defer` avoid this — see Q24).
   - Scripts are also **blocked by pending CSSOM**: if a `<script>` appears after a `<link rel="stylesheet">`, the browser waits for the CSSOM before running the script in case it reads computed styles.
6. **DOM + CSSOM → Render Tree** — Includes only visible nodes (`display: none`, `<head>`, `<script>` are omitted; `visibility: hidden` *is* included because it still reserves space).
7. **Layout (Reflow)** — Computes exact geometry (position and size) for every node in the render tree. Reading layout metrics (`offsetHeight`, `getBoundingClientRect()`) immediately after DOM writes in a loop causes **forced synchronous layout / layout thrashing**.
8. **Paint** — The main thread records **paint commands (display lists)** for text, colors, borders, and shadows into paint layers. Separate **raster/GPU threads** then rasterize those layers into pixel bitmaps (tiles).
9. **Composite** — The compositor thread merges rasterized layers on the GPU into the final screen frame. Animating `transform` and `opacity` runs solely in this stage (skipping Layout and Paint), which is why they stay smooth at 60–120fps.

**Interview signal:** Know the *minimum* stages triggered by a change:
- `width` / `top` / `font-size` → Layout + Paint + Composite
- `color` / `background-color` / `box-shadow` → Paint + Composite
- `transform` / `opacity` → Composite only

*(See [CSS.md](CSS.md) Q29 for a deeper dive on Layout/Paint/Composite, and Q46 below for how to optimize each CRP bottleneck.)*

---

### 🔴 Q45. What are Web Components (including Declarative Shadow DOM and `ElementInternals`)?

**Answer:**
Web Components are browser-native APIs for building reusable, framework-agnostic custom HTML elements with encapsulated DOM and styles.

**Three core specifications:**

1. **Custom Elements** — Register a tag name (must contain a hyphen) backed by a JS class:
   ```js
   class UserCard extends HTMLElement {
     static get observedAttributes() { return ['name']; }

     constructor() {
       super();
       // Always attach Shadow DOM in constructor(), NOT connectedCallback()
       // (connectedCallback runs again whenever an element is moved, and a second attachShadow() throws)
       this.attachShadow({ mode: 'open' });
     }

     connectedCallback() { this.render(); }
     disconnectedCallback() { /* clean up listeners/timers */ }
     attributeChangedCallback() { this.render(); }

     render() {
       const p = document.createElement('p');
       p.textContent = `Hello, ${this.getAttribute('name') ?? 'Guest'}`;
       this.shadowRoot.replaceChildren(p);
     }
   }
   customElements.define('user-card', UserCard);
   ```

2. **Shadow DOM** — Attaches an encapsulated DOM subtree (`mode: 'open'` is accessible via `el.shadowRoot`; `'closed'` hides it). Component styles don't leak out, and page styles don't leak in (except inherited properties like `color`/`font-family` and CSS custom properties). *(See [CSS.md](CSS.md) Q45 for how Shadow DOM compares to CSS Modules and CSS-in-JS.)*

3. **HTML Templates & Slots** — `<template>` holds inert markup (parsed, not rendered until cloned via `tpl.content.cloneNode(true)`). `<slot>` projects light-DOM children into the shadow tree:
   ```html
   <template id="card-tpl">
     <style>p { color: navy; }</style>
     <p><slot name="username">Guest</slot></p>
   </template>
   ```

**Modern additions worth knowing in senior interviews:**
- **Declarative Shadow DOM (DSD)** — Solves the classic SSR gap by letting servers stream Shadow DOM in pure HTML with zero JS needed for initial paint:
  ```html
  <user-card>
    <template shadowrootmode="open">
      <style>p { color: navy; }</style>
      <p>Hello, Alice</p>
    </template>
  </user-card>
  ```
- **Form-Associated Custom Elements (`ElementInternals`)** — Setting `static formAssociated = true` and calling `this.attachInternals()` lets a custom element participate natively in `<form>` submission, validation (`setValidity()`), `FormData`, and ARIA defaults.

**Trade-offs & Angular integration:** Web Components excel for cross-framework design systems (e.g., Shoelace, Ionic), though they lack built-in reactive state (many teams layer a tiny helper like Lit on top). Angular components aren't Web Components by default, but `@angular/elements` (`createCustomElement()`) wraps an Angular component so it can be embedded in any HTML page or framework.

---

### 🔴 Q46. How can you optimize HTML page performance?

**Answer:**
HTML performance optimization directly targets the **Core Web Vitals** — **LCP** (Largest Contentful Paint), **INP** (Interaction to Next Paint), and **CLS** (Cumulative Layout Shift) — along with supporting metrics like **FCP** (First Contentful Paint) and **TTFB** (Time to First Byte).

**1. Unblock the Critical Rendering Path (LCP & FCP)**
- Use `defer` or `async` on `<script>` tags so HTML parsing isn't blocked (see Q24).
- Inline **critical above-the-fold CSS** and defer non-critical stylesheets (see [CSS.md](CSS.md) Q44).
- Use resource hints (`preconnect`, `preload`, `fetchpriority="high"`) for the LCP image and critical fonts (see Q40).

**2. Optimize media and asset weight**
- Serve AVIF/WebP via `<picture>`, responsive sizes via `srcset`/`sizes`, and `loading="lazy"` on below-the-fold images/iframes only (see Q26, Q34, Q35).
- Minify HTML/CSS/JS, enable Brotli/gzip compression, set long-lived immutable cache headers on hashed assets, and serve from a CDN.

**3. Prevent layout shifts (CLS)**
- Always declare `width` and `height` (or CSS `aspect-ratio`) on images, videos, embeds, and ad slots.
- Avoid injecting banners or dynamic content above existing content after load; use `font-display: swap` (with size-adjusted fallback fonts) to avoid invisible text or jarring font swaps.

**4. Keep the DOM lean & main thread responsive (INP)**
- Avoid excessively deep/large DOM trees (Lighthouse flags >1,400 nodes) — huge DOMs slow style recalculation and layout.
- Use `content-visibility: auto` on off-screen sections to skip rendering work until scrolled near.
- Batch DOM reads and writes to avoid layout thrashing, and animate only `transform`/`opacity` (see Q44).

**Always measure first:** Use Chrome DevTools Performance panel, Lighthouse, and real-user monitoring (RUM / CrUX) to identify whether TTFB, LCP, INP, or CLS is the actual bottleneck.

---

### 🔴 Q47. What is ARIA and when should you use it?

**Answer:**
ARIA (Accessible Rich Internet Applications) is a specification of HTML attributes that add semantics — **roles**, **properties**, and **states** — to elements for assistive technologies when native HTML lacks a suitable control.

**Three categories:**
- **Roles** — What an element is (`role="tablist"`, `role="tab"`, `role="dialog"`, `role="alert"`).
- **Properties** — Structural relationships or labels (`aria-label`, `aria-labelledby`, `aria-describedby`, `aria-controls`, `aria-haspopup`).
- **States** — Dynamic conditions updated by JS (`aria-expanded`, `aria-selected`, `aria-checked`, `aria-invalid`, `aria-hidden`).

```html
<button type="button" aria-expanded="false" aria-controls="dropdown-list">
  Filter results
</button>
<ul id="dropdown-list" hidden>...</ul>
```

**When to use ARIA:**
1. **Custom composite widgets** with no native HTML equivalent (tabs, comboboxes, tree views, custom menus) — following the WAI-ARIA Authoring Practices Guide (APG).
2. **Augmenting native HTML** where needed:
   - `aria-label` on icon-only buttons (`<button aria-label="Close">×</button>`)
   - `aria-describedby` to link inputs to error/hint text (see Q36)
   - `aria-live="polite"` / `"assertive"` to announce dynamic status updates
   - `aria-hidden="true"` to hide purely decorative icons from screen readers (never put `aria-hidden="true"` on focusable elements!)

**The First Rule of ARIA:** If a native HTML element or attribute already provides the semantics and behavior you need, use it instead of bolting ARIA onto a `<div>` (see Q48).

---

### 🔴 Q48. What is the difference between semantic HTML and ARIA?

**Answer:**
They both populate the Accessibility Tree (see Q49), but semantic HTML provides **meaning and behavior**, while ARIA only modifies **announcements**.

| | Semantic HTML | ARIA |
|---|---|---|
| What it provides | Native role + built-in keyboard, focus, and state behavior | Role/state/property metadata exposed to assistive tech only |
| Behavior included? | **Yes** — Tab focus, Enter/Space, form submission, disabled state | **No** — you must wire up `tabindex`, keyboard handlers, and state updates in JS |
| Failure mode | Hard to get wrong; universally supported | Easy to misuse — broken ARIA actively harms assistive-tech users |

For example, `<button>` works for keyboard and screen reader users out of the box, whereas `<div role="button">` only *sounds* like a button unless you reimplement all keyboard and focus behavior yourself (see Q28).

**Golden rule:** **"No ARIA is better than bad ARIA."** Start with semantic HTML; use ARIA only to bridge genuine gaps (custom widgets, dynamic `aria-live` updates, programmatic labels/descriptions) and always pair ARIA roles with matching keyboard behavior.

---

### 🔴 Q49. What is the Accessibility Tree and how does accessible name computation work?

**Answer:**
Alongside the DOM and Render Tree, the browser builds a parallel **Accessibility Tree** — a stripped-down representation of the page containing only semantically meaningful nodes, each with a **role** (e.g., `button`, `link`, `heading`), **name** (e.g., `"Submit"`), **description**, and **states** (`expanded`, `disabled`, `checked`). Screen readers, voice control, and braille displays talk to this tree via OS accessibility APIs, not directly to the DOM.

- Non-semantic elements (`<div>`, `<span>`) and hidden elements (`display: none`, `visibility: hidden`, `hidden`, `aria-hidden="true"`) are omitted from the Accessibility Tree.

**Accessible Name Computation (simplified priority order, highest → lowest):**
When a browser determines *what* a screen reader announces for an element, it follows the W3C **AccName** algorithm:
1. **`aria-labelledby`** (overrides everything else, even if the referenced node is `display: none`)
2. **`aria-label`**
3. **Native HTML labeling** — `<label for>`, `alt` on `<img>`, `<caption>` on `<table>`, `<legend>` on `<fieldset>`, `value` on `<input type="submit">`
4. **Element's text content** (e.g., text inside `<button>` or `<a>`)
5. **Fallback attributes** — `title` or `placeholder` (lowest priority; unreliable as a primary label)

**Common bug:** Putting `aria-label="Close"` on a button that also has visible text `"Save"` causes screen readers to announce `"Close"` instead of `"Save"` — breaking WCAG 2.5.3 (Label in Name) for voice-control users. Always inspect computed names in Chrome DevTools' **Accessibility pane**.

---

### 🔴 Q50. How do SSR, CSR, streaming HTML, and hydration differ from an HTML delivery perspective?

**Answer:**
How HTML arrives from the server directly shapes TTFB, FCP, LCP, SEO, and interactivity:

| Strategy | What the server sends | Pros | Trade-offs |
|---|---|---|---|
| **CSR** (Client-Side Rendering) | Minimal HTML shell (`<div id="root"></div>`) + JS bundle | Cheap static hosting, fast subsequent navigations | Blank screen until JS downloads/runs; slower FCP/LCP; preload scanner can't discover images/text early |
| **SSR** (Server-Side Rendering) | Full HTML document rendered per request + JS for hydration | Immediate FCP/LCP, works for all crawlers & preload scanner | Slower TTFB (server must finish all data fetches before sending HTML); server compute cost |
| **SSG / ISR** (Static / Incremental) | Pre-built HTML files served from CDN | Fastest TTFB + FCP/LCP | Stale data until rebuild/revalidation; not suited for highly personalized pages |
| **Streaming SSR** | Sends `<head>` and shell immediately in chunks (`Transfer-Encoding: chunked`), streaming slow sections as data resolves | Fast TTFB **and** fast FCP; browser starts parsing CSS/fonts immediately | Requires framework/runtime support; careful error/status-code handling once headers flush |

**Hydration:** After SSR/streaming HTML renders visually in the browser, the client JS attaches event listeners and reconstructs component state onto the existing DOM nodes. Until hydration finishes, the page can look ready while clicks do nothing (hurting **INP**). Modern patterns like **selective/progressive hydration**, **Islands Architecture** (Astro), and **resumability** (Qwik) minimize how much JS needs to hydrate upfront.

---
