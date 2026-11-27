# Figma design → Etch Build Workflow

Last Updated: 2026-06-25

## Overview

This document describes the complete workflow for designing in figma and building the result in Etch via Claude Code.

## The Workflow

```text
1. Design in figma
          ↓
2. Copy node reference from figma
          ↓
3. Give node + instruction to Claude Code
          ↓
4. Claude Code analyzes design intent
          ↓
5. Claude Code connects to Etch via Connector
          ↓
6. Claude Code builds blocks via Etch Public API
          ↓
7. Review in Etch builder — iterate or approve
          ↓
8. Save and publish
```

---

## Step 1: Design in figma



**Best practices for designing with Etch/ACSS in mind:**

- Design with a consistent spacing scale in mind (ACSS's fluid scale)
- Use a defined color palette (will map to ACSS color variables)
- Design sections with clear hierarchy: section → container → content
- Use common patterns: hero, features grid, testimonials, CTA, footer

---

## Step 2: Copy Node Reference

In figma:

1. Select the element or section you want to build
2. Right-click → Copy (or Cmd/Ctrl+C)
3. This copies the **node reference ID** to your clipboard

The node ID identifies the specific design element and allows Claude Code to query its design data.

---

## Step 3: Give Claude Code the Instruction

In Claude Code, provide:

**Option A — Node ID only (if figma integration active):**

```text
Build node [paste-node-id-here]
```

**Option B — Node ID + context:**

```text
Build node [node-id]. This is the "Features" section on the home page.
Place it after the hero section.
```

**Option C — Screenshot + description:**

```text
[Attach screenshot]
Build this section. It's a 3-column feature grid with a dark blue
background. Each card has an icon, heading, and 2-line description.
```

**Option D — Verbal description:**

```text
Build a testimonials section with 3 testimonial cards in a grid,
a section intro with heading "What Our Clients Say", dark background.
Use the testimonial component from this Etch project.
```

---

## Step 4: How Claude Code Analyzes the Design

Claude Code will:

1. **Identify the section type** (hero, features, testimonials, CTA, pricing, etc.)
2. **Map design elements to semantic HTML:**
   - Full-width band → `<section>` (no `.section` class needed — Etch defaults handle padding)
   - Content area → `<div>` (no `.container` class needed — Etch defaults handle max-width)
   - Heading + subheading → `<div class="section-intro">`
   - Card grid → `<div class="features-grid">` with CSS grid
   - Individual card → `<article>` or component reference
3. **Map colors to ACSS variables:**
   - Dark background → contextual `class="bg--dark"` / `bg--ultra-dark"` (flips foreground); a specific brand color → `class="bg--primary"` (background only)
   - Light background → `class="bg--ultra-light"`
4. **Map spacing to ACSS variables:**
   - Large section padding → `var(--section-space-xl)` or `var(--section-space-xxl)` (section-specific spacing scale — NOT the general `--space-*` tokens)
   - Card gap → `var(--space-m)` or `var(--space-l)`
5. **Check for existing components** to reuse rather than building from scratch
6. **Construct the block JSON** following Etch conventions — no `.section` or `.container` classes on `<section>` or container `<div>` (Etch defaults handle those)
7. **Write any needed CSS styles** using ACSS variables

---

## Step 5: Connecting to Etch

Before building, ensure the Etch Connector is active.

**One-time setup (per site):**

1. Open your WordPress site in the Etch builder
2. Settings → AI → AI Connector → Enable
3. Click the sparkles button in the Etch toolbar (it waits for connection)

**Connect from Claude Code — paste this into chat:**

```bash
npx @digital-gravy/etch-connector serve
```

Claude Code runs this automatically. Once connected, the sparkles button lights up.

**Connector persistence:** The connection stays alive as long as the original Claude Code chat is open. You do NOT need to re-run it for new chats — only re-run if the original chat was closed.

---

## Step 6: Claude Code Builds the Blocks

Claude Code writes JavaScript scripts against the `etch` global to create page structure.

**Example — Building a 3-column features section:**

```js
// Create section — no .section class needed (Etch defaults handle padding)
// Only add bg or modifier classes if needed
const sectionId = etch.blocks.create({
  type: "etch/element",
  version: 1,
  context: { name: "Features Section" },
  children: [],
  tag: "section",
  attributes: { class: "bg--primary" }  // bg--primary for brand color bg; omit entirely if no bg needed
});

// Create container — no .container class needed (Etch defaults handle max-width)
const containerId = etch.blocks.create(
  { type: "etch/element", version: 1, context: {}, children: [], tag: "div", attributes: {} },
  sectionId
);

// Create section-intro
const introId = etch.blocks.create(
  { type: "etch/element", version: 1, context: {}, children: [], tag: "div", attributes: { class: "section-intro" } },
  containerId
);

// Heading: etch/element for the tag + etch/text for the text inside
const h2Id = etch.blocks.create(
  { type: "etch/element", version: 1, context: {}, children: [], tag: "h2", attributes: {} },
  introId
);
etch.blocks.create(
  { type: "etch/text", version: 1, context: {}, children: [], text: "Our Features" },
  h2Id
);

// Create feature grid with CSS style
const gridId = etch.blocks.create(
  { type: "etch/element", version: 1, context: {}, children: [], tag: "div", attributes: { class: "features-grid" } },
  containerId
);

// styles.create is POSITIONAL (selector, css) — NOT an object. Use string concat, not backticks.
etch.styles.create(
  ".features-grid",
  "display: grid;\n" +
  "grid-template-columns: var(--grid-3);\n" +
  "gap: var(--grid-gap);"
);

// Add feature card components
const features = [
  { heading: "Speed", description: "Lightning fast" },
  { heading: "Security", description: "Enterprise-grade" },
  { heading: "Scale", description: "Grows with you" }
];

// IMPORTANT: attributes keys MUST match declared component properties exactly.
// An unknown key throws INVALID_ARGUMENT. Always call etch.components.list() first
// to confirm the component exists and check its properties schema.
// componentId: 42 is illustrative — replace with the actual ID from components.list().
for (const feat of features) {
  etch.blocks.create(
    { type: "etch/component", version: 1, context: {}, children: [], componentId: 42, attributes: feat },
    gridId
  );
}

// Persist all changes
await etch.saveAsync();
```

---

## Step 7: Review and Iterate

After Claude Code builds:

1. **Review in Etch builder** — the section appears immediately
2. **Check responsiveness** — resize browser or use Etch's responsive controls
3. **Iterate with natural language:**
   - "The heading font size should be larger"
   - "Add more gap between the cards"
   - "The background should use bg--ultra-light instead"
   - "Replace the custom header with the section-intro component"
4. **Surgical edits** — Claude Code can target specific elements by `data-etch-id`
5. **Undo** — Use Ctrl+Z in Etch builder to step back through any changes

---

## Step 8: Commit and Publish

Once satisfied:

1. Click **Save** in Etch builder (or `await etch.saveAsync()` was already called)
2. Preview on frontend
3. Publish the page in WordPress

---

## Common Section Patterns

### Hero Section

```text
section.hero              ← descriptive class for any custom CSS; no .section needed
  div                     ← no .container class; Etch defaults apply max-width
    div.hero-content (flex, column or row)
      div.hero-text
        h1 (page title / main headline)
        p.lead (supporting copy)
        div.hero-cta (flex, gap--s)
          a.btn--primary (primary CTA)
          a.btn--secondary (secondary CTA)
      div.hero-media
        img or video
```

### Features Grid

```text
section [add bg--* class only if background needed]
  div
    div.section-intro
      h2 (section heading)
      p (optional subheading)
    div.features-grid (grid--3, gap--l)
      article.feature-card × N
        [icon]
        h3.feature-card__title
        p.feature-card__desc
```

### Testimonials

```text
section
  div
    div.section-intro
      h2
    div.testimonials-grid (grid--3, gap--m)
      article.testimonial × N
        blockquote
          p (quote text)
          footer
            cite (name, title)
```

### CTA Banner

```text
section.bg--primary  [background-only color; or bg--dark for contextual]
  div
    div.cta-inner (flex, space-between or centered)
      div.cta-text
        h2
        p
      a.btn--primary-light  (or btn--neutral-light)
```

---

## Training Rules for Claude Code

When building for Etch + ACSS, Claude Code must:

1. **Always use semantic HTML tags** — `section`, `article`, `nav`, `figure`, `aside` over `div`
2. **Always use ACSS variables** for spacing, color, typography — never raw px/hex values
3. **Always check for existing components** before building new structures
4. **Use `var(--grid-N)` for grid layouts** — never `repeat(N, 1fr)`
5. **Use `bg--*` classes** for backgrounds (they auto-set foreground via color relationships)
6. **Do NOT add `.section` or `.container` classes** — Etch defaults handle section padding and container max-width. Only add modifier classes (`bg--*`, `section--xl`) or descriptive custom classes (`.hero`, `.features-grid`) when needed
7. **Use `section-intro` pattern** for section headings
8. **Write mobile-first CSS** when media queries are needed
9. **Prefer container queries** over media queries for component responsiveness
10. **Call `await etch.saveAsync()`** after all block/style mutations
