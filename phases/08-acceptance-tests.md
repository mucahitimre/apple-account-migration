# Phase 08 — Acceptance tests

Tested environment: [docs/tested-environment.md](../docs/tested-environment.md). Markings, data sources and labels: [README — Conventions](../README.md#conventions).

## Purpose

Show that services work with the intended accounts and that the Developer environment is intact.

## Prerequisites

- **Mandatory:** Phase 07 is closed.

## Tests

| Test | Done in CASE-001? |
| --- | --- |
| App Store shows Account B on each in-scope device | Yes |
| Purchase history compared separately for each account on the account website (it is not moved) | Unknown: account identity was confirmed; a separate purchase-history comparison was not established |
| App Store Connect opens with Account A | Yes |
| Game Center, iMessage, FaceTime and Find My show the intended account | Yes |
| Family Sharing shows the intended organiser and members; iCloud+ sharing reaches the intended members | Reported: family invitation accepted (operator); iCloud+ sharing not recorded |
| Passwords and passkeys: operator compares counts per device and tests sign-in on a few sites | No: counts differed and were left to the operator |
| Chat-app backup: account and completion confirmed | Yes |
| Synthetic contact and event created on one device appear on the others, then are removed (approval gate) | No |
| Shared calendar two-way test with the other person | No: left to the operator; old sharing stays active until done |
| Developer: signing identity count (operator) and profile listing with names and dates compared with Phase 01 | Yes |
| Developer build test with automatic provisioning updates off | Yes |

## Allowed actions

- The tests above. Commands outside the sandbox are run by the operator (P3).

## Prohibited actions

- Allowing automatic provisioning updates; creating or revoking certificates; downloading profiles.
- Classifying a build result without the classification below.

## Build classification

1. **PASS:** the build succeeds.
2. **ACCEPTED WITH EXCEPTION:** the build fails, and there is evidence that the identified cause is not attributable to the migration (for example, the missing item is shown to be absent independently of the account change), with the limits recorded. Identifying a failure alone is not enough. CASE-001 used this class; see P4 for its evidence and limits.
3. **HOLD:** migration-related damage cannot reasonably be excluded. Phase 09 does not start.

A waived or failed build is never classified as unrelated to the migration by default.

## Approval gates

- Creating the synthetic test records, and removing them after the test.
- The build, which the operator runs.
- Moving to Phase 09: phase report reviewed.

## Acceptance criteria

- **Mandatory:** App Store Connect opens with Account A, the Developer listing is unchanged, and the build is PASS or ACCEPTED WITH EXCEPTION.
- **Mandatory:** Every service the migration plan marks Mandatory passes its test above, with the intended account or members.
- **Mandatory:** Before any cleanup or storage cancellation related to it, the chat-app backup account and completion are confirmed.
- **Waivable:** Tests of services the plan marks Waivable, the synthetic sync test, and the shared-calendar two-way test; each waived test is recorded with its owner. The password and passkey tests are Waivable only when the migration plan marks passwords and passkeys Waivable; when the plan marks them Mandatory, they fall under the Mandatory criterion above. A waived test never authorises removing what it would have verified, such as the old calendar sharing.

## Prompt example (newly written, untested in this form)

```text
Task: Phase 08 Developer check, read-only except the report.
Rules: same sandbox rules as Phase 01. Do not run the build and do not change signing settings;
the operator runs the build outside the sandbox.
Steps:
1. Before the build: list <provisioning profile folders> with name, size, modification date
   and SHA-256.
2. After the operator reports the build finished: repeat step 1 and compare.
Report: both listings, every difference, and the build log excerpt the operator gives you.
```

## Related

A12, P2, P3, P4 in [docs/lessons-learned.md](../docs/lessons-learned.md); R4, R5 in [docs/safety-model.md](../docs/safety-model.md).
