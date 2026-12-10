# AGENTS.md

Operating notes for AI coding agents (Claude Code, Codex, Cursor, Copilot and others) working in this repository. Everything here is derived from the files actually in the tree, so trust it over guesses, and update it when the facts change.

## What this repository is

See `README.md` for the project description.

- Homepage: https://nirholas.github.io/pumpfun-rust-client/
- Source: https://github.com/nirholas/pumpfun-rust-client
- Primary language: Rust
- License: Other (see the LICENSE file)

## Repository layout

- `src/sdk/`: `PumpSdk` instruction builders and quoters (`pump_v2.rs`, `pump_v3.rs`, `pump_amm_ix.rs`, `pump_fees_ix.rs`, `trade_tx.rs`).
- `src/async_client.rs`: `AsyncPumpClient`, behind the `client` feature.
- `src/math/`, `src/pda.rs`, `src/state.rs`, `src/accounts.rs`: quote math, PDA derivation and on-chain account types.
- `src/bin/`: local-validator tooling, built only with the `local-validator` feature.
- `idls/`: program IDLs that `declare_program!` reads at compile time.
- `tests/`: offline tests (`idl_conformance.rs`, quote and builder tests) plus local-validator integration tests marked `#[ignore]`.
- `examples/`: runnable examples, all gated on the `local-validator` feature.
- `artifacts/` and `keys/`: program binaries and public test keypairs for the local validator only. Never fund the keys or reuse them elsewhere.
- `docs/`: the GitHub Pages site (`index.html`) and guides.
- `plugins/pump-rust-client/` and `.claude-plugin/`: a Claude Code plugin that documents the crate.

Tests live in `tests/`. Add or update a test next to the code you change.

## Setup

```bash
cargo build
```

## Commands

| Task | Command |
|---|---|
| test (offline: unit, property, IDL conformance, doctests) | `cargo test --features client` |
| test (against a local validator) | `just build-and-test` |
| lint | `cargo clippy --all-targets --features client -- -D warnings` |
| docs | `RUSTDOCFLAGS="-D warnings" cargo doc --no-deps --features client` |
| format | `cargo fmt` |

`tests/idl_conformance.rs` checks every instruction builder against `idls/`; extend it when you add a builder.

Run the test and lint commands above before you consider a change finished. If a command fails on code you did not touch, say so in your report instead of silently skipping it.

## Conventions

- Commit messages follow Conventional Commits (`type(scope): summary`), matching the existing history.
- Read the surrounding code before adding to it, and match its naming, file organisation and error-handling style.
- Keep `README.md` accurate: if a change alters behaviour, commands or configuration, update the docs in the same commit.
- Do not leave TODO comments, stub functions, placeholder data or commented-out code behind. Finish what you start or leave it out.
- Small, focused commits with a subject line that describes the change, not the act of committing.

## Where to raise things

- Bugs and feature requests: https://github.com/nirholas/pumpfun-rust-client/issues
- Questions and ideas: https://github.com/nirholas/pumpfun-rust-client/discussions
- Security issues: report privately at https://github.com/nirholas/pumpfun-rust-client/security/advisories/new, never in a public issue.
