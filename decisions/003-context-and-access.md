# ADR 003 · External context stays inside the access model

**Status:** observed in the reviewed implementation  
**Evidence:** E04, E08

## Context

A valid external connection can return more information than a particular operator should use. A previously synchronized reservation can also become inappropriate after an account, code or permission change.

## Decision represented in the build

Validate reservation context for the current action and apply portal feature, property and tag permissions. Require renewed synchronization when relevant inputs change. Apply related scope to rows, selectors, counts and writes.

## Consequences

Context enrichment supports the workflow without turning a vendor token into unrestricted operator access. Error states and resynchronization become part of the user experience.

## Alternatives and tradeoff

Trusting any previously fetched result would reduce clicks but could bind work to the wrong account or reveal inaccessible context. Explicit checks add complexity while making the action's meaning clearer.
