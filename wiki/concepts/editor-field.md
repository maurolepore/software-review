---
type: concept
tags: [wiki, concept]
---
## Definition

`editor` is a field on rows of the Airtable `reviewers-prod` table. A non-empty value marks that person for inclusion in one of the generated editor groups; `Emeritus` marks a former editor and `Guest` marks a guest editor.

## Why it matters

It is the single input that decides who appears under "Editorial team", "former editors", and "guest editors" in the generated README. Changing a value therefore moves a person between public sections after the next [README render](../flows/readme-render.md), with no edit to this repository required.

## Where it lives

- [airtable-get-data.R](https://github.com/ropensci/software-review/blob/main/scripts/airtable-get-data.R) keeps rows whose `editor` value is non-null, non-NA, and does **not** contain `Guest` as the editorial team; it splits `Emeritus` rows into the former-editor set and selects rows containing `Guest` as guest editors.
- [airtable-get-editors.R](https://github.com/ropensci/software-review/blob/main/scripts/airtable-get-editors.R) formats the current team.
- [README.Rmd](https://github.com/ropensci/software-review/blob/main/README.Rmd) renders the result.

## Related

- [Guest editor](./guest-editor.md)
- [Editor-in-Chief rotation](./editor-in-chief-rotation.md)
- [Add an editor](../guides/add-an-editor.md)
