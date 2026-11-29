# Phase 04 — Account transition

Tested environment: [docs/tested-environment.md](../docs/tested-environment.md). Markings, data sources and labels: [README — Conventions](../README.md#conventions).

## Purpose

Sign the in-scope devices in to Account B for personal services while Account A keeps its Developer role.

## Prerequisites

- **Mandatory:** Phase 03 is closed.
- **Mandatory:** The migration plan lists the devices in scope for this run. Deferred devices are listed as excluded; they are excluded from the acceptance criteria of Phases 04–08 and need their own later run.
- **Mandatory:** The Developer inventory from Phase 01 is available.
- **Mandatory:** For data that must not sync to Account B, a preventive measure is in place before sign-in. A backup alone does not prevent sync (A11). *Preventive methods were not tested in CASE-001.*

## Allowed actions

- **Identity check:** before every sign-in, sign-out, merge answer or account removal, the operator confirms on screen which account (A or B) the dialog refers to.
- **Controlled sign-out:** where a device must leave an account, the operator decides in advance, per data type, whether to keep a local copy if the system offers it, and records the choice. *How these choices behave was not tested in CASE-001.*
- The operator signs in to Account B; agents never type credentials or answer account dialogs.
- Immediately after sign-in, the operator sets the iCloud service list as planned (A11).
- **Merges (R2):** every merge prompt is a stop point, not a default answer. Declining can also remove data (A4). Before answering, the operator works out what each available choice would do, confirms that the affected data has a verified backup, and approves the chosen answer.
- **Local contact deletion (A3):** in addition to R2, iCloud Contacts stays off for the whole deletion and only the local source is selected.
- Family Sharing changes as planned (A1); a temporary macOS user only as a controlled exception (P6).
- Account A stays signed in where Developer work needs it (Xcode, App Store Connect).

## Prohibited actions

- Signing Account A out of Xcode or changing team settings (R4).
- Deleting Account A.
- Any agent clicking a sign-in, merge, family or other account dialog.

## Approval gates

- Each sign-in, sign-out, merge answer and local deletion.
- Family Sharing changes; creating and deleting a temporary user.
- Moving to Phase 05: phase report reviewed.

## Acceptance criteria

- **Mandatory:** On every in-scope device, the signed-in account and iCloud service list match the plan.
- **Mandatory:** Every identity check, prompt, answer and approval is recorded.
- **Mandatory:** The Developer inventory is unchanged compared with Phase 01.

## Reporting

Per device: account, services on and off, prompts and answers, sign-out choices, by day number.

## Related

A1, A3, A4, A11, P6 in [docs/lessons-learned.md](../docs/lessons-learned.md); R2, R4, R5 in [docs/safety-model.md](../docs/safety-model.md).
