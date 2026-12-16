# C1-EVIDENCE-ARCHITECTURE.md

- Date: 2026-12-16 (**rev 16**)
- Type: Design-only · Read-only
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

## 0.1 Evidence provenance model 

### Producer identity
- Every evidence artifact records a **producer identity** = the **OS security principal** (SID + account name + logon session) that created it, read from the OS token — **never** a self-declared text field.
- Producers are one of the four identities (Provisioning Admin, Agent, Control Plane Service, Runner). The producer SID is stored in `00-MANIFEST/producer-identity.json`, one entry per artifact.
- CP-originated records additionally carry a **CP signature** (CP Service Identity key — in guest, CP-protected, see §0.2) verified by the host against the expected public-key fingerprint.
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

### Labelling rule 
- **VERIFIED** is reserved for host-verified + independently reviewed claims.
- **OBSERVED** = captured but not independently validated.
- **UNTRUSTED** = guest self-produced, not yet reviewed.
- Unverified guest-produced evidence is **never** labelled VERIFIED.

---

## 0.2 Authenticity verification — provenance & signing mechanism (rev 16 — enrollment challenge-response)

> **Reviewed contradiction:** rev7/rev8 said (a) CP Service signs, (b) the private key is exclusively on the host, (c) the guest has no access to the key, (d) the host verifies the signature after the staging VHDX is detached. A CP running **inside the guest** cannot sign with a **host-only private key**, and there is no allowed channel to reach it. Also, the host cannot read the guest's *real* Windows security token after the guest is detached; reading a SID from a file/offline database does not prove which token actually ran the test. This section defines a **concrete provenance/signing mechanism** and removes every contradiction.

### Where the trusted observer and signer actually are (single coherent model)
- **The trusted observer is the CP service INSIDE the guest.** It is the component that runs/observes the test and sees the **real Windows token** (the effective SID via the OS token). The host **cannot** observe a guest token (no channel; no token capture from a detached VHDX — **not claimed**).
- **The signer is the CP service itself, using a signing key that is generated INSIDE the guest at first-boot and held in a CP-protected store** (ACL: CP service SID only; never Agent/Runner; not plaintext in staging). Therefore the key is **in the guest, CP-protected — NOT host-side.**
- **No private key ever lives on the host.** The host holds only the **public** half (the expected public-key fingerprint), recorded host-side at build/provisioning through the provisioning workflow (not through a signed evidence channel).

### What the host can and cannot verify after detachment
- **Host CAN verify:** CP's **public-key signature** over the structured result, computed against the **host-recorded expected fingerprint**; and the host **re-executes outcome-critical tests** host-side.
- **Host CANNOT verify:** the actual guest token by touching the guest — not possible after detach. Any "host-side token capture" is **explicitly not claimed**.
- **Token authenticity rests on the CP trust anchor**, not on host token capture: CP (in guest) reads the token and signs; the host trusts CP's signature only insofar as the CP public-key fingerprint is the expected one.

### Trust anchor for the CP key — fingerprint registration & verification (rev 10)

> "Fingerprint recorded at provisioning" is not enough. The host must be able to show the public key belongs to the **authentic CP**, not to an already-tampered guest. Below: the fingerprint is **first registered from a trusted anchor at build**, not from the guest's self-report.

**Fingerprint registration (build-time, trusted anchor - rev 16: enrollment challenge-response defined):**
  - **Enrollment chain (rev 16 - challenge-response with an independent provisioning trust anchor; replaces the rev15 template/bundle wording):**
  1. **Provisioning trust anchor (independent of CP):** at build the Provisioning Admin generates a **provisioning keypair** (ProvAnchor) - private half stays on the host (host-only, DPAPI/ACL SYS+Admins); public half is installed in the guest during provisioning as a read-only, CP-SID-readable file (`provanchor.pub`) with a host-recorded SHA-256. The private half NEVER enters the guest.
  2. **CP keypair generated in-guest:** at first boot CP generates its signing keypair **inside the guest** (CNG, non-exportable) - the private key never leaves the guest. CP writes only its **public** key material to a file the provisioning tool reads; **no host-trusted value comes from this file**.
  3. **Challenge-response (the binding):** during provisioning the host (holding ProvAnchor private key) sends a **random nonce** (challenge) to the guest over the one-time provisioning channel; the guest enrollment helper builds a payload `{nonce, cpPublicKeyDER, cpKeyAlg, guestId}`, **signs it with the CP private key**, and returns `{payload, cpSignature}`; the host verifies (a) the **CP signature over payload**, (b) that the `cpPublicKeyDER` in the payload equals the key whose fingerprint is being pinned, and (c) that the nonce equals the one it sent (freshness - no replay). Separately the host signs `{nonce, cpPublicKeyFingerprint}` with **ProvAnchor** and stores that record host-side as the **enrollment attestation** (the independent anchor that later proves the pinned fingerprint was bound at provisioning, not from guest self-report).
  4. **Pinning:** the host pins `sha256(cpPublicKeyDER)` from the verified payload. Because the binding is a signed challenge-response over a host-supplied nonce, a guest that self-reports a key it did not generate (or a swapped key) fails the response signature or the nonce check -> **FAIL**.
  5. **Removal:** the one-time provisioning channel is disabled and its ACL entry removed after enrollment; the ProvAnchor public file stays read-only for audit (hash recorded in the enrollment attestation).
  6. **If the anchor or channel is unavailable -> fingerprint = UNKNOWN/LIMITATION** until a trusted anchor exists (never "recorded at provisioning" by guest self-report). T24 tests both the enrollment attestation (ProvAnchor signature) and the fingerprint match at every import.

- Because the host records the fingerprint **directly at provisioning** (from the provisioning bundle, not the guest), a later swap of the CP key inside the guest is caught by **fingerprint mismatch** against the pinned value (T24 / T4W policy hash recorded the same way).
- **Provisioning step is the trust establishment point**; the guest cannot self-register its own fingerprint.

**Fingerprint verification (at every import):**
- Host compares the CP signature's key against the **pinned fingerprint** recorded at provisioning.
- Match ⇒ signature is from the expected CP; mismatch ⇒ authenticity **FAIL**.

**What the signature proves and does NOT prove (explicit separation — rev 10):**
- **Provenance statement (what CP signing gives):** "this result was produced by a holder of the CP private key." It is a **CP provenance statement**, NOT independent certification of truth.
- **The governing principle is unchanged:** the system that **produces** evidence must NOT be the system that **certifies** it. In this design the **CP produces AND signs** (it is the producer). Therefore the **CP signature alone is NOT certification**.
- **Independent verification remains mandatory:** the **host re-executes** outcome-critical tests, and the **independent reviewer re-derives + signs** (validity). A CP-signed PASS is not VERIFIED until **host re-execution + reviewer** confirm.
- Practically: signature = provenance; host re-execution + reviewer = validity. Both required; neither alone is PASS.

**Residual limitations (recorded):** guest full compromise + CP key theft → detection via pinned fingerprint + host re-execution (a perfect mimic could still evade) ⇒ LIMITATION. Malicious host admin = root-of-trust LIMITATION.
### Verification steps (rev 9, coherent)
1. CP (in guest) records `producerSID` from the **real OS token** and signs `{runId,testId,outcome,artifactHash,producerSID,issuedAtUtc}` with the **in-guest CP signing key** (CP-protected store).
2. On import (host, after detach): host verifies **CP signature** against the **expected fingerprint recorded host-side at build** (public only).
3. Host **re-executes outcome-critical tests** (T4, T11, T15, T19, T20, T21, T23, T24).
4. Reviewer re-derives; mismatch (signature / fingerprint / re-execution) ⇒ authenticity **FAIL**.
5. Guest-authored unverifiable artifacts → **UNTRUSTED/OBSERVED**, never VERIFIED.

### Limits (recorded, never PASS)
- Host cannot read/token-capture the guest after detach — not claimed.
- If guest fully compromised AND CP private key stolen → detection is host-side fingerprint + re-execution; a perfect mimic could still evade ⇒ **LIMITATION**.
- Malicious host admin remains root-of-trust **LIMITATION**.

### Result certificate (rev 10)
- CP produces `{runId, testId, outcome, artifactHash, producerSID, issuedAtUtc, cpSignature}` signed by the **in-guest CP key** (CP-protected).
- Host + reviewer validate: signature valid + expected fingerprint + SID role + host re-execution.

---
## 1. Two strictly separate layers

| | **Layer A — Guest Evidence STAGING** | **Layer B — Host Protected Evidence VAULT** |
|---|---|---|
| Ownership | Guest (test runtime) | Host admin only |
| Trust | **UNTRUSTED** | TRUSTED (host-controlled) |
| Writable by | Guest (agent/runner) — allowed here | **Host admin only** |
| Guest direct access | yes | **NO** |
| Encryption | none / guest-managed | **encrypted at rest** |
| Keys | **no vault key in guest** (CP signing key is in guest, CP-protected — see §0.2) | **vault** recovery key host-side only (§4) |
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
7. Authenticity bind: producer SID (from CP-observed OS token) + CP signature (in-guest CP key, verified vs host-recorded fingerprint — §0.2).
8. Encrypt at rest (**vault recovery key = host-only**; CP signing private key = guest/CP-protected — see §0.2).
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












