# Phase 03 — Backup verification

Tested environment: [docs/tested-environment.md](../docs/tested-environment.md). Markings, data sources and labels: [README — Conventions](../README.md#conventions).

## Purpose

Check each backup on five separate points before anything changes: coverage, copy integrity, metadata integrity, readability and restoration.

## Prerequisites

- **Mandatory:** Phase 02 is closed.

## Allowed actions

- **Coverage:** compare record counts in each export with the Phase 01 counts for the same source.
- **Copy integrity:** compare the SHA-256 value of each source file with its copy.
- **Metadata integrity:** compare permissions, dates and extended attributes where they matter.
- **Readability:** open archives, parse vCard and .ics files, and query a copy of the Calendar Archive database read-only (A7).
- **Restoration:** restore into a target that is safe to change, if the operator chooses one. *Not tested in CASE-001.*

## Prohibited actions

- Changing the backups or the sources.
- Restoring into the real accounts.
- Reporting readability as restoration.

## Approval gates

- The choice of a restore target.
- Moving to Phase 04: no account change starts before this phase is closed.

## Acceptance criteria

- **Mandatory:** For every data type that a later destructive step affects, coverage, copy integrity and readability are confirmed. If they are not, that destructive step does not take place.
- **Mandatory:** No hash mismatch remains. An explained mismatch is not a resolved one: the affected backup does not authorise any destructive step until its integrity is established, for example by copying and checking it again.
- **Waivable:** Metadata comparison, only where no later step depends on the metadata.
- **Waivable:** Restoration test, only where the destructive steps that depend on the backup are covered by the mandatory checks above; the report then says that no restore was tested (CASE-001 ran none).

## Reporting

The five points are reported separately for each source and data type.

## Prompt example (newly written, untested in this form)

```text
Task: Phase 03 backup comparison, read-only except as stated.
Rules:
- Same sandbox rules as Phase 01, with one exception: you may write one copy of
  <Calendar Archive database> to <scratch folder>. Write nothing else.
- Exclude <password export path> and any other secret from every step, even when it sits
  inside a folder you are asked to walk: do not list its contents, open, copy or hash it.
  If you meet a file that looks like a secret, skip it and report only its path.
Steps:
1. For each pair in <source folder -> backup folder>, compute SHA-256 for every file on both
   sides, skipping excluded paths, and list missing files, extra files and mismatches.
2. Count the contacts in each .vcf file and the events in each .ics file in <backup folder>.
3. Copy <Calendar Archive database> to <scratch folder> and count events per calendar in the copy.
Report: exact counts per source (A, B, L), every mismatch, every skipped path, and every value
reported as Unknown.
```

## Related

A7 in [docs/lessons-learned.md](../docs/lessons-learned.md); R3 in [docs/safety-model.md](../docs/safety-model.md).
