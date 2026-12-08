# ADR 002 · Responsive Slack intake with durable recovery

**Status:** observed in the reviewed implementation  
**Evidence:** E02, E05, E10, E12

## Context

An incoming event needs a prompt acknowledgment. Reading source context, creating a task and replying to a thread can fail independently. Deliveries and jobs can repeat.

## Decision represented in the build

Record durable work, acknowledge receipt, attempt processing promptly, and retain a recovery path. Associate the item with its source message as well as tracking individual deliveries.

## Consequences

A retry can complete a failed step using the same task. Identity survives moves and archives. Success messages need to reflect actual capture rather than mere event receipt.

## Alternatives and tradeoff

Doing all external work before responding risks coupling acknowledgment to vendor latency. Using only a transient fast path risks losing unfinished work. Combining paths requires careful coordination so one successful attempt does not interfere with a different worker.

The archived response-time target is a target, not a measured production result.
