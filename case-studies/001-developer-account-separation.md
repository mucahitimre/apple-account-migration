# CASE-001: Separating a personal Apple Account from a Developer account

All names, addresses, identifiers, device names and exact figures are removed. Account A is the older account that keeps the Apple Developer membership; Account B is the newer personal account. Evidence labels follow [docs/lessons-learned.md](../docs/lessons-learned.md).

## Starting point

- Account A held an Apple Developer membership, a storage plan, a family with no other members, and contacts and calendars used on the iPhone as a second account.
- Account B already existed and was used for App Store purchases; a storage plan was added to it for the move.
- The Mac's main user was signed in to no Apple Account and held contacts and calendars stored only on the Mac (source L).

**Goal:** move personal services to Account B; keep Account A only for Developer work; delete no source data without a verified backup and the operator's approval; leave every Developer asset unchanged.

**Excluded from the move:** a third-party photo service outside the Apple Accounts; purchase history, which is not moved between accounts; the device backup and the documents and app data held in Account A's cloud storage, which were left in place (A13); and passwords and passkeys, which only the operator handled and which are not part of the documented backup.

## How the work was organised

The operator worked with an AI planner, an independent AI reviewer and, for a few read-only tasks, an AI coding agent in a sandbox ([docs/roles.md](../docs/roles.md)). The plan and the work went through many review rounds before operational closure.

## What happened, by phase

**00 Account access.** Access to Account A was secured before any data step, including a security wait and a trusted-number change (R1).

**01 Inventory.** Three sources were inventoried: A, B and L. The agent reported zero signing identities because its sandbox could not read the keychain; the operator found several (P2).

**02–03 Backup and verification.** One backup folder per source on one unencrypted external disk, with the risk accepted by the operator. SHA-256 manifests were created and archives were checked for readability. When this case study was prepared, every file listed in the backup manifests matched its recorded checksum (Verified). This does not show that the backup was complete, and whether copies were compared with their source files at copy time is not recorded (Unknown). Metadata was not compared and no restore was tested (R3).

**04 Account transition.** The Mac was signed in to Account B. Passwords and Keychain was already on after sign-in (A11). Turning on iCloud Contacts offered only *Continue and Merge* or Cancel (A3); with the operator's approval, local contacts were deleted under the A3 conditions after the backup. Declining the Calendar merge left only the server calendars on the Mac (A4); for the records compared, nothing was lost. Account B could not start its own family while it was the purchase-sharing account of Account A's family (A1); a temporary macOS user was used once to stop that family (P6).

**05 Data migration.** Calendars in Account B were consolidated with Merge Calendar, which kept event identities (A6). A search for missing events compared only same-named calendars, so a few events were imported twice; the duplicates were found and removed with approval (P1). Imported events gained an extra alert (A5).

**Security incident.** A temporary account connection needed an app-specific password, which was pasted into an AI chat. The operator reports revoking it a few hours later (Reported). The incident is recorded as an incident; its remediation does not remove it from the record (P7).

**06 Cloud validation.** On the iPhone, Account A's iCloud contacts looked like a Google account until the account settings showed otherwise (A10). Account A was then removed from the iPhone as a secondary account (Reported by the operator); the Apple Account itself was kept.

**07 Service configuration.** iMessage, FaceTime, Find My, App Store and Game Center were set to Account B. The location-sharing list was empty after the move (A12). A family invitation was sent from Account B; its acceptance was reported by the operator (Reported). A new chat-app backup was created under Account B; the old backup was not transferred. Its completion was seen on screen (Observed); the exclusion of videos was the operator's choice (Reported).

**08 Acceptance tests.** App Store Connect opened with Account A. Provisioning profile counts and listings were the same before and after the build test; file-level integrity was not established with checksums. The sandbox stopped the build, which the operator then ran (P3). The build failed because app extensions had no local development profiles. At the time, the reviewer accepted this result with an exception (P4). That was a review decision based on the evidence available, not proof that migration-related damage was impossible. A full successful build was not demonstrated. Synthetic sync tests were not done, and a separate purchase-history comparison remains Unknown.

**09 Cleanup.** With approval, temporary build output was deleted after the result was recorded. Backups were kept.

## Operational closure and open responsibilities

All phases were closed operationally. That does not mean every user responsibility was done. These items were left to the operator and were not counted as done:

- Deciding whether to cancel Account A's storage plan before renewal, under the R6 conditions; it held a device backup and documents or app data (A13).
- Adding a second trusted number to Account A.
- Removing old devices from the account device lists, after the Phase 09 checks.
- Explaining a difference in password counts between the Mac and the iPhone.
- Testing the new shared calendar in both directions, and only then removing the old sharing.
- Setting the default calendar on the Mac.

## What we would do differently

- Search the whole target account before calling anything missing (P1).
- Treat every merge prompt as a stop point, including the option to decline (A4, R2).
- Keep secrets out of AI chats from the start (P7).
- Plan a restore test and a second, encrypted backup, and compare copies with their sources at copy time (R3).
- Read the storage breakdown before assuming what the old account holds (A13).

## Limits

One migration, one environment ([docs/tested-environment.md](../docs/tested-environment.md)). Published from a personal account; personal details are removed, but full anonymity cannot be guaranteed.
