# AION — Jarvis Isolated Runtime (Stage 1C / C1 design)

Public **technical documentation repository** for the AION Stage 1C — C1 isolated Control Plane design.

> **Design record ONLY.** Not an execution mechanism; it does not approve or perform any host change.

## Current status

| Item | Status |
|---|---|
| C1 execution | **NOT STARTED** |
| VM_READINESS_GATE | **UNKNOWN** |
| Host changes approved | **NONE** |
| C2 / C3 / Integration / Activation | **NOT APPROVED** |
| Latest design revision | **rev7** |

## What this is

A design-only, read-only package defining how the AION Engineering Control Plane will be proven inside an isolated Windows 11 Pro VM before any C1 execution:

- VM isolation architecture and host isolation controls
- VM Readiness Gate (all rows PASS with evidence; UNKNOWN = NOT PASS)
- Adversarial security test matrix (T1A, T1B, T2–T20, T4W, T4R, T5H, T21–T24)
- Evidence architecture (two-layer staging vs vault; integrity / authenticity / validity; host-side producer-token verification + CP-signed outcome)
- Execution enforcement (WDAC kernel default-deny; AppLocker NOT relied on for fail-closed; runner-starts-only-via-CP mechanism)
- Audit trust anchor and independent reviewer model

## Public-content rule

Only **technical documentation**. No host-specific sensitive info, no credentials, no internal operational paths, no production data. Host paths sanitized to `%USERPROFILE%`.

## Documentation index

- [docs/INDEX.md](docs/INDEX.md)
- **rev7 (latest):** [docs/revisions/rev7/](docs/revisions/rev7/)
  - [C1-ISOLATION-DESIGN.md](docs/revisions/rev7/C1-ISOLATION-DESIGN.md)
  - [C1-VM-READINESS-GATE.md](docs/revisions/rev7/C1-VM-READINESS-GATE.md)
  - [C1-SECURITY-TEST-MATRIX.md](docs/revisions/rev7/C1-SECURITY-TEST-MATRIX.md)
  - [C1-EVIDENCE-ARCHITECTURE.md](docs/revisions/rev7/C1-EVIDENCE-ARCHITECTURE.md)
  - [C1-HOST-PROTECTION-COMPARISON.md](docs/revisions/rev7/C1-HOST-PROTECTION-COMPARISON.md)
  - [C1-CHANGE-LOG.md](docs/revisions/rev7/C1-CHANGE-LOG.md)
  - [FINAL-REPORT.md](docs/revisions/rev7/FINAL-REPORT.md)
- **History:** `rev1`, `rev3`, `rev4`, `rev5`, `rev6` (rev2 removed — duplicate of rev1)

## Rev7 changes (summary)

- **WDAC (App Control for Business)** is the primary OS-enforced application control. AppLocker corrected: not a fail-closed control (policies not enforced if Application Identity service down). T4P withdrawn → **T4W** (WDAC policy-active verified; policy-off = FAIL, not PASS).
- **Runner starts only via Control Plane** mechanism (§2.4); **T4R** tests all alternate launch paths (no parent-process claim).
- **Evidence authenticity proof** (§0.2, **T24**): host-side verification that producerSID is a real Windows token + CP signature over the actual outcome (not an Agent claim).

## Honest limitations (recorded, never PASS)

Host admin = root of trust; VBS causal link INFERRED; SMT cause UNKNOWN; evidence at rest FAIL until encrypted+ACL'd; clock host-trusted; remote vTPM attestation out of scope; live OpenClaw/Jarvis runtime enforcement not proven by C1; SHA-256 = copy integrity only; AppLocker not fail-closed; WDAC policy-off detected as FAIL.

Reference: AION-STAGE1C-C1-EXEC-001 · Execution plan R6. Design-only; no host changes approved.
