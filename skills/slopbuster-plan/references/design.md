# Design — planning the visual & content system

Plan the design before the UI is built. Deliverables: `style.md` (the style decision) and
`design.md` (the design system + Design Page spec). The **Design Page is the single source of
truth** — every token, component, variant, and content slot is shown there, and no feature is
complete without representation on it.

The spine is right and unchanged: **style direction → design system (tokens → primitives →
components → patterns) → a Design Page that shows all of it.** What follows fills that spine
with what's current in 2026, and names the design slop to engineer out.

Carry over the planning discipline: research real references, debate at least three style
directions, converge to one with stated reasons, then write the docs. Don't write empty
adjectives — every decision must land as a concrete token or rule.

## 0. Reference research — learn from excellent work, then fit it to *this* project

Before deciding a style, study work that is genuinely good — both the best in this product's own
space and best-in-class craft from anywhere. For each reference, extract the **concrete
decisions**, not a vibe:

- **Typography** — typefaces and pairings (display / body / mono), the type scale and actual
  sizes, weights, line-height and line length (measure), letter-spacing.
- **Spacing & density** — the spacing scale and rhythm, how tight or airy it is, grid and alignment.
- **Shape & form** — corner radius, geometry, bordered vs borderless, elevation/depth, icon style.
- **Color** — the palette and how many colors, the neutral ramp, accent usage, contrast, light/dark.

Then **fit, don't copy.** The references you draw from must match *this* project's personality,
content type, and audience — a dense data tool, a calm reading app, and a playful consumer
product each demand different type, spacing, shape, and color; grafting one's look onto another
is slop. For each reference, state what you're taking and *why it fits the product*, and what
you're leaving and why it doesn't. This synthesis becomes the style direction and the tokens below.

## 1. style.md — the style decision

- Style one-liner; brand personality (a few adjectives) mapped to concrete UI expression.
- Visual principles (operable, not vibes); color / typography / spacing-density / motion /
  depth-and-material strategy, each stated as usable rules.
- A Do / Don't list to prevent drift.

## 2. Design tokens

- **Source format: DTCG** (`$value` / `$type`). The Design Tokens Community Group reached its
  first stable version (Format Module 2025.10). Accurate caveat: it's a Community Group report,
  not a W3C Recommendation — but tooling now relies on it, so use it as the interchange format.
- **Three tiers:** primitive/reference (raw values, no context) → semantic (purpose: `primary`,
  `error`, with usage guidance) → component (`button.background`). **Rule: components consume
  semantic tokens only, never raw primitives.**
- **Build** with Style Dictionary (+ `@tokens-studio/sd-transforms` if Figma Tokens Studio is in
  the loop). Emit **one output file per theme combination**, not a merged blob.
- **Multi-brand / white-label:** each brand gets its own primitive set; the semantic and
  component layers stay identical. One codebase, many token sets.
- **Color in OKLCH on Display P3** for perceptually uniform palettes; store canonical OKLCH,
  clamp to P3, emit hex for legacy consumers.

## 3. Tailwind v4 + shadcn/ui

- **Tailwind v4 is CSS-first:** there is no `tailwind.config.js` — tokens are CSS variables
  declared in `@theme`. So Tailwind is a **token consumer**: generate the `@theme` variables
  from your DTCG source (single source → CSS-variable target). Don't hand-maintain both.
- Default to **container-query-driven** component responsiveness (`@sm`/`@lg` are first-class
  in v4), not viewport breakpoints — components stay portable across layouts.
- **shadcn/ui:** encode the design system as a **preset**; use **`shadcn/skills`** so coding
  agents emit on-system, accessible primitives (Radix or Base UI) instead of ad-hoc markup;
  inspect registry additions with `--dry-run` / `--diff` before writing.
- **Abstract at the right level.** The token pipeline and component registry exist to make
  *correct abstraction* the path of least resistance: a repeated class cluster becomes a
  component or variant; a token encodes a design decision once. Both **under-abstraction**
  (copy-pasted utilities everywhere) and **over-abstraction** (a wrapper or config layer for a
  single use) are slop — correct abstraction is earned by real repetition, not anticipated.

## 4. Platform baseline — design for these, stop hacking around them

Production-safe in 2026, use freely:
- **Container queries** (component-level responsiveness), **`:has()`** (parent/sibling state
  without JS), **cascade layers** (`@layer` to deterministically order token → base → component
  → utility and end specificity wars), **subgrid**, **OKLCH + P3**, **same-document view
  transitions**.

Progressive enhancement only — gate with `@supports` and a calm fallback (static, no motion):
- **Anchor positioning**, **scroll-driven animations**.

## 5. Accessibility baseline (WCAG 2.2 AA — decide at design time)

These are cheap in the design spec and expensive to retrofit, so bake them into tokens/components:
- Contrast **4.5:1** normal / **3:1** large text — the conformance gate.
- **Target size ≥ 24×24 CSS px** for interactive elements (a spacing/spec rule).
- A **visible custom focus state** — killing the default ring is fine *only if* you provide one
  (≥2px, 3:1 against neighbors); focus must not be obscured by sticky headers/overlays.
- A **single-pointer alternative** for any drag interaction (sliders, kanban, reorder).
- **Accessible auth:** allow paste / password managers / OTP autofill — no cognitive-test-only flows.
- **APCA** is a design-quality aid only (non-normative); conform to WCAG 2.2 AA. WCAG 3.0 is a
  draft (~2029) — design with it in mind, certify against 2.2.

## 6. The Design Page (must exist)

Shows: every component and variant, the color matrix, typography scale, spacing scale, radius
and shadow systems, motion tokens, and **content slots** (see §8). Design-first rule: before
implementing a feature, its design must exist here; if not, add it first.

## 7. AI-assisted generation guardrails

AI generators converge on their statistical default — `<div>` everywhere — because they model
what code looks like, not what it means to assistive tech. Counter it at the workflow level:
- **Generate against an approved primitive registry** (shadcn + `shadcn/skills`), not raw HTML.
- **Ban `<div onClick>` and non-semantic interactive elements** as a hard review rule.
- **Mandate an automated a11y lint gate** on generated markup (axe-core, `eslint-plugin-jsx-a11y`,
  `html-validate`).
- The design system itself is the cure for "generic AI-looking UI" — the tokens and style
  direction are what de-genericize the output.

## 8. Content is a design layer (audience-first)

Treat copy as a first-class design decision on the Design Page, not afterthought text:
- **Every copy slot declares its audience** — end user / investor / admin / developer. "To
  who?" is the first question. The same screen for different readers is *different copy*, not a
  translation. If you can't name the reader, don't write the string.
- **Microcopy budget:** under ~3 sentences; clear, concise, with character; it should move the
  user to the next step.
- **Scannable structure, never text walls:** hierarchy, front-loaded key info, bullets. Users
  scan and read only ~20–28% of words — unstructured prose is a defect.
- Pin a voice/tone reference (NN/g; GOV.UK / Readability Guidelines) as the cited baseline.

## Design slop to engineer out (the named failure modes)

1. **Div soup** — use semantic elements and minimal nesting; collapse meaningless wrapper divs
   with modern CSS.
2. **Explanatory / developer text on the page** — UI copy is product surface, not documentation
   or how-it-works prose.
3. **Prose blobs** — structure over walls: hierarchy and bullets, scannable by default.
4. **Wrong audience** — write to the actual reader (user / investor / admin), never developer
   jargon where a user needs a concrete next step.

These are also what `slopbuster-audit`'s frontend review hunts for — design them out here so the
audit finds nothing.
