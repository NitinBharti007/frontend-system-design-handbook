# Quick Revision

**Purpose:** Refresh important ideas in 5–10 minutes **after** learning them. These pages are not substitutes for full lessons, practice labs, or independent assessment.

## Where should I start?

| Goal | Read |
| --- | --- |
| Learn Pillar 1 from the beginning | [Beginner-friendly Pillar 1 study guide](../pillars/01-requirements-and-estimation/notes.md) |
| Recall capacity calculations | [Formula cheat sheet](formulas.md) |
| Make a design decision | [Architecture decision guide](#architecture-decision-guide) |
| Avoid recurring errors | [Common mistakes](#common-mistakes) |
| Prepare for interviews | [Interview questions](#interview-questions) |
| Practice a full design | [Case studies](../case-studies/README.md) |

## Pillar 1: five-minute recall

1. **FR** = what users can do; **NFR** = how well the system works; **constraint** = a limit; **assumption** = an unverified planning input.
2. **Average RPS** describes typical demand; **peak RPS** describes a busy period. Do not size only for averages.
3. **Planned load/server** = safe capacity × target utilization. Round the required server count **up**.
4. **Failure planning** means recalculating capacity with failed instances removed.
5. **Trade-offs** require explaining why the chosen design meets requirements without unnecessary cost.

**Example from an earlier worksheet (not the final assessed lab):** 80 average RPS × 3 peak factor = 240 peak RPS. At 100 safe RPS/server and an 80% target, three healthy servers are required; tolerating one failed server means provisioning four.

**Final assessed TaskSpace scenario:** 240 peak RPS, 60 CPU-safe RPS/server, so 4 healthy servers or **5 for one-server failure tolerance**. The database is limited to 200 operations/s, so the 240 RPS spike needs DB load reduction or increased DB capacity.

## How to use this folder

- **After a lesson:** Spend five minutes recalling formulas and decisions without looking.
- **Before a lab:** Check common mistakes; do not copy a worked answer into your independent submission.
- **Before an interview:** Explain one trade-off aloud and justify it with assumptions.
- **After completing a pillar:** Add only genuinely useful revision points. Avoid duplicating entire chapters.

**Progress:** Pillar 1 guided practice (16/16), TaskSpace design lab (50/50), and EventFlow independent assessment (94/100) have passed. **1/12 pillars has passed its learning/design assessment; TaskSpace implementation remains unverified.** Other cross-pillar entries are reference material, not claims of completed learning.

[View verified progress and evidence requirements](../PROGRESS.md).


---

## Architecture decision guide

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


---

## Common mistakes

Use this checklist after studying a topic. For explanations and examples, open the [Pillar 1 study guide](../pillars/01-requirements-and-estimation/notes.md).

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


---

## Interview questions

**How to practice:** Answer each question aloud in 30–60 seconds **before** reading the model answer. Use the [full Pillar 1 guide](../pillars/01-requirements-and-estimation/notes.md) when an answer is unclear.

## Pillar 1: requirements and capacity

**1. What is the difference between FR, NFR, and constraints?**  
An FR defines a capability, an NFR defines a measurable quality or behavior target, and a constraint limits possible solutions.

**2. How do you decide MVP scope?**  
Identify essential user journeys, prioritize using Must/Should/Could/Won't, and agree on what is deferred.

**3. Why do you estimate peak RPS instead of using only average RPS?**  
Busy periods may be several times higher than the average. Capacity must account for expected bursts.

**4. How do you calculate required servers?**  
Divide peak RPS by planned RPS per server and round up. Planned RPS per server is safe capacity multiplied by target utilization.

**5. What is headroom?**  
The portion of modeled safe capacity that remains unused: 100% minus actual utilization.

**6. How do you plan for one server failure?**  
Calculate how many healthy servers must remain within the utilization target, then provision one additional identical instance.

**7. Why choose four servers rather than three or five in TaskSpace?**  
At 240 peak RPS and 100 safe RPS/server, four servers run at 60% normally and 80% after one failure. Three fail the one-server-failure target; five add cost beyond the stated requirement.

**8. What is the difference between throughput and in-flight concurrency?**  
Throughput is requests per second. Average in-flight concurrency is approximately throughput × mean duration in seconds, for a stable workload.

**9. How do you estimate bandwidth?**  
Multiply RPS by response bytes to find bytes/second, then multiply by eight for bits/second.

**10. Why are capacity calculations not proof of production readiness?**  
They rely on assumptions. Real traffic, latency, failure behavior, and dependency limits must be measured.

## Cross-pillar reference questions (not yet verified)

**11. HLD versus LLD?** HLD describes boundaries and communication; LLD defines interfaces, models, and behavior.

**12. How do you choose state ownership?** Server facts belong in a scoped server-state cache, navigable state in the URL, and local UI state near its consumers; derive values when possible.

**13. Why validate API responses at runtime?** TypeScript does not validate unknown JSON at runtime; validate and adapt at the boundary.

**14. Optimistic versus pessimistic updates?** Optimistic updates show provisional UI immediately and reconcile on failure; pessimistic updates wait for confirmation, especially for high-risk operations.

**15. Offset versus cursor pagination?** Offset supports page jumps but can shift with concurrent inserts; cursors provide a stable traversal position when properly designed.

**16. How do you identify frontend bottlenecks?** Measure a user journey, inspect network and rendering, change the measured bottleneck, then compare results.

## Independent assessment reminder

Guided exercise scores are not certification. Pillar 1 design lab (50/50) and independent assessment (94/100) are passed; implementation evidence remains pending.

[Track actual evidence](../PROGRESS.md).
