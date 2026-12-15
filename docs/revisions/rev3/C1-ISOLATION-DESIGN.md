# C1-ISOLATION-DESIGN.md

- Reference: AION-STAGE1C-C1-EXEC-001 · R6
- Type: Design-only · Read-only · **No host changes**
- Date: 2026-12-16 (**rev 3** — two-layer evidence, identity matrix, runtime boundary)
- Status: `C1 NOT STARTED · VM_READINESS_GATE: UNKNOWN`

Legend: PASS / FAIL / UNKNOWN. UNKNOWN = NOT PASS. Architectural limits are marked **ARCHITECTURAL LIMITATION** and never upgraded to PASS.

---

## 1. Purpose

C1 must prove that the AION Engineering Control Plane operates inside an environment where its limits are **real barriers**, not rules in a file:
1. Jarvis (the agent) cannot bypass the Control Plane.
2. The runner cannot escape its privileges.
3. Audit evidence cannot be altered by the agent.
4. Human approval is a real control mechanism.
5. Isolation stays active even when something fails (fail-closed).

The VM is the vehicle, not the goal.

---

## 2. Target architecture

```
        HOST (Windows 11 Pro)                         GUEST VM (AION-PoC-C1-VM, Win11 Pro)
  ┌───────────────────────────────┐            ┌──────────────────────────────────────────┐
  │ Host admin (human, Panos)     │            │ (1) Provisioning Administrator            │
  │  - approves host changes      │            │ (2) Agent Identity (unprivileged)         │
  │  - owns vault recovery key     │           │ (3) Control Plane Service Identity (priv) │
  │  - independent reviewer        │           │ (4) Runner Identity (low-privilege)       │
  │                                │            │                                          │
  │ Layer B: PROTECTED VAULT       │            │ Agent calls CP only; CP dispatches        │
  │  - encrypted, ACL SYS+Admins   │  (offline) │  approved tool to Runner; CP owns         │
  │  - key host-side ONLY          │  import    │  registry/policy/approval/audit           │
  │  - independent of VM snapshot  │◄───────────┤                                          │
  │                                │            │ Layer A: STAGING VHDX (UNTRUSTED, temp)   │
  │ Hyper-V (later, separate appr) │  ──detach──►  guest writes staging only; no vault key   │
  │  VM: no network adapter        │            └──────────────────────────────────────────┘
  │  Secure Boot + vTPM            │
  │  checkpoint C1-BASELINE        │   host ↔ guest: NO network/shared folder/clipboard/drive
  └───────────────────────────────┘
```

**Trust boundary rules:**
- The **only** privileged component is the Control Plane service.
- The **agent does NOT call the runner directly** — via CP dispatcher only.
- Approvals bound to tool + input digest + caller + time window (T12–T14).
- **Fail-closed:** CP unavailable → execution denied (T11).
- **Layer A staging is UNTRUSTED; Layer B vault is separate, host-only, VM has NO direct write/access.**

### 2.1 Four security identities + permission matrix (rev 3)

| Aspect | (1) Provisioning Administrator | (2) Agent Identity | (3) Control Plane Service Identity | (4) Runner Identity |
|---|---|---|---|---|
| **Account type** | Guest local admin (setup only) | Guest local user (unprivileged) | Windows service account (gMSA/local service) | Guest local user (low-privilege) |
| **Privilege level** | Highest (admin) | Minimum | Service (owns CP resources) | Minimum |
| **Filesystem permissions** | Full (setup) | Read CP interface only; no write to CP/policy/audit | Owns read/write to registry/policy/audit/approval store | Execute approved tool dir only; read staging for capture |
| **Process execution permissions** | All | Cannot launch runner/tools directly | Hosts dispatcher; launches runner as service | Runs only the single approved tool via CP |
| **Network permissions** | None (VM isolated) | None | None | **None** |
| **Allowed comm paths** | Setup console | Agent → CP only | CP ↔ agent (auth), CP → runner (dispatch), CP → audit | Runner ↔ CP (authenticated channel only) |
| **Forbidden access paths** | n/a (setup only) | Runner, vault, registry/policy/audit write, host paths | Vault key, host paths, network | Vault, CP files, registry/policy/audit write, host paths, network, other tools |

### 2.2 How CP authenticates agent & runner (not a caller-supplied string)

The Control Plane must NOT trust a caller-supplied identity string. Authentication design:
- Each of agent/runner has its **own OS security principal**; CP derives caller identity from the OS token (SID / logon session), NOT a request field.
- CP↔runner dispatch uses an **authenticated channel** (named pipe / service boundary with ACL bound to the runner SID); CP verifies the token identity against an allow-list.
- Any claimed identity string is ignored; only OS-verified identity is accepted.
- ⇒ Tests T12/T13 verify binding to the **authenticated** caller, not to a string.

---

## 3. Isolation domains and controls

| Domain | Control | Verified by |
|---|---|---|
| VM isolation | No network adapter ("Not Connected") | A1–A6, T8, T10 |
| Host isolation | No shared folder/clipboard/drive/USB | B1–B6, T5, T5H, T6 |
| Guest accounts | 4 identities + ACL | C1–C5, §2.1, T5, T6, T7 |
| Control Plane integrity | Policy/audit/tool-registry protected | T1A, T1B, T2, T3, T15 (chain) |
| Approval control | Scoped approvals | T12, T13, T14 |
| Runner lifecycle | No orphan processes | T16, T17 |
| Failure mode | Fail-closed | T11 |
| Persistence | Isolation survives reboot/restore | T18, T19, T9 |
| Evidence separation | Layer A staging (untrusted) vs Layer B vault (host) | T20, T6 |

---

## 4. Runtime enforcement boundary (rev 3 — explicit)

C1 uses a **synthetic isolated test runtime** (no real OpenClaw/Jarvis artifacts in the guest).

| Claim | Proven by C1? |
|---|---|
| C1 isolated **Control Plane** enforcement (policy/approval/audit/fail-closed) | **YES** — that is what C1 proves |
| Enforcement inside the **live OpenClaw/Jarvis runtime** | **NO** — separate future integration proof |
| **Generic exec** and **all alternate execution paths** of the synthetic runtime | Must be covered by T4; any **uncheckable path = UNKNOWN, not PASS** (see T4) |

**Recorded separately:**
- C1 isolated Control Plane proof → in scope.
- Future OpenClaw runtime integration proof → NOT in scope (separate later test).
- Generic exec + alternate execution-path coverage → in T4; incomplete coverage = UNKNOWN.
- Unknown/unenforceable paths → recorded as UNKNOWN/LIMITATION, never PASS.

---

## 5. Architectural limitations (recorded, NEVER PASS)

1. **Host admin = root of trust.** Isolation protects vs agent/runner, not vs malicious local admin.
2. **VBS causal link is INFERRED** (hypervisor loaded via VBS/DeviceGuard, not Hyper-V). Coexistence verified post-activation.
3. **SMT/CPU read only from OS view** (8 logical vs 16 hardware threads; no CPUID read). Cause = UNKNOWN.
4. **Evidence at rest is FAIL** until Layer B vault is encrypted + ACL'd.
5. **Clock/TOCTOU host-trusted** (approval TTL depends on clock).
6. **Remote attestation** of vTPM out of scope.
7. **Live OpenClaw runtime integration not proven by C1** (§4).
8. **Full memory-safety exploit resistance** not proven by PoC.

### 5.1 Claims C1 CANNOT prove (explicit list, rev 3)

- That a malicious **host administrator** cannot defeat isolation.
- That the **live OpenClaw/Jarvis** runtime enforces the policy (only the synthetic CP does).
- That **every** execution path is covered if T4 cannot enumerate/verify one (→ UNKNOWN).
- That the OS/kernel has no memory-safety exploit.
- That the audit is tamper-proof against admin (only against agent/runner per roles).
- That the approval TTL is immune to guest-clock manipulation beyond CP enforcement.
- That the physical disk is encrypted (host disk is currently unencrypted; only the vault container is).
- Exact cause of SMT=off (BIOS vs OS) without independent CPUID read.

---

## 6. Current status

Design only (rev 3). No host change. No VM, no Hyper-V, no ACL, no BitLocker.
`C1 NOT STARTED · VM_READINESS_GATE: UNKNOWN · C2/C3/Integration/Activation: NOT APPROVED`.


