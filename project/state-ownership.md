# TaskSpace — Proposed state ownership

**Draft.** Authority and location are related but distinct.

| Data | Authority | Client representation |
| --- | --- | --- |
| Workspace membership and roles | Server | Identity-scoped query/session metadata |
| Tasks/projects/comments | Server | Query cache keyed by workspace/project/filters |
| Selected project/task | Router/URL for navigable view | Route params |
| Committed search, status, sort | URL | Validated search params |
| Search input before commitment | Search component | useState |
| Create/edit task draft | Form | React state or React Hook Form |
| Modal visibility / focus | Nearest UI owner | useState |
| Temporary drag preview / board preferences | Board client feature | Local reducer or feature store if shared |
| Counts / grouped columns | Derived from loaded data | Selector; label partial counts if paginated |
| Pending/offline operation log (later) | Client operation intent; server decides result | Explicit operation state; persistent queue only if needed |

```mermaid
flowchart LR
  URL[URL params] --> Q[Scoped query key]
  API[Backend API] -->|Validated records| Q
  Q --> S[Selectors and view models]
  S --> UI[Board and task UI]
  UI -->|Edit/move intent| M[Mutation coordinator]
  M -->|Expected version and operation ID| API
  M -->|Reconcile/invalidate| Q
  Draft[Local form state] --> M
```

No duplication of all query data into a global Zustand store. Cache is a local representation, not the authority. When identity or tenant changes, cancel or isolate outstanding requests, clear private cached data as appropriate, validate the new scope, and do not display prior tenant results.

Optimistic moves are a candidate for later because they improve feedback; first implement confirmed mutation and conflict recovery. For simultaneous optimistic moves, use operation-level reconciliation instead of losing later updates with a full-cache rollback.

A state owner must expose controlled actions; components should not mutate each other's private state. See [Pillar 3](../pillars/03-state-management-and-data-flow/README.md).
