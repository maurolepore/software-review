---
type: flow
tags: [wiki, flow]
---
## Summary

A package review begins as a structured issue and ends with an approval comment and a badge. The issue body carries machine-readable fields that automation reads and updates; labels show the current stage.

## Trigger

An author opens an issue from one of the [submission templates](https://github.com/ropensci/software-review/blob/main/.github/ISSUE_TEMPLATE/), filling the repository URL and author handles while leaving the HTML-comment variables intact.

## Sequence diagram

```mermaid
sequenceDiagram
  participant Author
  participant Issue
  participant Bot
  participant Editor
  participant Reviewer
  Author->>Issue: open from submission template
  Issue->>Bot: issue event with template variables
  Bot->>Issue: welcome and check comments
  Editor->>Issue: assigned by comment command
  Reviewer->>Issue: review posted
  Bot->>Issue: badge and approval comments
```

## Steps

1. The template inserts values such as `author1`, `repourl`, `editor`, and `reviewers-list` inside HTML comments; see [review venue](../architecture/review-venue.md).
2. The bot reacts to commands in comments and posts text from [bot templates](../modules/buffy-templates.md).
3. Labels on the issue record progress; the human rules for each stage are in the linked dev guide, not in this repo.
4. Approval posts the [approval template](https://github.com/ropensci/software-review/blob/main/.buffy/templates/approved.md) and the badge message, including repository-transfer to-dos.

## Failure modes

- Empty template variables make automated checks unreliable; the bot's own configuration owns that validation.

## Related

- [Review venue](../architecture/review-venue.md)
- [Bot templates](../modules/buffy-templates.md)
- [GitHub automation](../modules/github-automation.md)
