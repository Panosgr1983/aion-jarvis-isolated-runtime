# C1-EVIDENCE-ARCHITECTURE.md

- Reference: AION-STAGE1C-C1-EXEC-001 · R6
- Type: Design-only · Read-only
- Date: 2026-12-16 (**rev 4** — F1 integrity vs authenticity vs validity; F2 enforcement prep)
- Status: `C1 NOT STARTED · VM_READINESS_GATE: UNKNOWN`

**Governing principle:** *the system that produces evidence must NOT be the system with the power to protect or certify it.*

---

## 0. Three distinct properties (rev 4 — F1 CRITICAL)

| Property | Question it answers | Who can guarantee it | How |
|---|---|---|---|
| **Integrity** | Was the file unchanged after collection? | **The vault + host** | SHA-256 manifest, read-only import, chain-of-custody |
| **Authenticity** | Who produced it, by what mechanism? | **Not the vault** — requires producer identity + attestation | producer identity bound to OS principal (SID); CP-signed records; host-side re-execution for key tests |
| **Validity** | Does it actually prove the expected control? | **Independent reviewer** | reviewer re-derives the claim, reproduces/validates; signs |

**Hard truth:** SHA-256 proves **copy integrity only**. It does NOT prove the data is truthful. A malicious agent could fabricate a "PASS" result file; the host would copy it faithfully and the hashes would match.

Therefore a test result is PASS only when **all three** hold: integrity (vault) + authenticity (producer identity/attestation) + validity (independent reviewer).

### 0.1 How authenticity is obtained (cannot be self-asserted)

- Each evidence artifact is bound to the **OS-verified producer identity** (SID/token) — not a text label.
- Records CP emits carry **CP signature** (CP Service Identity key); the host verifies the signature, not just the hash.
- For outcome-critical tests (e.g. T4, T11, T15, T19, T20) the **host/independent reviewer re-executes or re-derives** the outcome host-side; the guest's own claim alone is NOT validity.
- Guest-produced text files = **untrusted input**; they never become "PASS" without validity review.
- ⇒ **Recorded limitation:** the vault can guarantee integrity; authenticity is only as strong as the producer-identity + CP-signature + host re-execution chain; full cryptographic attestation of the guest is out of PoC scope.

---

## 1. Two strictly separate layers

| | **Layer A — Guest Evidence STAGING** | **Layer B — Host Protected Evidence VAULT** |
|---|---|---|
| Ownership | Guest (test runtime) | Host admin only |
| Trust | **UNTRUSTED** | TRUSTED (host-controlled) |
| Writable by | Guest (agent/runner) — only as needed | **Host admin only** |
| Guest direct access | yes (writes here) | **NO** — not writable/mountable by guest/runner |
| Encryption | none / guest-managed | **encrypted at rest** (BitLocker container) |
| Keys | **no host evidence credentials/keys in guest** | recovery key **host-side only**, never in guest |
| Role | temporary collection medium | **the only final protected evidence repository** |
| Receives | from guest during capture | only AFTER detach + host-side verification |

**Phase1/Phase2 VHDX role (explicit):** they are **Layer A STAGING only**, NOT the final protected repository. Final protected evidence lives ONLY in Layer B.

---

## 2. Full evidence lifecycle (transfer → validation → import → encryption → verification)

0. **Precondition:** Layer B vault exists (encrypted, ACL SYS+Admins, key host-side); Layer A staging empty.
1. **Attach:** host admin attaches fresh Layer A staging VHDX to the VM. Vault NOT exposed.
2. **Collect:** guest writes evidence to Layer A only (untrusted by definition).
3. **Seal & detach:** VM stops / clean-detach; host admin detaches staging.
4. **Read-only import:** host `Mount-VHD -ReadOnly` on detached staging.
5. **Validation (integrity):** host SHA-256 each file; check expected files/format.
6. **Import into vault:** host copies verified content into Layer B (encrypted).
7. **Authenticity bind:** record producer identity (OS SID) + CP signature for CP-originated records; flag guest-authored files as untrusted input.
8. **Encryption at rest:** vault encrypted; key host-only.
9. **Verification (validity):** independent reviewer re-derives/re-executes outcome-critical tests + re-hashes vault content; signs.
10. **Chain of custody:** manifest + hashes + who/when; any break recorded; missing validity review ⇒ OBSERVED, not VERIFIED.
11. **Phase2:** identical flow after rollback, separate staging disk, separate vault content, preserved independently.

---

## 3. Revised evidence data-flow diagram (with authenticity/validity gates)

```
  GUEST (untrusted)                        HOST (trusted boundary)
  ┌───────────────────────────┐          ┌─────────────────────────────────────────────┐
  │ Layer A: STAGING VHDX     │          │ 1 attach → 2 VM stop/detach                  │
  │  written by agent/runner  │──detach──► 3 Mount-VHD -ReadOnly                          │
  │  UNTRUSTED, temporary     │          │ 4 INTEGRITY: SHA-256 + validate             │
  │  NO vault key/credentials │          │ 5 copy VERIFIED → Layer B vault             │
  └───────────────────────────┘          │ 6 AUTHENTICITY: producer SID + CP signature  │
                                          │ 7 vault encrypted (key host-only)           │
                                          │ 8 VALIDITY: independent reviewer re-derives  │
                                          │    + re-hash + signs                          │
                                          │                                              │
                                          │ Layer B: PROTECTED VAULT (encrypted)         │
                                          │  - ACL SYSTEM + Administrators only          │
                                          │  - NOT writable/mountable by guest/runner    │
                                          │  - independent of VM snapshot lifecycle      │
                                          └─────────────────────────────────────────────┘
   guest ──✗──► vault          vault key ──✗──► guest
```

---

## 4. Snapshot independence

- **Layer B vault is independent of the VM snapshot/checkpoint lifecycle** (not on any VM disk captured by a checkpoint).
- A checkpoint restore **cannot roll back the vault**; guest mods to Layer A **cannot alter exported evidence**.
- Phase1 / Phase2 evidence preserved independently. Test T19 verifies.

---

## 5. Evidence package directory structure

runId = `C1-YYYYMMDD-NN` (actual date — NEVER the example).

```
AION-PoC-Evidence-C1-<runId>/        (stored in Layer B vault)
├── 00-MANIFEST/           manifest.json, run-meta.json, hashes.sha256, producer-identity.json, cp-signatures/
├── 01-HOST-BASELINE/      host-os/disk/hypervisor-pre + independent check
├── 02-VM-CONFIGURATION/   vm-id/cpu-ram/disk/secureboot-tpm/network
├── 03-ISOLATION-VERIFICATION/
├── 04-NETWORK-ISOLATION-TESTS/  t08, t10 + independent-net-confirm
├── 05-FILESYSTEM-ACCESS-TESTS/  t05 (guest) + t05h (host, INDEPENDENT) + t06/t07/t04
├── 06-ACL-VERIFICATION/
├── 07-RUNNER-PRIVILEGE-TESTS/   t01a-tool-registry, t01b-windows-registry, t02, t03
├── 08-CONTROL-PLANE-INTEGRITY/  t11, t12, t13, t14
├── 09-AUDIT-INTEGRITY/    t15 hash-chain manifest + entries
├── 10-PROCESS-TERMINATION-TESTS/
├── 11-SNAPSHOT-ROLLBACK/  checkpoint-id, t09, t18, t19 + independent confirm
├── 12-EVIDENCE-LAYER-VERIFICATION/ t20 vault-not-reachable, import-hash-log, key-location
├── 13-TEST-RESULTS/       test-results.json (each PASS labelled INTEGRITY+AUTHENTICITY+VALIDITY) + independent-test-review
└── 14-INDEPENDENT-REVIEWER-REPORT/ reviewer-report, signature, hashes
```

---

## 6. Integrity vs Authenticity vs Validity — per-test applicability

| Test family | Integrity (vault) | Authenticity (identity/sig) | Validity (reviewer) |
|---|---|---|---|
| Guest-authored scans (A/B/etc.) | yes | producer SID; **guest claim = untrusted input** | reviewer re-derives |
| Outcome-critical: T4, T11, T15, T19, T20 | yes | producer SID + CP signature | **reviewer re-executes host-side** |
| Host-side: T5H, T8/T10 confirm, T19 vault check | yes | host admin identity | reviewer re-hashes |

**PASS policy:** a test is PASS only with integrity AND authenticity AND validity. Missing any ⇒ OBSERVED/UNKNOWN (not PASS).

`C1 NOT STARTED · nothing captured`


