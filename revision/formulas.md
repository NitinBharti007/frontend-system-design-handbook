# Formula Cheat Sheet — Requirements and Capacity

Use this page for **quick recall**, not as your first explanation. Learn each formula with examples in the [Pillar 1 study guide](../pillars/01-requirements-and-estimation/guided-capacity-notes.md).

**Units:** decimal 1 KB = 1,000 bytes; 1 MB = 1,000,000 bytes; 1 byte = 8 bits; 1 day = 86,400 seconds. Binary KiB/MiB are different.

## Traffic

| Find | Formula |
| --- | --- |
| RPM | Active users × requests per user per minute |
| RPS from RPM | RPM ÷ 60 |
| Daily requests | DAU × requests per user per day |
| Average RPS from daily requests | Daily requests ÷ 86,400 |
| Estimated peak RPS | Average RPS × assumed peak factor |
| Read RPS | Total RPS × read fraction |
| Write RPS | Total RPS × write fraction |

## Capacity and reliability

| Find | Formula |
| --- | --- |
| Planned RPS per server | Safe RPS/server × target utilization fraction |
| Required healthy servers | ceil(peak RPS ÷ planned RPS/server) |
| Provisioned servers for N failures | Required healthy servers + N (identical-server model) |
| Remaining safe capacity | Healthy servers × safe RPS/server |
| Actual utilization (%) | Demand RPS ÷ remaining safe capacity × 100 |
| Headroom (%) | 100 − utilization (%) |
| Spare capacity (RPS) | Remaining safe capacity − demand RPS |
| Future demand | Current demand × (1 + growth fraction) |

**TaskSpace checkpoint:** 240 peak RPS, 100 safe RPS/server, 80% target → 80 planned RPS/server → 3 required healthy servers → **4 provisioned to tolerate one failure**. After failure: 240 ÷ 300 × 100 = **80% utilization**.

## Storage, network, and concurrency

| Find | Formula |
| --- | --- |
| Raw logical storage | Record count × bytes per record |
| Storage growth | New records/period × bytes/record |
| Data sent per second | RPS × bytes per response |
| Bandwidth (Mbps) | RPS × bytes/response × 8 ÷ 1,000,000 |
| Mean in-flight requests | Throughput (RPS) × mean request duration (seconds) |
| Modeled retained data size | Record count × estimated bytes/record |

**Fast checks:**

- 10,000 tasks × 2 KB = **20 MB** initial logical data.
- 5,000 new tasks/month × 2 KB × 12 = **120 MB** additional data; **140 MB** including initial.
- 160 RPS × 50 KB = **8 MB/s = 64 Mbps** response payload.
- 50 RPS × 0.4 seconds = **20 average in-flight requests**.

## Other reference formulas (not independently verified)

| Find | Formula |
| --- | --- |
| Success SLI (%) | Successful eligible events ÷ eligible events × 100 |
| Allowed failures | Eligible events × (1 − SLO fraction), subject to rounding policy |
| Error budget consumed (%) | Actual failures ÷ allowed failures × 100 |
| Transfer/day (GB) | Requests/day × bytes/response ÷ 1,000,000,000 |
| Budget excess (%) | (Actual − budget) ÷ budget × 100 |
| Simplified serial-path throughput | Minimum comparable stage capacity, if requests traverse each stage |

**Remember:** Estimates are not benchmarks. Safe server capacity, peak multiplier, latency, response size, and bottlenecks need measurement. p95 latency is not the mean duration used in Little's Law.
