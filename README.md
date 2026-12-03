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

## Current implementation (December 3, 2026)

The corporate website prototype is proposed in [PR #1](https://github.com/atto-holdings/atto-holdings.github.io/pull/1). Public deployment and executed validation remain unverified.

## Readiness

Development only. Use synthetic data and simulated funds; no production, custody, licensing or regulated-service claims until independently approved.

## Ownership and integration boundaries

Public research communication only; `ah-holdings` supplies approved product scope, and product repositories supply accurate capability descriptions. No connection to ledger, wallet or identity services is needed for the static site.

## Implementation baseline and next milestones

A static prototype was proposed in PR #1; this document does not assert public deployment or product availability.

Review accessible HTML/CSS, legal branding and disclosures; add static-site tests; deploy only after content approval. Do not collect customer information.

Keep the status and links current when a contract or milestone changes. All examples and tests must use synthetic data; no live financial operations.

## Engineering context and integration contract

**Layer:** Public communications. Corporate governance approves product claims; product repositories supply accurate capability facts. The website is not a banking application.

### Representative scenario

A visitor reads about startup financing: clearly identify proposed loan terms and research-only status, with no application or payment collection.

### Next acceptance gate

Validate accessibility, static assets, links, disclosures and deployment status.

### Contribution and evidence

Keep the existing current-status section accurate. Review the [engineering charter](https://github.com/atto-holdings/.github/blob/main/AGENTS.md), [group architecture](https://github.com/atto-holdings/atto-holdings-docs) and [production gates](https://github.com/atto-holdings/ah-holdings/blob/main/PRODUCTION-GATES.md). This scenario is a target, not an assertion that it executes today. Changes must preserve privacy, explicit authorization and synthetic-only operation. No Python.

## Cross-organization finance collaboration

- **Design peer:** [atto-xo.github.io](https://github.com/atto-xo/atto-xo.github.io). Compare public descriptions and clear research versus regulated-service readiness.
- **Local integration:** Use the related repositories and ownership boundaries above as planned contracts, not as proof of existing imports.
- **[Questor Ledger](https://github.com/questor-ledger):** candidate for a design comparison; inventory and interfaces remain unverified.
- **Evidence:** Exchange reviewed synthetic fixtures and versioned contracts only, with source revisions, negative cases and executed results. Do not exchange customer records, secrets, licensed feeds or balance access. Collaboration is proposed, not implemented or production-qualified.
