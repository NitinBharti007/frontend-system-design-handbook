# Pillar 1 — TaskSpace lab and independent EventFlow assessment

**Assessment date:** 24 December 2026. **Evidence type:** learner-submitted answers reviewed in conversation. **No code, production load test, deployment, or CI verification is implied.**

## Results

| Evidence | Result | Status |
| --- | --- | --- |
| Earlier guided requirements/capacity exercises | 16/16 passed | Guided learning |
| TaskSpace requirements discovery | 8/10 | Reviewed |
| TaskSpace MVP scope and prioritization | 9/10 | Reviewed |
| TaskSpace traffic, storage and capacity substeps | Completed, reviewed | Guided calculations |
| TaskSpace peak capacity steps 4A–4D | 10/10 each | Guided calculations |
| TaskSpace integrated production design lab, sections A–E | **50/50** | Passed, design exercise |
| EventFlow independent final assessment, sections A–E | **94/100** | Passed (threshold 80/100) |
| TaskSpace implementation and measured tests | Not submitted | **Not verified** |

## TaskSpace integrated lab — 50/50

Scenario assumptions: normal peak 180 RPS; spike 240 RPS; CPU-safe server capacity 60 RPS; 8 GB RAM, 2 GB reserved; 100 MB per in-flight request; mean request time 500 ms; database 200 operations/s; one DB operation per API request; one API instance failure tolerance; 90-second instance startup.

| Section | Marks | Evaluated conclusion |
| --- | ---: | --- |
| A — CPU and memory | 10/10 | 6,000 MB usable; 60 concurrent requests; 120 memory-limited RPS; **60 CPU-limited RPS/server** |
| B — Server planning | 10/10 | 3 for 180 RPS, 4 for 240 RPS, **5 provisioned** for one failed instance |
| C — Database and autoscaling | 10/10 | 180 ops/s fits; 240 ops/s exceeds DB by **40 ops/s**; read replicas/caching and predictive scaling with trade-offs |
| D — Failure scenarios | 10/10 | 503/retry and preserve draft; idempotency keys; indexing, caching and debounced search |
| E — Architecture and recommendations | 10/10 | Frontend → load balancer → API tier → database; optional cache, replicas, queue and observability |

**Caveats:** Five API servers alone do not resolve the 200 ops/s database bottleneck. Caching changes the original one-DB-operation-per-request assumption. Replicas help eligible reads, not writes. A production idempotency implementation must coordinate key recording and task creation atomically. The scenario figures are planning assumptions, not benchmarks.

## EventFlow independent assessment — 94/100

Independent case study: 20,000 DAU; 50 API requests/DAU/day; 5× peak multiplier; 25 safe RPS/API server; 200,000 initial bookings plus 30,000/month; 3 KB/booking; 25% DB overhead; DB 70 ops/s; 99.9% monthly availability.

| Section | Awarded | Feedback |
| --- | ---: | --- |
| A — Requirements and scope | 20/20 | Clear FR/NFR, MVP, MoSCoW, stakeholder questions |
| B — Capacity and storage | 20/20 | 1,000,000 daily requests; 11.57 average RPS; 57.87 peak RPS; 3 healthy / 4 failure-tolerant servers; 560,000 bookings; 1.68 GB raw / 2.10 GB with overhead |
| C — Reliability and performance | 18/20 | 43.2 minutes monthly downtime; DB headroom 12.13 ops/s; reservations and overselling; improve bottleneck wording and seat-hold lifecycle |
| D — Architecture and trade-offs | 17/20 | Modular monolith justified; improve explicit component flow and distinguish failover from backup restore |
| E — Engineering decisions | 19/20 | Strong spike response and launch checklist; add webhook idempotency, amount/reference verification, out-of-order event handling and reconciliation |
| **Total** | **94/100** | **Passed** |

### Corrections and follow-up revision

1. **Bottleneck precision:** At 57.87 RPS, neither the 3-server API tier (75 RPS) nor DB (70 ops/s) is overloaded. The database's 70 ops/s threshold is reached before the provisioned API tier's 75 RPS threshold as traffic grows.
2. **Seat reservation:** Use transactional capacity decrement plus booking creation; define pending hold expiration, release on payment failure, and reconciliation.
3. **Architecture:** Draw Browser → LB → API → PostgreSQL with gateway, cache and queue connections rather than only naming components.
4. **Payment safety:** Authenticate gateway webhooks, verify amount/currency/reference, make transitions idempotent, handle duplicate/out-of-order webhooks, and reconcile missing events.
5. **Failure recovery:** Separate retry and failover for temporary incidents from backups and disaster recovery.
6. **Measured performance:** No measured latency, load tests, failure drills, or deployed TaskSpace code has been provided.

## Completion interpretation

**Pillar 1 learning and design assessment: PASSED.** This satisfies the agreed 80/100 independent-assessment threshold. It does **not** establish that TaskSpace has been implemented or that L01's manual implementation/test evidence exists. The broader repository evidence standard remains applicable; record the coding lab separately when built.

## Next milestone

Begin **Pillar 2 — Application Architecture** with full-depth notes, consolidated practical work and independent assessment. The overall 38-chapter, 12-pillar target remains a plan, not proof of completion.
