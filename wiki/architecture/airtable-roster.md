---
type: architecture
tags: [wiki, architecture]
---
## Summary

The README's Editor-in-Chief, editorial team, reviewer, and guest-editor lists are **rendered from Airtable at build time**. The main rosters come from `reviewers-prod`; the rotation table supplies the current EiC. A separate `guest-editors` table is read by the scripts but is not used in the output at this snapshot. This is the path to inspect when an `editor` value changes in the reviewers database.

## Diagram

```mermaid
flowchart LR
  reviewers[(reviewers-prod)] --> scripts[Airtable scripts]
  rotation[(editor-in-chief-rotation)] --> scripts
  guests[(guest-editors, read but unused)] --> scripts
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

- One database table drives the English and Spanish rosters: editor rows, emeritus rows, guest rows, and reviewers are all derived from `reviewers-prod` in [airtable-get-data.R](https://github.com/ropensci/software-review/blob/main/scripts/airtable-get-data.R).
- The [editor field](../concepts/editor-field.md) is the discriminator: empty values are skipped, `Guest` marks guest editors, and `Emeritus` marks former editors.
- The Editor-in-Chief is chosen by the date range in the [rotation table](../concepts/editor-in-chief-rotation.md), then cross-referenced to a GitHub handle in `reviewers-prod`.
- Credentials are supplied to the workflow as repository secrets and read from environment variables; values never appear in the repo.

## Related

- [Review venue](../architecture/review-venue.md)
- [Airtable scripts](../modules/airtable-scripts.md)
- [Change the README roster](../guides/change-the-readme-roster.md)
