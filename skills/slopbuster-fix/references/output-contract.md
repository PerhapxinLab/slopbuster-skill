# Output contract — fix result the app reads

The fix report is a structured `fix.json` master + a readable `fix.md`, written into the fix's own
folder, one versioned subdir per remediation:

```
.slopbuster/
  audit/<version>/   scores.json + fix-plan.md + per-category md   (what to fix)
  fix/<version>/     fix.json + fix.md                             ← this skill (what got fixed)
  plan/<version>/    plan.json   + one md per facet
  docs/<version>/    docs.json   + one md per section
```

JSON is **camelCase**. Do not add fields not listed here and do not rename them.

## `fix.json`

```json
{
  "addressedAudit": { "version": "2026-06-11", "commit": "<audited sha>", "overallGrade": "D", "numeric": 61 },
  "summary": "<2–3 short sentences — teaser; full detail in fix.md>",
  "result": {
    "beforeGrade": "D", "beforeNumeric": 61,
    "afterGrade": "C",  "afterNumeric": 67, "afterVerified": true,
    "resolved": 12, "partial": 2, "wontfix": 1, "open": 17
  },
  "meta": { "generatedBy": "...", "author": "...", "email": "...", "commit": "...", "branch": "...", "generatedAt": "..." },
  "phases": [
    { "key": "phase-0", "label": "Phase 0 — critical",
      "items": [
        { "addresses": { "category": "security", "n": 1, "title": "..." },
          "status": "fixed", "what": "<markdown>", "files": ["crates/...:647"], "commit": "<sha>", "effort": "S" }
      ] }
  ],
  "doc": "fix.md"
}
```

### Field rules

- **`addressedAudit`** — the link to the audit being remediated: its version dir name, the commit the
  code was at when audited, and that audit's overall `grade`/`numeric`. This is how a dashboard pairs
  a fix with its source audit and computes the improvement.
- **`summary`** — 2–3 short sentences (teaser under a gauge); the full read is in `fix.md`.
- **`result`** — the before→after. `before*` mirror `addressedAudit`; `after*` come from a re-audit
  (`afterVerified: true`) or a clearly-labeled estimate (`afterVerified: false` — never inflate).
  `resolved | partial | wontfix | open` tally the findings by outcome.
- **`meta`** — attribution (who fixed it + with what tool/model), same shape as audit/plan/docs.
  `generatedBy` is never blank.
- **`phases[]`** — mirror the audit `fix-plan.md` phases. Each `items[]` entry:
  - **`addresses`** — the audit finding it closes: `category` (slug), `n` (1-based index in that
    category), `title`. One item maps to one finding so the report overlays the audit.
  - **`status`** — `fixed | partial | wontfix`. Must match the real diff — never claim a `fixed` you
    didn't make.
  - **`what`** — markdown: the concrete change (numbered steps when multi-step), citing `file:line`.
  - **`files`** — the `path:line` locations touched.
  - **`commit`** — the sha that made the change, when known.
  - **`effort`** — `S | M | L`.

## `fix.md`

The readable export of the same result: a summary + a before→after table, then one `##` section per
phase with a numbered item list (which finding, status, what changed, effort), and a closing list of
findings still open. Rich, scannable markdown — tables/lists/headings, not a wall of text.

## Fields the app adds, NOT emitted by the skill

Version identity is assigned by the app when it ingests the fix directory; `dir` is filled by the
loader. The skill emits only `fix.json` and `fix.md`.
