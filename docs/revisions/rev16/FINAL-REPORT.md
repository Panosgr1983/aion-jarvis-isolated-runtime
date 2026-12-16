# AION STAGE 1C — C1 FINAL DESIGN REPORT

- Reference: AION-STAGE1C-C1-EXEC-001 · R6
- Type: Design-only · Read-only · **No host changes approved**
- Date: 2026-12-16 (**rev 16**)
- Deliverables: C1-ISOLATION-DESIGN.md · C1-VM-READINESS-GATE.md · C1-SECURITY-TEST-MATRIX.md · C1-EVIDENCE-ARCHITECTURE.md · C1-HOST-PROTECTION-COMPARISON.md

`C1 NOT STARTED · VM_READINESS_GATE: UNKNOWN · C2/C3/Integration/Activation: NOT APPROVED`

---

## 0. rev 16 — remediation map (against review of rev15)

| Finding | Fix | Affected |
|---|---|---|
| **1 Runner IPC pipe (CRITICAL)** | Pipe owned/hosted by CP service; SDDL CP full + ProvAdmin write/connect only; no other principal; one-shot; ImpersonateNamedPipeClient + real client SID check; disabled before evidence capture. | ISOLATION 2.4 L3d; T4R |
| **2 Fingerprint enrollment (HIGH)** | Challenge-response with independent ProvAnchor: host nonce → guest CP-signed {nonce,cpPublicKeyDER,...} → host verifies signature+fingerprint+nonce → ProvAnchor-signed enrollment attestation host-side. | EVIDENCE 0.2 |
| **3 Token access mask (MEDIUM)** | L6b explicit mask TOKEN_DUPLICATE\|TOKEN_QUERY\|TOKEN_ASSIGN_PRIMARY at every step; restricted handle inherits; TOKEN_ALL_ACCESS never. | ISOLATION 2.4 L3c/L5/L6b; T4R |
| **4 T20 key-location (MEDIUM)** | Matrix row: vault recovery key host-only; CP private key guest/CP-protected; CP public fingerprint host-pinned + attestation. | TEST-MATRIX matrix |


| Finding | Fix | Affected |
|---|---|---|
| **1 DuplicateHandle / token handoff (CRITICAL)** | API-correct: DuplicateHandle has no TokenType param; DuplicateTokenEx for TokenPrimary; **IPC step** (handle value over CP-SID-only authenticated pipe; caller SID check; GetTokenInformation validation); required access rights (CreateRestrictedToken TOKEN_DUPLICATE; GetTokenInformation TOKEN_QUERY; CreateProcessAsUser TOKEN_QUERY\|TOKEN_DUPLICATE\|TOKEN_ASSIGN_PRIMARY); restricted token keeps source access rights; L3/L5/L7 order unified; TOKEN_ALL_ACCESS not a default. | ISOLATION 2.4; T4R |
| **2 §2.3 generalisation (HIGH)** | COM/WMI not UMCI-controlled; blanket "all user+kernel paths blocked" removed; per-mechanism tests T4A–T4I; COM = separate allow-list, WMI/Task Scheduler = permission boundary. | ISOLATION 2.3; §3 |
| **3 OS allow-list rule level (HIGH)** | Per-category WDAC rule level (hash default; FilePublisher with issuer+product+MinimumVersion; bare signer forbidden; signer-only fallback = LIMITATION); observed-only = observed files only; rule level recorded in T4I evidence. | ISOLATION 2.3.3; T4I |
| **4 CP fingerprint enrollment (HIGH)** | Enrollment chain: keypair template/enrollment bundle placed out-of-band by ProvAdmin via one-time CP-SID-only provisioning channel (removed before capture); host pins public half from the bundle; no channel → UNKNOWN/LIMITATION. | EVIDENCE §0.2 |
| **5 T4B PASS criterion (MEDIUM)** | Added LIMITATION/OBSERVED class for CLM-confined host; CLM ≠ full host block; never PASS. | T4B |

## 0. rev 16 — remediation map (against review of rev12)

| Finding | Fix | Affected |
|---|---|---|
| **1 Runner token handoff (CRITICAL)** | Concrete: ProvAdmin `DuplicateHandle` into CP process (OpenProcess PROCESS_DUP_HANDLE), closes its own handle; CP pins non-inheritable CP-protected; restart re-derives DPAPI+LogonUser in-process; handle never in Agent. L1–L12. | ISOLATION §2.4; T4R |
| **2 OS dependency inventory (HIGH)** | **§2.3.3 + T4I**: derive minimal allow list from WDAC audit-mode baseline (CI log) → enforce → prove boot+CP+tool. Per-build. 12 files not claimed sufficient. | ISOLATION §2.3.3; T4I; T4 |
| **3 T4 per-path PASS (HIGH)** | Per-path table: each path PASS by own layer (WDAC image / CLM / COM allow-list / permission boundary / LIMITATION); LIMITATION path never PASS. | T4; gate L1 |
| **4 Doc/test sync** | T4R L1–L12; gate F6(T4I)+L1 per-path; dates rev13. | all |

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

Programmatic cross-reference audit (rev 10): **29 defined tests** (adds T4U, T4W, T4R, T24); missing definitions = 0; gate table row-by-row evidence-accurate.

---

**Completing this remediation is NOT execution authorization. No host change approved.**
`C1 NOT STARTED · VM_READINESS_GATE: UNKNOWN · C2/C3/Integration/Activation: NOT APPROVED`
















