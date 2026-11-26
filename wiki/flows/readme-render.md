---
type: flow
tags: [wiki, flow]
---
## Summary

The public team rosters are rebuilt from Airtable on a schedule and whenever the README source or the rendering scripts change. The generated files are committed back to the repository by the workflow.

## Trigger

A push to `main` touching `README.Rmd`, `README.es.Rmd`, `scripts/**`, or the [workflow](https://github.com/ropensci/software-review/blob/main/.github/workflows/main.yml) itself, or the daily cron schedule in that workflow.

## Sequence diagram

```mermaid
sequenceDiagram
  participant Actions
  participant R as R render
  participant Scripts as Airtable scripts
  participant Airtable
  participant Repo
  Actions->>R: set up R and render both READMEs
  R->>Scripts: source scripts in knitr global env
  Scripts->>Airtable: select_all on reviewers and rotation tables
  Airtable-->>Scripts: rows
  Scripts-->>R: markdown fragments
  R-->>Repo: README.md and README.es.md
  Repo->>Repo: commit generated files
```

## Steps

1. The workflow checks out the repo, sets up pandoc and R dependencies, and passes Airtable credentials as secrets.
2. `README.Rmd` sources the [Airtable scripts](../modules/airtable-scripts.md) in chunks with `results: 'asis'`, so their `cat()` output lands directly in the document.
3. [airtable-get-data.R](https://github.com/ropensci/software-review/blob/main/scripts/airtable-get-data.R) selects `reviewers-prod` and `editor-in-chief-rotation`, then derives the team, emeritus, guest, and reviewer sets from the `editor` and `reviews` fields.
4. The workflow commits and pushes `README.md` and `README.es.md`; a no-change commit is tolerated.

## Failure modes

- A missing credential or an unexpected Airtable table shape breaks the render, leaving the generated READMEs stale.
- Any change to the [editor field](../concepts/editor-field.md) or the [rotation table](../concepts/editor-in-chief-rotation.md) appears in both READMEs only after a successful render.

## Related

- [Airtable-backed roster](../architecture/airtable-roster.md)
- [Change the README roster](../guides/change-the-readme-roster.md)
