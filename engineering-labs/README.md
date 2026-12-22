# Engineering labs

All labs are **planned**. The rule is to build the core mechanism in TypeScript before reaching for libraries, then compare the library's guarantees with your manual design. Keep implementations in a separate source repository; add evidence links after testing.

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

## Lab evidence template

- Problem and constraints
- Diagram or state machine
- Manual implementation link
- Edge cases and test results
- What the library/platform handles differently
- What I would change at higher scale
- Independent interview explanation

Prioritize L01–L10 and the critical TaskSpace slice within the deadline; follow-up labs may extend beyond the timebox. No lab is considered verified until its actual evidence is recorded.
