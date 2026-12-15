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
| Latest design revision | **rev12** |

## Latest: rev12
- [C1-ISOLATION-DESIGN.md](docs/revisions/rev12/C1-ISOLATION-DESIGN.md) · [C1-VM-READINESS-GATE.md](docs/revisions/rev12/C1-VM-READINESS-GATE.md) · [C1-SECURITY-TEST-MATRIX.md](docs/revisions/rev12/C1-SECURITY-TEST-MATRIX.md) · [C1-EVIDENCE-ARCHITECTURE.md](docs/revisions/rev12/C1-EVIDENCE-ARCHITECTURE.md) · [C1-HOST-PROTECTION-COMPARISON.md](docs/revisions/rev12/C1-HOST-PROTECTION-COMPARISON.md) · [C1-CHANGE-LOG.md](docs/revisions/rev12/C1-CHANGE-LOG.md) · [FINAL-REPORT.md](docs/revisions/rev12/FINAL-REPORT.md)
- History: rev1, rev3–rev11

## rev12 changes (WDAC alternatives, script/COM classification, Runner token lifecycle)
- **WDAC two alternatives**: A (chosen) no PowerShell/script host at all; B narrow PowerShell + separate boundary. Device-wide, Deny>Allow, no per-user WDAC rule.
- **Script/interpreter/COM classification** (§2.3.2): WDAC-image vs Constrained Language Mode vs separate boundary vs not-controlled; third-party non-enlightened hosts not "UMCI-controlled"; dynamic code LIMITATION.
- **Runner token full lifecycle** (§2.4 L1–L9): LogonUser(BATCH)→DuplicateTokenEx→CreateRestrictedToken→CreateProcessAsUser; restart DPAPI re-derivation; expiry; fail-closed; no interactive; SeBatchLogonRight granted. **CreateProcessAsUser is the only selected method** (no CreateProcessWithToken).
- T4R synced; T4 classified; gate L1/F5; test-to-gate mapping corrected.

## Public-content rule
Only technical documentation. Host paths sanitized to `%USERPROFILE%`.
Reference: AION-STAGE1C-C1-EXEC-001 · R6. Design-only.
