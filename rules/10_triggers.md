# Rule: Trigger Conditions

This rule defines when the skill must run and what mode it should use.

## Requirement

Run the skill when any of the following is true:

- Implementation task is complete and documentation may have drifted.
- User asks to update docs without extra detail.
- User references likely spec artifacts (`spec.md`, `research.md`, `data-model.md`, `contracts/*`, or a spec folder).
- User asks to find where specific documentation lives (rules, contracts, architecture, runbooks, domain docs, setup docs).

Trigger behaviors:

- `post-implementation sync`: inspect changed areas and update/add docs as needed.
- `standalone file migration`: migrate referenced file content into canonical `docs/` location, then delete source file.
- `spec-folder migration`: migrate `spec`, `research`, `data-model`, `contracts` artifacts as-is unless split by capability/domain is needed; remove source spec folder after migration.
- `docs-discovery`: locate and return canonical doc paths for the requested topic; report gaps and expected canonical paths when docs are missing.
