---
type: module
tags: [wiki, module]
---
## Summary

Five markdown files under `.buffy/templates/` are the texts the chat-ops bot posts into submission issues. They use placeholder tokens filled by the bot, not by this repository.

## Responsibilities

- Welcome a new submission.
- Present the good-practice check results.
- Remind participants about pending steps.
- Announce a badge and an approval, including post-acceptance to-dos.

## Public API / entry points

The files are read by the bot at reaction time. Placeholders seen in the sources include `{{sender}}`, `{{issue_author}}`, and `{{reviewers-list}}`.

## Key files

| File | Behavior |
| --- | --- |
| [welcome.md](https://github.com/ropensci/software-review/blob/main/.buffy/templates/welcome.md) | Greeting posted on a new issue. |
| [goodpractice.md](https://github.com/ropensci/software-review/blob/main/.buffy/templates/goodpractice.md) | Package-check feedback template. |
| [reminder.md](https://github.com/ropensci/software-review/blob/main/.buffy/templates/reminder.md) | Follow-up reminder template. |
| [badge.md](https://github.com/ropensci/software-review/blob/main/.buffy/templates/badge.md) | Badge announcement template. |
| [approved.md](https://github.com/ropensci/software-review/blob/main/.buffy/templates/approved.md) | Approval message with repository-transfer and documentation to-dos. |

## Dependencies

The command router and responder configuration live in the buffy application, outside this repo; only the message bodies live here.

## Participates in

- [Submission lifecycle](../flows/submission-lifecycle.md)

## Related

- [Review venue](../architecture/review-venue.md)
