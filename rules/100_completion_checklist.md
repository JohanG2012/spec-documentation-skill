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
- When a referenced `spec.md` was inside a spec folder, sibling artifacts were also migrated (`research`, `data-model`, `contracts`) or explicitly reported missing.
- Migrated capability/domain specification docs use canonical filename `spec.md`.
- For discovery requests, returned results include concrete canonical doc paths in priority order.
- For missing docs, expected canonical destination paths are stated.
- Newly created docs folders are required by the task and contain real documentation content.
- No `.gitkeep` placeholder files were introduced for docs scaffolding.
