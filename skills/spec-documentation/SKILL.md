---
name: spec-documentation
description: Maintain repository documentation after implementation changes. Detect documentation drift, migrate spec artifacts into canonical docs folders, enforce frontmatter metadata, and preserve contracts/rules/data-model links for fast agent retrieval.
version: 1.0.0
license: MIT
metadata:
  category: agent-skill
  language: en
  stability: stable
  tags: documentation, specs, architecture, contracts, frontmatter
---

# Spec Documentation

## Purpose

Keep documentation aligned with implementation and planning artifacts, and provide deterministic discovery of where docs live, by applying canonical docs structure, frontmatter schema, migration workflow, and lookup guidance.

## When to apply

Use this skill when:

- Implementation is complete and documentation may need updates.
- A user explicitly asks for doc updates with no additional context.
- A user references a spec-like file or spec-like folder for migration.
- A repository needs normalized docs metadata and canonical docs layout.
- A user asks where specific docs live (for example rules, contracts, architecture, runbooks, domain docs, setup docs).

Do not use this skill when:

- The task is only code implementation and no docs are changed.
- The repository intentionally uses a different documented docs convention.

## Inputs

Required:

- Repository file tree.
- Existing docs under `docs/` (if present).
- Any referenced spec files/folders from the user request.

Optional:

- Existing `docs/AGENTS.md` override policy.
- Design system references in `docs/09_REFERENCE/design-system/` (create only when needed).

## Workflow

1. Resolve policy source order:
   - If `docs/AGENTS.md` exists, treat it as override for docs behavior.
   - Otherwise follow this skill policy in `AGENTS.md`.
2. Detect whether request targets:
   - post-implementation sync,
   - standalone spec file migration,
   - spec-folder migration,
   - or docs discovery.
3. Ensure canonical `docs/` top-level structure exists.
4. Migrate/update docs while preserving original intent and constraints.
5. Add or normalize frontmatter using matching template per `doc_type`.
6. Apply deprecation rules (`status: deprecated` for fully deprecated docs).
7. Remove migrated source spec files/folders when migration is complete.
8. For discovery requests, return concrete canonical paths and mention expected destination paths for missing docs.
9. Verify links/cross-references and summarize changes.

## Files

- `AGENTS.md`: bundled authoritative rules for this skill.
- `templates/`: frontmatter templates for each supported doc type.
- `scripts/generate_agents.mjs`: rebuild `AGENTS.md` from `/rules/[0-9]*.md`.
