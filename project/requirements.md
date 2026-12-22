# TaskSpace — Requirements and acceptance criteria

**Draft, not implemented.** All numeric targets are proposed learning assumptions until measured or agreed.

## Actors and core functional requirements

- Workspace member: view authorized projects and tasks; search/filter, open a task, create task and move between allowed statuses.
- Workspace owner/admin (expansion): invite/manage members and project settings.
- Viewer (expansion): read authorized tasks only.
- System: preserve authoritative task state and report recoverable errors.

Core scope: a signed-in or explicitly mocked identity, one workspace/project workflow, bounded task list, create/edit/status actions, server or deterministic mock contract, reload persistence and failure UX. If mock auth is used, label it mock and do not claim real security. Full multi-tenant administration, advanced roles, live collaboration, offline replay and attachments are later phases. Billing, enterprise SSO, calendar integration and advanced automation are out of initial scope.

## NFR proposals

| Quality | Target / acceptance check |
| --- | --- |
| Performance | p95 search user-action-to-result ≤ 500 ms under specified fixture and network; measure rather than assume |
| Responsiveness | Task workflows at 360px and desktop; no inaccessible clipping |
| Availability | Design for 99.9% successful eligible requests per month; simulated evidence only until actual production measurement |
| Accessibility | Keyboard-complete task create and status change; focus restoration, semantic labels, error announcements |
| Security/privacy | Server validates identity, membership, tenant and input on every protected operation; no secret or cross-tenant cache leakage |
| Reliability | Timeout and disconnect produce truthful pending/unknown state; idempotent creation retry, conflict handling |
| Maintainability | Feature-owned state and contracts, documented boundaries, small verifiable changes |

## Constraints and assumptions

Solo learner, deadline for core learning slice 5 January 2027, limited time and no implied paid infrastructure or deployment. Hypothetical load assumptions in [capacity estimation](capacity-estimation.md); verify with user research before production scope. A realistic MVP prioritizes a working vertical slice over building every advanced lab.

## Acceptance criteria

| Scenario | Given / when | Expected |
| --- | --- | --- |
| Create | Authorized editor, valid title; submit once | Confirmed task returned/displayed; reload retains authoritative task |
| Invalid form | Title absent or invalid | Helpful field error; invalid write is rejected server-side |
| Access denied | Viewer or wrong workspace attempts edit | No unauthorized mutation; safe error; no data leaks |
| Status move | Task version matches; valid transition | New status/version confirmed |
| Concurrent edit | Task version is stale | 409 conflict (proposed); fetch current task and offer explicit recovery |
| Timeout | Create reaches server but response lost | UI indicates unknown; reconcile or retry with same operation key without duplicate |
| Search | Search A followed by search B; A finishes last | B's current results remain visible |
| Keyboard | User does not use drag and drop | Can open/edit/move task and receive accessible feedback |

## Independent exercise

Rewrite these requirements in your own words, choose one constraint, and explain what feature you would defer first and why.
