# AI & Agent Lessons Learned (Rust Sample App)

This page records what we learned about working with AI and autonomous coding agents while building **Rust Sample App** (`sumoward/rust-sample-app`).

## How AI & Agents Interacted with Rust Edition 2024

- **Locked Cargo + Clippy `-D warnings` gives zero-ambiguity CI:** Enforcing `cargo fmt --check`, `cargo clippy --all-targets --locked -- -D warnings`, and `cargo test --locked` left no room for formatting drift or lint regressions.
- **Splitting `src/lib.rs` from `src/main.rs` pays off even in tiny CLIs:** Putting counting logic in `lib.rs` and CLI argument parsing (`clap` derive) in `main.rs` enabled both fast unit tests and end-to-end binary tests (`tests/cli.rs`) covering files, stdin, and `-`.
- **Edge cases matter most in simple specs:** Explicitly testing empty inputs, unterminated final lines, multibyte UTF-8 scalar values, and Unicode whitespace caught ambiguities that a naive `wc` clone misses.

## Verification Boundaries

- **Full local + CI parity:** Because the CLI has zero external runtime dependencies, every behavior verified locally matches GitHub Actions CI identically.

## Practical Takeaways

- **Always pair `lib.rs` + `tests/cli.rs` for Rust CLIs:** Test both internal semantics and real stdin/stdout/exit-code behavior.
- **Spell out Unicode and newline semantics upfront:** "Lines, words, and characters" has multiple valid definitions; document and test the exact rules you choose.
- **Keep `--locked` in CI:** Locking `Cargo.lock` prevents surprise transitive dependency breaks.
