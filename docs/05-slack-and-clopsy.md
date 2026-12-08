# 05 · Slack and Clopsy

[Home](../README.md) · [Integration catalogue](04-integrations.md)

## From a conversation to a durable task

The Clopsy reaction workflow gives an operator a small action in Slack that can become trackable work in CLOPS. The source message, its thread context and a direct item link make the handoff understandable in both places.

The reviewed source also retains structured shortcut intake. This account distinguishes the paths instead of assuming every older form was replaced by the reaction flow. [E05]

## Event sequence

~~~mermaid
sequenceDiagram
    participant Slack as Slack
    participant Intake as CLOPS intake
    participant Jobs as Processing
    participant Store as Records
    Slack->>Intake: Event delivery
    Intake->>Intake: Validate event context
    Intake->>Jobs: Record durable work
    Intake-->>Slack: Acknowledge receipt
    Jobs->>Slack: Read source context
    alt Context available
        Jobs->>Store: Find or create the same item
        Jobs->>Slack: Reply with item link
    else Context unavailable
        Jobs->>Jobs: Retain recovery path
    end
~~~

This is an abstraction of the reviewed behavior, not a private API contract.

Slack requires a prompt acknowledgment and may retry deliveries. The vendor recommends separating acknowledgment from heavier work, which explains why durable processing matters here. [R01]

## The two duplicate problems

| Duplicate problem | What needs to remain stable |
| --- | --- |
| The same delivery is retried | Receipt/processing identity |
| The same source message appears again after a move, archive action or receipt expiry | The item's source-message identity |

The second case is easy to miss. A short-lived receipt can prevent a duplicate today while still allowing one later. CLOPS's reviewed tests cover identity after moves, archiving and receipt expiry.

## A fast attempt with durable recovery

The reviewed implementation attempts processing after sending the initial response and also records durable fallback work. Tests cover both a successful immediate attempt and recovery when that attempt fails or never runs.

A fast attempt is an optimization. The durable path remains necessary for reliability. A retry must not remove another worker's reserved job or produce a second item.

An archived release sets a reply-time target and explicitly says live timing had not been verified. This case study makes no measured production-latency claim. [E10]

## What success means

Receiving the event is only the first step. The system also needs to retrieve usable context, create or find the task, and link it back to Slack. If reading the original message fails, a success reply would mislead the operator.

A failed reply is a different problem: the item may already exist. The retry should finish that communication using the same identity.

## An example

A team member flags a synthetic message, “The kitchen tap needs attention.” CLOPS captures one Unallocated item and preserves the source link. An editor later assigns a permitted property, tag and Maintenance destination.

If the delivery repeats after classification, the existing item is reused. The original Slack thread still leads to the same item. The example contains no real property or guest data.
