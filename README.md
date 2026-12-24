# Frontend System Design Handbook

A practical learning handbook by Nitin Bharti: design, build, measure, explain and improve frontend systems using React and TypeScript. This repository contains documentation only. No application, dependencies, hosted demo or deployment is included.

## How to use this handbook

Start with a requirement, draw the architecture, decide ownership and contracts, implement a thin working slice manually in a separate project, test failures, measure results, and record why the design was chosen. Learn the underlying mechanism before relying on a library. The goal is to be able to design and defend trade-offs in an interview and a real project, not just memorize terminology.

**Progress: 1/12 pillars passed at the learning/design assessment level; 0/12 with verified implementation evidence.** Pillar 1 guided practice is complete (**16/16 exercises passed**), the TaskSpace integrated design lab scored **50/50**, and the independent EventFlow assessment scored **94/100** (pass mark 80). No TaskSpace implementation or deployment has been verified. [Read the Pillar 1 guided capacity notes](pillars/01-requirements-and-estimation/notes.md). The Pillar 1 independent assessment is documented; no TaskSpace implementation has been verified. Earlier notes remain optional study references.

## Twelve learning pillars

| # | Pillar | Knowledge status | Practical evidence |
| --- | --- | --- | --- |
| 01 | [Requirements and Capacity Estimation](pillars/01-requirements-and-estimation/README.md) | **Passed: lab 50/50; independent assessment 94/100** | Design reviewed; implementation/tests not verified |
| 02 | [Application Architecture](pillars/02-application-architecture/README.md) | Not started | Not started |
| 03 | [State Management and Data Flow](pillars/03-state-management-and-data-flow/README.md) | Not started | Not started |
| 04 | [Data Modeling and Contracts](pillars/04-data-modeling-and-contracts/README.md) | Not started | Not started |
| 05 | [API and Networking Engineering](pillars/05-api-and-networking/README.md) | Planned | Not started |
| 06 | [Component Architecture and UI Engineering](pillars/06-component-architecture-and-ui/README.md) | Planned | Not started |
| 07 | [Browser and Rendering Architecture](pillars/07-browser-and-rendering/README.md) | Planned | Not started |
| 08 | [Performance, Caching and Scalability](pillars/08-performance-caching-and-scalability/README.md) | Planned | Not started |
| 09 | [Security, Authentication and Authorization](pillars/09-security-authentication-authorization/README.md) | Planned | Not started |
| 10 | [Reliability, Real-Time and Offline Systems](pillars/10-reliability-realtime-offline/README.md) | Planned | Not started |
| 11 | [Accessibility, Localization and UX](pillars/11-accessibility-localization-ux/README.md) | Planned | Not started |
| 12 | [Testing, Production and Advanced Architecture](pillars/12-testing-production-advanced-architecture/README.md) | Planned | Not started |

## Project: TaskSpace

TaskSpace is a **proposed** multi-user project and task management application. It will be developed separately from this handbook. Start with a small vertical slice before adding collaboration, offline behavior or advanced features.

- [Project overview](project/README.md)
- [Requirements and acceptance criteria](project/requirements.md)
- [Capacity estimation](project/capacity-estimation.md)
- [Architecture](project/architecture.md)
- [Data model](project/data-model.md)
- [API contracts](project/api-contracts.md)
- [State ownership](project/state-ownership.md)
- [Engineering decisions (ADRs)](project/engineering-decisions.md)
- [Performance evidence report](project/performance-report.md)
- [Testing strategy](project/testing-strategy.md)

## Study notes

Each pillar uses clear, simple English and includes concepts, worked formulas, assumptions, examples, trade-offs, common mistakes and interview preparation. Notes document learning, not proof of implementation. Start with [Pillar 1 guided capacity notes](pillars/01-requirements-and-estimation/notes.md); later pillars will receive notes as their content is taught and reviewed.

## Practical learning and revision

- [Fresh-start progress and assessments](PROGRESS.md)
- [Pillar 1 assessed lab and independent exam](pillars/01-requirements-and-estimation/assessment-results-2026-12-24.md)
- [Engineering labs](engineering-labs/README.md)
- [System design case studies](case-studies/README.md)
- [Quick revision](revision/README.md)
- [Capacity formulas](revision/formulas.md)
- [Decision-making guide](revision/architecture-cheatsheet.md)
- [Common mistakes](revision/common-mistakes.md)
- [Interview questions](revision/interview-questions.md)
- [Original curriculum coverage map](CURRICULUM-MAP.md)

## Evidence standard

Every pillar should ultimately contain: problem, requirements, design diagram, TypeScript examples, alternatives and trade-offs, failure handling, a manual exercise, tests or measurements, and an interview explanation. Record actual evidence links in `PROGRESS.md` after completing work. Previous learning scores are not carried over. Notes and illustrative code do **not** establish independent implementation or production readiness. A passed design assessment and verified implementation are tracked separately; Pillar 1 has passed the former, not the latter.

The learning target is **5 January 2027** for core practical coverage and a working TaskSpace slice; advanced topics may require additional practice. TypeScript continues in parallel.

