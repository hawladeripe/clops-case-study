# 02 · Product and workflows

[Home](../README.md)

## People and access

| Role | Working model |
| --- | --- |
| Administrator | Configure the portal, integrations, users, properties, tags and application settings |
| Editor | Work in granted features and property/tag scopes |
| Subscriber | Read permitted information; write actions are restricted |

These roles are combined with account state, enabled features, tags and explicit untagged-property permissions. A job title is not used as a substitute for access rules. [E08]

## Module map

| Module | Main views or capabilities | Important distinction |
| --- | --- | --- |
| Claims | Ongoing, For Today, Overdue, Submitted, On Review, Resolved, All Claims | Deadline and follow-up are different fields with different jobs |
| Maintenance | Ongoing, For Today, Overdue, Upcoming, Resolved | Follow-up scheduling changes the view without creating a new item |
| Reviews | Removal Tasks, For Today, Overdue, Processing, Resolved, Guest Reviews, Matrix | A guest review and the task created from it are related but distinct |
| Resolution | All resolutions, Cancellations, Relocations, Refunds | Type-specific views share records |
| Unallocated | Capture and triage | Missing classification should not prevent capturing useful work |
| Client feedback | Complaints, suggestions, compliments, action plans and outcomes | Feedback remains trackable as an operational record |
| Projections | Actuals, forecasts, targets and comparisons | A prediction is not earned revenue |
| Client overview | Property context and parent/child relationships | Relationships need consistent scope and identity |

The table describes the reviewed implementation. A newly performed end-to-end test of every live module is outside this retrospective.

## Claims: preserve the deadline

An active claim may appear in several views. A submitted claim can still be overdue. Recording a follow-up records work performed and the next planned action; it does not reset the deadline merely to remove a warning.

The workflow supports explicit status groupings and preserves manually selected dates. Imported older status labels are mapped into the newer vocabulary rather than being discarded. [E06, E09]

## Maintenance: make the next handoff clear

The maintenance stages describe progress through attention, vendor assignment, scheduling, work, user feedback and resolution. Due views use follow-up state. The sidebar badge focuses on the items needing attention, with permissions applied.

A useful acceptance scenario is: take an overdue maintenance item, record a new follow-up, and confirm it leaves the overdue view while retaining its identity, notes and source links.

## Reviews: separate source material from work

The guest-review feed provides context. Removal-related tasks record work performed in response. The matrix supports a different analytical view.

Repeatedly promoting the same review should reuse its task. Resolved tasks leave active-work views while the source-review context remains available. Internal follow-up defaults are application behavior, not a statement of external platform deadlines.

## Resolution and feedback

Cancellation, relocation and refund views are specialized presentations of resolution records. Their fields reflect different operational questions, but a change of view must not change the record's identity.

Client feedback has its own action and outcome context. This makes feedback part of the work queue rather than an isolated note.

## The shared-record principle

~~~mermaid
flowchart TD
    Task["One task record"] --> Status["Status and dates"]
    Task --> Context["Property, tag and source links"]
    Status --> Active["Active view"]
    Status --> Due["Due or overdue view"]
    Status --> Closed["Resolved view"]
    Context --> Scope["User access scope"]
    Scope --> Active
    Scope --> Due
    Scope --> Closed
~~~

This diagram illustrates filtering and visibility. It does not publish a database schema.
