# 05 — API and Networking Engineering

**Pillar 5 · Balanced Fast Track study notes · 29 December 2026**

> **Learning status:** All twelve lessons studied; final assessment **28/30** (Security 9.5/10, Caching 9.5/10, Reliability 9/10). TaskSpace frontend API integration was merged in [PR #6](https://github.com/NitinBharti007/taskspace/pull/6) and [PR #7](https://github.com/NitinBharti007/taskspace/pull/7), both after successful GitHub Quality Checks. These checks do not prove that a production backend, authentication, idempotency store or multi-user concurrency control exists.

## What you will learn

1. HTTP, browser networking and request lifecycles.
2. Methods, status codes, headers and REST resource contracts.
3. Fetch, typed errors, loading, cancellation and timeouts.
4. Safe retries, exponential backoff, idempotency and uncertain write outcomes.
5. Concurrency, stale responses, pagination, filtering and URL state.
6. Authentication, authorization, cookies, CORS, CSRF and resource-level access.
7. HTTP and application caching, TanStack Query and invalidation.
8. Reliability, observability, optimistic updates and version conflicts.
9. How the ideas map to **actual TaskSpace code** and what remains conceptual.

---

## 1. How a browser reaches an API

Suppose a user opens a TaskSpace project and the page needs tasks. The browser resolves the server name using DNS, establishes a connection (normally protected by TLS for HTTPS), sends an HTTP request, and receives a response. Modern browsers can reuse connections and multiplex requests, depending on the HTTP version and infrastructure.

```mermaid
sequenceDiagram
  participant U as User
  participant B as Browser / Next.js UI
  participant Q as TanStack Query
  participant A as Next.js API route
  participant R as Task repository
  U->>B: Open project
  B->>Q: Request project tasks
  Q->>A: GET /api/projects/p1/tasks
  A->>R: Read tasks for p1
  R-->>A: Task records
  A-->>Q: 200 JSON
  Q-->>B: Cached task data
  B-->>U: Render task board
```

**Request** = method + URL + headers + optional body. **Response** = status + headers + optional body. A successful TCP connection does not guarantee an application-level success: HTTP 404 and 503 are still valid HTTP responses.

**Latency budget example:** DNS 20 ms + connection/TLS 60 ms + server 100 ms + transfer 20 ms = **200 ms** for a cold request. A reused connection can eliminate some setup costs. These are illustrative numbers, not TaskSpace measurements. Sequential requests add waiting time; independent requests can often run concurrently.

**Waterfall mistake:** Fetch project, wait; fetch tasks, wait; fetch summary, wait, even when the latter two are independent. Prefer parallel independent requests or a purpose-built backend-for-frontend (BFF) aggregation endpoint when appropriate. Do not parallelize operations that have a real dependency.

## 2. HTTP methods and status codes

| Method | Typical purpose | Safe to repeat automatically? |
| --- | --- | --- |
| GET | Read resource | Usually yes, with bounded retry |
| POST | Create or trigger operation | **No**, unless backend guarantees idempotency |
| PUT | Replace a resource | Intended to be idempotent; verify server semantics |
| PATCH | Partial update | Depends on operation and concurrency design |
| DELETE | Delete resource | Intended to be idempotent in effect; response may differ |

**Safe** means intended not to change server state; **idempotent** means repeating the same operation has the same intended final effect. They are different concepts. GET is both safe and idempotent by design. PUT and DELETE are idempotent but not safe. POST is generally neither.

| Status | Meaning in TaskSpace |
| --- | --- |
| 200 | Tasks loaded or updated |
| 201 | Task created |
| 204 | Successful operation with no response body |
| 304 | Cached representation still valid after conditional request |
| 400 | Invalid JSON or request shape |
| 401 | No valid authentication |
| 403 | Authenticated but not permitted |
| 404 | Missing or intentionally concealed resource |
| 409 | Concurrent version conflict or incompatible state |
| 422 | Semantically invalid input when the API chooses this convention |
| 429 | Rate limited; inspect `Retry-After` |
| 500 | Unexpected server failure |
| 502/503/504 | Gateway/upstream unavailable or timed out |

**Important:** A rejected `fetch()` usually means a network/abort-level problem; `fetch()` does **not** reject merely because the server returned 404 or 500. Always check `response.ok`.

## 3. REST contracts and boundaries

A consistent resource API might expose:

```text
GET   /api/projects/p1/tasks
POST  /api/projects/p1/tasks
PATCH /api/projects/p1/tasks/t1
```

Example creation:

```http
POST /api/projects/p1/tasks
Content-Type: application/json

{"title":"Build project dashboard"}
```

A successful response could be `201 Created` with the newly created task. A useful error contract is stable, typed and safe to display:

```json
{
  "code": "TASK_NOT_FOUND",
  "message": "Task not found",
  "requestId": "req-123"
}
```

The exact shape above is a **proposed contract**, not TaskSpace's current response. Today the TaskSpace API often responds with `{ "error": "..." }`.

**REST vs alternatives:** REST is straightforward for resource CRUD and HTTP caching. GraphQL gives clients flexible selection but adds schema, authorization and caching complexity. RPC can be natural for actions. A BFF aggregates backend calls for one frontend experience but adds another maintained layer. Choose based on consumer needs, not fashion.

**Contract discipline:** Define required/optional fields, pagination, error codes, timestamp format and units. Adding an optional field is usually compatible; renaming a required field or changing price units is breaking. Deploy backward-compatible adapters and contract tests before removing old fields.

## 4. Fetch lifecycle, runtime validation and typed errors

A robust request goes through idle → pending → success or error, with cancellation as a distinct outcome. Separate **transport DTOs** from domain objects; TypeScript types disappear at runtime.

```ts
import { z } from "zod";

const taskDto = z.object({
  id: z.string(),
  projectId: z.string(),
  title: z.string(),
  status: z.enum(["todo", "in_progress", "done"]),
  createdAt: z.string().datetime(),
});

async function getTasks(projectId: string, signal?: AbortSignal) {
  const response = await fetch(
    `/api/projects/${encodeURIComponent(projectId)}/tasks`,
    { signal },
  );
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  return z.array(taskDto).parse(await response.json());
}
```

**Why Zod?** A backend can send malformed data even when the TypeScript interface claims otherwise. Runtime validation detects contract drift at the boundary. The actual TaskSpace `task.dto.ts` and mapper already do this.

**Cancellation:** When the user navigates to another project, TanStack Query passes an `AbortSignal` to the query function. Forwarding it to `fetch` lets the browser cancel obsolete work. Cancellation does **not** undo a server mutation already processed.

**Timeout:** A timeout stops waiting; it does not prove the server did not complete a write. For a GET, a bounded retry is often fine. For POST, reconcile the outcome or use server-enforced idempotency.

## 5. Loading, errors and UX recovery

Avoid one global `loading` flag for the entire application. Distinguish initial load, background refresh, mutation pending, empty result and failure. An empty task list is a successful response with zero records, not a network error.

| State | Good user experience |
| --- | --- |
| Initial loading | Skeleton or clear loading indicator |
| Background refetch | Keep cached data visible; optional subtle refresh indicator |
| Empty list | Explain that no tasks exist; offer create action |
| Search has no matches | Suggest clearing filters |
| Read failure | Error + retry control |
| Mutation pending | Disable duplicate submission; show saving state |
| Mutation failure | Restore appropriate UI state; show actionable message |
| Unknown POST outcome | Warn that creation may have succeeded; check server before resubmitting |

Avoid exposing raw stack traces, tokens or internal database messages in UI error text.

## 6. Retries, backoff and idempotency

**Transient** failures (some 429, 502, 503, 504 or genuine network failures) may recover. **Permanent** failures (400, 401, 403, 404) generally should not be retried unchanged.

A typical delay formula is:

```text
delay = min(cap, base × 2^attempt) + jitter
```

For base 500 ms and attempts 0, 1, 2, delays before jitter are 500 ms, 1,000 ms and 2,000 ms. Jitter prevents thousands of clients retrying simultaneously. Respect `Retry-After` when supplied. Set a maximum attempt count and total time budget.

**Idempotency example:** A user presses Add Task; the server creates it but the response is lost. Retrying a normal POST might create a duplicate. A proposed production protocol:

```http
POST /api/projects/p1/tasks
Idempotency-Key: 8f1c...same-logical-operation
Content-Type: application/json

{"title":"Build dashboard"}
```

The client creates one key per logical operation and **reuses it** on retries. The backend atomically reserves the key, associates it with the authenticated actor and request fingerprint, commits the task, and persists a replayable outcome. Unique constraints and transaction semantics prevent concurrent duplicate writes. The server must define key expiry and behavior for a reused key with different payload.

**Critical limitation:** Sending a header alone cannot provide idempotency. The current TaskSpace local JSON repository does **not** implement durable idempotency. Its automatic POST retries are intentionally disabled.

## 7. Concurrency, race conditions and stale responses

Example: a user searches `de` then `design`. The first request may finish last. If both responses blindly overwrite the same state, stale `de` results appear.

Solutions: include search/filter/page in the query key, cancel obsolete requests, and let the query library associate responses with the correct key. Debounce text input (e.g., 300–350 ms) to reduce request volume; debouncing alone is **not** a correctness guarantee.

**Concurrent task edits:** User A and B both load version 3. A changes status to Done; B changes it to In Progress. Without version checks, the later write silently wins.

A proposed backend operation:

```sql
UPDATE tasks
SET status = 'done', version = version + 1
WHERE id = 't1' AND project_id = 'p1' AND version = 3;
```

If zero rows were updated, return `409 Conflict` (or a consistent conditional-request status such as `412` when using ETags), refetch latest state and ask the user to resolve the conflict. **This is a future backend design, not a currently enforced TaskSpace feature.**

## 8. Pagination, search and filtering

For large datasets, avoid loading every task and filtering everything in the browser.

**Offset pagination:** `GET /tasks?page=3&limit=20`. Easy to implement and jump to pages, but concurrent insertions/deletions can cause duplicates or skipped records.

**Cursor pagination:** `GET /tasks?after=cursor&limit=20`. Better for moving through frequently changing feeds when the cursor uses a stable sort key, but arbitrary page jumps are harder.

For `25,000` daily active users, DAU alone does not determine request rate. Example: if each user opens 10 task views/day, that is `250,000` reads/day or about `2.9` average reads/second; peaks may be many times higher. This is an illustrative estimate, not measured traffic.

**URL state:** Search, status, sort and page belong in the URL when users should be able to share or refresh the view. Local input state can be debounced before updating URL state. Query keys must include all server-relevant inputs.

**Actual TaskSpace:** Search and status are URL-backed and filtered client-side over the project task list. Server-side pagination and filtering are not yet implemented.

## 9. Authentication and API security

**Authentication** asks *who are you?* **Authorization** asks *may you do this action on this resource?* Never trust a project ID or user ID simply because the frontend supplied it.

Proposed secure request flow:

```mermaid
flowchart TD
  A[Request] --> B{Valid server session?}
  B -- No --> C[401]
  B -- Yes --> D{Member of this project?}
  D -- No --> E[403 or concealed 404]
  D -- Yes --> F{Role permits action?}
  F -- No --> G[403]
  F -- Yes --> H{Task belongs to project?}
  H -- No --> I[404]
  H -- Yes --> J[Validate and execute]
```

- Use a verified server-side session, never an arbitrary client-provided `userId`.
- Protect session cookies with `HttpOnly`, `Secure` and an appropriate `SameSite` policy.
- Handle session expiration, rotation and logout invalidation.
- Protect cookie-authenticated state-changing operations against CSRF.
- CORS is a browser cross-origin access control mechanism, **not** authentication or authorization.
- XSS can still issue actions from a compromised origin even when `HttpOnly` hides the cookie value; prevent injection with safe rendering, careful HTML handling and defense-in-depth.
- Check **resource-level authorization** on every request (IDOR/BOLA prevention), including both project membership and operation-specific role permissions.

**Actual TaskSpace:** These are study requirements. It does not yet have a real identity provider, memberships or enforced RBAC. Do not describe the existing API routes as multi-tenant secure.

## 10. Caching and network efficiency

There are multiple independent caches:

| Layer | Responsibility | Example |
| --- | --- | --- |
| Browser HTTP cache | Honor cache headers, ETag and conditional requests | Public/static assets |
| CDN | Serve shareable responses close to users | Public catalog data |
| TanStack Query | Client-side server-state freshness and deduplication | Project tasks |
| Local UI state | Input values, modal visibility | Search field text |

**HTTP headers:** `Cache-Control: private, max-age=60` permits private caching for a minute; `no-store` asks caches not to store the response; `ETag` + `If-None-Match` can yield `304 Not Modified`. Choose policy according to sensitivity and freshness needs.

**TanStack Query example:**

```ts
useQuery({
  queryKey: ["tasks", projectId],
  queryFn: ({ signal }) => fetchTasks(projectId, signal),
  staleTime: 30_000,
  gcTime: 300_000,
});
```

`staleTime` = how long cached data counts as fresh. `gcTime` = how long **inactive** query data is retained before garbage collection. A stale query can still display cached data while refetching.

**Invalidation:** After a task changes, invalidate its project task list. If dashboard summaries have separate keys, invalidate those too; invalidating `["tasks", projectId]` does not automatically invalidate `["dashboard", projectId]`.

**Actual TaskSpace:** PR #6 added the 30-second stale time, five-minute garbage collection time, bounded transient GET retries and abortable fetch. TaskSpace's API GET response currently uses `Cache-Control: no-store`; this does not disable TanStack Query's in-memory application cache.

## 11. Reliability, optimistic UI and observability

A reliable frontend does not assume that a successful-looking UI means the backend saved a change.

**Optimistic status change sequence:**

```mermaid
sequenceDiagram
  participant U as User
  participant Q as Query cache
  participant S as Server
  U->>Q: Mark task A Done
  Q-->>U: Show Done immediately
  Q->>S: PATCH task A
  alt Success
    S-->>Q: Authoritative task status
    Q-->>U: Confirm and reconcile
  else Failure
    S-->>Q: Error
    Q-->>U: Restore task A only; show error
  end
```

A whole-list rollback can erase a second, successful change. PR #7 replaced this with a per-task rollback and applies the server-returned status after success. It also avoids refetching over another pending project status mutation.

**Important boundary:** The current task board disables status controls while a mutation is pending. Its frontend rollback logic does **not** solve overlapping writes to the same task across tabs or users. That requires server-side versions/conflict resolution.

**Observability:** Track API latency (p50/p95/p99), error rate, retries, cancellations, timeouts, rate limiting, duplicate-operation prevention and user-visible failure rate. For example, if 5 of 1,000 requests fail, request error rate is `5 / 1000 × 100 = 0.5%`. This is an example calculation, not a measured TaskSpace SLI. Avoid logging passwords, session tokens or sensitive task content.

## 12. TaskSpace practical integration and review

### Architecture and state ownership

```mermaid
flowchart LR
  UI[TaskBoard UI] --> Q[TanStack Query]
  Q --> API[Typed task API client]
  API --> ROUTE[Next.js route handlers]
  ROUTE --> SERVICE[Task service]
  SERVICE --> STORE[Local JSON repository]
```

| Concern | Actual location | Implemented? |
| --- | --- | --- |
| DTO runtime validation | `src/features/tasks/models/task.dto.ts` and mapper | Yes |
| Task API client and typed HTTP errors | `src/features/tasks/api/task-api.ts` | Yes, PR #6 |
| AbortSignal and bounded GET retries | `src/features/tasks/hooks/use-project-tasks.ts` | Yes, PR #6 |
| Cache freshness and invalidation | Same hook | Yes, PR #6 |
| Per-task optimistic rollback | `src/features/tasks/models/task-mutation.ts` and hook | Yes, PR #7 |
| Actionable mutation messages | `TaskBoard.tsx` and mutation helper | Yes, PR #7 |
| Focused unit tests | Task API and mutation test files | Yes; CI passed |
| Authentication and RBAC | Identity and membership infrastructure | No |
| Atomic idempotency keys | Persistent transactional backend | No |
| Server-enforced entity versions | Repository and PATCH API | No |
| Server-side search/pagination | Task list API | No |

**Verified implementation evidence:**
- [PR #6 — safer task API reads, retries and cache policy](https://github.com/NitinBharti007/taskspace/pull/6)
- [PR #7 — isolated optimistic rollback and mutation errors](https://github.com/NitinBharti007/taskspace/pull/7)
- [TaskSpace reliability implementation notes](https://github.com/NitinBharti007/taskspace/blob/main/docs/pillar-5-api-reliability.md)

Both PRs passed their GitHub Quality Checks before merging. CI verifies the configured checks; it is not a substitute for end-to-end production behavior or security review.

### Worked scenario: a lost create-task response

1. User submits “Build dashboard”.
2. Server might save it, but the response never reaches the browser.
3. The client cannot infer from a timeout whether the task exists.
4. **Current TaskSpace:** automatic create retries are disabled; user should refresh and verify before submitting again.
5. **Future production design:** generate a stable operation key, atomically persist its outcome, replay it on retries, and add tests for concurrent duplicate POSTs.

### Worked scenario: two independent optimistic updates

1. Task A and B both start in `todo`.
2. UI optimistically changes A to `done` and B to `in_progress`.
3. B succeeds; A fails.
4. A whole-list snapshot rollback would accidentally restore B to `todo`.
5. A per-task rollback restores only A, leaving B's successful state intact.

The existing board serializes status edits through a shared pending control, but the helper's isolated rollback behavior is tested independently.

### Key design decisions and trade-offs

| Decision | Benefit | Trade-off |
| --- | --- | --- |
| TanStack Query for server state | Deduplication, freshness, cancellation | Requires deliberate keys and invalidation |
| Zod at API boundary | Detect malformed transport data | Runtime validation overhead |
| Disable POST retry without idempotency | Avoid accidental duplicates | User may need manual reconciliation |
| Optimistic status UI | Immediate perceived responsiveness | Needs rollback and server reconciliation |
| Project-scoped query key | Avoid cross-project cache mixing | Filtered/paginated server data needs richer keys |
| Local JSON repository for learning | Simple, low setup cost | Not suitable for distributed transactions or multi-user guarantees |

### Common mistakes and corrections

1. **“The user belongs to the project, so they can edit.”** Membership is not sufficient; check role/permission per action.
2. **“Invalidate task queries and all dashboard data updates automatically.”** Invalidate each affected query-key family.
3. **“Retry POST twice when fetch fails.”** A lost response is ambiguous; require server-enforced idempotency before automatic retries.
4. **“Rollback the entire cached task list.”** This can erase unrelated successful mutations; restore only affected entities and coordinate overlapping writes.
5. **“TypeScript validates JSON from the network.”** It does not; validate runtime DTOs.
6. **“Abort means the server canceled my update.”** Not necessarily; request cancellation and transaction cancellation differ.
7. **“CORS protects my private task data.”** No; backend authentication and authorization are essential.
8. **“30-second staleTime means the cache is deleted after 30 seconds.”** No; staleTime and gcTime serve different purposes.

## Interview questions and concise answers

**Q1. Why does `fetch` need an `ok` check?** HTTP 4xx/5xx responses resolve normally; network failures usually reject.

**Q2. When is a retry safe?** When the operation is read-only or idempotent, failure is plausibly transient, and the retry is bounded.

**Q3. What prevents duplicate task creation after a timeout?** A server-enforced idempotency key backed by atomic persistence; a client-only UUID header is insufficient.

**Q4. Why put project ID in a query key?** Different projects must not share one cache entry.

**Q5. How do you avoid stale search results?** Stable parameterized query keys, cancellation and debouncing for efficiency.

**Q6. Why is `HttpOnly` not a complete XSS defense?** It hides the cookie from JavaScript but injected code can still act as the user on the origin.

**Q7. How do you detect conflicting edits?** Conditional versioned updates and explicit conflict responses.

**Q8. Why not rollback a whole list?** It can undo unrelated successful optimistic mutations.

## Final assessment record

**A — Security: 9.5/10.** Correct auth, cookies, status codes and project checks. Improvement: enforce operation-specific permissions, not membership alone.

**B — Caching: 9.5/10.** Correct query keys, freshness and invalidation. Improvement: invalidate independently keyed dashboard summaries as well as task lists.

**C — Reliability: 9/10.** Correct idempotency, retry and versioning concepts. Improvement: avoid unconditional POST retries and match optimistic updates to the actual cache shape.

**Total: 28/30 (93.3%).** Pillar 5 learning and current frontend practical integration are complete; advanced backend security, transactional idempotency and version conflict enforcement remain future implementation work.

## One-page revision sheet

- HTTP = method, URL, headers, optional body → status, headers, optional body.
- GET safe/idempotent; POST not inherently retry-safe.
- `fetch` does not throw on HTTP 500; check `response.ok`.
- AbortSignal cancels obsolete reads, not already-committed writes.
- Retry transient errors with bounds, backoff, jitter and `Retry-After`.
- POST timeout = unknown outcome; use durable server-side idempotency.
- Query keys include project and all server-relevant filters.
- `staleTime` controls freshness; `gcTime` controls inactive retention.
- Invalidate every affected query family, including summaries.
- Authenticate the caller, then authorize the specific resource and action.
- Prevent IDOR/BOLA with server-side ownership and permission checks.
- Use Zod for untrusted DTOs; TypeScript types alone do not validate JSON.
- Use version checks for concurrent edits; use scoped optimistic rollback.
- Measure latency, errors, retries and user-visible failures.

**Next:** [Pillar 6 — Component Architecture and UI Engineering](../06-component-architecture-and-ui/notes.md). Continue Balanced Fast Track: grouped lessons, TaskSpace component exercises and one final assessment.
