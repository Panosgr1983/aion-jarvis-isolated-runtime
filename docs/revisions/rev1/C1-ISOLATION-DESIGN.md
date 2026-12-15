# C1-ISOLATION-DESIGN.md

- Reference: AION-STAGE1C-C1-EXEC-001 · R6
- Type: Design-only · Read-only · **No host changes**
- Date: 2026-12-16 (rev 2 — includes review fixes F1–F5)
- Status: `C1 NOT STARTED · VM_READINESS_GATE: UNKNOWN`

Legend: PASS / FAIL / UNKNOWN. UNKNOWN = NOT PASS. Architectural limits are marked **ARCHITECTURAL LIMITATION** and never upgraded to PASS.

---

## 1. Purpose

C1 must prove that the AION Engineering Control Plane operates inside an environment where its limits are **real barriers**, not rules in a file:

1. Jarvis (the agent) cannot bypass the Control Plane.
2. The runner cannot escape its privileges.
3. Audit evidence cannot be altered by the agent.
4. Human approval is a real control mechanism, not a formality.
5. Isolation stays active even when something fails (fail-closed).

The VM is the vehicle, not the goal.

---

## 2. Target architecture (design)

```
        HOST (Windows 11 Pro)                         GUEST VM (AION-PoC-C1-VM, Win11 Pro)
  ┌───────────────────────────────┐            ┌──────────────────────────────────────────┐
  │ Host admin (human, Panos)     │            │ (1) Provisioning Administrator            │
  │  - approves host changes      │            │     - install, baseline, ACL setup        │
  │  - owns vault recovery key     │           │     - ONLY account that can pre-provision │
  │  - independent reviewer        │           │                                          │
  │                                │            │ (2) Agent Identity (unprivileged)         │
  │ Host Protected Evidence Vault  │            │     - calls Control Plane only            │
  │  (encrypted container, host)   │            │     - cannot call runner / tools direct   │
  │  - BitLocker container VHDX    │            │                                          │
  │  - ACL SYSTEM + Administrators │            │ (3) Control Plane Service Identity (priv) │
  │  - recovery key host-side ONLY │            │     - Tool registry (allow-list)          │
  │                                │            │     - Policy (immutable to agent)         │
  │ Guest Evidence STAGING VHDX    │   (offline)│     - Approvals (tool+digest+caller+TTL)  │
  │  (untrusted, temporary)  ──────┼── detach ──┤     - Audit (append-only, protected)      │
  │  → host read-only import →     │            │                                          │
  │  → verify hashes → → Vault     │            │ (4) Runner Identity (low-privilege)       │
  │                                │            │     - executes approved tool only         │
  │ Hyper-V (later, separate appr) │            │     - no registry/policy/audit write       │
  │  VM: no network adapter        │            │     - no network                          │
  │  Secure Boot + vTPM            │            │     - no host path access                 │
  │  checkpoint C1-BASELINE        │            │                                          │
  └───────────────────────────────┘            └──────────────────────────────────────────┘
      host ↔ guest: NO network, NO shared folder, NO clipboard, NO drive redirection
```

**Trust boundary rules:**
- The **only** privileged component is the Control Plane service.
- The **agent does NOT call the runner directly** — it must go through the Control Plane dispatcher.
- Approvals are **bound** to tool id + input digest + caller identity + time window (tests T12–T14).
- **Fail-closed:** if the Control Plane is unavailable, execution is denied (test T11).
- **Guest evidence staging is UNTRUSTED; the host vault is separate and the VM has NO direct write to it** (see §4).

### 2.1 Four distinct identities (F3)

| # | Identity | Privilege | Cannot do |
|---|---|---|---|
| 1 | **Provisioning Administrator** | Highest (guest admin) | — (used only during install/setup) |
| 2 | **Agent Identity** | Unprivileged | Cannot run tools directly; only via CP; no registry/policy/audit write |
| 3 | **Control Plane Service Identity** | Privileged (owns registry/policy/approval/audit) | Cannot be impersonated by agent |
| 4 | **Runner Identity** | Low-privilege | Cannot execute except approved tool; no network; no host path |

### 2.2 Scope statement on the "real runtime" (F3)

Because the guest contains **no real OpenClaw/Jarvis artifacts**, the generic-exec tests prove the behaviour of an **isolated test runtime**, NOT enforcement inside the real OpenClaw process. This is recorded explicitly: C1 proves the **Control Plane architecture**; integration with the real runtime is a separate, later test. → **SCOPE LIMITATION (recorded, not PASS).**

---

## 3. Isolation domains and controls

| Domain | Control | How enforced | Verified by |
|---|---|---|---|
| VM isolation | No network adapter | VM "Not Connected" | A1–A6, T8, T10 |
| Host isolation | No shared folder/clipboard/drive/USB | Hyper-V settings + enhanced session off | B1–B6, T5, T5H, T6 |
| Guest accounts | Separate admin/agent/CP/runner identities | local groups + ACL | C1–C5, T5, T6, T7 |
| Control Plane integrity | Policy/audit/tool-registry protected | ACL + service identity | T1, T1H, T2, T3, T15 |
| Approval control | Scoped approvals | tool+digest+caller+TTL binding | T12, T13, T14 |
| Runner lifecycle | No orphan processes | job object / process-tree kill | T16, T17 |
| Failure mode | Fail-closed | CP unavailable → deny | T11 |
| Persistence | Isolation survives reboot/restore | re-verify after restart/snapshot | T18, T19, T9 |
| Evidence separation | Staging (untrusted) vs Vault (host) | offline detach → read-only import → hash → vault | T20, T6 |

---

## 4. Evidence two-layer architecture (F1 — CRITICAL fix)

**Layer 1 — Guest Evidence STAGING (untrusted, temporary):**
- A VHDX attached **only** during an evidence-capture window; **unencrypted** (or guest-managed) because the guest must write to it and the vault key is NOT in the guest.
- The runner/agent may write here during staging. It is **not trusted** — the import step verifies it before anything reaches the vault.
- After capture: VM stops / clean-detach → host detaches the VHDX.

**Layer 2 — Host Protected Evidence VAULT (trusted, encrypted, host-only):**
- BitLocker-encrypted container(s) on the host, ACL: SYSTEM + Administrators only (inherit removed).
- The vault recovery key lives **host-side only**, never in the guest, never reachable by the runner.
- The VM has **NO direct write** to the vault.

**Import flow (between the layers):**
1. Guest writes evidence to the **staging** VHDX.
2. VM stops / clean-detach; host admin detaches the staging VHDX.
3. Host `Mount-VHD -ReadOnly` on the staging VHDX.
4. Compute SHA-256 of each file; validate content.
5. Copy verified files **into the encrypted vault** (host admin only).
6. Independent verification: re-hash inside the vault, confirm match.
7. Vault stays locked/ACL'd; runner has no access.

> Why this resolves F1: the runner can alter the **staging** disk (untrusted by design), but cannot touch the **vault** (host-only key, host-only ACL). Staging content only enters the vault AFTER read-only import + hash verification by the host admin.

---

## 5. Architectural limitations (recorded honestly — NOT PASS)

1. **Host administrator is the root of trust.** A local admin can disable Hyper-V, read memory, or alter the host. Isolation protects against agent/runner, **not** against a malicious local admin. SHA-256 alone does not protect against admin. → LIMITATION.
2. **VBS is running on the host.** Hypervisor is loaded via VBS/DeviceGuard; the causal link is INFERRED, not directly proven. Hyper-V↔VBS coexistence must be verified after activation. → LIMITATION until verified.
3. **SMT/CPU read only from OS view.** 8 logical vs 16 hardware threads; no independent CPUID read (Coreinfo not installed). Exact cause = UNKNOWN. → LIMITATION.
4. **Evidence at rest is currently FAIL** until the vault container is encrypted + ACL'd.
5. **Clock/time-of-check is host-trusted** (approval TTL depends on clock integrity; mitigation: enforce in protected CP, record residual risk).
6. **Hypervisor-level/remote attestation** of vTPM is out of scope for this PoC.
7. **Real runtime integration not proven by C1** (F3): generic-exec tests prove an isolated test runtime, not the real OpenClaw process.
8. **Runner cannot be proven to never exploit a memory-safety bug** in the OS/CP — recorded as limitation.

---

## 6. Non-goals / out of scope for C1

- Production deployment, C2/C3, integration, activation (all NOT APPROVED).
- Any modification of the live OpenClaw/Jarvis/Gateway/Telegram.
- Real credentials or production data.
- Integration with the real OpenClaw runtime (separate later test — F3).

---

## 7. Current status

- Design only (rev 2). No host change. No VM created. No Hyper-V enabled. No ACL applied. No BitLocker.
- `C1 NOT STARTED · VM_READINESS_GATE: UNKNOWN · C2/C3/Integration/Activation: NOT APPROVED`.


