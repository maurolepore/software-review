---
type: module
tags: [wiki, module]
---
## Summary

Five small R scripts under `scripts/` read Airtable and print markdown for the README chunks that source them.

## Responsibilities

- Fetch whole tables, select and filter people, sort by surname, and emit bullet lists with GitHub links.
- Derive the current Editor-in-Chief from date ranges and resolve that person's GitHub handle.
- Split editorial team, emeritus editors, guest editors, and reviewers using the `editor` and `reviews` fields.

## Public API / entry points

Sourced from knitr with `local = knitr::knit_global()`, so their objects are shared with the render. The only reusable helper is `gen_ed_out()` in [airtable-get-editors.R](https://github.com/ropensci/software-review/blob/main/scripts/airtable-get-editors.R), which formats a data frame of people as markdown bullets. The other scripts end by `cat()`ing their output.

## Key files

| File | Behavior |
| --- | --- |
| [airtable-get-data.R](https://github.com/ropensci/software-review/blob/main/scripts/airtable-get-data.R) | Reads `reviewers-prod`, the EiC rotation, and the `guest-editors` table; builds editor / emeritus / guest / reviewer splits from `reviewers-prod`. |
| [airtable-get-editors.R](https://github.com/ropensci/software-review/blob/main/scripts/airtable-get-editors.R) | Defines and calls `gen_ed_out()` for the current editorial team. |
| [airtable-get-eic.R](https://github.com/ropensci/software-review/blob/main/scripts/airtable-get-eic.R) | Emits the sentence naming the current Editor-in-Chief. |
| [airtable-get-guest-editors.R](https://github.com/ropensci/software-review/blob/main/scripts/airtable-get-guest-editors.R) | Emits the `guest_editors` vector built earlier as a compact linked list; does not re-fetch. |
| [airtable-get-reviewers.R](https://github.com/ropensci/software-review/blob/main/scripts/airtable-get-reviewers.R) | Emits the reviewer list. |

## Dependencies

`airtabler` (installed from GitHub), `purrr`, `humaniformat`, plus `rmarkdown`/`knitr` for the render. See [DESCRIPTION](https://github.com/ropensci/software-review/blob/main/DESCRIPTION). Airtable credentials come from environment variables at render time.

## Participates in

- [README render flow](../flows/readme-render.md)

## Related

- [Airtable-backed roster](../architecture/airtable-roster.md)
- [Editor field](../concepts/editor-field.md)
- [Reviewer](../concepts/reviewer.md)
