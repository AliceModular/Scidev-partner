# Etch Block Structure & Element System

Last Updated: 2026-06-25
Source: Etch docs v1.5.3 + plugin source code analysis

## How Etch Works

Etch is a WordPress page builder that stores content as **Gutenberg blocks**. Every element you build in Etch becomes a custom Gutenberg block (`etch/*` block type) that:

1. Renders on the frontend via PHP block render callbacks
2. Is editable in the WordPress block editor (Gutenberg) by clients
3. Can be added to the WordPress block patterns library

Etch does NOT use shortcodes, custom post meta, or proprietary data formats — everything is standard Gutenberg block JSON.

---

## Block Types

| Block Type | Description |
| --- | --- |
| `etch/element` | Generic HTML element (div, section, header, article, etc.) |
| `etch/text` | Text content (supports dynamic expressions) |
| `etch/component` | Reusable component reference (references a `wp_block` pattern) |
| `etch/condition` | Conditional rendering block |
| `etch/loop` | Loop/iteration block |
| `etch/dynamic-element` | Dynamic element rendering |
| `etch/svg` | SVG content |
| `etch/slot-content` | Content for a component slot |
| `etch/slot-placeholder` | Placeholder within a component |
| `etch/raw-html` | Raw HTML passthrough |
| `etch/dynamic-image` | Dynamic image (from custom fields or loop data) |
| `etch/post-content` | Renders the current post's content (used in templates) |

---

## Common Block Structure

All block types share the same base structure from the Public API:

```js
{
  type: "etch/element",  // block type
  version: 1,            // always 1
  context: {
    name: "Hero Section",  // label shown in structure panel
    hidden: false          // hides on canvas when true
  },
  children: [],          // nested child blocks (EtchBlockJson[])
  // ...type-specific fields below
}
```

---

## The Element Block (`etch/element`)

The most fundamental block. Renders as any HTML element.

**Create via API:**

```js
// No .section class needed — Etch defaults handle section padding
// Use a descriptive class for custom CSS; ACSS bg--* class for background
const sectionId = etch.blocks.create({
  type: "etch/element",
  version: 1,
  context: { name: "Hero" },
  children: [],
  tag: "section",
  attributes: {
    class: "hero bg--primary",  // "hero" for custom CSS; "bg--primary" for brand color bg
    id: "hero"
  }
});
```

**Key fields:**

- `tag` — The HTML tag (`div`, `section`, `article`, `header`, `footer`, `nav`, `main`, `aside`, `figure`, `ul`, `ol`, `li`, `a`, `button`, etc.)
- `attributes` — Object of HTML attributes (class, id, data-*, href, etc.)

**Note:** `styles[]` on the returned block JSON is READ-ONLY. To add CSS classes, use `etch.blocks.addClass(blockId, "classname")`.

**Rendered output:**

```html
<section class="section bg--primary" id="hero">
  <!-- inner blocks rendered here -->
</section>
```

**Default element types and their `data-etch-element` values:**

- `[data-etch-element="section"]` — Section with default padding styles
- `[data-etch-element="container"]` — Container with max-width and horizontal padding
- `[data-etch-element="flex-div"]` — Flex container
- `[data-etch-element="iframe"]` — Iframe wrapper

---

## The Text Block (`etch/text`)

`etch/text` renders as a `<p>` element by default in the Etch builder (morphable to `span`, `li`, or other text elements). When nested inside an `etch/element` (e.g. an `h2`), it provides the text content within that element's tag.

> **CRITICAL:** The `text` property is rendered literally as a text node — HTML markup in `text` renders as escaped text visible on screen, NOT as HTML structure. Use `etch/element` with a `tag` for every HTML element; use `etch/text` only for the text content inside.

```js
// WRONG — "<h2>Heading</h2>" renders as visible escaped text on screen
etch.blocks.create({ type: "etch/text", text: "<h2>Welcome</h2>" }, parentId);

// CORRECT — etch/element for the tag, etch/text for plain text inside
const h2Id = etch.blocks.create(
  { type: "etch/element", version: 1, context: {}, children: [], tag: "h2", attributes: {} },
  parentId
);
etch.blocks.create(
  { type: "etch/text", version: 1, context: {}, children: [], text: "Welcome" },
  h2Id
);
```

**Dynamic expressions work in `etch/text`** when used inside a loop or template — the expression is resolved before rendering:

```js
etch.blocks.create({
  type: "etch/text",
  version: 1,
  context: {},
  children: [],
  text: "Welcome to {this.title}"   // plain text with a dynamic expression
}, parentId);
```

**Key fields:**

- `text` — Plain text string, supports `{dynamic.expressions}` but NOT HTML markup for structure

**Dynamic expression syntax (verified — note the namespaces):**

- **Templates** use `this.key` · **Loops** use `item.key` (you choose the key in the loop) · **Taxonomies** use `taxonomy.key` / `term.key`.

```text
── Post / Template context (use {this.*} in templates, {item.*} in loops) ──
{this.id}                     — Post ID
{this.slug}                   — Post slug
{this.title}                  — Post title (also {this.post_title})
{this.content}                — Post body
{this.excerpt}                — Post excerpt
{this.date}                   — Publish date string
{this.modified}               — Last modified date
{this.status}                 — Post status (publish, draft, etc.)
{this.type}                   — Post type slug
{this.permalink.relative}     — Relative URL (/blog/my-post)   — NOT {this.permalink}
{this.permalink.full}         — Absolute URL
{this.thumbnail.url}          — Featured image URL (also .width, .height, .alt)
{this.image.url}              — Featured image URL (alias)
{this.image.alt}              — Featured image alt
{this.author.displayName}     — Author display name (object → drill in)
{this.readingTime}            — Estimated reading minutes
{this.template.name}          — Current template name
{this.template.slug}          — Current template slug

── Loop item context ──
{item.title}                  — Current loop item's title
{item.id}                     — Loop item post ID
{item.slug}                   — Loop item slug

── User context ──
{user.id}                     — Current user ID (0 if not logged in)
{user.displayName}            — User display name  (camelCase, NOT display_name)
{user.firstName}              — First name
{user.lastName}               — Last name
{user.email}                  — User email
{user.loggedIn}               — Boolean: true if logged in
{user.role}                   — Primary role slug

── Site / environment context ──
{site.name}                   — Site name (blogname)
{site.url}                    — Site home URL
{site.description}            — Site tagline
{environment.context}         — "frontend" | "editor" | "preview"

── URL context ──
{url.full}                    — Full current URL
{url.relative}                — Relative path of current URL
{url.parameter.firstName}     — URL query param (case-sensitive, auto-sanitized)

── Options / fields ──
{options.acf.field_id}        — Options-page field (namespace: acf/metabox/jetengine)

── Component context ──
{component.id}                — Current component's ID
{component.name}              — Current component's name
{component.key}               — Current component's key
{component.defaults.propKey}  — A component's resolved prop default
```

**Custom fields:** Etch fields → `{this.etch.field_id}` · generic WP meta → `{this.meta.field_id}` · ACF → see Integrations. In a loop use `{item.etch.field_id}` etc.

**Property name rules:** dot notation allows only letters/digits/underscore. For spaces/dashes/array indices use bracket notation: `{item["full name"]}`, `{this.categories[0].name}` (or `.at(0)`; `-1` = last).

**Conditions & loops (block-level control syntax):**

```text
{#if environment.current === "frontend"} … {/if}
{#loop categories as category}<span>{category.name}</span>{/loop}
```

**Modifiers (verified):** applied as **chained `.method()` calls** on the data path inside the braces — there is NO pipe (`|`) syntax. `{item.value.toUpperCase()}`, `{this.date.dateFormat("F j, Y")}`. Chain left-to-right: `{item.price.multiply(1.2).round(2).numberFormat(2, ".", ",")}`. An unrecognized modifier returns `null` → empty string.

- **Basic:** `.toUpperCase()` · `.toLowerCase()` · `.trim()`/`.ltrim()`/`.rtrim()` · `.dateFormat("F j, Y")` (PHP date codes; accepts a Unix timestamp; `.format()` is a deprecated alias) · `.numberFormat(decimals, ".", ",")` · `.truncateChars(15)` / `.truncateWords(2)` (optional 2nd arg = ellipsis, default `"..."`) · `.toSlug()` · `.stripTags()` · `.htmlEncode()`/`.htmlDecode()` · `.urlEncode()`/`.urlDecode()` · `.applyData(dataSource)` (fill a template string with data) · `.unserializePhp()` (parse PHP-serialized strings, e.g. from legacy meta) · `.toInt()`/`.toBool()`/`.toString()` · `.round(2)`/`.ceil()`/`.floor()` · `.length()` · `.reverse()` · `.at(index)` (negative = from end) · `.slice(start, end)` · `.indexOf(val)` · `.split(",")`/`.join(", ")` · `.replace(a, b)` (first) / `.replaceAll(a, b)` · `.pluck("name")` (extract a prop from each object in an array) · `.keys()`/`.values()` · `.concat(...)`
- **Arithmetic:** `.add(n)` · `.subtract(n)` · `.multiply(n)` · `.divide(n)` · `.mod(n)` (divide/mod by zero returns the original)
- **Comparison** (return a boolean, OR pass `(compareTo, trueValue, falseValue)` for **inline if/else** — the way to branch inside an attribute where `{#if}` can't go): `.equal(x)` · `.greater(x)` · `.greaterOrEqual(x)` · `.less(x)` · `.lessOrEqual(x)` · `.startsWith(s)` · `.endsWith(s)` · `.includes(s)` (substring or array membership) · `.intersects([…])`

```html
<!-- inline conditional class -->
<div class="{product.price.greater(10, 'product--expensive', 'product--affordable')}">
<!-- alternating rows: arithmetic chained into a comparison -->
<tr class="{index.mod(2).equal(0, 'row--even', 'row--odd')}">
```

There is no standalone `.notEqual()` (invert via the `falseValue` arg) and no documented null-default modifier. Raw operators (`===`, `!==`, `>`, `<=`) are only available inside `{#if}` blocks.

---

## Images, SVG & media blocks

Pick the right block type for visuals:

```js
// Static image by URL — etch/element tag:img (void element — NO children)
etch.blocks.create(
  { type: "etch/element", version: 1, context: { name: "Photo" }, children: [],
    tag: "img", attributes: { src: "https://…/photo.jpg", alt: "Description", loading: "lazy" } },
  parentId
);

// WordPress media by ID — etch/dynamic-image (auto srcset/sizes/alt)
var imgId = etch.blocks.create(
  { type: "etch/dynamic-image", version: 1, context: {}, children: [], attributes: {} }, parentId
);
etch.blocks.setAttribute(imgId, "mediaId", "{post.featured_image_id}");  // WP media ID or dynamic key
etch.blocks.setAttribute(imgId, "useSrcSet", "true");
// "mediaId" / "useSrcSet" / "maximumSize" are special attrs — stripped from the final <img>

// SVG — etch/svg
var svgId = etch.blocks.create(
  { type: "etch/svg", version: 1, context: {}, children: [], attributes: {} }, parentId
);
etch.blocks.setAttribute(svgId, "src", "/path/icon.svg");
etch.blocks.setAttribute(svgId, "stripColors", "true");   // hardcoded fills → currentColor
```

**Other dynamic block types:** `etch/dynamic-element` (tag driven by `attributes.tag`, e.g. `{props.headingLevel}`), `etch/raw-html` (rich-text/WYSIWYG output; `content` + `unsafe` fields — keep `unsafe:false` unless you trust the source; wrap in a `div`, never `p`/`span`), `etch/post-content`, `etch/slot-content`, `etch/slot-placeholder`, `etch/passthrough` (wraps a non-Etch Gutenberg block — render untouched, don't try to parse it).

**Void elements** (`img`, `br`, `hr`) take NO children — inserting a child throws `WRONG_BLOCK_TYPE`.

## The Component Block (`etch/component`)

References a reusable component (stored as `wp_block` CPT).

**Create via API:**

```js
const cardId = etch.blocks.create({
  type: "etch/component",
  version: 1,
  context: {},
  children: [],
  componentId: 42,
  attributes: {
    heading: "Our Services",
    subheading: "What we do best",
    cta_text: "Learn More",
    cta_url: "/services"
  }
}, gridId);
```

**Key fields:**

- `componentId` — numeric ID of the component (get from `etch.components.list()` — SYNC, no await)
- `attributes` — Props passed to the component. Each key MUST match a declared component property — an unknown key throws `INVALID_ARGUMENT`.

**Always call `etch.components.list()` first** to get available component IDs (returns `[{ id, name, key, properties }]`).

---

## The Loop Block (`etch/loop`)

Iterates over a data source. Child blocks form the template for each iteration.

**Create via API:**

```js
const loopId = etch.blocks.create({
  type: "etch/loop",
  version: 1,
  context: {},
  children: [],       // template block(s) for each iteration
  itemId: "post",     // variable name for current item in {this.*}
  loopId: "recent-posts",
  loopParams: {
    post_type: "post",
    posts_per_page: 6,
    orderby: "date",
    order: "DESC"
  }
}, containerId);
```

**Key fields:**

- `itemId` — The variable name for each item. Access as `{post.*}` inside the loop (where `post` matches your `itemId` value) — NOT `{this.*}` (which is for templates, not loops).
- `loopId` — ID of a registered loop definition. Get from `etch.loops.getAll()` — NOT `etch.loops.list()` (that method doesn't exist).
- `loopParams` — Parameter values passed to the loop definition's `$params`. These are NOT WP_Query args — those belong in the loop *definition* created via `etch.loops.add({ key, name, global, config: { type: "wp-query", args: { post_type: "post", ... } } })`.
- `target` (optional) — Dynamic data path to iterate over.
- `indexId` (optional) — Variable name for the current index inside the loop.

Inside a loop, child blocks use `{item.*}` (or `{post.*}` etc. matching `itemId`) — NOT `{this.*}`.

---

## The Condition Block (`etch/condition`)

Renders children only when a condition is met.

**Create via API:**

```js
const conditionId = etch.blocks.create({
  type: "etch/condition",
  version: 1,
  context: {},
  children: [],    // rendered only when condition is true
  conditionString: "{user.loggedIn} equals true"
}, parentId);
```

---

## Styles System

Etch separates CSS from elements. Styles are stored as named rules and output per-page.

**Create a style via API — POSITIONAL ARGS `(selector, css)`, NOT an object:**

```js
// WRONG — object notation causes "Invalid style selector '[object Object]'" error
etch.styles.create({ selector: ".hero", css: "..." });

// CORRECT — positional args
const styleId = etch.styles.create(".hero", "padding-block: var(--space-xl);");

// Multi-line CSS — use string concatenation, NOT template literals (backticks break connector)
const styleId = etch.styles.create(
  ".hero__inner",
  "display: grid;\n" +
  "grid-template-columns: 1fr 1fr;\n" +
  "background: var(--primary);"  // NO 'color-' prefix
);

await etch.saveAsync();
```

**Read styles:**

```js
const allStyles = etch.styles.list();   // NOT getAll()
const oneStyle = etch.styles.list().find(s => s.id === styleId);  // etch.styles.get() does NOT exist
```

**Update/delete:**

```js
etch.styles.update(styleId, { css: "padding-block: var(--space-xl);" });
etch.styles.delete(styleId);
```

**Built-in Etch styles (read-only):**

- `etch-section-style` — targets `[data-etch-element="section"]`
- `etch-container-style` — targets `[data-etch-element="container"]`
- `etch-flex-div-style` — targets `[data-etch-element="flex-div"]`
- `etch-global-variable-style` — targets `:root` (for CSS custom property overrides)

**CSS Panel features (in Etch UI):**

- Native CSS nesting + BEM `&`: `&__child`, `&--modifier`
- `to-rem(Xpx)` function converts px to rem (16px base)
- ACSS recipes (`?btn`, `?{color}-clr`)
- `@custom-media` tokens you define (experimental) in the Custom Media Definitions stylesheet, referenced as `@media (--your-name)` / `@container (--your-name)` — names are user-chosen, not built-in

---

## Component System

Components are reusable patterns stored as WordPress `wp_block` posts.

**List all components:**

```js
const components = etch.components.list();   // SYNC — no await
// Returns: [{ id, name, key, properties }, ...]   (name, NOT title)
```

**Component props schema (what `properties` looks like):**

Each prop has `name` (display label), `key` (the identifier used in `{props.key}` and in `attributes`), and a structured `type` object:

```json
[
  {
    "name": "Heading",
    "key": "heading",
    "type": { "primitive": "text" },
    "default": "Default Heading"
  },
  {
    "name": "Hero Image",
    "key": "image",
    "type": { "primitive": "object", "specialized": "image" },
    "default": null
  },
  {
    "name": "Show CTA",
    "key": "show_cta",
    "type": { "primitive": "boolean" },
    "default": true
  },
  {
    "name": "Style",
    "key": "style",
    "type": { "primitive": "select" },
    "options": ["light", "dark"],
    "default": "light"
  }
]
```

**Prop types** (`type.primitive` values):

- `text` — Plain text or HTML
- `boolean` — True/false toggle
- `select` — Dropdown from defined options
- `class` — CSS class name
- `group` — Nested group of props
- `loop` — Loop data source
- `object` — Nested object; `specialized` field further qualifies it (e.g. `"image"`, `"url"`, `"color"`, `"wpMediaId"`)
- `condition` — Conditional logic (stored as expression string)
- `repeater` — Repeating group of fields
- `number` — Numeric value (reserved — verify before use)

Inside a component template, props are accessed via `{props.prop_name}`.

**Slots:** Components can define named slots for injecting content:

```text
{slot.main_content}   — Main content slot
{slot.footer}         — Footer slot
```

---

## Template System

Etch templates control what renders for each WordPress template type:

| Template Type | Description |
| --- | --- |
| Page template | Standard page |
| Single post template | Single post/CPT entry |
| Archive template | Post listing/archive |
| Author template | Author archive |
| Search results template | Search results page |
| Index template | Catch-all fallback |

Templates use the same block/element system as pages. Dynamic data within templates uses `{this.*}` expressions that resolve to the current queried post/term/user.

---

## Data Flow Summary

```text
Design in paper.design
         ↓
Node reference copied from paper.design
         ↓
Claude Code receives node reference + design context
         ↓
Claude Code calls Etch Public API (etch.blocks.create(), etc.)
         ↓
Etch creates blocks in the WordPress database
         ↓
Blocks render as semantic HTML on frontend
         ↓
ACSS provides CSS custom properties + utility classes
         ↓
Styles stored in etch_styles option render in wp_head
```

---

## CSS Output Pipeline

When a page renders on the frontend:

1. **ACSS** outputs `:root` variables and utility class CSS via enqueued stylesheets
2. **Etch** collects all style IDs referenced by blocks on the page
3. **Etch** outputs only the needed CSS rules in `<style>` tags in `<head>` (priority 99)
4. Each block's `data-etch-element` attribute matches default Etch styles
5. Custom classes are applied via block `attributes.class`

This means Etch CSS is **page-scoped** — only CSS for elements on the current page is output.

---

## Etch vs Raw HTML Comparison

| Concern | Etch Way | Raw HTML Way |
| --- | --- | --- |
| Page structure | `etch/element` blocks with semantic `tag` attribute | HTML files |
| Text content | `etch/text` with optional `{dynamic}` expressions | Static HTML |
| Reusable patterns | `etch/component` referencing `wp_block` post | HTML partials/includes |
| CSS | Styles stored in DB, output per-page | Stylesheet files |
| Dynamic data | `{this.meta.field}` expressions | PHP echo statements |
| Loops | `etch/loop` block with query params | PHP while loop |
| Client editing | Gutenberg block editor (auto-generated) | Manual code edits |
