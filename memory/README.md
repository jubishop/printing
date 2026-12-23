# Memory

Long-lived repository notes for agents and humans: hardware facts, user
preferences, validated workflows, troubleshooting lessons, and external
references.

Memory is not auto-loaded. Discover pages with `bin/knowledge`. Before writing,
search first and update an existing related page when possible. If configured
QMD fails, follow the [failure policy](../docs/foundation/knowledge-search.md#search-failures);
do not silently substitute another search tool.

## Index

- [X2D setup](x2d-setup.md) — stable hardware capabilities and verification
  boundaries.
- [Filament inventory](filament-inventory.md) — Bambu materials, color codes,
  purchased quantities and the latest confirmed spool colors.
- [Usual spool-center desiccant holder](spool-desiccant-holder.md) — Jubi's
  confirmed red holder model and saved setup for repeat prints.
- [MakerWorld workflow](makerworld-workflow.md) — Handy-first routing and the
  complete profile preflight.
- [Build-plate-holder PETG case](cases/2026-07-27-build-plate-holder.md) — warp,
  likely layer shift, and dual-nozzle support-interface routing.
- [X2D/P2S poop-bin preflight](cases/2026-07-28-poop-bin.md) — a support-free
  profile appropriately routed to Handy.
- [X2D no-logo toolbox preflight](cases/2026-07-28-toolbox.md) — exact 3MF
  inspection and plate selection.
- [IKEA SKADIS tool-holder preflight](cases/2026-07-31-skadis-tool-holder.md) —
  cross-printer Handy conversion and comparison of two support-free profiles.
- [SKÅDIS Firm-Grip Clip PETG validation](cases/2026-08-07-skadis-firm-grip-clip.md) —
  same-height four-pack failure followed by a successful slower single-clip
  validation.
- [SKÅDIS paddle-holder validation](cases/2026-11-02-skadis-paddle-holder.md) —
  an existing model holds the user's paddle after adding supports and routing
  dedicated interfaces in Studio.

## Scope

Use memory for:

- User preferences, feedback, and corrections.
- Stable hardware capabilities and recurring workflow constraints.
- Validated diagnostic approaches and reusable failure lessons.
- Dated case histories that explain why a rule exists.
- Pointers to upstream profiles, documentation, and tools.

Do not use memory for:

- Session tasks and blockers; keep those in the chat. Use `docs/` for progress
  on active print iterations. This repository has no GitHub issue or
  planned-print queue.
- A full record of every print; use `prints/`.
- Model files or generated slicer output; use `models/` subject to its policy.
- Facts that can be derived directly from a checked-in artifact.
- Secrets, device identifiers, account data, private paths, or other details
  unsuitable for a public repository.

## Format

Each memory page is one Markdown file with frontmatter:

```yaml
---
name: kebab-case-slug
description: one-line summary used in search results
type: user | feedback | project | reference
status: active | resolved # project notes only; omit for other types
---
```

Types:

- `user`: user facts and preferences.
- `feedback`: corrections and validated ways of working.
- `project`: non-derivable ongoing context. Use absolute dates and include
  `status`.
- `reference`: stable external facts, diagnostic knowledge, and case history.

For `feedback` and `project` pages, lead with the rule or fact and then explain:

```text
**Why:** the evidence, past incident, constraint, or strong preference.

**How to apply:** when and where the guidance takes effect.
```

Use `[[page-name]]` to cross-link memory pages. Keep this index updated whenever
a page is added, moved, or removed.

## Page organization

Keep each page focused on one topic. Review a long page before adding more;
split independent topics into linked pages when that improves reading and
maintenance. Preserve the rule, reason, and evidence together. Follow the
[Markdown guidance](../docs/foundation/engineering-policy.md#markdown-pages).

## Archive

Move stale or superseded notes into `memory/archive/`. A resolved `project`
page must have `status: resolved`. Archived pages stay in Git history but are
excluded from qmd indexing so outdated guidance does not compete with active
knowledge.
