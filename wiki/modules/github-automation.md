---
type: module
tags: [wiki, module]
---
## Summary

The `.github/` directory holds nine submission forms, a funding link, and the workflow that keeps the generated READMEs in sync with Airtable.

## Responsibilities

- Offer nine issue templates for submissions, inquiries, feedback, and translated variants.
- Render both READMEs and commit the results.
- Point readers to project funding.

## Public API / entry points

Issue templates are selected when a user opens a new issue. The [workflow](https://github.com/ropensci/software-review/blob/main/.github/workflows/main.yml) triggers on a push to `main` touching `README.Rmd`, `README.es.Rmd`, `scripts/**`, or itself, and on a daily cron schedule.

## Key files

| File | Behavior |
| --- | --- |
| [A-submit-software-for-review.md](https://github.com/ropensci/software-review/blob/main/.github/ISSUE_TEMPLATE/A-submit-software-for-review.md) | Standard submission form; defines the machine-readable issue variables. |
| [F-submit-statistical-software-for-review.md](https://github.com/ropensci/software-review/blob/main/.github/ISSUE_TEMPLATE/F-submit-statistical-software-for-review.md) | Statistical-track submission form. |
| [README render workflow](https://github.com/ropensci/software-review/blob/main/.github/workflows/main.yml) | Sets up R, renders `README.Rmd` and `README.es.Rmd`, commits and pushes generated files. |
| [FUNDING.yml](https://github.com/ropensci/software-review/blob/main/.github/FUNDING.yml) | Funding links shown by GitHub. |
| [Editor guide](https://github.com/ropensci/software-review/blob/main/editors_guide.md), [review guide](https://github.com/ropensci/software-review/blob/main/reviewing_guide.md), [policies](https://github.com/ropensci/software-review/blob/main/policies.md), [packaging guide](https://github.com/ropensci/software-review/blob/main/packaging_guide.md) | Short local pointers to the corresponding dev-guide chapters. |

## Dependencies

GitHub Actions, `r-lib/actions`, and the R dependencies in [DESCRIPTION](https://github.com/ropensci/software-review/blob/main/DESCRIPTION).

## Participates in

- [README render flow](../flows/readme-render.md)
- [Submission lifecycle](../flows/submission-lifecycle.md)

## Related

- [Review venue](../architecture/review-venue.md)
