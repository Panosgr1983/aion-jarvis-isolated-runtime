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
| Latest design revision | **rev9** |

## What this is

Design-only, read-only package defining how the AION Engineering Control Plane will be proven inside an isolated Windows 11 Pro VM before any C1 execution:

- VM isolation architecture and host isolation controls
- VM Readiness Gate (all rows PASS with evidence; UNKNOWN = NOT PASS)
- Adversarial security test matrix (T1A, T1B, T2–T20, T4U, T4W, T4R, T5H, T21–T24)
- Evidence architecture (two-layer staging vs vault; integrity/authenticity/validity; CP-in-guest observer+signer, host public-fingerprint + re-execution)
- Execution enforcement (WDAC + **UMCI Rule Option 0**; device-wide; direct-launch denial via ACL+privileges+SCM-DACL; runner created by CP via CreateProcessAsUser)
- Audit trust anchor and independent reviewer model

## Public-content rule

Only **technical documentation**. No host-specific sensitive info, no credentials, no internal operational paths, no production data. Host paths sanitized to `%USERPROFILE%`.

## Documentation index

- [docs/INDEX.md](docs/INDEX.md)
- **rev9 (latest):** [docs/revisions/rev9/](docs/revisions/rev9/)
  - [C1-ISOLATION-DESIGN.md](docs/revisions/rev9/C1-ISOLATION-DESIGN.md)
  - [C1-VM-READINESS-GATE.md](docs/revisions/rev9/C1-VM-READINESS-GATE.md)
  - [C1-SECURITY-TEST-MATRIX.md](docs/revisions/rev9/C1-SECURITY-TEST-MATRIX.md)
  - [C1-EVIDENCE-ARCHITECTURE.md](docs/revisions/rev9/C1-EVIDENCE-ARCHITECTURE.md)
  - [C1-HOST-PROTECTION-COMPARISON.md](docs/revisions/rev9/C1-HOST-PROTECTION-COMPARISON.md)
  - [C1-CHANGE-LOG.md](docs/revisions/rev9/C1-CHANGE-LOG.md)
  - [FINAL-REPORT.md](docs/revisions/rev9/FINAL-REPORT.md)
- **History:** `rev1`, `rev3`, `rev4`, `rev5`, `rev6`, `rev7`, `rev8`

## rev9 changes (summary)

- **UMCI (Rule Option 0)** constrains user-mode (PowerShell/CMD/script/COM/WMI); Windows 11 Pro supports App Control for Business. **T4U** new.
- **Authenticity contradiction resolved**: CP in guest observes the real token and signs with an in-guest CP-protected key; **no private key on host**; host verifies the public fingerprint + re-executes. No host token capture after detach.
- **Runner permissions contradiction resolved**: WDAC is device-wide (no per-user allow); direct-launch denial = ACL + privileges + SCM DACL; CP has execute, `CreateProcessAsUser` access-checks against CP's token.
- Doc consistency cleaned (§6 label, T4 wording, audit 29 tests).

## Honest limitations

Host admin = root of trust; VBS causal link INFERRED; SMT cause UNKNOWN; evidence at rest FAIL until encrypted+ACL'd; clock host-trusted; remote vTPM attestation out of scope; live OpenClaw/Jarvis runtime enforcement not proven by C1; SHA-256 = copy integrity only; WDAC without UMCI does not constrain user-mode; guest full compromise + CP key theft detection = fingerprint+re-execution (may miss perfect mimic).

Reference: AION-STAGE1C-C1-EXEC-001 · Execution plan R6. Design-only; no host changes approved.
