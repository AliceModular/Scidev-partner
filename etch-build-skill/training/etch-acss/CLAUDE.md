# Etch + Automatic CSS Training — Claude Code Instructions

This project contains training material for building WordPress websites with Etch (page builder) and Automatic CSS (CSS framework). When working in this directory, follow all instructions below. When building Etch pages via the Etch Connector, these rules are absolute.

---

## Project Context

- **Builder:** Etch (etchwp.com) — custom Gutenberg block-based page builder
- **CSS Framework:** Automatic CSS (automaticcss.com) — generates CSS variables and utility classes
- **Design Tool:** paper.design — visual design with node reference IDs
- **AI Bridge:** Etch Connector (`npx @digital-gravy/etch-connector serve`) — JS eval bridge to live Etch builder

### Key Reference Files in This Repo

| File/Folder | Purpose |
| --- | --- |
| `upstream/CLAUDE.md` | Sync manifest — check this first; pull if last_synced > 7 days |
| `upstream/acss-docs/docs/` | Official ACSS v4 docs (git clone, live source of truth) |
| `upstream/etch-docs/docs/docs/` | Official Etch docs with authoritative TS interfaces (git clone) |
| `reference/acss-complete-reference.md` | Generated from live framework.json — verify class/var existence here |
| `reference/etchwp-automatic.css` | Live ACSS CSS from etchwp.com |
| `reference/gearyco-automatic.css` | Live ACSS CSS from geary.co |
| `training/01-philosophy-and-methodology.md` | Core philosophy: content-first, semantic HTML, ACSS-first |
| `training/02-acss-design-system.md` | Curated ACSS variables and utility classes + corrections |
| `training/03-etch-block-structure.md` | Curated block structure reference + corrections |
| `training/04-etch-public-api.md` | Curated API reference + verified corrections |
| `training/05-paper-to-etch-workflow.md` | Full paper.design → Etch workflow |

**Deleted:** `docs/` folder (scraped static docs) — superseded by `upstream/` git clones. Do not reference it.

**Ignore:** `upstream/acss-docs/versioned_docs/` — ACSS V3, pre-Etch era, treat as non-existent.

---

## Non-Negotiable CSS Rules

**Always use ACSS custom properties. Never use raw values.**

```css
/* CORRECT — color vars have NO 'color-' prefix */
padding-block: var(--space-xl);
gap: var(--space-m);
font-size: var(--text-l);
color: var(--primary);
border-radius: var(--radius-m);
background: var(--primary);

/* WRONG — never do this */
padding-block: 64px;
gap: 24px;
font-size: 18px;
color: #2563eb;          /* raw hex */
color: var(--color-primary);  /* the 'color-' prefix does not exist */
border-radius: 8px;
background: #1e40af;
```

> **Scale caveat:** the default ACSS spacing/type scale is `xs, s, m, l, xl, xxl`. Extended sizes (`2xs`, `3xs`, `2xl`, `3xl`, …) exist only if enabled per site — verify against `acss-summary.md` / `reference/acss-complete-reference.md` before using (an ungenerated `var(--space-2xl)` resolves to nothing).

**Always use ACSS grid variables:**

```css
/* CORRECT */
grid-template-columns: var(--grid-3);

/* WRONG */
grid-template-columns: repeat(3, 1fr);
```

**Use the 4 contextual bg classes for auto-foreground; they handle color relationships:**

```html
<!-- CORRECT: contextual bg classes flip ALL foreground colors automatically -->
<section class="section bg--ultra-dark">   <!-- bg--dark / bg--ultra-dark / bg--light / bg--ultra-light -->

<!-- bg--primary etc. set the BACKGROUND ONLY — no auto-foreground -->
<!-- WRONG: manually setting both bg and text, or relying on a CSS var for the relationship -->
<section style="background: #1e40af; color: white;">
```

---

## Non-Negotiable HTML Rules

**Use semantic elements — never default to `<div>`:**

- Page section → `<section>`
- Article/card content → `<article>`
- Navigation → `<nav>`
- Sidebar content → `<aside>`
- Page header → `<header>`
- Page footer → `<footer>`
- Figure with caption → `<figure>` + `<figcaption>`
- Definition lists → `<dl>`, `<dt>`, `<dd>`

**Every page section uses the section → container pattern. Do NOT add `.section` or `.container` classes — Etch defaults handle padding and max-width automatically. Only add classes when you need to modify the defaults.**

```html
<!-- No extra classes needed — Etch defaults apply -->
<section>
  <div>
    <!-- content here -->
  </div>
</section>

<!-- Add ACSS modifier classes when needed -->
<section class="bg--ultra-dark">
  <div>
    <!-- content here -->
  </div>
</section>

<!-- Add descriptive class when section needs custom CSS — NOT .section -->
<section class="hero">
  <div>
    <!-- content here -->
  </div>
</section>
```

**Section headings use the section-intro pattern:**

```html
<div class="section-intro">
  <h2>Section Heading</h2>
  <p>Optional supporting text</p>
</div>
```

**One `<h1>` per page. Never skip heading levels.**

---

## Non-Negotiable Etch Block Rules

**For Etch API calls:**

1. Reference existing components (`etch/component`) instead of rebuilding structures
2. Store CSS in the styles system — never use `style=""` attributes
3. Use BEM naming for custom classes: `.card__title`, `.hero--dark`
4. Always write grid CSS as `display: grid; grid-template-columns: var(--grid-N);`
5. Always call `await etch.saveAsync()` after block/style mutations

**Block creation template for a standard section:**

```js
// No .section or .container class — Etch defaults handle padding and max-width.
// Only add classes when modifying defaults: bg--*, section--xl, or a descriptive custom class.
const sectionId = etch.blocks.create({
  type: "etch/element",
  version: 1,
  context: { name: "Section Name" },
  children: [],
  tag: "section",
  attributes: {}  // e.g. { class: "bg--ultra-dark" } or { class: "hero" } if needed
});

const containerId = etch.blocks.create(
  { type: "etch/element", version: 1, context: {}, children: [], tag: "div", attributes: {} },
  sectionId
);

await etch.saveAsync();
```

---

## Responsive Design Rules

1. **Intrinsic first** — prefer `clamp()`, `auto-fit`, `minmax()` over breakpoints
2. **Container queries** — for component-level responsiveness
3. **ACSS fluid tokens** — spacing and type already scale via clamp
4. **Media queries** — only for viewport-level decisions (nav hamburger, full-page layout shifts)
5. **Mobile-first** — when writing media queries, use `min-width`

---

## Etch Connector Usage

When the user says to build something or references paper.design:

1. Verify connector is active — user must have run `npx @digital-gravy/etch-connector serve` in this chat
2. List available components: `etch.components.list()` (SYNC — returns `[{ id, name, key, properties }]`)
3. Read current page: `etch.blocks.getTree()`
4. Build blocks using `etch.blocks.create()` — `etch/element` for every HTML tag, `etch/text` for plain text inside
5. Add CSS via `etch.styles.create(selector, css)` (POSITIONAL args, not an object; string concat not backticks)
6. Persist: `await etch.saveAsync()`

**Always check for existing components before building custom structures.**

---

## Training Document Usage

When building an Etch page, read in this order if context is needed:

1. `training/01-philosophy-and-methodology.md` — semantic approach, ACSS-first
2. `training/02-acss-design-system.md` — variable and class reference
3. `training/03-etch-block-structure.md` — block JSON structure
4. `training/04-etch-public-api.md` — JS API reference
5. `training/05-paper-to-etch-workflow.md` — full workflow

The `docs/etch/` and `docs/acss/` directories contain scraped official documentation — use these for specific feature lookups.
