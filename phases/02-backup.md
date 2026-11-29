# Phase 02 — Backup

Tested environment: [docs/tested-environment.md](../docs/tested-environment.md). Markings, data sources and labels: [README — Conventions](../README.md#conventions).

## Purpose

Back up, from all three sources, every kind of data that sign-out, an account change, sync, a merge or a deletion could affect (R2, R3).

## Prerequisites

- **Mandatory:** Phase 01 is closed.
- **Mandatory:** The backup destination has enough capacity for the planned backup, based on Phase 01 values.
- **Mandatory:** The encryption decision is recorded; an unencrypted destination needs the operator's explicit risk acceptance.

## Allowed actions

- Back up sources A, B and L separately, each in its own folder.
- Export contacts per source as vCard (exports may lack photos, A2) and calendars as Calendar Archives and .ics files (A7).
- Copy local user files and Photos libraries that are in scope.
- Password export by the operator only, to a location no agent can read. The operator also handles any checksum of it.
- Compute SHA-256 values for the source files and the copies (R3), except the password export unless the operator computes it.
- An executor may write to the backup folders only during the copy step.

## Prohibited actions

- Any agent reading, copying or hashing a password export (R5).
- Deleting, moving or changing source data.
- Treating a verified export file as proof that the export contains every source record; record counts are compared in Phase 03.
- Uploading a backup to any service.

## Approval gates

- The operator's password export.
- Granting and removing executor write access to the backup folders.
- Every exclusion from the backup.
- Moving to Phase 03: phase report reviewed.

## Acceptance criteria

- **Mandatory:** A coverage list states, per source and data type, what was backed up.
- **Mandatory:** Every excluded data type is listed with the operator's explicit acceptance (for example a photo service outside the account scope).
- **Mandatory:** Every data type that a later phase can affect has a backup, or an accepted exclusion that blocks any destructive step on it.
- **Mandatory:** SHA-256 values are recorded for the sources and the copies (password export: operator only, or not hashed).
- **Waivable:** A second, independent backup.
- **Waivable:** Encryption; if waived, the risk acceptance is recorded (CASE-001 used an unencrypted disk with explicit acceptance).

## Reporting

Per backup item: source (A, B, L), data type, exact size, destination, encryption state, checksum file. The public version describes locations generally.

## Related

A2, A7 in [docs/lessons-learned.md](../docs/lessons-learned.md); R2, R3, R5 in [docs/safety-model.md](../docs/safety-model.md).
