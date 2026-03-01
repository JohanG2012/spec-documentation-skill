# Rule: Canonical Docs Layout

This rule defines canonical docs structure for agent retrieval and human navigation.

## Requirement

When missing, create:

```text
docs/
  00_INDEX.md
  01_GETTING_STARTED/
  02_ARCHITECTURE/
  03_RULES/
  04_DECISIONS/
  05_CONTRACTS/
  06_DATA_MODELS/
  07_RUNBOOKS/
  08_DOMAIN/
  09_REFERENCE/
```

Folder creation policy:

- Create folders only when they are needed by the current documentation task.
- Do not pre-scaffold unused folder trees.
- Do not add placeholder files just to keep empty folders in version control.

Section intent:

- `00_INDEX.md`: routing map for humans and agents.
- `01_GETTING_STARTED/`: setup, env, golden commands.
- `02_ARCHITECTURE/`: boundaries and flow.
- `03_RULES/`: normative constraints.
- `04_DECISIONS/`: ADRs.
- `05_CONTRACTS/`: API/event/storage/UI contracts.
- `06_DATA_MODELS/`: entities, invariants, relationships, and migration policy.
- `07_RUNBOOKS/`: procedures.
- `08_DOMAIN/`: capability docs.
- `09_REFERENCE/`: non-normative references.

Required canonical substructure for fast discovery:

- `docs/03_RULES/` must be area-scoped and use `frontend/`, `backend/`, `infra/`, and optional `shared/` for cross-area rules.
- `docs/05_CONTRACTS/` must be split into `api/`, `events/`, `storage/`, and `ui/`.
- `docs/04_DECISIONS/` ADR files must use `adr-####-short-title.md` naming.
- `docs/08_DOMAIN/<capability>/` should include `overview.md`, `flows.md`, and links to related contracts/data models/specs.
- `docs/09_REFERENCE/design-system/` is created only when design-system reference docs are needed.

Required section-level content contracts:

- `docs/01_GETTING_STARTED/` must include:
  - local development setup,
  - required env vars (or pointer to canonical env template),
  - golden commands (`test`, `lint`, `typecheck`, `build`),
  - repo tooling/package-manager conventions.
- `docs/03_RULES/*` docs must be small and atomic (one rule or one tightly related rule-group per file) and include:
  - rule id,
  - normative level (`MUST|SHOULD|MAY`),
  - scope,
  - allowed/disallowed examples (can be prose examples).
- `docs/05_CONTRACTS/*` docs must link to source-of-truth schema artifacts when available (for example OpenAPI, AsyncAPI, Zod schema locations).
- `docs/06_DATA_MODELS/*` docs must include:
  - entity definitions,
  - invariants,
  - relationships/ownership semantics,
  - versioning/migrations policy.

Monorepo extension:

- Keep `/docs` canonical for repo-wide architecture/rules/contracts.
- A repo-wide `/AGENTS.md` may define global policy.
- Area overrides may exist (`/frontend/AGENTS.md`, `/backend/AGENTS.md`).
- Optional local docs per area/package are allowed, but canonical policy docs stay in `/docs`.
