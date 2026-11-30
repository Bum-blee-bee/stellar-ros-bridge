# Roadmap

The detailed, per-milestone plan lives in [`docs/roadmap.md`](docs/roadmap.md).
This file is the short, top-level view. Each milestone lists an outcome, not a
date, and is sliced into Wave-sized issues in [`.wave/issues.md`](.wave/issues.md).

## M0 — Foundation (done)

A compiling workspace with a stable domain model and CI.

- [x] `bridge-core` domain types and error model with round-trip tests
- [x] Repository scaffolding and CI (`fmt` / `clippy` / `test`)
- [x] Architecture docs and local development setup

## M1 — Task lifecycle off-chain (done)

The full lifecycle works with mocks — no chain, no robot.

- [x] `Transport` / `Settlement` traits
- [x] `BridgeNode` state machine (`Announced → … → Settled`) with unit tests
- [x] Mock transport and mock settlement used in integration tests

## M2 — Stellar settlement

A task can be escrowed and released on **testnet**.

- [x] `TaskEscrow` Soroban contract with the documented invariants
- [x] `stellar-bridge` client: create / accept / proof / release / refund / state
- [x] Offline request-construction, status-parsing, and error-mapping tests
- [x] Manual testnet smoke binary and a verified testnet deployment
- [ ] End-to-end test against a local Soroban sandbox ([#76](https://github.com/Bum-blee-bee/stellar-ros-bridge/issues/76))

## M3 — ROS 2 integration

A real ROS 2 node drives the lifecycle.

- [x] `rosbridge` JSON-over-WebSocket transport (portable, default feature)
- [x] `rclrs` transport behind the `ros` feature
- [x] CI job that builds and tests `ros-bridge --features ros` under ROS 2 Jazzy
- [x] Reference robot package and `TaskExecutor` implementations
- [ ] Real `rosbridge_suite` integration test ([#74](https://github.com/Bum-blee-bee/stellar-ros-bridge/issues/74))

## M4 — Hardening

Safe enough for a pilot fleet.

- [ ] Dispute resolution path and maintainer review flow (`#28`)
- [ ] Proof signature verification and replay protection (`#25`, `#33`)
- [ ] Fuzz / negative tests for escrow math (`#32`)
- [ ] Observability: tracing spans and metrics (`#57`, `#58`)
- [ ] Graceful shutdown and resume-from-chain (`#60`, `#75`)

## Non-goals (for now)

- Multi-chain settlement.
- A hosted service or dashboard.
- Real-money (mainnet) operation before M4 is complete.

## How to get involved

1. Read [`CONTRIBUTING.md`](CONTRIBUTING.md) and [`docs/issue-guide.md`](docs/issue-guide.md).
2. Browse issues labelled [`Stellar Wave`](https://github.com/Bum-blee-bee/stellar-ros-bridge/labels/Stellar%20Wave) or `good first issue`.
3. Comment on the issue you want and wait to be assigned before opening a PR.
