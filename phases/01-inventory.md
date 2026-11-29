# Phase 01 — Inventory

Tested environment: [docs/tested-environment.md](../docs/tested-environment.md). Markings, data sources and labels: [README — Conventions](../README.md#conventions).

## Purpose

Record what sources A, B and L hold before anything changes, so that every later phase can be compared against it.

## Prerequisites

- **Mandatory:** Phase 00 is closed.

## Allowed actions

Read-only review, by the operator or by an executor inside its sandbox. For each source (A, B, L) and each device:

- iCloud services switched on, and the account each device is signed in to; account type read from the account settings, not from a list label (A10).
- Contacts and calendars with exact counts, including shared calendars and who they are shared with, subscriptions and invitations from others.
- Password and passkey counts per device (counts only).
- Local user files: main folders and their sizes.
- Photos libraries: location, size and whether iCloud Photos is on.
- iCloud Drive and iCloud-synced Photos: what is cloud-only and what has local copies. Local copies are recorded under their original source (A or B) with their sync relationship, not as L.
- Storage breakdown of each account (A13).
- Available capacity on each device and on the backup destination.
- Family Sharing, purchase sharing and iCloud+ sharing (A1); location sharing (A12).
- iMessage and FaceTime addresses; App Store and Game Center accounts; chat-app backup account and size.
- Subscriptions and the account each one is billed to.
- App-specific passwords (names only) and devices registered to each account.
- Developer inventory: number of signing identities (read by the operator, P2), provisioning profile listing with names and dates, Xcode account list (R4).

## Prohibited actions

- Changing any setting, signing in or signing out.
- Any agent reading password stores, keychain contents or password exports.

## Approval gates

- A command that cannot run inside the executor's sandbox is run by the operator.
- Moving to Phase 02: phase report reviewed.

## Acceptance criteria

- **Mandatory:** Every inventory line has a value, or Unknown with a reason.
- **Mandatory:** No *critical* value is Unknown. A value is critical when the backup scope or a later destructive step depends on it: the size of data to back up, the capacity of the backup destination, which source a data store belongs to, the account a device or service is signed in to, and the Developer inventory.
- **Mandatory:** The storage breakdown of both accounts has been read.
- **Waivable:** Non-critical Unknown values; if waived, each one is listed in the risk register.

## Reporting

The private operational report keeps exact values and the source of each value (screen, command, operator). Only the public version is rounded.

## Prompt example (newly written, untested in this form)

```text
Task: Phase 01 inventory, read-only.
Rules:
- Work only inside the sandbox the operator set up for this task. Do not run anything outside it,
  do not use sudo, do not raise or change your own permissions or settings, do not install tools.
- Do not create, change or delete any file except the report at <report path>.
- Do not read password stores, keychain item contents or password exports.
- If you cannot read a value, report Unknown and the reason. Never report 0 or empty instead.
Steps:
1. For each folder in <list of local folders>, report its size.
2. Report free space on <internal disk> and on <backup destination>.
3. List the files in <provisioning profile folders> with name, size and modification date.
Report: one table per step, exact values, and a list of everything reported as Unknown.
```

## Related

A1, A10, A12, A13, P2 in [docs/lessons-learned.md](../docs/lessons-learned.md); R4 in [docs/safety-model.md](../docs/safety-model.md).
