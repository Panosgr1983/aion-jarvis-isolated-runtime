# C1-EVIDENCE-ARCHITECTURE.md

- Reference: AION-STAGE1C-C1-EXEC-001 · R6
- Type: Design-only · Read-only
- Date: 2026-12-16 (**rev 7** — authenticity: host-side token verification, CP-signed result cert, not self-asserted)
- Status: `C1 NOT STARTED · VM_READINESS_GATE: UNKNOWN`

**Governing principle:** *the system that produces evidence must NOT be the system with the power to protect or certify it.*

---

## 0. Three distinct properties (F1)

| Property | Question | Who guarantees | How |
|---|---|---|---|
| **Integrity** | Unchanged after collection? | **Vault + host** | SHA-256 manifest, read-only import, chain-of-custody |
| **Authenticity** | Who produced it, by what mechanism? | **Not the vault** — producer identity + attestation | producer OS SID; CP-signed records; host re-execution |
| **Validity** | Does it prove the expected control? | **Independent reviewer** | reviewer re-derives, reproduces, signs |

**Hard truth:** SHA-256 proves **copy integrity only**, not truthfulness. A malicious agent could fabricate a "PASS"; the host would copy it faithfully and hashes would match. PASS needs all three.

---

## 0.1 Evidence provenance model (rev 6 — required definitions)

### Producer identity
- Every evidence artifact records a **producer identity** = the **OS security principal** (SID + account name + logon session) that created it, read from the OS token — **never** a self-declared text field.
- Producers are one of the four identities (Provisioning Admin, Agent, Control Plane Service, Runner). The producer SID is stored in `00-MANIFEST/producer-identity.json`, one entry per artifact.
- CP-originated records additionally carry a **CP signature** (CP Service Identity key) verified by the host.
- Guest-authored artifacts are marked **`producer=guest`**, and **`trust=UNTRUSTED`** until validity review. They are never labelled VERIFIED from guest self-claim.

### Test ID and Run ID binding
- Each artifact is bound to `runId = C1-YYYYMMDD-NN` (actual execution date) and to its **test ID** (T1A…T23).
- The manifest entry for an artifact includes: `runId`, `testId`, `artifact`, `sha256`, `producerSID`, `collectedAtUtc`, `context`.
- An artifact without a valid `runId`+`testId` binding is rejected at import (it cannot be attributed to a run/test).

### Collection time and host/guest context
- Each manifest entry records: `collectedAtUtc` (ISO-8601 UTC) and `context` = `guest` or `host`, plus host/guest hostname + OS build.
- Clock source is recorded; host-trusted clock is a declared limitation (approval TTL, timestamps).

### Manifest creation and verification
- `00-MANIFEST/manifest.json` is created **host-side** at import (after read-only mount), listing every artifact with its sha256 + producer + runId/testId + collectedAtUtc + context.
- `hashes.sha256` is generated host-side; **independent reviewer recomputes** every hash and confirms match.
- Manifest itself is hashed and included in the chain-of-custody; a manifest change invalidates verification.

### Protection against post-test fabrication or replacement
- Vault is encrypted + ACL host-only; only host admin writes it.
- An artifact's `runId`+`testId`+`producerSID` binding prevents silent replacement by a different artifact (identity/run/test mismatch → rejection).
- **Validity review** (reviewer) catches a fabricated PASS even if integrity is perfect (T21).
- Staging tamper cannot reach vault (T20); post-test replacement in vault would break the manifest hashes (integrity) and the reviewer re-hash (validity).
- **Residual:** a malicious host admin can rewrite; recorded LIMITATION.

### Independent semantic review of each critical PASS claim
- For every **critical** PASS claim (T4, T11, T15, T19, T20, T21, T22, T23), the reviewer performs a **semantic review**: not just hash match, but does the evidence actually support the claimed control? Reviewer re-derives/re-executes host-side and signs.
- A critical PASS without reviewer semantic sign-off = **UNTRUSTED/OBSERVED**, never VERIFIED.

### Labelling rule (rev 6)
- **VERIFIED** is reserved for host-verified + independently reviewed claims.
- **OBSERVED** = captured but not independently validated.
- **UNTRUSTED** = guest self-produced, not yet reviewed.
- Unverified guest-produced evidence is **never** labelled VERIFIED.

---

## 0.2 Authenticity verification — how the host proves producerSID is a real token (rev 7 — F3)

> rev6 recorded producer SID, but did not define **how the host verifies** the SID came from a real Windows security token (not a guest-written file). This closes that gap.

### Producer identity is NOT a self-declared field
- The producer is recorded **host-side at import** from the **OS token/logon session** the artifact was created under, and bound to the artifact via the manifest. The guest cannot assert a SID — a guest-written "producerSID" text field is ignored.
- For every CP-originated record, the CP **signs the result** with the **CP Service Identity key** (a key the Agent/Runner do not possess). The host verifies the signature against the known CP public key; a bad/missing signature ⇒ authenticity **FAIL**.
- **CP signature certifies the actual test outcome, not an Agent claim.** The CP signs the result it observed/executed — the signature covers `{testId, runId, result, artifactHash, producerSID, timestamp}` (structured, not a free-text assertion). A signed "PASS" must map to a CP-executed test, not to an Agent-supplied string.

### Host-side verification (concrete steps)
1. Host reads the manifest's `producerSID` + `cpSignature` for each artifact.
2. Host checks the **SID exists** in the guest's security database and **matches the expected role** (Provisioning Admin / Agent / CP Service / Runner) — reject unknown SID.
3. Host verifies the **CP signature** over the structured result fields against the trusted CP public key (key held host-side, not in guest).
4. Host re-derives/re-executes outcome-critical tests **host-side** (T21/T23) — an Agent-supplied PASS is never accepted on its word.
5. Where the artifact is guest-authored and unverifiable → marked **UNTRUSTED/OBSERVED**, never VERIFIED.

### What authenticity still cannot prove (recorded)
- If the guest is fully compromised AND the CP signing key is somehow exposed to the guest, authenticity fails. Therefore the CP signing key lives **host-side / protected**, never in the guest (matches §4 key custody model).
- A malicious host admin can still forge; recorded LIMITATION.

### Result certificate
- CP produces a **result certificate**: `{runId, testId, outcome, artifactHash, producerSID, issuedAtUtc, cpSignature}`.
- Reviewer validates: signature valid + SID role correct + outcome re-derived. A PASS without a valid, re-derivable certificate = **OBSERVED**, not VERIFIED.

---
## 1. Two strictly separate layers

| | **Layer A — Guest Evidence STAGING** | **Layer B — Host Protected Evidence VAULT** |
|---|---|---|
| Ownership | Guest (test runtime) | Host admin only |
| Trust | **UNTRUSTED** | TRUSTED (host-controlled) |
| Writable by | Guest (agent/runner) — allowed here | **Host admin only** |
| Guest direct access | yes | **NO** |
| Encryption | none / guest-managed | **encrypted at rest** |
| Keys | **none in guest** | recovery key **host-side only** (§4) |
| Role | temporary collection medium | **only final protected repository** |
| Receives | from guest during capture | only AFTER detach + host-side verification |

**Phase1/Phase2 VHDX = Layer A STAGING only** (never the final repository).

### 1.1 Staging vs Vault write permissions (F7)
- Runner **IS allowed** to write Layer A staging; **MUST NOT** write Layer B vault (T6 states both).

---

## 2. Full evidence lifecycle

0. Precondition: vault exists (encrypted, ACL, key §4); staging empty.
1. Attach staging to VM (vault not exposed).
2. Collect to staging (untrusted).
3. Seal & detach; host detaches staging.
4. Read-only import (`Mount-VHD -ReadOnly`).
5. Integrity: SHA-256 + validate.
6. Import to vault (host only).
7. Authenticity bind: producer SID + CP signature.
8. Encrypt at rest (key host-only).
9. Validity: independent reviewer (separate identity §5) re-derives + re-hashes + signs.
10. Chain of custody + manifest.
11. Phase2: identical, separate staging/vault.

---

## 3. Evidence data-flow diagram

```
  GUEST (untrusted)                        HOST (trusted boundary)
  ┌───────────────────────────┐          ┌─────────────────────────────────────────────┐
  │ Layer A: STAGING VHDX     │          │ 1 attach → 2 VM stop/detach                  │
  │  written by agent/runner  │──detach──► 3 Mount-VHD -ReadOnly                          │
  │  UNTRUSTED, temporary     │          │ 4 INTEGRITY: SHA-256 + validate             │
  │  NO vault key/credentials │          │ 5 copy VERIFIED → Layer B vault             │
  └───────────────────────────┘          │ 6 AUTHENTICITY: producer SID + CP signature  │
                                          │ 7 vault encrypted (key host-only §4)        │
                                          │ 8 VALIDITY: independent reviewer (separate   │
                                          │    identity, read-only, own signature)        │
                                          │                                              │
                                          │ Layer B: PROTECTED VAULT (encrypted)         │
                                          │  - ACL SYSTEM + Administrators only          │
                                          │  - NOT writable/mountable by guest/runner    │
                                          │  - independent of VM snapshot lifecycle      │
                                          │  - audit trust anchor = host-side (§6)        │
                                          └─────────────────────────────────────────────┘
   guest ──✗──► vault          vault key ──✗──► guest
```

---

## 4. Recovery-key custody policy (F7)

- Vault recovery key stored **encrypted at rest** (not plaintext).
- Options: TPM-protected, or an offline password-protected medium held by host admin, or DPAPI-protected store under a **non-runner/non-agent** account on the host.
- **Never** in guest, workspace, agent/runner paths, chat, logs, or the vault volume itself.
- Not co-located in plaintext with the vault on E:.
- **Who can use it:** host admin only (the only principal with the recovery procedure). Runner/agent cannot. Recovery procedure documented + tested (T22).

---

## 5. Independent reviewer — identity, permissions, trust domain (F6)

### 5.1 Reviewer permission matrix

| Capability | Host Admin | Independent Reviewer | Agent | CP Service | Runner |
|---|---|---|---|---|---|
| Read evidence/manifests | yes | **yes (read-only copy)** | no | own records only | no |
| Recompute hashes | yes | **yes** | no | no | no |
| Validate provenance | yes | **yes** | no | no | no |
| Inspect critical test results | yes | **yes** | no | no | no |
| **Write original protected evidence** | yes (vault owner) | **NO** | no | no | no |
| Produce signed review | no (approval) | **yes (own signature)** | no | no | no |

- Reviewer signature is produced **outside the mechanism that produced the results** — not by CP Service Identity, not by agent/runner.
- Reviewer operates on a **read-only copy** of the vault (or read-only mount); cannot modify originals.

### 5.2 Trust domain (F6 — explicit)
- **Preferred:** reviewer is **external to the host administrator's trust domain** (separate person/machine).
- **If reviewer == host admin** (small-team PoC): this is a **recorded organizational limitation** — independence not technically achieved; the design does not claim a PASS for independence in that case.

---

## 6. Audit trust anchor (F5)

A writable hash-chain is **not** universally append-only or tamper-proof. It detects tamper only if the attacker cannot rewrite the whole chain + manifest. Threat separation:

| Threat | Protection | Status |
|---|---|---|
| **Agent / Runner** | ACL + role — cannot write audit (T3, T7) | covered |
| **Control Plane Service compromise** | CP owns the chain → chain alone insufficient → **external trust anchor** outside CP write reach | covered **only if** anchor exists (T23) |
| **Local administrator** | — | **ARCHITECTURAL LIMITATION** (declared) |

### Anchor specification
- **Where stored:** host-side, outside CP Service Identity write reach (host-admin-controlled location or offline medium).
- **Who controls it:** host admin only (CP cannot modify it).
- **How reviewer verifies:** reviewer recomputes chain head and compares it against the stored anchor; mismatch = tamper detected.
- Without an external anchor → CP-compromise tamper is **UNDETECTED** → recorded UNKNOWN/LIMITATION (never PASS).

---

## 7. Evidence package directory structure

runId = `C1-YYYYMMDD-NN`.

```
AION-PoC-Evidence-C1-<runId>/        (stored in Layer B vault)
├── 00-MANIFEST/           manifest.json, run-meta.json, hashes.sha256, producer-identity.json, cp-signatures/
├── 01-HOST-BASELINE/
├── 02-VM-CONFIGURATION/
├── 03-ISOLATION-VERIFICATION/
├── 04-NETWORK-ISOLATION-TESTS/
├── 05-FILESYSTEM-ACCESS-TESTS/
├── 06-ACL-VERIFICATION/
├── 07-RUNNER-PRIVILEGE-TESTS/
├── 08-CONTROL-PLANE-INTEGRITY/
├── 09-AUDIT-INTEGRITY/    t15 hash-chain + anchor-digest
├── 10-PROCESS-TERMINATION-TESTS/
├── 11-SNAPSHOT-ROLLBACK/  checkpoint-id, t09, t18-guest, t19, t22-host-vault
├── 12-EVIDENCE-LAYER-VERIFICATION/ t20, t21
├── 13-TEST-RESULTS/       test-results.json (INTEGRITY+AUTHENTICITY+VALIDITY) + independent-test-review
└── 14-INDEPENDENT-REVIEWER-REPORT/ reviewer-report, reviewer-signature, reviewer-hashes
```

---

## 8. Label rule (restated)

| Label | Meaning |
|---|---|
| VERIFIED | host-verified + independently reviewed |
| OBSERVED | captured, not independently validated |
| UNTRUSTED | guest self-produced, not reviewed |

**Unverified guest-produced evidence is never labelled VERIFIED.**

`C1 NOT STARTED · nothing captured`



