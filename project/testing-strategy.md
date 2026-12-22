# TaskSpace — Testing strategy

**Proposed; none of the tests below have been executed.**

| Test level | Examples | Why |
| --- | --- | --- |
| Unit | Validators, normalize/merge, reducers, derived counts | Fast domain behavior and edge cases |
| Component | Task form, keyboard controls, disabled/pending/error states | UI contract and accessibility |
| Integration | Query/cache + mock API, tenant transitions, optimistic/confirmed mutations | Interaction between boundaries |
| Contract | DTO/schema compatibility, status codes, version and idempotency policy | Client/server agreement |
| E2E | Create task, edit status, reload, permission rejection | Critical vertical slice |
| Visual | Board, narrow layout, empty/error/skeleton | Layout regression |
| Fault injection | Slow network, lost response, 429, stale events, invalid JSON | Recovery and reliability |

## Critical case list

- [ ] Valid create returns one task; refresh retains it.
- [ ] Blank/invalid title is rejected in UI and authoritative backend.
- [ ] Viewer and wrong-tenant writes fail without data leakage.
- [ ] Two requests with same creation idempotency key do not create duplicate records.
- [ ] Same version submitted by two clients: one update succeeds, conflicting one reconciles.
- [ ] Search A then B; slow A never replaces B's results.
- [ ] Timeout after server commit: pending/unknown resolves safely.
- [ ] Account or workspace switch: no stale private data from previous scope.
- [ ] Keyboard-only status update, focus restore, labels/announcements and narrow viewport.
- [ ] Large list and repeated navigation: inspect rendering and cleanup.

Tools may include a unit test runner, React component testing library, deterministic fake API or MSW, browser E2E runner and manual Chrome DevTools profiling in the future application repo; none are dependencies here.

## Evidence log

| Test case | Environment / fixture | Result | Supporting link |
| --- | --- | --- | --- |
| Core slice | Pending | Not run | — |

CI/lint/typecheck/contract checks are proposed for application code only. This documentation repository does not configure workflows, build steps or deployment.
