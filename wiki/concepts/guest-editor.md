---
type: concept
tags: [wiki, concept]
---
## Definition

A guest editor is a person listed in the separate `guest-editors` Airtable table rather than in `reviewers-prod`.

## Why it matters

Guest editors are credited in the README, but names already present as current editors, emeritus editors, or the Editor-in-Chief are removed, and the placeholder `???` is excluded.

## Where it lives

- [airtable-get-data.R](https://github.com/ropensci/software-review/blob/main/scripts/airtable-get-data.R) fetches the table and applies the de-duplication.
- [airtable-get-guest-editors.R](https://github.com/ropensci/software-review/blob/main/scripts/airtable-get-guest-editors.R) re-fetches the table and emits the linked list.

## Related

- [Editor field](./editor-field.md)
- [Editor-in-Chief rotation](./editor-in-chief-rotation.md)
