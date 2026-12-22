# Learning progress — fresh start

**Reset date:** 22 December 2026. **Current progress: 0/12 pillars verified, 0 independent assessments passed, 0 TaskSpace implementations verified. Pillar 1 learning is in progress (8 guided exercises passed).**

This is a new learning journey. Previous chapter marks are **not carried over**, and old notes are reference material rather than credit. Do not assign official pillar assessment scores until a new independent assessment is completed. Guided practice exercise scores may be recorded separately and do not count as assessment passes.

## Pillar progress

| Pillar | Learning | Independent exercise | TaskSpace implementation | New assessment | Evidence |
| --- | --- | --- | --- | --- | --- |
| 1. Requirements and Capacity Estimation | In progress — through 3F; 3G next | 8 guided exercises passed; independent exercise pending | Pending | Not taken | Guided practice log below |
| 2. Application Architecture | Not started | Pending | Pending | Not taken | — |
| 3. State Management and Data Flow | Not started | Pending | Pending | Not taken | — |
| 4. Data Modeling and Contracts | Not started | Pending | Pending | Not taken | — |
| 5. API and Networking Engineering | Not started | Pending | Pending | Not taken | — |
| 6. Component Architecture and UI Engineering | Not started | Pending | Pending | Not taken | — |
| 7. Browser and Rendering Architecture | Not started | Pending | Pending | Not taken | — |
| 8. Performance, Caching and Scalability | Not started | Pending | Pending | Not taken | — |
| 9. Security, Authentication and Authorization | Not started | Pending | Pending | Not taken | — |
| 10. Reliability, Real-Time and Offline Systems | Not started | Pending | Pending | Not taken | — |
| 11. Accessibility, Localization and UX | Not started | Pending | Pending | Not taken | — |
| 12. Testing, Production and Advanced Architecture | Not started | Pending | Pending | Not taken | — |

## Definition of complete

A pillar is **verified** only after all applicable conditions are met:

1. Explain concepts in simple language with a relatable example and defend trade-offs without notes.
2. Design requirements, boundaries, state/data flow and contracts for the relevant TaskSpace feature.
3. Implement the agreed core exercise manually, or complete a documented design lab for conceptual topics.
4. Test happy path, failure, edge case and recovery; provide code or measurement evidence.
5. Complete a fresh independent assessment with at least **80/100** and correct mistakes. A score alone does not establish practical completion.
6. Add actual evidence and reviewer feedback to this file. **No evidence = not complete.**

## Proposed timebox

Target: **5 January 2027**, about **four focused hours/day**. This is an ambitious core-coverage goal, not a promise that all advanced labs or a production SaaS will be finished.

| Dates | Focus | Evidence goal |
| --- | --- | --- |
| Dec 22–23 | Pillars 1–4: fresh requirements, architecture, state and data design | Self-written TaskSpace diagrams, models, contracts and fresh assessments |
| Dec 24–25 | Pillar 5: HTTP/API, network errors, task list and creation | Typed client and tested vertical slice |
| Dec 26–27 | Pillars 6–7: components, accessibility basics, browser/rendering | Task form/board, keyboard path and rendering lab |
| Dec 28–29 | Pillar 8: cache, performance and scaling | Baseline/profile, bounded list and improvement evidence |
| Dec 30–31 | Pillar 9 and security aspects of 10: auth/tenant boundaries and failures | Negative access and conflict tests |
| Jan 1–2 | Pillars 10–11: realtime/offline concepts and accessible UX | One constrained recovery demo and keyboard audit |
| Jan 3–4 | Pillar 12: tests, production reasoning and design trade-offs | Test suite, evidence report and independent case study |
| Jan 5 | Final assessment, demo, gap review | Verified core slice and honest unfinished-topic list |

If time is short, reduce optional features before cutting tests or pretending a topic is complete. Planned dates do not change status automatically.

## Pillar 1 — guided practice log (22 December 2026)

These are provisional **guided learning scores**, including corrected attempts. They are not independent assessment results and are not evidence of implementation or measured performance.

| Exercise | Topic | Latest guided score | Status |
| --- | --- | ---: | --- |
| 1 | TaskSpace functional/non-functional requirements and constraints | 9.5/10 | Passed after correction |
| 2 | MoSCoW MVP prioritization; defer real-time, attachments, analytics with client agreement | 9.5/10 | Passed after correction |
| 3A | Measurable API latency NFR: proposed p95 ≤ 500 ms at 100 concurrent users, 1,000-task dataset | 9/10 | Accepted; target not benchmarked |
| 3B | Average RPM/RPS and unit conversion | 10/10 | Passed after correction |
| 3C | Peak RPS and multiplier assumption | 9.5/10 | Passed |
| 3D | Minimum application instances at tested safe RPS | 10/10 | Passed |
| 3E | One-instance failure tolerance / N+1 reasoning | 10/10 | Passed |
| 3F | Raw task storage: 10,000 × 2 KB = 20 MB (decimal units) | 10/10 | Passed |
| 3G | Storage growth: 5,000 new tasks/month, 2 KB/task, initial 20 MB, 12 months | — | **Next — not attempted** |

**Next guided sequence:** 3G storage growth → bandwidth/data transfer → read/write workload → concurrency/throughput → sizing trade-offs. Then complete a fresh independent Pillar 1 assessment and a documented TaskSpace design lab with evidence before marking the pillar complete.

## New assessment record

| Date | Pillar | Assessment /100 | Practical review | Outcome | Evidence |
| --- | --- | ---: | --- | --- | --- |
| — | — | — | Not started | Pending | — |

## Evidence log

| Date | Pillar/lab | What I implemented | Design reasoning | Test or measurement | Commit/link | Review status |
| --- | --- | --- | --- | --- | --- | --- |

**Next action:** Attempt Pillar 1 Exercise 3G (storage growth) independently. Keep official pillar status In progress until independent assessment and practical design evidence are reviewed.

No TaskSpace implementation, new assessment or measured performance evidence has been verified yet.
