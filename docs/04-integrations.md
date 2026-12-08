# 04 · Integration catalogue

[Home](../README.md) · [Architecture](03-architecture.md)

## What is actually connected

| Connection | Direction | Purpose | Evidence and limit |
| --- | --- | --- | --- |
| Hospitable | Vendor data into CLOPS | Properties, reservations, reviews and task context | Adapter, sync jobs and isolated tests reviewed [E04] |
| Slack intake | Slack into CLOPS | Turn conversation context into tasks | Structured intake and Clopsy reaction paths reviewed [E05] |
| Slack replies | CLOPS into Slack | Link the source thread to its item | Reply/retry behavior reviewed and tested locally [E05, E12] |
| Account email | CLOPS to user | Invitations, activation and password recovery | Notification/authentication implementation and tests reviewed [E08] |
| Legacy claims import | Existing records into CLOPS | Preserve prior work through a controlled migration | Import, preview, matching and reconciliation artifacts [E09] |
| Internal sheet views | Within CLOPS | Configurable tables and filtered views of shared records | Sheet services and tests [E07] |

**Internal “sheets” are part of the CLOPS interface.** Their presence does not establish a Google Sheets API integration. Similarly, booking-channel labels in reservation data are not evidence of separate direct integrations with each booking platform.

## Hospitable: synchronize with context

The integration retains connection/account identity and supports paginated retrieval. Tests cover complete property pagination, parent relationships, minimal requested context and restricted use of returned records.

The reservation-entry flow validates the requested account and booking context, then uses the synchronized record for task creation. Changing those inputs invalidates the previous synchronization. Errors remain errors; the flow should not silently turn an old cached lookup into a successful new one.

Hospitable's public documentation confirms the general availability of property and reservation resources. That platform capability is background context, not evidence that CLOPS implements every available endpoint. [R02]

## Slack: distinguish capture from classification

The reviewed source includes structured message-shortcut intake and a later reaction-based Clopsy flow. The latter captures an item into Unallocated with its source context; an authorized operator can classify it afterwards.

This keeps the initial action small. It also means an intake event does not grant its author permission to read every resulting operational record.

## Email: close the account-access loop

Invitations, activation and password recovery are part of the application lifecycle. The public repository omits real addresses, message exports, mail credentials and provider settings.

The isolated tests check account-link behavior and access constraints. They do not prove that a current production mailbox receives every message.

## Integration failure behavior

| Failure or ambiguity | Intended behavior represented in the implementation/tests |
| --- | --- |
| Reservation lookup fails | Surface failure; do not create a task using stale data as if sync succeeded |
| Wrong account or booking context | Require a fresh valid synchronization |
| Property is inaccessible | Reject disclosure and task categorization |
| Source Slack message cannot be read | Keep recovery possible; do not send false success |
| Event or job repeats | Reuse the same item identity |
| Reply delivery fails | Retry the reply without duplicating the task |
| Incoming work cannot be classified safely | Retain it in Unallocated |
| Legacy import repeats | Match prior import identity, including moved tasks |

## Integration boundaries

The case study publishes intent, responsibilities and failure behavior. It omits live URLs, exact request contracts, private scopes, authentication material, source-message IDs and vendor account identifiers.

For the event sequence, see [Slack and Clopsy](05-slack-and-clopsy.md). For public vendor references, see [evidence and references](12-evidence-and-references.md).
