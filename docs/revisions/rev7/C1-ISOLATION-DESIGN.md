# C1-ISOLATION-DESIGN.md

- Reference: AION-STAGE1C-C1-EXEC-001 · R6
- Type: Design-only · Read-only · **No host changes**
- Date: 2026-12-16 (**rev 7** — WDAC primary (AppLocker corrected), runner-launch mechanism, authenticity proof — F2 enforcement architecture distinguished: policy design / OS enforcement / tests / UNKNOWN paths; F7 exact account model)
- Status: `C1 NOT STARTED · VM_READINESS_GATE: UNKNOWN`

Legend: PASS / FAIL / UNKNOWN. UNKNOWN = NOT PASS. Architectural limits marked **ARCHITECTURAL LIMITATION** and never PASS.

---

## 1. Purpose

C1 proves that the AION Control Plane operates where its limits are **real barriers**:
1. Jarvis (agent) cannot bypass the Control Plane.
2. Runner cannot escape its privileges.
3. Audit evidence cannot be altered by the agent.
4. Human approval is a real control mechanism.
5. Isolation stays active even when something fails (fail-closed).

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
  │ Layer B: PROTECTED VAULT       │            │ Agent → CP only (auth by OS token)        │
  │  - encrypted, ACL SYS+Admins   │  (offline) │ CP → Runner (allow-listed execution)      │
  │  - key host-side ONLY          │  import    │ CP owns registry/policy/approval/audit    │
  │  - independent of VM snapshot  │◄───────────┤                                          │
  │                                │            │ Layer A: STAGING VHDX (UNTRUSTED, temp)   │
  │ Hyper-V (later, separate appr) │  ──detach──►  guest writes staging only; no vault key   │
  │  VM: no network adapter        │            └──────────────────────────────────────────┘
  │  Secure Boot + vTPM            │
  │  checkpoint C1-BASELINE        │   host ↔ guest: NO network/shared folder/clipboard/drive
  └───────────────────────────────┘
```

---

## 2.1 Four security identities + permission matrix

| Aspect | (1) Provisioning Administrator | (2) Agent Identity | (3) Control Plane Service Identity | (4) Runner Identity |
|---|---|---|---|---|
| **Account type** | Guest **local admin account** (setup; disabled after build) | Guest **standard local user** (no admin) | **Windows service** (dedicated local service account; NOT gMSA - domain-only, guest is workgroup) | Guest **standard local user** (no admin) |
| **Privilege level** | Highest (admin) | Minimum | Service (owns CP resources) | Minimum |
| **Filesystem permissions** | Full (setup) | Read CP interface only; no CP/policy/audit write | Owns registry/policy/audit/approval store | Execute approved tool dir; read staging |
| **Process execution permissions** | All | **CANNOT launch any arbitrary process** - see §2.3 | Hosts dispatcher; launches runner as service | Runs only the single approved tool via CP |
| **Network permissions** | None | None | None | **None** |
| **Allowed comm paths** | Setup console | Agent → CP only | CP↔agent (auth), CP→runner (dispatch), CP→audit | Runner ↔ CP (authenticated channel) |
| **Forbidden access paths** | n/a | Runner, vault, registry/policy/audit write, host paths, **any unapproved exe** | Vault key, host paths, network | Vault, CP files, registry/policy/audit write, host paths, network, other tools |

### 2.2 How CP authenticates agent & runner (not a caller string)

- Each of agent/runner has its own **OS security principal**; CP derives caller identity from the OS token (SID/logon session), **NOT** a request field.
- CP↔runner dispatch uses an **authenticated channel** (named pipe/service boundary with ACL bound to runner SID); CP verifies token identity against allow-list.
- Any claimed identity string is ignored; only OS-verified identity accepted.
- Test T13 verifies binding to the **authenticated** caller.

### 2.3 How generic execution is actually prevented (rev 7 — WDAC primary, AppLocker corrected)

> "Agent is a plain Windows user" is NOT a control. A non-admin user can launch many programs. We need a concrete, **OS-enforced** boundary, and we must not claim coverage we cannot prove.

**Correction (rev 7):** AppLocker is **NOT** a strong default-deny/fail-closed mechanism.
- Microsoft states that if the AppLocker **Application Identity service** is not running, **AppLocker policies are not enforced** — i.e. disabling the mechanism does **NOT** yield fail-closed; it yields **no enforcement**.
- Microsoft positions AppLocker as **defense-in-depth**, not sufficient where strong protection is required, and points to **App Control for Business (WDAC)** for stronger application control.
- Therefore rev6's statement "policy service failure → fail-closed (AppLocker)" is **withdrawn**.

**Primary mechanism — App Control for Business (WDAC), enforced by the OS kernel:**

| Layer | Statement |
|---|---|
| **Policy design** | WDAC policy (default-deny) authored by Provisioning Admin; allow-list ONLY the CP dispatcher + the single approved tool by **signer/hash**. No broad path rules. |
| **OS enforcement** | WDAC is enforced by the kernel/CI (Code Integrity) — **not** by a user-mode service. It is the strong application-control mechanism Microsoft recommends. |
| **Fail-closed** | With WDAC, a binary not matching an allow rule is blocked by Code Integrity. **We do NOT claim that removing/breaking the policy keeps fail-closed** — if the WDAC policy is not active, enforcement is absent. Therefore the fail-closed guarantee is scoped to **CP-dispatcher absence (T11)**, NOT to WDAC removal. A WDAC policy that is missing/disabled must be **detected** (tamper-evident policy state check), and its absence is recorded as **FAIL**, not "fail-closed PASS". |
| **Tests** | **T4** (all enumerated paths blocked by WDAC), **T4W** (WDAC policy-active verification + tamper-evidence of policy state; policy-missing = FAIL not PASS), **T4R** (runner cannot be launched outside CP — see §2.4). |
| **UNKNOWN paths** | Any path not covered by a verifiable WDAC rule = **UNKNOWN**. Kernel-mode code, malicious host admin, signed-but-malicious outside rules = LIMITATION. WDAC availability/edition support verified at build time (not assumed). |

**Explicit boundary statement:** coverage is claimed ONLY for paths a **WDAC (kernel-enforced)** allow rule verifiably covers. AppLocker is **not** relied on for the fail-closed guarantee.

### 2.4 Runner can only be started by the Control Plane (rev 7 — F2/T4R)

> A separate Windows account + ACL does **not** by itself prove a process can only be started by CP. AppLocker/WDAC rules match executable attributes and user/group identity, **not** a guarantee that a program was started by a specific parent process.

**Mechanism (to prove Runner starts ONLY via CP):**
- The Runner is **not a launchable binary the Agent can invoke**. Runner work is dispatched by the **CP Service** as a **service-hosted child process** (CP service runs as `aion-cp` and creates the runner process inside a **job object** under the Runner token).
- **No standalone launcher** for the runner exists in an Agent-accessible path; the runner entrypoint is inside the CP service binary / a CP-protected directory (ACL: agent/runner no-execute, no-write).
- WDAC allow rule permits the runner executable **only** under the CP service's signed binary / protected path; direct invocation by Agent SID fails (WDAC + ACL).
- **Caller identity** for dispatch is the OS token (T13); there is no Agent-callable "start runner" API.
- **Independent test (T4R)** must test **alternate launch paths** (direct exe, task scheduler, WMI, service creation, COM) — all denied; the *only* successful start is via CP dispatch. Any launch path that succeeds outside CP = **FAIL**; any path not testable = **UNKNOWN**.

**Honest limit:** AppLocker/WDAC do not bind "parent process". Therefore the proof rests on (a) no agent-accessible runner launcher, (b) WDAC/ACL blocking direct runner exe, (c) T4R independent test of alternate launch paths — NOT on a parent-process claim.## 3. Isolation domains and controls

| Domain | Control | Verified by |
|---|---|---|
| VM isolation | No network adapter ("Not Connected") | A1-A6, T8, T10 |
| Host isolation | No shared folder/clipboard/drive/USB | B1-B6, T5, T5H, T6 |
| Guest accounts | 4 identities + ACL | C1-C5, §2.1, T5, T6, T7 |
| **Execution control** | **WDAC (kernel) default-deny** + runner-startable-only-via-CP (§2.4) | §2.3/2.4, T4, T4W, T4R, gate L1/L3 |
| Control Plane integrity | Policy/audit/tool-registry protected | T1A, T1B, T2, T3, T15 |
| Approval control | Scoped approvals | T12, T13, T14 |
| Runner lifecycle | No orphan processes | T16, T17 |
| Failure mode | Fail-closed | T11 |
| Persistence | Survives reboot/restore | T18, T19, T9 |
| Evidence separation | Layer A staging vs Layer B vault | T20, T6 |

---

## 4. Runtime enforcement boundary (explicit)

**Account model (F7 — exact):** isolated guest is workgroup → NO gMSA, NO domain accounts. Concrete Windows account model:
- `AION-ProvAdmin` — local admin, used only during build; **disabled** after build.
- `AION-Agent` — standard local user (no admin).
- `aion-cp` — dedicated **local service account** (Windows service `AION Control Plane`, logon `NT AUTHORITY\LocalService`-class or dedicated local-service identity), owner of CP resources.
- `AION-Runner` — standard local user (no admin).

C1 uses a **synthetic isolated test runtime** (no real OpenClaw/Jarvis artifacts).

| Claim | Proven by C1? |
|---|---|
| C1 isolated Control Plane enforcement (policy/approval/audit/fail-closed) | **YES** |
| Enforcement inside live OpenClaw/Jarvis runtime | **NO** - separate future integration proof |
| Generic exec + all alternate execution paths of synthetic runtime | covered by T4; uncheckable path = UNKNOWN, not PASS |

**Recorded separately:** C1 CP proof · future OpenClaw integration proof · generic-exec/alternate-path coverage · unknown/unenforceable paths (= UNKNOWN).

---

## 5. Architectural limitations (recorded, NEVER PASS)

1. **Host admin = root of trust.** Protects vs agent/runner, not vs malicious local admin.
2. **VBS causal link INFERRED** (hypervisor via VBS/DeviceGuard, not Hyper-V).
3. **SMT/CPU read only from OS view** (8 logical vs 16 hardware threads).
4. **Evidence at rest FAIL** until vault encrypted + ACL'd.
5. **Clock/TOCTOU host-trusted**.
6. **Remote vTPM attestation** out of scope.
7. **Live OpenClaw integration not proven by C1**.
8. **Full memory-safety exploit resistance** not proven.
9. **Vault guarantees integrity only; authenticity = producer identity + CP signature + host re-execution; validity = independent reviewer** (F1).

### 5.1 Audit trust anchor limitations (F5)
- **vs Agent/Runner:** protected (ACL/role, T3/T7).
- **vs CP Service compromise:** chain alone insufficient (CP owns chain) → requires **external trust anchor** outside CP write reach; without it = LIMITATION/UNKNOWN.
- **vs local administrator:** ARCHITECTURAL LIMITATION (admin = root of trust).

### 5.2 Claims C1 CANNOT prove

- Malicious **host admin** cannot defeat isolation.
- **Live OpenClaw/Jarvis** runtime enforces policy (only synthetic CP).
- **Every** execution path covered if T4 cannot enumerate/verify one (→ UNKNOWN).
- OS/kernel has no memory-safety exploit.
- Audit tamper-proof against admin.
- Approval TTL immune to guest-clock manipulation beyond CP enforcement.
- Physical disk encrypted (host disk unencrypted; only vault container).
- Exact cause of SMT=off without independent CPUID read.
- Remote vTPM attestation.
- VBS causal link (INFERRED).
- **That SHA-256 proves evidence is truthful** - it proves copy integrity only (F1).
- **That audit chain detects CP-compromise tamper without an external anchor** (F5).
- **That reviewer is truly independent if reviewer == host admin** (organizational limitation, F6).

---

## 6. Current status

Design only (rev 4). No host change. No VM, no Hyper-V, no ACL, no BitLocker.
`C1 NOT STARTED · VM_READINESS_GATE: UNKNOWN · C2/C3/Integration/Activation: NOT APPROVED`.




