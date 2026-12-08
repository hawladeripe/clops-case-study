# 10 · Results and lessons

[Home](../README.md)

## What the evidence supports

| Supported result | Basis | Limit |
| --- | --- | --- |
| Multiple operational workflows in one application | Current modules, services and tests | Not a claim of universal adoption |
| Hospitable context connected to task creation | Adapter and reservation-entry tests | Live connectivity not retested for this edition |
| Slack conversations linked to durable tasks | Intake/reply implementation and regression coverage | No measured production latency asserted |
| One record shared across workflow views | Sheet, workflow and archive tests | Does not quantify time saved |
| Permission rules across records and summaries | Access and totals tests | Not an independent security certification |
| Controlled legacy-claims import | Preview/import/reconciliation artifacts and tests | Source data and production volumes withheld |
| Recorded deployment of version 20.4 | Archived deployment receipt dated 3 December 2026 | Not a current full-file live attestation |
| Substantial automated regression coverage | 144 of 145 local tests passed on 8 December | One legacy status expectation remains unresolved |

## What is not quantified

The records reviewed do not establish staff hours saved, revenue uplift, claim-recovery improvement, reduced missed follow-ups, availability, user satisfaction, or adoption rates.

A professional case study can explain implemented behavior without assigning invented commercial impact to it.

## Lessons from the build

**Shared identity pays off repeatedly.** The same design discipline helps Slack retries, imports, direct links, section moves and archives.

**An integration is a workflow contract.** Fetching a reservation is only useful when the portal knows whether that result still belongs to the selected account, property and action.

**Counts are part of authorization.** Restricting rows while exposing unrestricted badges would undermine the access model.

**Deadlines and follow-ups need different meanings.** In claims, a new follow-up should not hide the original deadline. Maintenance uses follow-up state differently.

**A fast path still needs durable recovery.** Immediate processing can improve responsiveness, but reliability depends on an independent way to finish the work.

**Missing data should remain visible.** Treating unknown financial inputs as zero would make apparently precise reports misleading.

**Workflow migrations need preservation rules.** New status labels must coexist with old notes, manually selected dates and source links.

**Tests age with the product.** The remaining status mismatch is a concrete reminder to update regression expectations as workflows change.

## A practical measurement plan

These are proposed measures, not completed results.

| Question | Suggested measure | Baseline needed |
| --- | --- | --- |
| Is intake faster? | Median time from source message to categorized task | Comparable manual and automated samples |
| Is capture reliable? | Captures completed, retries, failures and duplicates per event volume | Instrumented, privacy-preserving event counts |
| Are follow-ups clearer? | Due items receiving an action within the intended window | Agreed workflow definitions and dates |
| Is the interface efficient? | Task completion time and operator-reported friction | Representative user tasks |
| Are forecasts useful? | Error on eligible completed periods, separated by data completeness | Preserved forecasts and verified actual inputs |

## Next priorities

Reconcile the failing legacy assertion, verify the current deployed baseline, measure real integration latency, and document recovery exercises. These steps would strengthen both the product and a future edition of this case study.
