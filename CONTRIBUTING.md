# Contributing to maclet

Thank you for your interest in contributing to **maclet**!

## Prerequisites

- macOS on Apple Silicon (for Virtualization Framework support)
- Rust stable toolchain (`rustup`)
- `make`

## Local Development

```bash
# Type-check the entire workspace
make check

# Build and ad-hoc codesign with virtualization entitlements
make build

# Run unit tests
cargo test --workspace --bins --lib

# Run full test suite (including VM boot E2E test)
make test
```

## Submitting Changes

1. Fork the repository and create a branch from `main`.
2. Make focused changes and ensure `cargo check --workspace`, `cargo clippy --workspace --lib --bins`, and unit tests pass.
3. Open a pull request describing what changed and how you tested it.

## License

By contributing, you agree that your contributions will be licensed under the [Apache License 2.0](LICENSE).
