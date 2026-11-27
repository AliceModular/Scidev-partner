# Etch Build Skill — Setup Guide for Claude Code

A Claude Code skill for building WordPress pages and sections using the [Etch](https://etchwp.com) page builder and [Automatic CSS](https://automaticcss.com) framework. Designed for AI-assisted builds via the Etch Connector.

Created by John Chvatal / [Trinity Aviation Solutions](https://trinityaviationsolutions.com)

---

## What You Get

- Claude Code reads official Etch and ACSS documentation **directly from GitHub** — always current
- A curated **gotchas layer** that corrects API quirks and undocumented behaviors discovered in real builds
- A **session learnings log** that persists hard-won API discoveries across Claude Code sessions so the AI never relearns the same lesson twice
- **Weekly auto-sync** of official documentation (built into the skill — no cron required)
- Verified API patterns for `etch.blocks`, `etch.styles`, `etch.components`, `etch.loops`, and more

## How It Works

```
Official Etch docs (GitHub)  ─┐
Official ACSS docs (GitHub)  ─┼─→  Claude reads docs at build time
                              │
Curated training files       ─┤─→  Gotchas layer (corrections + patterns)
                              │
Session learnings log        ─┘─→  Persisted discoveries from real builds
```

The skill checks the upstream documentation age every session. If older than 7 days, it auto-pulls from GitHub before building.

---

## Prerequisites

| Tool | Purpose | Install |
|------|---------|---------|
| [Claude Code](https://claude.ai/code) | The AI assistant this skill runs in | See Claude Code docs |
| Git | Cloning and syncing docs repos | [git-scm.com](https://git-scm.com) |
| Node.js (LTS) | Running the Etch Connector | [nodejs.org](https://nodejs.org) |
| Etch plugin | WordPress page builder | [etchwp.com](https://etchwp.com) |
| Automatic CSS plugin | CSS framework | [automaticcss.com](https://automaticcss.com) |

### Etch Connector

The Etch Connector is a WebSocket bridge that lets Claude Code talk to the live Etch builder:

```bash
npm install -g @digital-gravy/etch-connector
```

Or use `npx @digital-gravy/etch-connector serve` without a global install.

---

## Official Documentation Repositories

These are the live source-of-truth docs maintained by Digital Gravy / Kevin Geary:

- **ACSS docs:** https://github.com/Digital-Gravy/automatic.css-docs
- **Etch docs:** https://github.com/Digital-Gravy/etch-docs

The skill clones and reads these directly. Do not use scraped or static copies.

---

## Folder Structure

Everything lives inside your Claude Code user directory. On Windows: `C:\Users\{username}\.claude\`

```
.claude/
├── skills/
│   └── etch-build/
│       └── skill.md                    ← The skill (install this)
│
└── training/
    └── etch-acss/
        ├── CLAUDE.md                   ← Instructions for Claude in this directory
        ├── etch-build-learnings.md     ← Session learnings log (auto-appended)
        │
        ├── upstream/                   ← Git clones of official docs
        │   ├── CLAUDE.md               ← Sync manifest (last-synced date)
        │   ├── acss-docs/              ← git clone of automatic.css-docs
        │   └── etch-docs/              ← git clone of etch-docs
        │
        ├── reference/                  ← Optional: live CSS exports from real sites
        │   ├── acss-complete-reference.md
        │   └── {site}-automatic.css
        │
        └── training/                   ← Curated gotchas layer
            ├── 01-philosophy-and-methodology.md
            ├── 02-acss-design-system.md
            ├── 03-etch-block-structure.md
            ├── 04-etch-public-api.md
            └── 05-paper-to-etch-workflow.md
```

---

## Setup

> **Path note:** Replace `{username}` with your Windows username throughout. On Mac/Linux, use `~/.claude/` instead of `C:\Users\{username}\.claude\`.

### Step 1 — Create the Folder Structure

**Windows (PowerShell):**

```powershell
$base = "$env:USERPROFILE\.claude"
New-Item -ItemType Directory -Force "$base\skills\etch-build"
New-Item -ItemType Directory -Force "$base\training\etch-acss\upstream"
New-Item -ItemType Directory -Force "$base\training\etch-acss\reference"
New-Item -ItemType Directory -Force "$base\training\etch-acss\training"
```

**Mac/Linux (bash):**

```bash
mkdir -p ~/.claude/skills/etch-build
mkdir -p ~/.claude/training/etch-acss/upstream
mkdir -p ~/.claude/training/etch-acss/reference
mkdir -p ~/.claude/training/etch-acss/training
```

---

### Step 2 — Clone the Official Documentation

**Windows (PowerShell):**

```powershell
$upstream = "$env:USERPROFILE\.claude\training\etch-acss\upstream"
git clone https://github.com/Digital-Gravy/automatic.css-docs "$upstream\acss-docs"
git clone https://github.com/Digital-Gravy/etch-docs "$upstream\etch-docs"
```

**Mac/Linux (bash):**

```bash
upstream=~/.claude/training/etch-acss/upstream
git clone https://github.com/Digital-Gravy/automatic.css-docs $upstream/acss-docs
git clone https://github.com/Digital-Gravy/etch-docs $upstream/etch-docs
```

**What to ignore in the clones:**

| Path | Reason |
|------|--------|
| `upstream/acss-docs/versioned_docs/version-3.0/` | ACSS V3 — pre-Etch era, incompatible |
| `upstream/etch-docs/docs/blog/` | Blog posts, not API docs |
| `upstream/etch-docs/docs/src/` | Docusaurus source, not content |

---

### Step 3 — Create the Sync Manifest

Create `upstream/CLAUDE.md` — the skill reads this first every session to check if a git pull is needed.

**File: `.claude/training/etch-acss/upstream/CLAUDE.md`**

```markdown
# Upstream Docs — Sync Manifest

## Last Synced
YYYY-MM-DD

## Repos

| Repo | Local Path | Docs Path | Ignore |
|------|-----------|-----------|--------|
| [automatic.css-docs](https://github.com/Digital-Gravy/automatic.css-docs) | `upstream/acss-docs/` | `upstream/acss-docs/docs/` | `versioned_docs/` (V3 — ignore entirely) |
| [etch-docs](https://github.com/Digital-Gravy/etch-docs) | `upstream/etch-docs/` | `upstream/etch-docs/docs/docs/` | `docs/blog/`, `docs/src/`, `docs/scripts/`, `docs/static/` |

## Refresh Instructions

If `Last Synced` is more than 7 days ago, run the following before building, then update the date above:

**Windows:**
```powershell
git -C "$env:USERPROFILE\.claude\training\etch-acss\upstream\acss-docs" pull
git -C "$env:USERPROFILE\.claude\training\etch-acss\upstream\etch-docs" pull
```

**Mac/Linux:**
```bash
git -C ~/.claude/training/etch-acss/upstream/acss-docs pull
git -C ~/.claude/training/etch-acss/upstream/etch-docs pull
```

## Source of Truth Hierarchy

1. **`upstream/acss-docs/docs/`** — official ACSS v4 docs (Docusaurus source, maintained by Kevin Geary / Digital Gravy). Current version only — ignore `versioned_docs/version-3.0/` entirely.
2. **`upstream/etch-docs/docs/docs/`** — official Etch docs (includes TypeScript interfaces for the public API — treat these as authoritative signatures).
3. **`reference/acss-complete-reference.md`** — generated from the live `framework.json` (ACSS v4). Use this to verify that a class or variable actually exists in the installed framework.
4. **`training/`** — curated gotchas, verified corrections, and workflow patterns on top of the above.

## Key Rules

- **ACSS**: V4 only. No `color-` prefix on variables (`var(--primary)` not `var(--color-primary)`). Default scale is `xs s m l xl xxl` — do not assume `2xl`/`3xl` unless the site's settings confirm extended scale is on.
- **Etch**: Use TypeScript interfaces in `public-api/` as authoritative method signatures. If a method isn't in those files, it doesn't exist.
- **V3 docs**: Treat as non-existent. Do not read from `versioned_docs/version-3.0/` or apply any V3 pattern.
- **Deprecated features**: Treat as non-existent.
```

> **After creating the file:** Update `YYYY-MM-DD` to today's date.

---

### Step 4 — Create the Session Learnings Log

Create `etch-build-learnings.md` — the skill reads this every session and appends new API discoveries to it automatically. This is the system's long-term memory for things the official docs don't say.

**File: `.claude/training/etch-acss/etch-build-learnings.md`**

```markdown
# Etch Build Session Learnings

A running log of API behaviors, gotchas, and corrections discovered during actual build sessions.
Read this at the start of every build session (after the upstream sync check).
Append new discoveries at the end of each session using the format below.

---

## Log Format (for future entries)

```markdown
## [YYYY-MM-DD] — [session topic or site name]

### [Short discovery title]
- **Problem:** What went wrong or was unexpected
- **Resolution:** What worked instead
- **Rule:** One-line rule for future sessions
```
```

> The companion training files in this repo include a pre-populated version of this file covering verified API behaviors from ACSS v4.0 and Etch v1.5+. You can copy those entries in.

---

### Step 5 — Create the Training Directory CLAUDE.md

This file gives Claude Code context and non-negotiable rules whenever it's working in the `etch-acss` directory.

**File: `.claude/training/etch-acss/CLAUDE.md`**

```markdown
# Etch + Automatic CSS Training — Claude Code Instructions

This project contains training material for building WordPress websites with Etch (page builder)
and Automatic CSS (CSS framework). When working in this directory, follow all instructions below.
When building Etch pages via the Etch Connector, these rules are absolute.

---

## Project Context

- **Builder:** Etch (etchwp.com) — custom Gutenberg block-based page builder
- **CSS Framework:** Automatic CSS (automaticcss.com) — generates CSS variables and utility classes
- **AI Bridge:** Etch Connector (`npx @digital-gravy/etch-connector serve`) — JS eval bridge to live Etch builder

### Key Reference Files in This Repo

| File/Folder | Purpose |
| --- | --- |
| `upstream/CLAUDE.md` | Sync manifest — check this first; pull if last_synced > 7 days |
| `upstream/acss-docs/docs/` | Official ACSS v4 docs (git clone, live source of truth) |
| `upstream/etch-docs/docs/docs/` | Official Etch docs with authoritative TS interfaces (git clone) |
| `etch-build-learnings.md` | Persistent log of API discoveries from real build sessions |
| `reference/acss-complete-reference.md` | Generated from live framework.json — verify class/var existence here |
| `training/01-philosophy-and-methodology.md` | Core philosophy: content-first, semantic HTML, ACSS-first |
| `training/02-acss-design-system.md` | Curated ACSS variables and utility classes + corrections |
| `training/03-etch-block-structure.md` | Curated block structure reference + corrections |
| `training/04-etch-public-api.md` | Curated API reference + verified corrections |
| `training/05-paper-to-etch-workflow.md` | Full paper.design → Etch workflow |

**Ignore:** `upstream/acss-docs/versioned_docs/` — ACSS V3, pre-Etch era, treat as non-existent.

---

## Non-Negotiable CSS Rules

**Always use ACSS custom properties. Never use raw values.**

```css
/* CORRECT — color vars have NO 'color-' prefix */
padding-block: var(--section-space-xl);  /* section padding uses --section-space-* not --space-* */
gap: var(--space-m);
font-size: var(--text-l);
color: var(--primary);
border-radius: var(--radius-m);

/* WRONG — never do this */
padding-block: 64px;
color: var(--color-primary);  /* the 'color-' prefix does not exist in ACSS v4 */
border-radius: var(--radius-pill);  /* --radius-pill is v3; use --radius-circle */
```

> **Scale caveat:** the default ACSS spacing/type scale is `xs, s, m, l, xl, xxl`. Extended sizes
> exist only if enabled per site — verify before using.

---

## Non-Negotiable HTML Rules

**Use semantic elements — never default to `<div>`.**

**Section/container pattern — NO `.section` or `.container` classes:**

```html
<!-- Etch defaults handle section padding and container max-width automatically -->
<section>
  <div>
    <!-- content here -->
  </div>
</section>

<!-- ACSS modifier classes only when changing defaults -->
<section class="bg--ultra-dark">
  <div><!-- content --></div>
</section>

<!-- Descriptive custom class for section-specific CSS — NOT .section -->
<section class="hero">
  <div><!-- content --></div>
</section>
```

**One `<h1>` per page. Never skip heading levels.**

---

## Non-Negotiable Etch Block Rules

**For Etch API calls:**

1. `etch.components.list()` is **SYNC** — no `await`
2. Use `etch.loops.getAll()` — NOT `etch.loops.list()` (doesn't exist)
3. `etch.styles.create()` takes **positional args** `(selector, css)` — NOT an object
4. No template literals (backticks) in connector scripts — use `"string" + "\n" + "concat"`
5. Always call `await etch.saveAsync()` after block/style mutations
6. Loop child blocks use `{item.*}` — NOT `{this.*}` (which is for templates only)
7. Dynamic data keys are **camelCase**: `user.loggedIn`, `user.displayName` (not `user.logged_in`)

**Block creation template:**

```js
// No .section or .container class — Etch defaults handle padding and max-width
var sectionId = etch.blocks.create({
  type: "etch/element", version: 1,
  context: { name: "Section Name" }, children: [],
  tag: "section",
  attributes: {}  // e.g. { class: "bg--ultra-dark" } if background needed
});

var containerId = etch.blocks.create(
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
4. **Media queries** — only for viewport-level decisions
5. **Mobile-first** — when writing media queries, use `min-width`
```

---

### Step 6 — Install the Skill

Create `skill.md` inside your Claude Code skills directory. This is the file Claude Code reads when you invoke `/etch-build`.

**File: `.claude/skills/etch-build/skill.md`**

> Copy the complete skill.md content from the companion file in this repo.
> The skill is too long to embed here cleanly — it includes ~500 lines of verified API patterns,
> ACSS quick reference, and workflow steps.

**Key things the skill does:**

1. **Step 0:** Reads `upstream/CLAUDE.md` — if last_synced > 7 days, runs `git pull` on both repos and updates the date
2. **Step 0:** Reads `etch-build-learnings.md` — loads all previously discovered API corrections before building
3. **Steps 1–5:** Standard build workflow (read page state → design → build → iterate)
4. **Step 6:** Prompts to append any new API discoveries to `etch-build-learnings.md` before closing

---

### Step 7 — Add the Training Files

The `training/` directory contains curated documentation that sits on top of the upstream docs — covering API gotchas, corrections, and workflow patterns discovered in real builds.

Five files are needed:

| File | Contents |
|------|---------|
| `01-philosophy-and-methodology.md` | Content-first approach, ACSS-first CSS, semantic HTML rules |
| `02-acss-design-system.md` | ACSS v4 variable/class reference with corrections |
| `03-etch-block-structure.md` | Block types, JSON structure, loop/condition patterns |
| `04-etch-public-api.md` | Full `etch.*` namespace reference with verified signatures |
| `05-paper-to-etch-workflow.md` | Complete paper.design → Etch build workflow |

> These files are available as part of this skill package. Copy them into your `training/` directory.
> They are pre-populated with corrections from ACSS v4.0.0-rc-3 and Etch v1.5.3.

---

## Weekly Auto-Sync

### Built-in (recommended)

The skill handles this automatically. Every time you run `/etch-build`, it checks the `Last Synced` date in `upstream/CLAUDE.md`. If it's more than 7 days old, it pulls both repos and updates the date before doing anything else. No scheduled task needed.

### Optional: Windows Task Scheduler (true background sync)

If you want the docs to sync even when you haven't run the skill, create a scheduled task:

**1. Create the sync script**

Save this as `C:\Users\{username}\.claude\training\etch-acss\sync-docs.ps1`:

```powershell
$base = "$env:USERPROFILE\.claude\training\etch-acss"
$manifest = "$base\upstream\CLAUDE.md"

# Pull both repos
git -C "$base\upstream\acss-docs" pull
git -C "$base\upstream\etch-docs" pull

# Update the Last Synced date in the manifest
$today = Get-Date -Format "yyyy-MM-dd"
(Get-Content $manifest) -replace '^\d{4}-\d{2}-\d{2}$', $today | Set-Content $manifest

Write-Host "Etch/ACSS docs synced: $today"
```

**2. Register the scheduled task (weekly on Monday at 9am)**

```powershell
$action = New-ScheduledTaskAction `
  -Execute "powershell.exe" `
  -Argument "-NonInteractive -File `"$env:USERPROFILE\.claude\training\etch-acss\sync-docs.ps1`""

$trigger = New-ScheduledTaskTrigger -Weekly -DaysOfWeek Monday -At 9am

Register-ScheduledTask `
  -TaskName "Etch-ACSS-DocSync" `
  -Action $action `
  -Trigger $trigger `
  -RunLevel Highest `
  -Description "Weekly sync of Etch and ACSS documentation from GitHub"
```

**To verify it registered:**

```powershell
Get-ScheduledTask -TaskName "Etch-ACSS-DocSync"
```

**To run it manually:**

```powershell
Start-ScheduledTask -TaskName "Etch-ACSS-DocSync"
```

### Mac/Linux (launchd or cron)

Add to crontab (`crontab -e`) for weekly Monday sync at 9am:

```cron
0 9 * * 1 bash -c 'git -C ~/.claude/training/etch-acss/upstream/acss-docs pull && git -C ~/.claude/training/etch-acss/upstream/etch-docs pull && sed -i "s/^[0-9]\{4\}-[0-9]\{2\}-[0-9]\{2\}$/$(date +\%Y-\%m-\%d)/" ~/.claude/training/etch-acss/upstream/CLAUDE.md'
```

---

## Usage

### Start a build session

```text
/etch-build
```

Claude Code will:
1. Check and sync docs if needed
2. Load the learnings log
3. Ask what you want to build and on which site

### Connect the Etch Connector

In the Etch builder:
1. Settings → AI → AI Connector → Enable
2. Click the sparkles (✦) button in the Etch toolbar

In Claude Code terminal:
```bash
npx @digital-gravy/etch-connector serve
```

The connector stays alive as long as the Claude Code chat is open. Only re-run if you closed and reopened the chat.

### Check connected tabs

```bash
npx @digital-gravy/etch-connector tabs
```

### Common requests

```text
Build a 3-column features section with dark background for the home page

Build this section [paste screenshot or describe from paper.design]

Add a CTA banner at the bottom with bg--primary background

Update the hero heading font size

Add a testimonials grid with 3 cards using the existing testimonial component
```

---

## The Learnings Log

The log at `etch-build-learnings.md` is the most valuable long-term asset of this system.

**When to log:** Any time the build session surfaces something unexpected — a method that doesn't exist, a class name that's wrong, an API argument that differs from docs.

**When NOT to log:** Expected behavior, things already documented in the upstream docs, or anything you'd find with a quick search.

**Format:**

```markdown
## YYYY-MM-DD — [session topic]

### [Discovery title]
- **Problem:** What went wrong or was unexpected
- **Resolution:** What worked instead
- **Rule:** One-line rule for future sessions
```

**The skill will prompt you to log at the end of every session** where something unexpected happened. You can also log manually — just append to the file.

Over time this file becomes a site-specific, framework-version-specific knowledge base that travels with your Claude Code setup.

---

## Reference Files (Optional)

For the most accurate class/variable verification, you can export live ACSS CSS from real sites and store them in `reference/`:

1. Open a site using ACSS in a browser
2. Find the `automatic.css` stylesheet in DevTools (Sources tab)
3. Copy the full contents
4. Save as `reference/{sitename}-automatic.css`

Also useful: export your ACSS settings (Automatic CSS → Tools → Export Settings) and save as `acss-settings.json` in your site project folder. The skill will read this to understand the site's specific color palette, spacing scale, and radius values.

---

## Updating

When the official Etch or ACSS docs are updated (they're actively maintained):

```bash
# Manual pull
git -C ~/.claude/training/etch-acss/upstream/acss-docs pull
git -C ~/.claude/training/etch-acss/upstream/etch-docs pull
```

Or just run `/etch-build` — the skill will pull automatically if it's been more than a week.

---

## Credits

- **Etch** — [etchwp.com](https://etchwp.com) by Digital Gravy / Kevin Geary
- **Automatic CSS** — [automaticcss.com](https://automaticcss.com) by Kevin Geary
- **Etch Connector** — [npm: @digital-gravy/etch-connector](https://www.npmjs.com/package/@digital-gravy/etch-connector)
- **Official docs repos** — [github.com/Digital-Gravy](https://github.com/Digital-Gravy)
- **This skill** — John Chvatal / Trinity Aviation Solutions

---

Last Updated: 2026-06-25
