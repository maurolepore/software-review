---
type: concept
tags: [wiki, concept]
---
## Definition

`editor` is a field on rows of the Airtable `reviewers-prod` table. A non-empty value marks that person as an editor; the value `Emeritus` marks a former editor.

## Why it matters

It is the single input that decides who appears under "Editorial team" and who appears under "former editors" in the generated README. Changing a value therefore changes the public roster after the next [README render](../flows/readme-render.md), with no edit to this repository required.

## Where it lives

- [airtable-get-data.R](https://github.com/ropensci/software-review/blob/main/scripts/airtable-get-data.R) tests `reviewers$editor` for non-null values, then splits `Emeritus` rows from the rest and removes the current Editor-in-Chief from both.
- [airtable-get-editors.R](https://github.com/ropensci/software-review/blob/main/scripts/airtable-get-editors.R) formats the current team.
- [README.Rmd](https://github.com/ropensci/software-review/blob/main/README.Rmd) renders the result.

## Related

- [Guest editor](./guest-editor.md)
- [Editor-in-Chief rotation](./editor-in-chief-rotation.md)
- [Add an editor](../guides/add-an-editor.md)
