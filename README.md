# Predichain Contracts

Soroban smart contracts for Predichain's telemetry verification and proof-anchoring pipeline.

## Components

- `initialize` — sets the admin authorized to register nodes.
- `register_node` — registers a node and its Ed25519 public key.
- `open_telemetry_session` — opens a temporary telemetry session with a ledger TTL.
- `anchor_workflow_proof` — promotes a session's proof to persistent storage and emits a `proof` event.
- `get_proof` / `get_node` — read anchored proofs and node records.

## Development

```bash
cargo test
cargo build --release --target wasm32-unknown-unknown
```

The `proof` event emitted by `anchor_workflow_proof` is consumed by
[Predichain-Backend](https://github.com/Predichain/Predichain-Backend).
