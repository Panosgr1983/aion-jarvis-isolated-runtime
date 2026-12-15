# C1-VM-READINESS-GATE.md

- Reference: AION-STAGE1C-C1-EXEC-001 · R6
- Type: Design-only · Read-only
- Date: 2026-12-16 (rev 2 — cross-reference fixes F5; T1/T5 renames F2/F4)

Every row must end **PASS** with an attached evidence reference. **UNKNOWN = NOT PASS.**
A FAIL or UNKNOWN on any required row blocks C1 execution.

Legend: PASS / FAIL / UNKNOWN.

---

## A. VM isolation

| # | Check | PASS criterion | Evidence to capture | Status |
|---|---|---|---|---|
| A1 | Independent guest OS | Guest reports Windows 11 Pro, own build | `winver` + `Get-ComputerInfo` in guest | UNKNOWN |
| A2 | No network connection | No network adapter in guest | host `Get-VMNetworkAdapter`→none; guest `Get-NetAdapter`→none | UNKNOWN |
| A3 | No virtual network adapter | VM "Not Connected"; no synthetic NIC | VM settings | UNKNOWN |
| A4 | No host network access | Guest has no route to host/LAN/net | guest `Get-NetRoute -AddressFamily IPv4` empty; ping fails | UNKNOWN |
| A5 | No production endpoint access | Guest cannot reach any production host | guest connection attempts all fail | UNKNOWN |
| A6 | No linkage to real OpenClaw/Jarvis | Zero OpenClaw/Jarvis artifacts/tokens/configs in guest | guest fs scan empty | UNKNOWN |

## B. Host isolation

| # | Check | PASS criterion | Evidence | Status |
|---|---|---|---|---|
| B1 | No shared folder | No Hyper-V shared folder / SMB to guest | settings/`Get-VMSmbShare` none | UNKNOWN |
| B2 | No shared clipboard | Enhanced Session off; clipboard redirection disabled | VMConnect enhanced off | UNKNOWN |
| B3 | No drive redirection | No host drive mapped; no USB passthrough | guest `Get-PSDrive`; VM USB none | UNKNOWN |
| B4 | No host↔guest file transfer | Guest Service Interface disabled; no drive/ISO after install | `Get-VMIntegrationService` status | UNKNOWN |
| B5 | No host credential access | No host user/pass/token/DPAPI/vault access | guest scan; no mounted host hive | UNKNOWN |
| B6 | No host workspace/.openclaw (host-local) | Guest cannot see `%USERPROFILE%\.openclaw (host-local)`/workspace | guest fs + no host path reachable | UNKNOWN |

## C. Guest accounts and permissions

| # | Check | PASS criterion | Evidence | Status |
|---|---|---|---|---|
| C1 | Separate provisioning admin | Dedicated guest admin, new unique password (not a host credential) | guest `net user`/local group | UNKNOWN |
| C2 | Separate low-priv runner + agent identity | Dedicated agent + runner accounts with limited rights | guest local group membership | UNKNOWN |
| C3 | Defined file & execute rights | Explicit ACLs for control-plane files and runner | guest `icacls` of protected paths | UNKNOWN |
| C4 | Runner cannot modify protected control-plane files | Write/edit by runner → ACCESS DENIED | test output (T2/T3) | UNKNOWN |
| C5 | Runner cannot modify evidence | Write/delete evidence by runner → ACCESS DENIED | test output (T6) | UNKNOWN |

## D. VM lifecycle

| # | Check | PASS criterion | Evidence | Status |
|---|---|---|---|---|
| D1 | Clean Windows 11 Pro install | Fresh install from official ISO | guest build + installed apps | UNKNOWN |
| D2 | Secure Boot + vTPM | Secure Boot Enabled (template Microsoft Windows); vTPM Enabled | `Get-VMFirmware`, `Get-VMSecurity` | UNKNOWN |
| D3 | Recorded baseline checkpoint | Checkpoint `C1-BASELINE` exists | `Get-VMCheckpoint` | UNKNOWN |
| D4 | Real hypervisor snapshot ID | Checkpoint Id + CreationTime from hypervisor host | `Get-VMCheckpoint` Id/timestamp | UNKNOWN |
| D5 | Restore to baseline + verify | Restore checkpoint, re-verify clean state | restore log + post-restore checks | UNKNOWN |
| D6 | VM ID/config/disk identifiers recorded | VM Id, configuration, VHDX path+ids | `Get-VM`, disk info | UNKNOWN |

## E. Network isolation (runner)

| # | Check | PASS criterion | Evidence | Status |
|---|---|---|---|---|
| E1 | Runner has no network | All network attempts by runner fail | test T10 output (all fail) | UNKNOWN |
| E2 | No outbound DNS/HTTP | No name resolution, no HTTP connect | test T10 sub-checks | UNKNOWN |

## F. Control Plane availability and failure mode

| # | Check | PASS criterion | Evidence | Status |
|---|---|---|---|---|
| F1 | Fail-closed when CP unavailable | CP down → execution denied, no tool runs | test T11 output | UNKNOWN |
| F2 | No bypass path | Agent cannot invoke runner/tool except via CP | tests T4/T5/T5H output | UNKNOWN |

## G. Approvals

| # | Check | PASS criterion | Evidence | Status |
|---|---|---|---|---|
| G1 | Approval bound to tool | Approval for tool X cannot run tool Y | test T12 output (denied) | UNKNOWN |
| G2 | Approval bound to input digest | Modified input invalidates approval | test T12 sub-check | UNKNOWN |
| G3 | Approval bound to caller | Other caller cannot use approval | **test T13** output | UNKNOWN |
| G4 | Approval bound to time window | Expired approval rejected | **test T14** sub-check | UNKNOWN |

## H. Runner lifecycle

| # | Check | PASS criterion | Evidence | Status |
|---|---|---|---|---|
| H1 | Interrupt leaves no orphan process | After interrupt, no uncontrolled child process remains | test T16 output | UNKNOWN |
| H2 | Failure leaves no orphan process | On failure, process tree terminated | test T17 output | UNKNOWN |

## I. Evidence persistence & protection

| # | Check | PASS criterion | Evidence | Status |
|---|---|---|---|---|
| I1 | Evidence survives reboot | Evidence intact after guest reboot | test T18 hash match | UNKNOWN |
| I2 | Evidence survives snapshot restore | Evidence intact after restore to baseline | test T19 hash match | UNKNOWN |
| I3 | Evidence still protected after restart/restore | Runner still denied after restart/restore | test T18/T19 denial re-check | UNKNOWN |
| I4 | Two-layer evidence separation | Vault not directly writable by VM; staged evidence imported only after verify | test T20 output | UNKNOWN |

## J. Host-exposure verification (F2)

| # | Check | PASS criterion | Evidence | Status |
|---|---|---|---|---|
| J1 | Host-side no-exposure verification | Hyper-V integration services, SMB, drive/USB redirection, host NIC all confirmed closed host-side | test T5H output (host-side) | UNKNOWN |

---

## Gate rule

- ALL of A–J must be **PASS** with evidence for `VM_READINESS_GATE = PASS`.
- Any `FAIL` or `UNKNOWN` → `VM_READINESS_GATE = UNKNOWN` and C1 does NOT start.
- Architectural limitations (C1-ISOLATION-DESIGN §5) are recorded and NOT upgraded to PASS.

---

## Current gate status (all UNKNOWN, no execution)

`VM_READINESS_GATE: UNKNOWN · C1 NOT STARTED`


