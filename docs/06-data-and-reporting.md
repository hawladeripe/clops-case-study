# 06 · Data migration and reporting

[Home](../README.md)

## Migrating existing work

The claims migration was treated as a workflow with preparation, preview/rehearsal, matching, import and reconciliation. It was not merely a bulk insert.

| Stage | Question it answers |
| --- | --- |
| Preparation | Is the source shaped consistently enough to map? |
| Matching | Which property, reservation and prior record does this row represent? |
| Preview | What will change before any write is made? |
| Import | Can the accepted mapping be applied without partial results? |
| Repeat-run check | Will another run reuse the same identity? |
| Reconciliation | Do the resulting records preserve the intended values and access? |

The local tests cover idempotency after a task moves, failure without partial records/categories, and continued permission rules for imported items. Production source rows and totals are deliberately excluded. [E09, E12]

## Why record identity matters

A task's location is not its identity. Moving an imported claim to another section must not make the next import think the original row has never been seen.

The same reasoning applies to Slack intake. Stable identity is a shared foundation for migration, automation, links and archives.

## Actuals, forecasts and targets

| Concept | Meaning |
| --- | --- |
| Actual | Revenue represented by the available accepted inputs for a period |
| Forecast | Model output based on eligible history |
| Target | An operational objective, possibly manually overridden |
| Variance | A comparison between actual and target when the required data is available |
| Forecast error | A comparison between an eligible forecast and completed actual data |
| Missing | Information not established; it is not automatically zero |

The implementation includes historical seasonality/trend logic and provisional handling for incomplete history. This public account describes the approach without publishing proprietary formulas or source. No accuracy percentage is asserted. [E11]

## Financial-data controls represented in tests

- Allocate stay revenue across the relevant periods without losing currency remainders.
- Keep currencies separate and account for currency precision.
- Treat a manual monthly replacement according to its explicit override meaning.
- Remove the contribution of a canceled reservation.
- Distinguish missing financial data from verified zero.
- Keep future periods separate from earned actuals.
- Preserve issued forecast context and avoid using future data as historical evidence.
- Compare completed, compatible actual/forecast pairs.

These are calculation and reporting controls. They are not an audit of the underlying financial records.

## Totals and filtered views

CLOPS distinguishes permission-scoped section totals from the table's selected tab, filters, date range and pagination. A user can narrow the table without changing what a section-wide card means.

Access rules still apply to both. An inaccessible record must not reappear through a total or selector.

## Archive and custom values

Archive state is kept separately from a view's layout. The reviewed design also preserves existing values when dropdown choices change and retains unedited vendor fields when an operator supplies a local override. [E07]
