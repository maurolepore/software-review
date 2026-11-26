---
type: concept
tags: [wiki, concept]
---
## Definition

The `editor-in-chief-rotation` Airtable table holds dated periods with `period_start`, `period_end`, `acting_eic_name`, and `acting_eic`. The row covering today determines the current Editor-in-Chief.

## Why it matters

The README's Editor-in-Chief sentence is computed, not hand-edited. The selected name is also excluded from the editorial-team list and used to de-duplicate the guest-editor list.

## Where it lives

- [airtable-get-data.R](https://github.com/ropensci/software-review/blob/main/scripts/airtable-get-data.R) parses the dates, filters to the current period, takes the acting EiC name and id, and resolves the GitHub handle from `reviewers-prod`.
- [airtable-get-eic.R](https://github.com/ropensci/software-review/blob/main/scripts/airtable-get-eic.R) emits the sentence.

## Related

- [Editor field](./editor-field.md)
- [Guest editor](./guest-editor.md)
