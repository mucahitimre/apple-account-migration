# Migration plan

Text in angle brackets, such as `<Day N>`, is a field to fill in. Markings, data sources and reporting states follow [README — Conventions](../README.md#conventions) and [docs/safety-model.md](../docs/safety-model.md).

## Header

| Field | Value |
| --- | --- |
| Plan version | `<v1.0>` |
| Start | `<Day 1>` |
| Roles | Operator `<role>` · Planner `<human/AI>` · Reviewer `<independent of planner>` · Executor `<agent or none>` |
| Tested environment of this run | `<OS versions, UI language>` |

## Data sources

| Source | What it holds | Devices | Notes |
| --- | --- | --- | --- |
| A — Account A cloud | `<iCloud data, Developer membership>` | `<...>` | Account A is kept |
| B — Account B cloud | `<existing data, if any>` | `<...>` | Target for personal data |
| L — Local device data | `<local contacts and calendars, user files, Photos libraries not synced to iCloud>` | `<...>` | Independent data that belongs to no account. Local cached or downloaded copies of A or B data (for example synced iCloud Drive files or an iCloud-synced Photos library) are listed under A or B with their sync relationship, not here |

## Devices

| Device | In scope for this run | If deferred: reason and later run |
| --- | --- | --- |
| `<Mac 1>` | `<yes/no>` | `<...>` |

Deferred devices are excluded from the acceptance criteria of Phases 04–08.

## Data types, methods and expected results

One method per data type. A second method needs a plan revision.

| Data type | From source | To | Method | Expected result | Backup in Phase 02 | Excluded? |
| --- | --- | --- | --- | --- | --- | --- |
| Contacts | `<A / L>` | `<B>` | `<...>` | `<exact count, identity check>` | `<yes>` | `<no>` |
| Calendars | | | | | | |
| Passwords and passkeys | | | Operator only | | Operator only | |
| `<...>` | | | | | | |

## Exclusions

| Data type | Source | Reason | Destructive steps it blocks | Operator acceptance |
| --- | --- | --- | --- | --- |
| `<...>` | `<...>` | `<...>` | `<...>` | `<Day N>` |

## Services

| Service | Account | Marking | Notes |
| --- | --- | --- | --- |
| Default contacts and calendar account | `<B>` | `<Mandatory>` | |
| iMessage and FaceTime | `<B>` | `<...>` | |
| Find My | `<B>` | Mandatory | |
| App Store / Game Center | `<B>` | `<...>` | Purchase history is not moved |
| App Store Connect | A | Mandatory | Unchanged |
| Family Sharing / iCloud+ sharing | `<B>` | `<...>` | |
| Chat-app backup | `<B>` | `<...>` | Confirmed before related cleanup |
| Passwords and passkeys | `<B>` | `<...>` | Operator only |
| Shared calendars / location sharing | `<B>` | `<...>` | Old sharing kept until replacement verified |

A service to be deferred must be marked Waivable here.

## Backup and retention

| Item | Decision |
| --- | --- |
| Destination and capacity | `<...>` |
| Encryption | `<encrypted / unencrypted with risk acceptance R-n>` |
| Second backup | `<yes / no>` |
| Retention after sign-off | `<period>` |

## Agent permissions

| Tool class | Used? | Allowed scope | Folders | Notes |
| --- | --- | --- | --- | --- |
| Shell inside a sandbox | `<yes/no>` | `<read-only inventory, comparison>` | `<...>` | No bypass, no own-permission changes, no tool installs without approval |
| Commands outside the sandbox | Operator only | — | — | |
| File-write tools | `<yes/no>` | `<copy step only>` | `<...>` | |
| Desktop automation | `<yes/no>` | `<apps>` | — | No account, merge or secret dialogs |
| Browser automation | `<yes/no>` | `<read-only>` | — | |
| Network | `<yes/no>` | `<...>` | — | No upload of exports or backups |

## Phase schedule and approval

| Phase | Planned day | State |
| --- | --- | --- |
| 00–09 (one row each) | `<Day N>` | `<Pending>` |

| Role | Decision | Date |
| --- | --- | --- |
| Reviewer | `<APPROVED / REVISION REQUIRED>` | `<Day N>` |
| Operator | `<approved>` | `<Day N>` |
