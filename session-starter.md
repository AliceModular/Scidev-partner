# Session starter

Paste this at the top of each new Claude Code chat (a new chat always needs the serve command again).

---

Start the Etch Connector: run `npx @digital-gravy/etch-connector serve`, then read
`etch-connector --help` in full before you touch a tab.

Before writing any CSS, resolve the real ACSS variable names from context7 (ACSS library
`/websites/automaticcss`, `use context7`). Don't guess token names. Before creating blocks, confirm the
real block-type strings and method names from the Etch Public API docs
(https://docs.etchwp.com/public-api). The API is 0.x and experimental, so feature-detect rather than
assume.

Follow every convention in CLAUDE.md: flat element-level BEM with no class prefix, ACSS
variables for all design values, semantic structure with the right Etch roles, accessibility defaults,
ACSS button classes (no button CSS).

Work one section or component at a time. Read the current document state and return it before you
mutate. Batch related block/style edits, then `await etch.saveAsync()` once. After saving, confirm the
change landed. Flag anything you inferred. Stop and ask before anything destructive or before touching a
shared component or global stylesheet.

The tab I'm working in is: scidev (connects as `scidev-partner.tempurl.host`). Treat it as production unless I tell you it's
staging.

First task: **[describe what you want built]**
