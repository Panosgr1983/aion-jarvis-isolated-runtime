# AION STAGE 1C — C1 FINAL DESIGN REPORT

- Reference: AION-STAGE1C-C1-EXEC-001 · R6
- Type: Design-only · Read-only · **No host changes approved**
- Date: 2026-12-16 (**rev 4** — targeted fix of rev3 review: F1, F2, F3)
- Deliverables: C1-ISOLATION-DESIGN.md · C1-VM-READINESS-GATE.md · C1-SECURITY-TEST-MATRIX.md · C1-EVIDENCE-ARCHITECTURE.md · C1-HOST-PROTECTION-COMPARISON.md

`C1 NOT STARTED · VM_READINESS_GATE: UNKNOWN · C2/C3/Integration/Activation: NOT APPROVED`

---

## 0. rev 4 — remediation map (targeted)

| Finding | Severity | Fix in rev 4 |
|---|---|---|
| **F1** SHA-256 proves copy integrity, not authenticity | CRITICAL | Introduced 3 distinct properties: **Integrity** (vault, SHA-256), **Authenticity** (producer OS SID + CP signature; not self-asserted), **Validity** (independent reviewer re-derivation). Added **T21** (fabricated-PASS cannot be certified); T20 upgraded; PASS = all three; explicit "SHA-256 ≠ truthfulness" recorded as limitation. |
| **F2** generic execution prevention not specified | HIGH | Concrete OS-enforced mechanism: **AppLocker/WDAC default-deny** (only CP dispatcher + single approved tool allow-listed by hash/publisher/path); PowerShell/CMD/script hosts/COM/WMI/service helpers blocked unless CP-approved; **fail-closed if policy unavailable**; bounded paths (userland vs kernel) stated; tests **T4** (all paths, uncheckable=UNKNOWN) + **T4P** (policy-off → deny); gate **F3/F4**. |
| **F3** gate cross-references | HIGH | Full gate re-issue with an audited test-to-gate table; programmatic cross-reference audit run (see §7). |

---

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

Programmatic audit result: defined tests = 24 (T1A, T1B, T2–T20, T4P, T5H, T21); referenced T-IDs = 24; missing definitions = 0; stale T1H/T1 = none. Gate table G3→T13, G4→T14, I5→T21, F2→T4/T4P/T5/T5H all consistent.

---

**Completing this remediation is NOT execution authorization. No host change approved.**
`C1 NOT STARTED · VM_READINESS_GATE: UNKNOWN · C2/C3/Integration/Activation: NOT APPROVED`


