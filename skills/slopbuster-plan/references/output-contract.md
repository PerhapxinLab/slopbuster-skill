# Output contract — plan manifest the desktop app reads

Planning is the **upfront** phase: research the landscape, grade the opportunity, lay out the plan.
The SlopBuster Desktop app renders a versioned plan as a master-detail view with a **dashboard
gauge** from the headline grade, a **scorecard** of graded dimensions, a **clickable source list**,
and a doc list (left = the docs with summaries, right = the selected facet's md, editable in Monaco).
The `.md` files are the source of truth (the depth, with cited sources); a small `plan.json` manifest
carries the structured surface — the headline grade, the scorecard, the sources, and which md backs
which facet. The skill writes **one md per facet plus `plan.json`** — never one combined document.

JSON is **camelCase** on the wire. Do not add fields not listed here and do not rename them.

## Files

Each kind of SlopBuster artifact lives in **its own folder**, one versioned subdir per run:

```
.slopbuster/
  audit/<version>/   scores.json + overview.md + fix-plan.md + one md per category
  plan/<version>/    plan.json   + one md per facet   ← this skill
  docs/<version>/    docs.json   + one md per section
```

Default dir: `.slopbuster/plan/<version>/`. The app may pass a versioned target dir (e.g.
`.slopbuster/plan/v3-<date>/`); when it does, write the facet md files **and** `plan.json` into that
dir. One `.md` per facet, plus `plan.json` beside them.

## `plan.json` — the structured master

```json
{
  "overall": "<2–3 SHORT sentences — opportunity + recommendation teaser under the gauge; full read in overview.md>",
  "meta": {
    "generatedBy": "<tool + model that produced this, e.g. 'claude-code / claude-opus-4-8', 'cursor' — never blank>",
    "author": "<`git log -1 --format=%an`>", "email": "<`git log -1 --format=%ae`>",
    "commit": "<`git rev-parse HEAD`>", "branch": "<`git rev-parse --abbrev-ref HEAD`>",
    "generatedAt": "<ISO-8601 — `date`>"
  },
  "overallGrade": "A+|A|B|C|D|F",
  "numeric": 72,
  "scorecard": [
    { "key": "market", "label": "Market & Competition", "grade": "B", "numeric": 74, "summary": "<1-2 lines>" },
    { "key": "commercial", "label": "Commercial Viability", "grade": "B", "numeric": 70, "summary": "<1-2 lines>" },
    { "key": "feature-scope", "label": "Feature Scope", "grade": "C", "numeric": 65, "summary": "<1-2 lines>" },
    { "key": "difficulty", "label": "Build Difficulty", "grade": "C", "numeric": 60, "summary": "<1-2 lines>" }
  ],
  "sources": [
    { "title": "Vendor X", "url": "https://…", "kind": "product", "takeaway": "<why it matters>" }
  ],
  "docs": [
    { "key": "overview", "label": "Overview", "doc": "overview.md", "summary": "<1-2 lines>" },
    { "key": "competitors", "label": "Competitors", "doc": "competitors.md", "summary": "<1-2 lines>" }
  ]
}
```

### Field rules

- **`overall`** — **2–3 short sentences max**: the opportunity + recommendation (pursue / narrow /
  walk away) as a teaser under the gauge. Not a paragraph — the full read belongs in `overview.md`.
- **`overallGrade`** (`Grade`) — the single headline opportunity grade on the `A+ A B C D F` scale.
  **Not an average:** it is capped by the weakest load-bearing dimension (a great market with an
  impossible build is not a B).
- **`numeric`** — overall 0..100 score that drives the dashboard gauge. A **considered read**, capped
  the same way as `overallGrade`, not the arithmetic mean of the scorecard.
- **`scorecard[]`** — **one entry per graded dimension** (flexible set, no fixed enum, no stubs).
  Typical dimensions: `market` (Market & Competition), `commercial` (Commercial Viability),
  `feature-scope` (Feature Scope), `difficulty` (Build Difficulty); add/drop to fit (distribution,
  regulation, data moat, timing…). **Order worst/most-uncertain first.** Each entry:
  - **`key`** — stable slug for the dimension, used by the app to track a dimension across plan
    versions; keep it stable for the same concept.
  - **`label`** — the human title shown in the scorecard (e.g. `Market & Competition`).
  - **`grade`** (`Grade`) — that dimension's grade on the `A+ A B C D F` scale.
  - **`numeric`** — 0..100 score for the dimension.
  - **`summary`** — 1–2 line summary of why it got that grade, shown in the scorecard row.
- **`sources[]`** — the research sources **actually consulted** (web search / fetch / read), the
  references that back the md bodies. No fixed length. Each entry:
  - **`title`** — the source name (vendor, repo, paper, article).
  - **`url`** — a **real URL string** the app renders as a clickable link, or `null` only for a
    genuinely offline/internal source. Never fabricate a URL; if you did not open it, it is not a
    source.
  - **`kind`** — one of `product | repo | paper | article`.
  - **`takeaway`** — one line on why the source mattered to the plan.
- **`docs[]`** — **one entry per md facet actually written** (flexible set, no fixed enum, no stubs),
  with **`overview` first**. Typical facets: `overview`, `competitors`, `market`, `features`,
  `architecture` (or `adr`), `roadmap`, `risks`, plus `frontend`, `backend`, `design`, `style`,
  `non-goals`, `open-questions` when written. Each entry:
  - **`key`** — stable slug for the facet, used by the app to track a facet across plan versions.
  - **`label`** — the human tab title.
  - **`doc`** — the md filename relative to the manifest dir (e.g. `competitors.md`). The app loads
    this file when the facet is selected.
  - **`summary`** — 1–2 line description shown in the doc-list row.

## Per-facet md files

One file per `docs[]` entry, named by its `doc` field, each written in its **own** Write call so no
single document holds the whole plan. `overview.md` is the signature export — what the opportunity
is, the headline grade and recommendation, the worst/most-uncertain dimensions, in prose. The rest
are the depth for one facet each (competitors, market, features, architecture/ADR, roadmap, risks,
frontend/backend/design…).

Every facet md must **cite its sources as clickable markdown links** — `[title](https://…)` — so a
reader can follow each claim back to where it was found. The same sources appear structured in
`plan.json`'s `sources[]`; the md is the argument, the JSON is the index. Do not inline full md
bodies into the JSON, and do not leave the md uncited.

## Fields the app adds, NOT emitted by the skill

Version identity is assigned by the app when it ingests the manifest — do not emit it. The skill
emits only `plan.json` and the facet md files described above.
