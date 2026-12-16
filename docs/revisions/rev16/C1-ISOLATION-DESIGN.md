# C1-ISOLATION-DESIGN.md

- Reference: AION-STAGE1C-C1-EXEC-001 · R6
- Type: Design-only · Read-only · **No host changes**
- Date: 2026-12-16 (**rev 16**)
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
  │  - vault recovery key: host-only          │  import    │ CP owns registry/policy/approval/audit    │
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
- By default WDAC constrains **kernel-mode** binaries only. To control **user-mode executables and script hosts** (PowerShell, CMD, WSH, mshta, third-party interpreters), the policy MUST enable **UMCI = Rule Option `Enabled:UMCI` (option 0)**. **COM activation is NOT controlled by image rules** (separate COM allow-list - T4D); **WMI process creation** and **Task Scheduler** are **Windows permission boundaries**, not UMCI (T4E/T4F). Each mechanism is proven by its own test; no generic "UMCI covers it" claim (rev 15 - see 2.3.2).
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
| Tests | **T4A-T4G per mechanism, each PASS by its own layer** (2.3.2), **T4H = LIMITATION (never PASS)**, **T4I** (minimal OS inventory), **T4U** (UMCI rule option active), **T4W** (policy-active + removal detected=FAIL), **T4R** (runner only via CP, 2.4). A blanket "all user+kernel paths blocked" is **not** claimed. |
| UNKNOWN paths | Any path not covered by a verifiable WDAC+UMCI rule = **UNKNOWN**. Kernel-mode code, malicious host admin, signed-but-malicious outside rules = LIMITATION. WDAC/UMCI availability & edition support verified at build time (not assumed). |

**Explicit boundary statement:** coverage is claimed ONLY for paths a **WDAC + UMCI** allow rule verifiably covers. Enforcement (kernel blocks) and detection (policy-removal = FAIL) are distinct.

### 2.3.1 WDAC policy design — two explicit alternatives (rev 12)

> rev10 had a contradiction (Allow Microsoft signer + Deny PowerShell + "PowerShell allowed for CP"). rev11 tried a "strict allow-list" but left the **script-host / interpreter nuance** untreated (non-enlightened hosts are NOT directly controlled by App Control; unapproved PS may run in Constrained Language Mode; `cmd/.bat` and COM are not simply "WDAC-blocked"). rev12 offers **two clearly separated, internally consistent alternatives** and a **classification of what is actually WDAC-blocked vs host-restricted vs not-controlled**. The policy is **device-wide**; there is **no per-user WDAC rule** and we never claim one.

**Rule precedence (WDAC, device-wide):** explicit **Deny rules always win over Allow**; Allow rules are global (not per-user). A device-wide Deny can **never** be overridden by a CP-specific user exception. Both alternatives below respect this.

---

#### Alternative A — **no script host allowed at all (including CP)** (RECOMMENDED for C1)

| Item | Spec |
|---|---|
| Allowed binaries | (1) explicit **minimal OS file list** (boot/loader: `winload.efi`, `ntdll.dll`, `kernel32.dll`, `kernelbase.dll`, `advapi32.dll`, `lsass.exe`, `services.exe`, `csrss.exe`, `smss.exe`, `svchost.exe`, `wininit.exe`; CI/Defender binaries); (2) **CP service binaries** (CP signer); (3) the **single approved tool** (**hash** rule). |
| **NOT allowed (no rule — default-deny)** | `powershell.exe`, `pwsh.exe`, `cmd.exe`, `wscript.exe`, `cscript.exe`, `mshta.exe`, `msxml*` (as executor), `rundll32.exe`, `regsvr32.exe`, any third-party interpreter/script host. |
| Deny rules | **None needed** (not allow-listed ⇒ blocked). No Deny+Allow contradiction. |
| CP invocation | CP does **not** shell out. The approved tool is a **CP-signed binary** (hash-allow-listed) executed directly — PowerShell is not used by CP. |
| Enforcement mechanism for "CP-only" | **Nothing per-user**; CP is the only principal with access to the CP-protected tool dir + the only binary that is allow-listed besides OS. |
| Negative tests | **T4** for Agent/Runner/**and CP** attempting each not-allowed host → blocked; **T4U** UMCI on; **T4W** policy-active/removal=FAIL. |

---

#### Alternative B — **narrow PowerShell allowed, CP-only boundary enforced by a SEPARATE mechanism** (NOT recommended for C1)

| Item | Spec |
|---|---|
| Allowed binaries | same OS minimal list + **`powershell.exe`/`pwsh.exe` (by Microsoft signer)** + CP signer + approved-tool hash. |
| Deny rules | none for PowerShell (it is allowed). Deny for the other hosts (`cmd`, `wscript/cscript`, `mshta`, `rundll32`, `regsvr32`, 3rd-party). |
| Rule precedence | Deny>Allow for the denied hosts; PowerShell allowed device-wide. |
| **CP-only boundary** | PowerShell is **device-wide allowed** ⇒ "CP-only" must come from a **separate mechanism, NOT WDAC**: the **app control + a per-user OS boundary** — e.g. **AppLocker (different policy engine, per-user rules)** *no* — not used; instead: **ACL on the script path + logon-rights + a broker** → any PowerShell launched by Agent/Runner is **allowed by WDAC but must be prevented from doing the action by a separate permission boundary** (script path ACL + a restricted token/CLM + no privilege). This is **more complex and weaker** (PowerShell runs, must contain it). |
| Negative tests | T4 proves that even though PowerShell binary runs (device-wide allowed), the **action** is denied by the separate boundary; T4U; T4W. |
| Honest limit | Alternative B relies on a separate boundary to contain PowerShell — harder to prove; **design does not claim WDAC blocks it**. |

**Design choice for C1: Alternative A.** No PowerShell is allowed at all; the CP tool is a CP-signed binary. This avoids the whole "per-user exception" impossibility.

### 2.3.3 Minimal OS dependency inventory — tested policy (rev 16)

> rev12 listed ~12 executables — **not proof** the Windows 11 guest can boot, run its services, and run the CP. A real Windows needs drivers, DLLs, service binaries, catalog-signed components. This is a **tested inventory requirement**, not a hand-written list.

**Principle:** the minimal allow policy is **derived empirically** (not guessed) and must be **proven to boot + run CP + run the approved tool**.

**Inventory method (the test produces the list):**
1. Start from a **WDAC audit-mode baseline** on a fresh Win11 Pro guest (audit logs every image that would be blocked).
2. Boot, log in, start CP service, run the approved tool, run the C1 test suite → collect the **Code Integrity audit log** of every executed image.
3. Build the **minimal allow list** = **only** the images actually exercised in the audit run, with an **explicit rule level per category** (rev 15 - see rule-level table below) + CP signer + approved-tool hash. A bare Microsoft-signer rule is **forbidden** (it would allow unrelated Microsoft-signed executables).
4. Re-deploy in **enforced** mode and re-run the full boot + CP + tool sequence.
5. **PASS** = enforced policy boots the OS, CP starts, approved tool runs, and no required image is blocked. **FAIL** = anything needed is blocked; expand list to the observed-minimal and re-test.

**What the inventory must cover (categories — the audit log supplies the exact files):**
| Category | Examples (illustrative) | Why |
|---|---|---|
| Boot and kernel components | winload.efi, ntdll, kernel32, kernelbase, advapi32 | OS boot |
| Core Windows user-mode components | smss, csrss, wininit, services, lsass, svchost | Windows services |
| Required services and service dependencies | SCM binaries | CP must start |
| DLL and catalog-signed dependencies | Windows catalogs | many OS files are catalog-signed |
| Code Integrity and Defender dependencies | CI/Defender binaries | integrity |
| CP service dependencies | CP runtime DLLs/binaries | CP runtime |
| Approved tool dependencies | tool runtime DLLs | tool execution |

**Explicitly excluded (must stay out):** script hosts (powershell/pwsh/cmd/wscript/cscript/mshta), rundll32/regsvr32, any interpreter; anything not observed in the boot+CP+tool run.

**Recorded as a TEST, not a claim:** the inventory is **T4I** (new) — "minimal OS allow-list proven to boot + run CP + run tool in enforced mode". Until T4I passes, Alternative A's OS list is **unproven (UNKNOWN)**.



**WDAC rule level per category (rev 15 - scope-limited; no blanket signer rule):**
| Category | Rule level | Scope |
|---|---|---|
| Boot / kernel | **hash** (default) | exact file, exact version |
| Core Windows user-mode | **hash** (default) | exact file, exact version |
| Required services | **hash** (default) | exact file, exact version |
| DLL / catalog-signed deps | **hash** (default); FilePublisher only where an update mechanism makes hash-bound rules unworkable | FilePublisher = **issuer + product name + MinimumVersion**, never bare |
| CI / Defender binaries | FilePublisher (issuer + product + MinimumVersion) | version-bounded; update re-audit per T4I |
| CP service deps | **hash** (default) | exact file |
| Approved tool deps | **hash** (default) | exact file |

**Rule-level rules:** (1) **hash is the default** for every observed file; (2) **FilePublisher** is allowed only with **issuer + product attribution + MinimumVersion** (never a bare Publisher=Microsoft signer rule that admits arbitrary Microsoft-signed binaries); (3) any signer-only fallback is a declared **LIMITATION** (never PASS) and must be justified per file; (4) **observed-only** means the allow list contains **only** files observed in the audit run - not a category or signer wildcard; (5) the rule level actually used per category is recorded in T4I evidence.

**Limitation:** the inventory is **per-build** (Windows build/updates change binaries/signers); re-derived by T4I on the actual guest build, not reused blindly.


---

### 2.3.2 Script / interpreter / COM enforcement — what is actually true (rev 12)

> rev10 wrongly labelled every script/COM/WMI path as "WDAC-blocked". The real behaviour is layered. Each row states the **actual enforcement layer** (Microsoft App Control behaviour).

| Execution vector | Actual behaviour with Alternative A | Enforcement layer |
|---|---|---|
| `powershell.exe` / `pwsh.exe` | **blocked** (not allow-listed; UMCI) | WDAC+UMCI (image block) |
| PowerShell **script** (`.ps1`) | host blocked ⇒ cannot run; **if** a host did run, unapproved script would be **Constrained Language Mode**, not necessarily hard-blocked | WDAC image block + (host) UMCI script enforcement / CLM |
| `cmd.exe` | **blocked** (not allow-listed) | WDAC+UMCI (image block) |
| `.bat` / `.cmd` | runs via `cmd.exe` → **blocked because cmd.exe blocked**; **`.bat/.cmd` themselves are NOT executables WDAC controls directly** | indirect (host blocked); must-test — not claimed WDAC-blocked directly |
| `wscript.exe`/`cscript.exe` (WSH) | **blocked** (not allow-listed) | WDAC+UMCI image block |
| `mshta.exe` / MSXML as executor | **blocked** (not allow-listed) | WDAC+UMCI image block |
| **COM objects** (e.g. via a host) | **separate mechanism**: COM allow-listing is **not** image-rule; an unallowlisted COM object may still be reachable if a host exists → **must-test; recorded as separate** | COM allow-list / not covered by image rules alone |
| **WMI `Win32_Process.Create`** | requires privileges Agent/Runner lack + target binary not allow-listed | permission boundary + WDAC |
| **Task Scheduler** | requires admin/privilege; Agent/Runner lack | Windows permission boundary |
| **third-party interpreters / non-enlightened script hosts** (python, node, AutoHotkey, …) | **Microsoft: App Control does NOT directly control every non-enlightened script host**. A third-party host that is **not allow-listed** is blocked as an image; if it were allow-listed it would run unmanaged. | WDAC image block (because not allow-listed) — **NOT "UMCI controls it"** |
| **dynamic code / loaded modules** (`.dll` load, reflectively loaded code) | module loading is governed by WDAC (CI); **dynamic/reflective code** is a known hard limit | WDAC CI (modules) + **LIMITATION** for pure dynamic code (recorded, not PASS) |
| `rundll32` / `regsvr32` | **blocked** (not allow-listed) | WDAC+UMCI image block |

**Classification legend (used in the table):** WDAC-blocked · script restricted to CLM · enforced by a **separate Windows permission boundary** · **not controlled / not yet verified (= UNKNOWN)**.
We do **not** label a script/COM/WMI path "WDAC-blocked" without the mechanism that actually blocks it.

**Boundary:** any path not in the explicit allow-list = default-deny (image). Kernel code, malicious host admin, signed-but-malicious outside rules, pure dynamic/reflective code = **UNKNOWN / LIMITATION**, never PASS.
### 2.4 Runner can only be started by the Control Plane (rev 16 — pipe ACL + explicit token access mask)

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

**Token creation — full lifecycle with concrete handoff (rev 16; API-correct handoff + IPC pipe ACL + access mask):**

`CreateRestrictedToken` **only restricts an existing token** — it does not create a token for a different user. The Runner identity must exist first. A **Windows handle does not cross processes automatically** — the rev12 "handoff to CP" is now a concrete, implementable mechanism.

| Lifecycle stage | Exact spec |
|---|---|
| **L1 — Original Runner session (logon type)** | Build (Provisioning Admin, once): `LogonUser(user, domain, password, LOGON32_LOGON_BATCH (4), LOGON32_PROVIDER_DEFAULT)` → returns a **primary token** for the Runner. Chosen logon type **LOGON32_LOGON_BATCH (4)** (non-interactive, no desktop). Requires `SeBatchLogonRight` for Runner (must be granted). |
| **L2 — Who owns the initial handle** | **Provisioning Admin creates and owns** the initial Runner primary token handle (from L1). Not CP yet. |
| **L3 - Handoff to CP (CONCRETE mechanism, API-correct - rev 16)** | **Chosen: duplicate the token handle into the CP process, then transfer the handle *value* over an authenticated IPC channel.** Provisioning Admin: (a) starts the CP service; (b) `OpenProcess(PROCESS_DUP_HANDLE, CP pid)`; (c) `DuplicateHandle(hSourceProcess=ProvAdmin, hSourceHandle=Runner token handle, hTargetProcess=CP process handle, lpTargetHandle=<out>, dwDesiredAccess=<explicit token access mask, see L6b>, bInheritHandle=FALSE, dwOptions=0)` - copies the *existing* token handle into the CP process handle table. **`DuplicateHandle` has no `TokenType` parameter** and does not create a primary/secondary token; where the design needs a *primary* token it calls **`DuplicateTokenEx(hToken, access, NULL, SecurityImpersonation, TokenPrimary, &hNewToken)`**. (d) **IPC step (rev 16 - pipe design exact):** the duplicated handle **value** is valid **only inside the CP process** (Microsoft: the new handle value is valid in the target process context); ProvAdmin therefore sends that value to CP over a **named pipe owned and hosted by the CP service** (`\\.\pipe\aion-cp-token-handoff`, server = CP service SID). **Pipe DACL (exact):** the SDDL grants the CP service SID full control (PIPE_ALL) and **one additional ACE: AION-ProvAdmin = FILE_GENERIC_WRITE + SYNCHRONIZE (write/connect only)** - so ProvAdmin can connect and write the handle value but cannot read or reconfigure; **no other principal has any access** (no Everyone, no Authenticated Users, no Agent, no Runner). **One-shot:** the pipe instance is created for provisioning only, accepts **one** client connection, and is **deleted/disabled before any evidence capture** (a flag in CP config: `provisioning_channel_enabled`; CP refuses to create the pipe unless set, and the T-set verifies the pipe is absent afterwards). **Caller verification:** after connect, CP sets the pipe to impersonation mode (`ImpersonateNamedPipeClient`), reads the impersonation token, and checks the **real client SID == AION-ProvAdmin**; any other SID → close + audit FAIL. Only then CP reads the handle value; (e) CP **validates** the received handle via `GetTokenInformation(h, TokenUser)` (SID must be **AION-Runner**) and `GetTokenInformation(h, TokenType)` (must be `TokenPrimary`); (f) CP **pins** the handle in its CP-protected store (ACL: CP SID only), non-inheritable; (g) ProvAdmin **closes its own initial handle** (no privileged handle stays with Provisioning Admin). |
| **L4 — Alternative handoff (if service-start model used)** | Alternative: CP performs the **logon itself at service start** (`LogonUser(LOGON32_LOGON_BATCH)` using the DPAPI-protected Runner password under CP SID) → obtains a primary token directly **in its own process** — no cross-process handle at all. **Chosen for restart path (L7)**; the DuplicateHandle path (L3) is the one-time build handoff. |
| **L5 - Restricted token per dispatch (required access rights - rev 16)** | Per dispatch CP: `CreateRestrictedToken(pinnedRunnerToken, DISABLE_MAX_PRIVILEGE | LUA_TOKEN, .)` -> `CreateProcessAsUser(restrictedToken, .)` in a **job object**. **Required access rights (Microsoft) - mask defined in L6b:** `CreateRestrictedToken` needs **TOKEN_DUPLICATE** on the source handle; `GetTokenInformation` needs **TOKEN_QUERY**; `CreateProcessAsUser` needs **TOKEN_QUERY | TOKEN_DUPLICATE | TOKEN_ASSIGN_PRIMARY** on the token; the handle is created with exactly `TOKEN_DUPLICATE | TOKEN_QUERY | TOKEN_ASSIGN_PRIMARY` (L6b). **`CreateRestrictedToken` returns a handle with the *same* access rights as the source handle** - so the access set must be preserved along the whole chain (L3 handoff -> L5 dispatch -> L7 restart); no step may drop below the minimum. The concrete access mask used at each step is recorded in T4R evidence (minimum rights only; `TOKEN_ALL_ACCESS` is not a default). |
| **L6 — Privileges (owner exact)** | CP holds `SeIncreaseQuotaPrivilege` + `SeAssignPrimaryTokenPrivilege` (+`SeImpersonatePrivilege` if needed) — `aion-cp` only (never Agent/Runner). |
| **L6b - Token handle access mask (explicit, rev 16)** | The **token handle access mask** (what `DuplicateHandle`/`DuplicateTokenEx` grant and what must be preserved) is the minimum set: **`TOKEN_DUPLICATE \| TOKEN_QUERY \| TOKEN_ASSIGN_PRIMARY`**. Per step: `DuplicateHandle` into CP → `dwDesiredAccess = TOKEN_DUPLICATE \| TOKEN_QUERY \| TOKEN_ASSIGN_PRIMARY` (so CP can both query the token and later duplicate it for `CreateRestrictedToken`); `DuplicateTokenEx(..., TokenPrimary, ...)` → same mask; `GetTokenInformation` (L3e validation) → needs `TOKEN_QUERY` (present); `CreateRestrictedToken` → needs `TOKEN_DUPLICATE` (present); `CreateProcessAsUser` → needs `TOKEN_QUERY \| TOKEN_DUPLICATE \| TOKEN_ASSIGN_PRIMARY` (present). Because `CreateRestrictedToken` returns a handle with the **same access rights as its source**, the L5 restricted handle inherits this mask → the next `CreateProcessAsUser` has all three rights. `TOKEN_ALL_ACCESS` is **not** used at any step. The mask actually requested at each API call is recorded in T4R evidence. |
| **L7 - CP restart** | Handles don't survive restart -> CP re-derives via **L4** (`LogonUser(BATCH)` using DPAPI-protected Runner password under CP SID, IN its own process) -> duplicate in-process (`DuplicateHandle` same-process, or `DuplicateTokenEx(..., TokenPrimary, ...)` when a primary token is required) -> restrict (`CreateRestrictedToken`, needs TOKEN_DUPLICATE) -> `CreateProcessAsUser` (needs TOKEN_QUERY | TOKEN_DUPLICATE | TOKEN_ASSIGN_PRIMARY). Same required access-rights set as L3/L5 - verified at each step. |
| **L8 — Expiry / invalidation / recreation** | Logon tokens have a lifetime; CP treats the pinned token as **re-derivable**. On failure: **fail-closed** (no dispatch, record error, re-provisioning request). Recreation = repeat L1–L3. |
| **L9 — Failure if token unavailable** | No usable Runner token ⇒ **all Runner dispatch denied** (fail-closed, T11 class); never fall back to another identity. |
| **L10 — Interactive session / temp credential?** | **No interactive session**; **no temp credential** except the DPAPI-protected Runner password used by CP to re-establish the batch logon on restart (L7). |
| **L11 — Logon-rights policy** | After provisioning: **`SeBatchLogonRight` GRANTED** (needed by CP LogonUser/L4); `SeInteractiveLogonRight`/`SeNetworkLogonRight`/`SeServiceLogonRight` **REMOVED**. Runner has no password knowledge → cannot self-logon. |
| **L12 — Handle exposure to Agent** | Never: the duplicated handle exists only in CP's handle table (non-inheritable), CP-protected store; Provisioning Admin closed its handle at L3(g); Agent has no `PROCESS_DUP_HANDLE` on CP. |

**Handoff summary (why it is concrete now - rev 16):**
- Provisioning Admin = creates initial token (L1), `DuplicateHandle` into CP (L3c), sends the handle value over the authenticated pipe (L3d - **new in rev 15**), then **closes its own handle** (L3g).
- CP = receives the handle value, validates token identity/type via `GetTokenInformation` (L3e), pins it CP-protected (L3f); on restart re-derives via DPAPI+LogonUser in-process (L7). Required token access rights (TOKEN_DUPLICATE / TOKEN_QUERY / TOKEN_ASSIGN_PRIMARY) preserved along the entire chain (L5).
- No privileged handle left with Provisioning Admin; handle never exposed to Agent.
**Reconciled statement:** Runner keeps `SeBatchLogonRight` (required by CP's LogonUser); unusable by Runner (no password, no session). Direct-launch denial = no Agent access to CP dir + SCM DACL + no password/session + no task/WMI/COM privilege. **Runner has R+X** (Windows requires token-user R+X). rev9's "Runner no execute" withdrawn.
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
| **Execution control** | **WDAC+UMCI(0)** default-deny + runner-only-via-CP (§2.4) | §2.3/2.4, T4A-T4I, T4U, T4W, T4R, gate L1/L3 |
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




















