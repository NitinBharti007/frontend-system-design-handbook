# TaskSpace — Proposed architecture

**Draft design, not an implementation.** A modular monolith with one frontend build is sufficient for a solo learner. The server implementation is unspecified; this diagram is a responsibility boundary, not an infrastructure deployment.

```mermaid
flowchart TD
  Browser["Browser: routes, UI, client state"] --> App["App composition and routing"]
  App --> Auth[Auth feature]
  App --> WS[Workspace feature]
  App --> Board[Board feature]
  Board --> Tasks[Tasks public contract]
  Board --> Project[Projects public contract]
  Tasks --> Cache[Query cache and validated data client]
  Project --> Cache
  WS --> Cache
  Auth --> API[Authoritative backend API]
  Cache --> API
  API --> Data[(Authoritative data)]
  API --> Access[Identity and membership checks]
```

Frontend owns interaction state, presentation and local drafts. Backend owns identities, membership, task records and concurrency. Do not trust tenant scopes from browser request alone.

## Proposed module ownership

| Module | Responsibility / public contract |
| --- | --- |
| Auth | Session status, sign-in/logout actions; no direct feature store coupling |
| Workspaces | Membership and selected workspace identity |
| Projects | Authorized projects and metadata |
| Tasks | Task list, task model, task queries and write intents |
| Board | Composition, filters, views and move workflow |
| Comments / collaboration (planned) | Comment/event contracts; integrate through stable public interfaces |
| Shared | Generic UI, API transport, formatting, configuration and test utilities |

App composition coordinates features; shared does not import feature internals. Board may use Tasks and Projects public interfaces. Prefer scoped data queries and URL navigation rather than global duplicate entities.

## Thin vertical slice sequence

```mermaid
sequenceDiagram
  participant U as User
  participant UI as Task form
  participant C as API client
  participant S as Backend
  participant DB as Authoritative store
  U->>UI: Submit task
  UI->>UI: Validate input and set pending
  UI->>C: Create intent with operation ID
  C->>S: POST workspace/project task
  S->>S: Validate identity, role, fields
  S->>DB: Atomically create or replay existing result
  DB-->>S: Task and version
  S-->>C: 201 or replay response
  C-->>UI: Validated task
  UI->>UI: Reconcile task query and show result
```

Separate clients and domain model from raw DTOs. Error path: 403 denies edit; 409 requires conflict handling; timeout is unknown until status is reconciled. Logs should contain safe event IDs, not sensitive task content.

## Alternative considered

Micro frontends would introduce independent deployment and cross-app integration overhead with no current organizational need. A flat app is quicker at first but can tangle feature rules. Adopt modular boundaries and incrementally extract only if measured needs change.

See [ADRs](engineering-decisions.md) and [state ownership](state-ownership.md).
