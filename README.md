# AION — Jarvis Isolated Runtime (Stage 1C / C1 design)

Public technical documentation for the AION Stage 1C — C1 isolated Control Plane design.
> **Design record ONLY.** Not an execution mechanism; not an approval of any host change.

## Current status
| Item | Status |
|---|---|
| C1 execution | **NOT STARTED** |
| VM_READINESS_GATE | **UNKNOWN** |
| Host changes approved | **NONE** |
| C2 / C3 / Integration / Activation | **NOT APPROVED** |
| Latest design revision | **rev11** |

## Latest: rev11
- [C1-ISOLATION-DESIGN.md](docs/revisions/rev11/C1-ISOLATION-DESIGN.md) · [C1-VM-READINESS-GATE.md](docs/revisions/rev11/C1-VM-READINESS-GATE.md) · [C1-SECURITY-TEST-MATRIX.md](docs/revisions/rev11/C1-SECURITY-TEST-MATRIX.md) · [C1-EVIDENCE-ARCHITECTURE.md](docs/revisions/rev11/C1-EVIDENCE-ARCHITECTURE.md) · [C1-HOST-PROTECTION-COMPARISON.md](docs/revisions/rev11/C1-HOST-PROTECTION-COMPARISON.md) · [C1-CHANGE-LOG.md](docs/revisions/rev11/C1-CHANGE-LOG.md) · [FINAL-REPORT.md](docs/revisions/rev11/FINAL-REPORT.md)
- History: rev1, rev3–rev10

## rev11 changes
- **WDAC strict allow-list** (removes deny/allow contradiction): explicit minimal OS file list + CP signer + approved-tool hash; dangerous hosts NOT allow-listed (blocked for all); no "PowerShell for CP"; script CLM / cmd / COM nuances corrected.
- **Runner token chain complete**: LogonUser(LOGON32_LOGON_BATCH) → DuplicateTokenEx → CP-protected handle; Runner password DPAPI under CP SID (restart re-derivation); SeBatchLogonRight kept (needed by CP) but unusable by Runner; T4R synced.
- **Minimal OS allow-list** (not "any Microsoft-signed").

## Public-content rule
Only technical documentation. Host paths sanitized to `%USERPROFILE%`.
Reference: AION-STAGE1C-C1-EXEC-001 · R6. Design-only.
