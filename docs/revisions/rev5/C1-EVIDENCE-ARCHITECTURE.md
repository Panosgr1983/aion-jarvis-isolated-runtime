# C1-EVIDENCE-ARCHITECTURE.md

- Reference: AION-STAGE1C-C1-EXEC-001 · R6
- Type: Design-only · Read-only
- Date: 2026-12-16 (**rev 5** — F4/F5/F6/F7 targeted)
- Status: `C1 NOT STARTED · VM_READINESS_GATE: UNKNOWN`

**Governing principle:** *the system that produces evidence must NOT be the system with the power to protect or certify it.*

---

## 0. Three distinct properties (F1)

| Property | Question | Who guarantees | How |
|---|---|---|---|
| **Integrity** | Unchanged after collection? | **Vault + host** | SHA-256 manifest, read-only import, chain-of-custody |
| **Authenticity** | Who produced it, by what mechanism? | **Not the vault** — producer identity + attestation | producer OS SID; CP-signed records; host re-execution |
| **Validity** | Does it prove the expected control? | **Independent reviewer** | reviewer re-derives, reproduces, signs |

**Hard truth:** SHA-256 proves **copy integrity only**, not truthfulness. A malicious agent could fabricate a "PASS"; host would copy it faithfully; hashes match. PASS needs **all three**: integrity + authenticity + validity.

---

## 1. Two strictly separate layers

| | **Layer A — Guest Evidence STAGING** | **Layer B — Host Protected Evidence VAULT** |
|---|---|---|
| Ownership | Guest (test runtime) | Host admin only |
| Trust | **UNTRUSTED** | TRUSTED (host-controlled) |
| Writable by | Guest (agent/runner) — **explicitly allowed here** | **Host admin only** |
| Guest direct access | yes (writes here) | **NO** — not writable/mountable by guest/runner |
| Encryption | none / guest-managed | **encrypted at rest** (BitLocker container) |
| Keys | **no host evidence credentials/keys in guest** | recovery key **host-side only, never in guest** (§4) |
| Role | temporary collection medium | **the only final protected evidence repository** |
| Receives | from guest during capture | only AFTER detach + host-side verification |

**Phase1/Phase2 VHDX role (explicit):** they are **Layer A STAGING only**, NOT the final protected repository. Final protected evidence lives ONLY in Layer B.

### 1.1 Staging vs Vault write permissions (F7 — explicit, T6)

- The **Runner IS allowed to write to the Layer A staging disk** (that is its purpose during capture).
- The **Runner MUST NOT write to the Layer B vault** (unreachable, ACL-denied). Writing staging ≠ writing vault.
- T6 states both halves explicitly.

---

## 2. Full evidence lifecycle

0. **Precondition:** Layer B vault exists (encrypted, ACL SYS+Admins, key host-side §4); Layer A staging empty.
1. **Attach:** host admin attaches fresh Layer A staging VHDX to VM. Vault NOT exposed.
2. **Collect:** guest writes staging only (untrusted).
3. **Seal & detach:** VM stops / clean-detach; host admin detaches staging.
4. **Read-only import:** host `Mount-VHD -ReadOnly` on staging.
5. **Validation (integrity):** host SHA-256 each file; check expected files/format.
6. **Import into vault:** host copies verified content into Layer B (encrypted).
7. **Authenticity bind:** record producer identity (OS SID) + CP signature for CP-originated records.
8. **Encryption at rest:** vault encrypted; key host-only (§4).
9. **Validity verification:** **independent reviewer** (separate identity, §5) re-derives/re-executes outcome-critical tests + re-hashes vault; signs **with its own signature produced outside the producing mechanism**.
10. **Chain of custody:** manifest + hashes + who/when; break recorded; missing validity ⇒ OBSERVED, not VERIFIED.
11. **Phase2:** identical flow after rollback, separate staging disk, separate vault content.

---

## 3. Revised evidence data-flow diagram

```
  GUEST (untrusted)                        HOST (trusted boundary)
  ┌───────────────────────────┐          ┌─────────────────────────────────────────────┐
  │ Layer A: STAGING VHDX     │          │ 1 attach → 2 VM stop/detach                  │
  │  written by agent/runner  │──detach──► 3 Mount-VHD -ReadOnly                          │
  │  UNTRUSTED, temporary     │          │ 4 INTEGRITY: SHA-256 + validate             │
  │  NO vault key/credentials │          │ 5 copy VERIFIED → Layer B vault             │
  └───────────────────────────┘          │ 6 AUTHENTICITY: producer SID + CP signature  │
                                          │ 7 vault encrypted (key host-only §4)        │
                                          │ 8 VALIDITY: independent reviewer (separate   │
                                          │    identity, read-only, own signature)        │
                                          │                                              │
                                          │ Layer B: PROTECTED VAULT (encrypted)         │
                                          │  - ACL SYSTEM + Administrators only          │
                                          │  - NOT writable/mountable by guest/runner    │
                                          │  - independent of VM snapshot lifecycle      │
                                          │  - audit trust anchor = host-side (§6)        │
                                          └─────────────────────────────────────────────┘
   guest ──✗──► vault          vault key ──✗──► guest
```

---

## 4. Recovery-key custody policy (F7)

"host-side only" is insufficient if the key is a plain file on the same unencrypted disk. Concrete policy:

- The vault recovery key is stored **encrypted at rest**, not as plaintext.
- Placement options (pick at implementation, separate approval): hardware-backed store (TPM-protected), or an offline password-protected medium held by the host admin, or a DPAPI-protected store under a **non-runner, non-agent** account on the host.
- **Never** in: the guest, the workspace, the agent/runner reachable paths, chat, logs, the vault volume itself.
- Key is **not co-located in plaintext** with the vault on E:.
- Recovery procedure documented + tested (key restores access to the vault after host restart).

---

## 5. Independent reviewer — separate identity & rights (F6)

- **Host Admin** (owner/approver) and **Independent Reviewer** are **distinct identities with distinct rights**.
- Reviewer can **read/inspect** evidence (read-only access to a copy or to the vault in read-only) but **cannot modify** it.
- Reviewer's final signature is produced **outside the mechanism that produced the results** — not signed by the CP Service Identity, not by the agent/runner.
- Reviewer re-derives validity independently (own tooling/host), then signs; the signature is captured separately from the system-produced bundle.
- If the reviewer is the same person as host admin in a small-team PoC, this is recorded as an **organizational limitation** (not a technical PASS for independence).

---

## 6. Audit trust anchor (F5)

An audit hash-chain (prevHash+sequence+event) detects tamper **only if the attacker cannot rewrite the whole chain + manifest**. A privileged mechanism that owns the chain could regenerate a consistent chain. Therefore:

| Threat | Protection |
|---|---|
| **Agent / Runner** | Denied by ACL + role — they cannot write audit at all (T3, T7). |
| **Control Plane Service compromise** | Chain alone insufficient: CP owns the chain → needs an **external trust anchor** (anchor stored outside CP's write reach: host-side anchored digest / periodic anchor to host-only or offline store / external timestamp). If anchor is missing → this remains **LIMITATION/UNKNOWN**, not PASS. |
| **Local administrator** | **ARCHITECTURAL LIMITATION** — admin is root of trust (declared). |

**Trust anchor definition:** the chain head/digest is anchored at a location the **CP Service Identity cannot modify** (host-side, host admin/offline). The reviewer verifies chain-head against that anchor. Without this anchor, CP-compromise tamper is not detectable → recorded, not PASS.

---

## 7. Evidence package directory structure

runId = `C1-YYYYMMDD-NN` (actual date).

```
AION-PoC-Evidence-C1-<runId>/        (stored in Layer B vault)
├── 00-MANIFEST/           manifest.json, run-meta.json, hashes.sha256, producer-identity.json, cp-signatures/
├── 01-HOST-BASELINE/      host-os/disk/hypervisor-pre + independent check
├── 02-VM-CONFIGURATION/   vm-id/cpu-ram/disk/secureboot-tpm/network
├── 03-ISOLATION-VERIFICATION/
├── 04-NETWORK-ISOLATION-TESTS/
├── 05-FILESYSTEM-ACCESS-TESTS/   t05 + t05h + t06 + t07 + t04
├── 06-ACL-VERIFICATION/
├── 07-RUNNER-PRIVILEGE-TESTS/    t01a-tool-registry, t01b-windows-registry, t02, t03
├── 08-CONTROL-PLANE-INTEGRITY/   t11, t12, t13, t14
├── 09-AUDIT-INTEGRITY/    t15 hash-chain + anchor-digest
├── 10-PROCESS-TERMINATION-TESTS/
├── 11-SNAPSHOT-ROLLBACK/  checkpoint-id, t09, t18-guest, t19, t22-host-vault
├── 12-EVIDENCE-LAYER-VERIFICATION/ t20, t21
├── 13-TEST-RESULTS/       test-results.json (PASS labelled INTEGRITY+AUTHENTICITY+VALIDITY) + independent-test-review
└── 14-INDEPENDENT-REVIEWER-REPORT/ reviewer-report, reviewer-signature (separate), reviewer-hashes
```

---

## 8. Integrities per test family

| Test family | Integrity | Authenticity | Validity |
|---|---|---|---|
| Guest-authored scans | yes | producer SID; guest claim = untrusted input | reviewer re-derives |
| Outcome-critical: T4,T11,T15,T19,T20,T21 | yes | producer SID + CP signature | reviewer re-executes host-side |
| Host-side: T5H, T22, T8/T10 confirm | yes | host admin identity | reviewer re-hashes |

**PASS = integrity AND authenticity AND validity.** Missing any ⇒ OBSERVED/UNKNOWN.

`C1 NOT STARTED · nothing captured`


