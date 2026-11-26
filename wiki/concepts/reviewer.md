---
type: concept
tags: [wiki, concept]
---
## Definition

A reviewer is a row in `reviewers-prod` with a non-empty `reviews` field. Rows without reviews are omitted from the public reviewer list.

## Why it matters

The "Reviewers and former editors" section of the README credits only people who have actually reviewed, and excludes anyone already listed as an editor or the placeholder `???`.

## Where it lives

- [airtable-get-data.R](https://github.com/ropensci/software-review/blob/main/scripts/airtable-get-data.R) filters on `reviews`, excludes editor names, sorts by surname, and falls back to the GitHub handle when a name is missing.
- [airtable-get-reviewers.R](https://github.com/ropensci/software-review/blob/main/scripts/airtable-get-reviewers.R) emits the linked list.

## Related

- [Editor field](./editor-field.md)
- [Airtable scripts](../modules/airtable-scripts.md)
