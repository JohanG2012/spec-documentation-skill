# Rule: Authoring Quality

This rule defines quality constraints for maintainable docs.

## Requirement

- Keep docs short, link-rich, and canonical.
- Avoid duplicating the same rule across files.
- Prefer capability docs in `docs/08_DOMAIN/*` over route/UI-only docs.
- Feature-local tactical docs may live as code-adjacent `README.md`, while canonical domain knowledge stays in `docs/08_DOMAIN/*`.
- Keep ADRs concise: context -> decision -> consequences.
- Keep contracts explicit about versioning and breakage policy.

## Forbidden

- Creating `docs/misc/` as a dumping ground.
- Collapsing architecture into one giant `ARCHITECTURE.md` file that is difficult to navigate.
- Duplicating the same rule text across multiple docs locations.
- Creating empty placeholder folders without immediate documentation content.
- Using `.gitkeep` (or equivalent placeholder files) for docs folder scaffolding.
