# Pillar 1 — Guided Capacity Estimation Notes

> **Status:** Study reference based on completed guided exercises (1, 2, 3A–3O). Examples are hypothetical; no load test or TaskSpace deployment has been verified.
>
> **Language:** Simple, professional English. **Units:** decimal KB = 1,000 bytes; MB = 1,000,000 bytes; 1 byte = 8 bits.

## 1. Start with requirements, not servers

A **functional requirement** describes what a system must do. TaskSpace examples: create a task, assign an owner, change status, search tasks, and restrict workspace access.

A **non-functional requirement** describes how well the system should work. Make it measurable: for example, *the task-search API should achieve p95 response time of at most 500 ms under a specified workload of 100 concurrent users and a 1,000-task dataset*. This is a proposed objective, not a measured result.

A **constraint** limits the design: three developers and a 14-day MVP. An **assumption** is an estimate that still needs validation. An **acceptance criterion** states an observable pass/fail result.

**MVP prioritization (MoSCoW):** Must have (authentication, workspace authorization, task CRUD, assignment, status), Should have (basic search/filter if time permits), Could have (minor enhancements), Won't have for this release (real-time collaboration, attachments, analytics). Actual scope requires stakeholder agreement.

## 2. Requests per second (RPS)

RPS measures the rate of incoming requests. RPM is requests per minute.

**Formula:** `RPS = RPM / 60`

**Example:** 600 active users each send 3 requests/minute.

- Total RPM = 600 × 3 = **1,800 RPM**.
- Average RPS = 1,800 / 60 = **30 RPS**.

If estimating from daily usage: `average RPS = (daily active users × requests per user per day) / 86,400`. State whether traffic is uniform or bursty.

## 3. Peak traffic is not average traffic

**Formula:** `estimated peak RPS = average RPS × assumed peak multiplier`

- Example A: 40 average RPS × 4 = **160 peak RPS**.
- Example B (Exercise 3N): 80 average RPS × 3 = **240 peak RPS**.

The multiplier is a planning assumption. Measure actual peaks when traffic data becomes available.

## 4. Server sizing and utilization

A server's **safe capacity** is a workload-dependent rate it can handle within defined latency and error limits. Do not treat a guessed RPS as a benchmark.

**Formulas:**

```text
planned RPS/server = safe RPS/server × target utilization fraction
minimum instances = ceil(peak RPS / planned RPS/server)
total safe capacity = healthy instances × safe RPS/server
utilization (%) = demand RPS / total safe capacity × 100
headroom (%) = 100 − utilization (%)
spare throughput (RPS) = total safe capacity − demand RPS
```

**Worked example (Exercise 3N):** Peak = 240 RPS, safe capacity = 100 RPS/server, target utilization = 80%.

1. Planned load per server = 100 × 0.80 = **80 RPS**.
2. Required servers = ceil(240 / 80) = **3**.
3. Total safe capacity = 3 × 100 = **300 RPS**.
4. Actual utilization = 240 / 300 × 100 = **80%**.
5. Headroom = 100 − 80 = **20%**; spare capacity = 60 RPS.

**Important distinction:** Planned per-server load (80 RPS) is used for sizing. Safe capacity (100 RPS) is used as the denominator when reporting actual utilization.

### Scaling for growth

With 200 RPS current demand and expected 50% growth:

- Additional demand = 200 × 0.50 = **100 RPS**.
- Forecast demand = 200 + 100 = **300 RPS**.
- At 100 safe RPS/server and 75% target utilization, plan for 75 RPS/server.
- Instances = ceil(300 / 75) = **4**.
- Actual utilization = 300 / (4 × 100) × 100 = **75%**.

## 5. Failure tolerance and cost trade-offs

**N+1 capacity planning** asks whether the system can still serve the required load after one instance fails. Evaluate the **remaining** capacity, not the original capacity.

**Exercise 3O:** Peak = 240 RPS, safe capacity = 100 RPS/server, target utilization ≤ 80%; one server may fail.

| Initial servers | Normal utilization | Servers after failure | Utilization after failure | Meets target after failure? |
| ---: | ---: | ---: | ---: | --- |
| 3 | 80% | 2 | 120% | No |
| 4 | 60% | 3 | 80% | Yes |
| 5 | 48% | 4 | 60% | Yes |

**Decision:** Four identical servers are the lowest-cost option among these choices that meets the modeled one-server-failure requirement. Three fail the requirement; five provide extra margin at higher instance cost.

This conclusion assumes even load distribution, comparable instance costs, functioning health checks and load balancing, and no bottleneck in the database or downstream services. Availability is not guaranteed by server count alone.

## 6. Storage and growth

**Formula:** `logical storage = entity count × average bytes/entity`

- Initial tasks: 10,000 × 2 KB = **20,000 KB = 20 MB**.
- New tasks per month: 5,000 × 2 KB = **10 MB/month**.
- Added in 12 months: 10 × 12 = **120 MB**.
- Total after 12 months: 20 + 120 = **140 MB**.

These are raw logical estimates, excluding indexes, metadata, backups, replication, and deleted or edited records.

## 7. Bandwidth and transfer

**Formula:** `bytes/second = RPS × average response bytes`

**Formula:** `Mbps = bytes/second × 8 / 1,000,000`

At 160 RPS and 50 KB per response:

- 160 × 50 = **8,000 KB/s** = **8 MB/s**.
- 8 × 8 = **64 Mbps**.

**KB** means kilobytes; **Kb** means kilobits. This estimate excludes request payloads, headers, TLS overhead, retries, and static assets.

## 8. Read/write workload

**Formulas:** `read RPS = total RPS × read fraction`; `write RPS = total RPS × write fraction`.

At 200 RPS with 75% reads and 25% writes:

- Reads = 200 × 0.75 = **150 RPS**.
- Writes = 200 × 0.25 = **50 RPS**.

A read-heavy workload may benefit from caching, but writes, freshness, authorization, and invalidation still need explicit design.

## 9. Concurrency versus throughput

**Throughput** is requests completed per second. **In-flight concurrency** is the average number of requests currently being processed.

For a stable system, **Little's Law** gives:

`average in-flight requests ≈ throughput (requests/s) × mean duration (seconds)`

At 50 RPS and 400 ms average duration:

- 400 ms = **0.4 seconds**.
- Average in-flight requests = 50 × 0.4 = **20**.

This does **not** mean there are only 20 logged-in users. Use mean duration, not p95, in this average relationship.

## 10. Practical TypeScript calculator

```ts
type CapacityInput = {
  averageRps: number;
  peakMultiplier: number;
  safeRpsPerServer: number;
  maxUtilization: number; // fraction, e.g. 0.8
  toleratedFailures: number;
};

function planCapacity(input: CapacityInput) {
  const { averageRps, peakMultiplier, safeRpsPerServer,
    maxUtilization, toleratedFailures } = input;

  if (
    averageRps < 0 ||
    peakMultiplier < 1 ||
    safeRpsPerServer <= 0 ||
    maxUtilization <= 0 ||
    maxUtilization > 1 ||
    !Number.isInteger(toleratedFailures) ||
    toleratedFailures < 0
  ) {
    throw new Error("Invalid capacity assumptions");
  }

  const peakRps = averageRps * peakMultiplier;
  const plannedRpsPerServer = safeRpsPerServer * maxUtilization;
  const requiredHealthy = Math.ceil(peakRps / plannedRpsPerServer);
  const provisionedServers = requiredHealthy + toleratedFailures;
  const normalUtilization =
    peakRps / (provisionedServers * safeRpsPerServer);

  return { peakRps, requiredHealthy, provisionedServers,
    normalUtilization };
}

planCapacity({
  averageRps: 80,
  peakMultiplier: 3,
  safeRpsPerServer: 100,
  maxUtilization: 0.8,
  toleratedFailures: 1,
});
// peakRps: 240, requiredHealthy: 3,
// provisionedServers: 4, normalUtilization: 0.6
```

This is a simplified planning calculator, not an autoscaling controller or load-test substitute.

## 11. Common mistakes

1. Using average RPS to size a system that has significant traffic spikes.
2. Confusing safe capacity with the lower planned load per server.
3. Rounding server counts down instead of using `ceil`.
4. Checking normal utilization but ignoring failure scenarios.
5. Claiming that more servers always improve reliability without checking dependencies.
6. Mixing KB and Kb, MB and MiB, or milliseconds and seconds.
7. Treating modeled capacity, p95 objectives, or hypothetical figures as measured results.
8. Calling in-flight requests the number of active users.
9. Ignoring database storage overhead and replication.
10. Choosing extra servers without explaining cost versus reliability.

## 12. Interview questions and concise answers

**Q: Why plan for peak RPS?** Average demand hides bursts; peak demand helps size resources for busy periods.

**Q: What is headroom?** Unused modeled capacity expressed as a percentage or an absolute rate. It provides space for variation, not a guarantee against every failure.

**Q: How do you choose the number of servers?** Estimate peak demand, establish tested safe capacity, choose target utilization, round up, then verify failure scenarios and dependencies.

**Q: What is the difference between concurrency and RPS?** RPS is a rate; in-flight concurrency is the number of requests being handled at a moment or on average.

**Q: Why might four servers be better than three?** In the TaskSpace example, four satisfy the 80% utilization requirement after one failure; three do not.

**Q: Are these figures production-ready?** No. Validate assumptions using realistic load tests, database measurements, monitoring, and failure drills.

## 13. Quick revision

```text
RPM → RPS                 RPM / 60
Average RPS from DAU      DAU × requests/user/day / 86,400
Peak RPS                  average RPS × peak factor
Planned RPS/server        safe RPS/server × utilization target
Healthy servers needed    ceil(peak RPS / planned RPS/server)
N-failure provision       healthy servers needed + N
Utilization %             traffic / total safe capacity × 100
Headroom %                100 − utilization %
Storage                   count × bytes/entity
Growth                    new entities/period × bytes/entity
Bandwidth Mbps            RPS × bytes/response × 8 / 1e6
Read RPS                  total RPS × read fraction
Mean in-flight            RPS × mean duration in seconds
```

## 14. What remains before Pillar 1 is complete?

- [x] Guided exercises 1, 2 and 3A–3O (16 passed).
- [ ] Independent TaskSpace requirements and capacity design lab with reviewed evidence.
- [ ] Independent 100-mark assessment (pass threshold ≥ 80).
- [ ] Review mistakes and record actual evidence in [PROGRESS.md](../../PROGRESS.md).

See the [pillar overview](README.md) for broader requirements and estimation theory and the [formula reference](../../revision/formulas.md) for additional examples.
