# Frontend System Design Handbook

A practical learning handbook by Nitin Bharti: design, build, measure, explain and improve frontend systems using React and TypeScript. This repository contains documentation only. No application, dependencies, hosted demo or deployment is included.

## How to use this handbook

Start with a requirement, draw the architecture, decide ownership and contracts, implement a thin working slice manually in a separate project, test failures, measure results, and record why the design was chosen. Learn the underlying mechanism before relying on a library. The goal is to be able to design and defend trade-offs in an interview and a real project, not just memorize terminology.

**Fresh start: 0/12 pillars complete.** Pillar 1 learning is **in progress**: 8 guided exercises passed through storage estimation (3F); storage growth (3G) is next. No new independent pillar assessments or TaskSpace implementation have been verified. Earlier notes remain optional study references.

## Twelve learning pillars

| # | Pillar | Knowledge status | Practical evidence |
| --- | --- | --- | --- |
| 01 | [Requirements and Capacity Estimation](pillars/01-requirements-and-estimation/README.md) | In progress — 8 guided exercises passed; 3G next | Not started |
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

## Practical learning and revision

- [Fresh-start progress and assessments](PROGRESS.md)
- [Engineering labs](engineering-labs/README.md)
- [System design case studies](case-studies/README.md)
- [Quick revision](revision/README.md)
- [Capacity formulas](revision/formulas.md)
- [Decision-making guide](revision/architecture-cheatsheet.md)
- [Common mistakes](revision/common-mistakes.md)
- [Interview questions](revision/interview-questions.md)
- [Original curriculum coverage map](CURRICULUM-MAP.md)

## Evidence standard

Every pillar should ultimately contain: problem, requirements, design diagram, TypeScript examples, alternatives and trade-offs, failure handling, a manual exercise, tests or measurements, and an interview explanation. Record actual evidence links in `PROGRESS.md` after completing work. Previous learning scores are not carried over. Notes and illustrative code do **not** establish independent implementation or production readiness. Every pillar starts unverified until a new assessment and practical evidence are recorded.

The learning target is **5 January 2027** for core practical coverage and a working TaskSpace slice; advanced topics may require additional practice. TypeScript continues in parallel.

