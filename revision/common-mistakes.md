# Common Mistakes — Quick Corrections

Use this checklist after studying a topic. For explanations and examples, open the [Pillar 1 study guide](../pillars/01-requirements-and-estimation/guided-capacity-notes.md).

## Pillar 1: requirements and capacity (guided practice completed)

| Mistake | Remember instead |
| --- | --- |
| Mixing FR, NFR, and constraints | FR = capability; NFR = quality target; constraint = limit. |
| Writing “fast” without a measurable target | State metric, target, workload, and test conditions. |
| Treating a guessed multiplier as measured traffic | Label assumptions and validate with data. |
| Sizing only for average RPS | Calculate expected peak traffic. |
| Rounding server counts down | Use **ceil** to round up. |
| Confusing planned RPS/server with safe capacity | Planned load = safe capacity × target utilization. |
| Checking only the normal operating case | Recalculate after required server failures. |
| Picking the most servers without cost reasoning | Choose the lowest-cost configuration meeting requirements and explain the trade-off. |
| Assuming extra app servers fix all failures | Consider load balancer, database, and downstream dependencies. |
| Mixing MB/s and Mbps | Bytes × 8 = bits. |
| Using 400 milliseconds as 400 seconds | Convert 400 ms to **0.4 s**. |
| Calling in-flight requests “online users” | Request concurrency and user count are different. |
| Treating raw task data as total disk usage | Include indexes, backups, replication, and metadata in real planning. |

## Cross-pillar reference: revisit when those pillars are taught

| Mistake | Correction |
| --- | --- |
| Treating TypeScript types as runtime JSON validation | Validate external data at the boundary. |
| Deep-cloning every update | Prefer targeted immutable changes and structural sharing. |
| Putting every state value in one global store | Choose ownership by lifecycle and source of truth. |
| Assuming a timeout means a write failed | The outcome may be unknown; reconcile safely. |
| Showing payment success before backend confirmation | Confirm authoritative outcome first. |
| Assuming UI checks enforce authorization | Enforce authorization on the server. |
| Assuming offset pagination gives stable results during inserts | Understand duplicates/skips and consider cursors or snapshot semantics. |
| Assuming DTO field renames are always compatible | Use a backward-compatible migration plan. |
| Assuming virtualization removes all data memory | It reduces rendered rows, not necessarily retained data. |
| Assuming an unmeasured optimization is faster | Benchmark the bottleneck and compare results. |

**Status note:** The cross-pillar reminders are reference material; they do not imply the corresponding pillars are independently completed.

[Progress and next lab](../PROGRESS.md).
