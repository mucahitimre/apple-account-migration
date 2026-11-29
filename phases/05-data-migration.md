# Phase 05 — Data migration

Tested environment: [docs/tested-environment.md](../docs/tested-environment.md). Markings, data sources and labels: [README — Conventions](../README.md#conventions).

## Purpose

Move personal data to Account B, using one approved method per data type.

## Prerequisites

- **Mandatory:** Phase 04 is closed.
- **Mandatory:** The migration plan names exactly one method per data type (for example: calendars within Account B consolidated with Merge Calendar; missing events imported from .ics). A second method for the same data type needs a plan revision.

## Allowed actions

- Move each data type by its planned method only.
- Calendars: consolidate within the same account with Merge Calendar (A6); before importing, search the whole target account (P1); after importing, compare alerts as well (A5).
- Removing attendee or organiser data only as an approved data transformation (A5).
- Invitations from other people are left untouched (A9).
- Passwords and passkeys: operator only (R5).

Shared calendars and location sharing are configured in Phase 07, not here.

## Prohibited actions

- Deleting source data in Account A.
- Deleting or declining invitation copies.
- Using a method other than the planned one.

## Approval gates

- Each import, merge, deletion and data transformation.
- Moving to Phase 06: phase report reviewed.

## Acceptance criteria

- **Mandatory:** Counts match the expected result for each data type, **and** record contents and identities match where relevant (unique identifier, title, start and end, recurrence for events; key fields for contacts). Matching counts alone are not enough.
- **Mandatory:** Every duplicate created is found and accounted for (P1).
- **Mandatory:** Every data transformation is listed with its approval.
- **Waivable:** Data the plan marks as optional; items left behind are listed.

## Reporting

Per data type: method, exact before and after counts, identity comparison result, transformations.

## Related

A3, A5, A6, A9, P1 in [docs/lessons-learned.md](../docs/lessons-learned.md); R2, R5 in [docs/safety-model.md](../docs/safety-model.md).
