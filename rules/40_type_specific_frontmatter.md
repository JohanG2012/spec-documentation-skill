# Rule: Type-Specific Frontmatter

This rule defines required type-specific metadata blocks.

## Requirement

`doc_type: rule`

```yaml
rule:
  id: short-rule-id
  level: MUST | SHOULD | MAY
  applies_to: ["implementation", "refactor", "review"]
  enforced_by: ["eslint", "ci", "manual-review"]
```

`doc_type: contract`

```yaml
contract:
  contract_type: api | event | storage | ui | state
  versioned: true | false
  breaking_change_requires: "major-version-bump | migration | approval"
  owners: ["team-name"]
```

`doc_type: spec`

```yaml
spec:
  id: spec-meaningful-id
  version: 1
  relates_to: ["adr-0001", "rule-id"]
  impacts: ["api", "state", "ui"]
  breaking_change: false
  requires_migration: false
review:
  required: true
  reviewers: ["team-name"]
last_updated: "YYYY-MM-DD"
```

`doc_type: adr`

```yaml
adr:
  id: adr-0001
  decision_date: "YYYY-MM-DD"
  status: accepted | superseded
  supersedes: []
  superseded_by: null | adr-0002
  affects: ["data-model", "api-layer"]
```

ADR requirements:

- ADR docs must include both `supersedes` and `superseded_by` fields.
- `superseded_by` may be `null` when ADR is currently active.

`doc_type: data-model`

```yaml
data_model:
  entities: ["EntityA", "EntityB"]
  invariants: ["invariant text"]
  source_of_truth: "path/to/source"
```

`doc_type: domain`

```yaml
domain_meta:
  capability_type: core | supporting | external
  criticality: high | medium | low
  touches_layers: ["api", "state", "ui"]
```

`doc_type: runbook`

```yaml
runbook:
  triggers: ["ci-failure", "prod-incident"]
  risk_level: low | medium | high
  rollback_defined: true
```

Optional risk signaling for any doc type:

```yaml
impacts:
  may_affect: ["api", "db", "state", "routing"]
  requires_review_from: ["team-name"]
```
