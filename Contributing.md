# Contributing

Thank you for contributing to lityogit!

## Development Setup

```bash
# Fork and clone
git clone https://github.com/YOUR-USERNAME/lityogit.git
cd lityogit

# Install pre-commit hooks
cargo install cargo-checkmate
cargo checkmate install

# Run tests
cargo test

# Run with live reload
cargo install cargo-watch
cargo watch -x run
```

## Code Style

- `rustfmt` (enforced in CI)
- `clippy` (warnings as errors)
- Conventional commits: `feat:`, `fix:`, `refactor:`, `docs:`, `test:`, `chore:`

## Pull Request Process

1. **Open an issue** first for significant changes
2. **Branch** from `main`: `git checkout -b feat/your-feature`
3. **Write tests** for new functionality
4. **Update docs** if needed (wiki + code comments)
5. **Ensure CI passes**: `cargo test && cargo clippy && cargo fmt --check`
6. **Open PR** with clear description and linked issue

## Project Structure

```
src/
├── main.rs           # Entry point
├── config.rs         # Configuration
├── db/               # Database layer
├── git/              # Git operations
├── web/              # Web UI (templates, handlers)
├── api/              # REST API
├── auth/             # Authentication
├── middleware/       # Actix middleware
├── model/            # Data models
└── error.rs          # Error types
```

## Testing

```bash
# Unit tests
cargo test

# Integration tests (requires DB)
cargo test --test integration

# Specific test
cargo test test_name
```

## Reporting Bugs

Use the [issue template](https://github.com/Basheer-io/lityogit/issues/new/choose) with:
- Steps to reproduce
- Expected vs actual behavior
- Environment (OS, Rust version, DB version)
- Logs/error messages

## Feature Requests

Open an issue with:
- Use case / problem statement
- Proposed solution
- Alternatives considered
- Willingness to implement
