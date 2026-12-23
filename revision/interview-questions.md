# Interview Questions — Quick Recall

**How to practice:** Answer each question aloud in 30–60 seconds **before** reading the model answer. Use the [full Pillar 1 guide](../pillars/01-requirements-and-estimation/guided-capacity-notes.md) when an answer is unclear.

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

Guided exercise scores are not certification. Pillar 1 still requires a reviewed TaskSpace design lab and an independent assessment of at least **80/100** with mistakes corrected.

[Track actual evidence](../PROGRESS.md).
