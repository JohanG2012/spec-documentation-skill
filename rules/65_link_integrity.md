# Rule: Documentation Link Integrity

This rule ensures documentation links and references stay valid over time.

## Requirement

- Files in `docs/` must not reference files that do not exist.
- Internal links must be updated whenever files are migrated, renamed, split, or retired.
- When a source doc is retired, references to it must be:
  - replaced with a valid canonical destination, or
  - removed when no canonical replacement exists.
- Relative links should resolve from the current file location.

## Forbidden

- Leaving dangling links to removed spec folders or retired docs.
- Keeping stale references to pre-migration filenames when canonical names changed (for example non-`spec.md` spec filenames).
