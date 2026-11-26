---
title: Wiki Log
description: Append-only audit trail of wiki generation and refresh runs.
---

# Wiki Log

Append-only audit trail. Add one dated entry per generation or refresh run, recording the profile, the `source_commit` it was anchored to, and the coverage. The codebase-wiki skill describes the entry shape.

## 2026-11-26: generate

- Profile: public/standard
- source_commit: 7cd3ef2 (wiki branch at origin/main)
- Coverage: overview, 2 architecture pages, 3 module pages, 2 flows, 4 concepts, 2 guides
- Pages: [Overview](./OVERVIEW.md), [Review venue](./architecture/review-venue.md), [Airtable-backed roster](./architecture/airtable-roster.md), [Airtable scripts](./modules/airtable-scripts.md), [Bot templates](./modules/buffy-templates.md), [GitHub automation](./modules/github-automation.md), [Submission lifecycle](./flows/submission-lifecycle.md), [README render](./flows/readme-render.md), [Editor field](./concepts/editor-field.md), [EiC rotation](./concepts/editor-in-chief-rotation.md), [Guest editor](./concepts/guest-editor.md), [Reviewer](./concepts/reviewer.md), [Change the README roster](./guides/change-the-readme-roster.md), [Add an editor](./guides/add-an-editor.md)
