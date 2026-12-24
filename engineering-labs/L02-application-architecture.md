# L02 — TaskSpace Application Architecture Lab

**Pillar:** 2 — Application Architecture · **Type:** integrated practical lab · **Marks:** 50 · **Suggested time:** 2–4 hours for design, 2–4 hours for optional runnable implementation.

## Why you are doing this

Imagine TaskSpace is growing from one task-list page into a team application. Workspaces, projects, tasks and a board now share information. A change in Tasks should not require editing every unrelated feature. Your job is to design **clear boundaries** and prove that business logic can be tested without a real network.

**Before starting:** Read [Pillar 2 notes](../pillars/02-application-architecture/notes.md). You should understand modular monolith, public contracts, SOLID, adapters, repositories and dependency direction. No paid service, database, or deployed backend is required.

## Scenario and constraints

TaskSpace has four features: **Workspaces**, **Projects**, **Tasks**, and **Board**. A user selects a workspace and project, views tasks, and changes task status. The server is authoritative for saved tasks and workspace membership. The Board displays tasks but must not own task persistence. The team has three frontend developers and ships one frontend application. Use TypeScript; React/Next.js is optional for the logic exercise.

A task has `id`, `projectId`, `title` and `status` (`todo | in_progress | done`). A task lookup may return a task, return not-found, or fail because of a network/server error. **Do not conflate these outcomes.**

## What to deliver

### A — Architecture choice and boundaries (10 marks)

1. Compare layered monolith, modular monolith and micro frontends for this team.
2. Choose one and justify it with deployment, team size, coupling and complexity.
3. Draw a dependency diagram covering App/Routes, Board, Tasks, Projects, Workspaces and Shared.
4. Explain which module owns task rules, which owns board layout and which owns workspace membership.

**Evidence:** A diagram (Mermaid or image) and 150–300 words of trade-offs.

### B — Folder structure and public interfaces (10 marks)

1. Propose a realistic `src/` tree with `app/`, `features/`, and `shared/`.
2. Show `features/tasks/index.ts` exporting only the public types/actions needed by Board.
3. Show one **allowed** import and two **forbidden** imports.
4. Explain how to enforce the rules in CI (for example ESLint restricted imports and dependency-cycle checks).

**Evidence:** Tree, `index.ts` example, import examples, and enforcement explanation.

### C — Repository injection and adapter (15 marks)

Implement or write complete, typecheckable TypeScript for:

1. `Task` domain type and `TaskRepository` interface with `getById(id)`.
2. `createTaskReader(repo)` that depends only on the interface.
3. An in-memory repository supporting found and not-found cases.
4. An HTTP repository that checks response status and validates unknown JSON before converting the DTO into a domain task. A simple manual type guard is acceptable; Zod is optional.
5. A clear policy for HTTP 404 versus HTTP 500/network failure. Do **not** return `null` for every error.

**Evidence:** Source files or code blocks, and a short explanation of dependency inversion and adapter placement.

### D — Behavioral contract and failure tests (10 marks)

Write runnable tests (Vitest/Jest or equivalent) covering:

- Existing task returns the expected domain task.
- Unknown ID returns `null`.
- HTTP 500 or rejected fetch propagates a meaningful error.
- Malformed DTO is rejected, not silently trusted.
- The fake and real repositories follow the same public behavior for equivalent outcomes.

For a design-only submission, provide a test matrix and explicitly mark tests **not executed**; this can earn design credit but **not** implementation verification.

### E — Trade-offs and architecture review (5 marks)

Explain two potential dependency cycles and how to remove them. Identify one case where a repository abstraction would be unnecessary. Explain one future requirement that might justify revisiting your architecture.

## Submission format

Submit a single Markdown answer with headings **A–E**, diagram, folder tree, TypeScript snippets or a source commit, and test results. If code was run, include the commands and output. If it was not run, say so. You may submit in ChatGPT for feedback or open a GitHub PR with the artifacts.

## Marking rubric

| Section | Marks | Full-credit criteria |
| --- | ---: | --- |
| A | 10 | Suitable architecture, explicit owners, valid acyclic diagram and justified trade-offs |
| B | 10 | Coherent feature tree, small public API, import boundaries and realistic enforcement |
| C | 15 | Type-safe interface, swappable implementations, validation, correct 404/error semantics |
| D | 10 | All five scenarios tested or clearly specified; execution evidence distinguished |
| E | 5 | Correct cycle fixes, avoids overengineering, sensible evolution trigger |
| **Total** | **50** | |

**Feedback policy:** Report score by section, specific mistakes, corrected explanations, and follow-up practice. A design-only 50/50 does not certify runnable implementation. The lab and the **separate independent 100-mark assessment** are different evaluations.

**Next:** [Pillar 2 independent assessment](../pillars/02-application-architecture/assessment.md) — do not open until you have completed the lab and revision.
