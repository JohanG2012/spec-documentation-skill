# Rule: Universal Frontmatter Baseline

This rule defines baseline metadata required for all frontmatter-enabled docs.

## Requirement

Every frontmatter-enabled documentation file must start with:

```yaml
---
doc_type: rule | architecture | adr | contract | data-model | runbook | domain | guide | reference | spec
title: "Short clear title"
summary: "1-2 lines: what this enables or constrains."
area: frontend | backend | infra | shared
domain: identity | tasks | billing | core | platform | null
layers: ["app", "core", "features", "ui", "api", "state"]
status: active | draft | deprecated | approved | rejected | implemented
normative: true | false
tags: ["example-tag"]
last_verified: "YYYY-MM-DD"
---
```

Metadata goals:

- Filtering: `area`, `domain`, `layers`, `status`, `tags`.
- Relevance scoring: `doc_type`, `summary`, `domain`, `layers`.
- Constraint awareness: `normative` and type-specific strict fields.
- Cross-linking: `relates_to`, references, ownership links.
