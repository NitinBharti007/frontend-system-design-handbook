# TaskSpace — Project design notebook

**Status: Proposed.** TaskSpace is a new learning project, not a deployed or implemented product. This handbook holds the architecture and evidence plan; application code will live separately.

## Product idea

A workspace-based task management SaaS where members organize projects, create and edit tasks, track status, filter/search, and collaborate. It is chosen because it exposes frontend problems beyond a basic store: shared data, forms, authorization, multiple views, ordering, concurrent mutations, realtime and offline considerations.

## Scope and learning sequence

| Phase | Proposed capabilities | Evidence required |
| --- | --- | --- |
| Core vertical slice | Workspace/project selection, task list, create task, edit status, reload | Manual implementation plus success/failure tests |
| UI and data | Filters in URL, task form validation, loading/empty/error, accessible board | Component contracts and keyboard walkthrough |
| Resilience and scale | Bounded lists, cache invalidation, version conflict handling, client instrumentation | Profile and deterministic failure tests |
| Expansion if time | Roles, assignments, comments, live updates, offline retry, attachments | Tenant negative tests and focused demos |
| Advanced labs | Resumable uploads, collaborative editing, AI streaming, browser interoperability | Separate lab, not required core MVP |

A separate source repository may later use React, TypeScript and Next.js. Candidate libraries include TanStack Query, Zustand, React Hook Form, Zod and shadcn/ui primitives where they solve a demonstrated need. Backend service and persistence are not selected here. Learn manual mechanisms first.

## Design documents

- [Requirements](requirements.md) and [estimates](capacity-estimation.md)
- [Architecture](architecture.md), [data model](data-model.md), [state ownership](state-ownership.md), [API contracts](api-contracts.md)
- [Engineering decisions](engineering-decisions.md)
- [Performance report](performance-report.md) and [testing strategy](testing-strategy.md)

## What to show an interviewer later

A runnable core slice, architecture diagram, data flow and API contract, documented decisions, tests for failures, performance baseline and improvement, and known trade-offs. Include actual links when available; this notebook alone is evidence of design practice, not a completed application.
