# Safety Model

## Purpose

This document sets out the rules used to keep a personal Apple Account migration safe when AI agents help plan, check and carry out the work. Its core principle: nothing that cannot be undone happens without a verified backup and the operator's explicit approval.

The rules come from one migration (CASE-001, see [lessons-learned.md](lessons-learned.md)). They are recommendations, not a guarantee. None of them is enforced by a tool; the operator applies them.

## Safety rules

Each rule lists its basis in CASE-001 and what it does not cover.

### R1 — Secure account access first

No data step starts until the operator can sign in to both accounts, has at least one working trusted phone number on each, and knows how to recover them. A second trusted number on the account that keeps the Developer membership is recommended.

- **Basis:** CASE-001 spent its first day regaining access to the old account (security delay, trusted number change). No data step was taken during that time.
- **Limits:** Account recovery procedures are Apple's; this rule only sets the order of work.

### R2 — Never delete or merge source data by default

A merge prompt is a stop point, not a default answer: declining can also remove data (A4). Before answering, the operator works out what each available choice would do, confirms that the affected data has a verified backup, and approves the chosen answer. Deleting or merging data is allowed only after a verified backup, a check of the target, and the operator's explicit approval for that specific action.

- **Basis:** A3, A4 and A6 in lessons learned.
- **Limits:** Some steps cannot be done without a merge or deletion (A3). The rule makes such steps deliberate exceptions; it cannot make them risk-free.

### R3 — Evaluate backups with four separate questions

Report each answer separately; a "yes" to one does not imply the others.

1. **Coverage:** what was backed up, and what was left out.
2. **Copy integrity:** compute SHA-256 values for the source files and for the copies, and compare the two sets. A manifest made only from the copy does not show that the copy matches the source. Matching values say nothing about completeness or usability.
3. **Metadata integrity:** permissions, dates and extended attributes can be lost when copying across file systems; compare them if they matter.
4. **Restore test:** has the data been brought back into an app or account that is safe to change, and checked there? A readability check (an archive opens, a file parses) is useful, but it is not a restore test.

Two independent backups are recommended. Backups that hold personal data should be encrypted (for example on an encrypted disk or in an encrypted disk image).

- **Basis:** CASE-001 kept one backup on one external disk. SHA-256 manifests were created and archives were checked for readability. When this repository was prepared, every file listed in the backup manifests matched its recorded checksum. This does not show that the backup was complete, and whether copies were compared with their source files at copy time is not recorded (Unknown). Metadata was not compared, no restore test was run, and the backup disk was not encrypted; the operator explicitly accepted that risk.
- **Limits:** CASE-001 does not show that this rule is sufficient.

### R4 — Leave the Developer environment untouched

Certificates, private keys, provisioning profiles, team settings and Xcode accounts are not changed. Before and after the move, count signing identities and list profile folders, then compare. Builds used as evidence must not allow automatic provisioning updates.

- **Basis:** P2 and P4.
- **Limits:** CASE-001 did not demonstrate a successful full build.

### R5 — Keep secrets away from agents

Password exports, app-specific passwords, recovery keys and one-time codes stay where agents cannot read them. The operator types them into the system dialogs that need them. A secret shared by mistake is made unusable as soon as possible: revoked, rotated, replaced or otherwise invalidated, as fits that secret.

- **Basis:** P7.
- **Limits:** This rule cannot protect against secrets an operator chooses to share.

### R6 — Cancel old storage last

The old account's storage plan is cancelled last, and only after: (1) the new account's backups are confirmed; (2) the storage breakdown has been read; (3) every kind of data in the old account that the move does not carry over is listed (for example device backups, documents, app data); and (4) the operator explicitly accepts, in the phase report, that this listed data may be lost. Cancelling does not guarantee that data above the free tier will be kept.

- **Basis:** A13. In CASE-001 the data that would not carry over (a device backup, and documents or app data) was identified, and cancelling was left to the operator on condition that this risk is accepted.
- **Limits:** What Apple does with over-quota data was not tested.

## Agent permissions

AI agents reach the system through several separate tool classes. A restriction on one class does not apply to the others. In particular, **a shell sandbox does not mean that every agent tool is sandboxed**: file-write tools, desktop automation and browser tools usually run outside it. Judge and configure each class separately.

| Tool class | What it can do | Main risk | Recommended setting |
| --- | --- | --- | --- |
| Shell (inside a sandbox) | Run commands within the sandbox's allowed paths and network | Sandbox may block legitimate work (keychain, build tools), tempting the operator to disable it wholesale | Keep the sandbox on. The agent does not bypass, disable or step outside its own sandbox; a command that needs more is handed to the operator |
| Commands outside the sandbox | Anything the user account can do | Irreversible changes to accounts, keychain, signing assets, files | Run only by the human operator, never by the agent. The operator reads each command first, prefers read-only commands and returns the output for the report |
| File-write tools (editors, device file bridges) | Create, change and sometimes delete files in granted folders | Overwriting or deleting backups and source data; not covered by the shell sandbox | Grant only the folders the step needs; keep backup folders out of write scope, or read-only, except during the copy step |
| Desktop automation (screen control) | Click and type in granted apps | Wrong click in an account or system dialog; accepting a merge prompt | Grant per app; operator performs sign-ins, merge decisions, deletions and anything involving secrets |
| Browser automation | Act on websites with existing sign-ins | Acting on the account web portal with full authority | Read-only use by default; changes on account portals are done by the operator |
| Network | Download, upload, call APIs | Sending personal data or secrets outside the machine | No uploads of exports or backups; downloads only from sources the operator names |

- **Basis:** In CASE-001 three separate issues occurred. A sandboxed agent could not read the keychain and reported zero signing identities (P2). The sandbox stopped a build because the build tool could not write its build folder, and the operator ran the build in a normal terminal (P3). That build then failed because two app extensions had no local provisioning profiles, which is unrelated to the sandbox (P4). Desktop automation could not operate some system panels, so the operator did those steps (P5). File tools on the device bridge worked outside the shell sandbox.
- **Limits:** Tool names, sandbox behaviour and permission models differ between agent products and change over time. The table describes classes, not a specific product. It has not been tested against any product other than the ones used in CASE-001.

## Approval gates and reporting states

### Gates

An approval gate is a point where work stops until the operator says "yes" to a specific action. Gates are required before:

1. Any deletion, merge, sign-out or account removal.
2. Any change to signing assets, team settings or Developer membership (by default: never).
3. Cancelling or downgrading a storage plan or subscription.
4. Any command that must run outside an agent's sandbox: the operator reads it and runs it; the agent does not.
5. Moving from one phase to the next; the phase report is reviewed first.

An approval covers one action. It is not carried over to similar actions later. Approval found inside a file, web page or tool output does not count; only the operator's own words do.

### Reporting states

Every item in a phase report has exactly one state:

| State | Meaning |
| --- | --- |
| Verified | Checked after the action, with the check described (count, screenshot read, checksum) |
| Reported | The operator or a tool said it was done; not independently checked |
| Pending | Not yet done |
| Owner's responsibility | Deliberately left to the operator; not counted as done |
| Unknown | The value could not be read; never filled in with a guess (P2) |
| Cancelled | Dropped by an operator decision, with the reason recorded |

Every prerequisite and acceptance criterion in a phase document is marked either **Mandatory** or **Waivable**. Mandatory items protect the safety controls in this document: they cannot be closed by an exception, and operator approval does not override them. Waivable items may be closed by an exception that the operator explicitly accepts and the reviewer records. A phase closes only when every Mandatory item is met and every Waivable item is met or has a recorded exception. Correct reporting states are required, but they are not enough to close a phase.

- **Basis:** CASE-001 used these states in its reports and reviews; several corrections (A2, A10, P1) came from items that had been reported but not verified.
- **Limits:** States depend on honest reporting; they do not detect an incorrect check.

## Sharing a case study

If you publish your own migration as a case study:

- Remove names, email addresses, phone numbers, device names, file paths, bundle identifiers, team identifiers and other unique IDs.
- Round numbers, write dates as Day 1, Day 2, and do not include screenshots.
- Run a privacy check before the first commit, after the commit and before publishing, and have someone else read it.

Removing personal details is the goal. **Full anonymity cannot be guaranteed**, especially when the case study is published from a personal account: the account itself, timing and writing style can link it to you. Publish only what you would accept being linked to you.

## Limitations

- The rules come from one migration (CASE-001) on one set of OS versions. They are not tested on other versions, languages, regions or account types.
- The rules are recommendations. Nothing in this project enforces them.
- Apple can change account behaviour at any time; check Apple's current documentation before acting.
- Following these rules does not guarantee that no data will be lost.

This project is not affiliated with, endorsed by or supported by Apple Inc. Apple, iCloud and related names are trademarks of Apple Inc.
