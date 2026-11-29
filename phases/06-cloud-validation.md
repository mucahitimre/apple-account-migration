# Phase 06 — Cloud validation

Tested environment: [docs/tested-environment.md](../docs/tested-environment.md). Markings, data sources and labels: [README — Conventions](../README.md#conventions).

## Purpose

Confirm that the data is in Account B's cloud, then remove Account A from devices where it was added only as a secondary account, if planned.

## Prerequisites

- **Mandatory:** Phase 05 is closed.

## Allowed actions

- Compare the data on the account website and each device with the backups: photos in the interface (A2); all-day events by start, end, recurrence and identity (A8); the whole account before marking anything missing (P1).
- Query copies of databases read-only.
- **Secondary account removal:** after the relevant data has been validated and the operator approves, remove Account A from a device where it was added for Mail, Contacts or Calendars (A10). This removes the account from that device only; it does not delete the Apple Account.
- The old shared-calendar arrangement stays active until its replacement has passed a two-way test. If the test is left to the operator, the old sharing stays active until the operator has done it; the operator may verify and remove the old sharing after operational closure.

## Prohibited actions

- Fixing differences here; a fix returns to Phase 05 with its own approval.
- Deleting a "duplicate" without checking its identity.
- Deleting Account A, or stopping the old calendar sharing before the condition above is met.

## Approval gates

- Each secondary-account removal (identity check first).
- Returning to Phase 05.
- Moving to Phase 07: phase report reviewed.

## Acceptance criteria

- **Mandatory:** Every difference is classified as expected, explained or open.
- **Mandatory:** No open difference concerns required data or data that a later destructive step affects.
- **Waivable:** Open differences in optional data; each one is in the risk register.

## Reporting

Comparison table (data type, method, result, evidence label) and the list of accounts removed from devices.

## Related

A2, A8, A10, P1 in [docs/lessons-learned.md](../docs/lessons-learned.md).
