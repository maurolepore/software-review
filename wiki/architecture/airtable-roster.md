---
type: architecture
tags: [wiki, architecture]
---
## Summary

The README's Editor-in-Chief, editorial team, reviewer, former-editor, and guest-editor lists are **rendered from Airtable at build time**. The repo holds the rendering code; the people data lives in three Airtable tables. This is the path to inspect when an `editor` value changes in the reviewers database.

## Diagram

```mermaid
flowchart LR
  reviewers[(reviewers-prod)] --> scripts[Airtable scripts]
  rotation[(editor-in-chief-rotation)] --> scripts
  guests[(guest-editors)] --> scripts
  scripts --> rmd[README.Rmd and README.es.Rmd]
  rmd --> workflow[Render README workflow]
  workflow --> out[README.md and README.es.md]
```

## Key components

- [Airtable scripts](../modules/airtable-scripts.md) — read the tables and emit markdown fragments.
- [README.Rmd](https://github.com/ropensci/software-review/blob/main/README.Rmd) — sources those scripts inside chunks whose output is inserted as-is.
- [Render workflow](https://github.com/ropensci/software-review/blob/main/.github/workflows/main.yml) — re-renders both READMEs on push and on a daily schedule, then commits the generated files.
- [README render flow](../flows/readme-render.md) — the end-to-end sequence.

## Design decisions

- One database row set drives both English and Spanish READMEs, so a roster edit appears in both after the next render.
- Current and former editors are separated by the [editor field](../concepts/editor-field.md) value rather than by a second table; guest editors come from a separate table and are filtered against the main editor lists.
- The Editor-in-Chief is chosen by the date range in the [rotation table](../concepts/editor-in-chief-rotation.md), then cross-referenced to a GitHub handle in `reviewers-prod`.
- Credentials are supplied to the workflow as repository secrets and read from environment variables; values never appear in the repo.

## Related

- [Review venue](../architecture/review-venue.md)
- [Airtable scripts](../modules/airtable-scripts.md)
- [Change the README roster](../guides/change-the-readme-roster.md)
