# Rust Backend Architecture Reference

Guardrails for Rust backends — small services and large agent systems alike.

---

## Universal Principles

These apply regardless of service size or purpose.

**Crate and module boundaries**
Dependencies flow one way. No cycles. No reaching into another module's internals — always go through its public API. A module's `pub` surface is a contract; keep it narrow.

**Thin transport, thick domain**
HTTP handlers validate input, authenticate, build the domain request, and hand off. No business logic inside handlers. The domain layer has no knowledge of HTTP, serialization format, or transport.

**Typed contracts and explicit errors**
Public-facing units carry typed request/response structs and explicit error types (prefer `thiserror`-derived enums). `anyhow` is for application-level glue, not for library or domain boundaries.

**Never trust external services**
Every outbound call — database, cache, third-party API, LLM inference — must have a timeout, a cancellation path, and bounded retry. An external service hanging indefinitely is a bug in your code, not theirs.

**No heavy side effects on init**
`lib.rs` and module roots must not perform I/O, connect to databases, or start background tasks at import time. Side effects belong in explicit initialisation functions called by the binary entry point.

**Config, prompts, and persona as data**
Hard-code nothing that changes per deployment or per product variant. Settings, feature flags, prompt strings, persona definitions — load from files or environment, version-control them, make them diffable.

---

## Workspace and Crate Layout

A small service is **one crate with modules**, not a multi-crate workspace. Add crates when independent compilation, separate deployment, or genuine reuse across binaries justifies the overhead.

A layout that scales when you do need a workspace:

```
backend/
  Cargo.toml              # workspace root

  bin/
    main.rs               # HTTP API entry point
    worker_main.rs        # background workers (optional)

  crates/
    api_server/           # transport layer: routing, middleware, error mapping
    domain/               # core logic, typed contracts, explicit errors
    clients/              # typed wrappers for external services (LLM, DB, cache)
    infra/                # queue, jobs, workers — add when needed
    config/               # settings, feature flags

  resources/              # data loaded at runtime, not compiled in
    prompts/              # only present if service uses an LLM
```

A CRUD service or worker may live entirely inside `domain/` split into modules, with `api_server/` as a thin shell. The agent-specific crates below only appear when you are building an agent.

---

## When You Have an LLM

**Control plane vs intelligence plane**
Rust is the control plane: it decides when, how, and whether to call the model. The LLM server is the intelligence plane. Rust never assumes the LLM will return promptly or correctly — every call has a timeout, cancellation signal, and token/cost budget cap.

**Prompt and persona as data**
Prompt strings and persona definitions are not Rust source code. Store them in `resources/prompts/`, load them through a `PromptStore`, and keep them hot-reloadable. The model receives what the data says, not what a string literal says.

**Streaming when the latency matters**
If the caller will wait on a long-running model call, default to HTTP streaming (SSE or chunked). A non-streaming response is a degenerate case — flush everything at once. For short, bounded calls (embeddings, classification) batch responses are fine.

---

## Agent-Specific Machinery (Optional)

The following only applies if you are building an **agent-centric service** — one that orchestrates multi-turn LLM reasoning, memory, and tool use. A plain API or background worker does not need any of this.

**Agent as state machine, not a prompt loop**
An agent is a state machine + context builder + tool policy + execution budget. The orchestrator (`AgentService`) is the sole entry point for agent execution. It drives lifecycle, enforces budget and cancellation, and has no knowledge of HTTP or streaming.

**Persona system**
A persona is a behavior profile: system prompt composition, allowed-tool whitelist, reasoning style, optional policy overrides. Personas live in `resources/prompts/personas/*.yaml`. The persona loader reads them at startup; the agent service never hard-codes a persona.

**Memory tiers (add as needed)**
- Short-term: scoped to the current run; holds reasoning steps and tool results.
- Session: spans multiple runs; carries conversation context.
- Long-term: vector DB or knowledge base; retrieval results are injected only through the context builder, never directly by tools.

All memory writes go through `MemoryService`. Memory does not mutate implicitly inside the agent loop.

**Context builder**
Assembles the full model input each turn: system prompt → persona → relevant memory → tool descriptions filtered by policy → user input. It is deterministic, traceable, and makes no decisions — it assembles.

**Tool system**
Every tool has a schema, a prompt description, and a declared side-effect contract. `ToolRegistry` is the sole access point. The persona declares which tools are available; `AgentService` enforces policy at runtime.

**Streaming abstraction**
The agent service emits events (`send(event)`) through an abstraction that hides whether the transport is SSE, chunked HTTP, or an in-process channel. Swapping the transport does not touch the agent core.

---

*An agent's value is not how cleverly it thinks — it is that under any circumstance, it knows whether to let the model keep talking. Rust is the mechanism that guarantees this.*
