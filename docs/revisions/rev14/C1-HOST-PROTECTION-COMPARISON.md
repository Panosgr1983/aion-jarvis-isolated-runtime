# C1-HOST-PROTECTION-COMPARISON.md

- Reference: AION-STAGE1C-C1-EXEC-001 · R6
- Type: Design-only · Read-only
- Date: 2026-12-16 (**rev 14**)
- Status: `C1 NOT STARTED`

Compares the two ways to protect C1 evidence at rest on E:, and documents the recommendation.

---

## Option A — BitLocker on the whole E: volume

| Criterion | Assessment |
|---|---|
| Security | High at-rest protection for entire 3.7 TB volume |
| Blast radius | **All** E: (incl. existing 4 TB archive) — Large |
| Complexity | Medium: enable BitLocker, save recovery key, manage unlock |
| Performance | One-time 3.7 TB HDD encryption → hours–day; write latency up to 69,860 µs; software XTS-AES |
| Key mgmt | Single volume key off-volume/off-agent; lost key = total loss |
| Repeatability | **Low** — sticky one-time host state |
| Host change | Yes — separate approval |
| Verify | `manage-bde -status E:` / `Get-BitLockerVolume` |
| Hardware encryption | Disk (ST4000LM024) no Opal/SED → software only |

## Option B — Dedicated encrypted evidence VAULT (RECOMMENDED, two-layer)

| Criterion | Assessment |
|---|---|
| Security | Evidence-only encryption (BitLocker vault VHDX) + restricted ACL (SYS+Admins) |
| Blast radius | **Small** — vault + staging only |
| Complexity | Medium bounded: Layer A staging + Layer B vault + ACL + per-run mount/unmount |
| Performance | Encryption scope = vault only; minimal I/O impact |
| Key mgmt | **Vault recovery key** host-only (never in guest); **CP signing private key** = guest/CP-protected; CP public fingerprint = host-pinned |
| Repeatability | **High** — per run, two-layer, R6 phase1/phase2 |
| Host change | Yes (folder ACL + containers) — smaller than whole-disk |
| Verify | vault host-admin-only; ACL; hash compare; T20/T21 confirm VM no direct vault write + authenticity/validity; T22 host-reboot persistence |
| Hardware encryption | Not needed |

---

## Two-layer model + tri-property 

- **Layer A — Guest Evidence STAGING**: untrusted, temporary, guest-writable during capture; detached before import; Phase1/Phase2 VHDX are STAGING only.
- **Layer B — Host Protected Evidence VAULT**: BitLocker-encrypted, ACL SYS+Admins, recovery key host-side only; VM has **no direct write/access**; **independent of VM snapshot lifecycle**.
- **F1 tri-property:** the vault guarantees **integrity** (unchanged copy). **Authenticity** = CP-in-guest observed token + CP-signed outcome, verified host-side via expected fingerprint + re-execution (EVIDENCE §0.2). **Validity** = independent reviewer re-derivation. SHA-256 alone proves integrity only.
- **F2 execution control** (ISOLATION §2.3/2.4): **WDAC + UMCI (Rule Option 0)** kernel default-deny bounds generic user/kernel exec; policy-off detected as FAIL (T4W); runner only via CP service token (T4R).
- **Recovery key custody (F7):** encrypted at rest (TPM-protected / offline password-protected / DPAPI under non-runner account); never in guest/workspace/chat/logs/vault volume; not plaintext on E:. (EVIDENCE §4)
- **Reviewer (F6):** distinct identity, read-only on evidence, own signature outside the producing mechanism.
- **Audit anchor (F5):** chain head anchored host-side outside CP write reach (T23).

---

## Recommendation: **Option B — dedicated encrypted evidence VAULT (two-layer)**

1. Narrow blast radius (no multi-hour whole-disk op on a drive with other archive data).
2. Repeatable per run (R6 phase1/phase2, unique Run ID).
3. Layer separation: staging untrusted vs vault trusted; VM never writes vault; key never in guest.
4. Vault independent of snapshot lifecycle (restore cannot roll back evidence).
5. No sticky whole-disk state; combined with F1 authenticity/validity and F2 execution control.

Option A = valid later broader hardening, NOT required for C1 now.

---

## Host changes implied (each separate approval — NOT done)

- Option B: create `E:\AION-PoC-Host-Evidence\` (ACL inherit removed; SYSTEM+Admins only); create Layer A staging + Layer B encrypted vault; vault recovery key host-side.
- Option A (not recommended): enable BitLocker on E:; store volume key.

**Neither applied.** `C1 NOT STARTED`.








