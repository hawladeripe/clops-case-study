# 07 · Access and confidentiality

[Home](../README.md) · [Public disclosure policy](../CONFIDENTIALITY.md)

## Authorization is part of the product

CLOPS combines account activity, role, enabled feature, tag membership and property relationships. Some users can also receive explicit access to properties without tags.

| Surface | Why the same scope matters |
| --- | --- |
| Table rows | Prevent reading unrelated operational records |
| Direct item links | Prevent bypassing a filtered list |
| Cell and form writes | Prevent changing records outside the user's scope |
| Counts and badges | Prevent revealing restricted workload through aggregates |
| Property and assignee options | Prevent choosing inaccessible relationships |
| Reservation synchronization | Prevent importing private context through an otherwise valid account |
| Archive | Preserve access rules after an item's active lifecycle |

The reviewed tests exercise these boundaries with synthetic fixtures. They do not replace an independent security review. [E08, E12]

## Application controls represented in the reviewed source

Account activation uses a bounded invitation/access flow. Inactive accounts are denied, view-only users cannot write, and administrative configuration is restricted.

Integration credentials are handled on the server, with tests for protected storage and omission from returned settings. Slack events are validated against their expected origin context before processing. Inputs and external identifiers are validated before they become operational relationships.

Private technical parameters, endpoints and configuration are outside this public account.

## Avoiding misleading shortcuts

A hidden menu item is not an authorization boundary. A valid reservation code is not permission to read a guest record. An incoming Slack event is not a grant of portal-wide access. A shared summary card must not reveal records excluded from its user's scope.

Those are design principles supported by the reviewed access code and tests.

## Public repository boundary

The case study includes conceptual diagrams, synthetic examples, a narrative and summarized validation. It excludes application source, database definitions, secrets, live payloads, staff/guest/client data, operational screenshots, import snapshots and deployment packages.

The SVG illustrations are created for this publication. They are not screenshots of the production application.

## Reporting a documentation problem

Public issues and pull requests should concern this documentation only. Do not attach private data or exploit details to a public issue. Use an established private channel with the project owner for sensitive material; this repository does not publish a private contact address.
