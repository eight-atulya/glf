# Contributing

GLF is being designed as serious security infrastructure for AI-era applications.

Contributions should make the system clearer, safer, easier to integrate, or easier to verify.

## Contribution Principles

- Keep the kernel small.
- Prefer typed boundaries over loose strings.
- Prefer deterministic enforcement over model-only judgment.
- Add traceability to every security-relevant decision.
- Design for replay and rollback.
- Keep adoption friction low.
- Do not introduce silent privilege expansion.

## Before Adding A Feature

Ask:

- What action can this affect?
- What capability does it require?
- What policy evaluates it?
- What trace proves it?
- What happens if it is wrong?
- Can it be replayed?
- Can it be rolled back?

If those answers are unclear, the design needs more work.

## Current Stage

The project is at foundation stage. The highest-value contributions are:

- sharper threat modeling
- clearer policy semantics
- Rust workspace design
- adapter design
- replay and trace schema design
- adversarial fixture ideas

