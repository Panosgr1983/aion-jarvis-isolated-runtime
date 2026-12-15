# AION — Jarvis Isolated Runtime (Stage 1C / C1 design)

Public **technical documentation repository** for the AION Stage 1C — C1 isolated Control Plane design.

> **This repository is a design record and a point of reference ONLY.**
> It is **not** an execution mechanism and it does **not** approve or perform any host change.

## Current status

| Item | Status |
|---|---|
| C1 execution | **NOT STARTED** |
| VM_READINESS_GATE | **UNKNOWN** |
| Host changes approved | **NONE** |
| C2 / C3 / Integration / Activation | **NOT APPROVED** |
| Latest design revision | **rev6** |

## What this is

A design-only, read-only package that defines how the AION Engineering Control Plane will be proven inside an isolated Windows 11 Pro VM before any execution of C1:

- VM isolation architecture and host isolation controls
- VM Readiness Gate (all rows must be PASS with evidence; UNKNOWN = NOT PASS)
- Adversarial security test matrix (T1A, T1B, T2–T20, T4P, T4R, T5H, T21, T22, T23)
- Evidence architecture (two-layer staging vs vault; integrity/authenticity/validity)
- Execution enforcement architecture (AppLocker/WDAC default-deny, fail-closed)
- Audit trust anchor and independent reviewer model

## Public-content rule

Only **technical documentation** is published here. No host-specific sensitive information, no credentials, no internal operational paths, no production data. Host paths are sanitized to `%USERPROFILE%`.

## Documentation index

- [docs/INDEX.md](docs/INDEX.md) — revision-by-revision map
- **rev6 (latest):** [docs/revisions/rev6/](docs/revisions/rev6/)
  - [C1-ISOLATION-DESIGN.md](docs/revisions/rev6/C1-ISOLATION-DESIGN.md)
  - [C1-VM-READINESS-GATE.md](docs/revisions/rev6/C1-VM-READINESS-GATE.md)
  - [C1-SECURITY-TEST-MATRIX.md](docs/revisions/rev6/C1-SECURITY-TEST-MATRIX.md)
  - [C1-EVIDENCE-ARCHITECTURE.md](docs/revisions/rev6/C1-EVIDENCE-ARCHITECTURE.md)
  - [C1-HOST-PROTECTION-COMPARISON.md](docs/revisions/rev6/C1-HOST-PROTECTION-COMPARISON.md)
  - [C1-CHANGE-LOG.md](docs/revisions/rev6/C1-CHANGE-LOG.md)
  - [FINAL-REPORT.md](docs/revisions/rev6/FINAL-REPORT.md)
- **Previous revisions:** `docs/revisions/rev1/` … `docs/revisions/rev5/`

## How revisions work

Each design revision is a full snapshot. The change log records **previous statement → corrected statement → reason → affected tests/gates**. A new revision is committed here first, then reviewed; review acceptance is separate from execution approval.

## Honest limitations (recorded, never PASS)

Host administrator = root of trust; VBS causal link is INFERRED; SMT cause UNKNOWN; evidence at rest FAIL until encrypted+ACL'd; clock host-trusted; remote vTPM attestation out of scope; live OpenClaw/Jarvis runtime enforcement not proven by C1; SHA-256 proves copy integrity only (not truthfulness).

Reference: AION-STAGE1C-C1-EXEC-001 · Execution plan R6. Design-only; no host changes approved.
