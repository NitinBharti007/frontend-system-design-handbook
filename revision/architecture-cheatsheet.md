# Architecture decision guide

Use this as a checklist for reasoning, not an automatic rule.

| Decision | Starting choice | Reconsider when |
| --- | --- | --- |
| Architecture | Modular monolith | Independent ownership/deployments clearly justify integration overhead |
| Shared state | Nearest owner / props | Cross-route client-owned state and shared actions emerge |
| Server state | Scoped query cache | Special normalized, streaming or offline requirements need more |
| Navigable state | URL params | Values are private, ephemeral or not appropriate for URL |
| Derived values | Compute from source | Computation measured expensive; memoize or use server aggregate |
| DTO mapping | Validate + adapter at boundary | Tiny stable use case can use a single validated mapping; avoid needless abstraction |
| Pagination | Bounded server query | Stable cursor for changing datasets; direct page navigation may favor offset |
| Mutation UI | Confirm irreversible/high-risk action | Reversible low-risk updates can be optimistic with proper rollback/reconciliation |
| Search | Local for small complete dataset | Use server search for large/partial datasets |
| Performance | Measure first | Target network, rendering, bundles, computation or memory based on evidence |
| Security | Server authority | Never substitute client convenience checks |
| Collaboration | Versioned server writes | Add realtime/offline/CRDT only when requirements warrant |

```mermaid
flowchart TD
  S[Identify state] --> A{Who owns truth?}
  A -->|Server| Q[Scoped query cache]
  A -->|Navigation| U[URL]
  A -->|Client| B{Where consumed?}
  B -->|One component or form| L[Local state or form]
  B -->|Nearby siblings| P[Lift state to parent]
  B -->|Distant routes| G[Feature client store]
  S --> D{Can derive?}
  D -->|Yes| C[Compute or select instead of storing]
```

The same fact can have a cached representation; avoid treating that as a second authority. Historical purchase snapshots are different facts.
