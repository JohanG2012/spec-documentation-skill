# Rule: Scope and Priority

This rule defines source-of-truth and precedence for documentation behavior.

## Requirement

- This policy set is the baseline for the `spec-documentation` skill.
- Documentation policy precedence is:
  1. `docs/AGENTS.md` if present.
  2. `skills/spec-documentation/AGENTS.md`.
  3. Local repository defaults.
- If `docs/AGENTS.md` exists, it overrides this skill policy for docs behavior.
