# TaskSpace — Capacity estimation worksheet

**Hypothetical estimates, not measurements.** Use decimal units.

> **Scenario distinction:** This original worksheet uses 10,000 DAU, 40 requests/user/day and a 5× peak multiplier. The later evaluated Pillar 1 TaskSpace integrated lab uses **180 RPS normal peak, 240 RPS spike, 60 RPS/server, and 200 DB ops/s**. These are separate illustrative exercises, not contradictory measurements. See [Pillar 1 assessment results](../pillars/01-requirements-and-estimation/assessment-results-2026-12-24.md).

| Assumption | Value |
| --- | ---: |
| Daily active users | 10,000 |
| API reads/writes per active user per day | 40 |
| Peak multiplier | 5× |
| Mean request duration under estimated peak | 0.3 s |
| Mean response body | 20 KB |
| Logical task growth per day | 5,000 tasks × 2 KB |
| Monthly days | 30 |

| Metric | Calculation | Result |
| --- | --- | --- |
| Daily API requests | 10,000 × 40 | 400,000 |
| Average RPS | 400,000 / 86,400 | 4.63 |
| Peak estimated RPS | 4.63 × 5 | 23.15 |
| Mean in-flight at peak | 23.15 × 0.3 | 6.95 (~7) |
| Response transfer/day | 400,000 × 20 KB | 8 GB |
| Transfer/month | 8 × 30 | 240 GB |
| Peak response bandwidth | 23.15 × 20,000 × 8 / 1e6 | 3.70 Mbps |
| Raw task growth/day | 5,000 × 2 KB | 10 MB |
| Raw task growth/month | 10 MB × 30 | 300 MB |

Excludes logs, indexes, comments, history, attachments, retries, replication, cache hits, request/transport overhead and other assets. "Peak" is modeled, not a test result. If workspaces are highly skewed, model the busiest workspace separately.

Browser: 10,000 task records × 2 KB = 20 MB modeled data; 50 tasks × 2 KB = 100 KB. Neither is measured JS heap. Virtualization addresses DOM work, not automatically retained records.

If expected demand rises 10×, recalculate with same assumptions before choosing infrastructure. For real users, measure p95, tail latency, cache hit ratio, service errors, peak distribution and frontend processing.

## Evidence to add

| Scenario | Dataset / environment | Measured RPS, latency, transfer/heap | Commit or report |
| --- | --- | --- | --- |
| Core API list and create | Pending | Pending | — |
| 10,000-record stress fixture | Pending | Pending | — |
