# Rule: Documentation Discovery and Lookup

This rule defines how to locate existing documentation quickly and deterministically.

## Requirement

When the request is to find documentation (not create/migrate docs), use discovery mode:

1. Resolve scope from request terms (`area`, `domain`, `layer`, `doc_type`, capability name).
2. Search canonical docs paths first.
3. Return the most relevant paths in priority order.
4. If canonical docs are missing, report the expected location and the gap.

Canonical lookup map:

- "What is this repo? How do I run/verify it?" -> `docs/01_GETTING_STARTED/` then `docs/00_INDEX.md`.
- "What are the rules/constraints?" -> `docs/03_RULES/` then `docs/AGENTS.md` (override) then skill rules.
- "Where do I put/change code?" -> `docs/02_ARCHITECTURE/` then `docs/08_DOMAIN/<capability>/` then feature-local `README.md` files.
- "What contracts can't I break?" -> `docs/05_CONTRACTS/` (`api/`, `events/`, `storage/`, `ui/`).
- Data invariants/meaning -> `docs/06_DATA_MODELS/`.
- Operational recovery/procedures -> `docs/07_RUNBOOKS/`.
- Historical architecture rationale -> `docs/04_DECISIONS/`.
- Glossary/tooling/non-normative references -> `docs/09_REFERENCE/`.

Discovery precedence:

1. `docs/AGENTS.md` if present (docs-local policy override).
2. Canonical docs in `/docs`.
3. Area/package-local docs (for tactical details).

## Forbidden

- Starting discovery in non-canonical folders when canonical docs exist.
- Returning only generic guidance without concrete paths.
- Treating reference docs as normative constraints when rule/contract docs exist.
