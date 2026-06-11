# Output contract — docs manifest the desktop app reads

The SlopBuster Desktop app renders a versioned docs set as a master-detail view: left = the doc
list with summaries, right = the selected section's md. The `.md` files are the source of truth;
a small `docs.json` manifest tells the app which md file backs which section and carries the
per-doc summary. The skill writes **one md per section plus `docs.json`** — never one combined
document.

JSON is **camelCase** on the wire. Do not add fields not listed here and do not rename them.

## Files

Each kind of SlopBuster artifact lives in **its own folder**, one subdir per run:

```
.slopbuster/
  audit/<version>/   scores.json + one md per category
  plan/<version>/    plan.json   + one md per facet
  docs/<version>/    docs.json   + one md per section   ← this skill
```

Default dir for docs: `.slopbuster/docs/<version>/` where `<version>` is a date (`2026-06-12`) or a
version label. The app may pass a versioned target dir (e.g. `.slopbuster/docs/v2-<date>/`); when it
does, write the section md files **and** `docs.json` into that dir. One `.md` per section, plus
`docs.json` beside them.

## `docs.json` — the index manifest

```json
{
  "overall": "<2–3 SHORT sentences — what the system is + what these docs cover, a teaser under the gauge>",
  "meta": {
    "generatedBy": "<tool + model that produced this, e.g. 'claude-code / claude-opus-4-8', 'cursor' — never blank>",
    "author": "<`git log -1 --format=%an`>", "email": "<`git log -1 --format=%ae`>",
    "commit": "<`git rev-parse HEAD`>", "branch": "<`git rev-parse --abbrev-ref HEAD`>",
    "generatedAt": "<ISO-8601 — `date`>"
  },
  "docs": [
    { "key": "overview",     "label": "Overview",     "doc": "overview.md",
      "summary": "<1–2 line summary of this section>" },
    { "key": "architecture", "label": "Architecture", "doc": "architecture.md", "summary": "<1–2 lines>" },
    { "key": "data-model",   "label": "Data Model",   "doc": "data-model.md",   "summary": "<1–2 lines>" },
    { "key": "setup",        "label": "Setup",        "doc": "setup.md",        "summary": "<1–2 lines>" },
    { "key": "operations",   "label": "Operations",   "doc": "operations.md",   "summary": "<1–2 lines>" },
    { "key": "handoff",      "label": "Handoff",      "doc": "handoff.md",      "summary": "<1–2 lines>" }
  ]
}
```

### Field rules

- **`overall`** — **2–3 short sentences max**, a teaser shown under the gauge/above the doc list. Not
  a paragraph — the full orientation belongs in `overview.md`.
- **`docs[]`** — one entry per md file actually written. **Sections are flexible per project** — no
  fixed enum, no stubs. Typical sections: `overview`, `architecture`, one per subsystem,
  `data-model`, `setup`, `operations`, `handoff`, `glossary`, plus `api`/`decisions` when written.
  Add/rename/drop to fit the codebase.
  - **`key`** — stable slug for the section, used by the app to track a section across docs
    versions.
  - **`label`** — the human tab title.
  - **`doc`** — the md filename relative to the manifest dir (e.g. `architecture.md`). The app
    loads this file when the section is selected.
  - **`summary`** — 1–2 line description shown in the doc-list row.
- Order `docs[]` from orientation to detail: `overview` first; `handoff` and `glossary` last.

### Fields the app adds, NOT emitted by the skill

Version identity (the run dir name) is assigned when the manifest is ingested — do not emit it.
`dir` is filled by the loader with the absolute path of the run dir so the app can resolve
`${dir}/${doc}`; the skill does not write it.

## Consistency with the audit and plan contracts

`docs.json` is intentionally the **same shape as `plan.json`** (`overall` + `docs[]` of
`{key,label,doc,summary}`) so the app reuses one master-detail renderer. The only structural
difference between the three kinds is the manifest filename and the folder: `audit/` carries
grades (`scores.json` with `overallGrade` + per-category `grade`/`numeric`), while `plan/` and
`docs/` are ungraded doc sets. Keep docs ungraded — documentation is not scored.
