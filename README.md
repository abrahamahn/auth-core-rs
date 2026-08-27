# auth-core-rs

This repository contains only Rust crates and language-neutral JSON conformance fixtures. It has
no npm, Node.js, or TypeScript build dependency.

The central `auth-core` crate is a dependency-free Rust library for deterministic authentication
decisions. It covers password assessment, refresh-credential classification, session lifetime and
eviction, session binding, credential epochs, account lockout, progressive delay, one-time
credential decisions, and secret-safe audit event contracts. It also provides MFA factor
selection, assurance derivation, freshness-aware step-up policy, and decoded challenge decisions.

The sibling `rust-*` directories contain the Rust cryptography, JWT, OAuth, Argon2, TOTP, and
WebAuthn adapter crates.

It deliberately excludes HTTP, cookies, JWTs, password hashing, OAuth/WebAuthn providers,
persistence, product roles, authorization policy, notifications, and device presentation.

Strength and crack-time estimates are advisory. Applications must supplement the built-in common
password screening with their own current breached-password blocklist before accepting a password.

```sh
cargo build --all-targets
cargo check --all-targets
cargo clippy --all-targets -- -D warnings
cargo test --all-targets
cargo doc --no-deps
```
