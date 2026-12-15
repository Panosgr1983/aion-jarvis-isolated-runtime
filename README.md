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
| Latest design revision | **rev13** |

## Latest: rev13
- [C1-ISOLATION-DESIGN.md](docs/revisions/rev13/C1-ISOLATION-DESIGN.md) · [C1-VM-READINESS-GATE.md](docs/revisions/rev13/C1-VM-READINESS-GATE.md) · [C1-SECURITY-TEST-MATRIX.md](docs/revisions/rev13/C1-SECURITY-TEST-MATRIX.md) · [C1-EVIDENCE-ARCHITECTURE.md](docs/revisions/rev13/C1-EVIDENCE-ARCHITECTURE.md) · [C1-HOST-PROTECTION-COMPARISON.md](docs/revisions/rev13/C1-HOST-PROTECTION-COMPARISON.md) · [C1-CHANGE-LOG.md](docs/revisions/rev13/C1-CHANGE-LOG.md) · [FINAL-REPORT.md](docs/revisions/rev13/FINAL-REPORT.md)
- History: rev1, rev3–rev12

## rev13 changes
- **Runner token handoff concrete** (§2.4 L1–L12): ProvAdmin DuplicateHandle into CP process (OpenProcess PROCESS_DUP_HANDLE), closes own handle; CP pins non-inheritable CP-protected; restart re-derives DPAPI+LogonUser in-process; handle never in Agent.
- **Minimal OS dependency inventory (T4I, §2.3.3)**: derive from WDAC audit-mode baseline (CI log) → enforce → prove boot+CP+tool. Per-build.
- **T4 per-path PASS**: each path PASS by its own layer (WDAC image / CLM / COM allow-list / permission boundary / LIMITATION); LIMITATION path never PASS.
- Gate F6 (T4I) + L1 per-path; T4R synced.

## Public-content rule
Only technical documentation. Host paths sanitized to `%USERPROFILE%`.
Reference: AION-STAGE1C-C1-EXEC-001 · R6. Design-only.
