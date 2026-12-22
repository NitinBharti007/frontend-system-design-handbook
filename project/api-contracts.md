# TaskSpace — Proposed API contract

**Draft, not running endpoints.** REST is a reasonable first choice for resource-oriented CRUD. Evaluate BFF or GraphQL only when demonstrated composite-query needs justify the overhead. Protected requests validate authenticated identity, workspace membership and resource ownership on the server.

Base: `/api/v1/workspaces/{workspaceId}/projects/{projectId}/tasks`

| Method | Resource / action | Response |
| --- | --- | --- |
| GET | Base?search=bug&status=todo&limit=50&cursor=... | 200, page with items and nextCursor |
| POST | Base, Idempotency-Key header | 201 new task or documented replay response |
| GET | Base/{taskId} | 200 task |
| PATCH | Base/{taskId}/status | 200 task with new version |
| PATCH | Base/{taskId} | 200 task with updated fields |
| DELETE | Base/{taskId} (later scope) | 204 if authorized and applicable |

Example creation body:

```json
{ "title": "Fix search race", "description": null }
```

Example response (illustrative):

```json
{
  "id": "t101",
  "workspaceId": "w1",
  "projectId": "p1",
  "title": "Fix search race",
  "description": null,
  "status": "todo",
  "assigneeId": null,
  "version": 1,
  "updatedAt": "2026-12-22T08:00:00Z"
}
```

Status update body:

```json
{ "status": "done", "expectedVersion": 1 }
```

| HTTP status | Meaning / UI response |
| --- | --- |
| 400 | Invalid request; field-specific feedback |
| 401 | Authentication missing/expired; reauthenticate safely |
| 403 | Authenticated but forbidden; no unauthorized change |
| 404 | Resource absent or intentionally concealed according to access policy |
| 409 | Version conflict or incompatible idempotency reuse; reconcile current state |
| 429 | Rate limited; honor Retry-After when present |
| 5xx | Server failure; retry eligible reads, reconcile writes safely |

```json
{
  "error": {
    "code": "VERSION_CONFLICT",
    "message": "Task changed since you opened it.",
    "requestId": "req_example"
  }
}
```

Idempotency key: generate once per creation intent, scope to authenticated actor and endpoint, atomically store operation/result, reject incompatible payload reuse, define retention/replay semantics. A lost response does not establish failure; retry the same intent/key or check operation status. Do not retry all mutations automatically. Atomic server compare-and-set prevents lost updates; UI can display current version and offer retry/edit.

Read: debounce committed search, use AbortSignal, scope query entries to workspace/project/filters/identity. Validate response before adapting. Treat error bodies as untrusted.

Actual contract tests, schema files and server implementation remain pending.
