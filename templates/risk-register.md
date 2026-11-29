# Risk register

Text in angle brackets is a field to fill in.

| ID | Risk | Phase | Likelihood | Impact | Mitigation | Residual risk | Exception ID | Depends on | Owner | State | Accepted by and when |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `<R-n>` | `<...>` | `<NN>` | `<L/M/H>` | `<L/M/H>` | `<...>` | `<what remains after mitigation>` | `<E-n or —>` | `<open dependency>` | `<...>` | `<open / mitigated / accepted / closed>` | `<operator, Day N>` |

Accepting a risk never turns a Mandatory item into a Waivable one and never replaces a Mandatory control.

Risks seen in CASE-001 that a new plan should consider:

| Risk | Related |
| --- | --- |
| A merge prompt writes or replaces data unexpectedly | A3, A4, R2 |
| Services sync at sign-in before settings are checked | A11 |
| An export lacks data the interface shows | A2 |
| A missing-items search looks in one place and creates duplicates | P1 |
| An agent reports an unreadable value as zero | P2 |
| A secret is exposed to an AI tool | P7, R5 |
| Old-account data is lost when its storage plan is cancelled | A13, R6 |
| The backup is unencrypted or in one place only | R3 |
| Developer signing assets change during the move | P4, R4 |
