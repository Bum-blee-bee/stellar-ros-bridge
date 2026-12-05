# Drips Wave submission readiness — Stellar ROS Bridge

A ROS 2 node (`rclrs`) that observes robot tasks and settles them on Stellar:
the robot publishes task state, the bridge records completion on-chain, and a
Soroban escrow contract releases payment.

**Readiness in one line:** ready to submit. Checklist complete, workspace and
escrow contract build/test in CI, and a curated set of unassigned `Stellar Wave`
issues is in place.

## Why this fits the Drip / Stellar Wave maintainer program

- **Novel Stellar surface.** Robotics settlement is a concrete, non-generic use
  of Soroban escrow.
- **Two-language, clear boundaries.** Rust bridge + Soroban contract with
  bounded, well-described tasks.
- **Real tests.** Unit tests plus contract tests, with a CI `ros` job.

## What is already in place

- README, LICENSE, SECURITY, CODE_OF_CONDUCT, CONTRIBUTING, ROADMAP, CHANGELOG,
  CODEOWNERS, `.editorconfig`, `.gitignore`, Dependabot, CI/security workflows.
- Bug/feature issue templates and a PR template.
- `cargo fmt`/`clippy`/test jobs plus a contract test job.
- `good first issue`, `help wanted`, `complexity:` and `area:` labels.

## Gaps (and how this plan closes them)

- **Wave label applied** — the `Stellar Wave` label now tags the curated issues
  below (it existed but was unaligned).
- **Repository topics** — set to Stellar/Soroban/ROS/robotics terms.
- **Security baseline** — `cargo audit`/`cargo deny` findings are now explicit,
  time-boxed suppressions tracked in
  [#94](https://github.com/Bum-blee-bee/stellar-ros-bridge/issues/94) instead of
  leaving the jobs ambiguous.

## Wave issue plan

Curated issues labelled `Stellar Wave`:

- **Good first issue**
  - [#9](https://github.com/Bum-blee-bee/stellar-ros-bridge/issues/9) — Add a
    `TaskId` newtype with validation (`area: core`, trivial)
  - [#17](https://github.com/Bum-blee-bee/stellar-ros-bridge/issues/17) — Add a
    bounded `Metadata` JSON map type (`area: core`, trivial)
  - [#42](https://github.com/Bum-blee-bee/stellar-ros-bridge/issues/42) — Add a
    secret-key loader with redaction (`area: stellar`, security)
  - [#37](https://github.com/Bum-blee-bee/stellar-ros-bridge/issues/37) — Guard
    against mainnet use in tests and local runs (`area: contracts`, security)
- **Settlement & tests**
  - [#76](https://github.com/Bum-blee-bee/stellar-ros-bridge/issues/76) — Local
    Soroban sandbox integration test with Stellar Quickstart
  - [#59](https://github.com/Bum-blee-bee/stellar-ros-bridge/issues/59) — Retry
    and backoff for settlement failures

The `cargo audit`/`cargo deny` baseline is tracked in
[#94](https://github.com/Bum-blee-bee/stellar-ros-bridge/issues/94); suppressions
there are temporary and must carry a removal date.

## Maintainer commitments

- New issues triaged and labelled within **2 business days**.
- Pull requests get a first review within **3 business days**.
- Every Wave issue carries acceptance criteria and a verification command
  (`cargo test`, a focused contract test, or a CI job).
- One issue per pull request; assign yourself before starting.

## Before submitting

- Confirm the `Stellar Wave` label is applied to the issues above.
- Confirm CI is green on `main` (including the `ros` and contract jobs).
- Confirm repository topics are set.
