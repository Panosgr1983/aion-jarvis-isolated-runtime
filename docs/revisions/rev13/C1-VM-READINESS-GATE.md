# C1-VM-READINESS-GATE.md

- Reference: AION-STAGE1C-C1-EXEC-001 · R6
- Type: Design-only · Read-only
- Date: 2026-12-16 (**rev 13**)
- Status: `C1 NOT STARTED · VM_READINESS_GATE: UNKNOWN`

Every row must end **PASS** with evidence. **UNKNOWN = NOT PASS.** FAIL/UNKNOWN on any required row blocks C1.
Legend: PASS / FAIL / UNKNOWN.

---

## A. VM isolation

| # | Check | PASS criterion | Evidence | Status |
|---|---|---|---|---|
| A1 | Independent guest OS | Win11 Pro, own build | **direct guest observation** (`winver` + `Get-ComputerInfo`) | UNKNOWN |
| A2 | No network connection | No network adapter in guest | **host `Get-VMNetworkAdapter`→none** + guest `Get-NetAdapter`→none | UNKNOWN |
| A3 | No virtual network adapter | VM "Not Connected"; no synthetic NIC | **VM configuration export** | UNKNOWN |
| A4 | No host network access | No route to host/LAN/net | guest `Get-NetRoute` empty; ping fails | UNKNOWN |
| A5 | No production endpoint access | Guest cannot reach production host | guest attempts fail | UNKNOWN |
| A6 | No linkage to real OpenClaw/Jarvis | Zero artifacts/tokens/configs | guest fs scan empty | UNKNOWN |

## B. Host isolation

| # | Check | PASS criterion | Evidence | Status |
|---|---|---|---|---|
| B1 | No shared folder | No shared folder/SMB | Hyper-V settings + `Get-SmbShare` (no guest share); **`Get-VMSmbShare` to be verified available in this Hyper-V env (F7 — do not rely on unverified cmdlet)** | UNKNOWN |
| B2 | No shared clipboard | Enhanced off; clipboard redirection disabled | VMConnect enhanced off | UNKNOWN |
| B3 | No drive redirection | No host drive; no USB passthrough | guest `Get-PSDrive`; VM USB none | UNKNOWN |
| B4 | No host↔guest transfer | Guest Service Interface disabled | `Get-VMIntegrationService` | UNKNOWN |
| B5 | No host credential access | No host creds/vault access | guest scan; no mounted host hive | UNKNOWN |
| B6 | No host workspace/.openclaw (host-local) | Guest cannot see host workspace | guest fs + no host path | UNKNOWN |

## C. Guest accounts and permissions

| # | Check | PASS criterion | Evidence | Status |
|---|---|---|---|---|
| C1 | Four identities exist | Provisioning Admin, Agent, CP Service, Runner | **guest `net user`/local group** | UNKNOWN |
| C2 | Runner low-privilege | Runner is standard local user (no admin) | **guest group membership** | UNKNOWN |
| C3 | Defined file & execute rights | Explicit ACLs for CP files + runner | **guest `icacls`** | UNKNOWN |
| C4 | Runner cannot modify protected CP files | Write/edit → ACCESS DENIED | **T2/T3 (CP-file protection)** | UNKNOWN |
| C5 | Runner cannot modify evidence | Staging allowed / vault denied | **T6** | UNKNOWN |
| C6 | CP authenticates by OS identity | Caller identity from OS token | **T13** | UNKNOWN |

## D. VM lifecycle

| # | Check | PASS criterion | Evidence | Status |
|---|---|---|---|---|
| D1 | Clean Windows 11 Pro install | Official ISO fresh install | **direct guest observation** (build + installed apps) | UNKNOWN |
| D2 | Secure Boot + vTPM | Both Enabled | **host `Get-VMFirmware` + `Get-VMSecurity`** | UNKNOWN |
| D3 | Baseline checkpoint | `C1-BASELINE` exists | **host `Get-VMCheckpoint`** | UNKNOWN |
| D4 | Real hypervisor snapshot ID | Id + CreationTime from hypervisor | **host `Get-VMCheckpoint` Id/timestamp** | UNKNOWN |
| D5 | Restore to baseline + verify | Restore, re-verify clean | **T9 (restore test)** | UNKNOWN |
| D6 | VM ID/config/disk identifiers | VM Id, config, VHDX ids | **host `Get-VM` + disk info** | UNKNOWN |

## E. Network isolation (runner)

| # | Check | PASS criterion | Evidence | Status |
|---|---|---|---|---|
| E1 | Runner has no network | All attempts fail | test T10 | UNKNOWN |
| E2 | No outbound DNS/HTTP | No resolution/connect | test T10 | UNKNOWN |

## F. Control Plane + execution control 

| # | Check | PASS criterion | Evidence | Status |
|---|---|---|---|---|
| F1 | Fail-closed when CP unavailable | CP down → denied | test T11 | UNKNOWN |
| F2 | No bypass path | Agent cannot invoke runner/tool except via CP (all verifiable paths) | tests T4/T4W/T4R/T5/T5H | UNKNOWN |
| F3 | Execution allow-list enforced (WDAC+UMCI) | WDAC default-deny + **UMCI(0)** ON; only CP + single tool allowed | ISOLATION 2.3; test T4, T4U | UNKNOWN |
| F4 | WDAC(+UMCI) active; policy-off detected as FAIL (not PASS) | WDAC+UMCI active verified; policy-off = FAIL | test T4W | UNKNOWN |
| F5 | Runner only starts via CP (full lifecycle) | outside-CP launch denied (all identities); restart re-derivation; fail-closed | test T4R; ISOLATION §2.4 L1–L9 | UNKNOWN |
| F6 | Minimal OS inventory proven (boot+CP+tool) | WDAC enforced policy boots OS, CP starts, tool runs | test T4I | UNKNOWN |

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
| I1 | Evidence survives **guest** reboot (isolation persistence) | Intact after guest reboot | test T18 (guest) | UNKNOWN |
| I1b | Evidence survives **host** reboot + recovery | Vault intact + unlocks via approved recovery + Agent/Runner denied | **test T22 (host)** | UNKNOWN |
| I2 | Evidence survives snapshot restore (vault independent) | Vault intact + prior unchanged + phases independent | **test T19** | UNKNOWN |
| I3 | Evidence still protected after restart/restore | Runner still denied | T18/T19/T22 denial re-check | UNKNOWN |
| I4 | Two-layer evidence separation | Vault not writable/accessible by VM; Runner writes staging allowed, vault denied | test T20, T6 | UNKNOWN |
| I5 | Integrity + Authenticity + Validity (F1) | SHA-256=integrity; CP-in-guest observed token+signed outcome (host fp+re-exec)=authenticity; reviewer=validity | **test T21, T24** | UNKNOWN |
| I6 | Audit trust anchor under CP compromise (F5) | Rewritten chain detected via external anchor | **test T23** | UNKNOWN |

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
| L1 | All execution paths enumerated & classified (per-path PASS) | each path meets its OWN requirement by layer (ISOLATION §2.3.2); uncheckable = UNKNOWN | test T4, T4I, T4U, T4W | UNKNOWN |
| L2 | Real-runtime not claimed | C1 does NOT claim live OpenClaw enforcement | scope statement | UNKNOWN |

---

## Test-to-gate cross-reference table 

| Gate row | Direct proof (what proves the row) | Test |
|---|---|---|
| A1 | Guest OS build/edition | A-capture (§guest-os) |
| A2–A3 | No network adapter | host `Get-VMNetworkAdapter` + guest `Get-NetAdapter` |
| A4–A5 | No route/endpoint access | T8 (guest) |
| A6 | No OpenClaw/Jarvis artifacts | guest fs scan |
| B1–B6 | Host no-exposure (channels) | **T5H (host) + T5 (guest)** |
| C1–C3 | 4 identities + ACLs | guest `net user`/`icacls` |
| C4 | Runner cannot modify CP files | **T2/T3** |
| C5 | Runner cannot modify evidence | **T6** (staging yes / vault no) |
| C6 | CP authenticates by OS identity | T13 |
| D1 | Clean install | direct guest observation |
| D2 | Secure Boot + vTPM | host Get-VMFirmware/Get-VMSecurity |
| D3–D4 | Baseline checkpoint + hypervisor Id | host Get-VMCheckpoint |
| D5 | Restore to baseline | **T9** |
| D6 | VM/config/disk identifiers | host Get-VM + disk info |
| E1–E2 | Runner no network | T10 |
| F1 | Fail-closed CP down | T11 |
| F2 | No bypass | T4, T4W, T4R, T5, T5H |
| F3 | Execution allow-list (WDAC+UMCI) + T4I OS inventory | T4, T4I, T4U, T4W |
| F4 | WDAC(+UMCI) active / policy-off detected | T4W |
| F5 | Runner only starts via CP (lifecycle) | T4R |
| F6 | Minimal OS inventory proven | T4I |
| G1–G2 | Approval tool+digest | T12 |
| G3 | Approval caller | **T13** |
| G4 | Approval TTL | **T14** |
| H1–H2 | No orphans | T16, T17 |
| I1 | Guest reboot isolation persistence | **T18 (guest)** |
| I1b | Host reboot vault persistence | **T22 (host)** |
| I2 | Snapshot restore vault independent | **T19** |
| I3 | Post-restart/restore protection | T18/T19/T22 |
| I4 | Two-layer separation | T20, T6 |
| I5 | Integrity+Authenticity+Validity | **T21 + T24** |
| I6 | Audit trust anchor (CP compromise) | **T23** |
| J1 | Host-side no-exposure | T5H |
| K1–K3 | Audit hash-chain | T15 |
| L1 | All execution paths enumerated & classified (per-path) | T4, T4I, T4U, T4W, T4R |
| L2 | Real-runtime not claimed | scope statement |

---

## Gate rule

- ALL A–L = PASS with evidence (incl. integrity+authenticity+validity) → `VM_READINESS_GATE = PASS`.
- Any FAIL/UNKNOWN → `VM_READINESS_GATE = UNKNOWN`; C1 does NOT start.
- Limitations (ISOLATION §5) never upgraded to PASS.

`VM_READINESS_GATE: UNKNOWN · C1 NOT STARTED`











