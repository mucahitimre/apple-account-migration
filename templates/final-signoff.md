# Final sign-off

Text in angle brackets is a field to fill in.

## Phases

| Phase | Final state | Evidence (report version, review ID) | Exceptions |
| --- | --- | --- | --- |
| 00 Account access | `<CLOSED>` | `<...>` | `<...>` |
| 01 Inventory | | | |
| 02 Backup | | | |
| 03 Verification | | | |
| 04 Account transition | | | |
| 05 Data migration | | | |
| 06 Cloud validation | | | |
| 07 Service configuration | | | |
| 08 Acceptance tests | | | |
| 09 Cleanup | | | |

## Actions by outcome

| Action | Outcome (Completed / Deferred / Cancelled) | Owner if deferred | Evidence or reason |
| --- | --- | --- | --- |
| `<...>` | `<...>` | `<...>` | `<...>` |

## Mandatory controls

| Control | Result | Evidence |
| --- | --- | --- |
| No source data deleted or merged without a verified backup and operator approval | `<Met / Not met>` | `<...>` |
| No agent handled a secret or ran outside its sandbox | | |
| Account A exists; Developer membership, team and App Store Connect access unchanged | | |
| Signing assets: identity count, profile listing (names, dates, checksums where taken) and build classification | | Equal counts alone do not show that assets are unchanged; record what was compared and what was not |
| Storage cancellation, now or deferred, is bound by all four R6 conditions | | |

## Security incidents and remediation

| Incident | When | Exposure | Mandatory control violated? | Contained and remediated? | Unresolved risk blocks operational closure? | Remediation | State |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `<e.g. an app-specific password was pasted into an AI chat (CASE-001)>` | `<Day N>` | `<what and for how long>` | `<yes: R5 / no>` | `<yes / partly / no>` | `<yes / no, with reason>` | `<revoked on Day N>` | `<Reported / Verified>` |

Record every incident, including small ones. A remediated incident stays on the record as an incident; remediation is recorded next to it, never instead of it. An unresolved incident that affects a Mandatory control blocks operational closure; no reviewer or operator decision overrides this. For any other unresolved incident, the reviewer records whether it blocks closure and why.

## Backups retained

| Backup | Source (A / B / L) | Location (general) | Encrypted | Keep until |
| --- | --- | --- | --- | --- |
| `<...>` | `<...>` | `<...>` | `<yes / no, risk R-n>` | `<...>` |

## Closure

| Item | State |
| --- | --- |
| Operational closure (all phases closed) | `<yes / no>` |
| All user responsibilities completed | `<yes / no; list open items above>` |

Operational closure does not mean that every user responsibility is done.

| Role | Decision | Date |
| --- | --- | --- |
| Reviewer | `<APPROVED / NOT APPROVED>` | `<Day N>` |
| Operator | `<signed off>` | `<Day N>` |
