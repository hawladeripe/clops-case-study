# ADR 004 · Keep reporting concepts distinct

**Status:** observed in the reviewed implementation  
**Evidence:** E11, E12

## Context

An operational report can look precise while mixing incomplete source data, predictions and manually chosen objectives.

## Decision represented in the build

Keep actual, forecast and target values separate. Preserve currency precision, explicit overrides and forecast issuance context. Treat missing input as unknown rather than automatically zero.

## Consequences

Comparisons can require eligible, completed data. Future periods do not masquerade as actual results. Users must understand that an incomplete view is different from poor performance.

## Alternatives and tradeoff

A single blended number would simplify presentation but hide its meaning. Clearer semantics create more states to represent and test.

This decision is about report interpretation; it is not evidence of a forecast-accuracy or revenue result.
