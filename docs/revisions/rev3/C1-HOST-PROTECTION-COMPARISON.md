# C1-HOST-PROTECTION-COMPARISON.md

- Reference: AION-STAGE1C-C1-EXEC-001 · R6
- Type: Design-only · Read-only
- Date: 2026-12-16 (**rev 3** — Layer A staging / Layer B vault; snapshot independence)
- Status: `C1 NOT STARTED`

Compares the two ways to protect C1 evidence at rest on E:, and documents the recommendation.

---

## Option A — BitLocker on the whole E: volume

| Criterion | Assessment |
|---|---|
| Security | High at-rest protection for the entire 3.7 TB volume. |
| Blast radius | **All** E: contents (incl. existing 4 TB archive). Large. |
| Complexity | Medium: enable BitLocker, save recovery key, manage unlock. |
| Performance | One-time 3.7 TB HDD encryption → hours–day; write latency up to 69,860 µs; software XTS-AES. |
| Key management | Single volume key off-volume/off-agent; lost key = total loss for E:. |
| Repeatability | **Low** — sticky one-time host state. |
| Host change | Yes — separate approval. |
| Verify | `manage-bde -status E:` / `Get-BitLockerVolume`. |
| Hardware encryption | Disk (ST4000LM024) no Opal/SED → software only. |

## Option B — Dedicated encrypted evidence VAULT (RECOMMENDED, two-layer)

| Criterion | Assessment |
|---|---|
| Security | Evidence-only encryption (BitLocker vault VHDX) + restricted ACL (SYS+Admins). |
| Blast radius | **Small** — vault + staging only; rest of E: untouched. |
| Complexity | Medium bounded: Layer A staging VHDX + Layer B vault + ACL + per-run mount/unmount. |
| Performance | Encryption scope = vault only; minimal I/O impact. |
| Key management | Per-container recovery key **host-side only, never in guest**. |
| Repeatability | **High** — per run, two-layer, matches R6 phase1/phase2. |
| Host change | Yes (folder ACL + containers) — smaller than whole-disk. |
| Verify | vault host-admin-only; ACL; hash compare; T20 confirms VM has no direct vault write. |
| Hardware encryption | Not needed. |

---

## Two-layer model (rev 3)

- **Layer A — Guest Evidence STAGING VHDX**: untrusted, temporary, guest-writable during capture; detached before import; Phase1/Phase2 VHDX are STAGING only, NOT final repository.
- **Layer B — Host Protected Evidence VAULT**: BitLocker-encrypted, ACL SYSTEM+Admins, recovery key host-side only; VM has **no direct write/access**; **independent of VM snapshot lifecycle** (so a checkpoint restore cannot roll back the vault).
- Import: detach → `Mount-VHD -ReadOnly` → SHA-256 + validate → copy verified to vault → independent re-hash.

---

## Comparison matrix

| Criterion | Option A (whole E:) | Option B (vault) |
|---|---|---|
| At-rest protection | High (everything) | High (evidence only) |
| Blast radius | Large (all E:) | Small (vault + staging) |
| Time impact | hours–day | minutes |
| Repeatability per run | Low | **High** |
| Key isolation | single big key | per-container key, host-only |
| Fits R6 two-cycle | Weak | **Strong** |
| Host change (relative) | Large | Small |
| Runner tamper resistance | ACL needed too | ACL + container + read-only import + hash + staging/vault split |
| VM direct vault write | n/a | **No (T20)** |
| Vault independent of snapshot | n/a | **Yes (T19)** |

---

## Recommendation: **Option B — dedicated encrypted evidence VAULT (two-layer)**

1. Narrow blast radius (no multi-hour whole-disk op on a drive with other archive data).
2. Repeatable per run (R6 phase1/phase2, unique Run ID).
3. Layer separation: staging untrusted vs vault trusted; VM never writes vault; key never in guest.
4. Vault independent of snapshot lifecycle (a restore cannot roll back evidence).
5. No sticky whole-disk state.

Option A = valid later broader hardening, NOT required for C1 now.

---

## Host changes implied (each separate approval — NOT done)

- Option B: create `E:\AION-PoC-Host-Evidence\` (ACL inherit removed; SYSTEM+Admins only); create Layer A staging + Layer B encrypted vault; store vault recovery key host-side.
- Option A (not recommended): enable BitLocker on E:; store volume key.

**Neither applied.** `C1 NOT STARTED`.


