---
type: concept
tags: [wiki, concept]
---
## Definition

At this snapshot, a guest editor is a row in `reviewers-prod` whose `editor` field contains `Guest`. A `guest-editors` Airtable table is fetched into `at_guest` by [airtable-get-data.R](https://github.com/ropensci/software-review/blob/main/scripts/airtable-get-data.R), but its rows are not used in the rendered output.

## Why it matters

Guest editors are credited in the README alongside the editorial team. The same `editor` field controls both lists: `Guest` rows are excluded from the team and included in the guest-editor section.

## Where it lives

- [airtable-get-data.R](https://github.com/ropensci/software-review/blob/main/scripts/airtable-get-data.R) selects rows where `Guest` is in `editor`, sorts them by surname, and leaves the fetched `at_guest` table unused.
- [airtable-get-guest-editors.R](https://github.com/ropensci/software-review/blob/main/scripts/airtable-get-guest-editors.R) emits the already-built `guest_editors` vector as a compact linked list.

## Related

- [Editor field](./editor-field.md)
- [Editor-in-Chief rotation](./editor-in-chief-rotation.md)
