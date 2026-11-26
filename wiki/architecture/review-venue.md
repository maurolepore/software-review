---
type: architecture
tags: [wiki, architecture]
---
## Summary

This repository is the **venue**, not a software package. Each submission is a GitHub issue created from a structured template; editors and reviewers drive the process through comments addressed to the bot, and labels record the stage. The human-facing process guides live in the [rOpenSci dev guide](https://devguide.ropensci.org/softwarereview_author.html) — this wiki describes the repository machinery only.

## Diagram

```mermaid
flowchart TD
  author[Author] -->|opens issue from template| issue[Submission issue]
  issue --> variables[HTML-comment variables]
  variables --> bot[Bot responders]
  bot --> templates[Bot comment templates]
  templates --> issue
  issue --> labels[Labels track the stage]
  labels --> approval[Approval and badge]
```

## Key components

- [Issue templates](https://github.com/ropensci/software-review/blob/main/.github/ISSUE_TEMPLATE/) — ten templates: standard, pre-submission, statistical-track, process feedback, and Spanish/Portuguese variants. They carry machine-readable variables such as `author1`, `repourl`, `submission-type`, `editor`, `reviewers-list`, `due-dates-list`, and `language` inside HTML comments.
- [Bot comment templates](https://github.com/ropensci/software-review/blob/main/.buffy/templates/) — the texts posted at key steps: welcome, good-practice checks, reminders, badges, and approval.
- [README.Rmd](https://github.com/ropensci/software-review/blob/main/README.Rmd) — the public intro plus the generated team rosters described in [Airtable-backed roster](../architecture/airtable-roster.md).
- [Editor, reviewer, and policy guides](https://github.com/ropensci/software-review/blob/main/) — prose pointers to the external dev guide; see [Contributor and policy documents](../modules/github-automation.md).

## Design decisions

- Issue bodies hold editable metadata in HTML comments so automation can update them without disturbing prose.
- The bot's reply text lives in this repo, while the bot's command routing and production configuration live in the separate buffy application — changing a message here does not change which command fires it.
- The team roster is generated rather than curated by hand, so Airtable is the source of truth for who is an editor.

## Related

- [Airtable-backed roster](../architecture/airtable-roster.md)
- [Bot comment templates](../modules/buffy-templates.md)
- [GitHub automation](../modules/github-automation.md)
- [Submission lifecycle](../flows/submission-lifecycle.md)
