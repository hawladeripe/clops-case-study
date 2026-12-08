# 01 · The build journey, A to Z

[Home](../README.md) · [Case study](../CASE_STUDY.md)

## Reconstructing the timeline

The dated custom migrations start on 9 November 2026. That establishes a technical milestone, not the day the idea was conceived. Release receipts establish recorded deployment states; archive names and file-copy times are weaker evidence.

The sequence below describes the evolution supported by the artifacts.

| Stage | What was built or refined | Evidence |
| --- | --- | --- |
| Foundation | Laravel application, custom access rules, operational records, property relationships, Hospitable adapter and forecasting | E01, E02 |
| Working interface | Configurable sheet layouts, period filters, projections and inline editing | E03, E07 |
| Connected intake | Slack message shortcuts, reservation context, task destinations and source links | E04, E05 |
| Durable identity | Links from webhook delivery to tasks, stable Slack message identity, shared record/archive state | E02, E05 |
| Faster capture | Clopsy reaction intake, immediate processing attempt and durable recovery | E05, E10 |
| Workflow specialization | Maintenance stages, claims status/due views, review tasks and matrix | E06 |
| Migration | Claims preparation, matching, import, repeat-run protection and reconciliation | E09 |
| Reporting consistency | Permission-scoped section totals, filtered table views and archive totals | E07 |
| Consolidated delivery | Recorded version 20.4 deployment, 3 December 2026 | E10 |
| Public documentation | Confidential-source review and isolated validation, 8 December 2026 | E12 |

## Dated milestones

| Date or period | Milestone | Qualification |
| --- | --- | --- |
| 9 November 2026 | Initial custom data-model migrations and property hierarchy work | Source-history marker |
| 9–10 November 2026 | Workflow/projection additions, untagged access, receipt/task linkage, record state and message identity | Migration-history markers |
| November 2026 | Successive design and integration packages | Package order shows iteration; not every package date proves deployment |
| 25 November 2026 | Maintenance-stage migration | Source-history marker |
| 30 November–1 December 2026 | Maintenance release recorded as deployed | Receipt timestamp crosses UTC/Dhaka calendar dates |
| 1–2 December 2026 | Claims and reviews workflow migrations | Source-history markers |
| 3 December 2026 | Workflow refinements and version 20.4 section totals recorded as deployed | Archived receipts |
| 8 December 2026 | Case-study review and local test run | New documentation evidence |

## A–Z index

| Letter | Topic | Guide |
| --- | --- | --- |
| A | Aim: connected operational work | [Case study](../CASE_STUDY.md) |
| B | Build foundation | [Architecture](03-architecture.md) |
| C | Claims | [Workflows](02-product-and-workflows.md) |
| D | Data ownership | [Architecture](03-architecture.md) |
| E | Event processing | [Slack and Clopsy](05-slack-and-clopsy.md) |
| F | Follow-up and due views | [Workflows](02-product-and-workflows.md) |
| G | Guest and reservation context | [Integrations](04-integrations.md) |
| H | Hosting and handover | [Delivery](11-delivery-and-maintenance.md) |
| I | Import and idempotency | [Data and reporting](06-data-and-reporting.md) |
| J | Jobs and recovery | [Slack and Clopsy](05-slack-and-clopsy.md) |
| K | Keeping credentials private | [Access](07-access-and-confidentiality.md) |
| L | Links and record identity | [Experience](09-experience-and-walkthrough.md) |
| M | Maintenance | [Workflows](02-product-and-workflows.md) |
| N | Navigation and table design | [Experience](09-experience-and-walkthrough.md) |
| O | Ownership of decisions | [Decision records](../decisions/README.md) |
| P | Projections | [Data and reporting](06-data-and-reporting.md) |
| Q | Quality and known limits | [Validation](08-quality-and-validation.md) |
| R | Reviews and resolutions | [Workflows](02-product-and-workflows.md) |
| S | Slack and Hospitable synchronization | [Integrations](04-integrations.md) |
| T | Tags, totals and access scope | [Access](07-access-and-confidentiality.md) |
| U | Unallocated triage | [Workflows](02-product-and-workflows.md) |
| V | Versions and deployment evidence | [Delivery](11-delivery-and-maintenance.md) |
| W | Worked example | [Walkthrough](09-experience-and-walkthrough.md) |
| X | Exceptions and failure recovery | [Slack and Clopsy](05-slack-and-clopsy.md) |
| Y | Yield: supported outcomes | [Results](10-results-and-lessons.md) |
| Z | Zero confidential application source in this repository | [Confidentiality](../CONFIDENTIALITY.md) |

## What remains unspecified

The exact kickoff date, original budget, first user cohort, first production launch date, and full before-state workflow were not established. The case study does not infer them from archive names.
