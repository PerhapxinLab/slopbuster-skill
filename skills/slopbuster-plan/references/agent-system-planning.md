# Agent System Planning: Designing Against Long Context

Design your agent/LLM system so that wasteful token accumulation never arises in the first place — not through compression, not through longer context windows, but through process and architecture.

---

## 1. Long-Chain Process — Each Decision Point Is an Independent Context

When planning an agent system, decompose every task that appears to require long context into a sequence of independent decision points instead.

**Design for this from the start:**

- Each step or stage has its own bounded context; it does not inherit the full history of prior steps.
- Each subagent operates in its own independent context.
- The supervisor agent receives only the final result from each subagent; it never accumulates intermediate process.
- The supervisor's role is state management, not participatory reasoning.

**Output schema for every step/subagent must be strictly limited to:**

- `final_result` — the required outcome of this step
- `state_delta` — a proposed change to system state
- `evidence_ids` — references needed for auditability

**Never return:**

- Intermediate reasoning
- Draft outputs
- Multi-turn conversation history
- Raw tool output

**The supervisor does exactly three things:**
1. Receives `final_result`
2. Updates system state (or enqueues for review)
3. Decides whether the next step should execute

**Why this is inherently token-reducing:** Without this design, context grows linearly or super-linearly — step 2 appends to step 1's full content, step 3 appends to both, and so on. Long-chain process keeps growth horizontal (number of steps) rather than vertical (context depth). Each step executes within a fixed context budget.

**Avoid:**
- Subagents returning their entire reasoning process to the supervisor alongside the result.
- Supervisors whose prompts repeatedly replay all prior steps.
- Any design that does not formally separate "result" from "process."

---

## 2. Thinking Is Single-Use — It Does Not Enter Memory

When planning an agent/LLM system, treat chain-of-thought as consumable: it serves the current decision and is discarded afterward.

**Design for this from the start:**

- Thinking/chain-of-thought must not be written into session memory or long-term memory.
- No other agent or future turn should have access to a prior agent's thinking.
- The value of thinking is already embodied in the final output it produced.

**Why this matters:** In agent systems, thinking has three properties that make it dangerous to persist: it is large (typically longer than the final answer), it has an extremely short useful lifespan (relevant only to the decision it supported), and it is non-reusable (subsequent decisions rest on different premises). Accumulating thinking in memory causes token budgets to blow out and introduces the risk of stale reasoning contaminating later decisions.

**The correct substitute: Decision Record**

Instead of retaining reasoning, retain only the minimum auditable information:

- Keep: the decision conclusion (what was decided) and references to the key evidence (`evidence_ids`).
- Drop: reasoning steps, draft thinking, trial-and-error traces.

This gives you full traceability and auditability at near-zero token cost.

**Memory schema must distinguish:**

- `ephemeral_thought` — exists only within a single inference pass; writes to session or long-term memory are prohibited.
- `decision_record` — structured, short-form; available to the supervisor and QA processes.

**Avoid:**
- Treating thinking as durable knowledge and persisting it.
- Keeping all chain-of-thought long-term "for debugging" — use structured decision records instead.
- Letting one agent see another agent's thinking.

---

## 3. Tool Result Tiering and TTL — Results Exist Only as Long as They Should

When planning an agent/LLM system, every tool result must carry a lifecycle classification. Not all tool results belong in context, and none should exist indefinitely by default.

**The central planning question for each tool output:** Does this result affect a single event, a short-term session state, or the long-term system state?

**Assign metadata to every tool output at design time:**

- `class`:
  - `permanent` — affects long-term system state
  - `session` — relevant to the current workflow only
  - `ephemeral` — relevant only to the current step
- `ttl_rounds`:
  - `0` — current round only
  - `N` — retained for N rounds, then expired
- `scope`: `global` / `session` / `step`
- `pin_if_referenced`: whether this result is cited in a decision record (prevents premature expiry)

**Why tool results are the primary driver of context explosion:** In real systems, tool output is often longer than any human reply, full of noise (metadata, formatting, redundant fields), and relevant only to the moment it was produced. Feeding all of it back into context unconditionally fills the context window with tool garbage and causes subsequent agents to be misled by irrelevant history.

**What tiering achieves:** Ephemeral results never enter later context. Session results expire automatically. Only a small minority of results reach long-term state. Context length decouples from workflow length — heavy tool use no longer degrades context quality.

**Avoid:**
- Passing raw tool output directly into the prompt without transformation.
- Treating all tool results as permanent because no TTL was assigned.
- Making no distinction between a tool result that changes system state and one that serves a single lookup.

---

## 4. Context Manager / GC — Context Is a Managed Resource

When planning an agent/LLM system, treat context as a resource that requires active lifecycle management, analogous to memory in a managed runtime.

**Design for this from the start:**

Build a Context Manager component at the system layer. Its job is not to produce content — it is to remove content. The goal is to drive context toward the minimum necessary set.

**Why rules alone are insufficient:** Even with TTL and tiering in place, real systems accumulate duplicate information, state entries superseded by later updates, and content no longer referenced by any live decision path. These require a system-level judgment layer, not just static rules.

**Two-stage GC design:**

**Stage 1 — Rule-based GC (safe, deterministic):**
- TTL expired → delete
- Scope exited → delete
- Hash duplicate → deduplicate
- Entry superseded by a newer state version → delete the older version

**Stage 2 — Model-assisted judgment (suggestions only):**

The model receives:
- Tool result metadata
- Session memory index
- Dependency graph

The model outputs:
- A candidate deletion list (ids only)

**Critical constraint: the model never deletes directly.** Every candidate deletion must pass a dependency check before execution:
- Is this entry cited by a decision record?
- Is it part of long-term system state?
- Is it an input dependency for an in-progress workflow step?

Only entries that clear all dependency checks are actually removed.

**What this achieves:** Context does not only grow — the system actively reclaims it. Historical noise is cleaned up. Context converges toward the minimum set required for current decisions.

**Avoid:**
- Never deleting from context at all, allowing indefinite accumulation.
- Relying solely on the model to "feel out" what to delete, without rule-based guarantees.
- Deleting entries without a dependency protection pass, which can silently break downstream steps.

---

## Summary

These four principles compose a complete system-level approach to token reduction. When all four are in place:

1. **Process design** — tokens do not accumulate along the workflow.
2. **Memory governance** — thinking and intermediate outputs never enter long-term context.
3. **Resource tiering** — tool results have explicit lifecycles.
4. **Active reclamation** — context is garbage-collected like managed memory.

The result: many problems that appear to require long-context models or compression techniques simply do not arise, because the system was designed to never generate that waste in the first place.
