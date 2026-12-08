# CLOPS · Castle Host Operations Portal

### Building a connected workspace for property-management operations

**A product and engineering case study by [Solaiman Hawlader](https://github.com/hawladeripe).**

CLOPS brings operational work into a shared, permission-aware workspace: claims, maintenance, review tasks, resolutions, client feedback, reservation context, and revenue projections. It connects the conversations where work starts to the records where that work is tracked.

This repository explains the journey from the initial application foundation through integrations, workflow refinements, data migration, deployment, and lessons learned.

> **Public documentation; confidential implementation.** No application or integration source code, credentials, production data, private message exports, or deployment packages are included. This is a case study, not an installable product.

![CLOPS conceptual system map](assets/system-map.svg)

| Project at a glance | Detail |
| --- | --- |
| Product | CLOPS — Castle Host Operations Portal |
| Owner | Solaiman Hawlader · [hawladeripe](https://github.com/hawladeripe) |
| Context | Internal property-management operations |
| Application | PHP and Laravel, relational persistence, browser-based workspace |
| Confirmed external integrations | Hospitable, Slack, and account email |
| Distinctive design | Shared records across tabs; property/tag permissions; retry-safe intake; reservation-enriched tasks |
| Evidence window | November–December 2026 |
| Latest reviewed deployment receipt | Version 20.4, recorded as deployed on 3 December 2026 |
| Documentation edition | 8 December 2026 · Asia/Dhaka |

## Start with the story

**[Read the complete case study →](CASE_STUDY.md)**

For a shorter route, read the [build journey](docs/01-build-journey.md), [architecture](docs/03-architecture.md), and [results and lessons](docs/10-results-and-lessons.md).

## Engineering highlights

- **One task, several useful views.** An item keeps its identity as its status, due date, allocation, or archive state changes.
- **Work can start in Slack.** Clopsy captures a relevant message, creates or reuses a task, and links the conversation to the record.
- **Reservation context reduces re-entry.** Hospitable synchronization connects a booking to the correct property and operational task.
- **Access rules reach beyond rows.** Tags and features constrain counts, selectors, direct edits, and linked records.
- **Automation keeps its limits visible.** Missing financial information stays distinguishable from zero; a forecast stays distinguishable from an actual or manual target.
- **Release history shows iteration.** Early foundation packages progressed into configurable sheets, integration flows, migrations, and dedicated workflow services.

## Explore the repository

| Guide | What you will learn |
| --- | --- |
| [Complete case study](CASE_STUDY.md) | The end-to-end narrative |
| [01 · Build journey and A–Z index](docs/01-build-journey.md) | How the system grew from its foundation |
| [02 · Product and workflows](docs/02-product-and-workflows.md) | Modules, roles, and operational behavior |
| [03 · Architecture](docs/03-architecture.md) | Components, responsibilities, and data ownership |
| [04 · Integrations](docs/04-integrations.md) | Hospitable, Slack, email, and internal sheet views |
| [05 · Slack and Clopsy](docs/05-slack-and-clopsy.md) | Intake, acknowledgment, retries, and stable identity |
| [06 · Data migration and reporting](docs/06-data-and-reporting.md) | Imports, reconciliation, projections, and missing data |
| [07 · Access and confidentiality](docs/07-access-and-confidentiality.md) | Roles, tags, feature access, and disclosure boundaries |
| [08 · Quality and validation](docs/08-quality-and-validation.md) | What was tested and the remaining limitation |
| [09 · Experience and walkthrough](docs/09-experience-and-walkthrough.md) | Interface decisions and a synthetic worked example |
| [10 · Results and lessons](docs/10-results-and-lessons.md) | Supported outcomes, tradeoffs, and next steps |
| [11 · Delivery and maintenance](docs/11-delivery-and-maintenance.md) | Releases, deployment evidence, and handover |
| [12 · Evidence and references](docs/12-evidence-and-references.md) | The basis and limits of the case study |
| [13 · Glossary](docs/13-glossary.md) | Product and engineering terms |
| [Decision records](decisions/README.md) | Five consequential design choices |

## Evidence, without inflated claims

The case study draws on private implementation review, archived packages, deployment receipts, and an isolated test run. Public statements distinguish implemented behavior, archived deployment evidence, new test results, and proposed next steps.

The reviewed local suite ran **145 tests: 144 passed and one failed**. The failure is a legacy Slack-intake status expectation that differs from the current claims vocabulary. [Quality and validation](docs/08-quality-and-validation.md) explains the scope and why this is not a production certification.

There are no invented percentages for productivity, claim recovery, revenue growth, uptime, or adoption.

## Reading and reuse

Start with the narrative; use the detailed guides for review or interview discussion. All diagrams are newly drawn conceptual illustrations. All worked examples are synthetic.

See [confidentiality](CONFIDENTIALITY.md), [rights](RIGHTS.md), and [contribution guidance](CONTRIBUTING.md). The repository's publication does not release the underlying software.
