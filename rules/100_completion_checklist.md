# Rule: Completion Checklist

This rule defines mandatory checks before finishing documentation work.

## Requirement

Before completion, verify:

- Canonical `docs/` structure exists or was intentionally preserved.
- Updated docs include valid frontmatter.
- Required type-specific metadata blocks exist.
- Links between rules/contracts/data-model/spec/ADR docs are valid.
- Deprecation status and deprecated sections are correct.
- Migrated source artifacts were removed when required.
- When a referenced `spec.md` was inside a spec folder, canonical artifacts (`spec.md`, `data-model.md`, `contracts/*`) were migrated or explicitly reported missing.
- Non-canonical files in migrated spec folders were retired (not copied as-is), unless their content was transformed into canonical docs.
- Migrated capability/domain specification docs use canonical filename `spec.md`.
- Docs links were validated so `docs/` files do not reference missing/removed files.
- For discovery requests, returned results include concrete canonical doc paths in priority order.
- For missing docs, expected canonical destination paths are stated.
- Newly created docs folders are required by the task and contain real documentation content.
- No `.gitkeep` placeholder files were introduced for docs scaffolding.
