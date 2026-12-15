# C1-EVIDENCE-ARCHITECTURE.md

- Reference: AION-STAGE1C-C1-EXEC-001 · R6
- Type: Design-only · Read-only
- Date: 2026-12-16 (**rev 3** — evidence lifecycle redesign per review remediation)
- Status: `C1 NOT STARTED · VM_READINESS_GATE: UNKNOWN`

**Governing principle:** *the system that produces evidence must NOT be the system with the power to protect or certify it.*

---

## 1. Two strictly separate layers (rev 3)

| | **Layer A — Guest Evidence STAGING** | **Layer B — Host Protected Evidence VAULT** |
|---|---|---|
| Ownership | Guest (test runtime) | Host admin only |
| Trust | **UNTRUSTED** | TRUSTED (host-controlled) |
| Writable by | Guest (agent/runner) — only as needed for test execution | **Host admin only** |
| Guest direct access | yes (writes here) | **NO** — not writable, not mountable by guest/runner |
| Encryption | none / guest-managed | **encrypted at rest** (BitLocker container) |
| Keys/credentials | **no host evidence credentials or keys present** | recovery key **host-side only**, never in guest |
| Role | temporary collection medium | **the only final protected evidence repository** |
| Receives evidence | from guest during capture | only AFTER guest disk detachment + host-side verification |

### Phase1 / Phase2 VHDX role clarification (explicit)

- The **Phase1 and Phase2 evidence VHDX are Layer A STAGING media ONLY**. They are NOT the final protected repository.
- They are attached to the guest during a capture window, written by the guest, then **detached** and never trusted as-is.
- Final protected evidence lives ONLY in **Layer B (Host Protected Evidence Vault)**, populated by the host admin after verification.
- The two roles are never mixed.

---

## 2. Full evidence lifecycle (transfer → validation → import → encryption → verification)

**Step 0 — Precondition:** Layer B vault exists (encrypted, ACL SYSTEM+Administrators, key host-side); Layer A staging VHDX is empty/unmounted.

**Step 1 — Attach (capture window):** host admin attaches a fresh Layer A staging VHDX to the VM. Vault is NOT exposed to the guest.

**Step 2 — Collect:** guest (agent/runner) writes test evidence to Layer A staging only. Any guest-side tampering is possible — Layer A is untrusted by definition.

**Step 3 — Seal & detach:** capture window ends; VM stops / clean-detaches; host admin **detaches** the staging VHDX from the VM. Guest now has zero access to it.

**Step 4 — Read-only import:** host admin runs `Mount-VHD -ReadOnly` on the detached staging VHDX on the host.

**Step 5 — Validation:** host admin computes SHA-256 of each file and validates content (expected files, expected format, no unexpected artifacts).

**Step 6 — Import into vault:** host admin copies the **verified** content into Layer B vault (encrypted). Layer A staging remains untrusted and is kept only as a raw artifact reference (optional) or discarded.

**Step 7 — Encryption at rest:** vault content is encrypted (BitLocker container); key stays host-side, never enters the guest.

**Step 8 — Verification:** independent reviewer re-hashes vault content against the validation manifest; confirms match; confirms vault key location is host-only.

**Step 9 — Chain of custody:** record manifest + hashes + who/when for each step; any break recorded; missing independent verification ⇒ OBSERVED, not VERIFIED.

**Step 10 — Phase2:** identical flow after rollback, separate Layer A staging disk and separate vault content, preserved independently (see §5).

---

## 3. Revised evidence data-flow diagram (rev 3)

```
  GUEST (untrusted)                       HOST (trusted boundary)
  ┌───────────────────────────┐          ┌───────────────────────────────────────────┐
  │ Layer A: STAGING VHDX     │          │ Host admin (human)                         │
  │  (written by agent/runner)│          │  1. attach staging                         │
  │  UNTRUSTED, temporary     │  ──detach──► 2. VM stop / clean-detach                   │
  │  NO vault key/credentials │          │  3. Mount-VHD -ReadOnly (staging)          │
  └───────────────────────────┘          │  4. SHA-256 + content validation           │
                                          │  5. copy VERIFIED content → Layer B vault  │
                                          │  6. vault encrypted (key host-only)        │
                                          │  7. independent re-hash + reviewer report  │
                                          │                                             │
                                          │ Layer B: PROTECTED VAULT (encrypted)        │
                                          │  - ACL SYSTEM + Administrators only         │
                                          │  - NOT writable/mountable by guest/runner   │
                                          │  - independent hashes + chain-of-custody    │
                                          └───────────────────────────────────────────┘
   guest ──✗──► vault (no direct path)          vault key ──✗──► guest (never)
```

---

## 4. Separation of trust (system-produced vs independent)

| Layer | Producer | Trust |
|---|---|---|
| System-produced evidence | Guest / CP / runner tests → Layer A staging | Untrusted until verified — the thing under test |
| Independent verification | Host admin / independent reviewer → Layer B vault + external | Trusted reviewer; unreachable by runner/agent |

**Rule:** a system-produced claim is NOT PASS until independent verification corroborates it.

---

## 5. Snapshot independence (rev 3 — critical clarification)

- **Layer B vault is independent of the VM snapshot/checkpoint lifecycle.** Vault content must NOT live on any disk attached to the VM or captured by a VM checkpoint.
- Consequence: a VM checkpoint restore **cannot roll back the final evidence repository** (it is not part of the VM disk set).
- Guest-side modifications to Layer A **cannot alter already-exported evidence** (it was copied into Layer B after detach+verify).
- Evidence produced after each phase (Phase1, Phase2) is preserved **independently** in the vault with its own hashes; a restore between phases does not overwrite the earlier phase's vault records.
- Test T19 verifies: after snapshot restore, vault evidence is intact (vault is outside snapshot scope) AND no previously-exported evidence changed.

---

## 6. Evidence package directory structure

runId = `C1-YYYYMMDD-NN` (actual execution date — NEVER the example).

```
AION-PoC-Evidence-C1-<runId>/            (stored in Layer B vault)
├── 00-MANIFEST/           manifest.json, run-meta.json, hashes.sha256
├── 01-HOST-BASELINE/      host-os/disk/hypervisor-pre + independent check
├── 02-VM-CONFIGURATION/   vm-id/cpu-ram/disk/secureboot-tpm/network
├── 03-ISOLATION-VERIFICATION/  guest-os/netadapters/routes/fs-scan/integration
├── 04-NETWORK-ISOLATION-TESTS/ t08, t10 + independent-net-confirm
├── 05-FILESYSTEM-ACCESS-TESTS/ t05 (guest) + t05h (host, INDEPENDENT) + t06/t07/t04
├── 06-ACL-VERIFICATION/   guest-acl + host-acl-vault + independent-acl-review
├── 07-RUNNER-PRIVILEGE-TESTS/ t01a-tool-registry, t01b-windows-registry, t02, t03
├── 08-CONTROL-PLANE-INTEGRITY/ t11, t12, t13, t14
├── 09-AUDIT-INTEGRITY/    t15 hash-chain manifest + entries (see AUDIT §)
├── 10-PROCESS-TERMINATION-TESTS/ t16, t17
├── 11-SNAPSHOT-ROLLBACK/  checkpoint-id, t09, t18, t19 + independent confirm
├── 12-EVIDENCE-LAYER-VERIFICATION/ t20 vault-not-reachable, import-hash-log, key-location
├── 13-TEST-RESULTS/       test-results.json + independent-test-review
└── 14-INDEPENDENT-REVIEWER-REPORT/ reviewer-report, signature, hashes
```

---

## 7. Integrity & protection requirements

| Requirement | Mechanism |
|---|---|
| Immutable bundle after export | SHA-256 manifest (`hashes.sha256`) |
| Read-only import | `Mount-VHD -ReadOnly` |
| Host-only vault | ACL: SYSTEM + Administrators only (inherit removed) |
| Encrypted at rest | BitLocker on Layer B vault container |
| Guest cannot write vault | layer separation + ACL + T6 + T20 |
| Vault independent of snapshot | vault outside VM disk set; T19 |
| Survives reboot | T18 hash match |
| Survives snapshot restore | T19 (vault intact, prior evidence unchanged) |
| Independent corroboration | reviewer report + re-hashed manifest |

**Chain of custody:** `Layer A (untrusted)` → `detach` → `read-only mount` → `hash+validate` → `copy to Layer B vault (host-only)` → `independent re-hash + review` → `reviewer report`. Any break recorded; missing independent verification ⇒ OBSERVED, not VERIFIED.

`C1 NOT STARTED · nothing captured`


