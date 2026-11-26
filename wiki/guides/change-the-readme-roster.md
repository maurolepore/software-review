---
type: guide
tags: [wiki, guide]
---
## Goal

Update the public Editor-in-Chief, editorial team, reviewer, or guest-editor lists shown in the README.

## Steps

1. Edit rows in Airtable's `reviewers-prod` table: the `editor` value controls team / emeritus / guest grouping, and the `reviews` field controls the reviewer list. Use `editor-in-chief-rotation` for the EiC period.
2. Let the [render workflow](https://github.com/ropensci/software-review/blob/main/.github/workflows/main.yml) run on its daily schedule, or trigger it by pushing a change to `README.Rmd`, `README.es.Rmd`, or a script under `scripts/` on `main`.
3. Confirm both `README.md` and `README.es.md` were committed with the expected names.

## Relevant code

- [Airtable scripts](../modules/airtable-scripts.md) — the filters that decide who is listed.
- [README render flow](../flows/readme-render.md) — the trigger and commit sequence.
- [Editor field](../concepts/editor-field.md) and [rotation table](../concepts/editor-in-chief-rotation.md) — the exact values that drive the split.

## Gotchas

- The generated `README.md` files are outputs; editing them by hand is overwritten on the next render.
- A value change to the [editor field](../concepts/editor-field.md) moves a person between the current-team, former-editor, and guest-editor sections.
- The EiC is selected by today's date; a new period only takes effect inside its date window.

## Related

- [Airtable-backed roster](../architecture/airtable-roster.md)
