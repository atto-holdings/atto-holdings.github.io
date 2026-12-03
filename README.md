# atto-holdings.github.io

Public corporate website for Atto Holdings.

## Mission and scope

Present the group and products accurately; distinguish proposed from available services. These are target capabilities, not a claim of current implementation.

## Repository relationships

- [ah-holdings](https://github.com/atto-holdings/ah-holdings)
- [ah-bank.rs](https://github.com/atto-holdings/ah-bank.rs)
- [ah-financial.rs](https://github.com/atto-holdings/ah-financial.rs)
- [ah-pay.rs](https://github.com/atto-holdings/ah-pay.rs)
- [ah-wealth.rs](https://github.com/atto-holdings/ah-wealth.rs)

Organization policy: [.github](https://github.com/atto-holdings/.github). Architecture: [atto-holdings-docs](https://github.com/atto-holdings/atto-holdings-docs). These links describe intended boundaries, not necessarily existing Cargo dependencies.

## Engineering and verification

Rust 2024 for Rust code; no Python source, scripts or tooling. For initialized Cargo projects: `cargo fmt --all -- --check`, `cargo clippy --all-targets --all-features -- -D warnings`, `cargo test --all-targets --all-features`. Add repository-specific invariant and integration tests; apply organization checks to non-Cargo repositories.

## Readiness

Development only. Use synthetic data and simulated funds; no production, custody, licensing or regulated-service claims until independently approved.
