# Rule: Migration Behavior

This rule defines migration behavior for spec artifacts.

## Requirement

### Standalone spec-like file

When user points to a single file that appears spec-like:

1. Move content into canonical `docs/` location.
2. Preserve meaning and constraints; only adapt structure for destination doc type.
3. Add/normalize frontmatter using correct template.
4. Delete original standalone file.

If the referenced file is `spec.md` and its parent appears to be a spec folder
with sibling artifacts (for example `research.md`, `data-model.md`, `contracts/`):

1. Treat as `spec-folder migration` instead of single-file migration.
2. Detect sibling artifacts and apply spec-folder migration policy in the same pass.
3. Remove the original spec folder after successful migration.

### Spec folder with sibling artifacts

When user points to a spec folder containing siblings like `spec`, `research`,
`data-model`, `contracts`:

1. Migrate only canonical artifacts directly:
   - `spec.md`
   - `data-model.md`
   - `contracts/*`
2. Retire all other files in the source spec folder (remove them from source and do not copy as-is).
3. If retired files contain useful content that fits canonical docs structure, extract/split/transform that content into the appropriate destination docs.
4. Preserve technical intent while transforming extracted content.
5. Remove source spec folder after successful migration.
6. Update links/references in migrated docs so they do not point to retired or removed files.

Canonical filename expectations during migration:

- Capability/domain-level specification docs should use `spec.md` as filename.
- Keep canonical migrated artifact names stable when possible (`spec.md`,
  `data-model.md`, `contracts/*`) unless destination contract/type rules require
  split by interface type.

Retired non-canonical files:

- Non-canonical files from spec folders (for example `research.md`,
  `quickstart.md`, `plan.md`, `tasks.md`) are retired by default.
- They are not copied over 1:1.
- Their relevant content may be transformed and merged into canonical docs
  locations when it improves documentation quality and retrieval.
- Any links that previously targeted retired files must be removed, rewritten, or
  redirected to valid canonical docs targets.
