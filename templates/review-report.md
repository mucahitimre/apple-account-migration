# Review report

Text in angle brackets is a field to fill in.

## Header

| Field | Value |
| --- | --- |
| Review ID | `<Review vX.Y>` |
| Reviewer | `<role>` |
| Reviewed | `<document or phase report, version>` |
| Previous review | `<Review vX.Y or none>` |
| Basis | `<documents and records supplied>` |

## Decision

`<APPROVED / APPROVED WITH NOTES / PARTIAL APPROVAL / REVISION REQUIRED / HOLD>`

## Checks

Each check has a **planned** column (should this review check it?) and a **result** column. Results: `Met`, `Not met`, `Pending`, `Unknown`, `Not applicable`.

| Check | Planned | Result | Evidence or note |
| --- | --- | --- | --- |
| Every Mandatory item is met; none closed by an exception | `<yes>` | `<...>` | |
| Every Waivable item is met or has a recorded exception | | | |
| No item is marked Verified without a described check | | | |
| Critical values are not Unknown | | | |
| Each irreversible action had its own operator approval | | | |
| No agent ran outside its sandbox or handled a secret | | | |
| Developer listing and build classification recorded | | | |
| No personal details in public summaries | | | |

## Required changes

1. `<change and the item it concerns>`

## Non-blocking notes

1. `<note>`

## Status

| Area | State |
| --- | --- |
| `<phase or document>` | `<CLOSED / ACCEPTED / REVISION / GO / HOLD>` |

## Limits of this review

`<e.g. based on the supplied documents; technical findings not independently reproduced>`
