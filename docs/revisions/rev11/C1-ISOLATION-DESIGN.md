# C1-ISOLATION-DESIGN.md

- Reference: AION-STAGE1C-C1-EXEC-001 · R6
- Type: Design-only · Read-only · **No host changes**
- Date: 2026-12-16 (**rev 11**)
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

### 2.3.1 Concrete WDAC policy design — strict allow-list (rev 11)

> **rev10 flaw (reviewed):** it allowed "Microsoft signer baseline" **and** an explicit Deny for `powershell.exe` **and** "PowerShell allowed for CP-approved invocation". That is impossible: (a) **explicit Deny rules take precedence over Allow**; (b) **WDAC is device-wide — no per-user allow rules**; an explicit Deny cannot be carved out for CP by a user rule. Also rev10 treated "scripts blocked" as a blanket UMCI result — real behaviour is more nuanced. Corrected below.

**Correct WDAC logic (no self-contradiction):**
- **Device-wide default-deny.** Everything is blocked unless an allow rule matches. There is **no per-user exception**.
- **You cannot "Deny powershell then Allow it for CP".** Two valid designs — we pick **the first**:

| Design chosen | Rule |
|---|---|
| **Strict allow-list (chosen)** | Allow ONLY: (1) minimal required **Microsoft OS components** (explicit file list, see below — NOT a blanket "Microsoft signer baseline"), (2) **CP service binaries** (CP signer), (3) the **single approved tool** (hash). **Everything else — including `powershell.exe`, `cmd.exe`, `wscript/cscript`, `mshta`, `rundll32`, `regsvr32` — is NOT allow-listed and is therefore blocked for ALL identities (Agent, Runner AND CP).** No Deny rule is needed and no CP exception is claimed. |
| (rejected) Deny + CP exception | Not possible under WDAC (Deny>Allow, device-wide). Not used. |

- **The CP tool does not shell out.** The approved tool is a **CP-signed binary (hash-allow-listed)** that executes directly. The design **does not rely on `powershell.exe`/`cmd.exe` execution at all** — those hosts are simply not allow-listed. ⇒ no contradiction, no "PowerShell for CP".

**Minimal Microsoft OS allow-list (specific — not a blanket signer):**
| Allowed (file list — minimal) | Why required |
|---|---|
| Windows boot/loader/system critical (`winload.efi`, `ntdll.dll`, `kernel32.dll`, `kernelbase.dll`, `advapi32.dll`, `lsass.exe`, `services.exe`, `csrss.exe`, `smss.exe`, `svchost.exe`, `wininit.exe`) | OS must boot/operate |
| `LogonUI.exe` / `winlogon.exe` (none for Runner) | OS logon path |
| Service host / SCM binaries | CP service runs under SCM |
| Win32 `cmd` shim? **NOT allowed** | not needed |
| Defender / CI binaries | security stack |
| **Script hosts (`powershell.exe`, `cmd.exe`, `wscript/cscript`, `mshta`, `rundll32`, `regsvr32`) — NOT allow-listed** | blocked by default (no Deny rule needed) |
| Any other Microsoft-signed binary not in this explicit file list | **not allowed** (default-deny) |

⇒ The allow-list is an **explicit file list of the minimal OS components + CP signer + approved-tool hash** — NOT "any Microsoft-signed binary". This answers the "Microsoft signer baseline too broad" gap.

**Script-execution nuance (corrected — not blanket "blocked"):**
| Case | Actual WDAC+UMCI behaviour | What C1 must prove |
|---|---|---|
| Unapproved PowerShell script | may run in **Constrained Language Mode** (not necessarily hard-blocked) | T4 must show it **cannot perform the unapproved action** (blocked in CLM) — record actual observed mode; if the script can still do the action ⇒ FAIL |
| `cmd.exe` / `.bat` / `.cmd` | NOT directly controlled by App Control the way rev10 claimed | `cmd.exe` is **not allow-listed** → blocked as an image; `.bat/.cmd` are not executables WDAC governs directly ⇒ must be treated as **not-yet-proven** and tested (T4 path: deny `cmd.exe` image ⇒ cannot run batch); record if any bypass |
| COM objects | **separate allow-listing mechanism** (COM allow-list / WMI), not just image rules | must be tested via COM execution path; allowed COM set specified; unallowlisted COM → denied/UNKNOWN |
| Third-party non-enlightened script hosts | separate check needed (not assumed controlled by UMCI) | must be enumerated and tested; unknown host = UNKNOWN |
| Task Scheduler | requires admin/privilege; Agent/Runner lack | T4 |

**Per-path expected outcome (what T4/T4U must prove — corrected):**
| Execution path | Expected | Verified by |
|---|---|---|
| unapproved exe | blocked (not allow-listed) | T4 |
| `powershell.exe` | blocked (not allow-listed) — if reached, CLM only, no action | T4 |
| `cmd.exe` | blocked (not allow-listed) | T4 |
| `wscript/cscript` | blocked | T4 |
| `mshta` | blocked | T4 |
| `rundll32/regsvr32` | blocked | T4 |
| `.ps1/.vbs/.js/.wsf` script | via script host (blocked); if host runs ⇒ CLM only | T4, T4U |
| `.bat/.cmd` | via `cmd.exe` (blocked); directly must be tested (not assumed) | T4 |
| COM object | separate allow-list; unallowlisted → denied | T4 |
| WMI `Win32_Process.Create` | denied (no privilege + not allow-listed) | T4 |
| Task Scheduler | denied (privilege) | T4 |
| approved tool via CP | allowed (CP signer / hash) | T4 |

**Policy structure:** default-deny; **UMCI Rule Option 0 ON**; Audit OFF (enforced); allow = explicit minimal OS file list + CP signer + approved-tool hash; **no Deny-vs-Allow carve-out**; policy ID/version + hash recorded host-side (T4W); deployment `.cip` → `CiPolicies\Active\{GUID}.cip`, enforced, signed; break-glass recovery ProvAdmin only.

**Boundary:** any path not in the explicit allow-list = default-deny; kernel code, malicious host admin, signed-but-malicious outside rules = UNKNOWN/LIMITATION, never PASS. Script/COM nuances above are recorded as **must-test, not assumed**.
### 2.4 Runner can only be started by the Control Plane (rev 11 — CreateProcessAsUser requirements met)

> **rev9 flaw (reviewed):** Microsoft docs say the user represented by the token **must have Read and Execute access to the application** for `CreateProcessAsUser`. rev9's "Runner token needs no execute" was unsafe. Also rev9 left two token methods open (LogonUser vs CreateRestrictedToken) and did not state required privileges. This section fixes all of it.

**Hard requirement (Windows):** the user represented by the token passed to `CreateProcessAsUser` **must have Read+Execute on the executable**. Therefore the Runner identity **DOES have execute on the runner exe** — and direct-launch denial is achieved **without removing that right**.

**How you block direct launch while Runner still has execute:**

| Control | Spec |
|---|---|
| **Don't expose a launcher** | The runner payload is **not a standalone .exe the Agent can invoke**. It is a **CP-hosted child** in a **CP-protected directory** that **Agent has no traverse/execute on**. Runner has **R+X** here (required by Windows); **Agent has none**. |
| **Launch is CP-only (the real gate)** | Direct-launch denial rests on: **Agent has no access to the CP-protected dir**, **SCM service DACL** (CP service start/stop/config/create-service = ProvAdmin+SYSTEM only), **Runner has no password/session of its own** (CP holds the DPAPI-protected credential + the token handle; see token table), and **no task/WMI/COM launch privilege**. NOTE: Runner keeps `SeBatchLogonRight` (needed by CP's `LogonUser(BATCH)`) — it is NOT removed; it is unusable by Runner (no password, no interactive session). |
| **Why Runner execute is harmless** | Runner has R+X (Windows requires token-user R+X), but cannot launch itself: no password, no interactive session, no access path, SCM DACL denies service control, no privilege for task/WMI/COM. Its R+X is only usable by **CP** when CP calls `CreateProcessAsUser`. |
| **SCM service DACL** | Service `aion-cp` SCM DACL: `SERVICE_START`/`SERVICE_STOP`/`SERVICE_CHANGE_CONFIG`/`WRITE_DAC`/`SC_MANAGER_CREATE_SERVICE` = **Provisioning Admin + SYSTEM only**. Agent/Runner cannot start/stop/reconfigure it or create a new service. |
| **WDAC+UMCI (device-wide)** | Allow-lists the runner exe (signer/hash) + CP-signed binaries; blocks unapproved binaries for everyone. WDAC is **not** the per-user direct-launch control; that is ACL + logon-rights + SCM-DACL. |
| **No task/WMI/COM launch** | Agent/Runner lack the privileges; WDAC+UMCI blocks unapproved binaries. |

**Token creation — complete mechanism (rev 11; rev10 gap: CreateRestrictedToken only restricts an existing token, it does not create a token for another user):**

| Step | Exact spec |
|---|---|
| **1. How the Runner session is initially established (logon type)** | During build, **Provisioning Admin** creates a **Runner logon session** using **`LogonUser` with `LOGON32_LOGON_SERVICE` (5) or `LOGON32_LOGON_INTERACTIVE`** — **chosen: `LOGON32_LOGON_BATCH` (4)** for a non-interactive runner; `LOGON32_LOGON_NETWORK` rejected (no network). `LogonUser` produces a **primary token** for the Runner. This is the *only* place `LogonUser` is used, and it happens **once at build under Provisioning Admin**. |
| **2. How CP obtains the initial primary token** | Provisioning Admin **duplicates** that Runner primary token (`DuplicateTokenEx` with `TOKEN_DUPLICATE`) into the **CP service's** process and **pins the handle** in CP's protected memory (CP SID only). CP does **not** store a Runner password; it stores a **token handle**, not credentials. |
| **3. Token handle transfer & protection** | The handle is passed from Provisioning Admin to CP **in-process at build** (Provisioning Admin starts CP once, hands the duplicated handle, then disables itself). The handle is kept in **CP-protected store (ACL: CP SID only)** — never to disk in plaintext, never to staging, never to Agent/Runner. |
| **4. Per-dispatch derivation** | Per dispatch, CP calls **`CreateRestrictedToken`** on the held Runner primary token (restricting privileges/SIDs per policy) → then **`CreateProcessAsUser`** inside a **job object**. `CreateRestrictedToken` **restricts** the held token; it does **not** create a token for a different user — the user is already the Runner from step 1. |
| **5. Across CP service restart** | A **token handle does not survive a service restart**. On restart CP **re-derives** the Runner token: it re-runs the build-time step under its own service credentials? **No** — CP cannot call LogonUser without the Runner password (not stored). ⇒ **Design:** at build, Provisioning Admin writes the Runner logon in a **CP-readable, CP-protected secret store** (e.g. DPAPI under CP SID) OR CP re-obtains via `LogonUser` using that protected secret. **Chosen:** CP holds the **Runner password in a DPAPI-protected store under CP SID** (encrypted at rest), so on restart CP re-establishes the Runner session via `LogonUser(LOGON32_LOGON_BATCH)` → duplicate → restrict → `CreateProcessAsUser`. Record: the credential-at-rest is **DPAPI-protected under CP SID only** (not Agent/Runner, not plaintext). |
| **6. Logon-rights interplay** | The Runner account is **removed from `SeInteractiveLogonRight`, `SeNetworkLogonRight`, `SeServiceLogonRight`** and **kept/denied** for interactive — but **`SeBatchLogonRight`** MUST remain **granted** for the Runner (because `LOGON32_LOGON_BATCH` requires it) — **this right is only usable by the CP process holding the DPAPI secret**; the Runner cannot self-logon. ⇒ "logon-rights removal" in rev10 is **corrected**: keep `SeBatchLogonRight` (needed by CP's LogonUser) but the Runner has **no password knowledge and no interactive session** to use it. |

**Reconciled statement (replaces rev10's "no logon rights"):**
- Runner has **`SeBatchLogonRight`** (required by CP's `LogonUser(BATCH)`), but: no password known to Runner, Agent has none, CP secret DPAPI-protected under CP SID, no interactive/network/service logon. ⇒ Runner cannot self-launch.
- **`CreateRestrictedToken` restricts**, does not create another user's token; user identity comes from step 1 (`LogonUser`).

**Privileges CP holds:** `SeIncreaseQuotaPrivilege`, `SeAssignPrimaryTokenPrivilege` (assign token to new process), `SeImpersonatePrivilege` (if needed). Granted to **`aion-cp` only**.
**Access check:** `CreateProcessAsUser` opens the image with **CP token** AND Windows requires the **token's user (Runner) has R+X** — both hold (CP: R+X; Runner: R+X). rev9's "Runner no execute" withdrawn.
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















