Welcome to the rust-sample-app wiki!
# Rust Sample App — Wiki

Welcome to the documentation Wiki for **Rust Sample App** (`rust-sample-app`), a small **Rust (edition 2024)** command-line tool that counts lines, words, and characters in UTF-8 text.

Part of Brian Ward's open learning lab at **[sumoward.github.io](https://sumoward.github.io)** — exploring clean Rust CLI ergonomics (`clap` derive), Unicode-aware counting, and strict `clippy`/`rustfmt` CI checks.

## Quick Navigation

- **[Structure and Run](Structure-and-Run)** — File layout (`Cargo.toml`, `src/main.rs`, `src/lib.rs`, `tests/cli.rs`), CLI usage, counting semantics, and `cargo` CI checks

- **[AI & Agent Lessons Learned](AI-Lessons-Learned)** — Strict Cargo/Clippy/rustfmt gates, Unicode counting edge cases, and small-CLI verification

## What Was Explored Here

- Building a focused UTF-8 `wc`-style CLI in **Rust edition 2024** with `clap = "4.5"` (`derive` feature)
- Handling both file paths and standard input (no arguments or `-`), counting unterminated final lines, Unicode whitespace word boundaries, and Unicode scalar values
- Enforcing `cargo fmt --check`, `cargo clippy --all-targets --locked -- -D warnings`, and `cargo test --locked` in GitHub Actions