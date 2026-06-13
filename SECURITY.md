# Security

GLF is a security project at foundation stage. The current repository contains design documents and operating doctrine. Runtime security guarantees will only apply once the Rust implementation and test suite exist.

## Security Principles

- Deterministic kernel authority.
- LLMs and ML models provide signals, not root decisions.
- Least privilege by default.
- Deny unsafe ambiguity.
- Append-only traces.
- Replay before enforcement.
- Human approval for high-impact adaptive repair.
- No silent privilege expansion.

## Reporting

Until a formal disclosure process is published, please avoid posting exploitable implementation details in public issues once code exists.

For now, use GitHub issues for design-level security discussion, threat model gaps, and documentation improvements.

## Scope

In scope:

- Threat model gaps.
- Unsafe repair assumptions.
- Policy bypass risks.
- Trace integrity concerns.
- Adapter trust-boundary concerns.

Out of scope for this foundation stage:

- Runtime vulnerability claims before runtime code exists.
- Claims that depend on unimplemented modules.

