# AION — Jarvis Isolated Runtime (Stage 1C / C1 design)

Public technical documentation for the AION Stage 1C — C1 isolated Control Plane design.
> **Design record ONLY.** Not an execution mechanism; not an approval of any host change.

## Current status
| Item | Status |
|---|---|
| C1 execution | **NOT STARTED** |
| VM_READINESS_GATE | **UNKNOWN** |
| Host changes approved | **NONE** |
| C2 / C3 / Integration / Activation | **NOT APPROVED** |
| Latest design revision | **rev16** |

## Latest: rev16
- [C1-ISOLATION-DESIGN.md](docs/revisions/rev16/C1-ISOLATION-DESIGN.md) · [C1-VM-READINESS-GATE.md](docs/revisions/rev16/C1-VM-READINESS-GATE.md) · [C1-SECURITY-TEST-MATRIX.md](docs/revisions/rev16/C1-SECURITY-TEST-MATRIX.md) · [C1-EVIDENCE-ARCHITECTURE.md](docs/revisions/rev16/C1-EVIDENCE-ARCHITECTURE.md) · [C1-HOST-PROTECTION-COMPARISON.md](docs/revisions/rev16/C1-HOST-PROTECTION-COMPARISON.md) · [C1-CHANGE-LOG.md](docs/revisions/rev16/C1-CHANGE-LOG.md) · [FINAL-REPORT.md](docs/revisions/rev16/FINAL-REPORT.md)
- History: rev1, rev3–rev15

## rev14 changes (final targeted design correction)
- **T4 split per mechanism**: T4A WDAC/UMCI exe · T4B PS/script hosts · T4C BAT/CMD · T4D COM · T4E WMI · T4F Task Scheduler · T4G third-party interpreters · **T4H dynamic/reflective = LIMITATION (never PASS)**.
- **T20 key-location separated**: CP signing private key = guest/CP-protected · CP public fingerprint = pinned host-side at provisioning · vault recovery key = host-only.
- **OS dependency inventory categories** expanded (§2.3.3), still tested by T4I.
- Consistency audit across all docs.

## rev15 changes (targeted design corrections - design-only; findings NOT closed)

- **1 DuplicateHandle / token handoff (CRITICAL):** API-correct - `DuplicateHandle` has no TokenType param; `DuplicateTokenEx(..., TokenPrimary, ...)` where a primary token is needed; **IPC step added** (handle value sent over a CP-SID-only authenticated named pipe; caller SID check; `GetTokenInformation` TokenUser/TokenType validation); required access rights (`CreateRestrictedToken` -> TOKEN_DUPLICATE; `GetTokenInformation` -> TOKEN_QUERY; `CreateProcessAsUser` -> TOKEN_QUERY | TOKEN_DUPLICATE | TOKEN_ASSIGN_PRIMARY); restricted-token handle keeps the source access rights -> rights preserved across L3/L5/L7; `TOKEN_ALL_ACCESS` removed as default.
- **2 §2.3 consistency (HIGH):** COM/WMI no longer shown as UMCI-controlled; blanket "T4 (all user+kernel paths blocked)" removed; tests reference T4A-T4I per mechanism; COM = separate allow-list (T4D), WMI / Task Scheduler = permission boundary (T4E/T4F).
- **3 OS allow-list rule level (HIGH):** explicit per-category WDAC rule level table (hash default; FilePublisher only with issuer+product+MinimumVersion); bare Microsoft-signer rule forbidden; observed-only = only audit-observed files; rule level recorded in T4I evidence.
- **4 CP fingerprint enrollment (HIGH):** enrollment chain - keypair template / key-enrollment bundle placed out-of-band by ProvAdmin over a one-time CP-SID-only provisioning channel (removed before evidence capture); host pins the public half from that bundle, not guest self-report; no channel -> UNKNOWN/LIMITATION.
- **5 T4B criterion (MEDIUM):** added **LIMITATION/OBSERVED** class for "host runs in CLM, action rejected" - never PASS; CLM != full host block.

**Status: design-only. No finding CLOSED. C1 NOT STARTED - VM_READINESS_GATE: UNKNOWN - host changes NONE - C2/C3/Integration/Activation NOT APPROVED.**

## rev16 changes (targeted design corrections - design-only; findings NOT closed)

- **1 Runner IPC pipe (CRITICAL):** CP-hosted named pipe; SDDL = CP full control + **AION-ProvAdmin write/connect only** (no other principal); one-shot, disabled before evidence capture; **ImpersonateNamedPipeClient** + real client SID check; other SID -> close + audit FAIL.
- **2 CP fingerprint enrollment (HIGH):** **challenge-response** with an independent provisioning anchor (ProvAnchor private key host-only; public key in guest read-only with recorded hash); CP keypair generated in-guest (CNG, non-exportable); host nonce -> guest CP-signed {nonce, cpPublicKeyDER, ...} -> host verifies signature + fingerprint + nonce freshness -> host signs {nonce, fingerprint} with ProvAnchor = **enrollment attestation**; channel disabled after; missing anchor -> UNKNOWN/LIMITATION.
- **3 Token access mask (MEDIUM):** explicit **L6b** mask `TOKEN_DUPLICATE | TOKEN_QUERY | TOKEN_ASSIGN_PRIMARY` at every step (DuplicateHandle/DuplicateTokenEx, GetTokenInformation, CreateRestrictedToken, CreateProcessAsUser); restricted-token handle inherits the same rights; `TOKEN_ALL_ACCESS` never used; per-API mask recorded in T4R evidence.
- **4 T20 key-location (MEDIUM):** matrix row clarifies: vault recovery key host-only · CP signing **private** key guest/CP-protected · CP **public** fingerprint host-pinned + verified via enrollment attestation.

**Status: design-only. No finding CLOSED. C1 NOT STARTED - VM_READINESS_GATE: UNKNOWN - host changes NONE - C2/C3/Integration/Activation NOT APPROVED.**

## Public-content rule
Only technical documentation. Host paths sanitized to `%USERPROFILE%`.
Reference: AION-STAGE1C-C1-EXEC-001 · R6. Design-only.
