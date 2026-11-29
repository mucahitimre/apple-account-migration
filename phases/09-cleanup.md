# Phase 09 — Cleanup

Tested environment: [docs/tested-environment.md](../docs/tested-environment.md). Markings, data sources and labels: [README — Conventions](../README.md#conventions).

## Purpose

Remove what is no longer needed, last and one item at a time.

## Prerequisites

- **Mandatory:** Phase 08 is closed, with no build HOLD.
- **Mandatory:** The verified backups are kept.

## Allowed actions

- Remove an old device from an account's device list, only after checking: who owns and uses it now, whether it is a trusted device for two-factor codes, the account's recovery options without it, and what removal means for Find My and Activation Lock.
- Revoke app-specific passwords that are no longer needed (P7).
- Remove temporary account connections.
- Delete temporary files only after confirming that the retained backup copy of the same data exists and was verified.
- Cancel the old account's storage plan only under the four R6 conditions; the chat-app backup condition in Phase 08 must also be met.

## Prohibited actions

- Remote erase of any device.
- Deleting Account A.
- Deleting backups before final sign-off and the retention period in the plan.
- Deleting invitation copies (A9), or stopping old calendar sharing before its replacement has passed a two-way test.

## Approval gates

- Every removal, revocation and deletion; the storage cancellation; final sign-off.

## Acceptance criteria

- **Mandatory:** Every device removal has its pre-checks recorded.
- **Mandatory:** Account A still exists and its Developer membership is unchanged.
- **Mandatory:** If storage cancellation is deferred to the operator after sign-off, the sign-off records that all four R6 conditions still apply to it.
- **Mandatory:** Each cleanup item is done, deferred with an owner, or cancelled with a reason; deferred items are not counted as done.
- **Mandatory:** The final sign-off ([templates/final-signoff.md](../templates/final-signoff.md)) is completed.

## Reporting

Cleanup list with each item's state and evidence, and the final sign-off.

## Related

A9, A13, P7 in [docs/lessons-learned.md](../docs/lessons-learned.md); R4, R6 in [docs/safety-model.md](../docs/safety-model.md).
