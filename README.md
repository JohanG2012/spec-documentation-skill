# Spec Documentation Skill

`spec-documentation` is a Codex skill for documentation maintenance and discovery.

## What it solves (for me, and hopefully someone else)

I realized that SDD spec frameworks significantly improves implementation quality. I commonly use handwritten spec files when problems are complex, GitHub Speckit for larger specs, OpenSpec for smaller specs when I need speed, and plain prompts for micro fixes. However, artifacts created by me or by spec frameworks do not work well as a canonical living spec.

- Using multiple spec frameworks alongside prompts makes it hard to keep everything in one consistent structure (and at the moment thre is no one-fit-all framwork, even for specs within the same project).
- As specs grow, keeping them up to date as the source of truth becomes a chore.
- As specs grow, referencing older specs in new work becomes harder without bloating context.
- Missing index files and frontmatter slows down agent lookups.

The goal of this skill is to maintain a canonical, framework-agnostic spec structure that updates both on demand and after implementation work. It keeps docs current, makes specs easier to find and reference, and allows framework-specific execution specs to support implementation and then be retired.

It helps with:

- Updating docs after implementation changes.
- Migrating standalone spec files into canonical `docs/` locations.
- Migrating spec folders (`spec`, `research`, `data-model`, `contracts`) into canonical docs.
- Finding where specific documentation should be read.
- Enforcing frontmatter and canonical docs structure.

## Rule Precedence

For documentation tasks, policy precedence is:

1. `docs/AGENTS.md` (if present)
2. `skills/spec-documentation/AGENTS.md`
3. Local repository defaults

This means `docs/AGENTS.md` overrides skill rules.

## Example Triggers

### 1) Post-implementation documentation sync

Example request:

```text
implementation done, update docs
```

Behavior:

- Inspects changed areas.
- Updates or adds docs in canonical `docs/` sections.
- Applies required frontmatter templates.

### 2) Explicit docs update request

Example request:

```text
update documentation
```

Behavior:

- Runs docs sync flow even without extra detail.
- Validates structure, metadata, and cross-links.

### 3) Standalone spec file migration

Example request:

```text
migrate specs/new-login-spec.md
```

Behavior:

- Treats file as spec-like artifact.
- Migrates content into canonical `docs/` location.
- Removes original standalone file after successful migration.
- If the referenced file is a `spec.md` inside a spec folder, it upgrades to folder migration and applies canonical/retirement rules for siblings.

### 4) Spec folder migration

Example request:

```text
migrate specs/012-user-auth/
```

Behavior:

- Directly migrates only `spec.md`, `data-model.md`, and `contracts/*`.
- Retires all other files in the spec folder (removed, not copied as-is).
- Extracts and transforms useful content from retired files into canonical docs when it fits.
- Preserves technical intent while splitting/translating content into the right destination docs.
- Keeps canonical destination filename `spec.md` for capability/domain spec docs.
- Rewrites/removes links so docs do not reference retired or missing files.
- Removes original spec folder after successful migration.

### 5) Documentation discovery (find docs)

Example request:

```text
where are the contracts for billing?
```

Behavior:

- Returns concrete canonical paths (for example `docs/05_CONTRACTS/`).
- Prioritizes canonical docs over local/tactical docs.
- Reports expected paths when docs are missing.

## Structure This Skill Creates, Updates, and Maintains

### Creates (on need)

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

All canonical sections (`00` through `09`) can be created and updated by the skill.
The substructure below lists the sections with explicit mandatory scaffolding.

### Creates/maintains explicit canonical substructure

```text
docs/
  03_RULES/
    frontend/
    backend/
    infra/
    shared/        # optional, for cross-area rules
  05_CONTRACTS/
    api/
    events/
    storage/
    ui/
  08_DOMAIN/
    <capability>/
      overview.md
      flows.md
      spec.md
  09_REFERENCE/
    design-system/ # created only when needed
```

### Updates/maintains

- `docs/00_INDEX.md` routing links and change-map guidance.
- `docs/01_GETTING_STARTED/` setup/env/golden-command docs.
- `docs/02_ARCHITECTURE/` architecture maps, boundaries, and flow docs.
- `docs/04_DECISIONS/` ADRs and supersession chains.
- `docs/06_DATA_MODELS/` entities, invariants, relationships, and migration policy docs.
- `docs/07_RUNBOOKS/` operational procedures and rollback guidance.
- Frontmatter and type-specific metadata for docs using templates.
- Canonical naming for migrated capability/domain spec files (`spec.md`).
- Migration/retirement completeness for spec folders (`spec.md`, `data-model.md`, `contracts/*` migrated directly; other files retired unless transformed).
- Deprecation markers (`## Deprecated` section and `status: deprecated` when fully deprecated).
- Cross-links between rules, contracts, ADRs, data models, and domain docs.

## Development Scripts

- Generate bundled skill rules from `/rules`: `npm run generate:agents`
- Check bundled rules are up to date: `npm run check:agents`
