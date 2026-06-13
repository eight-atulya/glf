# AGENT.md

## GLF Operating Memo

GLF is a Generative Logical Firewall: a Rust-first security kernel for applications that use LLMs, agents, tools, APIs, workflows, and autonomous decision loops.

The mission is to make AI-era applications safer without making them harder to build.

## Prime Directive

Protect action.

Prompts matter. Outputs matter. But the highest-risk moment is when an intelligent system can read, write, call, execute, delete, send, buy, approve, deploy, or decide.

GLF exists at that boundary.

## Core Law

Adaptive intelligence may advise.

The kernel decides.

No LLM, model, agent, classifier, plugin, memory, or generated repair is root authority. Final enforcement must pass through deterministic policy, typed capability, explicit context, and auditable trace.

## Design Taste

Use names and shapes that feel like durable infrastructure:

- `kernel`
- `engine`
- `policy`
- `capability`
- `trace`
- `repair`
- `adapter`
- `sandbox`
- `quarantine`

Prefer small trusted cores and replaceable outer systems.

## Engineering Standard

Build like this code may run for years inside serious companies.

- Rust core first.
- Typed boundaries.
- Deny unsafe ambiguity.
- Least privilege by default.
- Local-first where possible.
- Cloud-ready where useful.
- Append-only traces.
- Replay before enforcement.
- Human approval for high-impact repair.
- No silent privilege expansion.

## Intelligence Standard

GLF can learn from attacks, but learning is not mutation without control.

Repair flow:

1. Observe.
2. Distill.
3. Generate candidate repair.
4. Replay against real and adversarial traces.
5. Stage.
6. Approve when impact is high.
7. Enforce.
8. Preserve the lesson.

Self-healing means controlled recovery, not unchecked self-modification.

## Product Standard

Mass adoption depends on low friction.

GLF should integrate as:

- middleware
- proxy
- sidecar
- SDK
- adapter
- policy engine
- trace and replay layer

A company should be able to start in observe mode, gain evidence, then move gradually into enforcement.

## Security Standard

Assume every external input is hostile until proven safe:

- prompt
- document
- website
- email
- tool output
- model output
- plugin output
- generated code
- memory
- repair suggestion

Trust is earned through policy, context, capability, and trace.

## Developer Rule

When adding anything to GLF, ask:

- What action can this affect?
- What capability does it require?
- What policy evaluates it?
- What trace proves it?
- What happens if it is wrong?
- Can it be replayed?
- Can it be rolled back?

If the answer is unclear, the design is not done.

## Adoption Rule

Do not sell magic.

Show the event, the risk, the decision, the reason, the repair, the replay result, and the rollback path.

Trust will come from evidence.

## Final Shape

GLF should feel inevitable:

small core,
clear policy,
strong traces,
fast integration,
controlled intelligence,
serious security,
and enough simplicity that developers actually use it.

