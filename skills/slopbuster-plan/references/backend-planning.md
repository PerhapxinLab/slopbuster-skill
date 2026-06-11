# Backend / General-System Planning Protocol

A structured research and analysis process that must be completed before writing any code for a new backend project or major system.

---

## Core Philosophy

> You are not designing a system from imagination. You are synthesizing a system from existing reality.

Every architectural decision must be grounded in existing products, existing open-source implementations, and real constraints (infra, scale, latency, team). Originality comes from combination and refinement, not invention from zero.

---

## Mandatory Flow (Follow in Order)

1. Problem Framing & Scope Definition
2. Market & Product Landscape Research
3. Open-Source & GitHub Research
4. Comparative Analysis & Pattern Extraction
5. Internal Debate & Architecture Synthesis
6. Constraint Mapping
7. Project Plan & Milestone Definition

Skipping or reordering steps produces a plan that cannot be trusted.

---

## Step 1 — Problem Framing & Scope Definition

### Required Outputs

- What problem is being solved?
- Who is the primary user? Who is not?
- What is explicitly out of scope?
- Is this a tool, platform, service, or internal system?
- Is the core value automation, intelligence, performance, or integration?
- Is correctness, speed, or flexibility the top priority?

### Hard Rule

If the problem can be solved by a simple script, a single service, or an existing SaaS, state clearly why those are insufficient before proceeding.

---

## Step 2 — Market & Product Landscape Research

### Objective

Understand how this problem is already being solved in the real world.

### Required Research Categories

1. Direct competitors — products solving the same problem
2. Adjacent products — different problem, similar architecture or workflow
3. Big-company products in the space — their feature set and positioning, AND real user feedback
   (reviews, forums, HN / Reddit, G2 / Capterra, app stores, issue trackers): what users praise
   and, more usefully, what they keep complaining about
4. Startups / recent new entrants — what newcomers are betting on and doing differently
5. Best-in-class UX examples — even from different domains
6. Failed or deprecated products (when available) — and why they failed

### For Each Product, Document

- Core feature set and positioning
- Target user
- Strengths and weaknesses
- Real user feedback — recurring loves and complaints
- Pricing / business model (if relevant)
- Architectural clues (if public)

Aim for a serious survey, not one or two names. Do not copy marketing claims. Do not treat any feature as trivially easy.

### Market Demand Survey

Establish that the need is real, not assumed:
- Who is actually asking for this, and where (forums, issue trackers, communities, sales calls)?
- Evidence of demand and willingness to pay; how people solve it today (manual workarounds, spreadsheets, nothing).
- Rough market-size / segment signals, and the specific wedge this product enters through.
If the demand evidence is thin, say so plainly — it should change the plan.

---

## Step 3 — Open-Source & GitHub Research

### Objective

Ground architecture in actual code, not ideas.

### Mandatory Actions

Search GitHub for similar systems, partial implementations, and relevant infra/tooling libraries. Inspect repository internals, not just README files.

### For Each Repository, Analyze

- Project structure and entry points
- Module boundaries
- Async vs sync design
- Infra choices (queue, DB, WebSocket, workers)
- What is well-designed
- What is problematic or hacky

### Coverage Target

- At least 2–3 production-grade projects
- At least 2 experimental or research projects
- At least 1 over-engineered project (to learn what to avoid)
- **Recent projects active in the last 6–12 months — not only the highest-star ones.** New repos
  show where the field is moving; star count rewards age and hype as much as quality.

### Papers & Technical Resources

When the problem is technical or novel, ground it in more than repos: search academic papers,
standards / specs, and serious technical write-ups (engineering blogs, conference talks, RFCs).
Extract the concrete technique or result, not the abstract — and note what is proven versus still
experimental.

---

## Step 4 — Comparative Analysis & Pattern Extraction

### Required Outputs

- Common architectural patterns across projects
- Repeated design decisions
- Shared pain points
- Divergent solutions to the same problem, and why they diverge

### Key Questions

- Why did multiple independent teams make the same decision?
- Which parts are stable across projects? Which change frequently?

### Hard Rule

If you cannot explain why a pattern exists, do not adopt it.

---

## Step 5 — Internal Debate & Architecture Synthesis

### Objective

Prevent naive or cargo-cult architecture.

### Mandatory Process

Explicitly compare options for each significant decision: centralized vs modular, sync vs async, API vs WebSocket vs job, in-process vs worker vs external service.

For each comparison, cover pros, cons, failure modes, scaling implications, and operational complexity.

### Required Output

A written justification of:
- What was chosen and why
- What was rejected and why
- Under what future conditions rejected options might become valid

---

## Step 6 — Constraint Mapping

Map real constraints before finalizing architecture.

### Technical Constraints
- CPU vs GPU usage
- Memory footprint
- Network latency
- External API rate limits

### Infra Constraints
- Single machine vs multi-node
- Containerized vs bare-metal
- Process manager / orchestration choice (PM2, systemd, k8s, etc.)
- Queue system

### Human Constraints
- Team size and skill level
- Maintenance cost
- On-call burden

### Time Constraints
- MVP timeline
- Iteration speed
- Refactor tolerance

When constraints conflict, explicitly prioritize and justify the choice.

---

## Concurrency & Async Model (Required)

Decide, explicitly and up front, what runs synchronously in the request path and what does not — getting this wrong is a top source of both slop and production failure.

- **Sync vs async per operation:** which work returns inline (fast, bounded) vs is handed to a job/queue/worker (slow, long-running, or must survive failure). The request path stays fast; anything unbounded leaves it.
- **Parallelism:** independent operations run concurrently (`gather` / `Promise.all` / join), not sequentially. Identify the awaits that have no data dependency on each other.
- **Streaming & backpressure:** where results stream (SSE / chunked / WebSocket) instead of buffering a large response, and how a slow consumer is handled.
- **Reliability:** idempotency keys for retried operations, bounded retries with backoff, timeouts and cancellation on every external call, and how partial failure degrades.
- **Ordering & concurrency control:** where ordering matters, where races are possible, and how shared state is guarded.

Output a map of the system's operations tagged sync / async-job / streaming, with the reasoning.

---

## Data Model & Schema Design (Required)

Design the data model before the code — schema is the hardest thing to change later.

- **Access patterns first:** list the queries and writes the system must serve, then design tables/collections to serve them. Don't model entities in the abstract and hope the queries fit.
- **Schema:** entities, relationships, keys, required vs optional fields. Prefer explicit relations and constrained types (enums) over free-form columns.
- **Normalization vs denormalization:** normalize by default; denormalize deliberately for a known read pattern, and note the consistency cost.
- **Indexing:** the indexes each major query needs; flag anything that would table-scan at scale.
- **Integrity & consistency:** transaction boundaries, what must be atomic, uniqueness / foreign-key constraints, soft-delete vs hard-delete.
- **Evolution:** migration strategy (forward-only or reversible) and how schema changes ship without downtime.
- **Multi-tenancy (if applicable):** how tenant isolation is enforced at the schema / row level.

Output the schema (tables, fields, relations, indexes) and an access-pattern-to-table mapping.

---

## Step 7 — Project Plan & Milestone Definition

### Required Structure

1. System overview
2. High-level architecture (conceptual diagram or description)
3. Module breakdown
4. Data model & schema design (tables, relations, indexes, access-pattern mapping)
5. Concurrency & async model (sync / async-job / streaming map)
6. API / WebSocket / job flow
7. Infra components
8. Security baseline
9. Milestones

### Milestone Properties

Each milestone must be incremental, testable, deployable, and reversible. "Implement everything at once" is not a milestone.

---

## Required Final Deliverables

Before coding starts, produce all five:

1. **Research Summary** — products studied, repos analyzed
2. **Architecture Decision Record (ADR)** — key decisions with rationale
3. **Explicit Non-Goals** — what this system will not do
4. **Project Plan** — phases, milestones, risk points
5. **Open Questions** — what still needs validation before or during build

If any deliverable is missing, the project is not ready to start.

---

## Absolute Rules

- No code before research synthesis
- No architecture before comparative analysis
- No abstraction without a reference implementation
- No optimism without failure analysis
- No project plan without constraint mapping

---

## Final Validation Question

> "If this system fails in production, do we understand why it failed, and do we know what to fix next?"

If the answer is not clearly yes, the project is not ready to begin.
