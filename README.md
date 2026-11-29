# apple-account-migration

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE)
[![Release](https://img.shields.io/github/v/tag/mucahitimre/apple-account-migration?label=release)](https://github.com/mucahitimre/apple-account-migration/tags)
[![Type: documentation](https://img.shields.io/badge/type-documentation-blue.svg)](#repository-layout)
[![Based on: 1 real migration](https://img.shields.io/badge/based%20on-1%20real%20migration-orange.svg)](docs/tested-environment.md)

A safety-first, phase-by-phase method for moving your personal Apple services from one Apple Account to another, while the old account stays in use for Apple Developer work. It is written for people who let AI assistants help with planning, checking and routine commands, but keep every decision and every irreversible step in human hands.

**[Safety model](docs/safety-model.md)** · **[Lessons learned](docs/lessons-learned.md)** · **[Phases](#how-it-works)** · **[Templates](#getting-started)** · **[Case study](case-studies/001-developer-account-separation.md)** · **[Türkçe](README.tr.md)**

> This is documentation, not software. Nothing here is enforced by a tool. Following it does not guarantee that no data will be lost. This project is not affiliated with, endorsed by or supported by Apple Inc.

## At a glance

- **The human decides.** Every sign-in, merge answer, deletion and payment is done and approved by the account owner.
- **Backups are checked, not assumed.** Coverage, copy integrity, metadata and restore are four separate questions.
- **Agents stay in their sandbox.** Anything that needs more is handed to the operator; secrets never reach an agent.
- **Every claim carries its evidence.** Findings are labelled Documented, Verified, Observed, Reported or Inferred.

## Who it is for

- You have two Apple Accounts, and your personal data and services are split between them.
- One account holds an Apple Developer membership that must keep working.
- You want a written plan, backups you have checked, and independent review before anything is deleted or merged.

It is **not** a guide for Managed Apple Accounts, iCloud Photos or iCloud Drive merges, family-wide migrations or regions and languages other than the one tested. See [docs/tested-environment.md](docs/tested-environment.md).

## How it works

Four roles share the work ([docs/roles.md](docs/roles.md)): the **operator** (you) decides and performs every sign-in and irreversible step; a **planner** writes the plan; an independent **reviewer** checks it; an optional **executor** agent runs read-only or approved commands inside its sandbox.

The work runs in ten phases. Each phase lists its prerequisites, allowed and prohibited actions, approval gates, acceptance criteria and reporting. Every arrow below is an approval gate: the next phase starts only after the phase report has been reviewed.

```mermaid
flowchart LR
    subgraph Prepare
        P00[00 Account access] --> P01[01 Inventory] --> P02[02 Backup] --> P03[03 Verification]
    end
    subgraph Move
        P04[04 Account transition] --> P05[05 Data migration] --> P06[06 Cloud validation] --> P07[07 Service configuration]
    end
    subgraph Prove and clean up
        P08[08 Acceptance tests] --> P09[09 Cleanup]
    end
    P03 --> P04
    P07 --> P08
```


| Phase | File |
| --- | --- |
| 00 Account access | [phases/00-account-access.md](phases/00-account-access.md) |
| 01 Inventory | [phases/01-inventory.md](phases/01-inventory.md) |
| 02 Backup | [phases/02-backup.md](phases/02-backup.md) |
| 03 Backup verification | [phases/03-verification.md](phases/03-verification.md) |
| 04 Account transition | [phases/04-account-transition.md](phases/04-account-transition.md) |
| 05 Data migration | [phases/05-data-migration.md](phases/05-data-migration.md) |
| 06 Cloud validation | [phases/06-cloud-validation.md](phases/06-cloud-validation.md) |
| 07 Service configuration | [phases/07-service-configuration.md](phases/07-service-configuration.md) |
| 08 Acceptance tests | [phases/08-acceptance-tests.md](phases/08-acceptance-tests.md) |
| 09 Cleanup | [phases/09-cleanup.md](phases/09-cleanup.md) |

The core rule ([docs/safety-model.md](docs/safety-model.md)): nothing that cannot be undone happens without a verified backup and the operator's explicit approval.

## Getting started

1. Read [docs/safety-model.md](docs/safety-model.md) and [docs/lessons-learned.md](docs/lessons-learned.md).
2. Copy [templates/migration-plan.md](templates/migration-plan.md) and fill it in. Have it reviewed.
3. Work through the phases in order. Close each one with [templates/phase-report.md](templates/phase-report.md) and a review ([templates/review-report.md](templates/review-report.md)).
4. Track risks in [templates/risk-register.md](templates/risk-register.md); finish with [templates/final-signoff.md](templates/final-signoff.md).

## Conventions

These conventions apply to every phase document and template.

**Markings.** Every prerequisite and acceptance criterion is **Mandatory** or **Waivable**. A Mandatory item cannot be closed by an exception, and operator approval does not override it. A Waivable item may be closed by an exception that the operator explicitly accepts and the reviewer records.

**Two label sets.** *Evidence labels* (Documented, Verified, Observed, Reported, Inferred) say how a finding is known. *Reporting states* (Verified, Reported, Pending, Owner's responsibility, Unknown, Cancelled) say where an item stands in a phase report. Two words appear in both sets, so every report table names the set its column uses.

**Three data sources.** **A** is Account A's cloud data (the account that keeps the Developer membership). **B** is Account B's cloud data (the new personal account). **L** is independent local data that belongs to no account, such as contacts and calendars stored only on the Mac, user files, or a Photos library that is not synced to iCloud. Local cached or downloaded copies of cloud data, such as iCloud Drive files kept on the Mac or a Photos library synced with iCloud Photos, belong to A or B, not L; the inventory records their original source and how they sync.

**Private and public.** Operational reports keep exact values, because exact counts are needed to verify the work. Rounding and removing personal details apply only to material meant for publication.

**Prompt examples.** Some phases include example task descriptions for an executor agent. CASE-001 records name the agent tasks that were used for inventory, backup comparison and the build test, but not their text. The examples are **newly written and untested in this form**.

## Evidence

Every finding is labelled Documented (official Apple documentation, with a link), Verified (measured in the case study), Observed, Reported or Inferred. Nothing labelled Verified is a guarantee outside the environment where it was seen.

## Limitations

- The whole method comes from **one real migration** ([CASE-001](case-studies/001-developer-account-separation.md)) in one environment.
- Many environments and procedures are **untested**: other OS versions, languages and regions, other account and family set-ups, restore tests and several of the recommended checks. [docs/tested-environment.md](docs/tested-environment.md) lists what was and was not done.
- There is **no guarantee of zero data loss**, even if every rule is followed.
- **AI review does not replace** the operator's own approval and verification. An AI planner or reviewer can be wrong, as the lessons learned show.

## Repository layout

```text
README.md, README.tr.md, LICENSE, SECURITY.md, CHANGELOG.md
docs/            safety-model, roles, lessons-learned, tested-environment
phases/          00-account-access ... 09-cleanup
templates/       migration-plan, review-report, phase-report, risk-register, final-signoff
case-studies/    001-developer-account-separation
```

## Case study

[case-studies/001-developer-account-separation.md](case-studies/001-developer-account-separation.md) describes the one real migration this method comes from, with personal details removed.

## Contributing

Corrections and reports of other environments are welcome as issues. Never include personal data, screenshots, identifiers or secrets. For anything sensitive, follow [SECURITY.md](SECURITY.md).

## License and attribution

Copyright © 2026 mucahitimre. Licensed under the Creative Commons Attribution 4.0 International License (CC BY 4.0); see [LICENSE](LICENSE).

Suggested attribution: *apple-account-migration by mucahitimre, licensed under CC BY 4.0.*

Apple, iCloud and related names are trademarks of Apple Inc.

Türkçe özet: [README.tr.md](README.tr.md).
