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
| Latest design revision | **rev8** |

## What this is

Design-only, read-only package defining how the AION Engineering Control Plane will be proven inside an isolated Windows 11 Pro VM before any C1 execution:

- VM isolation architecture and host isolation controls
- VM Readiness Gate (all rows PASS with evidence; UNKNOWN = NOT PASS)
- Adversarial security test matrix (T1A, T1B, T2–T20, T4U, T4W, T4R, T5H, T21–T24)
- Evidence architecture (two-layer staging vs vault; integrity/authenticity/validity; CP-in-guest observer+signer, host fingerprint + re-execution)
- Execution enforcement (WDAC + **UMCI Rule Option 0** kernel default-deny; policy-off detected as FAIL; runner only via CP service token)
- Audit trust anchor and independent reviewer model

## Public-content rule

Only **technical documentation**. No host-specific sensitive info, no credentials, no internal operational paths, no production data. Host paths sanitized to `%USERPROFILE%`.

## Documentation index

- [docs/INDEX.md](docs/INDEX.md)
- **rev8 (latest):** [docs/revisions/rev8/](docs/revisions/rev8/)
  - [C1-ISOLATION-DESIGN.md](docs/revisions/rev8/C1-ISOLATION-DESIGN.md)
  - [C1-VM-READINESS-GATE.md](docs/revisions/rev8/C1-VM-READINESS-GATE.md)
  - [C1-SECURITY-TEST-MATRIX.md](docs/revisions/rev8/C1-SECURITY-TEST-MATRIX.md)
  - [C1-EVIDENCE-ARCHITECTURE.md](docs/revisions/rev8/C1-EVIDENCE-ARCHITECTURE.md)
  - [C1-HOST-PROTECTION-COMPARISON.md](docs/revisions/rev8/C1-HOST-PROTECTION-COMPARISON.md)
  - [C1-CHANGE-LOG.md](docs/revisions/rev8/C1-CHANGE-LOG.md)
  - [FINAL-REPORT.md](docs/revisions/rev8/FINAL-REPORT.md)
- **History:** `rev1`, `rev3`, `rev4`, `rev5`, `rev6`, `rev7`

## rev8 changes (summary)

- **WDAC + UMCI (Rule Option 0)**: user-mode code/scripts only constrained with UMCI enabled; deployment (CiPolicies\Active), enforced mode, signing, recovery, policy-active verification; **T4U** new. Enforcement (kernel blocks) vs detection (policy removal = FAIL) distinguished.
- **Evidence authenticity contradiction resolved**: CP service *in guest* observes the real token and signs (CP key in guest, CP-protected); host verifies against expected fingerprint + re-executes; no host token capture from detached VHDX.
- **Runner launch contradiction resolved**: CP service `aion-cp` creates the Runner via CreateProcessAsUser/CreateProcessWithToken in a job object; SCM DACL + ACL + WDAC+UMCI; T4R negative tests for Agent/Runner-account/non-CP.

## Honest limitations

Host admin = root of trust; VBS causal link INFERRED; SMT cause UNKNOWN; evidence at rest FAIL until encrypted+ACL'd; clock host-trusted; remote vTPM attestation out of scope; live OpenClaw/Jarvis runtime enforcement not proven by C1; SHA-256 = copy integrity only; WDAC without UMCI does not constrain user-mode; guest full compromise + CP key theft detection is fingerprint+re-execution (may miss perfect mimic).

Reference: AION-STAGE1C-C1-EXEC-001 · Execution plan R6. Design-only; no host changes approved.
