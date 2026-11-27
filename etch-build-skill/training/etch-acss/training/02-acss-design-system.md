# Automatic CSS (ACSS) Design System Reference

Last Updated: 2026-06-25
Source: ACSS plugin v4.0.0-rc-3 config files + live site CSS extraction

## What ACSS Provides

Automatic CSS generates:
1. **CSS custom properties** (variables) — spacing, typography, colors, radii, etc.
2. **Utility classes** — layout, backgrounds, text colors, spacing, grids
3. **A CSS framework file** — enqueued as `automaticcss-core`, `automaticcss-variables`

All values are site-configurable via the ACSS WordPress admin panel. The variables listed here are the standard names — actual values depend on site configuration.

---

## Spacing Variables

ACSS uses a fluid spacing scale. All values scale responsively via `clamp()` between mobile and desktop base values.

> **CRITICAL:** The default ACSS "t-shirt" scale is `xs, s, m, l, xl, xxl`. Extended sizes (`2xs`, `3xs`, `2xl`, `3xl`) are generated ONLY when enabled in ACSS settings. **An ungenerated token like `var(--space-2xl)` resolves to nothing and silently collapses spacing — always verify the actual generated tokens in `acss-summary.md` / `reference/acss-complete-reference.md` before using.** Note the largest default is `xxl`, NOT `2xl`.

| Variable | Size |
|---|---|
| `var(--space-xs)` | Extra small |
| `var(--space-s)` | Small |
| `var(--space-m)` | Medium (base) |
| `var(--space-l)` | Large |
| `var(--space-xl)` | Extra large |
| `var(--space-xxl)` | 2X large (largest on default scale) |
| `var(--space-2xs/3xs/2xl/3xl)` | Only if extended sizes enabled |

**Usage:**
```css
.section { padding-block: var(--space-xl); }
.card { gap: var(--space-m); padding: var(--space-l); }
.heading { margin-block-end: var(--space-s); }
```

---

## Typography Variables

Type sizes scale fluidly via `clamp()`. Same scale caveat as spacing — default is `xs → xxl`; verify generated tokens before using extended sizes.

| Variable | Role |
|---|---|
| `var(--text-xs)` | Small |
| `var(--text-s)` | Secondary body |
| `var(--text-m)` | Body text (base) |
| `var(--text-l)` | Large body / lead |
| `var(--text-xl)` | Small heading |
| `var(--text-xxl)` | Heading (largest on default scale) |
| `var(--text-2xl/3xl/4xl/5xl)` | Only if extended sizes enabled |

**Usage:**
```css
body { font-size: var(--text-m); }
h1 { font-size: var(--text-xxl); }   /* largest on the default scale */
.lead { font-size: var(--text-l); }
.caption { font-size: var(--text-s); }
```

### Heading Variables

ACSS generates semantic heading size variables and heading property variables:

| Variable | Usage |
|---|---|
| `var(--h1)` through `var(--h6)` | Heading font sizes |
| `var(--h1-color)` through `var(--h6-color)` | Per-heading color overrides |
| `var(--heading-font-family)` | Heading font family |
| `var(--heading-color)` | Default heading color |
| `var(--heading-line-height)` | Heading line height |
| `var(--heading-font-weight)` | Heading font weight |
| `var(--text-line-height)` | Body text line height |
| `var(--text-font-weight)` | Body text font weight |
| `var(--text-max-width)` | Maximum text line length |

Heading bridge variables: `var(--h1-to-h3)`, `var(--h2-to-h4)`, etc. Text bridge variables: `var(--text-xxl-to-xl)`, `var(--text-xl-to-m)`, etc. (15 combinations each).

Heading size utility classes: `.h1` through `.h6` (apply heading size without semantic heading markup).

### Section Spacing Variables

ACSS has a dedicated spacing scale for section block padding — separate from the general spacing scale. **Use `--section-space-*` for section-level `padding-block`, NOT `--space-*`.**

| Variable | Usage |
|---|---|
| `var(--section-space-xs)` through `var(--section-space-xxl)` | Section block padding |

```css
.hero { padding-block: var(--section-space-xl); }
```

Bridge variants: `var(--section-space-xxl-to-xl)`, `var(--section-space-xl-to-m)`, etc.

---

## Color Variables

> **CRITICAL:** ACSS CSS custom properties do NOT have a `color-` prefix. The prefix does not exist. `var(--primary)` is correct. `var(--color-primary)` will fail silently.

### Brand Colors

| Variable | Usage |
|---|---|
| `var(--primary)` | Primary brand color |
| `var(--secondary)` | Secondary brand color |
| `var(--tertiary)` | Tertiary brand color |
| `var(--accent)` | Accent brand color |
| `var(--base)` | Base/neutral color (often body background) |
| `var(--neutral)` | Neutral color |

### Color Variants (available for each color above)

Replace `{color}` with `primary`, `secondary`, `tertiary`, `accent`, `base`, or `neutral`:

| Variable | Description |
|---|---|
| `var(--{color}-light)` | Lightened variant |
| `var(--{color}-semi-light)` | Semi-light variant |
| `var(--{color}-dark)` | Darkened variant |
| `var(--{color}-semi-dark)` | Semi-dark variant |
| `var(--{color}-ultra-light)` | Very light variant |
| `var(--{color}-ultra-dark)` | Very dark variant |
| `var(--{color}-hover)` | Hover state |

### Transparency

ACSS v4 removed pre-built transparency tokens. Create transparencies on demand:
```css
/* color-mix() approach */
color-mix(in oklch, var(--primary) 20%, transparent)
/* Relative color syntax */
oklch(from var(--primary) l c h / 0.2)
```

### Semantic / Status Colors

ACSS v4 includes warning, info, success, and danger color slots, each with the full shade scale:

| Variable | Usage |
|---|---|
| `var(--warning)` | Warning color |
| `var(--info)` | Info color |
| `var(--success)` | Success color |
| `var(--danger)` | Danger color |

Each has the same variants: `-light`, `-semi-light`, `-dark`, `-semi-dark`, `-ultra-light`, `-ultra-dark`, `-hover`. Utility classes: `.text--warning`, `.bg--warning`, etc.

### Contextual Colors

| Variable | Usage |
|---|---|
| `var(--text-dark)` | Dark text (for light backgrounds) |
| `var(--text-light)` | Light text (for dark backgrounds) |
| `var(--text-dark-muted)` | Muted dark text |
| `var(--text-light-muted)` | Muted light text |
| `var(--heading-color)` | Heading color (inherits from context) |
| `var(--body-bg-color)` | Body background color |
| `var(--bg-dark)` | Dark contextual background value |
| `var(--bg-light)` | Light contextual background value |
| `var(--bg-ultra-dark)` | Ultra-dark contextual background value |
| `var(--bg-ultra-light)` | Ultra-light contextual background value |

`var(--black)` and `var(--white)` are also available as global color tokens.

---

## Grid Variables

ACSS provides pre-calculated grid column templates `var(--grid-1)` through `var(--grid-12)` (equal columns, `repeat(N, 1fr)` internally), plus **unbalanced** templates:

| Variable | Columns |
|---|---|
| `var(--grid-1)` … `var(--grid-12)` | 1–12 equal columns |
| `var(--grid-1-2)` | uneven 1:2 |
| `var(--grid-1-3)` | uneven 1:3 |
| `var(--grid-2-1)` | uneven 2:1 |
| `var(--grid-2-3)` | uneven 2:3 |
| `var(--grid-3-1)` | uneven 3:1 |
| `var(--grid-3-2)` | uneven 3:2 |
| `var(--grid-gap)` | canonical grid gap token — prefer over `--space-*` for grid gaps |

**Usage:**
```css
.card-grid {
  display: grid;
  grid-template-columns: var(--grid-3);
  gap: var(--space-m);
}
```

**For responsive grids, use `auto-fit` or container queries:**
```css
.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(280px, 100%), 1fr));
  gap: var(--space-m);
}
```

---

## Border Radius Variables

| Variable | Size |
|---|---|
| `var(--radius-xs)` | Small rounding |
| `var(--radius-s)` | Small |
| `var(--radius-m)` | Medium |
| `var(--radius-l)` | Large |
| `var(--radius-xl)` | Extra large |
| `var(--radius-xxl)` | Very large |
| `var(--radius-circle)` | Full circle / pill shape |
| `var(--radius-50)` | 50% radius |
| `var(--radius-none)` | No radius (0) |

---

## Utility Classes

### Section & Container

| Class | Effect |
|---|---|
| `.section` | Standard section padding (block direction) |
| `.section--xs` | Minimal section padding override |
| `.section--s` | Small section padding override |
| `.section--m` | Medium section padding override |
| `.section--l` | Large section padding override |
| `.section--xl` | Extra-large section padding override |
| `.section--xxl` | Maximum section padding override |
| `.container` | Max-width content container, centered with side padding |

Use `.section--{size}` modifiers to override section block padding per-section without writing custom CSS.

### Background Utility Classes

Format: `bg--{color}[-variant]`

**CRITICAL: Only 4 contextual classes automatically flip ALL foreground colors (text, headings, links, buttons):**

| Class | Background | Foreground effect |
|---|---|---|
| `.bg--dark` | Dark (ACSS "dark" value) | All foreground → light |
| `.bg--ultra-dark` | Darkest | All foreground → light |
| `.bg--light` | Light | All foreground → dark |
| `.bg--ultra-light` | Lightest | All foreground → dark |

**You MUST use one of these classes — not a CSS variable — when you need automatic foreground inheritance.** `background: var(--base)` sets the background but does NOT tell ACSS to use light text. `class="bg--ultra-dark"` does.

**Color-specific bg classes** set the background color only — foreground colors are NOT automatically adjusted:

| Class | Effect |
|---|---|
| `.bg--primary` | Primary color background |
| `.bg--secondary` | Secondary color background |
| `.bg--tertiary` | Tertiary color background |
| `.bg--accent` | Accent color background |
| `.bg--base` | Base color background |
| `.bg--primary-light` | Light primary background |
| `.bg--primary-dark` | Dark primary background |

**When to use which:** Default to a contextual class (`bg--dark`, `bg--ultra-dark`, `bg--light`, `bg--ultra-light`) so all section content inherits correct foreground colors automatically. Use color-specific classes only when you need a specific brand color and are manually controlling all foreground colors.

---

### Button Utility Classes

> **CRITICAL:** ACSS button classes use the `btn--` prefix. `button--` does NOT exist and will silently fail.

**Base pattern:** `btn--{color}` — produces a styled button in that color.

| Class | Effect |
|---|---|
| `.btn--primary` | Primary color button |
| `.btn--secondary` | Secondary color button |
| `.btn--tertiary` | Tertiary color button |
| `.btn--accent` | Accent color button |
| `.btn--base` | Base color button |
| `.btn--neutral` | Neutral color button (use instead of black/white) |

**Variants (add as additional classes):**

| Class | Effect |
|---|---|
| `.btn--outline` | Transparent fill, colored border |
| `.btn--clear` | No border, no background |
| `.btn--s` | Small size |
| `.btn--m` | Medium size (default) |
| `.btn--l` | Large size |

**Color variants:** Each color also supports `-light` and `-dark` variants, e.g. `btn--primary-light`, `btn--tertiary-dark`.

**Examples:**

```html
<a class="btn--primary">Primary CTA</a>
<a class="btn--tertiary">Secondary CTA</a>
<a class="btn--primary btn--outline">Ghost button</a>
<a class="btn--secondary btn--l">Large button</a>
```

### Text Utility Classes

The `.text--` prefix covers colors, sizes, weights, transforms, alignment, and decoration.

**Text colors:** `.text--primary`, `.text--secondary`, `.text--accent`, `.text--base`, `.text--neutral`, `.text--dark`, `.text--light`, `.text--dark-muted`, `.text--light-muted` — plus variants (`.text--primary-dark`, etc.) and semantic colors (`.text--warning`, `.text--success`, etc.)

**Text sizes:** `.text--xs` through `.text--xxl` (sets font-size to the matching ACSS token)

**Text weights:** `.text--100` through `.text--900`

**Transforms:** `.text--uppercase`, `.text--lowercase`, `.text--capitalize`

**Alignment:** `.text--center`, `.text--right`, `.text--left`

All classes support breakpoint variants (e.g. `.text--center-m`, `.text--l-s`).

### Grid Utility Classes

| Class | Effect |
|---|---|
| `.grid--1` through `.grid--12` | CSS grid with N equal columns |
| `.grid--s-1` through `.grid--s-12` | Grid at small breakpoint |
| `.grid--m-1` through `.grid--m-12` | Grid at medium breakpoint |
| `.grid--l-1` through `.grid--l-12` | Grid at large breakpoint |
| `.grid--1-2`, `.grid--2-1`, `.grid--1-3`, `.grid--2-3`, `.grid--3-1`, `.grid--3-2` | Unbalanced column ratios |
| `.grid--auto-2` through `.grid--auto-12` | Auto-responsive N equal columns |
| `.grid--auto-1-2`, `.grid--auto-2-1`, etc. | Auto-responsive unbalanced ratios |

### Aspect Ratio Classes

| Class | Ratio |
|---|---|
| `.aspect--1-1` | Square |
| `.aspect--16-9` | Widescreen |
| `.aspect--4-3` | Traditional |
| `.aspect--2-1` | Wide banner |
| `.aspect--3-2` | Photo |

### Layout / Display

> The v4 reference confirms `.flex--col`, `.flex--row`, `.flex--col-reverse`, `.flex--row-reverse`, `.flex--grow` but `.flex` (bare), `.flex--center`, and `.flex--wrap` are **not confirmed** in the generated CSS — verify against `reference/acss-complete-reference.md` before using.

| Class | Effect |
|---|---|
| `.flex--col` | `flex-direction: column` |
| `.flex--row` | `flex-direction: row` |
| `.flex--col-reverse` | `flex-direction: column-reverse` |
| `.flex--row-reverse` | `flex-direction: row-reverse` |
| `.flex--grow` | `flex-grow: 1` |

### Gap Classes

Format: `gap--{size}`

| Class | Effect |
|---|---|
| `.gap--xs` | `gap: var(--space-xs)` |
| `.gap--s` | `gap: var(--space-s)` |
| `.gap--m` | `gap: var(--space-m)` |
| `.gap--l` | `gap: var(--space-l)` |
| `.gap--xl` | `gap: var(--space-xl)` |
| `.gap--xxl` | `gap: var(--space-xxl)` |
| `.gap--none` | `gap: 0` |

---

## Layout Systems (ACSS v4)

> **Verify against `reference/acss-complete-reference.md`** (generated from the live `framework.json`) — it is the source of truth for exact class/variable names.

> **v4 philosophy — variables & recipes first, classes where they're best.** v4 favors **CSS variables and recipes** over utility classes. Reach for **utility classes** only where they're genuinely best: **contextual background colors** (`bg--dark`/`bg--ultra-dark`/`bg--light`/`bg--ultra-light`) and **buttons** (`btn--*`). For grids, spacing, widths, and columns, prefer variables/recipes.

### Variable Grid

Auto-responsive grid driven by a `--min` column width — cleaner than `repeat(auto-fit, minmax(...))`.

```html
<div class="variable-grid" style="--min: 380px;">…</div>
```

### Content Grid

Zone-based layout. Establish with `.content-grid`; children opt into wider zones via `grid-column` or zone classes: `.content--feature`, `.content--feature-max`, `.content--full`, `.content--full-safe` (full width but inner content respects gutters). Disable per-section with `.content-grid--off`. Local override vars: `--content-width`, `--feature-width`, `--feature-max-width`, `--gutter`, `--grid-gap`.

### Width

Constrain to content width with `var(--content-width)` (or `.content-width` / `.content-width--safe`). Fractional widths via `.width--10` … `.width--90` (a fraction of content width, NOT a percentage — `.width--50` = half). Intrinsic: `.width--full`, `.width--auto`, `.width--fit-content`, `.width--max-content`, `.width--min-content`. Named sizes: `.width--xs/s/m/l/xl/xxl`. **Width classes must be enabled in ACSS Options — they don't exist if not turned on.**

### CSS Columns

Use the column variables (`--col-count`, `--col-min-width`, `--col-gap`, `--col-rule-*`) for multi-column text/layout.

### Card Framework

Token-driven card styling — **must be enabled in ACSS dashboard (off by default)** and card selectors must be registered there. Set `--card-*` vars on your card class: `--card-padding`, `--card-gap`, `--card-radius`, `--card-border-*`, `--card-background`, `--card-heading-size`, `--card-text-size`, `--card-icon-size`, `--card-media-radius`, `--card-media-aspect-ratio`, `--card-shadow`, `--card-link-color`, `--card-avatar-size`, etc. Cards default to `display:flex; flex-direction:column`.

### Color Scheme / Dark Mode

Built on the native CSS `light-dark()` function + `color-scheme` property. Per-section override classes: `.scheme--dark` / `.scheme--light` (flip all `light-dark()` vars in a subtree). A manually-flipped section only inverts if it has BOTH an explicit background AND foreground color.

### Automatic Spacing (dashboard feature)

Applies contextual spacing at **zero specificity** (easily overridden): Auto Container Gap, Auto Content Gap, Auto Grid Gap. When enabled you often don't need to add gaps manually inside sections.

### Recipes vs SCSS

**Recipes** (`?` prefix — the `@` prefix is v3 syntax, do NOT use) ARE usable in the Etch CSS panel: `?btn` (apply button styling to a custom class), `?{color}-clr` (expand a color for alpha use), `?grid-3` (3-col grid), `?auto-grid` (auto-responsive grid), `?variable-grid` (variable-min grid), `?flex-grid` (flex-based grid). **SCSS functions/mixins** work ONLY in the ACSS dashboard → Custom SCSS area, never in the builder. In the Etch panel use `?` recipes and `to-rem()`. For responsive tokens, define Etch `@custom-media --name (condition);` rules (experimental) in the Custom Media Definitions stylesheet and reference them as `@media (--name)` / `@container (--name)`.

### HSL channels

Each color exposes `--{color}-h`, `--{color}-s`, `--{color}-l` (e.g. `--primary-h`) for building custom `hsl()` values.

---

## CSS Generation Architecture

ACSS generates these CSS files on the WordPress site:
- `automaticcss-variables.css` — All `:root` CSS custom properties
- `automaticcss-core.css` — Framework CSS, utility classes
- `automaticcss-custom.css` — Any custom CSS added via ACSS panel

These are enqueued conditionally:
- **Builder (Etch canvas)** — All files loaded for live preview
- **Frontend** — All files loaded for site visitors
- **Preview** — Minimal set for Etch's preview pane

---

## ACSS in Etch Builder

When building in Etch with ACSS active:

1. ACSS variables appear in the CSS panel autocompletion
2. The ACSS Etch integration (`classes/Framework/Integrations/Etch.php`) injects variables into the Etch canvas
3. Use `var(--space-m)` in the Etch CSS panel — it resolves correctly in both builder and frontend
4. Use ACSS utility classes in the element's class attribute field

**In the Etch CSS panel, always write:**
```css
/* Use variables, not raw values — NO 'color-' prefix on color vars */
padding: var(--space-xl) var(--space-m);
gap: var(--space-s);
font-size: var(--text-l);
color: var(--primary);          /* NOT var(--color-primary) */
border-color: var(--tertiary);  /* NOT var(--color-tertiary) */
border-radius: var(--radius-m);
```

---

## ACSS CSSProcessor Features (Etch)

When writing CSS in Etch's CSS panel, these features are available:

**BEM shortcuts:**
```css
/* & expands to the parent selector */
&__title { font-size: var(--text-xl); }
&--featured { background: var(--primary); }
```

**REM conversion:**
```css
/* to-rem() converts px to rem based on 16px base */
max-width: to-rem(800px); /* → 50rem */
```

**Custom media queries:**
```css
/* Define @custom-media tokens (experimental) in the Custom Media Definitions
   stylesheet, then reference your own intent-based names in the Etch CSS panel */
@media (--nav-collapse) { ... }
@container (--card-wide) { ... }
```
