---
title: Codebase Wiki — Overview
description: Home page and navigation hub for this codebase wiki. Generated and refreshed by your agent.
profile: public/standard
source_commit: 7cd3ef27b718d5b4e5e33f91cd19650e6bbe39b1
tags: [ wiki, overview ]
---
## What this is

[`ropensci/software-review`](https://github.com/ropensci/software-review/blob/main/) is the GitHub repository where rOpenSci software peer review happens. It is not an R package: it holds submission issue forms, the bot's reply templates, human-facing process pointers, and the code that renders the public editor and reviewer rosters from Airtable. The authoritative process guides live in the [rOpenSci dev guide](https://devguide.ropensci.org/softwarereview_author.html); this wiki maps the repository machinery.

## Architecture at a glance

```mermaid
flowchart TD
  author[Author opens submission issue] --> venue[Review venue]
  venue --> bot[Bot comments from templates]
  venue --> labels[Labels track stage]
  airtable[(Airtable tables)] --> scripts[Airtable scripts]
  scripts --> readme[README.Rmd]
  readme --> render[Render workflow]
  render --> out[Generated README rosters]
```

## Navigation

- Architecture
  - [Review venue](./architecture/review-venue.md)
  - [Airtable-backed roster](./architecture/airtable-roster.md)
- Modules
  - [Airtable scripts](./modules/airtable-scripts.md)
  - [Bot comment templates](./modules/buffy-templates.md)
  - [GitHub automation](./modules/github-automation.md)
- Flows
  - [Submission lifecycle](./flows/submission-lifecycle.md)
  - [README render](./flows/readme-render.md)
- Concepts
  - [Editor field](./concepts/editor-field.md)
  - [Editor-in-Chief rotation](./concepts/editor-in-chief-rotation.md)
  - [Guest editor](./concepts/guest-editor.md)
  - [Reviewer](./concepts/reviewer.md)
- Guides
  - [Change the README roster](./guides/change-the-readme-roster.md)
  - [Add an editor](./guides/add-an-editor.md)
- [Wiki log](./log.md)
