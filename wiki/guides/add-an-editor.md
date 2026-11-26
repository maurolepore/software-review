---
type: guide
tags: [wiki, guide]
---
## Goal

Add or reclassify an editor so the public editorial team reflects the change.

## Steps

1. In Airtable's `reviewers-prod` table, set the person's `editor` field to the value used for serving editors, and ensure their GitHub handle and affiliation are present.
2. To mark someone as a former editor instead, use the `Emeritus` value; the render places those rows in the former-editors section. To credit a guest editor, use `Guest`; that value places them in the guest-editor section and excludes them from the team list.
3. Wait for a successful [README render](../flows/readme-render.md) and check the relevant sections in both READMEs.

## Relevant code

- [airtable-get-data.R](https://github.com/ropensci/software-review/blob/main/scripts/airtable-get-data.R) — reads `reviewers$editor`, splits `Emeritus`, and selects `Guest` rows for the guest list.
- [Editor field](../concepts/editor-field.md) — the meaning of the value you changed.

## Gotchas

- The Editor-in-Chief comes from the [rotation table](../concepts/editor-in-chief-rotation.md); an `editor` value alone does not make someone EiC.
- The roster appears only after the scheduled or triggered render; no repository edit is needed.

## Related

- [Airtable-backed roster](../architecture/airtable-roster.md)
