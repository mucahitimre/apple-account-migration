# Phase 00 — Account access

Tested environment: [docs/tested-environment.md](../docs/tested-environment.md). Markings, data sources and labels: [README — Conventions](../README.md#conventions).

## Purpose

Make sure the operator can sign in to and recover both accounts before any data is touched (R1).

## Prerequisites

- **Mandatory:** The operator has recorded in the migration plan which account keeps the Developer membership (Account A) and which becomes the personal account (Account B).
- **Mandatory:** The migration plan has been drafted from [templates/migration-plan.md](../templates/migration-plan.md) and reviewed.

## Allowed actions

- The operator signs in to both accounts on the account website and confirms that two-factor authentication works.
- The operator checks the trusted phone numbers and adds a second one to Account A if planned.
- The operator records which recovery options exist, without recording keys or codes.
- The operator records the Developer membership status, renewal setting and role, read-only, and confirms App Store Connect access with Account A.

## Prohibited actions

- Any change to the Developer membership, renewal, team, certificates, private keys or provisioning profiles (R4).
- Any data step: export, deletion, merge, sign-in or sign-out on devices.
- Giving any agent a password, verification code, recovery key or app-specific password (R5).
- Any agent action on the account website.

## Approval gates

- Changing trusted numbers or recovery settings (operator, as planned).
- Moving to Phase 01: phase report reviewed.

## Acceptance criteria

- **Mandatory:** The operator signed in to both accounts during this phase.
- **Mandatory:** Each account has at least one working trusted phone number.
- **Mandatory:** The Developer membership status and App Store Connect access with Account A are recorded and unchanged.
- **Waivable:** Account A has a second trusted phone number; if waived, the risk register records why.

## Reporting

[templates/phase-report.md](../templates/phase-report.md). Security delays or recovery waits are recorded by day number.

## Related

R1, R4, R5 in [docs/safety-model.md](../docs/safety-model.md).
