# Writing guide — how to write docs that survive and serve

This pack is the craft layer behind `SKILL.md`: how to write documentation a stranger can take a
codebase over from, and that doesn't rot the week after.

## Write for one reader: the engineer taking this over

Every section has an audience of one — a competent engineer who has never seen this repo and has
no one to ask. Not the original author (who needs nothing), not a manager (who needs a summary
elsewhere). When a sentence wouldn't help that engineer find, change, ship, or operate the code,
cut it. The constant question is: *"what does someone who just got handed this need to know here,
that they can't get faster by reading one file themselves?"*

## The four documentation types — don't blur them

Established documentation practice (Diátaxis) separates four kinds of writing that fail when
mixed. Keep each section mostly one kind:

- **Orientation** (`overview.md`) — get the reader's bearings: what this is, the mental model, the
  shape. Narrative, big-picture, no detail.
- **How-to** (`setup.md`, `operations.md`) — get a task done: run it, build it, deploy it. Steps,
  in order, that actually work.
- **Reference** (`data-model.md`, `api.md`, per-subsystem surface) — look something up: schemas,
  contracts, public interfaces. Precise, complete, dry.
- **Explanation** (`architecture.md`, `decisions.md`, `handoff.md`) — understand *why*: the
  reasoning, the trade-offs, the history. This is the part AI tools skip and humans most need.

A section that tries to orient, instruct, and explain at once helps no one. Split it.

## Document the why and the map, not the lines

The code already says *what* it does — re-narrating it line by line produces a second copy that
drifts out of sync and adds nothing. Documentation earns its place by holding what the code
*can't* say for itself:

- **Intent** — what this is for and what problem it solves.
- **The map** — how the parts relate, the boundaries, the flow between them.
- **Invariants & contracts** — what must stay true, what callers may rely on.
- **The why** — the decisions and trade-offs; why it's this way and not the obvious alternative.
- **The traps** — what's fragile, what bites, what looks wrong but is intentional.

If a paragraph would be equally true of any project, or just restates a function's body in prose,
delete it.

## Durability — anchor to stable references

Docs that pin to volatile detail die on the next refactor:

- Cite **`path` + symbol** (function / type / module / route), not bare line numbers. Symbols
  survive edits; line numbers don't.
- Describe **behavior and contracts**, not the exact current implementation that will change.
- Prefer the **concept** over the snippet. Quote code only when the exact shape is the point (a
  config key, a wire format, a tricky signature) — and keep it short.
- Don't document things that are about to change without saying so; mark in-flight areas in
  `handoff.md` rather than freezing a moving target as if it were settled.

## Diagrams — Mermaid, one per concept that needs it

Use a diagram when relationships or flow are clearer drawn than written. Fenced ` ```mermaid `
blocks render in the app and on GitHub.

- **`flowchart`** — architecture, component/module relationships, dependency direction.
- **`sequenceDiagram`** — an important request / event / job flow across components over time.
- **`erDiagram`** — the data model: entities and relationships.
- **`stateDiagram-v2`** — a lifecycle or state machine (a run, an order, a connection).

Keep each diagram to the load-bearing nodes — a diagram with forty boxes communicates nothing.
One clear diagram per major concept, with a sentence of prose around it. Diagrams supplement
explanation; they don't replace it.

## Capture tribal knowledge — the highest-value, most-skipped content

The reason handoffs fail is that the load-bearing knowledge lived only in the author's head. Hunt
for it and write it down:

- **Landmines** — "don't touch X without Y", the code that looks redundant but isn't, the order
  that matters, the thing that silently breaks prod.
- **Workarounds & history** — why a weird shape exists (a vendor bug, a deadline, a migration
  half-done), so the next person doesn't "fix" it back into breakage.
- **The fragile vs. the solid** — be honest about what's battle-tested and what's a house of
  cards. A newcomer needs to know where to step carefully.
- **Operational reality** — what actually happens on deploy, what's manual, what can lose data,
  what to watch after a release.

Sources for it: the code's comments and commit history, the `.slopbuster/audit/` findings (known
problems), the `.slopbuster/plan/` ADRs (intended decisions), and the gaps between intent and
implementation you found while reading. `handoff.md` is where the unvarnished version goes — write
it as the honest briefing you'd give your replacement, not marketing.

## Anti-slop for docs

The same failure modes the rest of SlopBuster fights show up in documentation:

- **No filler.** Generic intros ("In today's fast-paced world…"), restated obviousness, and
  padding to look thorough are doc slop. Cut to the signal.
- **No aspirational docs.** Document what exists, not what someone hoped to build. If it's
  planned-not-built, it belongs in the plan, or marked clearly as future in `handoff.md`.
- **No hallucinated structure.** Don't invent modules, endpoints, or flows you didn't read. Every
  claim traces to code you opened.
- **No giant auto-dumps.** A wall of generated signatures with no explanation isn't reference
  documentation — it's noise the reader could get from the source faster.

The test for every section is the same one as the whole skill: does it move the new engineer
closer to taking this over safely? If not, it shouldn't be there.
