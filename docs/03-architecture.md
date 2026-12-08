# 03 · Architecture

[Home](../README.md) · [Integrations](04-integrations.md)

## A practical layered application

CLOPS is a Laravel/PHP application with browser-based views, request handlers, domain services, relational persistence and background jobs. The source manifest targets PHP 8.3 or later; the reviewed local test runtime was PHP 8.4. The public account does not assert the exact current production runtime. [E01, E12]

| Layer | Responsibility |
| --- | --- |
| Browser workspace | Navigation, table views, filters, forms and inline editing |
| Application boundary | Authentication, input validation, permission checks and responses |
| Domain services | Claims, maintenance, reviews, sheet behavior, projections and totals |
| Persistence | Stable records, relationships, access scope, import identity and audit history |
| Integration adapters | Hospitable data and Slack communication |
| Background processing | Synchronization, intake processing, replies and recalculation |
| Delivery environment | PHP hosting, private configuration and operational job execution |

## Conceptual system map

~~~mermaid
flowchart TD
    Operator["Operator"] --> UI["CLOPS workspace"]
    UI --> App["Application and access rules"]
    App --> Store["Operational records"]
    App --> PMS["Hospitable"]
    Slack["Slack conversation"] --> Intake["Validated intake"]
    Intake --> Jobs["Processing and retry jobs"]
    Jobs --> Store
    Jobs -->|"Task link"| Slack
    App --> Email["Account email"]
    Legacy["Legacy records"] --> Import["Preview and reconciliation"]
    Import --> Store
    Store --> Reports["Workflow views and projections"]
    Reports --> UI
~~~

The diagram is a conceptual view. Production URLs, database structures, network layout and configuration are intentionally omitted.

## Ownership of information

| Information | Authoritative context | CLOPS responsibility |
| --- | --- | --- |
| Source conversation | Slack | Preserve a link and useful task context |
| Booking and property context | Selected Hospitable connection | Synchronize, match and enforce permitted use |
| Task lifecycle | CLOPS | Track classification, dates, status and action history |
| Access scope | CLOPS administration | Apply roles, features, tags and property rules consistently |
| Imported legacy identity | Import/reconciliation process | Prevent repeat imports from creating a new identity |
| Actual revenue inputs | Synchronized or explicitly entered records | Keep source/override meaning and currency precision |
| Forecast | Model output | Preserve issuance context and distinguish incomplete inputs |
| Target | Operational plan or explicit override | Keep separate from actuals and forecasts |

## Two identities for incoming events

A delivery identifier answers whether an event delivery has already been handled. A source-message identifier answers whether the underlying Slack message already has a CLOPS item. Those are different questions.

Keeping durable source identity on the item allows a later retry to find it even after a move or archive action. Temporary receipt retention alone would not provide that guarantee. [E02, E05]

## A shared record behind several views

The table layout and a record's lifecycle are separate concerns. A saved layout can change columns or dropdown choices; a task can change status or follow-up date. Neither operation should erase unrelated fields or create an independent copy of the task.

This separation also supports direct item links and consistent archive behavior.

## Engineering tradeoffs

The application uses a cohesive deployment with dedicated domain services, rather than requiring a separate service for each module. This keeps deployment practical while creating internal boundaries for different workflows.

That choice requires discipline: shared authorization, record identity and totals logic can affect many screens. The regression suite therefore covers these cross-cutting behaviors as well as individual features.
