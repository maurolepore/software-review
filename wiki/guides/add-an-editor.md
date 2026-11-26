---
type: guide
tags: [wiki, guide]
---
## Goal

Add or reclassify an editor so the public editorial team reflects the change.

## Steps

1. In Airtable's `reviewers-prod` table, set the person's `editor` field to the value used for serving editors, and ensure their GitHub handle and affiliation are present.
2. To mark someone as a former editor instead, use the `Emeritus` value; the render places those rows in the former-editors section.
3. Wait for a successful [README render](../flows/readme-render.md) and check the editorial-team and former-editor sections in both READMEs.

## Relevant code

- [airtable-get-data.R](https://github.com/ropensci/software-review/blob/main/scripts/airtable-get-data.R) — reads `reviewers$editor`, splits `Emeritus`, and removes the current EiC from the team list.
- [Editor field](../concepts/editor-field.md) — the meaning of the value you changed.

## Gotchas

- The current Editor-in-Chief is excluded from the editorial-team list regardless of their `editor` value.
- Names already in the editor lists are filtered out of the [guest-editor list](../concepts/guest-editor.md).
- The roster appears only after the scheduled or triggered render; no repository edit is needed.

## Related

- [Airtable-backed roster](../architecture/airtable-roster.md)
