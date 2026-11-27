# Upstream Docs — Sync Manifest

## Last Synced
2026-06-25

## Repos

| Repo | Local Path | Docs Path | Ignore |
|------|-----------|-----------|--------|
| [automatic.css-docs](https://github.com/Digital-Gravy/automatic.css-docs) | `upstream/acss-docs/` | `upstream/acss-docs/docs/` | `versioned_docs/` (V3 — ignore entirely) |
| [etch-docs](https://github.com/Digital-Gravy/etch-docs) | `upstream/etch-docs/` | `upstream/etch-docs/docs/docs/` | `docs/blog/`, `docs/src/`, `docs/scripts/`, `docs/static/` |

## Refresh Instructions

If `Last Synced` is more than 7 days ago, run the following before building, then update the date above:

```powershell
git -C "C:\Users\admin\.claude\training\etch-acss\upstream\acss-docs" pull
git -C "C:\Users\admin\.claude\training\etch-acss\upstream\etch-docs" pull
```

## Source of Truth Hierarchy

1. **`upstream/acss-docs/docs/`** — official ACSS v4 docs (Docusaurus source, maintained by Kevin Geary / Digital Gravy). Current version only — ignore `versioned_docs/version-3.0/` entirely.
2. **`upstream/etch-docs/docs/docs/`** — official Etch docs (includes TypeScript interfaces for the public API — treat these as authoritative signatures).
3. **`reference/acss-complete-reference.md`** — generated from the live `framework.json` (ACSS v4.0.0-rc-3). Use this to verify that a class or variable actually exists in the installed framework.
4. **`training/`** — curated gotchas, verified corrections, and workflow patterns on top of the above.

## Key Rules

- **ACSS**: V4 only. No `color-` prefix on variables (`var(--primary)` not `var(--color-primary)`). Default scale is `xs s m l xl xxl` — do not assume `2xl`/`3xl` unless the site's settings confirm extended scale is on.
- **Etch**: Use TypeScript interfaces in `public-api/` as authoritative method signatures. If a method isn't in those files, it doesn't exist.
- **V3 docs**: Treat as non-existent. Do not read from `versioned_docs/version-3.0/` or apply any V3 pattern.
- **Deprecated features**: Treat as non-existent. John builds new sites only.
