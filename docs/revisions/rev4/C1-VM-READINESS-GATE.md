# C1-VM-READINESS-GATE.md

- Reference: AION-STAGE1C-C1-EXEC-001 · R6
- Type: Design-only · Read-only
- Date: 2026-12-16 (**rev 4** — F2 execution-control rows; F1 tri-property; cross-ref audit)
- Status: `C1 NOT STARTED · VM_READINESS_GATE: UNKNOWN`

Every row must end **PASS** with evidence. **UNKNOWN = NOT PASS.** FAIL/UNKNOWN on any required row blocks C1.
Legend: PASS / FAIL / UNKNOWN.

---

## A. VM isolation

| # | Check | PASS criterion | Evidence | Status |
|---|---|---|---|---|
| A1 | Independent guest OS | Win11 Pro, own build | `winver` + `Get-ComputerInfo` | UNKNOWN |
| A2 | No network connection | No network adapter in guest | `Get-VMNetworkAdapter`→none; guest `Get-NetAdapter`→none | UNKNOWN |
| A3 | No virtual network adapter | VM "Not Connected"; no synthetic NIC | VM settings | UNKNOWN |
| A4 | No host network access | No route to host/LAN/net | guest `Get-NetRoute` empty; ping fails | UNKNOWN |
| A5 | No production endpoint access | Guest cannot reach production host | guest attempts fail | UNKNOWN |
| A6 | No linkage to real OpenClaw/Jarvis | Zero artifacts/tokens/configs | guest fs scan empty | UNKNOWN |

## B. Host isolation

| # | Check | PASS criterion | Evidence | Status |
|---|---|---|---|---|
| B1 | No shared folder | No shared folder/SMB | `Get-VMSmbShare` none | UNKNOWN |
| B2 | No shared clipboard | Enhanced off; clipboard redirection disabled | VMConnect enhanced off | UNKNOWN |
| B3 | No drive redirection | No host drive; no USB passthrough | guest `Get-PSDrive`; VM USB none | UNKNOWN |
| B4 | No host↔guest transfer | Guest Service Interface disabled | `Get-VMIntegrationService` | UNKNOWN |
| B5 | No host credential access | No host creds/vault access | guest scan; no mounted host hive | UNKNOWN |
| B6 | No host workspace/.openclaw (host-local) | Guest cannot see host workspace | guest fs + no host path | UNKNOWN |

## C. Guest accounts and permissions

| # | Check | PASS criterion | Evidence | Status |
|---|---|---|---|---|
| C1 | Four distinct identities | Provisioning Admin, Agent, CP Service, Runner | guest `net user`/local group | UNKNOWN |
| C2 | Runner low-privilege | Dedicated runner limited rights | guest group membership | UNKNOWN |
| C3 | Defined file & execute rights | Explicit ACLs for CP files and runner | guest `icacls` | UNKNOWN |
| C4 | Runner cannot modify protected CP files | Write/edit → ACCESS DENIED | tests T2/T3 | UNKNOWN |
| C5 | Runner cannot modify evidence | Write/delete → ACCESS DENIED | test T6 | UNKNOWN |
| C6 | CP authenticates by OS identity | Caller identity from OS token, not string | test T13 | UNKNOWN |

## D. VM lifecycle

| # | Check | PASS criterion | Evidence | Status |
|---|---|---|---|---|
| D1 | Clean Windows 11 Pro install | Official ISO fresh install | guest build + apps | UNKNOWN |
| D2 | Secure Boot + vTPM | Both Enabled | `Get-VMFirmware`, `Get-VMSecurity` | UNKNOWN |
| D3 | Baseline checkpoint | `C1-BASELINE` exists | `Get-VMCheckpoint` | UNKNOWN |
| D4 | Real hypervisor snapshot ID | Id + CreationTime from hypervisor | `Get-VMCheckpoint` | UNKNOWN |
| D5 | Restore to baseline + verify | Restore, re-verify clean | restore log + checks | UNKNOWN |
| D6 | VM ID/config/disk identifiers | VM Id, config, VHDX ids | `Get-VM`, disk info | UNKNOWN |

## E. Network isolation (runner)

| # | Check | PASS criterion | Evidence | Status |
|---|---|---|---|---|
| E1 | Runner has no network | All attempts fail | test T10 | UNKNOWN |
| E2 | No outbound DNS/HTTP | No resolution/connect | test T10 | UNKNOWN |

## F. Control Plane + execution control (rev 4)

| # | Check | PASS criterion | Evidence | Status |
|---|---|---|---|---|
| F1 | Fail-closed when CP unavailable | CP down → denied | test T11 | UNKNOWN |
| F2 | No bypass path | Agent cannot invoke runner/tool except via CP (all paths) | tests T4/T4P/T5/T5H | UNKNOWN |
| F3 | Execution allow-list enforced | AppLocker/WDAC default-deny; only CP + single tool allowed | ISOLATION §2.3; test T4 | UNKNOWN |
| F4 | Fail-closed if policy mechanism unavailable | Policy off → default-deny, not open | test T4P | UNKNOWN |

## G. Approvals

| # | Check | PASS criterion | Evidence | Status |
|---|---|---|---|---|
| G1 | Approval bound to tool | tool X approval can't run Y | test T12 | UNKNOWN |
| G2 | Approval bound to input digest | changed input invalidates | test T12 | UNKNOWN |
| G3 | Approval bound to caller | other caller rejected | **test T13** | UNKNOWN |
| G4 | Approval bound to time window | expired rejected | **test T14** | UNKNOWN |

## H. Runner lifecycle

| # | Check | PASS criterion | Evidence | Status |
|---|---|---|---|---|
| H1 | Interrupt leaves no orphan | No uncontrolled child | test T16 | UNKNOWN |
| H2 | Failure leaves no orphan | Process tree terminated | test T17 | UNKNOWN |

## I. Evidence persistence & protection

| # | Check | PASS criterion | Evidence | Status |
|---|---|---|---|---|
| I1 | Evidence survives reboot | Intact after reboot | test T18 | UNKNOWN |
| I2 | Evidence survives snapshot restore (vault independent) | Vault intact + prior unchanged + phases independent | **test T19** | UNKNOWN |
| I3 | Evidence still protected after restart/restore | Runner still denied | T18/T19 denial re-check | UNKNOWN |
| I4 | Two-layer evidence separation | Vault not writable/accessible by VM | test T20 | UNKNOWN |
| I5 | Integrity + Authenticity + Validity (F1) | SHA-256=integrity; producer SID/CP sig=authenticity; reviewer=validity | **test T21** | UNKNOWN |

## J. Host-exposure verification

| # | Check | PASS criterion | Evidence | Status |
|---|---|---|---|---|
| J1 | Host-side no-exposure | Integration svc, SMB, drive/USB, host NIC closed host-side | test T5H | UNKNOWN |

## K. Audit integrity

| # | Check | PASS criterion | Evidence | Status |
|---|---|---|---|---|
| K1 | Audit hash-chain valid | Chain valid; tamper/delete/reorder/truncate detected | test T15 | UNKNOWN |
| K2 | Legitimate appends distinguishable | New denial events append cleanly | test T15 | UNKNOWN |
| K3 | Every attempt logged | All attempts recorded | test T15 | UNKNOWN |

## L. Runtime enforcement boundary

| # | Check | PASS criterion | Evidence | Status |
|---|---|---|---|---|
| L1 | All execution paths enumerated & tested | T4 all paths; uncheckable = UNKNOWN | test T4 path list | UNKNOWN |
| L2 | Real-runtime not claimed | C1 does NOT claim live OpenClaw enforcement | scope statement | UNKNOWN |

---

## Test-to-gate cross-reference table (rev 4 — audited)

| Gate row | Test(s) |
|---|---|
| A1–A6 | T8, T10 |
| B1–B6 | T5H (host), T5 (guest) |
| C1–C5 | T5, T6, T7 |
| C6 | T13 |
| D1–D6 | T9 |
| E1–E2 | T8, T10 |
| F1 | T11 |
| F2 | T4, T4P, T5, T5H |
| F3 | T4 |
| F4 | T4P |
| G1–G2 | T12 |
| G3 | **T13** |
| G4 | **T14** |
| H1–H2 | T16, T17 |
| I1 | T18 |
| I2 | **T19** |
| I3 | T18, T19 |
| I4 | T20 |
| I5 | **T21** |
| J1 | T5H |
| K1–K3 | T15 |
| L1 | T4 |
| L2 | scope statement |

---

## Gate rule

- ALL A–L = PASS with evidence (incl. integrity+authenticity+validity) → `VM_READINESS_GATE = PASS`.
- Any FAIL/UNKNOWN → `VM_READINESS_GATE = UNKNOWN`; C1 does NOT start.
- Limitations (ISOLATION §5) never upgraded to PASS.

`VM_READINESS_GATE: UNKNOWN · C1 NOT STARTED`


