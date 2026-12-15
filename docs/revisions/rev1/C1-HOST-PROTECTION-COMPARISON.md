# C1-HOST-PROTECTION-COMPARISON.md

- Reference: AION-STAGE1C-C1-EXEC-001 · R6
- Type: Design-only · Read-only
- Date: 2026-12-16 (rev 2 — vault wording aligned with two-layer model F1)
- Status: `C1 NOT STARTED`

Compares two ways to protect C1 evidence at rest on E:, and documents the recommendation.

---

## Option A — BitLocker on the whole E: volume

| Criterion | Assessment |
|---|---|
| Security | High at-rest protection for the entire 3.7 TB volume (everything on E:). |
| Scope / blast radius | **All** E: contents (including an existing full 4 TB archive). Large. |
| Complexity | Medium: enable BitLocker on data volume, save recovery key, manage unlock. |
| Performance | One-time encryption of 3.7 TB on a SATA HDD → **hours to ~1 day**; observed HDD write latency up to 69,860 µs → noticeable slowdown while encrypting; software XTS-AES uses host CPU. |
| Key management | Single volume recovery key must be stored off-volume / off-agent; lost key = total data loss for E:. |
| Repeatability | **Low** — whole-disk encryption is a sticky one-time host state; not clean per run. |
| Host change | Yes — real host change; requires separate approval. |
| Verification | `manage-bde -status E:` / `Get-BitLockerVolume`. |
| Hardware encryption | Disk (ST4000LM024) has no Opal/SED → software BitLocker only. |

## Option B — Dedicated encrypted evidence VAULT container (RECOMMENDED)

| Criterion | Assessment |
|---|---|
| Security | Evidence-only encryption (BitLocker on a **vault** VHDX) + restricted host folder ACL (inherit removed; SYSTEM+Administrators). |
| Scope / blast radius | **Small** — only the vault; does not touch the rest of E:. |
| Complexity | Medium but bounded: create **L1 staging** VHDX + **L2 encrypted vault**, mount/unmount per run, ACL host folder. |
| Performance | Encryption scope is only the vault (small); minimal I/O impact; no multi-hour whole-disk job. |
| Key management | Per-container recovery key, stored host-side, **never in the guest**, not reachable by runner. |
| Repeatability | **High** — one vault per run (`AION-PoC-Evidence-C1-<runId>-vault.vhdx` + phase2), clean separation matching R6. |
| Host change | Yes (folder ACL + container creation) — separate approval; smaller than whole-disk. |
| Verification | Vault opens host-admin-only; ACL check; hash compare; runner write attempt denied; T20 confirms VM has no direct vault write. |
| Hardware encryption | Not needed; software container encryption. |

---

## Two-layer model (F1) applied to Option B

- **L1 Guest Evidence STAGING VHDX** — untrusted, temporary, attached during capture; guest may write; detached before import.
- **L2 Host Protected Evidence VAULT** — BitLocker-encrypted, host-only ACL, recovery key host-side only; VM has **no direct write**.
- Import: offline detach → `Mount-VHD -ReadOnly` → SHA-256 verify → copy into vault → independent re-hash.

---

## Comparison matrix

| Criterion | Option A (whole E:) | Option B (vault container) |
|---|---|---|
| At-rest protection | High (everything) | High (evidence only) |
| Blast radius | Large (all E:) | Small (vault + staging) |
| Time impact | hours–day | minutes |
| Repeatability per run | Low | **High** |
| Key isolation | single big key | per-container key, host-only |
| Fits R6 two-cycle evidence | Weak | **Strong** |
| Host change (relative) | Large | Small |
| Runner tamper resistance | ACL needed too | ACL + container + read-only import + hash + staging/vault split |
| VM direct vault write | n/a | **No (by design, T20)** |

---

## Recommendation: **Option B — dedicated encrypted evidence VAULT (two-layer)**

Rationale:
1. **Narrow blast radius** — avoids a multi-hour whole-disk operation on a drive that holds other archived data.
2. **Repeatable per run** — aligns with R6's phase1/phase2 evidence VHDX and unique Run ID.
3. **Layer separation** — staging (untrusted) vs vault (trusted) ensures the VM never writes the vault directly and the vault key never enters the guest.
4. **Key isolation** — per-container recovery key kept host-side, outside runner reach.
5. **No dependency on sticky whole-disk state** — no hard-to-reverse 3.7 TB encryption.

Option A remains a valid *later, broader hardening* but is NOT required for C1 and is not recommended now.

---

## Host changes implied (each requires separate approval — NOT done)

- Option B: create `E:\AION-PoC-Host-Evidence\` with restricted ACL (inherit removed; SYSTEM+Administrators); create **L1 staging** + **L2 encrypted vault** containers; store vault recovery key host-side.
- Option A (not recommended): enable BitLocker on E:; store volume recovery key.

**Neither applied.** `C1 NOT STARTED`.


