# Capacity estimation formulas

Use consistent units. This handbook uses decimal KB = 1,000 B, MB = 1,000,000 B, GB = 1,000,000,000 B, TB = 1,000,000,000,000 B; 1 byte = 8 bits. Binary KiB/MiB/GiB differ.

| Metric | Formula |
| --- | --- |
| Requests per day | DAU × requests per user per day |
| Average RPS | Daily requests / 86,400 |
| Modeled peak RPS | Average RPS × assumed peak factor |
| Mean in-flight | Arrival rate (requests/s) × mean duration (s), stable workload |
| Response transfer/day GB | Requests/day × bytes/response / 1e9 |
| Bandwidth Mbps | RPS × bytes per response × 8 / 1e6 |
| Logical storage growth | New entities/day × bytes/entity × days |
| Modeled browser data memory | Retained count × estimated bytes/record |
| Measured latency contribution | Stage duration / journey duration × 100 (if non-overlapping) |
| SLI success % | Successful eligible events / all eligible events × 100 |
| Allowed failures | Eligible events × (1 − SLO as fraction), subject to policy rounding |
| Error budget consumed % | Actual failures / allowed failures × 100 |
| Serial path modeled throughput | Minimum comparable stage capacity (under simplified assumptions) |
| Utilization % | Demand / capacity × 100 |
| Spare capacity | Capacity − demand |
| Budget excess % | (Actual − budget) / budget × 100 |

## Practice answers

- 200,000 × 2 KB = 400 MB modeled record data; 50 × 2 KB = 100 KB (0.1 MB).
- 1,728,000 requests/day → 20 RPS average, 100 RPS estimated peak at factor 5.
- At 100 RPS and 0.4 s average duration → 40 mean in-flight.
- 20,000 events, 30 failures → 99.85% success; 99.9% SLO allows 20 failures, 150% budget consumed.
- 700 KB bundle vs 500 KB budget → 200 KB excess, 40% above budget.

A p95 latency goal cannot replace a mean latency when estimating average in-flight work. Real peak traffic, request fan-out and resource limits require measurement. Test worst plausible cases, but be explicit about which estimates are modeled.
