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
2. Detect and migrate sibling artifacts in the same pass.
3. Remove the original spec folder after successful migration.

### Spec folder with sibling artifacts

When user points to a spec folder containing siblings like `spec`, `research`, `data-model`, `contracts`:

1. Migrate all relevant artifacts as-is.
2. Split only when required to align with capability/domain structure.
3. Preserve original text intent; do not rewrite technical meaning.
4. Remove source spec folder after successful migration.

Canonical filename expectations during migration:

- Capability/domain-level specification docs should use `spec.md` as filename.
- Keep sibling artifact names stable when possible (`research.md`,
  `data-model.md`, `contracts/*`) unless a destination contract requires
  type-based split.
