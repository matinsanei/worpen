# Contributing to Worpen

Thank you for contributing to **Worpen**. This guide covers local development setup, coding standards, and the pull request workflow.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Development Setup](#development-setup)
- [Making Changes](#making-changes)
- [Pull Request Process](#pull-request-process)
- [Attribution](#attribution)

---

## Code of Conduct

- Keep discussions focused on technical substance and reproducibility.
- Provide constructive, actionable feedback on code reviews.
- Credit upstream authors and references accurately.

---

## Development Setup

### Prerequisites

- **Rust 1.80+**: [Install Rust](https://rustup.rs/)
- **Git**: [Install Git](https://git-scm.com/)

### Fork and Clone

```bash
git clone https://github.com/YOUR_USERNAME/worpen.git
cd worpen
git remote add upstream https://github.com/matinsanei/worpen.git
```

### Build and Test

```bash
cd backend
cargo build
cargo test --all-features
cargo clippy --all-targets --all-features -- -D warnings
cargo fmt --all -- --check
```

### Start Development Server

```bash
cd backend
cargo run --bin worpen -- serve
```

---

## Making Changes

### Branching

```bash
git checkout -b feat/your-feature-name
# or
git checkout -b fix/issue-description
```

### Guidelines

- **Rust Code:** Follow the [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/), keep `cargo fmt` clean, and pass `cargo clippy -- -D warnings`.
- **Documentation:** All repository documentation must be written in clear English without emojis. Update [docs/README.md](docs/README.md) when adding new guides.
- **Commit Messages:** Follow [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `docs:`, `test:`, `refactor:`).

---

## Pull Request Process

### Pre-Submission Checklist

- [ ] `cargo test --all-features` passes
- [ ] `cargo clippy --all-targets -- -D warnings` passes with zero warnings
- [ ] `cargo fmt --all -- --check` passes
- [ ] Documentation under `docs/` is updated if behavior changed
- [ ] No secrets, tokens, or `.env` files are staged

### Opening a PR

1. Push your branch to your fork.
2. Open a Pull Request against `main` on [matinsanei/worpen](https://github.com/matinsanei/worpen).
3. Describe the root cause, verification steps, and any breaking changes.

---

## Attribution

Derivative works must preserve attribution to **Matin Sanei** in accordance with the [LICENSE](LICENSE) file.

---

## Contact

- Issues: [GitHub Issues](https://github.com/matinsanei/worpen/issues)
- Email: `saneimatin33@gmail.com`
