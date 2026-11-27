# Philosophy & Methodology: Etch + Automatic CSS

Last Updated: 2026-06-25

## Core Principle: Content-First, Semantic-First

Kevin Geary's approach (which Etch and ACSS embody) is **content-first, not design-first**. This means:

1. Identify the content and its semantic meaning before deciding on markup or styling
2. Choose the correct HTML element for what the content IS (not what it looks like)
3. Apply ACSS utility classes and custom properties — never raw values
4. Add custom CSS only when ACSS doesn't cover the need

**Never start with a `div` by default.** Ask: "What is this content?" then pick the right element:
- A page region → `<section>`, `<main>`, `<aside>`, `<header>`, `<footer>`
- An article/card → `<article>`
- Navigation → `<nav>`
- A figure with caption → `<figure>` + `<figcaption>`
- A standalone piece of content → `<div>` (last resort when no semantic element fits)

## The No-Div-Soup Rule

```html
<!-- WRONG: div soup -->
<div class="section">
  <div class="container">
    <div class="header">
      <div class="title">Heading</div>
    </div>
  </div>
</div>

<!-- RIGHT: semantic HTML -->
<section class="section">
  <div class="container">
    <h2 class="section__title">Heading</h2>
  </div>
</section>
```

## ACSS-First CSS Approach

Always reach for ACSS variables and utility classes first. Only write custom CSS when:
- The design requires something ACSS doesn't provide
- You're customizing a specific component that needs scoped styles

### Variable Hierarchy (in order of preference)

1. **ACSS custom properties** — `var(--space-m)`, `var(--text-l)`, `var(--primary)` (NO `color-` prefix)
2. **ACSS utility classes** — `grid--3`, `bg--dark`, `text--primary`
3. **Custom CSS using ACSS variables** — write CSS but still reference `var(--space-m)`
4. **Raw values** — almost never; only for truly one-off, non-repeating values

```css
/* WRONG */
.hero {
  padding: 64px 32px;
  font-size: 18px;
  color: #2563eb;
}

/* RIGHT — color vars have NO 'color-' prefix */
.hero {
  padding: var(--space-xl) var(--space-m);
  font-size: var(--text-m);
  color: var(--primary);
}
```

## Responsive Design Philosophy

Etch + ACSS favor **intrinsic responsiveness** over breakpoint-heavy layouts.

**Preferred (in order):**
1. **Intrinsic CSS** — `clamp()`, `minmax()`, `fit-content()`, `auto-fill`/`auto-fit` — things that adapt without breakpoints
2. **Container queries** — component-level responsiveness (`@container`)
3. **ACSS fluid values** — spacing, type, and grid tokens already scale via `clamp()`
4. **Media queries** — only for truly viewport-level decisions (e.g., nav collapsing to hamburger)

```css
/* WRONG: breakpoint-heavy */
.grid {
  grid-template-columns: 1fr;
}
@media (min-width: 768px) {
  .grid { grid-template-columns: repeat(2, 1fr); }
}
@media (min-width: 1024px) {
  .grid { grid-template-columns: repeat(3, 1fr); }
}

/* RIGHT: intrinsic */
.grid {
  grid-template-columns: repeat(auto-fit, minmax(min(300px, 100%), 1fr));
}

/* OR: use ACSS grid token */
.grid {
  grid-template-columns: var(--grid-3);
}
```

## Mobile-First When You Do Use Breakpoints

When breakpoints are required, write mobile-first CSS (min-width queries):

```css
/* Mobile first */
.nav__list {
  display: none;
}
@media (min-width: 768px) {
  .nav__list { display: flex; }
}
```

## Naming Convention: BEM-ish

Use BEM-like naming for custom classes:

- Block: `.card`
- Element: `.card__title`, `.card__image`, `.card__body`
- Modifier: `.card--featured`, `.card--dark`

Never use deeply nested class names like `.card__body__text__link` — flatten to `.card__link`.

## Heading Hierarchy Rules

- One `<h1>` per page (the page title / main topic)
- `<h2>` for major sections
- `<h3>` for subsections within `<h2>` regions
- Never skip levels (no jumping from `<h1>` to `<h3>`)
- Never use headings for visual sizing — if it needs to look like an `<h3>` but isn't semantically an `<h3>`, use a `<p>` or `<span>` with ACSS typography classes

## Section Structure Pattern

Every section in Etch follows this fundamental pattern:

```html
<section class="section [optional-modifier]">
  <div class="container">
    <!-- Section intro (optional) -->
    <div class="section-intro">
      <h2>Section Heading</h2>
      <p>Supporting copy</p>
    </div>
    <!-- Section content -->
    <div class="section__content">
      <!-- content here -->
    </div>
  </div>
</section>
```

The `.section` class and `.container` class are provided by ACSS. Never hardcode widths or padding on sections — use ACSS variables.

## Color System Rules

ACSS provides a semantic color system. Use these, not raw hex/rgb values (NO `color-` prefix):

- `var(--primary)` — primary brand color
- `var(--secondary)`, `var(--tertiary)`, `var(--accent)` — additional brand colors
- `var(--base)` — base/neutral color (often the body background)
- `var(--neutral)` — neutral color
- Variants: `-light`, `-semi-light`, `-dark`, `-semi-dark`, `-ultra-light`, `-ultra-dark`, `-hover`

**Only the 4 contextual background classes** automatically set foreground colors (text, headings, links, buttons) via the **Automatic Color Relationships** system:

- `bg--dark` / `bg--ultra-dark` → light foreground
- `bg--light` / `bg--ultra-light` → dark foreground

You MUST use one of these CSS classes — not a CSS variable — for the auto-foreground behavior. `background: var(--base)` sets the background but does NOT flip foreground colors; `class="bg--ultra-dark"` does. Color-specific classes (`bg--primary`, `bg--tertiary`, …) set the background only.

ACSS also recommends assigning colors by *context* (`bg--dark`, `text--light`) over scattering brand-color classes (`bg--primary`, `text--accent`) — the context classes carry the relationship system.

## Performance Rules

- Self-host fonts (ACSS handles this — never load from Google Fonts CDN)
- Lazy-load below-fold images (`loading="lazy"`)
- Minimize third-party scripts
- Use `loading="eager"` only on LCP images (hero, above-fold)
- SVGs should use `currentColor` for fills so they inherit ACSS color relationships
