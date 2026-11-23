# fogaudit – decentralized CPS data auditing (Algebraic Signature + Circom/Groth16)

Terminal-only demo of the paper's protocol. You play every role: Client, CSP, Edge device,
Proxy, Blockchain. Every step is printed, from the file you give as input to how it is
stored and how it is verified.

The zkSNARKs are real:
* circuits: `zk/circuits/auditlib.circom` (circom 2.1.4, circomlib Poseidon, algebraic signature)
  - C1 `TagCircuit(N,S)`  – tag verification (metadata registration)
  - C2 `PoPCircuit(S)`    – proof of possession (periodic audit)
* proof system: Groth16 over BN254 (snarkjs 0.7). Verification keys are used by the simulated
  smart contract; Solidity verifiers are exported to `build/contracts/`.
* Rust computes Poseidon with `light-poseidon`, which matches circomlib's constants.

## Requirements
* Rust (https://rustup.rs) and Node.js >= 18

## Run
    cd zk && npm install && cd ..
    cargo run --release -- abc.txt                        # or any file up to 64 blocks (1792 bytes)
    cargo run --release -- abc.txt --detail 8             # explain every block and tag
    cargo run --release -- abc.txt --rounds 5 --pct 50
    cargo run --release -- abc.txt --corrupt 2 --pct 100  # edge device loses data -> no valid proof
    cargo run --release -- abc.txt --step                 # press Enter between phases
    cargo run --release -- abc.txt --rebuild              # redo circuit compile + Groth16 setup

First run compiles the circuits and runs the Groth16 setup (about 15 s). Results are cached in `build/`.

## Folders created while running
    csp_storage/<file>/<file>          archival copy at the CSP
    edge_storage/<file>/blocks/*.bin   raw blocks on the edge device
    edge_storage/<file>/tags.txt       index, Poseidon hash, algebraic tag
    edge_storage/<file>/key.secret     edge device's secret AS key K
    build/                             r1cs, wasm, .zkey, vkey.json, proofs, Solidity verifiers

## Honest limitations
* `ptau/pot14_final.ptau` was generated locally with ONE contribution (supports 2^14 constraints).
  Fine for a demo, not a trusted multi-party ceremony. Bigger files need a bigger ptau
  (generated automatically, takes minutes).
* The blockchain and smart contracts are simulated in Rust; the Groth16 verification they do is real.
* Circuit C1 covers the whole file, so the demo limits files to 64 blocks of 28 bytes.
# fog_audit_urop
