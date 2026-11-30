# Drips Wave submission readiness

## Repository

- **Repository:** `Bum-blee-bee/stellar-ros-bridge`
- **Default branch:** `main`
- **License:** Apache-2.0
- **Program:** Stellar Wave (Drips)

## What this project is (scope)

Stellar ROS Bridge connects **ROS 2 robots** to the **Stellar** network. A robot
advertises a capability, a requester escrows a reward in a Soroban contract, the
robot executes the task and submits proof, and the reward is released on-chain
when the proof is accepted.

The repository is a Rust workspace plus one Soroban contract:

- `crates/bridge-core` — domain types, the task state machine, the
  `Transport` / `Settlement` / `Clock` traits, mocks, and the `BridgeNode` driver
  (no I/O).
- `crates/ros-bridge` — the portable `rosbridge` WebSocket transport and the
  native `rclrs` transport (behind the `ros` feature).
- `crates/stellar-bridge` — a Soroban RPC settlement client for the deployed
  `TaskEscrow` contract.
- `crates/bridge-node` — the runnable node: config, `--demo` lifecycle, health
  server.
- `crates/example-robot` — a reference robot `TaskExecutor` plus a simulated
  robot binary.
- `contracts/task-escrow` — the escrow contract (requester/executor auth,
  deadlines, proof digests, release/refund) and its tests.

### In scope for a Wave

- Task-state-machine and domain correctness in `bridge-core`.
- ROS 2 transport work (`rosbridge`, `rclrs`), message definitions, and QoS.
- Stellar settlement hardening: proof verification, replay protection, dispute
  path, fee-bump, and contract fuzz/negative tests.
- Node reliability: graceful shutdown, retry/backoff, metrics, tracing.
- Documentation, examples, and CI improvements that are genuinely Wave-sized.

### Out of scope (non-goals)

- Multi-chain settlement.
- A hosted dashboard or managed service.
- Real-money (mainnet) operation before the **M4 hardening** milestone is done.

## Maintenance evidence

- **CI** (`.github/workflows/ci.yml`): `cargo fmt`, `cargo clippy -D warnings`,
  workspace tests, contract tests + deployable wasm build, a ROS 2 Jazzy
  `rclrs` build/test job, and a `cargo doc` job with broken-link denial.
- **Security** (`.github/workflows/security.yml`): secret scan, dependency
  review on PRs, and scheduled `cargo audit` / `cargo deny`.
- **Release** (`.github/workflows/release.yml`): tagged artifact builds.
- **Community files:** `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`,
  issue templates (including the Wave task template), pull request template,
  `CODEOWNERS`, Dependabot, and `.editorconfig`.
- **Documentation:** architecture, threat model, ADRs, glossary, message format,
  issue guide, and releasing guide under `docs/`.
- **Living backlog:** `.wave/issues.md` plus GitHub issues labelled
  `Stellar Wave` with `complexity:` and `area:` labels.

## Wave issue plan

Every Wave issue is written with `docs/issue-guide.md`: motivation, scope,
acceptance criteria, suggested execution, and a test/commit plan. Points follow
the program convention (**Trivial = 100**, **Medium = 150**, **High = 200**).

- Wave-sized, unassigned issues are grouped in `.wave/issues.md`.
- `good first issue` marks genuine entry points (for example `.editorconfig`,
  CODEOWNERS, Dependabot, a bounded `Metadata` map, `TaskId` validation).
- Assignment is required before starting; one issue per pull request.

## Before submitting

- Link this file in the Drips Wave application.
- Keep the `Stellar Wave` issue list current; close or relabel anything that is
  already implemented.
- Keep CI green on `main` so reviewers see a healthy default branch.
- Treat the `cargo audit` / `cargo deny` jobs as advisory until the baseline is
  clean, then promote them to required status checks.
