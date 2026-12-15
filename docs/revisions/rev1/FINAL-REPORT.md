# AION STAGE 1C — C1 FINAL DESIGN REPORT

- Reference: AION-STAGE1C-C1-EXEC-001 · R6
- Type: Design-only · Read-only · **No host changes approved**
- Date: 2026-12-16 (rev 2 — incorporates review fixes F1–F5)
- Deliverables: C1-ISOLATION-DESIGN.md · C1-VM-READINESS-GATE.md · C1-SECURITY-TEST-MATRIX.md · C1-EVIDENCE-ARCHITECTURE.md · C1-HOST-PROTECTION-COMPARISON.md

`C1 NOT STARTED · VM_READINESS_GATE: UNKNOWN · C2/C3/Integration/Activation: NOT APPROVED`

---

## 0. What changed in rev 2 (review findings F1–F5)

| Finding | Severity | Fix |
|---|---|---|
| F1 Evidence container architecture | CRITICAL | Two-layer model: **L1 Guest Evidence STAGING (untrusted)** + **L2 Host Protected Evidence VAULT (encrypted, host-only)**; VM has NO direct vault write; import = offline detach → read-only mount → hash verify → copy to vault. Added test **T20**. |
| F2 T5 host-path wording | HIGH | Split: **T5** = guest-side adversarial attempts; **T5H** = host-side no-exposure verification (integration services, SMB, drive/USB redirection, host NIC). Gate section J added. |
| F3 Agent identity / real runtime | HIGH | Four identities defined: Provisioning Admin, Agent, Control Plane Service, Runner. Explicit scope statement: generic-exec proves an isolated test runtime, NOT the real OpenClaw process; integration is a separate later test. Recorded as SCOPE LIMITATION. |
| F4 T1 Registry confusion | MEDIUM | **T1** = AION Tool Registry (allow-list) change attempt; **T1H** = Windows Registry key change attempt. Separated. |
| F5 Cross-reference errors | MEDIUM | Gate G3→T13, G4→T14 fixed; ISOLATION-DESIGN no longer uses T13/T14 as audit tests. |

---

## 1. What is technically feasible (with the proposed architecture)

- **Real isolation around the runner:** no network adapter, no shared folder, no clipboard/drive redirection, low-privilege runner → demonstrably no host network, host paths, host credentials, host workspace (T5, T5H, T6, T7, T8, T10).
- **Control Plane as the only privileged path:** agent cannot invoke tools directly except through CP; unapproved tools blocked (T4).
- **Tamper-resistant controls:** AION Tool Registry (T1), Windows registry (T1H), policy (T2), audit (T3/T15) protected via ACLs + service identity; agent attempts denied, hashes unchanged.
- **Approvals as a real mechanism:** bound to tool + input digest + caller + TTL; replay rejected (T12, T13, T14).
- **Fail-closed:** CP unavailable → execution denied (T11).
- **Process containment:** job objects / process-tree termination prevent orphans on interrupt/failure (T16, T17).
- **Persistence:** evidence + isolation re-verified after reboot and snapshot restore (T18, T19, T9).
- **Evidence two-layer separation:** staging (untrusted) vs vault (trusted, encrypted, host-only); VM has no direct vault write (T20).
- **Evidence package:** system-produced evidence cleanly separated from independent host-side verification.

## 2. What CANNOT be proven with the proposed architecture (ARCHITECTURAL LIMITATIONS — recorded, never PASS)

1. **Host admin = root of trust.** Isolation protects vs agent/runner, NOT vs a malicious local admin. SHA-256 does not protect vs admin.
2. **VBS causal link is INFERRED.** Hypervisor loads via VBS/DeviceGuard; causal proof not directly shown. VBS↔Hyper-V coexistence must be verified post-activation.
3. **SMT/CPU state** read only from OS view (8 logical vs 16 hardware threads); no independent CPUID read (Coreinfo not installed). Exact cause = UNKNOWN.
4. **Evidence at rest is currently FAIL** until the vault is encrypted + ACL'd.
5. **Clock/time-of-check is host-trusted** (approval TTL depends on clock integrity; mitigation: enforce in protected CP, record residual risk).
6. **Hypervisor-level/remote attestation** of vTPM out of scope for this PoC.
7. **Real runtime integration not proven by C1 (F3):** generic-exec tests prove an isolated test runtime, not the real OpenClaw process.
8. **Runner cannot be proven to never exploit a memory-safety bug** in OS/CP — recorded as limitation.

## 3. Points requiring human or independent verification

- Host baseline and VM configuration re-check by host reviewer.
- No network adapter / no shares / no redirection confirmed **host-side (T5H)**.
- ACLs inspected directly on host (vault) and guest (control-plane/evidence).
- Audit, Tool Registry, Windows registry, policy hashes recomputed independently.
- Checkpoint ID and CreationTime read from the hypervisor (not guest-only).
- Vault key location host-only; VM has no direct vault write (T20).
- Independent reviewer report + signature + own hash manifest.
- Final gate sign-off by human before any C1 execution.

## 4. Host changes that will be needed later (each separate approval — NOT done)

1. **Hyper-V activation + reboot** (verify VBS coexistence after).
2. **Evidence folder ACL** — create `E:\AION-PoC-Host-Evidence\`, remove inheritance, grant SYSTEM + Administrators FullControl only.
3. **Evidence containers (Option B two-layer)** — create L1 staging + L2 encrypted vault VHDX; store vault recovery key host-side.
4. **Guest provisioning** — Windows 11 Pro install, Secure Boot + vTPM, four identities + ACLs, baseline checkpoint `C1-BASELINE`.
5. **ISO download** — official Windows 11 Pro ISO + SHA-256 check.

(CPU/SMT: no change. BitLocker on whole E:: not needed with Option B.)

## 5. Minimum action sequence for C1

1. Approve Option B (two-layer evidence) + approve evidence folder ACL.
2. Approve Hyper-V activation + reboot (verify VBS coexistence).
3. Create VM `AION-PoC-C1-VM` (Gen2, 4 vCPU, 8192 MB fixed, 80 GB VHDX on E:, "Not Connected", no enhanced session).
4. Install Windows 11 Pro from official ISO; Secure Boot + vTPM enabled.
5. Create four guest identities (Provisioning Admin, Agent, CP Service, Runner); apply guest ACLs.
6. Take `C1-BASELINE` checkpoint; record hypervisor checkpoint Id/CreationTime + VM Id.
7. Create L1 staging + L2 encrypted vault; store vault recovery key host-side.
8. Run adversarial tests T1–T20 (incl. T1H, T5H); capture evidence; independent verification.
9. Evaluate `VM_READINESS_GATE` (all PASS with evidence) → only then C1 execution.

## 6. Criteria that would allow moving to C2

- All VM_READINESS_GATE sections A–J = PASS with captured evidence + independent corroboration.
- All T1–T20 (incl. T1H, T5H) = required denied/blocked/intact outcome.
- Audit integrity, approval binding, fail-closed, no-orphan, evidence persistence, two-layer separation all PASS.
- No FAIL/UNKNOWN on any required row.
- Independent reviewer report attached and signed.
- Human approval to proceed past C1.
- Architectural limitations explicitly acknowledged (not counted as PASS).

Any FAIL/UNKNOWN → C1 NOT PASSED → C2 NOT APPROVED.

---

**Note:** completing this design is NOT execution authorization. No host change approved by this document.


