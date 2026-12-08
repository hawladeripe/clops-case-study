# 08 · Quality and validation

[Home](../README.md) · [Evidence register](12-evidence-and-references.md)

## Local validation performed for this edition

| Item | Result |
| --- | --- |
| Date | 8 December 2026 |
| Scope | Available private CLOPS application snapshot |
| Runtime | PHP 8.4 |
| Runner | Existing PHPUnit suite |
| Database | SQLite in memory |
| Configuration | Testing environment, array-backed mail/session/cache, test queue configuration |
| Tests executed | 145 |
| Passed | 144 |
| Failed | 1 |
| Assertions reported | 1,686 |

This run is evidence about the reviewed local snapshot. The tests and application remain private; this documentation repository does not provide a runnable copy.

## Remaining failure

A legacy structured Slack-intake test expects the older claim label **Not Submitted**. The current workflow returns **Unspecified**. Earlier assertions in that test confirm that repeat job execution leaves one task and the expected category relationships; the test stops at the status mismatch.

The expectation and intended current workflow need to be reconciled before claiming a fully passing suite. This may be test-vocabulary drift, but that interpretation is not a substitute for a maintained regression check. The application was not edited as part of preparing this repository.

## Coverage themes

| Area | Meaningful cases represented |
| --- | --- |
| Access | Roles, feature grants, tag scope, inactive accounts, direct edits and counts |
| Hospitable | Pagination, account selection, inaccessible properties, lookup failure and changed inputs |
| Slack | Event validation, repeated deliveries, source failure, durable retry and item identity |
| Claims | Shared views, deadlines, follow-up behavior and status migration |
| Maintenance | Due/upcoming/resolved views, follow-up changes and stale edits |
| Reviews | Source feed, task promotion, processing/resolved views and matrix behavior |
| Tables | Cell-level edits, unrelated-field preservation, version conflicts and dropdown changes |
| Imports | Preview, rollback on failure, repeat-run identity and permissions |
| Reporting | Currency precision, incomplete financial data, actual/forecast separation and totals |
| Lifecycle | Item links, archive behavior and invitation/account flows |

## What this run does not establish

It does not prove the current live deployment matches every local file, that live vendor credentials work, that all browsers render identically, or that accessibility, load capacity and disaster recovery are complete.

External interactions in integration tests use controlled responses. Archived deployment checks are historical evidence and are distinguished from this new run.

## Release-quality follow-up

1. Resolve the legacy status expectation with an agreed behavior.
2. Run the relevant regression case and full required suite on the intended release baseline.
3. Smoke-test the actual Slack and Hospitable connections using approved synthetic/test context.
4. Check restricted-user views, current badges, direct links and narrow-screen editing.
5. Record rollback, backup and worker-recovery checks.

This is a proposed verification sequence, not a claim that it was executed on production during this documentation task.
