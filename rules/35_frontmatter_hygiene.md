# Rule: Frontmatter Hygiene and Stability

This rule defines metadata hygiene so frontmatter stays useful for retrieval.

## Requirement

- `tags` must use controlled vocabulary.
- When available, the canonical tags source is `docs/09_REFERENCE/tags.md`.
- If `docs/09_REFERENCE/tags.md` does not exist yet, reuse existing repository tag vocabulary and avoid introducing ad hoc synonyms.
- Keep tag values short and stable (`kebab-case` preferred).
- Update frontmatter only when document meaning or verification state changes.

## Forbidden

- Adding non-retrieval metadata such as `author`.
- Long prose in frontmatter fields.
- Full file inventories in frontmatter.
- Large dependency graphs in frontmatter.
- Frequent metadata churn without semantic change.
