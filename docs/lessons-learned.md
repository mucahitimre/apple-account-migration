# Lessons Learned

## How to read this document

This document lists 20 findings from one real migration (CASE-001). Each finding states what happened, how strong the evidence is, where it applies, what it does not prove, and what it means for safety. Where a finding rests on more than one kind of evidence, each part is labelled separately.

**Evidence levels**

| Level | Meaning |
| --- | --- |
| Documented | Stated in official Apple documentation; a source link is required. |
| Verified | Measured or compared in CASE-001 (a count, a file comparison, a database query). Case-specific: it describes what happened in that environment and is not a guarantee elsewhere. |
| Observed | Seen on screen in CASE-001, in a specific version. Case-specific; the cause was not confirmed. |
| Reported | Stated by the operator; not independently checked. |
| Inferred | A conclusion or risk drawn from observations or general knowledge; not tested in CASE-001. |

**Environment for all findings**

- CASE-001: personal Apple Account separated from an Apple Developer account. Account A is the older account that keeps the Developer membership; Account B is the new personal account.
- macOS 27.0.1 and iOS 27.3, as reported by the operator from the device information screens (Reported). Turkish user interface. November 2026. See [tested-environment.md](tested-environment.md).
- One Mac, one iPhone, one external disk. Menu names below are given in English; the Turkish label seen in CASE-001 follows in brackets where it matters.

This document contains no Documented findings. Any statement about Apple's official behaviour needs an appropriate Apple source. Until one is cited, no finding should be read as Apple's official behaviour.

## Apple behaviour

### A1 — In CASE-001, the purchase-sharing account could not start its own family

- **What happened:** Account B could not start Family Sharing. The error said Account B was already used for shared purchases by the family of Account A. Account A's family had a single member (its organiser) and listed Account B as the account used to share purchases.
- **Evidence:** Observed.
- **Scope:** Two accounts owned by the same person, where the new account had been used for App Store purchases while the old account organised a family.
- **Limitations:** Not tested with families that have other members. Whether stopping the old family was strictly required, or whether changing the purchase-sharing account would have been enough, was not tested.
- **Safety implication:** Before planning Family Sharing on the new account, inspect the old account's family and purchase-sharing settings. Stopping a family affects every member; with other members present, this is a decision for all of them.

### A2 — A vCard export from iCloud.com had no contact photos

- **What happened:** A vCard export of the new account's contacts from iCloud.com contained no photos, while the same contacts showed photos in the iCloud.com interface. A field-by-field comparison therefore reported a false difference.
- **Evidence:** Verified (export file parsed; a sample of contacts checked in the interface).
- **Scope:** iCloud.com Contacts export in CASE-001.
- **Limitations:** Whether this applies to every export method or every account was not tested.
- **Safety implication:** Do not delete or merge contacts because an export "lacks" photos. Confirm photo differences in the interface first.

### A3 — Turning on iCloud Contacts with local contacts offered no "don't merge" option

- **What happened:** On macOS, with contacts stored locally, turning on iCloud Contacts offered only "Continue and Merge" (Sürdür ve Birleştir) or Cancel. The cloud account already held the same contacts. What a merge would have uploaded was not tested; it should not be assumed that it uploads every local record, or that it uploads none.
- **Evidence:** Observed.
- **Scope:** macOS 27.0.1, local-only contacts, target account already populated.
- **Limitations:** Behaviour with an empty target account, and the exact effect of a merge, were not tested.
- **Safety implication:** Deleting local contacts before turning on iCloud Contacts is an exception, not a default step. It is acceptable only when all of these hold: a verified backup exists; the target cloud is confirmed to hold the same records; iCloud Contacts stays off for the whole deletion; the operator checks on screen that only the local source (for example "On My Mac") is selected, so no cloud record is targeted; and the operator explicitly approves. In CASE-001 the deletion was done with iCloud Contacts off, on local records only (operator report).

### A4 — "Don't Merge" on the Calendar prompt left only the server's calendars on the Mac

- **What happened:** When iCloud Calendar was turned on, macOS asked whether to merge the Mac's iCloud calendar data. Choosing "Don't Merge" (Birleştirme) left only the server's calendars; the local copy disappeared from the Mac.
- **Evidence:** Observed.
- **Scope:** CASE-001 only. For the records compared beforehand, the local copy matched the server copy, so no loss was found in those records.
- **Limitations:** Not generalised. Records or fields that were not compared may have differed. Behaviour when local and server data differ is unknown.
- **Safety implication:** Archive local calendars before answering any merge prompt.

### A5 — Importing .ics files added default alerts

- **What happened:** A few events imported from .ics files arrived with one more alert each than the source file contained.
- **Evidence:** Verified (archive compared with the source files).
- **Scope:** macOS Calendar File > Import in CASE-001.
- **Limitations:** The cause is assumed to be the default alert setting; this was not checked.
- **Safety implication:** After an import, compare alerts as well as titles and times. Removing attendee and organiser data from .ics files changes the records: do it only as an explicit data transformation that the operator approves and the phase report records, never as a default import step. Even then, it cannot be guaranteed that no invitation or update notification is sent.

### A6 — "Merge Calendar" kept event identity and properties

- **What happened:** Three calendars were merged into another with Edit > Merge Calendar. All moved events kept the same unique identifier, times, all-day flag, recurrence, notes and alert count.
- **Evidence:** Verified (calendar archives compared before and after).
- **Scope:** Calendars inside the same iCloud account.
- **Limitations:** Not tested across accounts or with shared calendars.
- **Safety implication:** To consolidate calendars, merging is preferable to export, delete and re-import, which can change identities and alerts.

### A7 — A Calendar Archive contained the calendars present on the Mac at that moment

- **What happened:** File > Export > Calendar Archive produced an .icbu folder whose SQLite database held the calendars of every account added to the Mac at the time, including a temporarily added CalDAV account.
- **Evidence:** Verified (database queried read-only).
- **Scope:** CASE-001.
- **Limitations:** It is not guaranteed to be a complete copy of every cloud calendar, shared calendar or subscription.
- **Safety implication:** Check which accounts and calendars an archive contains before relying on it as a backup. Query a copy of the database, never the original.

### A8 — All-day events appeared at different times in .ics and in the archive

- **What happened:** All-day events in .ics exports and in the Calendar database used different time representations, so a naive comparison flagged them as missing.
- **Evidence:** Verified.
- **Scope:** Comparisons between .ics exports and the Calendar Archive database.
- **Limitations:** Only the two formats used in CASE-001 were compared.
- **Safety implication:** Compare all-day events by start and end date, recurrence and identity (unique identifier), not by date alone, and review apparent "missing" all-day events by hand.

### A9 — Duplicate invitation copies were read-only and were left untouched

- **What happened:** Two copies of the same event were read-only invitations sent by another person. They were not deleted or declined.
- **Evidence:** Observed: the copies were read-only invitations from another account. Inferred: deleting or declining them might send a reply to the organiser; this was not tested.
- **Scope:** Invitations received from another account.
- **Limitations:** No deletion was attempted.
- **Safety implication:** Do not delete invitation copies as part of a migration clean-up. The organiser should remove duplicates.

### A10 — A second iCloud account on the iPhone looked like a Google account

- **What happened:** In the Contacts lists screen, the old account's iCloud contacts appeared under an email address only. They were first assumed to be Google contacts. Settings > Calendar Accounts showed the account as iCloud (Mail, Contacts, Calendars).
- **Evidence:** Verified (the earlier assumption was wrong and was corrected).
- **Scope:** iOS 27.3 with an additional iCloud account added for Mail, Contacts and Calendars.
- **Limitations:** —
- **Safety implication:** Identify an account's type in the account settings, never from a list label.

### A11 — Passwords and Keychain were on after sign-in

- **What happened:** After signing in to Account B on macOS, "Passwords & Keychain" was already on although the plan wanted it off until passwords were handled manually.
- **Evidence:** Observed.
- **Scope:** macOS 27.0.1, Mac with local passwords and no previous Apple Account.
- **Limitations:** Whether local passwords were uploaded was not determined. The iPhone count did not change; the Mac count differed and was not explained.
- **Safety implication:** Check the iCloud service list immediately after sign-in and adjust it. This does not guarantee that sync has not already started: a backup does not prevent unintended sync. If preventing sync is mandatory, a preventive measure is needed before sign-in (for example, keeping that data off the device during sign-in); this was not tested in CASE-001. Otherwise, assume that anything left in place may be uploaded.

### A12 — Location sharing did not follow the account change

- **What happened:** After the move, the People tab in Find My on Account B was empty.
- **Evidence:** Observed.
- **Scope:** CASE-001; earlier sharing had existed under Account A.
- **Limitations:** The earlier sharing state under Account A was not inventoried.
- **Safety implication:** List the people you share location with before the move; re-invite them from the new account.

### A13 — The old account's storage held something other than expected

- **What happened:** The old account's storage was assumed to be mostly chat-app backups. The storage breakdown showed device backups and documents or app data instead.
- **Evidence:** Verified (the assumption was wrong and was corrected).
- **Scope:** CASE-001.
- **Limitations:** —
- **Safety implication:** Read the storage breakdown before cancelling a storage plan. Cancelling does not guarantee that data beyond the free tier will be kept.

## Process and tooling

These findings concern how the work was done, including the mistakes. The tooling findings depend on the agents and permissions used in CASE-001 and may not apply to other setups.

### P1 — A missing-items search that looked in only one place gave a wrong result

- **What happened:** Events were judged missing because only calendars with the same name were compared. The events existed in a differently named calendar, and importing them created duplicates. These were found and removed.
- **Evidence:** Verified (planner error, corrected).
- **Scope:** Any "what is missing in the target" comparison.
- **Limitations:** —
- **Safety implication:** Search the whole target account before declaring an item missing, and re-check counts after every import.

### P2 — A sandboxed agent reported a value it could not read as zero

- **What happened:** An agent running in a sandbox could not read the keychain and reported 0 code-signing identities. The operator ran the same command outside the sandbox and found several.
- **Evidence:** Verified.
- **Scope:** Agent sandboxes that block keychain access.
- **Limitations:** —
- **Safety implication:** A value an agent cannot read must be reported as Unknown, never as 0 or empty. Security-relevant inventory is confirmed by a person.

### P3 — The sandbox blocked the build; the build output went to the external disk

- **What happened:** In the sandbox, the build tool could not write its own build folder and stopped within seconds. The operator ran the build in a normal terminal. Its output was written to the external disk because the internal disk had little free space.
- **Evidence:** Verified.
- **Scope:** Specific to the CASE-001 environment: one agent sandbox configuration and one disk situation.
- **Limitations:** Other sandboxes may behave differently.
- **Safety implication:** Decide before the test where a build runs, with which permissions, and where its output goes.

### P4 — No migration-related build failure was identified

- **What happened:** A debug build for a physical device failed because two app extensions had no development provisioning profile on the Mac. The main app target reported no signing error. The failed build is recorded as unresolved.
- **Evidence:** Verified (count): the number of profile files was the same before and after the build. Verified (listing): the local profiles listed at the time had no entry for the two extensions. Not checked: profile file checksums were not compared, and whether these extensions ever had local profiles before CASE-001 cannot be shown.
- **Scope:** One app in CASE-001; provisioning updates were deliberately not allowed.
- **Limitations:** A successful full build was not demonstrated, and the failed build remains on record. The test shows only that no build failure caused by the migration was identified; it does not prove there was none.
- **Safety implication:** Classify build errors before blaming the migration. Do not allow automatic provisioning updates in a test meant to show that nothing changed.

### P5 — Some steps could not be automated

- **What happened:** The desktop automation could not operate file open and save panels or iPhone Mirroring, and could not act while the screen was locked. These steps were done by the operator.
- **Evidence:** Observed.
- **Scope:** The automation tooling used in CASE-001.
- **Limitations:** Other tools may differ.
- **Safety implication:** Plan these steps for a person from the start. Do not give an agent broader access just to get around such limits.

### P6 — A temporary macOS user was used once, as a controlled exception

- **What happened:** To stop the old account's family without signing the Mac's main user out of the new account, a temporary macOS user was created. It signed in to the old account, made that one change and was then deleted.
- **Evidence:** Verified (each step seen on screen).
- **Scope:** A single, narrow action in CASE-001. Whether a separate macOS user was required, or the best option, was not established. How Apple Accounts relate to macOS user sessions is not claimed here.
- **Limitations:** Signing in may register the Mac as a device of the old account. Leftover device entries were not checked.
- **Safety implication:** Treat it as an exception with its own approval, not as a standard technique. Keep the temporary user's iCloud services off, do only the planned action, sign out before deleting the user, then check the old account's device list.

### P7 — A secret pasted into a chat was revoked

- **What happened:** An app-specific password was pasted into a chat with an AI assistant while setting up a temporary account connection. It was revoked once the connection was no longer needed.
- **Evidence:** Reported (revocation done by the operator; not independently checked).
- **Scope:** Any secret shared with an AI tool.
- **Limitations:** In CASE-001 the password stayed valid for several hours.
- **Safety implication:** Invalidate an accidentally shared secret as soon as possible (revoke, rotate or replace it, as fits that secret), not at the end of the work. Better: type secrets only into the system dialog that needs them.

## What this document does not claim

- It does not describe Apple's official behaviour. It records what happened in one migration.
- It does not cover iCloud Photos merging, iCloud Drive merging, Managed Apple Accounts, other regions, other interface languages or other OS versions.
- It does not claim zero data loss. CASE-001 checked counts and contents for contacts and calendars. Backups were copied once to one external disk. SHA-256 manifests were created and archives were checked for readability. When this repository was prepared, every file listed in the backup manifests matched its recorded checksum. This does not show that the backup was complete, and whether copies were compared with their source files at copy time is not recorded (Unknown). Metadata was not compared and no restore test was run.
- Steps the operator reported but nobody checked independently (for example, accepting a family invitation) are not treated as completed.
- AI review does not replace the operator's own approval and checks.
