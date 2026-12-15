# C1-CHANGE-LOG.md

- Reference: AION-STAGE1C-C1-EXEC-001 · R6
- Type: Design-only · Read-only
- Date: 2026-12-16 (**rev 6** change log)
- Status: `C1 NOT STARTED`

Format: **Previous statement → Corrected statement → Reason → Affected tests/gates.**

---

# rev 6 → rev 7

### F1 — AppLocker/WDAC mechanism correction (CRITICAL)
| | |
|---|---|
| Previous (rev6) | AppLocker/WDAC default-deny; "if policy service unavailable → fail-closed (deny)" (T4P). |
| Corrected (rev7) | **AppLocker is NOT a fail-closed control**: Microsoft states AppLocker policies are not enforced when the AppLocker/Application Identity service is not running; AppLocker is defense-in-depth. Primary mechanism = **App Control for Business (WDAC)**, kernel-enforced. **T4P withdrawn** → **T4W**: WDAC policy-active verified; policy-off is **detected as FAIL**, never "fail-closed PASS". Fail-closed guarantee scoped to CP-dispatcher absence (T11), NOT WDAC removal. |
| Reason | Microsoft docs: AppLocker not enforced if service down; AppLocker defense-in-depth; WDAC recommended for strong app control. |
| Affected | ISOLATION §2.3/§3; T4/T4W; gate F2/F3/F4/L1. |

### F2 — Runner starts only via Control Plane (T4R mechanism)
| | |
|---|---|
| Previous (rev6) | "Runner identity may only be launched by CP; service boundary + ACL" — no concrete mechanism. |
| Corrected (rev7) | Mechanism (ISOLATION §2.4): Runner is **not an agent-launchable binary**; CP service hosts a child process in a **job object** under Runner token; no agent-accessible launcher; runner entrypoint in CP-protected path (ACL no-access); WDAC allows only CP-signed/protected path. **No parent-process claim** (AppLocker/WDAC match attributes+identity, not parent). T4R tests all alternate launch paths (direct exe, task scheduler, WMI, service, COM) → all denied. |
| Reason | Separate account+ACL does not prove start-only-via-CP; rules don't bind parent process. |
| Affected | ISOLATION §2.4; T4R; gate F5. |

### F3 — Evidence authenticity proof (how host verifies producerSID is a real token)
| | |
|---|---|
| Previous (rev6) | "producer SID from OS token; CP signature" — no verification steps. |
| Corrected (rev7) | EVIDENCE §0.2: producerSID **host-side at import** (not guest text field); SID exists in guest DB + matches role; **CP signature** over structured `{runId,testId,outcome,artifactHash,producerSID,timestamp}` verified against host-held CP public key; CP signature certifies **actual observed outcome, not Agent claim**; host re-executes outcome-critical tests. Result certificate. New **T24**. |
| Reason | Reviewer: prove producerSID is a real Windows token, not a guest-written file; CP signature must certify outcome not claim. |
| Affected | EVIDENCE §0.2; T24; T21; gate I5. |

### Repository inconsistencies (rev7)
| | |
|---|---|
| rev1/rev2 duplicate tree | rev1 and rev2 had identical content (no effective change). **Consolidated**: rev2 dir marked as duplicate note / removed duplicate; revision history keeps rev1 (first) then rev3+. |
| 39 vs 40 files | counts corrected; tree count is the authoritative one. |
| HOST-PROTECTION rev header | was "rev 5" in rev6 file → corrected to **rev 7**; content updated for WDAC. |

---
## rev 5 → rev 6

### F1 — Evidence producer identity / provenance
| | |
|---|---|
| Previous | Evidence described with integrity (SHA-256) + authenticity (producer SID/CP sig) + validity, but producer identity, runId/testId binding, collection time, manifest creation, anti-fabrication and semantic review were not all defined. |
| Corrected | Added full provenance model (EVIDENCE §0.1): producer SID from OS token; runId+testId binding; collectedAtUtc + guest/host context; host-side manifest creation+verification; anti-fabrication/replacement controls; reviewer semantic review of each critical PASS; label rule (VERIFIED/OBSERVED/UNTRUSTED). |
| Reason | Reviewer asked to define six provenance aspects and not label unverified guest evidence VERIFIED. |
| Affected | EVIDENCE §0.1/§8; TEST-MATRIX label rule; gate I5. |

### F2 — Execution enforcement architecture
| | |
|---|---|
| Previous | AppLocker/WDAC default-deny described in one paragraph (ISOLATION §2.3). |
| Corrected | Split into 4 layers: **policy design**, **OS-level enforcement** (table: cmd/powershell, script hosts, alternate launchers, direct approved tool, runner-outside-CP, policy-service failure→fail-closed), **tests** (T4, T4P, **T4R**), **UNKNOWN paths**; enforcement-boundary statement. |
| Reason | Reviewer needs the concrete OS mechanism + clear boundary; no full-coverage claim without it. |
| Affected | ISOLATION §2.3; tests T4/T4P/T4R; gate F2/F3/F4/F5/L1. |

### F3 — Test-to-gate mapping audit
| | |
|---|---|
| Previous | Gate evidence column generic (A1–A6→T8/T10; D1–D6→T9). |
| Corrected | Every row now points to its **direct** proof: A1 guest observation, A2 host adapter check, A3 VM config, D1 guest observation, D2 host Get-VMFirmware/Get-VMSecurity, D3–D4 host Get-VMCheckpoint, D5→T9, D6 host Get-VM; C4→T2/T3; C5→T6. |
| Reason | Reviewer: T9 baseline restore cannot be sole evidence for D1–D6; C4 must be CP-file protection tests. |
| Affected | GATE A/C/D/F tables + mapping table. |

### F4 — Guest reboot vs host reboot
| | |
|---|---|
| Previous | T18 "Evidence protected after reboot" was a guest reboot only. |
| Corrected | **T18 = guest reboot/isolation persistence**; **T22 = host reboot/vault persistence & recovery** (unlock via approved recovery, hash intact, Agent/Runner denied). |
| Reason | Guest reboot does not prove host vault persistence/recovery. |
| Affected | TEST-MATRIX T18/T22; gate I1/I1b. |

### F5 — Audit trust anchor
| | |
|---|---|
| Previous | Hash-chain described as detecting tamper; append-only implied broadly. |
| Corrected | Threat model separated: Agent/Runner (ACL) / CP compromise (chain insufficient → **external trust anchor**, host-side, host-admin controlled, reviewer verifies) / local admin (arch limitation). Explicitly: writable hash-chain is NOT universally append-only/tamper-proof. **T23**. |
| Reason | CP owns the chain → could rewrite a consistent chain; needs anchor independent of CP write reach. |
| Affected | EVIDENCE §6; ISOLATION §5.1; T23; gate I6. |

### F6 — Independent reviewer
| | |
|---|---|
| Previous | "Host admin / independent reviewer" used loosely. |
| Corrected | Distinct reviewer identity + **permission matrix** (read evidence, recompute hashes, validate provenance, inspect critical results, produce own signed review; **no write** to protected evidence). Trust domain: preferred external; if reviewer==admin → **organizational limitation** recorded. |
| Reason | Reviewer must be separate and cannot modify evidence; signature not from producing mechanism. |
| Affected | EVIDENCE §5; gate I5 scope. |

### F7 — Technical specificity
| | |
|---|---|
| Previous | "gMSA/local service"; `Get-VMSmbShare` assumed available; T6 both-sides; "host-side only" key. |
| Corrected | Exact account model: `AION-ProvAdmin` (local admin, disabled after build), `AION-Agent` (standard user), `aion-cp` (dedicated local service account), `AION-Runner` (standard user) — no gMSA (workgroup guest). `Get-VMSmbShare` flagged **unverified** → use `Get-SmbShare`/settings. T6 explicit: staging allowed, vault denied. Recovery-key custody policy (encrypted at rest, who can use, never in guest/workspace/chat/logs). |
| Reason | Reviewer: no assumed cmdlets, exact account model, key policy, staging/vault wording. |
| Affected | ISOLATION §2.1/§4; EVIDENCE §4; GATE C/B1; T6. |

---

## rev 4 → rev 5 (already applied, listed for continuity)

| Finding | Previous → Corrected | Affected |
|---|---|---|
| F1 | SHA-256 only → integrity+authenticity+validity (T21) | EVIDENCE §0; T21; gate I5 |
| F2 | "test all paths" → AppLocker/WDAC default-deny + T4P | ISOLATION §2.3; T4/T4P |
| F3 | generic gate → evidence-accurate table | GATE |
| F4 | T18 mixed → T18 guest / T22 host | T18/T22; I1/I1b |
| F5 | chain only → external trust anchor + T23 | EVIDENCE §6; T23; I6 |
| F6 | loose reviewer → distinct identity matrix | EVIDENCE §5 |
| F7 | details → account model, cmdlet flag, T6 wording, key policy | multiple |

---

## Cross-reference audit (rev 6)

Programmatic check: defined tests = T1A, T1B, T2, T3, T4, T4P, T4R, T5, T5H, T6, T7, T8, T9, T10, T11, T12, T13, T14, T15, T16, T17, T18, T19, T20, T21, T22, T23 → **27 defined**; missing definitions = **0**; stale older IDs = none.

`C1 NOT STARTED · VM_READINESS_GATE: UNKNOWN`




