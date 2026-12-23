# 01 — Requirements and Capacity Estimation

**Status: Guided practice complete (16/16); TaskSpace design lab and independent assessment pending.** These explanations and guided scores are learning references, not practical verification. [Progress](../../PROGRESS.md)

**Guided study notes:** [Capacity estimation, formulas, worked TaskSpace examples and interview revision](guided-capacity-notes.md).

## 1. Design before coding

System design is deciding how pieces work together under constraints, including failures. Frontend design covers browser resources, component boundaries, rendering, state ownership, networking, performance, accessibility and user experience. Backend design covers authoritative data, access control, transactions and scalable processing. The interface between them is a contract, not a handoff of responsibility.

**Example:** In a ticket booking system, the frontend displays eligible seats, selected seats, payment progress and errors. The backend decides availability, atomically reserves a seat, validates payment and issues a booking. A browser countdown is not the lock. If two users request the same seat, an atomic backend operation grants only one reservation; the loser sees a conflict. Unknown payment outcomes must be reconciled rather than triggering a second charge.

### Requirements checklist

| Category | Meaning | TaskSpace example |
| --- | --- | --- |
| Functional (FR) | User-visible capabilities | Create, search, filter, and move tasks |
| Non-functional (NFR) | Quality or constraint on behavior | p95 search response ≤ 500 ms under a defined test workload |
| Constraints | Limits imposed by reality | Small team, timebox, infrastructure budget |
| Assumptions | Unconfirmed facts used to estimate | 10,000 daily active users (hypothetical) |
| In scope | Minimum useful implementation | One workspace board, task CRUD, status transitions |
| Out of scope | Explicitly deferred | Video calls, billing, complex automations |

Accessibility, authorization, availability, performance, maintainability, privacy and reliability are NFR concerns, but each can also generate specific functional requirements. Questions are not assumptions: ask whether upload includes video; then record the agreed answer or a qualified estimate.

## 2. Design frameworks

Use RADIO: **Requirements → Architecture → Data model → Interface → Optimizations**. CCDAO similarly helps organize a component-level answer: requirements/constraints, components, data, API/interface and optimization. These are prompts for thinking, not a substitute for choosing trade-offs.

High-level design (HLD) describes major boundaries, communication and ownership. Low-level design (LLD) specifies component contracts, state transitions, validation and implementation details.

```mermaid
flowchart LR
  U[User] --> R[Requirements and constraints]
  R --> H[High-level design]
  H --> L[Low-level contracts and components]
  L --> V[Vertical slice]
  V --> T[Tests and measurements]
  T -->|Refine| R
```

## 3. Acceptance criteria and thin vertical slices

Describe a precise initial condition, action and observable expected result.

**GIVEN** an authorized user can edit task t101 in workspace w1, **WHEN** they set its status to Done, **THEN** the server accepts a valid transition, the UI displays Done, and a reload retrieves Done. If authorization is denied, the UI shows a safe error and no unauthorized update is made. If the connection drops after submission, the UI identifies the result as unknown and reconciles safely.

Build a steel thread: one vertical feature from UI to contract to authoritative data to observable outcome. A simple, robust slice is a stronger starting point than many half-built screens.

## 4. Metrics and objectives

- **SLI (indicator):** actual measured result, such as successful requests / eligible requests or p95 latency.
- **SLO (objective):** internal numerical target, e.g. 99.9% success for eligible requests within a 30-day window.
- **SLA (agreement):** external commitment, sometimes with remedies and exclusions. Do not infer contractual compliance solely from a similar internal metric.

For 20,000 eligible requests, 99.9% SLO permits 20 failures. If actual failures are 30, success SLI is 19,970 / 20,000 = **99.85%**, error budget consumption = 30 / 20 × 100 = **150%**. SLO missed. A given 99.5% SLA numerical target would be met under the same measurement rules, but agreement terms may differ.

Latency is time per request or user journey; throughput is work per time. p95 is the 95th percentile, not an average. Measure user action to visible result as well as server latency.

## 5. Estimate workload, storage, traffic and memory

Use explicit units (decimal MB/GB here) and clearly state assumptions. See [formulas](../../revision/formulas.md) for the complete reference.

### Worked LearnHub example (reference only)

Assume 72,000 daily active users, 24 requests each, peak factor 5, mean in-flight duration at peak 0.4 s, average response 50 KB, 30 days/month.

- Requests/day = 72,000 × 24 = 1,728,000.
- Average RPS = 1,728,000 / 86,400 = 20.
- Estimated peak RPS = 20 × 5 = 100 (assumption, not a load-test result).
- Mean in-flight at peak ≈ 100 × 0.4 = 40, assuming a stable rate and duration.
- API transfer/day = 1,728,000 × 50 KB = 86.4 GB; 30 days = 2.592 TB.
- Average response bandwidth = 20 × 50,000 × 8 / 1,000,000 = 8 Mbps; peak = 40 Mbps. Excludes protocol overhead, uploads and other assets.
- If file uploads total 20 GB/day, storage grows 600 GB in 30 days before deletions, replication or compression.

### Browser estimate

200,000 records × 2 KB ≈ **400 MB** of modeled payload/object data. Actual JavaScript heap may be higher due to overhead. Fetching 50 records × 2 KB ≈ **100 KB = 0.1 MB**, not 0.01 MB. Virtualization reduces mounted rows and rendering cost, but retained data still occupies memory. Use pagination plus virtualization when both dimensions are a problem.

A bundle of 700 KB with a 500 KB budget is 200 KB (40%) over budget. Be precise about transfer size versus parsed/uncompressed size.

## 6. Bottlenecks and testing

```mermaid
flowchart LR
  F["Frontend delivery: 200 RPS"] --> B["Backend: 80 RPS"]
  B --> D["Database: 150 RPS"]
```

Assuming comparable request units, one request traverses each serial layer, and other constraints do not dominate, modeled capacity is min(200, 80, 150) = 80 RPS. If demand is 100 RPS, capacity shortfall = 20 RPS. Upgrade backend to 180 RPS: capacity becomes 150 RPS; utilization = 100/150 = 66.7%; spare capacity = 50 RPS. Real capacity depends on workload, queues, resource contention and caching. Requests above capacity may queue, time out or be shed.

If a measured user journey is 1,000 ms and frontend work is 800 ms, it represents 80% of that journey; prioritize the largest measured attributable stage (e.g. DOM work), not automatically the API.

| Test / tool | Purpose |
| --- | --- |
| Load test | Check expected steady workload |
| Spike test | Check sudden traffic surges |
| Soak test | Check long-running resource leaks or degradation |
| Browser Network panel | Inspect waterfalls, payload and latency |
| Browser Performance / React Profiler | Investigate long tasks, layout, re-renders |
| Web Vitals / field data | Observe real-user experience; distinguish lab and field |

## 7. TypeScript estimation example

```ts
type Workload = {
  dailyUsers: number;
  requestsPerUser: number;
  peakFactor: number;
  meanLatencySeconds: number;
  responseBytes: number;
};

function estimate(w: Workload) {
  const dailyRequests = w.dailyUsers * w.requestsPerUser;
  const averageRps = dailyRequests / 86_400;
  const peakRps = averageRps * w.peakFactor;
  return {
    dailyRequests,
    averageRps,
    peakRps,
    meanInFlight: peakRps * w.meanLatencySeconds,
    dailyTransferGB: dailyRequests * w.responseBytes / 1e9,
    peakMbps: peakRps * w.responseBytes * 8 / 1e6,
  };
}
```

This is an illustrative calculation. Validate inputs in real code and test unit conversions, zero workload, unrealistic assumptions and peak scenarios.

## 8. Interview answers

**How do you start a frontend system design?** Clarify actors, FR/NFR, scale and constraints; define scope and acceptance criteria; draw architecture; decide data/state ownership, component and API contracts; evaluate bottlenecks, failure behavior, security and accessibility; then explain trade-offs and validation.

**Why not load every record?** It consumes transfer, memory and processing even if only a few are visible. Fetch a bounded result set, use stable pagination and cache deliberately; virtualize large mounted lists when profiling justifies it.

**How do you choose an optimization?** Observe the bottleneck, create a hypothesis, measure a baseline, make a targeted change, verify with the same workload and check regressions.

## 9. Manual verification — pending

- [ ] Write five FRs, five measurable or testable NFRs, assumptions, constraints and explicit scope for TaskSpace.
- [ ] Calculate RPS, bandwidth, storage and browser memory using stated units. Change one assumption and recalculate.
- [ ] Draw a HLD and LLD of task creation; write acceptance criteria for success, 403, conflict and unknown outcome.
- [ ] Explain why client validation cannot guarantee backend authorization or concurrency correctness.
- [ ] Complete a fresh independent Pillar 1 assessment and log practical evidence in [progress](../../PROGRESS.md).

[Next: Application Architecture](../02-application-architecture/README.md)
