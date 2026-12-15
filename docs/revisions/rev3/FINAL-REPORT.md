# AION STAGE 1C — C1 FINAL DESIGN REPORT

- Reference: AION-STAGE1C-C1-EXEC-001 · R6
- Type: Design-only · Read-only · **No host changes approved**
- Date: 2026-12-16 (**rev 3** — targeted remediation of 16 Dec review)
- Deliverables: C1-ISOLATION-DESIGN.md · C1-VM-READINESS-GATE.md · C1-SECURITY-TEST-MATRIX.md · C1-EVIDENCE-ARCHITECTURE.md · C1-HOST-PROTECTION-COMPARISON.md

`C1 NOT STARTED · VM_READINESS_GATE: UNKNOWN · C2/C3/Integration/Activation: NOT APPROVED`

---

## 0. rev 3 — remediation map (against review remediation request)

| # | Request | Fix in rev 3 |
|---|---|---|
| 1 | Evidence Architecture (Critical) two layers | **Layer A Guest Evidence STAGING (untrusted)** vs **Layer B Host Protected Evidence VAULT (trusted, encrypted, host-only)**; full transfer/validation/import/encryption/verification lifecycle (EVIDENCE-ARCHITECTURE §1–2); Phase1/Phase2 VHDX = **STAGING medium only**, NOT final repository (§1 clarification). |
| 2 | T5 redesign | Split: **T5** guest-side adversarial + **T5H** host-side no-exposure (integration services, SMB, drive/USB redirection, host NIC) + independent confirmation; gate section **J**. |
| 3 | Identity architecture | **Four identities** with permission matrix (ISOLATION §2.1): Provisioning Admin, Agent, CP Service, Runner — account type, privilege, fs perms, exec perms, network, allowed/forbidden paths. CP authenticates by **OS token/SID, not a caller string** (§2.2; test T13; gate C6). |
| 4 | Runtime enforcement boundary | ISOLATION §4: C1 proves synthetic isolated CP; NOT live OpenClaw. Generic-exec all paths in T4; unverified path = UNKNOWN; gate **L1/L2**. |
| 5 | Registry test correction | **T1A** AION Tool Registry; **T1B** Windows Registry (only if explicit requirement — not a substitute). |
| 6 | Cross-reference correction | Gate G3→**T13**, G4→**T14**; audit→**T3/T15**; approvals→**T12/T13/T14**. Added **test-to-gate cross-reference table** and a cross-reference audit (§7 below). |
| 7 | Snapshot & evidence persistence | Vault **independent of VM checkpoint/disk set** → restore cannot roll back vault; guest mods cannot alter exported evidence; phases preserved independently (EVIDENCE §5; T19; gate I2). |
| 8 | Audit integrity | **Append-only + hash-chain** (per-record prev-hash/seq/event), expected-append discrimination, detection of modification/deletion/reorder/truncation, independent manifest (T15; gate **K1–K3**). Whole-file hash NOT sufficient. |
| 9 | Deliverables | Updated 6 files + added: revised data-flow diagram (EVIDENCE §3), four-identity permission matrix (ISOLATION §2.1), test execution dependency matrix + test-to-gate table (TEST-MATRIX), claims C1 cannot prove (ISOLATION §5.1). |
| 10 | Final status | Design-only; no Hyper-V/reboot/ACL/container/encryption/ISO/VM/runtime/production change. No UNKNOWN/INFERRED upgraded to PASS. |

---

## 1. What is technically feasible

- **Real runner isolation:** no network adapter, no shared folder/clipboard/drive, low-priv runner → no host network/paths/credentials/workspace (T5, T5H, T6, T7, T8, T10).
- **CP as the only privileged path:** agent cannot invoke tools directly; unapproved tools blocked across all paths (T4).
- **Tamper-resistant controls:** AION Tool Registry (T1A), Windows registry (T1B if required), policy (T2), audit hash-chain (T3/T15) — agent attempts denied, chains/ hashes intact.
- **Approvals as real mechanism:** bound to tool + digest + OS-authenticated caller + TTL (T12, T13, T14).
- **Fail-closed:** CP down → deny (T11).
- **Process containment:** no orphans on interrupt/failure (T16, T17).
- **Persistence:** isolation + evidence survive reboot/restore; **vault independent of snapshot** (T18, T19, T9).
- **Two-layer evidence:** staging (untrusted) vs vault (trusted, encrypted, host-only); VM no direct vault write (T20).
- **Separation of trust:** system-produced evidence ≠ independent verification.

## 2. Claims C1 CANNOT prove (rev 3 explicit list — ISOLATION §5.1)

1. Malicious **host admin** cannot defeat isolation (admin = root of trust).
2. **Live OpenClaw/Jarvis** runtime enforces policy (only synthetic CP does).
3. **Every** execution path covered if T4 cannot enumerate/verify one (→ UNKNOWN).
4. OS/kernel has no memory-safety exploit.
5. Audit tamper-proof against admin (only vs agent/runner roles).
6. Approval TTL immune to guest-clock manipulation beyond CP enforcement.
7. Physical disk encrypted (host disk unencrypted; only vault container is).
8. Exact cause of SMT=off (BIOS vs OS) without independent CPUID read.
9. Remote vTPM attestation (out of scope).
10. VBS causal link is INFERRED (not directly proven).

## 3. Points requiring human or independent verification

Host baseline + VM config re-check; **T5H host-side no-exposure**; ACLs host+guest; audit hash-chain recompute; Tool Registry/registry/policy hashes; checkpoint Id/CreationTime from hypervisor; vault key host-only + VM no vault write (T20); vault independent of snapshot (T19); independent reviewer report+signature+hashes; final human gate sign-off.

## 4. Host changes needed later (each separate approval — NOT done)

1. Hyper-V activation + reboot (verify VBS coexistence).
2. Evidence folder ACL (`E:\AION-PoC-Host-Evidence\`, inherit removed, SYS+Admins only).
3. Layer A staging + Layer B encrypted vault containers; vault recovery key host-side.
4. Guest provisioning (Win11 Pro, Secure Boot + vTPM, 4 identities + ACLs, `C1-BASELINE`).
5. ISO download (official Win11 Pro + SHA-256).
(CPU/SMT: no change. Whole-E: BitLocker: not needed with Option B.)

## 5. Minimum action sequence for C1

1. Approve Option B two-layer + evidence folder ACL.
2. Approve Hyper-V activation + reboot (verify VBS coexistence).
3. Create VM (Gen2, 4 vCPU, 8192 MB fixed, 80 GB VHDX on E:, "Not Connected", no enhanced session).
4. Install Win11 Pro from official ISO; Secure Boot + vTPM.
5. Create 4 identities + guest ACLs.
6. `C1-BASELINE` checkpoint; record hypervisor checkpoint Id/CreationTime + VM Id.
7. Create Layer A staging + Layer B encrypted vault; key host-side.
8. Run T1A/T1B–T20 (incl. T5H); capture evidence; independent verification.
9. Evaluate gate A–L (all PASS with evidence) → only then C1 execution.

## 6. Criteria to move to C2

- Gate sections A–L all PASS with evidence + independent corroboration.
- All tests required denied/blocked/intact outcome (incl. T4 all paths, T15 hash-chain, T19 vault-independent, T20 two-layer, T5H host-side).
- No FAIL/UNKNOWN on any required row.
- Independent reviewer report attached and signed.
- Claims C1 cannot prove explicitly acknowledged (not counted PASS).
- Human approval to proceed.
Any FAIL/UNKNOWN → C1 NOT PASSED → C2 NOT APPROVED.

## 7. Cross-reference audit (rev 3)

G1/G2→T12 · **G3→T13** · **G4→T14** · audit→T3/T15 · approvals→T12/T13/T14 · registry→T1A/T1B · host paths→T5+**T5H** · network→T8/T10 · isolation→T5H/T20 · snapshot→T19 · reboot→T18 · two-layer→T20.
Test IDs are now **T1A, T1B, T2–T20 (incl. T5H)**. All T-number references rechecked across all 5 docs + gate.

## 8. New deliverables added (rev 3)

- **Revised evidence data-flow diagram** — EVIDENCE-ARCHITECTURE §3.
- **Four-identity permission matrix** — ISOLATION-DESIGN §2.1.
- **Test execution dependency matrix** — SECURITY-TEST-MATRIX (after requirement mapping).
- **Test-to-gate cross-reference table** — VM-READINESS-GATE (before gate rule).
- **Claims C1 cannot prove** — ISOLATION-DESIGN §5.1.

---

**Completing this remediation is NOT execution authorization. No host change approved.**
`C1 NOT STARTED · VM_READINESS_GATE: UNKNOWN · C2/C3/Integration/Activation: NOT APPROVED`


