# Phase 07 — Service configuration

Tested environment: [docs/tested-environment.md](../docs/tested-environment.md). Markings, data sources and labels: [README — Conventions](../README.md#conventions).

## Purpose

Set up the services that depend on the account. The migration plan marks each service Mandatory or Waivable; a service the operator wants to defer must be marked Waivable there.

## Prerequisites

- **Mandatory:** Phase 06 is closed.

## Allowed actions

All performed by the operator:

- Default account for new contacts and default calendar.
- iMessage and FaceTime addresses and sign-in.
- Find My with the intended account on each device.
- App Store and Game Center accounts.
- Family Sharing and iCloud+ sharing (A1).
- Shared calendars re-shared from Account B; location sharing re-invited (A12).
- Chat-app backup (for example WhatsApp) set to the intended personal account, and a backup started.
- Passwords and passkeys moved or set up by the operator (R5).
- Subscriptions reviewed one by one. This project does not claim that a subscription can be moved between accounts; the operator follows the provider's own process.

## Prohibited actions

- Any change to the Developer membership (R4).
- Any agent acting on payment, purchase, subscription, password or passkey settings.

## Approval gates

- Any change involving payment or a subscription; Family Sharing changes.
- Moving to Phase 08: phase report reviewed.

## Acceptance criteria

- **Mandatory:** Every service the plan marks Mandatory is configured as planned. Marking it Owner's responsibility or Cancelled does not satisfy it.
- **Waivable:** Services the plan marks Waivable; each deferred one is recorded with its owner.

## Reporting

Service table: service, device, account, plan marking, state.

## Related

A1, A12 in [docs/lessons-learned.md](../docs/lessons-learned.md); R4, R5 in [docs/safety-model.md](../docs/safety-model.md).
