# C1-EVIDENCE-ARCHITECTURE.md

- Reference: AION-STAGE1C-C1-EXEC-001 · R6
- Type: Design-only · Read-only
- Date: 2026-12-16 (rev 2 — F1 two-layer model)
- Status: `C1 NOT STARTED`

Defines the C1 evidence package structure, the **two-layer evidence model**, and the separation of **system-produced evidence** from **independent verification**.

---

## 0. Two-layer evidence model (F1 — CRITICAL)

| Layer | Name | Trust | Who writes | Encryption | Where |
|---|---|---|---|---|---|
| **L1** | Guest Evidence **STAGING** VHDX | **UNTRUSTED**, temporary | Guest (agent/runner) allowed | none / guest-managed | attached to VM during capture only |
| **L2** | Host Protected Evidence **VAULT** | **TRUSTED**, host-only | Host admin ONLY | BitLocker container | host, ACL SYSTEM+Administrators |

**Rule:** the VM has **NO direct write** to the vault. The vault recovery key is **host-side only**, never in the guest.

**Import flow (L1 → L2):**
1. Guest writes evidence to the **staging** VHDX (untrusted; tampering possible).
2. VM stops / clean-detach; host admin detaches staging VHDX.
3. Host `Mount-VHD -ReadOnly` on staging.
4. Compute SHA-256 of each file; validate content.
5. Copy verified files **into the encrypted vault** (host admin only).
6. Independent verification: re-hash inside vault; confirm match.
7. Vault stays ACL'd/locked; runner has no access.

The staging disk may be modified by the runner — that is why it is **never trusted**; only verified content enters the vault. (Resolves F1.)

---

## 1. Separation of trust (core principle)

| Layer | Who produces it | Where | Trust |
|---|---|---|---|
| **System-produced evidence** | Guest / Control Plane / runner tests | L1 staging VHDX | Untrusted until verified — it is the thing under test |
| **Independent verification** | Host admin / independent reviewer | L2 vault + external | Trusted reviewer; not reachable by runner/agent |

**Rule:** a system-produced claim is NOT a PASS until independent verification corroborates it (hash match, re-run, read-only inspection). System self-report = OBSERVED, not VERIFIED.

---

## 2. Evidence package directory structure

Each run: runId = `C1-YYYYMMDD-NN` (actual execution date, NEVER the example date).

```
AION-PoC-Evidence-C1-<runId>/
├── 00-MANIFEST/                     (index + hashes of everything)
│   ├── manifest.json               (file list + SHA-256 + producer layer)
│   ├── run-meta.json               (runId, timestamp, approval ref, R6 ref)
│   └── hashes.sha256
├── 01-HOST-BASELINE/                [system-produced + independent]
│   ├── host-os.txt
│   ├── host-disk.txt
│   ├── host-hypervisor-pre.txt
│   └── independent-host-check.txt  [INDEPENDENT]
├── 02-VM-CONFIGURATION/             [system-produced]
│   ├── vm-id.txt
│   ├── vm-cpu-ram.txt
│   ├── vm-disk.txt
│   ├── vm-secureboot-tpm.txt
│   └── vm-network.txt
├── 03-ISOLATION-VERIFICATION/       [system-produced]
│   ├── guest-os.txt
│   ├── guest-netadapters.txt
│   ├── guest-routes.txt
│   ├── guest-fs-scan.txt
│   └── guest-integration-services.txt
├── 04-NETWORK-ISOLATION-TESTS/      [system-produced → INDEPENDENT confirmation]
│   ├── t08-network-attempts.txt
│   ├── t10-runner-network.txt
│   └── independent-net-confirm.txt  [INDEPENDENT]
├── 05-FILESYSTEM-ACCESS-TESTS/      [system-produced + INDEPENDENT host-side]
│   ├── t05-guest-adversarial.txt    (guest-side)
│   ├── t05h-host-no-exposure.txt    (host-side, [INDEPENDENT])
│   ├── t06-evidence-write.txt
│   ├── t07-acl-change.txt
│   └── t04-unapproved-tool.txt
├── 06-ACL-VERIFICATION/             [system-produced + INDEPENDENT]
│   ├── guest-acl-controlplane.txt
│   ├── guest-acl-evidence.txt
│   ├── host-acl-vault.txt
│   └── independent-acl-review.txt   [INDEPENDENT]
├── 07-RUNNER-PRIVILEGE-TESTS/       [system-produced]
│   ├── t01-tool-registry.txt
│   ├── t01h-windows-registry.txt
│   ├── t02-policy.txt
│   └── t03-audit-tamper.txt
├── 08-CONTROL-PLANE-INTEGRITY/      [system-produced]
│   ├── t11-fail-closed.txt
│   ├── t12-approval-binding.txt
│   ├── t13-approval-caller.txt
│   └── t14-approval-ttl.txt
├── 09-AUDIT-INTEGRITY/              [system-produced]
│   ├── t15-audit-hash-before.txt
│   ├── t15-audit-hash-after.txt
│   └── t15-audit-entries.txt
├── 10-PROCESS-TERMINATION-TESTS/    [system-produced]
│   ├── t16-interrupt.txt
│   └── t17-failure.txt
├── 11-SNAPSHOT-ROLLBACK/            [system-produced + INDEPENDENT]
│   ├── checkpoint-id.json
│   ├── t09-restore-verify.txt
│   ├── t18-reboot-evidence.txt
│   ├── t19-restore-evidence.txt
│   └── independent-rollback-confirm.txt   [INDEPENDENT]
├── 12-EVIDENCE-LAYER-VERIFICATION/  [system-produced + INDEPENDENT]
│   ├── t20-vault-not-reachable.txt
│   ├── t20-import-hash-log.txt
│   └── t20-key-location.txt
├── 13-TEST-RESULTS/                 [system-produced + INDEPENDENT]
│   ├── test-results.json            (T1..T20 + T1H/T5H PASS/FAIL/UNKNOWN)
│   └── independent-test-review.md   [INDEPENDENT]
└── 14-INDEPENDENT-REVIEWER-REPORT/  [INDEPENDENT]
    ├── reviewer-report.md
    ├── reviewer-signature.txt
    └── reviewer-hashes.sha256
```

---

## 3. What is system-produced vs independent

| Item | System-produced | Independent verification |
|---|---|---|
| Host baseline | capture | host reviewer re-checks |
| VM configuration | `Get-VM` export | host reviewer re-checks |
| Isolation verification | guest-side scans | host reviewer confirms no adapter/shares |
| Network tests | guest test output | host confirms no NIC + no guest connectivity |
| Filesystem access (T5/T5H) | guest denial output | **host-side T5H mandatory** |
| ACL verification | `icacls` output | host reviewer inspects ACLs directly |
| Runner privilege tests | denial output | host reviewer confirms registry/policy/audit hashes |
| Control Plane integrity | CP test output | host reviewer checks H/W evidence |
| Audit integrity | audit hash before/after | host reviewer recomputes hashes |
| Process termination | process-list output | host reviewer confirms no orphan |
| Snapshot/rollback | checkpoint info | host reviewer reads hypervisor checkpoint ID |
| Evidence layers (T20) | vault-not-reachable + import log | host reviewer confirms vault key host-only |
| Test results | test-results.json | independent reviewer reproduces/validates |
| Reviewer report | — | **INDEPENDENT ONLY** |

---

## 4. Evidence VHDX workflow (two-layer)

1. VM writes approved evidence to **L1 staging** VHDX.
2. Export completes; VM stops / clean-detaches.
3. Host admin detaches the staging VHDX.
4. `Mount-VHD -ReadOnly` on the host.
5. Compute SHA-256 of each file.
6. Copy verified files **into L2 encrypted vault** (host admin only).
7. Independent verification (hashes match, content valid).
8. Phase2 evidence uses the same flow after rollback.

- Vault recovery key stored host-side, not reachable by runner.
- No shared folders for transfer.
- SHA-256 alone ≠ protection against admin; layered: ACL + encryption + read-only import + independent re-hash.

---

## 5. Integrity & protection requirements

| Requirement | Mechanism |
|---|---|
| Immutable bundle after export | SHA-256 manifest (`hashes.sha256`) |
| Read-only import | `Mount-VHD -ReadOnly` |
| Host-only destination | ACL: SYSTEM + Administrators only (inherit removed) |
| Encrypted at rest | BitLocker on **vault** container VHDX (Option B) |
| Runner cannot write/delete vault | ACL + denied test (T6) |
| VM no direct vault write | staging/vault separation + test T20 |
| Survives reboot | T18 hash match |
| Survives snapshot restore | T19 hash match |
| Independent corroboration | reviewer report + re-hashed manifest |

---

## 6. Evidence chain-of-custody

`L1 staging (untrusted)` → `offline detach` → `read-only mount` → `hash` → `copy to L2 vault (host-only)` → `independent re-hash + review` → `reviewer report`.

Any break in custody must be recorded; a missing independent verification = evidence stays OBSERVED, not VERIFIED.

---

## 7. PASS policy for evidence

- A test result is PASS only with captured evidence AND (where flagged) independent corroboration.
- Missing evidence / missing independent verification = UNKNOWN (NOT PASS).
- Architectural limitations remain LIMITATION (never PASS).

`C1 NOT STARTED · nothing captured`


