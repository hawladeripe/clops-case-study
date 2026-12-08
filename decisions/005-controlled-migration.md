# ADR 005 · Preserve identity through migration

**Status:** observed in the reviewed implementation and tests  
**Evidence:** E09, E12

## Context

Existing claims need to enter the new workflow without losing meaning, creating duplicates, or bypassing permissions. A later rerun may encounter a task that has moved.

## Decision represented in the build

Use a preparation, matching, preview, import and reconciliation process. Retain import identity independently of current task location. Require failures to avoid partial records or categories.

## Consequences

Migration can be rehearsed and repeated with defined behavior. Ambiguous matches need review. Imported data remains subject to ordinary access and lifecycle rules.

## Alternatives and tradeoff

A one-off bulk load can be quick but makes retries, traceability and reconciliation harder. The controlled approach requires more up-front mapping and validation.
