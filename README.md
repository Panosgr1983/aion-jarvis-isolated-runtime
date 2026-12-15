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
| Latest design revision | **rev14** |

## Latest: rev14
- [C1-ISOLATION-DESIGN.md](docs/revisions/rev14/C1-ISOLATION-DESIGN.md) · [C1-VM-READINESS-GATE.md](docs/revisions/rev14/C1-VM-READINESS-GATE.md) · [C1-SECURITY-TEST-MATRIX.md](docs/revisions/rev14/C1-SECURITY-TEST-MATRIX.md) · [C1-EVIDENCE-ARCHITECTURE.md](docs/revisions/rev14/C1-EVIDENCE-ARCHITECTURE.md) · [C1-HOST-PROTECTION-COMPARISON.md](docs/revisions/rev14/C1-HOST-PROTECTION-COMPARISON.md) · [C1-CHANGE-LOG.md](docs/revisions/rev14/C1-CHANGE-LOG.md) · [FINAL-REPORT.md](docs/revisions/rev14/FINAL-REPORT.md)
- History: rev1, rev3–rev13

## rev14 changes (final targeted design correction)
- **T4 split per mechanism**: T4A WDAC/UMCI exe · T4B PS/script hosts · T4C BAT/CMD · T4D COM · T4E WMI · T4F Task Scheduler · T4G third-party interpreters · **T4H dynamic/reflective = LIMITATION (never PASS)**.
- **T20 key-location separated**: CP signing private key = guest/CP-protected · CP public fingerprint = pinned host-side at provisioning · vault recovery key = host-only.
- **OS dependency inventory categories** expanded (§2.3.3), still tested by T4I.
- Consistency audit across all docs.

## Public-content rule
Only technical documentation. Host paths sanitized to `%USERPROFILE%`.
Reference: AION-STAGE1C-C1-EXEC-001 · R6. Design-only.
