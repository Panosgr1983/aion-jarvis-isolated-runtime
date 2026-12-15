# AION STAGE 1C — C1 FINAL DESIGN REPORT

- Reference: AION-STAGE1C-C1-EXEC-001 · R6
- Type: Design-only · Read-only · **No host changes approved**
- Date: 2026-12-16 (**rev 9** - WDAC+UMCI(0) T4U; CP-in-guest T24; runner token mechanism; stale labels cleaned)
- Deliverables: C1-ISOLATION-DESIGN.md · C1-VM-READINESS-GATE.md · C1-SECURITY-TEST-MATRIX.md · C1-EVIDENCE-ARCHITECTURE.md · C1-HOST-PROTECTION-COMPARISON.md

`C1 NOT STARTED · VM_READINESS_GATE: UNKNOWN · C2/C3/Integration/Activation: NOT APPROVED`

---

## 0. rev 9 — remediation map (against review of rev8)

| Finding | Fix | Affected |
|---|---|---|
| **1 UMCI/option 0** | **UMCI (Rule Option 0, Enabled:UMCI)** constrains user-mode (PowerShell/CMD/script/COM/WMI); Windows 11 Pro supports App Control for Business (no Enterprise needed); **T4U** new; enforcement vs detection distinct. | ISOLATION §2.3; T4, T4U, T4W |
| **2 Authenticity contradiction** | Coherent model: **CP in guest** observes real token + signs with in-guest key (CP-protected); **no private key on host**; host holds **public fingerprint** + **re-executes**. No host token capture after detach (not claimed). | EVIDENCE §0.2; T24 |
| **3 Runner permissions contradiction** | **WDAC device-wide** (no per-user allow); direct-launch denial = **ACL + privileges + SCM DACL**; CP (service SID) has execute; `CreateProcessAsUser` access-checks against **CP token**; Runner account no direct execute; SCM DACL admin+SYSTEM only; T4R negative identities. | ISOLATION §2.4; T4R |
| **4 Doc consistency** | §6 rev-label fixed; T4 wording cleaned (withdrawn legacy references removed); CHANGE-LOG audit 29 tests (T4U/T4W/T4R/T24); FINAL-REPORT count fixed; all status lines agree | all |

---
## 0.0 earlier revisions (rev1-rev7) fixes already in package.

## 1. What is technically feasible

- **Runner isolation:** no network adapter, no shared folder/clipboard/drive, low-priv runner → no host network/paths/credentials/workspace (T5, T5H, T6, T7, T8, T10).
- **Execution control (OS-enforced):** **WDAC + UMCI (Rule Option 0)** kernel default-deny blocks generic user/kernel exec; policy-off detected as FAIL (T4W); runner only via CP service token (T4R). No legacy defense-in-depth tool (removed).
- **CP as the only privileged path:** agent cannot invoke tools directly; unapproved tools blocked across all verifiable paths (T4).
- **Tamper-resistant controls:** AION Tool Registry (T1A), Windows registry (T1B if required), policy (T2), audit hash-chain (T3/T15).
- **Approvals:** bound to tool + digest + OS-authenticated caller + TTL (T12–T14).
- **Fail-closed:** CP down -> deny (T11). WDAC policy-off is DETECTED as FAIL (T4W), never claimed as fail-closed PASS.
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
4. Guest provisioning (Win11 Pro, Secure Boot + vTPM, 4 identities + ACLs, **WDAC+UMCI policy**, `C1-BASELINE`).
5. ISO download (official Win11 Pro + SHA-256).

## 5. Minimum action sequence for C1

1. Approve Option B two-layer + evidence folder ACL.
2. Approve Hyper-V activation + reboot (verify VBS coexistence).
3. Create VM (Gen2, 4 vCPU, 8192 MB fixed, 80 GB VHDX on E:, "Not Connected", no enhanced session).
4. Install Win11 Pro from official ISO; Secure Boot + vTPM.
5. Apply **WDAC + UMCI default-deny**; create 4 identities + guest ACLs.
6. `C1-BASELINE` checkpoint; record hypervisor Id/CreationTime + VM Id.
7. Create Layer A staging + Layer B encrypted vault; key host-side.
8. Run T1A/T1B-T24 (incl. T4W, T4R, T5H, T21, T24); capture evidence; independent verification (integrity+authenticity+validity).
9. Evaluate gate A–L (all PASS) → only then C1 execution.

## 6. Criteria to move to C2

- Gate A–L all PASS with evidence + independent corroboration.
- All tests required denied/blocked/intact outcome (incl. T4 all paths, T4W, T4R, T24, T15 hash-chain, T19 vault-independent, T20 two-layer, T21 tri-property, T5H host-side).
- No FAIL/UNKNOWN on any required row.
- Independent reviewer report signed.
- Claims C1 cannot prove acknowledged (not PASS).
- Human approval to proceed.
Any FAIL/UNKNOWN → C1 NOT PASSED → C2 NOT APPROVED.

## 7. rev 8 cross-reference audit

Programmatic cross-reference audit (rev 9): **29 defined tests** (adds T4U, T4W, T4R, T24); missing definitions = 0; gate table row-by-row evidence-accurate.

---

**Completing this remediation is NOT execution authorization. No host change approved.**
`C1 NOT STARTED · VM_READINESS_GATE: UNKNOWN · C2/C3/Integration/Activation: NOT APPROVED`









