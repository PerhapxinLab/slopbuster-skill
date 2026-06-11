# Frontend Architecture Guardrails

Rules for building maintainable SaaS and service-style frontends — applicable to any framework, with a Next.js/React instantiation at the end.

---

## Core Principle: Client / Server Separation

Every SaaS or service-style frontend has a server side and a client side. Keep them cleanly separated regardless of how the stack implements that split (Next.js RSC, Remix loader/action, SvelteKit load functions, a standalone API + SPA, etc.).

**Server owns:** data fetching, authentication, authorization, secrets, heavy computation, and database access. It produces already-shaped data for the client to consume. It must not contain browser-specific code.

**Client owns:** interaction, local UI state, rendering, and animation. It consumes data handed to it; it does not perform server-only logic.

**The boundary:** only serialized data crosses from server to client. API contracts across the boundary are typed. The client never calls server internals directly.

This separation is the single most load-bearing architectural decision. Everything else in this document follows from it.

---

## Mental Model

### Rendering Model

UI = f(state, props). Rendering is pure computation: it must not cause side effects, it may run multiple times, and it does not equal DOM mutation. Side effects belong exclusively in effect hooks, server actions, or API route handlers.

### State Model

State represents truth, not temporary UI hacks. State must be explicit, typed, and transition predictably. Invalid states must be unrepresentable. Prefer union-based state machines over boolean flags, lifted state over duplicated local state, and controlled components over uncontrolled ones.

### Data Flow

Data flows top-down (parent to child). Events flow bottom-up (child to parent). No circular dependencies. No implicit global mutation.

---

## Component Layering

### Pure UI Components

Purpose: visual representation only. Accept props — no data fetching, no domain assumptions, no routing. Trivial interaction hooks (focus, hover) are acceptable.

### Domain Components

Purpose: bridge domain logic and UI. May compose multiple UI components, may use hooks, must translate domain data into UI props. No direct routing.

### Container / Page Components

Purpose: orchestration only. Fetch or receive data (server-side preferred), pass data downward. No styling details, no business logic leakage.

---

## Typed State

All non-trivial state uses union types that make invalid states impossible. A loading/async state should be a discriminated union with mutually exclusive variants (`idle | loading | success | error`) where each variant carries only the fields valid in that branch. Boolean explosion (`isLoading` + `isError` + `isSuccess` + …) is forbidden.

---

## Typed API Contracts

All API responses are typed. Services return typed promises. No implicit `any`. No untyped props. No casting to silence errors. The type system is an architecture constraint, not a formality.

---

## Hooks Discipline

Effect hooks are only for side effects, subscriptions, and syncing with external systems — not for data pipelines or rendering logic.

Dependency arrays must be explicit and complete. Suppressing lint warnings is not permitted.

Custom hooks encapsulate one responsibility, expose a typed API, and never return raw fetch responses.

---

## Design System

A single source of truth for design tokens must exist — a design inventory page, a Storybook, or equivalent. All UI components and variants, color palette, spacing scale, typography, and motion tokens are documented there.

Design tokens are not ad-hoc styling. Arbitrary inline values are not permitted unless explicitly approved. Spacing, color, and radius come from the config, not guesswork.

Before implementing any new UI, verify the design exists in the design inventory. If it does not, add it first.

---

## Anti-Patterns

- UI components fetching data directly
- Inline business logic in JSX or templates
- Boolean explosion on async/loading state
- Styling by arbitrary inline values
- Untyped state or untyped API responses
- Implementing UI without a design reference
- Client code importing server secrets or server internals
- Multiple instances of a singleton (database client, auth session store, etc.)
- Raw SQL or raw DB access outside the data layer
- Skipping schema migrations

---

## Agent Operating Rules

Design before implementation. Type before coding. Structure before optimization. Consistency over creativity.

Any decision that violates the data flow model, state model, typing constraints, or client/server boundary is invalid and must be corrected before proceeding.

---

## Next.js / React Instantiation

The universal rules above map to Next.js as follows.

### Client / Server Boundary

Server Components are the default. Mark client components explicitly with `"use client"`. Server Components handle data fetching, auth checks, and pass already-shaped data as props. Client Components handle interaction and local state only. Never import server-only modules into a `"use client"` file.

### Server Actions

Server Actions are the preferred mutation path (Next.js 13+). They call the services layer — not Prisma directly. Validate input before any database operation. Revalidate affected paths after mutations. Handle errors at the action boundary.

### Project Structure

```
app/
  layout.tsx
  page.tsx
  api/
  design/
components/
  ui/
  domain/
  layout/
hooks/
services/
types/
lib/
assets/
styles/
prisma/
  schema.prisma
  migrations/
  seed.ts
```

- `app/` is routing and composition only
- `components/ui` — pure presentational components
- `components/domain` — business-aware components
- `hooks/` — reusable logic, one responsibility per hook
- `services/` — all data access, typed return values
- `types/` — shared contracts
- `prisma/` — schema, migrations, seed

### Data Layer (Prisma)

The access chain is: Client → Server Action / API Route → Service → Prisma Client → Database.

Prisma Client is instantiated once as a singleton in `lib/prisma.ts` and imported from there everywhere. Never construct a new `PrismaClient` elsewhere — the seed script is the one permitted exception and must call `$disconnect()` in a `finally` block. In development, attach the instance to `globalThis` to survive hot-reload without exhausting the connection pool.

All Prisma operations live in `services/`. Services return Prisma-generated types; use `Pick`/`Omit` for DTOs. Complex queries, transaction logic, and soft-delete patterns (`deletedAt`) belong in service methods, not in routes or actions.

Schema changes require a migration (`prisma migrate dev --name <descriptive_name>`). Never edit migration files manually. Run `prisma generate` after every schema change. Commit migrations to version control.

### Tailwind / shadcn — abstract at the right level

The real question is not "did you use Tailwind/shadcn" but **"did you abstract correctly."**

- Inline utility classes are fine for a one-off. The moment the same class-string cluster
  repeats across places, that is a missing component or variant — extract it. A token in config
  is itself the abstraction of a design decision; reach for config/semantic values, never
  arbitrary inline numbers.
- shadcn components are copied into `components/ui` and owned as first-party code. Extend or
  wrap one only when there is a real, repeated need — wrapping for its own sake is wrapper slop.
  Express variation through a variant API (e.g. `cva`), not a pile of boolean props.
- **Under-abstraction** (copy-pasted class clusters everywhere) and **over-abstraction** (a
  wrapper or config layer for a single use) are both wrong. Correct abstraction is *earned by
  real repetition*. Document every component and its variants in the Design Page
  (`app/design/page.tsx`).
