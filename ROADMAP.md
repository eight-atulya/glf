# Roadmap

GLF is being built as infrastructure: small trusted core first, adapters second, intelligence third, controlled repair after proof.

## Phase 0: Foundation

- Define the architecture.
- Define the kernel doctrine.
- Define the adoption model.
- Define agent and developer operating rules.
- Publish the project as a public foundation.

## Phase 1: Rust Kernel

- Create Rust workspace.
- Implement typed `Event`, `Policy`, `Capability`, `Decision`, and `Trace`.
- Add deterministic policy evaluation.
- Add append-only JSONL trace sink.
- Add baseline tests for allow, block, redact, quarantine, and escalate.

## Phase 2: First Adapters

- HTTP middleware adapter.
- OpenAI-compatible proxy adapter.
- WASM boundary exploration.
- CLI for evaluating and replaying traces.

## Phase 3: Security Engines

- Prompt inspection engine.
- Tool-call inspection engine.
- Secret and sensitive data detector.
- Tenant-boundary detector.
- Generated command and API action evaluator.

## Phase 4: Replay And Repair

- Replay historical traces against policy changes.
- Generate candidate policy repairs.
- Run adversarial fixtures.
- Stage repairs in shadow mode.
- Require approval for high-impact enforcement.

## Phase 5: Adoption Layer

- Python bindings.
- Node.js bindings.
- Kubernetes sidecar path.
- OpenTelemetry export.
- SIEM-friendly JSONL/webhook export.
- Public examples for common AI application stacks.

## North Star

A team should be able to integrate GLF into an existing LLM application in under one day, observe real traffic safely, and graduate into enforcement with evidence.

