# Structure and Run

## Repository Layout

| Path | Purpose |
| --- | --- |
| `Cargo.toml`, `Cargo.lock` | Package `rust-sample-app` (`v0.1.0`, Rust edition `2024`, dependency `clap 4.5` with `derive`) |
| `src/main.rs` | CLI argument parsing and stdin / file input dispatch |
| `src/lib.rs` | Core UTF-8 line, word, and Unicode scalar character counting logic |
| `tests/cli.rs` & `tests/fixtures/` | CLI integration tests (including `tests/fixtures/sample.txt`) |
| `.github/workflows/ci.yml` | **CI** workflow running `rustfmt`, `clippy`, and `cargo test --locked` |

## Run It

Requires **stable Rust and Cargo** (`rustup`). Pass a file path or pipe text on `stdin` (no path or `-` reads standard input to EOF):

```sh
cargo run -- tests/fixtures/sample.txt
printf 'hello world\n' | cargo run
cargo run -- --help
```

Example output for `printf 'hello world\n' | cargo run`:

```text
Lines: 1
Words: 2
Characters: 12
```

### Counting Rules

- **Lines:** An unterminated final line counts as a line.
- **Words:** Separated by Unicode whitespace.
- **Characters:** Unicode scalar values (including whitespace and line endings).

## Verification & CI

```sh
cargo fmt --check
cargo clippy --all-targets --locked -- -D warnings
cargo test --locked
```

`.github/workflows/ci.yml` (**CI**) runs all three commands automatically on pushes to `master` and pull requests.