# ADR 001 · Shared records behind operational views

**Status:** observed in the reviewed implementation  
**Evidence:** E03, E06, E07

## Context

Operators need several views of the same work: active items, items needing attention, processing items and resolved items. Independent copies would let notes, status and ownership diverge.

## Decision represented in the build

Keep one operational record and derive each view from its state, dates and the current user's access scope. Keep view customization distinct from record identity.

## Consequences

A record can appear in several useful views without duplication. Moving or archiving it can preserve source links. The implementation must keep filters, badges, totals, permissions and lifecycle rules consistent.

## Alternatives and tradeoff

Separate tables or copied rows for each view might make an early prototype straightforward, but would complicate reconciliation and automation. Shared records require more deliberate query and permission design.
