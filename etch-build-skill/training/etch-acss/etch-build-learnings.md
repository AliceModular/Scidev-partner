# Etch Build Session Learnings

A running log of API behaviors, gotchas, and corrections discovered during actual build sessions.
Read this at the start of every build session (after the upstream sync check).
Append new discoveries at the end of each session using the format below.

---

## 2026-06-25 — Audit: upstream docs vs training docs

### `etch.components.list()` is synchronous — no `await`
- **Problem:** Training docs showed `await etch.components.list()` — this is wrong.
- **Resolution:** `etch.components.list()` returns synchronously. Calling `await` on it still works but is misleading. Do not use `await`.
- **Rule:** `const components = etch.components.list();` — no await, ever.

### `etch.loops.getAll()` — not `.list()`
- **Problem:** `etch.loops.list()` does not exist. Code using it throws `TypeError`.
- **Resolution:** Use `etch.loops.getAll()`.
- **Rule:** `etch.loops.getAll()` to retrieve all loop definitions.

### `etch.styles.create()` takes positional args — NOT an object
- **Problem:** `etch.styles.create({ selector: ".hero", css: "..." })` throws "Invalid style selector '[object Object]'".
- **Resolution:** Positional args: `etch.styles.create(".hero", "padding-block: var(--space-xl);")`.
- **Rule:** Always positional: `etch.styles.create(selector, css)`.

### `etch.styles.get()` does not exist
- **Problem:** `etch.styles.get(styleId)` throws `TypeError: etch.styles.get is not a function`.
- **Resolution:** `etch.styles.list().find(s => s.id === styleId)`.
- **Rule:** There is no `.get()` on styles. Use `.list().find()` to fetch a single style.

### No template literals (backticks) in connector scripts
- **Problem:** Backtick strings cause connector parsing failures — the connector treats the backtick as a special character.
- **Resolution:** Use string concatenation: `"display: grid;\n" + "gap: var(--space-m);"`.
- **Rule:** Never use backticks in any script sent through the etch-connector. Always `"string" + "\n" + "concatenation"`.

### Loop item context is `{item.*}` — NOT `{this.*}`
- **Problem:** Inside `etch/loop` child blocks, `{this.*}` expressions do not resolve to loop items.
- **Resolution:** The variable name is whatever `itemId` is set to on the loop block. Default convention is `{item.*}` (or `{post.*}` if `itemId: "post"`). `{this.*}` is for **templates** only.
- **Rule:** Loops use `{item.*}` (or matching `itemId`). Templates use `{this.*}`.

### `loopParams` are definition params — NOT WP_Query args
- **Problem:** Passing WP_Query args (`post_type`, `posts_per_page`) to `loopParams` on the block does nothing — they are loop definition params, not query args.
- **Resolution:** WP_Query args go in the loop *definition*: `etch.loops.add({ key, name, global, config: { type: "wp-query", args: { post_type: "post", ... } } })`. `loopParams` on the block passes runtime parameter values to the loop definition's `$params`.
- **Rule:** Never put WP_Query args in `loopParams`. Create the loop definition first via `etch.loops.add()`, then reference it by `loopId`.

### `conditionString` uses `user.loggedIn` — not `user.logged_in`
- **Problem:** `{user.logged_in}` is snake_case and does not resolve. Condition never evaluates correctly.
- **Resolution:** All user context keys are camelCase: `user.loggedIn`, `user.displayName`, `user.firstName`, etc.
- **Rule:** Dynamic data keys in Etch are camelCase. Never use underscores in built-in context keys.

### `.section` and `.container` classes are unnecessary and risky
- **Problem:** Adding `class="section"` to `<section>` elements and `class="container"` to container `<div>` elements is redundant — Etch's built-in defaults (via `data-etch-element`) already apply section padding and container max-width. Worse, if custom CSS is later written targeting `.section`, it will affect every section on the site (global collision risk).
- **Resolution:** Create sections and containers with no class unless you need to modify the defaults. For background changes, use ACSS modifier classes: `bg--ultra-dark`, `bg--primary`. For section-specific custom CSS, use a descriptive unique class: `.hero`, `.services-grid`, `.cta-banner` — never `.section`.
- **Rule:** `tag: "section", attributes: {}` — no `.section` class. `tag: "div", attributes: {}` — no `.container` class. Only add classes when you have a specific reason.

### `--radius-pill` does not exist in ACSS v4
- **Problem:** `var(--radius-pill)` is a v3 token — it is not generated in v4.
- **Resolution:** Use `var(--radius-circle)` for fully round, `var(--radius-50)` for 50%, `var(--radius-none)` for zero, or the standard scale `--radius-xs` through `--radius-xxl`.
- **Rule:** Never use `--radius-pill`. Use `--radius-circle` for pill/circle shapes.

### `link--{color}` classes removed in ACSS v4
- **Problem:** Link color utility classes from v3 (`link--primary`, `link--accent`, etc.) do not exist in v4.
- **Resolution:** Style anchor links via custom CSS using ACSS color variables (`color: var(--primary)`), or target via selector in a style rule.
- **Rule:** No `link--*` utility classes in v4.

### Section spacing uses `--section-space-*` — NOT `--space-*`
- **Problem:** Using `var(--space-xl)` for section `padding-block` uses the general spacing scale, not the dedicated section spacing scale.
- **Resolution:** Use `var(--section-space-xl)` (and the full `--section-space-xs/s/m/l/xl/xxl` scale) for section-level padding.
- **Rule:** `padding-block: var(--section-space-xl)` for sections. `var(--space-*)` for component-level spacing (gaps, padding inside cards, etc.).

---

## Log Format (for future entries)

```markdown
## [YYYY-MM-DD] — [session topic or site name]

### [Short discovery title]
- **Problem:** What went wrong or was unexpected
- **Resolution:** What worked instead
- **Rule:** One-line rule for future sessions
```
