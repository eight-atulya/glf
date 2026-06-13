# GLF Foundation Design

## 1. One-Line Thesis

GLF is a Rust-first generative logical firewall that protects LLM-enabled applications by combining deterministic policy enforcement, runtime behavior tracing, attack learning, and controlled self-repair.

## 2. Why GLF Exists

Modern applications are becoming agentic. They call LLMs, tools, APIs, databases, browsers, schedulers, queues, file systems, and internal services. The old security boundary was mostly network, identity, and application code. The new boundary is intent.

The risk is no longer only "can this user access this endpoint?" The risk is also:

- Can this prompt make the model reveal secrets?
- Can this agent call the wrong tool with valid credentials?
- Can an attacker chain harmless actions into a harmful workflow?
- Can generated code, SQL, shell, or API calls escape policy?
- Can a model be socially engineered into ignoring business rules?
- Can a tenant, role, or data boundary be crossed indirectly?
- Can a compromised plugin teach the system a bad pattern?

GLF exists to become the control layer between generative systems and the actions they can take.

## 3. Design Doctrine

GLF should borrow from proven military-grade security discipline without pretending that any adaptive system is magically unbreakable.

The doctrine:

- **Deterministic core, generative edge:** the kernel makes final decisions through typed policy, capabilities, and verified state. LLMs can advise, classify, summarize, and draft repairs.
- **Defense in depth:** every request passes through multiple independent checks: identity, capability, context, data sensitivity, action risk, history, and anomaly score.
- **Least privilege by construction:** tools, prompts, API calls, and workflows receive only the minimum capability required for the current action.
- **Deny unsafe ambiguity:** unclear intent, missing context, policy conflict, or low-confidence repair defaults to block, quarantine, or human review.
- **Tamper-evident memory:** every policy change, attack signature, model judgment, override, and repair is logged as an append-only trace.
- **Recoverability over perfection:** assume attacks will happen. Contain blast radius, learn from the event, generate a patch, test it, and roll it out safely.
- **Human command authority:** adaptive repair cannot silently grant broader power. High-impact policy changes require approval or pre-authorized guardrails.

## 4. System Shape

GLF is composed of a small trusted kernel and replaceable engines around it.

```text
Application / Agent / LLM / API / Tool
        |
        v
GLF Adapter Layer
        |
        v
GLF Kernel
  - identity context
  - capability graph
  - policy evaluator
  - risk classifier
  - decision ledger
        |
        +--> Engine Layer
        |      - prompt inspection
        |      - tool-call inspection
        |      - data boundary detection
        |      - anomaly detection
        |      - policy simulation
        |
        +--> Repair Layer
        |      - incident distillation
        |      - candidate policy generation
        |      - replay tests
        |      - staged deployment
        |
        v
Allow / Block / Redact / Sandbox / Quarantine / Escalate
```

## 5. Naming Model

The project should use names that feel close to systems programming.

- **Kernel:** the small trusted core that evaluates requests and emits decisions.
- **Engine:** pluggable intelligence modules that inspect prompts, actions, data, and behavior.
- **Policy:** typed rules that define allowed and denied behavior.
- **Capability:** explicit permission to perform an action under constraints.
- **Trace:** immutable record of input, context, decision, and outcome.
- **Repair:** controlled policy or configuration change produced after analysis.
- **Adapter:** integration layer for frameworks, APIs, runtimes, and protocols.
- **Sandbox:** isolated execution or evaluation space for risky operations.
- **Quarantine:** holding state for suspicious request, output, tool call, or generated artifact.

## 6. Kernel Responsibilities

The kernel must stay small, testable, deterministic, and hard to bypass.

Core responsibilities:

- Normalize every request into a typed `Event`.
- Attach `IdentityContext`, `TenantContext`, `SessionContext`, and `DataContext`.
- Resolve capabilities for the actor and requested action.
- Evaluate policy with deterministic semantics.
- Ask engines for risk signals where needed.
- Produce one decision: `Allow`, `Block`, `Redact`, `Sandbox`, `Quarantine`, or `Escalate`.
- Write an append-only trace.
- Expose stable Rust APIs and FFI boundaries.

The kernel should not:

- Trust raw LLM output as authority.
- Mutate policy without a staged repair process.
- Hide decisions inside opaque model responses.
- Require application rewrites for basic adoption.

## 7. Engine Responsibilities

Engines are replaceable modules. They can be deterministic, statistical, ML-based, or LLM-assisted.

Initial engine categories:

- **Prompt Engine:** detects prompt injection, jailbreak attempts, policy conflict, hidden instructions, and role confusion.
- **Action Engine:** evaluates tool calls, API calls, shell commands, file operations, SQL, code execution, and workflow transitions.
- **Data Engine:** classifies secrets, credentials, PII, customer data, regulated data, tenant boundaries, and internal-only context.
- **Behavior Engine:** detects anomaly patterns across sessions, users, agents, tools, tenants, and time.
- **Policy Engine:** evaluates rules, capability graphs, ABAC/RBAC constraints, and contextual conditions.
- **Repair Engine:** converts incidents into candidate signatures, policy patches, regression tests, and rollout plans.

## 8. Self-Healing Model

Self-healing must be controlled like a secure release pipeline.

Repair lifecycle:

1. **Observe:** capture the suspicious event, context, decision, and outcome.
2. **Distill:** reduce the incident into attack pattern, affected capability, data class, and failed assumption.
3. **Generate:** propose a policy patch, signature, classifier update, or adapter rule.
4. **Replay:** test the repair against historical traces, known safe traffic, and adversarial fixtures.
5. **Stage:** deploy in shadow mode or limited enforcement.
6. **Approve:** require human or pre-authorized policy approval for high-impact repairs.
7. **Enforce:** roll out with rollback metadata.
8. **Learn:** store durable knowledge in the threat memory and regression suite.

The repair layer behaves like a positive immune system. It learns from attack exposure, but it does not get unrestricted mutation rights.

## 9. Threat Model

GLF should assume attackers will try:

- Prompt injection.
- Jailbreaks.
- Indirect prompt injection through documents, websites, emails, logs, or tool output.
- Data exfiltration through model responses.
- Tool-call escalation.
- Cross-tenant leakage.
- Role confusion between system, developer, user, and tool messages.
- Malicious plugin behavior.
- Model hallucination that creates unsafe commands.
- Policy poisoning through false learning signals.
- Replay attacks and session hijacking.
- Supply-chain compromise in adapters or model providers.

The kernel must treat all external model, prompt, tool, plugin, and document content as untrusted.

## 10. Policy Model

Policies should be typed and composable.

Example policy dimensions:

- Actor: user, service account, agent, workflow, model, tool.
- Resource: file, database row, API endpoint, secret, customer record, tenant.
- Action: read, write, execute, send, summarize, transform, delete, call.
- Context: tenant, environment, region, network, device, session, time.
- Data class: public, internal, confidential, regulated, secret.
- Risk state: normal, suspicious, elevated, compromised.
- Confidence: deterministic match, classifier score, model-assisted judgment.

Policy decisions must be explainable in plain language and machine-readable form.

## 11. Rust SDK Shape

The SDK should feel native to Rust and usable from other languages through bindings.

Early crate structure:

```text
glf-kernel
glf-engine
glf-policy
glf-trace
glf-repair
glf-adapter-http
glf-adapter-openai
glf-adapter-anthropic
glf-adapter-langchain
glf-adapter-wasm
glf-cli
```

Candidate core API:

```rust
let kernel = GlfKernel::builder()
    .with_policy_store(policy_store)
    .with_trace_sink(trace_sink)
    .with_engine(prompt_engine)
    .build()?;

let decision = kernel.evaluate(Event::llm_request()
    .actor(actor)
    .tenant(tenant)
    .prompt(prompt)
    .requested_tool(tool_call)
    .build()?).await?;

match decision.action {
    DecisionAction::Allow => run_tool(),
    DecisionAction::Redact(redactions) => run_with_redaction(redactions),
    DecisionAction::Sandbox(profile) => run_in_sandbox(profile),
    DecisionAction::Quarantine(reason) => hold_for_review(reason),
    DecisionAction::Block(reason) => deny(reason),
    DecisionAction::Escalate(ticket) => request_approval(ticket),
}
```

## 12. Integration Principle

The best system in 2027 is the one that integrates without friction.

GLF should support four adoption levels:

- **Level 0: Observe only:** capture traces and produce risk reports without blocking traffic.
- **Level 1: Advisory:** return warnings, redactions, and policy recommendations.
- **Level 2: Enforce critical controls:** block secrets, cross-tenant access, dangerous tool calls, and known attacks.
- **Level 3: Adaptive defense:** use repair lifecycle, replay testing, staged rollout, and approved self-healing.

No company should need to trust the full adaptive system on day one.

## 13. Non-Negotiables

- Rust core.
- Deterministic kernel.
- LLMs never hold root authority.
- Append-only trace ledger.
- Local-first deployment option.
- Cloud deployment option.
- No silent high-impact policy mutation.
- Clear APIs for existing applications.
- Shadow mode before enforcement.
- Replay tests for every repair.
- Human-readable and machine-readable explanations.

## 14. First MVP

The first credible MVP should protect LLM tool use.

Scope:

- Rust kernel with typed `Event`, `Policy`, `Decision`, and `Trace`.
- HTTP middleware adapter.
- OpenAI-compatible request/response adapter.
- Tool-call risk evaluator.
- Secret and tenant-boundary detector.
- Prompt-injection classifier with deterministic signatures first.
- Shadow mode dashboard output as JSONL.
- CLI to replay traces against policy changes.

Success criteria:

- A team can add GLF to an existing LLM app in under one day.
- It can detect and block obvious prompt injection and unsafe tool calls.
- It can explain each decision.
- It can replay real traffic before policy enforcement.
- It can produce candidate repairs without automatically overreaching.

