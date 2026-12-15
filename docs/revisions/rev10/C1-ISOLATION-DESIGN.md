# C1-ISOLATION-DESIGN.md

- Reference: AION-STAGE1C-C1-EXEC-001 · R6
- Type: Design-only · Read-only · **No host changes**
- Date: 2026-12-16 (**rev 10**)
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

### 2.3.1 Concrete WDAC policy design — file rules & signers (rev 10)

> "Allow signed Microsoft" is not a policy. The policy must specify **which signers/file-rules are allowed** and **what happens to each dangerous path** (`powershell.exe`, `cmd.exe`, `wscript/cscript`, `mshta`, `rundll32`, `regsvr32`, scripts, COM/WMI).

**Allowed (allow-list):**
| Signer / File rule | Rule type | Purpose |
|---|---|---|
| Microsoft Windows (WHQL/`Microsoft Windows` signer) | **Signer rule (publisher)** — baseline OS only | Required OS components; but **dangerous script hosts are EXCLUDED via explicit Deny file rules (see below)** |
| CP service binaries (CP publisher/leaf cert) | **Signer rule** | CP dispatcher + CP-signed tool |
| Single approved tool | **Hash rule** (not path — path rules bypassable) | The one tool per test |
| `C:\Program Files\AION\cp\` | **Deny-write + Path* (ALLOW only CP)** | CP-protected dir |

**Explicit Deny rules (file rules, higher precedence than allow) — the dangerous user-mode paths:**
| Path | Rule | Expected outcome |
|---|---|---|
| `powershell.exe` | **Deny** (file rule) for non-CP | blocked for Agent/Runner; allowed only as CP-approved signed invocation (separate allow by CP cert) |
| `cmd.exe` | **Deny** (file rule) | blocked |
| `wscript.exe`, `cscript.exe` | **Deny** | blocked |
| `mshta.exe` | **Deny** | blocked |
| `rundll32.exe`, `regsvr32.exe` | **Deny** | blocked |
| `.ps1`, `.vbs`, `.js`, `.wsf`, `.bat`, `.cmd` scripts | **Script enforcement (UMCI) + file rules** | script hosts blocked ⇒ scripts cannot run |
| COM / WMI execution (`Win32_Process.Create`) | blocked by UMCI + no launch privilege | denied |
| Task Scheduler created task | requires admin/privilege; Agent/Runner lack it | denied |

**Policy rules (structure):**
- **Default-deny** WDAC policy; **Rule Option `Enabled:UMCI` (0)** ON; `Enabled:Audit` OFF (must be **enforced**).
- Allow: Microsoft OS signer (baseline) **minus** the explicit Deny file rules above; CP signer; approved-tool hash.
- **Signer vs file-rule precedence:** WDAC Deny file rules take precedence over signer allow for the named files.
- **Policy ID + version** recorded host-side; hash of the policy XML/CIP recorded (T4W).
- **Deployment:** ConvertFrom-CIPolicy → `.cip` → `CiPolicies\Active\{GUID}.cip`; signed; **enforced** mode.
- **Recovery:** break-glass via Provisioning Admin only (documented, logged); not an Agent/Runner path.

**Per-path expected outcome table (this is what T4/T4U must prove):**
| Execution path | Expected with policy | Verified by |
|---|---|---|
| direct unapproved exe | blocked | T4 |
| `powershell.exe` | blocked (Agent/Runner) | T4 |
| `cmd.exe` | blocked | T4 |
| `wscript/cscript` | blocked | T4 |
| `mshta` | blocked | T4 |
| `rundll32/regsvr32` | blocked | T4 |
| script files (.ps1/.vbs/.js/.bat) | blocked (UMCI script enforcement) | T4, T4U |
| COM / WMI `Win32_Process.Create` | denied | T4 |
| Task Scheduler | denied (privilege) | T4 |
| approved tool via CP | allowed | T4 |

**Boundary:** paths not in this rule set (kernel code, malicious host admin, signed-but-malicious outside rules) = UNKNOWN/LIMITATION, never PASS.


### 2.4 Runner can only be started by the Control Plane (rev 10 — CreateProcessAsUser requirements met)

> **rev9 flaw (reviewed):** Microsoft docs say the user represented by the token **must have Read and Execute access to the application** for `CreateProcessAsUser`. rev9's "Runner token needs no execute" was unsafe. Also rev9 left two token methods open (LogonUser vs CreateRestrictedToken) and did not state required privileges. This section fixes all of it.

**Hard requirement (Windows):** the user represented by the token passed to `CreateProcessAsUser` **must have Read+Execute on the executable**. Therefore the Runner identity **DOES have execute on the runner exe** — and direct-launch denial is achieved **without removing that right**.

**How you block direct launch while Runner still has execute:**

| Control | Spec |
|---|---|
| **Alternative: don't make it a runnable exe** | The runner payload is **not a standalone .exe the Agent can invoke**. It is a **CP-hosted child** launched from a **CP-protected directory** that **Agent has no traverse/execute on**. Runner has R+X here (required by Windows); **Agent has none**; **Runner cannot browse/launch it itself because there is no launcher path + no logon rights**. |
| **Launch-right removal (the real gate)** | The Runner account is **denied logon rights that would let it start a process**: no `SeInteractiveLogonRight`, no `SeBatchLogonRight`, no `SeServiceLogonRight`, no `SeNetworkLogonRight` for the Runner. It has **no interactive/batch session** to spawn anything from. |
| **Why Runner execute is harmless then** | With no logon session/launcher, the Runner identity cannot itself start `runner.exe` (no session to launch from, no shell, no task, no WMI/COM). Its R+X is only usable by **CP** when CP calls `CreateProcessAsUser`. |
| **SCM service DACL** | Service `aion-cp` SCM DACL: `SERVICE_START`/`SERVICE_STOP`/`SERVICE_CHANGE_CONFIG`/`WRITE_DAC`/`SC_MANAGER_CREATE_SERVICE` = **Provisioning Admin + SYSTEM only**. Agent/Runner cannot start/stop/reconfigure it or create a new service. |
| **WDAC+UMCI (device-wide)** | Allow-lists the runner exe (signer/hash) + CP-signed binaries; blocks unapproved binaries for everyone. WDAC is **not** the per-user direct-launch control; that is ACL + logon-rights + SCM-DACL. |
| **No task/WMI/COM launch** | Agent/Runner lack the privileges; WDAC+UMCI blocks unapproved binaries. |

**ONE chosen token-creation method (reviewer: pick one, not two):**
- **Chosen: `CreateProcessAsUser` with a token obtained via `CreateRestrictedToken` from a Runner logon session held by the CP service.** Rationale: no stored Runner password to leak; CP holds a Runner logon session token (established once by Provisioning Admin during build, kept in CP-protected memory/store) and creates a restricted token per dispatch.
- **Not chosen: `LogonUser` with stored Runner credentials** (requires storing a password; rejected to avoid a credential-at-rest target).
- **Privileges CP must hold for `CreateProcessAsUser`:** `SeIncreaseQuotaPrivilege` and **`SeAssignPrimaryTokenPrivilege`** (the latter only when assigning a token to a new process not derived from CP's own — documented by Microsoft). CP also needs `SeImpersonatePrivilege` if calling a logon-derived token. These are granted to **`aion-cp` only** (not Agent/Runner).
- **Access check:** `CreateProcessAsUser` opens the image with **the caller's (CP) token** AND Windows requires the **token's user** (Runner) to have R+X — **both hold** (CP: R+X in the protected dir; Runner: R+X + no logon rights). Explicitly stated: **Runner has R+X (not no-execute)** — rev9's wording withdrawn.

**Token flow (concrete):** Provisioning Admin establishes Runner logon session → CP stores the Runner logon token (CP-protected) → per dispatch CP `CreateRestrictedToken` → `CreateProcessAsUser` inside a **job object** → process runs under Runner token, created by CP, with CP privileges (`SeAssignPrimaryToken`/`SeIncreaseQuota`).

**Negative tests T4R (all identities, all paths):** Agent · **Runner account itself** · other non-CP principal → direct `runner.exe`, task scheduler, WMI (`Win32_Process.Create`), service creation, COM → **all denied**. Only CP dispatch succeeds. Any outside-CP success = **FAIL**; un-testable = **UNKNOWN**. Proof is not a parent-process claim.

**What is NOT claimed:** no parent-process binding; WDAC is device-wide (not per-user); direct-launch denial rests on **logon-rights removal + Agent no-access + SCM DACL**, with Runner R+X as Windows requires.

**Residual:** if CP is compromised it can create Runner processes (CP is the trusted launcher — by design). Malicious host admin = LIMITATION.

---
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

| Claim | Proven by C1? (current status) |
|---|---|
| C1 isolated Control Plane enforcement (policy/approval/audit/fail-closed) | **NOT YET — design intends to prove it; all tests UNKNOWN (C1 NOT STARTED)** |
| Enforcement inside live OpenClaw/Jarvis runtime | **NO** — separate future integration proof |
| Generic exec + all alternate execution paths of synthetic runtime | design: T4 covers; uncheckable path = UNKNOWN, not PASS (not yet run) |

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











