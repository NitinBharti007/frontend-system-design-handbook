# Case studies and interview practice

**Status: Planned independent practice.** These designs complement TaskSpace where building each full application would be unnecessary. Use the common interview sequence: requirements → scale → architecture → data → interfaces → state and rendering → failures, security and accessibility → trade-offs → test signals.

| Case | Core frontend concerns | Essential failure or trade-off |
| --- | --- | --- |
| Search/autocomplete | Debounce, cancellation, race prevention, keyboard focus, cache | Old responses, empty/error, mobile input |
| Social feed | Cursor pagination, cache, optimistic likes, images, virtual lists | Insertions and deduplication, offline |
| Messaging | SSE vs WebSocket, queues, per-conversation state | Duplicate IDs, ordering, reconnect/resume |
| Analytics dashboard | Parallel requests, aggregation, charts and workers | Partial failures, large data, range/timezone |
| E-commerce checkout | Cart merge, server totals, payment state and idempotency | Price change, unknown payment, no duplicate charge |
| Collaborative editor | Selection, patches, OT/CRDT concepts, reconnect | Concurrent edits, undo and conflict |
| Complex form workflow | Validation, drafts, step state, accessibility | Reload, partial save, invalid transitions |
| Component system | Public props, state machines, accessibility, variants | Over-generalization and keyboard edge cases |
| Collaborative task board | Ordering/ranks, optimistic mutation, tenant scopes | Concurrent moves, offline conflict, non-drag alternative |
| Multi-tenant permissions | Role/entitlement/flag distinction, scoped cache | Wrong-tenant reads/writes and role changes |
| File explorer | Tree state, lazy loading, uploads and progress | Resume, move conflict, memory cleanup |
| Streaming AI chat | Streaming text, abort, deterministic mock, incremental UI | Partial output and interrupted stream |
| Capstone: TaskSpace | Integrated design, tests, measurements, ADRs | Scope, evidence and trade-offs |

## Answer template

1. Clarifying questions and scope.
2. Functional requirements and measurable NFRs.
3. Capacity estimates with explicit assumptions.
4. High-level and component diagrams.
5. Entities, state owners and API contracts.
6. Happy path plus three failures and recovery.
7. Optimization decisions and security/accessibility.
8. Test strategy and trade-offs.

Prioritize the first, checkout, board and dashboard cases for deadline practice. Use the others as follow-up designs and labs. Do not claim implementation from a whiteboard answer.
