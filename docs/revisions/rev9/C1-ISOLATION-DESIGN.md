# C1-ISOLATION-DESIGN.md

- Reference: AION-STAGE1C-C1-EXEC-001 · R6
- Type: Design-only · Read-only · **No host changes**
- Date: 2026-12-16 (**rev 9** - WDAC+UMCI(0); runner token mechanism (SCM/ACL); CP-in-guest provenance reconciled)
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

### 2.3 How generic execution is actually prevented 

> "Agent is a plain Windows user" is NOT a control. We need a concrete, **OS-enforced** boundary, and we must not claim coverage we cannot prove.

**Corrected mechanism (rev 8):** Primary = **App Control for Business (WDAC)** enforced by the kernel CI. No legacy defense-in-depth tool is referenced.

**CRITICAL: User Mode Code Integrity (UMCI) must be ON** (WDAC **Rule Option 0**).
- By default WDAC constrains **kernel-mode** binaries only. To control **user-mode executables and scripts** (PowerShell, CMD, script hosts, COM/WMI, alternate launchers), the policy MUST enable **UMCI = Rule Option `Enabled:UMCI` (option 0)**.
- Without UMCI=0, the user-mode paths in this section are **not enforced** → that condition is **FAIL**, not PASS.
- **T4U** (new): verify UMCI rule option is present & active in the deployed policy.

**Windows 11 Pro deployment method, mode, signing, recovery, verification:**
| Aspect | Specification |
|---|---|
| Deployment method | WDAC policy deployed via **Intune-less local deployment**: policy XML → converted to SIP binary (`.cip`) via *ConvertFrom-CIPolicy* → placed in `C:\Windows\System32\CodeIntegrity\CiPolicies\Active\{GUID}.cip` (deployment by Provisioning Admin during build). |
| Policy mode | **Enforced** (not audit-only). Audit would only log, not block → not acceptable. |
| Rule options | **UMCI (0)** ON + default-deny. Allow only: CP dispatcher, single approved tool, required Windows system components (signed Microsoft). |
| Signing | Policy signed (or deployment via signed CI policy) so a non-admin cannot casually swap it; CP signing key separate (see EVIDENCE §0.2). |
| Recovery | A documented break-glass recovery path held by Provisioning Admin only (e.g., remove/replace policy offline via recovery) — not an agent/runner path; recovery action is logged. |
| Policy-active verification | **T4W**: verify active/effective policy via Code Integrity state + policy state; detect removal/disable; **policy-inactive = FAIL** (never "fail-closed PASS"). |
| Enforcement vs removal detection | **Enforcement** = kernel blocks non-allowlisted user/kernel binaries while active. **Removal detection** = host/T4W detects the policy is no longer active and records **FAIL**. These are **two different things** and must not be conflated. |

**Layer table (WDAC + UMCI):**

| Layer | Statement |
|---|---|
| Policy design | WDAC default-deny + UMCI(0); allow-list ONLY CP dispatcher + single approved tool (signer/hash) + signed OS components. |
| OS enforcement | Kernel Code Integrity blocks non-allowlisted code. **User-mode code/scripts blocked ONLY because UMCI is enabled.** |
| Fail-closed | Guaranteed for **CP-dispatcher absence (T11)**. NOT for WDAC removal: policy removal/disable → **detection = FAIL** (T4W), not "fail-closed PASS". |
| Tests | **T4** (all user+kernel paths blocked), **T4U** (UMCI rule option active), **T4W** (policy-active + removal detected=FAIL), **T4R** (runner only via CP, §2.4). |
| UNKNOWN paths | Any path not covered by a verifiable WDAC+UMCI rule = **UNKNOWN**. Kernel-mode code, malicious host admin, signed-but-malicious outside rules = LIMITATION. WDAC/UMCI availability & edition support verified at build time (not assumed). |

**Explicit boundary statement:** coverage is claimed ONLY for paths a **WDAC + UMCI** allow rule verifiably covers. Enforcement (kernel blocks) and detection (policy-removal = FAIL) are distinct.

### 2.4 Runner can only be started by the Control Plane (rev 9 — permissions contradiction resolved)

> **Reviewed contradiction (rev9):** rev8 said Runner = "no-execute" yet "CP creates a process under the Runner token". If the Runner identity cannot execute the exe, how can the process run under that identity? And **WDAC has no per-user allow rules — App Control policies are device-wide.** This section specifies the exact relation CP service ↔ SCM ↔ Runner identity ↔ exe permissions ↔ process creation.

**Key fact (device-wide WDAC):** a WDAC/UMCI rule permits an **executable** device-wide (not per-user). Therefore prevention of a direct launch cannot come from "WDAC per-user rule" — it comes from **ACL on the executable + launch/enable privileges + SCM DACL**, with WDAC only limiting *which binaries* are allowed at all.

**Exact Windows mechanism:**

| Concern | Exact specification |
|---|---|
| **CP service identity** | CP runs as a **Windows service** `aion-cp`, launched by the **SCM** under a **dedicated local service account** (`aion-cp$`/LocalService-class) with its own **service SID**. It holds `SeAssignPrimaryToken`/`SeIncreaseQuota`/`SeImpersonate` (as required for CreateProcessAsUser) and `SeDebugPrivilege` only if strictly needed (minimize). |
| **Executable ACLs** | Runner exe in a CP-protected directory. ACL: **`aion-cp` (service SID): execute**; **Agent: no execute**; **Runner account: no execute (default) — WAIT: see "why the runner account does not need direct execute" below**; System/Admins: as needed. |
| **Why the Runner account does not need direct execute** | The Runner process runs **under the Runner token** but is created by **CP**, which has **execute** on the exe. `CreateProcessAsUser` needs the *creator* (CP) to have access to the image — the *child token* (Runner) does not need "log on as batch" or direct ACL execute to be **created** by a privileged creator. Access checks for opening the image are done against **CP's token**, not the child token. ⇒ **No contradiction:** CP = execute; Runner identity = no direct-launch path. |
| **Token acquisition/creation** | CP obtains the Runner token: **secondary logon** (`LogonUser` with a runner credential held in a CP-protected secret) or a **restricted token** (`CreateRestrictedToken`) derived from a Runner logon session, then `CreateProcessAsUser`/`CreateProcessWithToken` in a **job object**. The token is the **Runner security context**, not the Agent's. |
| **SCM / service DACL** | Service `aion-cp` **SCM DACL** restricts `SERVICE_START`/`SERVICE_STOP`/`SERVICE_CHANGE_CONFIG`/`WRITE_DAC` to **Provisioning Admin + SYSTEM** only. Agent/Runner cannot start/stop/reconfigure the service and cannot **create a new service** (`SC_MANAGER_CREATE_SERVICE` denied / admin-only). |
| **Launch/enable privileges** | Agent and Runner are removed from `SeBatchLogonRight` / `SeInteractiveLogonRight` for the runner exe path as applicable; no scheduled-task/COM/WMI launch right is granted. Task Scheduler, WMI `Win32_Process.Create`, service creation, COM → all require privileges the Agent/Runner do not have. |
| **WDAC+UMCI scope** | WDAC+UMCI is **device-wide**: it allow-lists the runner exe (signer/hash) and CP-signed binaries; it blocks unapproved binaries for **everyone**. It is **not** the per-user direct-launch control — that is **ACL + privileges + SCM DACL**. WDAC does NOT grant per-user allow rules. |
| **Direct-launch denial (Agent/Runner/non-CP)** | Direct `runner.exe`: **ACL deny execute** for Agent and (for the Runner account) no grant; no batch/interactive launch right; task/WMI/COM/service creation denied. CP is the **only** principal that holds execute on the runner exe and the ability to create the token. |
| **`CreateProcessAsUser` access check** | The image-open access check is against **the caller's token (CP)**. This is why CP having execute + Runner not having direct execute is consistent. Recorded so it is not mistaken for a contradiction. |

**Negative tests T4R (all relevant identities):** Agent · **Runner account itself** · other non-CP principal — each attempts: direct exe, task scheduler, WMI (`Win32_Process.Create`), service creation, COM → **all denied**. Only CP dispatch succeeds. Any outside-CP success = **FAIL**; any un-testable path = **UNKNOWN**.

**What this does NOT claim:** no parent-process binding; WDAC is device-wide (not per-user); "Runner has no direct launch path" is enforced by ACL+SCM-DACL+privileges (not by a WDAC per-user rule).

**Residual limitation:** if CP is compromised, it can create Runner processes (by design — CP is the trusted launcher). Malicious host admin = root of trust LIMITATION.
## 3. Isolation domains and controls

| Domain | Control | Verified by |
|---|---|---|
| VM isolation | No network adapter ("Not Connected") | A1-A6, T8, T10 |
| Host isolation | No shared folder/clipboard/drive/USB | B1-B6, T5, T5H, T6 |
| Guest accounts | 4 identities + ACL | C1-C5, §2.1, T5, T6, T7 |
| **Execution control** | **WDAC+UMCI(0)** default-deny + runner-only-via-CP (§2.4) | §2.3/2.4, T4, T4U, T4W, T4R, gate L1/L3 |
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

Design only . No host change. No VM, no Hyper-V, no ACL, no BitLocker.
`C1 NOT STARTED · VM_READINESS_GATE: UNKNOWN · C2/C3/Integration/Activation: NOT APPROVED`.







