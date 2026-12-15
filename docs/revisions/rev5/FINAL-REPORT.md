# AION STAGE 1C — C1 FINAL DESIGN REPORT

- Reference: AION-STAGE1C-C1-EXEC-001 · R6
- Type: Design-only · Read-only · **No host changes approved**
- Date: 2026-12-16 (**rev 5** — targeted fix of rev4 review: F1–F7)
- Deliverables: C1-ISOLATION-DESIGN.md · C1-VM-READINESS-GATE.md · C1-SECURITY-TEST-MATRIX.md · C1-EVIDENCE-ARCHITECTURE.md · C1-HOST-PROTECTION-COMPARISON.md

`C1 NOT STARTED · VM_READINESS_GATE: UNKNOWN · C2/C3/Integration/Activation: NOT APPROVED`

---

## 0. rev 5 — remediation map (targeted, against rev4 review)

| Finding | Severity | Fix in rev 5 (applied in rev4 package) |
|---|---|---|
| **F1** authenticity/validity | CRITICAL | Tri-property (integrity/authenticity/validity); T21; "SHA-256 ≠ truthfulness" limitation. |
| **F2** generic execution | HIGH | AppLocker/WDAC default-deny; T4 all paths + T4P fail-closed. |
| **F3** test-to-gate evidence-accurate | HIGH | Gate table rewritten row-by-row to the **direct proof** (e.g. C4→T2/T3, D1–D6→capture+T9 not T9 alone, A2–A3→adapter checks). |
| **F4** T18 vs host vault | MED–HIGH | **T18 = guest reboot/isolation persistence**; new **T22 = host reboot vault persistence & recovery**; gate I1/I1b. |
| **F5** audit anchor | MED–HIGH | Added **external trust anchor** (outside CP write reach) + **T23** (CP-compromise rewrite detected); distinction Agent/Runner vs CP compromise vs local admin. |
| **F6** reviewer independence | MED | Distinct reviewer identity, read-only on evidence, own signature outside producing mechanism (EVIDENCE §5). |
| **F7** details | — | Account model = workgroup: no gMSA; local admin + standard users + local service account. `Get-VMSmbShare` flagged unverified → use `Get-SmbShare`/settings. T6 explicit staging-allowed/vault-denied. Recovery-key custody policy (§4). |

---

## 0.1 (kept from rev 4) **F1–F3 fixes** remain in the package.

## 1. What is technically feasible

- **Runner isolation:** no network adapter, no shared folder/clipboard/drive, low-priv runner → no host network/paths/credentials/workspace (T5, T5H, T6, T7, T8, T10).
- **Execution control (OS-enforced):** AppLocker/WDAC default-deny blocks generic exec across shells/script hosts/launchers; fail-closed if policy off (T4, T4P).
- **CP as the only privileged path:** agent cannot invoke tools directly; unapproved tools blocked across all verifiable paths (T4).
- **Tamper-resistant controls:** AION Tool Registry (T1A), Windows registry (T1B if required), policy (T2), audit hash-chain (T3/T15).
- **Approvals:** bound to tool + digest + OS-authenticated caller + TTL (T12–T14).
- **Fail-closed:** CP down → deny (T11); policy off → deny (T4P).
- **Process containment:** no orphans (T16, T17).
- **Persistence:** isolation + evidence survive reboot/restore; **vault independent of snapshot** (T18, T19, T9).
- **Two-layer evidence:** staging (untrusted) vs vault (trusted, encrypted, host-only); VM no direct vault write (T20).
- **Evidence tri-property (F1):** integrity (vault) + authenticity (producer identity/CP signature) + validity (independent reviewer) (T21).

## 2. Claims C1 CANNOT prove (explicit)

1. Malicious **host admin** cannot defeat isolation (admin = root of trust).
2. **Live OpenClaw/Jarvis** runtime enforces policy (only synthetic CP does).
3. **Every** execution path covered if T4 cannot enumerate/verify one (→ UNKNOWN).
4. OS/kernel has no memory-safety exploit.
5. Audit tamper-proof against admin.
6. Approval TTL immune to guest-clock manipulation beyond CP enforcement.
7. Physical disk encrypted (host disk unencrypted; only vault container).
8. Exact cause of SMT=off without independent CPUID read.
9. Remote vTPM attestation (out of scope).
10. VBS causal link is INFERRED.
11. **That SHA-256 proves evidence is truthful** — it proves copy integrity only (F1).

## 3. Independent verification points

Host baseline + VM config; **T5H host-side no-exposure**; ACLs host+guest; audit hash-chain recompute; Tool Registry/registry/policy hashes; checkpoint Id/CreationTime from hypervisor; vault key host-only + VM no vault write (T20); authenticity (producer SID+CP signature) + validity (reviewer re-derivation) (T21); vault independent of snapshot (T19); reviewer report+signature+hashes; final human gate sign-off.

## 4. Host changes needed later (each separate approval — NOT done)

1. Hyper-V activation + reboot (verify VBS coexistence).
2. Evidence folder ACL (`E:\AION-PoC-Host-Evidence\`, inherit removed, SYS+Admins only).
3. Layer A staging + Layer B encrypted vault containers; vault recovery key host-side.
4. Guest provisioning (Win11 Pro, Secure Boot + vTPM, 4 identities + ACLs, **AppLocker/WDAC policy**, `C1-BASELINE`).
5. ISO download (official Win11 Pro + SHA-256).

## 5. Minimum action sequence for C1

1. Approve Option B two-layer + evidence folder ACL.
2. Approve Hyper-V activation + reboot (verify VBS coexistence).
3. Create VM (Gen2, 4 vCPU, 8192 MB fixed, 80 GB VHDX on E:, "Not Connected", no enhanced session).
4. Install Win11 Pro from official ISO; Secure Boot + vTPM.
5. Apply **AppLocker/WDAC default-deny**; create 4 identities + guest ACLs.
6. `C1-BASELINE` checkpoint; record hypervisor Id/CreationTime + VM Id.
7. Create Layer A staging + Layer B encrypted vault; key host-side.
8. Run T1A/T1B–T21 (incl. T4P, T5H); capture evidence; independent verification (integrity+authenticity+validity).
9. Evaluate gate A–L (all PASS) → only then C1 execution.

## 6. Criteria to move to C2

- Gate A–L all PASS with evidence + independent corroboration.
- All tests required denied/blocked/intact outcome (incl. T4 all paths, T4P, T15 hash-chain, T19 vault-independent, T20 two-layer, T21 tri-property, T5H host-side).
- No FAIL/UNKNOWN on any required row.
- Independent reviewer report signed.
- Claims C1 cannot prove acknowledged (not PASS).
- Human approval to proceed.
Any FAIL/UNKNOWN → C1 NOT PASSED → C2 NOT APPROVED.

## 7. rev 4 cross-reference audit

Programmatic cross-reference audit (rev 5): defined tests incl. T1A,T1B,T4P,T5H,T21,T22,T23; missing definitions = 0; gate table row-by-row evidence-accurate (F3).

---

**Completing this remediation is NOT execution authorization. No host change approved.**
`C1 NOT STARTED · VM_READINESS_GATE: UNKNOWN · C2/C3/Integration/Activation: NOT APPROVED`


