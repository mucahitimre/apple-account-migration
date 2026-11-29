# Tested environment

Everything in this repository comes from one migration, CASE-001. Nothing has been tested elsewhere.

| Item | CASE-001 |
| --- | --- |
| macOS | 27.0.1 (Reported: operator, from the device information screen during CASE-001; screenshot not kept) |
| iOS | 27.3 (Reported: operator, from the device information screen during CASE-001; screenshot not kept) |
| Interface language | Turkish |
| Date | November 2026 |
| Devices | One Mac, one iPhone |
| Backup destination | One external disk, not encrypted (risk accepted by the operator) |
| Accounts | Two personal Apple Accounts owned by the same person; one holds an Apple Developer membership |
| AI tools | A chat assistant (planner), a second chat assistant (reviewer), a coding agent with a shell sandbox (executor), desktop automation and a device file bridge |

## What CASE-001 did, and what is new

The phase documents describe the method as it was carried out in CASE-001, plus safeguards added afterwards during review. The table separates the two.

| Carried out in CASE-001 | Newly written, not tested in CASE-001 |
| --- | --- |
| Account access check before any data step | Restore test into a safe target |
| Inventory of sources A, B and L | Second, independent backup; encrypted backup |
| One backup per source on one external disk, with SHA-256 manifests | Comparing every copy with its source at copy time |
| Readability checks of archives and exports | Metadata comparison |
| Sign-in to the new account; merge prompts answered by the operator | Preventive measures against unintended sync before sign-in |
| Calendar consolidation with Merge Calendar; .ics import of missing events | Planned choices for keeping local copies at sign-out |
| Removal of the old account from the iPhone as a secondary account | Synthetic contact and event sync tests |
| Service set-up and checks (App Store, App Store Connect, Game Center, iMessage, FaceTime, Find My, chat-app backup) | Separate purchase-history comparison on the account website |
| Developer check: identity count, profile listing, build test | Shared-calendar two-way test (left to the operator) |
| | Device-removal pre-checks in Phase 09 |
| | All executor prompt examples in the phase documents |

## Not tested

- Other OS versions, interface languages or regions.
- Managed Apple Accounts, families with several members at the start, shared Apple Developer teams.
- iCloud Photos merging, iCloud Drive merging, restoring from backup.
- Any agent product other than the ones used.
