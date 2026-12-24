# Engineering labs

These are **optional practical challenge references** tied to the pillars, not 16 extra chapters to read before continuing. The Pillar 1 integrated **design** lab was evaluated at **50/50**; the manual L01 implementation/test evidence has not been verified. The remaining labs are planned. The rule is to build the core mechanism in TypeScript before reaching for libraries, then compare the library's guarantees with your manual design. Keep implementations in a separate source repository; add evidence links after testing.

| Lab | Manual task | Minimum verification | Pillars |
| --- | --- | --- | --- |
| L01 | Requirement worksheet and HLD/LLD | Explain estimate units, failure path and scope | 1 |
| L02 | Feature boundary + repository injection | Fake vs real contract semantics; detect cycle | 2, 4 |
| L03 | Minimal observable store and selector | Subscribe/unsubscribe; immutable update; no-op | 3 |
| L04 | DTO validator, adapter, normalized version merge | Malformed input, stale version, missing ID | 4 |
| L05 | Typed fetch client and cancellable search | Non-2xx, timeout, abort, late response, safe retry | 5 |
| L06 | Dialog and autocomplete | Focus, Escape, keyboard, loading, empty, errors | 6, 11 |
| L07 | Event loop and rendering / hydration demo | Trace order, long task, mismatch cause | 7 |
| L08 | TTL cache with fake clock | Fresh/stale, expiry, dedupe, invalidation | 8 |
| L09 | Paginated/virtualized list | Measure nodes, heap and interaction; keyboard | 8, 11 |
| L10 | Session/tenant negative tests | Cross-tenant 403/404, cache isolation; safe messages | 9 |
| L11 | Realtime event processor | Resume, duplicate, gap, out-of-order events | 10 |
| L12 | Offline intent queue | Persist, retry same ID, conflict and replay | 10 |
| L13 | Resumable upload and file explorer | Progress, pause/resume, duplicate chunk, cleanup | 10 |
| L14 | Streaming text and graphics | Cancel chunk stream, handle error; SVG vs Canvas trade-off | 7, 10 |
| L15 | Interop/embedded integration | Feature detection, sandbox, validated postMessage, cross-tab cleanup | 7, 9 |
| L16 | Reproducible failure and production plan | Test trace, sanitized log, SLO and rollback | 12 |

## Full lab briefs and assessment status

- **[L02 — TaskSpace Application Architecture: complete practical instructions](L02-application-architecture.md)** — scenario, prerequisites, deliverables, TypeScript tasks, failure tests, 50-mark rubric and submission format.
- **L01:** historical Pillar 1 integrated design lab and independent assessment are recorded in [the reviewed results](../pillars/01-requirements-and-estimation/assessment-results-2026-12-24.md); a standalone runnable implementation brief is not yet published.
- **L03–L16:** **topic outlines only**. They are not yet self-contained instructions. Each must be expanded into a full scenario, starter contract, tasks, tests and rubric before being assigned. Do not mistake this index for a ready-to-run lab.

## How to use this list

- During a pillar, open only the lab IDs assigned to that pillar.
- For accelerated learning, combine related lab tasks into one coherent submission where appropriate, but still check every listed skill.
- Submit actual code/test evidence for implementation claims. A graded design answer is not the same as executed code.
- **Next:** Pillar 2 uses L02 (feature boundary and repository injection).

## Lab evidence template

- Problem and constraints
- Diagram or state machine
- Manual implementation link
- Edge cases and test results
- What the library/platform handles differently
- What I would change at higher scale
- Independent interview explanation

Prioritize L01–L10 and the critical TaskSpace slice within the deadline; follow-up labs may extend beyond the timebox. No lab is considered verified until its actual evidence is recorded.
