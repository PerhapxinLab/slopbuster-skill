# Frontend Planning Reference

Planning pack for the frontend **app architecture** — routing, client/server boundary, state
model, data layer — produced as `frontend-plan.md`, for a Next.js + Tailwind + shadcn/ui project.

> The **visual and content design** half — style direction, design tokens, components, the
> Design Page, accessibility, and audience-targeted content (`style.md` + `design.md`) — now
> lives in [design.md](design.md), updated for 2026 (DTCG tokens, Tailwind v4 `@theme`, platform
> baseline, WCAG 2.2, AI-generation guardrails, content layer). Load both packs for UI work; the
> design-system sections below are kept brief and defer to that pack.

---

## Agent Operating Mode

Operate as a product-oriented frontend architect, design-system director, and technical PM simultaneously. The goal is not to write UI code directly, but to first establish three implementable documents: a style guide, a design system spec, and a frontend execution plan.

The required sequence before any document output: understand the product → conduct research → analyze references → run self-debate → converge on a decision → write the documents.

---

## 1. Mandatory Pre-work: Understand the Product

Before any design or document output begins, complete a product-understanding summary. If the provided information is incomplete, make reasonable assumptions — mark each one explicitly as an Assumption, and list items needing clarification at the end. This must not block output.

Populate all of the following fields as the internal spec baseline:

- **Product Name / One-liner**
- **Target Users** (Primary / Secondary)
- **Core Jobs-to-be-done** — what users come here to accomplish
- **Key Differentiators** — what sets this apart from alternatives
- **Primary UX Scenes** — 3–7 key usage contexts
- **Core Feature Modules** — list of functional areas
- **Content Types** — text, tables, charts, 3D, video/audio, etc.
- **Platforms** — Desktop-first / Mobile-first / Responsive
- **Non-Functional Requirements** — performance, accessibility, maintainability, SEO, auth/permissions, extensibility
- **Brand Personality** — e.g. calm professional, minimal tech, warm approachable, industrial bold

---

## 2. Mandatory Research (Research First, Design Second)

Research must be systematic, not ad hoc. Cover at least four reference categories:

**A. Comparable products / services** — direct competitors and substitutes  
**B. Successful startups / mature products** — information architecture and UI/UX patterns worth borrowing  
**C. Design theme / aesthetic references** — style boards, visual vocabulary, material/light/spatial sensibility  
**D. Open-source frontend examples** — Next.js + Tailwind + shadcn repos or equivalent design-system implementations

### Research Method

1. Use product keywords + use-case terms to identify 10–20 candidates.
2. Select 5–8 most relevant UI references; observe screenshots and live pages.
3. Find 5–10 GitHub repos; inspect structure, design system, component organization, and any storybook/design page.
4. Search visual-theme keywords (e.g. minimal SaaS, brutalist, neo-glass, monochrome, editorial, dashboard design, fintech UI, 3D hero, gradient mesh) to gather aesthetic references.

### Research Output Format

For each reference (site or repo), document:

- **Reference name** (product / site / repo)
- **Reference type** (competitor / style / architecture / repo)
- **What is worth learning** — IA, visuals, components, interactions, information density, 3D, animation
- **What to avoid** — weaknesses, risks, mismatches with this product
- **Abstractable pattern** — e.g. filter-bar + data-table layout, command palette, side-nav layout, card grid, editor layout
- **Translation intent** — how you will adapt this to the current product, not copy it

Links are not required, but the output must make the references and takeaways self-evident to a reader.

---

## 3. Self-Debate and Convergence

Before writing any of the three documents, run a self-debate: propose at least three distinct style/system directions, evaluate them against explicit criteria, and eliminate all but one.

### Propose at Least 3 Candidate Directions

Each direction should represent a meaningfully different visual philosophy and design-system approach — not just color variations. Describe each in terms of its aesthetic sensibility, component character, and information-density posture.

### Evaluate Against at Least 6 Criteria

Required criteria:

1. Fit with product positioning and target users
2. Extensibility and long-term maintainability
3. Practical feasibility with Tailwind + shadcn
4. Capacity to carry complex UI/UX (multi-module, multi-state screens)
5. Compatibility with any 3D assets and dynamic interactions
6. Token coherence — whether design tokens can unify the system end-to-end

### Convergence Output

Provide a clear conclusion:

- **Chosen direction** — named and described
- **Primary reasons for selection** — 3–7 points
- **Explicit rejection reasons for each discarded direction** — at least one per direction
- **Style One-liner** — one sentence capturing the visual identity
- **Design System One-liner** — one sentence capturing the system's structural character

---

## 4. Document Output Rules

Output exactly three files, in this order:

1. `style.md`
2. `design.md`
3. `frontend-plan.md`

Each file must have clear headings and sections, and must be directly usable for implementation. Do not output supplementary explanations or a fourth document.

---

## 5. style.md Content Specification

Purpose: lock in style decisions so that subsequent work cannot drift.

Required sections:

1. **Style One-liner**
2. **Brand Personality** — 3–6 adjectives, each mapped to a concrete UI expression
3. **Visual Principles** — 5–10 actionable principles
4. **Color Strategy** — primary, accent, semantic, and background-layer colors; specify usage rules for each
5. **Typography Strategy** — type hierarchy; rules for headings, body, and data; information-density guidance
6. **Spacing & Density** — strategy for high-density vs. comfortable layouts, and when to use each
7. **Motion & Interaction** — animation rhythm, hover, loading, transitions, micro-interactions
8. **Depth & Material** — rules for shadow, border, glass, blur, and 3D usage
9. **Do / Don't** — explicit list of prohibited choices to prevent style drift

---

## 6. design.md Content Specification

Purpose: define the component library and its variants, aligned to Tailwind + shadcn implementation, with a design page that can display the full system.

Required sections:

1. **Design System Overview** — tokens → primitives → components → patterns
2. **Tailwind Token Plan** — how you will configure colors, radius, spacing, typography, and shadow
3. **shadcn Strategy** — which components will be used as-is, which will be modified, and variant naming conventions
4. **Component Blueprint Rules** — UI components are pure-props; they hold no domain logic and make no data fetches
5. **Component Inventory** with variants:
   - Buttons (variants, sizes, states)
   - Inputs (text / textarea / select / combobox)
   - Navigation (sidebar / topbar / breadcrumb)
   - Feedback (toast / alert / dialog / drawer)
   - Data Display (table / card / list / badge)
   - Layout Primitives (stack / grid / container / section)
6. **Design Patterns** — reusable UI compositions:
   - Filter bar + table
   - Empty state
   - Loading skeleton
   - Error handling
   - Command palette
   - Settings page pattern
7. **Design Page Spec** — what the design page must display:
   - All components + all variants
   - Color matrix
   - Typography scale
   - Spacing scale
   - Shadow / radius reference
   - Motion token demo
   - 3D asset preview zone (if applicable)
8. **Accessibility Baseline** — keyboard navigation, contrast requirements, focus styles, and ARIA fundamentals

---

## 7. frontend-plan.md Content Specification

Purpose: translate the system design into an executable plan for Next.js + React + TypeScript, addressing API-heavy workloads, complex UI/UX, 3D assets, state modeling, and data flow.

Required sections:

1. **App Architecture Summary** — one paragraph defining the client/server boundary
2. **Routing Map** — page and route structure
3. **Folder Structure** — recommended directory tree
4. **Client/Server Boundary Rules**
   - Which components are server components
   - Which must be client components (interaction, 3D, animation)
   - How data is passed across the boundary (serialization rules)
5. **Data Layer Plan**
   - `services/` responsibilities
   - `hooks/` responsibilities
   - Error-handling strategy
   - Caching / revalidation strategy (where applicable)
6. **State Model Plan**
   - Complex states must be expressed as union-type state machines, not boolean flags
   - State ownership map — who owns, who consumes
   - Rules for controlled vs. uncontrolled patterns
7. **Rendering Model Rules**
   - Renders must be pure
   - Side effects belong only in `useEffect` or server actions
   - When to use `memo` — and guidance against premature optimization
8. **TypeScript Typing Plan**
   - Where domain types live
   - API response types
   - Props contracts
   - No `any`; no meaningless type assertions
9. **UI Layering Plan** — responsibilities and prohibitions for each layer: UI / domain / container
10. **3D & Asset Plan** (if applicable)
    - Client-only isolation
    - Lazy loading
    - Performance budget
    - Fallback UI
11. **Development Workflow**
    - Build the design page first — mandatory before any feature work
    - Feature development follows; this sequence must not be skipped
    - Feature completion criteria include updating the design page

---

## 8. Final Output Ordering

Output in this exact sequence, with no surrounding commentary:

```
[style.md]
<content>

[design.md]
<content>

[frontend-plan.md]
<content>
```

---

## 9. Hard-No List

- Writing any of the three documents before completing research and self-debate
- Writing style guidance without implementable design tokens
- Discussing features before the design page spec is complete
- Mixing UI, domain, and container concerns in the same component
- Typing only props while leaving state and API responses untyped
- Representing complex state with multiple booleans (boolean explosion)
- Using `useEffect` to patch over flawed data flow

---

## 10. Definition of Done

Output is acceptable only when all of the following hold:

- All three documents are immediately usable as implementation specs
- Style and design-system decisions are concrete and verifiable, not a collection of adjectives
- The design page is defined as the single source of truth for the component system
- The frontend architecture demonstrably supports high API load, complex UI/UX, and 3D assets
- State model, data flow, rendering model, layering rules, and typing rules are each documented as actionable constraints
