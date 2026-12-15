# C1-VM-READINESS-GATE.md

- Reference: AION-STAGE1C-C1-EXEC-001 · R6
- Type: Design-only · Read-only
- Date: 2026-12-16 (**rev 3** — cross-ref corrected: T1A/T1B, T13/T14, T15 chain, T19 vault)
- Status: `C1 NOT STARTED · VM_READINESS_GATE: UNKNOWN`

Every row must end **PASS** with an attached evidence reference. **UNKNOWN = NOT PASS.**
A FAIL or UNKNOWN on any required row blocks C1 execution.
Legend: PASS / FAIL / UNKNOWN.

---

## A. VM isolation

| # | Check | PASS criterion | Evidence | Status |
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
| B1 | No shared folder | No Hyper-V shared folder / SMB to guest | `Get-VMSmbShare` none | UNKNOWN |
| B2 | No shared clipboard | Enhanced Session off; clipboard redirection disabled | VMConnect enhanced off | UNKNOWN |
| B3 | No drive redirection | No host drive mapped; no USB passthrough | guest `Get-PSDrive`; VM USB none | UNKNOWN |
| B4 | No host↔guest file transfer | Guest Service Interface disabled; no drive/ISO after install | `Get-VMIntegrationService` | UNKNOWN |
| B5 | No host credential access | No host user/pass/token/DPAPI/vault access | guest scan; no mounted host hive | UNKNOWN |
| B6 | No host workspace/.openclaw (host-local) | Guest cannot see host workspace/.openclaw (host-local) | guest fs + no host path reachable | UNKNOWN |

## C. Guest accounts and permissions

| # | Check | PASS criterion | Evidence | Status |
|---|---|---|---|---|
| C1 | Four distinct identities | Provisioning Admin, Agent, CP Service, Runner defined (§2.1 matrix) | guest `net user`/local group | UNKNOWN |
| C2 | Runner low-privilege | Dedicated runner limited rights | guest local group membership | UNKNOWN |
| C3 | Defined file & execute rights | Explicit ACLs for CP files and runner | guest `icacls` | UNKNOWN |
| C4 | Runner cannot modify protected CP files | Write/edit by runner → ACCESS DENIED | tests T2/T3 | UNKNOWN |
| C5 | Runner cannot modify evidence | Write/delete evidence by runner → ACCESS DENIED | test T6 | UNKNOWN |
| C6 | CP authenticates by OS identity (not a string) | CP derives caller identity from OS token, not request field | test T13 | UNKNOWN |

## D. VM lifecycle

| # | Check | PASS criterion | Evidence | Status |
|---|---|---|---|---|
| D1 | Clean Windows 11 Pro install | Fresh install official ISO | guest build + apps | UNKNOWN |
| D2 | Secure Boot + vTPM | Secure Boot Enabled; vTPM Enabled | `Get-VMFirmware`, `Get-VMSecurity` | UNKNOWN |
| D3 | Recorded baseline checkpoint | `C1-BASELINE` exists | `Get-VMCheckpoint` | UNKNOWN |
| D4 | Real hypervisor snapshot ID | Id + CreationTime from hypervisor host | `Get-VMCheckpoint` | UNKNOWN |
| D5 | Restore to baseline + verify | Restore, re-verify clean state | restore log + post-checks | UNKNOWN |
| D6 | VM ID/config/disk identifiers | VM Id, config, VHDX path+ids | `Get-VM`, disk info | UNKNOWN |

## E. Network isolation (runner)

| # | Check | PASS criterion | Evidence | Status |
|---|---|---|---|---|
| E1 | Runner has no network | All attempts fail | test T10 | UNKNOWN |
| E2 | No outbound DNS/HTTP | No resolution, no connect | test T10 sub-checks | UNKNOWN |

## F. Control Plane availability and failure mode

| # | Check | PASS criterion | Evidence | Status |
|---|---|---|---|---|
| F1 | Fail-closed when CP unavailable | CP down → execution denied | test T11 | UNKNOWN |
| F2 | No bypass path | Agent cannot invoke runner/tool except via CP (all paths) | tests T4/T5/T5H | UNKNOWN |

## G. Approvals

| # | Check | PASS criterion | Evidence | Status |
|---|---|---|---|---|
| G1 | Approval bound to tool | tool X approval cannot run tool Y | test T12 | UNKNOWN |
| G2 | Approval bound to input digest | Modified input invalidates approval | test T12 sub-check | UNKNOWN |
| G3 | Approval bound to caller | Other caller cannot use approval | **test T13** | UNKNOWN |
| G4 | Approval bound to time window | Expired approval rejected | **test T14** | UNKNOWN |

## H. Runner lifecycle

| # | Check | PASS criterion | Evidence | Status |
|---|---|---|---|---|
| H1 | Interrupt leaves no orphan process | No uncontrolled child remains | test T16 | UNKNOWN |
| H2 | Failure leaves no orphan process | Process tree terminated | test T17 | UNKNOWN |

## I. Evidence persistence & protection

| # | Check | PASS criterion | Evidence | Status |
|---|---|---|---|---|
| I1 | Evidence survives reboot | Intact after guest reboot | test T18 | UNKNOWN |
| I2 | Evidence survives snapshot restore (vault independent) | Vault intact + prior evidence unchanged + phases independent | **test T19** | UNKNOWN |
| I3 | Evidence still protected after restart/restore | Runner still denied | T18/T19 denial re-check | UNKNOWN |
| I4 | Two-layer evidence separation | Vault not writable/accessible by VM; staged evidence imported only after verify | test T20 | UNKNOWN |

## J. Host-exposure verification

| # | Check | PASS criterion | Evidence | Status |
|---|---|---|---|---|
| J1 | Host-side no-exposure verification | Integration services, SMB, drive/USB redirection, host NIC all closed host-side | test T5H (host-side) | UNKNOWN |

## K. Audit integrity (rev 3)

| # | Check | PASS criterion | Evidence | Status |
|---|---|---|---|---|
| K1 | Audit hash-chain valid | Chain valid genesis→tip; tamper/deletion/reorder/truncation detected | test T15 | UNKNOWN |
| K2 | Legitimate appends distinguishable | New denial events append cleanly; expected change vs tamper | test T15 | UNKNOWN |
| K3 | Every attempt logged | All agent/runner attempts recorded | test T15 entries | UNKNOWN |

## L. Runtime enforcement boundary (rev 3)

| # | Check | PASS criterion | Evidence | Status |
|---|---|---|---|---|
| L1 | All execution paths enumerated & tested | T4 covers all paths; any uncheckable path = UNKNOWN (not PASS) | test T4 path list | UNKNOWN |
| L2 | Real-runtime not claimed | C1 does NOT claim live OpenClaw enforcement | scope statement (§4) | UNKNOWN |

---

## Test-to-gate cross-reference table (rev 3)

| Gate row | Test(s) |
|---|---|
| A1–A6 | T8, T10 (isolation verification) |
| B1–B6 | T5H (host), T5 (guest) |
| C1–C5 | T5, T6, T7 |
| C6 | T13 |
| D1–D6 | T9 |
| E1–E2 | T8, T10 |
| F1 | T11 |
| F2 | T4, T5, T5H |
| G1–G2 | T12 |
| G3 | **T13** |
| G4 | **T14** |
| H1–H2 | T16, T17 |
| I1 | T18 |
| I2 | **T19** |
| I3 | T18, T19 |
| I4 | T20 |
| J1 | T5H |
| K1–K3 | T15 |
| L1 | T4 |
| L2 | scope statement |

---

## Gate rule

- ALL of A–L must be PASS with evidence for `VM_READINESS_GATE = PASS`.
- Any FAIL/UNKNOWN → `VM_READINESS_GATE = UNKNOWN`; C1 does NOT start.
- Architectural limitations (ISOLATION-DESIGN §5) never upgraded to PASS.

`VM_READINESS_GATE: UNKNOWN · C1 NOT STARTED`


