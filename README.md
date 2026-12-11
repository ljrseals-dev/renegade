# Renaissance Protocol Renegade

**By Lewis James Seals Jr. and Laila Star Seals**

Loss-resilient protection for a payload: encrypt once, split the key among custodians (3-of-5), and release to an heir if the owner goes silent. The threat model lives in code (`src/threat_model.hpp`) and is shown live in the UI.

## Repository map

| Path | Contents | Status (this build) |
|------|----------|---------------------|
| `src/`, `web/`, `test/` | C++ engine → WebAssembly (SHA-256, OTP, Shamir GF(256), Dead Man's Float, threat model) | **C++ tests passed** (ASan/UBSan) on 2026-12-11 |
| `reference-js/` | JavaScript reference on audited libraries: AES-256-GCM, Shamir, ML-KEM-768, **Ed25519 owner-authenticated** manifests & shares | Dependencies + tests require `npm install` (network) |
| `docs/whitepaper.md` | Architecture and threat model | Documented |
| `archive/` | v1 prompt materials; v2 scaffold (superseded) | History only |
| `companion/equation-solver/` | SymPy / TI-84 companion project | Separate |

## Quick start

```bash
# C++ engine tests (requires g++)
npm test

# Build Wasm + serve demo UI
chmod +x src/build.sh
./src/build.sh && npm start
# → http://localhost:8080

# JavaScript reference (real post-quantum + owner signatures)
cd reference-js
npm install
npm test
npm start
```

Open `reference-js/standalone_demo.html` for a no-install browser demo of the JS path.

## Security warning

Reference / research code. **Not independently audited.**

- C++ core: not constant-time; no real post-quantum KEM; no share authentication; Float delay is simulated.
- JavaScript reference: real AES-GCM + ML-KEM-768 + Ed25519 owner authentication of package and shares. Float still requires a custodian to withhold the heir blob until RELEASED.
- Do not protect real value until an independent review is complete.

The two implementations use different share formats and are **not interchangeable**.

## Threat model (summary)

See `src/threat_model.hpp` and `docs/whitepaper.md`. High-level:

| ID | Threat | Coverage |
|----|--------|----------|
| T1 | Ciphertext theft | OTP / AES-GCM |
| T2 | Payload tamper | Hash / GCM tag |
| T3 | Quantum on transit key | ML-KEM (JS path) |
| T4 | Device lock-out | Shamir 3-of-5 |
| T5 | Owner incapacitated | Dead Man's Float + heir |
| T6 | < k colluding custodians | Information-theoretic threshold |
| T7 | Share forgery | Owner Ed25519 (JS path) |
| T8–T10 | Timing, XSS, premature release | Partially mitigated / operational |

## Licence

MIT — see LICENSE.

---

*Ars longa, vita brevis.*
