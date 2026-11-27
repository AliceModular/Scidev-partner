# Etch Public API & Connector Reference

Last Updated: 2026-06-25
Source: Etch docs v1.5.3 — docs.etchwp.com/etch-connector, docs.etchwp.com/public-api

## Overview

The Etch Connector exposes the Etch builder's API to external AI agents (Claude Code, Cursor, etc.) via a JavaScript eval bridge. Once connected, you write JavaScript against the `etch` global to read and mutate the live page being built.

**Key concept:** This is NOT a traditional REST API. You run JavaScript scripts that execute inside the browser's Etch builder context. The `etch` global is your interface.

---

## Connector Setup

### 1. Enable AI Connector (one-time)

In the Etch builder: **Settings → AI → AI Connector → On**

This adds the AI sparkles button to the toolbar. Do this once per site — the setting persists.

### 2. Open the target page in Etch builder

The Etch builder must be open on the page or template you want to edit. Keep the tab open throughout the session.

### 3. Connect from Claude Code

Paste this command into the Claude Code chat and send it:

```bash
npx @digital-gravy/etch-connector serve
```

Claude Code runs this automatically — no separate terminal needed. Once the assistant confirms connection, the sparkles button in the builder lights up.

**Important:** The connection stays alive as long as the chat where you ran the command is still open. You only need to re-run it if the original chat was closed. You can open new Claude Code sessions and continue through the same connection.

### Multi-site

You can work on multiple sites simultaneously by opening a builder tab on each site. Do NOT connect multiple tabs from the same site.

---

## The `etch` Global API

All operations go through the `etch` object. Scripts run via:
```bash
etch-connector eval -t <tab> "<javascript>"
# or
etch-connector eval -t <tab> -f script.js
```

Scripts run as async functions — use `await` and `return` values. No `window`/`document` — only `etch.*`.

**Version detection:** `etch.apiVersion` (string, e.g. `"0.1"`) and `etch.version` (Etch product version) are read-only properties on the `etch` global. Feature-detect rather than version-compare: `typeof etch.blocks.someMethod === "function"`.

### Persistence Model

| Namespace | Persistence |
| --- | --- |
| `etch.blocks` | **Buffered** — call `await etch.saveAsync()` to persist |
| `etch.styles` | **Buffered** — call `await etch.saveAsync()` to persist |
| `etch.loops` | **Buffered** — call `await etch.saveAsync()` to persist |
| `etch.components.*` | **Immediate** — no saveAsync needed |
| `etch.stylesheets.*` | **Immediate** — no saveAsync needed |
| `etch.fields.*` | **Immediate** — no saveAsync needed |

`etch.navigation`, `etch.ui`, and `etch.history` do not carry persistence state.

---

## etch.blocks API

### Reading

```js
// Get the entire document as top-level blocks
const tree = etch.blocks.getTree();

// Get a specific block and its subtree
const block = etch.blocks.getJson(blockId);

// Find blocks by criteria
const textIds = etch.blocks.find({ type: "etch/text" });
const buttons = etch.blocks.find({ class: "btn" });
const linked = etch.blocks.find({ attribute: "href" });

// Selection
etch.blocks.select(blockId);
etch.blocks.deselect();
const selectedId = etch.blocks.getSelectedId();
```

### Creating Blocks

```js
// Create returns the new block's ID
const sectionId = etch.blocks.create({
  type: "etch/element",
  version: 1,
  context: {},
  children: [],
  tag: "section",
  attributes: { class: "section" }
});

// Create as child of another block
const containerId = etch.blocks.create(
  { type: "etch/element", version: 1, context: {}, children: [], tag: "div", attributes: { class: "container" } },
  sectionId  // parentId
);

// Create at a specific index — use etch/element for HTML tags, etch/text for text content inside
const h2Id = etch.blocks.create(
  { type: "etch/element", version: 1, context: {}, children: [], tag: "h2", attributes: {} },
  containerId,
  0  // index (0 = first child)
);
etch.blocks.create(
  { type: "etch/text", version: 1, context: {}, children: [], text: "Our Features" },
  h2Id
);
```

### Updating Blocks

```js
// Update attributes
etch.blocks.update(blockId, {
  attributes: { class: "section bg--primary" }
});

// Update text content
etch.blocks.update(blockId, {
  text: "<h2>Updated Heading</h2>"
});

// Rename in structure panel
etch.blocks.update(blockId, {
  name: "Hero Section"
});

// Hide/show
etch.blocks.update(blockId, { hidden: true });
```

### Classes, attributes & text

```js
// Classes — addClass / removeClass / hasClass (there is NO replaceClass)
etch.blocks.addClass(blockId, "bg--primary");
etch.blocks.removeClass(blockId, "bg--light");
const has = etch.blocks.hasClass(blockId, "bg--primary");
// To "replace" a class: removeClass(old) then addClass(new)

// Attributes
etch.blocks.setAttribute(blockId, "href", "/contact");
const href = etch.blocks.getAttribute(blockId, "href");
etch.blocks.removeAttribute(blockId, "data-temp");

// Text content of a text block
etch.blocks.setText(textBlockId, "New text");

// Rename in structure panel
etch.blocks.rename(blockId, "Hero Section");
```

> `etch.blocks.replaceClass` does NOT exist — do not call it. Likewise there is no `etch.styles.get(id)`; read a single style via `etch.styles.list().find(s => s.id === id)`.

### Moving and Deleting

```js
// Move block to new parent
etch.blocks.move(blockId, newParentId, 0);

// Delete block and its subtree
etch.blocks.delete(blockId);

// Duplicate
const newId = etch.blocks.duplicate(blockId);

// Replace a block entirely
const newId = etch.blocks.replace(blockId, { type: "etch/element", version: 1, context: {}, children: [], tag: "article", attributes: {} });
```

### Copy/Paste Across Tabs

```js
// Copy a block from one tab
const copyObj = etch.blocks.copy(blockId);

// Paste into current tab (can be a different site!)
const newId = await etch.blocks.pasteAsync(copyObj, parentId, 0);
// Placement rules:
// - No targetId (omit/null) → appended to document root
// - targetId + index → inserted as nth child of target (throws WRONG_BLOCK_TYPE if impossible)
// - targetId, no index → inserted into target if it accepts children, else placed immediately after it
// - Negative index counts from end (-1 = append)
```

### Save

```js
// ALWAYS call saveAsync() after mutations to blocks, styles, or loops
await etch.saveAsync();
```

---

## Block JSON Types

All blocks share this common structure:

```ts
interface EtchBlockCommon {
  version: number;          // always 1
  context: {
    name?: string;          // label shown in structure panel
    hidden?: boolean;       // hidden on canvas
  };
  children: EtchBlockJson[]; // child blocks (nested)
  script?: { code: string }; // optional inline JS
}
```

### Element Block

```js
{
  type: "etch/element",
  version: 1,
  context: {},
  children: [],
  tag: "section",           // any HTML tag
  attributes: {
    class: "section bg--primary",
    id: "hero",
    "data-theme": "dark"
  }
  // NOTE: styles[] is read-only on PublicBlockJson — set via addClass()
}
```

### Text Block

```js
{
  type: "etch/text",
  version: 1,
  context: {},
  children: [],
  text: "Hello World"  // plain text only — HTML markup renders as escaped text, NOT as HTML
}
```

Note: `etch/text` renders as a `<p>` element by default. For headings, wrap with `etch/element(h2)` and nest `etch/text` inside.

### Component Block

```js
{
  type: "etch/component",
  version: 1,
  context: {},
  children: [],
  componentId: 42,           // ID from etch.components.list()
  attributes: {
    heading: "Our Features", // prop values
    cta_url: "/features"
  }
}
```

### Loop Block

```js
{
  type: "etch/loop",
  version: 1,
  context: {},
  children: [],             // template for each iteration
  itemId: "post",           // variable name for current item
  loopId: "recent-posts",   // registered loop definition ID
  loopParams: { count: 6 }  // parameter values for the loop definition — NOT WP_Query args directly
}
```

### Condition Block

```js
{
  type: "etch/condition",
  version: 1,
  context: {},
  children: [],
  conditionString: "{user.loggedIn} equals true"
}
```

---

## etch.styles API

> **Verified API** (confirmed from live testing — these are the actual method signatures)

```js
// List all styles — NOT getAll()
const styles = etch.styles.list();
const classStyles = etch.styles.list({ type: "class" });

// Create — POSITIONAL ARGS (selector, css) — NOT an object
const id = etch.styles.create(".hero-section", "padding-block: var(--space-xl);");

// Multi-line CSS — use string concatenation, NOT template literals
const id = etch.styles.create(
  ".hero__inner",
  "display: grid;\n" +
  "grid-template-columns: 1fr 1fr;\n" +
  "gap: var(--space-xl);"
);

// Update — second arg is a PATCH OBJECT with only changed fields
etch.styles.update(styleId, { css: "padding-block: var(--space-xl);" });
etch.styles.update(styleId, { selector: ".new-class-name" });

// Delete a style
etch.styles.delete(styleId);

// After making style changes:
await etch.saveAsync();
```

### etch.styles — CSS Variables API

Read and write `:root` CSS custom properties directly:

```js
// List variables (optionally filter by collection)
const vars = etch.styles.listVariables();
const themeVars = etch.styles.listVariables("theme");

// Get / set / remove a single variable
const val = etch.styles.getVariable("--primary");
etch.styles.setVariable("--primary", "#2563eb");
etch.styles.removeVariable("--primary");
```

**Do NOT use template literals (backticks) in etch-connector scripts** — they cause parsing failures when passed through the connector eval bridge. Always use `"string" + "\n" + "concatenation"` for multi-line CSS.

**Styles auto-link to blocks** — when a block has `attributes.class: "hero__inner"` and a style exists with selector `.hero__inner`, Etch links them automatically in the structure panel. No manual attachment needed.

---

## etch.components API (persists immediately)

> **Verified signatures** — note `list()` is SYNC and returns `name` (not `title`); IDs are numeric.

```js
// List all components — SYNC, returns PublicComponentSummary[]
const components = etch.components.list();
// Returns: [{ id, name, key, properties }, ...]   (name, NOT title; key is PascalCase e.g. "Card")

// Get a component's full JSON — getJson(), NOT get()
const component = etch.components.getJson(componentId);  // componentId is a number

// Create — takes a NAME STRING ONLY, returns the new numeric id.
// You cannot pass blocks/properties at create time; configure them afterward.
const newId = await etch.components.createAsync("Feature Card");

// Update (configure blocks/properties/name/key/description here)
await etch.components.updateAsync(componentId, { name: "Updated Feature Card", properties: [...], blocks: [...] });

// Delete
await etch.components.deleteAsync(componentId);
```

### Component Edit Mode

To edit the internal block tree of an `etch/component` instance:

```js
// Enter edit mode for a component block
etch.blocks.enterComponentEditMode(componentBlockId);

// Check if in component edit mode
etch.blocks.isInComponentEditMode();

// Inside edit mode — getTree(), create(), update(), etc. operate on the component's internals
const tree = etch.blocks.getTree();
etch.blocks.setText(tree[0].id, "New label");

// Save the component definition (persists the component for all instances)
await etch.blocks.saveComponentEditModeAsync();

// Exit edit mode (optionally discarding changes)
etch.blocks.exitComponentEditMode();
etch.blocks.exitComponentEditMode({ revert: true });  // discard changes

// CRITICAL: saveComponentEditModeAsync() saves the component definition
// etch.saveAsync() saves the page — both may be needed
```

**Closed prop schema:** when setting props on a component *instance* (via `setAttribute`/`update`), the attribute key MUST match a declared component property — an unknown key throws `INVALID_ARGUMENT`. Component properties each require both a `name` (display label) and a `key` (API identifier). The `type` is a structured object: `{ primitive: "string"|"number"|"boolean"|"object"|"array", specialized?: "color"|"url"|"image"|"select"|"wpMediaId"|"class"|"group"|"repeater"|"condition" }`. Example: `{ name: "Heading", key: "heading", type: { primitive: "string" } }`. Note: `number` is reserved/not yet implemented in the builder UI.

---

## etch.stylesheets API (persists immediately)

> `list()`/`get()` are SYNC; mutators are `*Async`.

```js
// List / get — SYNC
const sheets = etch.stylesheets.list();
const sheet = etch.stylesheets.get(sheetId);

// Create — returns the new id
const sheetId = await etch.stylesheets.createAsync({ name: "Page Styles", css: ".hero { color: var(--primary); }" });

// Update / append / delete
await etch.stylesheets.updateAsync(sheetId, { css: "..." });
await etch.stylesheets.appendAsync(sheetId, ".new { ... }");   // appends (inserts a newline)
await etch.stylesheets.deleteAsync(sheetId);

// Custom media queries
const media = etch.stylesheets.listCustomMedia();              // SYNC, e.g. { "--nav-collapse": "(max-width: 960px)" }
await etch.stylesheets.addCustomMediaAsync("--wide-layout", "(min-width: 1400px)");
```

## etch.loops / fields / navigation / ui / history

```js
// etch.loops — BUFFERED (needs saveAsync). Dynamic listings.
etch.loops.getAll();
const loopId = etch.loops.add({ key, name, global, config });   // config.type: wp-query | wp-terms | wp-users | main-query | json
etch.loops.update(loopId, loop);
etch.loops.delete(loopId);
etch.loops.findLoop(query);
etch.loops.setForBlock(blockId, { loopId, itemId, indexId, loopParams });

// etch.fields — IMMEDIATE. Custom fields / dynamic-data values.
// Value operations
await etch.fields.getValueAsync(postId, fieldKey);
await etch.fields.getValuesAsync(postId);                    // all field values for a post
await etch.fields.setValueAsync(postId, fieldKey, value);
await etch.fields.setValuesAsync(postId, { key1: v1, key2: v2 });
await etch.fields.deleteValueAsync(postId, fieldKey);

// Group CRUD
await etch.fields.listGroupsAsync();
await etch.fields.getGroupAsync(groupId);
await etch.fields.createGroupAsync(definition);
await etch.fields.updateGroupAsync(groupId, definition);
await etch.fields.deleteGroupAsync(groupId);

// Field CRUD (within a group)
await etch.fields.addFieldAsync(groupId, fieldDefinition);
await etch.fields.updateFieldAsync(groupId, fieldKey, fieldDefinition);
await etch.fields.removeFieldAsync(groupId, fieldKey);

// etch.navigation — move between pages/templates
await etch.navigation.openPostAsync(postId);
await etch.navigation.openTemplateAsync(templateId);
await etch.navigation.listPostsAsync(postType);      // discover targets
await etch.navigation.listTemplatesAsync();
etch.navigation.getActivePostId();
etch.navigation.isEditingTemplate();
// Navigate to a builder area
etch.navigation.goTo("builder");       // "builder" | "templates" | "content-hub" | "style-manager" | "loop-manager"
etch.navigation.getCurrentPlace();     // returns current NavigationPlace
etch.navigation.getPlaces();           // returns all available NavigationPlace values

// etch.ui — color scheme & interface
etch.ui.getColorScheme();              // "light" | "dark"
etch.ui.setColorScheme("dark");
etch.ui.toggleColorScheme();           // toggle between light/dark
etch.ui.isInterfaceHidden();           // boolean
etch.ui.setInterfaceHidden(true);      // hide or show the interface panels
etch.ui.toggleInterface();             // toggle interface visibility
etch.ui.exitToWordPress();             // exit the Etch builder back to WP admin

// etch.history — undo/redo (every scripted mutation participates automatically)
etch.history.undo();
etch.history.redo();
etch.history.canUndo();
etch.history.canRedo();
```

## Error handling

API errors are thrown as `EtchApiError` with a `.code`:

```js
try {
  etch.blocks.create(childJson, imgBlockId);   // inserting into a void/text element
} catch (e) {
  if (etch.isEtchApiError(e)) {
    // e.code: BLOCK_NOT_FOUND | WRONG_BLOCK_TYPE | READONLY | INVALID_ARGUMENT |
    //         LOOP_NOT_FOUND | STYLE_NOT_FOUND | STYLESHEET_NOT_FOUND |
    //         COMPONENT_NOT_FOUND | POST_NOT_FOUND | OPERATION_FAILED | NOT_AVAILABLE
  }
}
```

Common gotchas:
- Inserting a child into a `etch/text` block or a void element (`img`) throws `WRONG_BLOCK_TYPE`.
- `move()` leaves the block in place on failure (no partial move).
- Setting an undeclared component prop key throws `INVALID_ARGUMENT`.
- **Feature-detect** rather than version-compare: `typeof etch.blocks.someMethod === "function"`. The public API is `0.x`/experimental.

---

## Complete Build Script Example

```js
// Build a features section with 3 feature cards
const sectionId = etch.blocks.create({
  type: "etch/element",
  version: 1,
  context: { name: "Features Section" },
  children: [],
  tag: "section",
  attributes: { class: "section bg--primary" }
});

const containerId = etch.blocks.create(
  { type: "etch/element", version: 1, context: {}, children: [], tag: "div", attributes: { class: "container" } },
  sectionId
);

// Section intro
const introId = etch.blocks.create(
  { type: "etch/element", version: 1, context: {}, children: [], tag: "div", attributes: { class: "section-intro" } },
  containerId
);

// etch/element for the HTML tag, etch/text for the text content inside
const h2Id = etch.blocks.create(
  { type: "etch/element", version: 1, context: {}, children: [], tag: "h2", attributes: {} },
  introId
);
etch.blocks.create(
  { type: "etch/text", version: 1, context: {}, children: [], text: "Our Features" },
  h2Id
);

// Feature grid
const gridId = etch.blocks.create(
  { type: "etch/element", version: 1, context: {}, children: [], tag: "div", attributes: { class: "features-grid" } },
  containerId
);

// Create grid style — positional args (selector, css)
etch.styles.create(
  ".features-grid",
  "display: grid;\n" +
  "grid-template-columns: var(--grid-3);\n" +
  "gap: var(--space-l);"
);

// Add 3 feature card components (assuming componentId 42 exists)
const featureData = [
  { heading: "Speed", description: "Lightning fast performance" },
  { heading: "Security", description: "Enterprise-grade protection" },
  { heading: "Scale", description: "Grows with your business" }
];

for (const feat of featureData) {
  etch.blocks.create(
    {
      type: "etch/component",
      version: 1,
      context: {},
      children: [],
      componentId: 42,
      attributes: { heading: feat.heading, description: feat.description }
    },
    gridId
  );
}

// CRITICAL: persist all buffered changes
await etch.saveAsync();

return { sectionId };
```

---

## CLI Reference

```bash
# Start the connector server (run this in Claude Code chat; leave running)
npx @digital-gravy/etch-connector serve   # --ws-port 7331 --control-port 7332 --ws-host 127.0.0.1

# List connected Etch tabs (--json for machine-readable)
npx @digital-gravy/etch-connector tabs

# Evaluate inline JS or a script file on a connected tab
npx @digital-gravy/etch-connector eval -t <tab> "<js>"
npx @digital-gravy/etch-connector eval -t <tab> -f script.js   # --timeout <ms>

# Show help and full documentation
npx @digital-gravy/etch-connector --help
```

**Execution contract:** the eval body runs as an **async function** — use `await` and `return` a value (returned as JSON on stdout). Tabs run in **safe mode**: only the `etch` global + standard JS — no `window`/`document`/`fetch`/storage. `-t/--tab` is optional when only one tab is connected.

**Exit codes:** `0` success · `2` script hit an error · `1` operational failure (tab not found, request timed out, connector unreachable).

**Visual verification (CDP mode)** — start Chrome with `--remote-debugging-port=9222`, add `--cdp`:

```bash
npx @digital-gravy/etch-connector shot --cdp -t <tab> -s ".hero" -o hero.png   # screenshot element/page
npx @digital-gravy/etch-connector html --cdp -t <tab> ".hero"                  # rendered HTML
npx @digital-gravy/etch-connector computed --cdp -t <tab> ".hero" --props color,background  # computed CSS
```

The connector's `--help` output is authoritative. Read it in full before using the connector.

**Security:** the connector binds only to `127.0.0.1` — never expose its ports. Safe mode is a guardrail, not a sandbox: only run scripts you trust.

---

## Paper.design Integration

Paper.design copies **node reference IDs** for design elements. In Etch, elements have `data-etch-id` attributes that let you target specific blocks:

```js
// Find a block by its Etch ID (inspect element → copy data-etch-id)
const ids = etch.blocks.find({ attribute: "data-etch-id" });

// Or target by class
const heroIds = etch.blocks.find({ class: "hero" });
```

When given a paper.design node ID, Claude Code:

1. Reads the design intent from the node
2. Maps it to semantic HTML + ACSS classes
3. Writes block creation scripts against the `etch` API
4. Calls `await etch.saveAsync()` when done
