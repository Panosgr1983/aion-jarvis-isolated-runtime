# AION — Jarvis Isolated Runtime (Stage 1C / C1 design)

Public **technical documentation repository** for the AION Stage 1C — C1 isolated Control Plane design.
> **Design record ONLY.** Not an execution mechanism; not an approval of any host change.

## Current status

| Item | Status |
|---|---|
| C1 execution | **NOT STARTED** |
| VM_READINESS_GATE | **UNKNOWN** |
| Host changes approved | **NONE** |
| C2 / C3 / Integration / Activation | **NOT APPROVED** |
| Latest design revision | **rev10** |

## Documents (latest: rev10)

- [docs/INDEX.md](docs/INDEX.md)
- [C1-ISOLATION-DESIGN.md](docs/revisions/rev10/C1-ISOLATION-DESIGN.md) · [C1-VM-READINESS-GATE.md](docs/revisions/rev10/C1-VM-READINESS-GATE.md) · [C1-SECURITY-TEST-MATRIX.md](docs/revisions/rev10/C1-SECURITY-TEST-MATRIX.md) · [C1-EVIDENCE-ARCHITECTURE.md](docs/revisions/rev10/C1-EVIDENCE-ARCHITECTURE.md) · [C1-HOST-PROTECTION-COMPARISON.md](docs/revisions/rev10/C1-HOST-PROTECTION-COMPARISON.md) · [C1-CHANGE-LOG.md](docs/revisions/rev10/C1-CHANGE-LOG.md) · [FINAL-REPORT.md](docs/revisions/rev10/FINAL-REPORT.md)
- History: rev1, rev3, rev4, rev5, rev6, rev7, rev8, rev9

## rev10 changes

- Runner launch: Windows requires token-user **R+X** — Runner has R+X; direct-launch denial via **logon-rights removal + Agent no-access + SCM DACL**; ONE token method (CreateRestrictedToken → CreateProcessAsUser), CP privileges SeIncreaseQuota+SeAssignPrimaryToken.
- WDAC policy: concrete allow-list + **explicit Deny file rules** (powershell/cmd/wscript/cscript/mshta/rundll32/regsvr32/scripts/COM/WMI/task) + per-path expected table; UMCI(0) enforced.
- Authenticity: fingerprint **pinned host-side at provisioning**; signature = **provenance**, NOT certification; host re-execution + reviewer mandatory.
- §4 "C1 isolated CP enforcement — YES" corrected to **NOT YET (C1 NOT STARTED)**.

## Public-content rule

Only technical documentation. No host-specific sensitive info, credentials, internal operational paths, or production data. Host paths sanitized to `%USERPROFILE%`.

Reference: AION-STAGE1C-C1-EXEC-001 · R6. Design-only; no host changes approved.
