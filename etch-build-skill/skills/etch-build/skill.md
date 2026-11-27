# Etch Build Skill

Build pages and sections in Etch (WordPress page builder) using the Etch Connector and Automatic CSS framework. Use this skill when the user wants to:

- Build a page section from a figma reference or screenshot
- Create or update Etch blocks on a WordPress site
- Add/modify styles via the Etch API
- Migrate content between Etch sites
- Make targeted edits to existing Etch pages

## Prerequisites

1. Etch builder is open in the browser with the target site
2. AI Connector is enabled: Etch Settings → AI → AI Connector → On
3. Connector icon is active in the Etch toolbar
4. `npx @digital-gravy/etch-connector serve` has been run in the Claude Code terminal

If not set up, prompt the user to:

```text
1. Open your site in the Etch builder
2. Go to Settings → AI → AI Connector → Enable
3. Click the sparkles (✦) button in the Etch toolbar
4. Let Claude Code know — it will run: npx @digital-gravy/etch-connector serve
```

After starting the serve, check for connected tabs: `npx @digital-gravy/etch-connector tabs`
Then click the sparkles button in Etch to connect the browser tab.

**Connector CLI commands (verified):**

```bash
npx @digital-gravy/etch-connector serve     # start the bridge (leave running)
npx @digital-gravy/etch-connector tabs       # list connected Etch tabs (add --json)
npx @digital-gravy/etch-connector eval -t <tab> -f script.js   # run a script file
npx @digital-gravy/etch-connector eval -t <tab> "<inline js>"  # run inline
```

`-t/--tab` is optional when only ONE tab is connected. The eval body runs as an **async function** — use `await` and `return` a value (returned as JSON on stdout). **Safe mode:** only the `etch` global + standard JS exist — there is NO `window`/`document`/`fetch`. Exit codes: `0` success, `2` script error, `1` operational failure (tab not found / timeout / connector unreachable).

**Visual verification (CDP mode)** — start Chrome with `--remote-debugging-port=9222`, then:

```bash
npx @digital-gravy/etch-connector shot --cdp -t <tab> -s ".hero" -o hero.png   # screenshot element
npx @digital-gravy/etch-connector html --cdp -t <tab> ".hero"                  # rendered HTML
npx @digital-gravy/etch-connector computed --cdp -t <tab> ".hero" --props color,background
```

Use these to confirm a build visually rather than guessing.

## Training Context

### Step 0 — Sync check and learnings load (do this first, every session)

1. Read `C:\Users\{username}\.claude\training\etch-acss\upstream\CLAUDE.md`. Check the **Last Synced** date. If more than 7 days old, run in PowerShell, then update the date:

```powershell
git -C "C:\Users\{username}\.claude\training\etch-acss\upstream\acss-docs" pull
git -C "C:\Users\{username}\.claude\training\etch-acss\upstream\etch-docs" pull
```

2. Read `C:\Users\{username}\.claude\training\etch-acss\etch-build-learnings.md` — this file records API behaviors and gotchas discovered in previous sessions. Load all rules before building.

### Step 1 — Reference docs (read from these during builds)

| Topic | Path |

|-------|------|
| ACSS v4 full docs | `upstream/acss-docs/docs/` |
| Etch public API (authoritative TS interfaces) | `upstream/etch-docs/docs/docs/public-api/` |
| Etch block types & elements | `upstream/etch-docs/docs/docs/elements/` |
| Etch dynamic data & modifiers | `upstream/etch-docs/docs/docs/dynamic-data/` |
| Etch native components | `upstream/etch-docs/docs/docs/components-native/` |
| Etch loops, templates, conditional logic | `upstream/etch-docs/docs/docs/loops/`, `templates/`, `conditional-logic/` |
| ACSS variable existence check | `reference/acss-complete-reference.md` |

All paths are relative to `C:\Users\{username}\.claude\training\etch-acss\`.

**Ignore:** `upstream/acss-docs/versioned_docs/` — that is ACSS V3, pre-Etch era, treat as non-existent.

### Step 2 — Curated training docs (gotchas & corrections layer)

Read these for verified corrections and workflow patterns that supplement the upstream docs:
`C:\Users\{username}\.claude\training\etch-acss\training\`

## Verified API Facts (confirmed from live testing — trust these over training docs)

### etch.styles API — ACTUAL signatures

```js
// List all styles — NOT getAll()
const styles = etch.styles.list();
const classStyles = etch.styles.list({ type: "class" });

// Create — POSITIONAL ARGS (selector, css) — NOT an object
const id = etch.styles.create(".hero", "overflow: hidden;");

// Multi-line CSS — use string concatenation, NOT template literals
const id = etch.styles.create(
  ".hero__inner",
  "display: grid;\n" +
  "grid-template-columns: 1fr 1fr;\n" +
  "gap: var(--space-xl);"   // use --space-xxl for the largest gap on default scale
);

// Update — second arg is a PATCH OBJECT
etch.styles.update(styleId, { css: "padding-block: var(--space-xl);" });
etch.styles.update(styleId, { selector: ".new-name" });

// Delete
etch.styles.delete(styleId);
```

**Do NOT use template literals (backticks) in etch-connector scripts** — they cause parsing failures. Always use `"string" + "\n" + "concatenation"`.

**Styles auto-link to blocks** — when a block has `attributes.class: "hero__inner"` and a style exists with `selector: ".hero__inner"`, Etch links them automatically. No manual attachment needed.

### etch.blocks API — block type rules

**`etch/element`** — for ALL HTML elements: `section`, `div`, `p`, `h1`–`h6`, `a`, `figure`, `img`, `ul`, `li`, `button`, etc.

**`etch/text`** — for PLAIN TEXT NODES only. No HTML tags. The `text` property is rendered literally — HTML markup in a `etch/text` block renders as escaped text, not HTML.

```js
// WRONG — HTML in etch/text renders as escaped text
etch.blocks.create({ type: "etch/text", text: "<h1>My Heading</h1>" }, parentId);

// CORRECT — etch/element for the tag, etch/text for the text content inside
var h1Id = etch.blocks.create(
  { type: "etch/element", version: 1, context: { name: "Heading" }, children: [], tag: "h1", attributes: {} },
  parentId
);
etch.blocks.create(
  { type: "etch/text", version: 1, context: {}, children: [], text: "My Heading" },
  h1Id
);
```

### Images, SVG & media — block types

There are **three** ways to place a visual, pick the right one:

```js
// 1. Static image by URL — etch/element tag:img (a void element, no children)
etch.blocks.create(
  { type: "etch/element", version: 1, context: { name: "Hero Image" }, children: [],
    tag: "img", attributes: { src: "https://…/photo.jpg", alt: "Description", loading: "eager" } },
  parentId
);

// 2. WordPress media by ID — etch/dynamic-image (renders <img> with auto srcset/sizes/alt)
var imgId = etch.blocks.create(
  { type: "etch/dynamic-image", version: 1, context: { name: "Featured" }, children: [], attributes: {} },
  parentId
);
etch.blocks.setAttribute(imgId, "mediaId", "{post.featured_image_id}");  // a WP media ID or dynamic key
etch.blocks.setAttribute(imgId, "useSrcSet", "true");
// "mediaId"/"useSrcSet"/"maximumSize" are special attrs — stripped from the final <img>

// 3. SVG icon/graphic — etch/svg
var svgId = etch.blocks.create(
  { type: "etch/svg", version: 1, context: { name: "Icon" }, children: [], attributes: {} },
  parentId
);
etch.blocks.setAttribute(svgId, "src", "/wp-content/uploads/icon.svg");
etch.blocks.setAttribute(svgId, "stripColors", "true");  // converts hardcoded fills → currentColor
```

**Gotchas:**
- `img` is a **void element** — never give it children. Inserting children into it throws `WRONG_BLOCK_TYPE`.
- Use plain `img` for a known URL; use `etch/dynamic-image` for a WP media library ID (it generates responsive `srcset`/`sizes`/`alt` automatically).
- `stripColors: "true"` on an SVG makes it inherit ACSS color relationships via `currentColor`.

### Other `etch.*` namespaces (verified, often needed)

- **`etch.loops`** — dynamic listings: `getAll()`, `add(loop)`, `update(id, loop)`, `delete(id)`, `findLoop(query)`, `setForBlock(blockId, binding)`. `add()` requires `{ key, name, global, config }` where `config.type` is `"wp-query" | "wp-terms" | "wp-users" | "main-query" | "json"` and WP_Query args go in `config.args`. **Buffered** → needs `saveAsync()`.
- **`etch.fields`** — custom fields / dynamic data setters: `setValueAsync(postId, key, value)`, `setValuesAsync(postId, {…})`, `getValueAsync`, group/field CRUD. **Persists immediately.**
- **`etch.navigation`** — move between pages/templates: `openPostAsync(postId)`, `openTemplateAsync(id)`, `listPostsAsync(postType?)`, `listTemplatesAsync()`, `getActivePostId()`, `isEditingTemplate()`, `goTo(place)` ("builder"|"templates"|"style-manager"|"loop-manager"|"content-hub"), `getCurrentPlace()`, `getPlaces()`.
- **`etch.ui`** — `getColorScheme()`, `setColorScheme("dark"|"light")`, `toggleColorScheme()`, `isInterfaceHidden()`, `setInterfaceHidden(bool)`, `toggleInterface()`, `exitToWordPress()`.
- **`etch.history`** — `undo()`, `redo()`, `canUndo()`, `canRedo()`. Every scripted mutation participates in undo/redo automatically.
- **`etch.stylesheets`** — manage global stylesheets: `list()`/`get()` (SYNC), `createAsync()`, `updateAsync()`, `appendAsync()`, `deleteAsync()`. Custom media: `listCustomMedia()` (SYNC), `addCustomMediaAsync(name, value)`. **Persists immediately** — no `saveAsync()` needed.

**Error handling:** API errors are `EtchApiError` with a `.code` (`BLOCK_NOT_FOUND`, `WRONG_BLOCK_TYPE`, `INVALID_ARGUMENT`, …). Feature-detect rather than version-check: `typeof etch.blocks.someMethod === "function"`. The public API is `0.x`/experimental — method availability can change.

### ACSS variable names — no `color-` prefix

```css
/* WRONG */
color: var(--color-primary);
background: var(--color-base);

/* CORRECT — ACSS variables omit the 'color-' prefix */
color: var(--primary);
background: var(--base);
border-color: var(--tertiary);

/* Text colors */
color: var(--text-dark);         /* dark text for light backgrounds */
color: var(--text-light);        /* light text for dark backgrounds */
color: var(--text-dark-muted);   /* muted dark text */
color: var(--text-light-muted);  /* muted light text */
```

### ACSS button classes — `btn--` prefix, NOT `button--`

```html
<!-- WRONG -->
<a class="button button--primary">Click</a>
<a class="button--tertiary">Click</a>

<!-- CORRECT -->
<a class="btn--primary">Click</a>
<a class="btn--secondary">Click</a>
<a class="btn--tertiary">Click</a>

<!-- Outline = add .btn--outline modifier -->
<a class="btn--primary btn--outline">Click</a>
<a class="btn--tertiary btn--outline">Click</a>

<!-- Size modifiers -->
<a class="btn--primary btn--s">Small button</a>
<a class="btn--primary btn--l">Large button</a>
```

Available button color classes (all verified in generated CSS): `btn--primary`, `btn--secondary`, `btn--tertiary`, `btn--accent`, `btn--base`, `btn--neutral`, plus `-light`/`-dark` variants (e.g. `btn--primary-light`). Variant modifiers: `btn--outline`, `btn--clear` (no fill/border). Sizes: `btn--s`, `btn--m`, `btn--l`. Use `btn--neutral` for black/white buttons.

**Links:** Link color utility classes (`link--*`) were removed in ACSS v4. Style anchor links via custom CSS or ACSS color variables.

### ACSS background classes — contextual vs color-specific

**The 4 contextual bg classes** automatically flip ALL foreground colors (headings, text, links, buttons, icons):
- `.bg--dark` → dark background, light foreground
- `.bg--ultra-dark` → darkest background, light foreground
- `.bg--light` → light background, dark foreground
- `.bg--ultra-light` → lightest background, dark foreground

**CRITICAL:** You MUST use these CSS classes — not CSS variables — for automatic foreground inheritance. `background: var(--base)` does NOT trigger ACSS color relationships. `class="bg--ultra-dark"` does.

**Color-specific bg classes** (set background color only, no auto-foreground flip):
`bg--primary`, `bg--secondary`, `bg--tertiary`, `bg--accent`, `bg--base`, and all variants.
Use these when you want a specific brand color background but handle text color manually.

**Which contextual class to use?** Check `acss-summary.md` for the site's bg color assignments:
- Site with dark body background → sections that match body use `bg--ultra-dark`
- Sections lighter than body → `bg--dark`
- Light sections on a dark site → `bg--light` or `bg--ultra-light`

## Workflow

### Step 0: Load Site Color Context

Check for `acss-summary.md` in the project folder (e.g. `C:\Users\{username}\Sites\[site-folder]\acss-summary.md`). If it exists, read it and use it for color/spacing context.

If no `acss-summary.md` exists, check for `acss-settings.json` in the same folder — this is a **manual export** the user creates via Automatic CSS → Tools → Export Settings. If neither exists, ask the user to provide an export, or proceed with generic ACSS defaults and note the uncertainty.

### Step 1: Understand the Request

Identify:
- What is being built (section type, content)
- Where it goes (page, position)
- Source of design (paper.design node ID, screenshot, description)
- Target site (which Etch connector tab)

### Step 2: Get Current Page State

```js
// Get the full page block tree
const tree = etch.blocks.getTree();

// List available components — SYNC, no await
const components = etch.components.list();

// List existing styles
const styles = etch.styles.list();
```

### Step 3: Design the Block Structure

**Class naming — Kevin Geary / ACSS philosophy:**
- **Don't add `.section` or `.container` classes by default** — Etch's built-in defaults (via `data-etch-element`) already handle section padding and container max-width. Adding these classes is redundant AND creates collision risk: if you later write custom CSS against `.section`, it will affect every section on the site.
- Only add ACSS modifier classes when you need to override the defaults: `bg--ultra-dark`, `section--xl`, etc.
- When section-specific custom CSS is needed, use a **descriptive, unique class name**: `.hero`, `.services-grid`, `.cta-banner` — not `.section`.
- Use semantic element selectors in CSS where possible: `.hero h1 {}` instead of `.hero__heading`
- BEM custom classes for layout wrappers that need positioning: `.hero__inner`, `.hero__content`, `.hero__media`
- Use GLOBAL reusable classes for repeated patterns: `.eyebrow`, `.lead`, `.section-intro`
- Avoid BEM-ing every element — `h1`, `h2`, `p` inside a named section don't need extra classes unless they must be distinguished from siblings

**Standard section pattern:**

```js
// No extra classes needed — Etch defaults handle padding and container max-width
var sectionId = etch.blocks.create({
  type: "etch/element", version: 1,
  context: { name: "Section Name" }, children: [],
  tag: "section",
  attributes: {}  // add bg class only if needed: { class: "bg--ultra-dark" }
});

var containerId = etch.blocks.create(
  { type: "etch/element", version: 1, context: { name: "Container" }, children: [], tag: "div", attributes: {} },
  sectionId
);
```

**CSS style pattern — positional args, string concatenation:**

```js
etch.styles.create(
  ".features-grid",
  "display: grid;\n" +
  "grid-template-columns: var(--grid-3);\n" +
  "gap: var(--space-m);"
);
```

### Step 4: Build

Write the full script to a file in the scratchpad directory, then execute:

```bash
npx @digital-gravy/etch-connector eval -t <tab-id> -f /path/to/script.js
```

Always end scripts with `await etch.saveAsync();`

### Step 5: Iterate

After building:
- Target specific elements: `etch.blocks.find({ class: "hero" })`
- Update block attributes: `etch.blocks.update(blockId, { attributes: { class: "..." } })`
- Update styles: `etch.styles.update(styleId, { css: "..." })`
- User can Ctrl+Z in Etch to undo

### Step 6: Log new discoveries

If the session surfaced any unexpected API behavior, a class/variable that doesn't exist, a method signature that differs from docs, or any pattern that required correction — **append it to the learnings log** before closing:

`C:\Users\{username}\.claude\training\etch-acss\etch-build-learnings.md`

```markdown
## [YYYY-MM-DD] — [session topic or site name]

### [Short discovery title]
- **Problem:** What went wrong or was unexpected
- **Resolution:** What worked instead
- **Rule:** One-line rule for future sessions
```

Only log things that were genuinely surprising or that contradict documentation — don't log expected behavior.

## Element Tag Reference

| Content Type | Tag |
| --- | --- |
| Page region / band | `section` |
| Navigation | `nav` |
| Article/card | `article` |
| Sidebar | `aside` |
| Page header | `header` |
| Page footer | `footer` |
| Image with caption | `figure` / `figcaption` |
| Anchor/CTA | `a` |
| Button (no href) | `button` |
| Generic wrapper | `div` (last resort) |

## ACSS Quick Reference

> **CRITICAL — verify the scale per site.** The default ACSS "t-shirt" scale is `xs, s, m, l, xl, xxl`. Extended sizes (`2xs`, `3xs`, `2xl`, `3xl`, `4xl`, `5xl`) exist ONLY if enabled in ACSS settings. **Always check `acss-summary.md` / `reference/acss-complete-reference.md` for the actual generated tokens before using them — a `var(--space-2xl)` that wasn't generated resolves to nothing and silently collapses spacing.** Most sites (and the ACSS default) generate only `xs → xxl`.

**Spacing:** `var(--space-xs/s/m/l/xl/xxl)` + bridge vars `var(--space-xl-to-m)`, `var(--space-xxl-to-xs)` etc.
**Section spacing:** `var(--section-space-xs/s/m/l/xl/xxl)` — use for section `padding-block`, NOT `--space-*`

**Typography:** `var(--text-xs)`, `-s`, `-m`, `-l`, `-xl`, `-xxl` (extended sizes only if enabled)

**Colors (no `color-` prefix):** `var(--primary)`, `var(--secondary)`, `var(--tertiary)`, `var(--accent)`, `var(--base)`, `var(--neutral)` + `-light/-dark/-ultra-light/-ultra-dark/-hover`

**Text colors:** `var(--text-dark)`, `var(--text-light)`, `var(--text-dark-muted)`, `var(--text-light-muted)`

**Grid columns:** `var(--grid-1)` through `var(--grid-12)`, plus unbalanced `var(--grid-1-2)`, `--grid-1-3`, `--grid-2-1`, `--grid-2-3`, `--grid-3-1`, `--grid-3-2`. Canonical grid gap token: `var(--grid-gap)` (prefer over `--space-*` for grid gaps).

**Radius:** `var(--radius-xs)` through `var(--radius-xxl)`, `var(--radius-circle)` (pill/full), `var(--radius-50)`, `var(--radius-none)`

**Contextual background classes (trigger auto-foreground):**
`bg--dark`, `bg--ultra-dark`, `bg--light`, `bg--ultra-light`

**Button classes:** `btn--primary/secondary/tertiary/accent/base/neutral` (+ `-light`/`-dark`) + modifiers `btn--outline`, `btn--clear` + sizes `btn--s/m/l`

**Layout utilities:**
`section--xs/s/m/l/xl/xxl` (per-section padding size modifier — do NOT add bare `.section` class; Etch defaults handle it)
`flex--col`, `flex--row`, `flex--col-reverse`, `flex--grow` (verify `.flex` bare class against reference)
`grid--1` through `grid--12`, `grid--1-2/2-1/1-3/2-3/3-1/3-2` (unbalanced)
`grid--auto-2` through `grid--auto-12`, `grid--auto-1-2/2-1` etc. (auto-responsive)
`gap--xs` through `gap--xxl`, `gap--none`
`scheme--dark`, `scheme--light` (dark mode section override)

**ACSS v4 — variables & recipes first.** v4 favors CSS variables and recipes over utility classes. Use **utility classes** where they're genuinely best: contextual **background colors** (`bg--dark`/`bg--ultra-dark`/`bg--light`/`bg--ultra-light`) and **buttons** (`btn--*`). For grids, spacing, widths, columns — prefer variables/recipes.

**Layout systems:**
- **`.variable-grid`** — auto-responsive grid; control with `--min` (e.g. `style="--min: 380px"`). Cleaner than `repeat(auto-fit, minmax(...))`.
- **`.content-grid`** — zone-based layout. Children opt into wider zones with `.content--feature`, `.content--feature-max`, `.content--full`, `.content--full-safe` (full width, gutters preserved). Disable per-section with `.content-grid--off`.
- **Width** — `var(--content-width)` / `.content-width`; fractional `.width--10` … `.width--90` (fraction of content width, NOT %); intrinsic `.width--full/auto/fit-content/max-content/min-content`.
- **Card framework** — token-driven via `--card-*` (`--card-padding`, `--card-radius`, `--card-background`, `--card-gap`, …). Cards default to `display:flex; flex-direction:column`.
- **Dark mode** — `light-dark()` based; per-section `.scheme--dark` / `.scheme--light` (needs explicit bg + fg to invert).

**Recipes (usable in the Etch CSS panel — `?` prefix, NOT `@`):** `?btn` (apply button styling), `?{color}-clr` (expand color for alpha use), `?grid-3` (3-col grid), `?auto-grid` (auto-responsive grid), `?variable-grid` (variable-min grid), `?flex-grid` (flex-based grid). **SCSS functions/mixins work ONLY in the ACSS dashboard → Custom SCSS area, never in the builder** — in the Etch panel use `?` recipes and `to-rem(Npx)`.

**Responsive in the Etch CSS panel:** prefer intrinsic CSS (`clamp()`, `minmax()`, `auto-fit`) and **container queries** over media queries. Etch supports `@custom-media` tokens (experimental toggle) defined in a "Custom Media Definitions" global stylesheet — name them by intent (`--nav-collapse`, `--card-wide`) and reference as `@media (--nav-collapse)` or `@container (--card-wide)`. Native CSS nesting and BEM `&` work in the panel.

> Always confirm exact class/variable names against `reference/acss-complete-reference.md` (live `framework.json`) — it overrides any prose doc.

## Native Components — how they actually work (important)

Etch lists ~31 native components (accordion, tabs, carousel, dialog, off-canvas, drawer, basic/advanced nav, tooltip, alert, switch, gallery, lightbox, search, before-after, etc. — full list in `docs/etch/components-native/`). **Critical caveats before relying on them:**

1. **They are NOT API block types.** There is no `etch/accordion` / `etch/tabs` block. You **cannot** create a native component with `etch.blocks.create()` — the block-type union has no native-component type, and trying throws `WRONG_BLOCK_TYPE`.
2. **They are paste-a-pattern constructs.** The documented insertion model is: copy a prebuilt JSON pattern (a "Copy" button in the doc, or an external URL like `patterns.etchwp.com/layouts/<name>/`) and paste it into the builder (Ctrl/Cmd+V). The pattern JSON itself is **not in the local docs**.
3. **Availability varies — many are stubs.** As of the scraped docs, **tabs, tooltip, alert, switch** say *"not currently available, but planned,"* and **accordion, dialog, carousel, drawer** say *"waiting on our Components API"* (paste from an external pattern URL). Only **off-canvas/drawer** and **basic-nav** have substantive docs. **Always read the specific `components-native/<name>.md` and verify the component actually exists before promising it.**

**Programmatic path (the only one that works):** you cannot author one from scratch, but you can round-trip an existing one:

```js
const payload = etch.blocks.copy(existingNativeInstanceId);   // opaque CopyObject (plain JSON)
const newId = await etch.blocks.pasteAsync(payload, containerId);
// A pasted native component surfaces as an etch/component instance — tune its props as attributes:
etch.blocks.setAttribute(newId, "drawerPlacement", "right");  // keys must match the component's prop schema
```

Once pasted, props are set via `setAttribute`/`update` (closed schema — unknown key throws `INVALID_ARGUMENT`); behavior/CSS/JS are bundled and automatic. Treat the `CopyObject` as opaque — do not construct its `gutenbergBlock` by hand (not stable).

**So in practice:** for interaction patterns, prefer a native component the user pastes in (then you configure it), OR build a simple semantic version yourself with ACSS. Always run `etch.components.list()` first — the site may already have reusable custom (`wp_block`) components.

## Common Section Patterns

### Hero (two-column, text + image)

```text
section.hero.bg--ultra-dark    ← descriptive class for custom CSS; bg--ultra-dark for foreground flip
  div                          ← no .container class needed; Etch defaults apply max-width
    div.hero__inner  (CSS grid: 1fr 1fr at desktop)
      div.hero__content  (flex-col, gap--m)
        p.eyebrow       → etch/element(p) + etch/text("Eyebrow text")
        h1              → etch/element(h1) + etch/text("Main heading")
        p.lead          → etch/element(p) + etch/text("Subtext")
        div.hero__cta   (flex-col, gap--s)
          a.btn--tertiary           → etch/element(a) + etch/text("Primary CTA")
          a.btn--primary.btn--outline → etch/element(a) + etch/text("Secondary CTA")
      div.hero__media
        figure.hero__image-frame  → etch/element(figure)
          img.hero__image          → etch/element(img) — no children
```

### Feature Grid

```text
section.bg--ultra-dark         ← bg modifier only; no .section class needed
  div                          ← Etch default handles container
    div.section-intro
      h2              → etch/element(h2) + etch/text
      p.lead          → etch/element(p) + etch/text
    div.features-grid  (CSS: grid, var(--grid-3), gap: var(--space-l))
      article.feature-card × N
        [icon element]
        h3            → etch/element(h3) + etch/text
        p             → etch/element(p) + etch/text
```

### Testimonials

```text
section.bg--dark               ← bg modifier only
  div
    div.section-intro
      h2 → etch/element(h2) + etch/text
    div.testimonials-grid  (CSS: grid, var(--grid-3), gap: var(--space-m))
      article.testimonial × N
        blockquote → etch/element(blockquote)
          p  → etch/element(p) + etch/text (quote text)
          footer → etch/element(footer)
            cite → etch/element(cite) + etch/text (name, role)
```

### CTA Banner

```text
section.bg--primary            ← background-only color class
  div
    div.cta__inner  (flex, space-between or centered)
      div.cta__text
        h2 → etch/element(h2) + etch/text
        p  → etch/element(p) + etch/text
      a.btn--primary-light → etch/element(a) + etch/text("CTA label")
```

## Paper.design Integration

When given a paper.design node ID:
1. The node ID identifies a specific design element
2. Map design intent to semantic HTML + ACSS classes
3. Build via Etch Public API
4. Call `await etch.saveAsync()`

Surgical edits: `etch.blocks.find({ class: "hero" })` to target by class.
