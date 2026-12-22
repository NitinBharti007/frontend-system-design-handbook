# Interview questions

## Reference concepts — concise model answers (not yet verified in the fresh-start track)

**1. What is frontend system design?** Organize UI, rendering, state, communication and reliability around requirements and trade-offs; define what frontend owns and what backend guarantees.

**2. How do you explain requirements?** FR is what user can do; NFR is how well it works; constraints restrict options; assumptions qualify planning. Use measurable acceptance criteria.

**3. HLD versus LLD?** HLD defines components/modules and communication boundaries; LLD defines their interfaces, behavior, models and transitions.

**4. SLI, SLO, SLA?** Indicator is measured; objective is a target; agreement is an external commitment with defined conditions. Error budget measures allowed failures and consumption.

**5. Why modular monolith?** Clear business ownership and localized changes with a single deployment; consider micro frontends for independent delivery only if benefits outweigh overhead.

**6. How do you enforce module boundaries?** Public interfaces, intentional directed dependencies, lint restrictions, dependency cycle analysis, typechecks and review.

**7. What is DIP?** High-level business behavior depends on stable abstractions instead of concrete transport; inject repository/strategy. LSP requires behavioral correctness, not just matching type.

**8. Which state belongs where?** Server facts in scoped query cache, navigable state in URL, local form/UI in nearest owner, shared client data in feature store, derived values calculated.

**9. Why use a discriminated union?** Make valid states explicit, allow narrowing and exhaustive handling, prevent contradictory independent booleans.

**10. What is a query key and why include filters?** It identifies cached data by all inputs affecting response, such as tenant, filter and page; isolate private data and prevent wrong reuse.

**11. staleTime versus gcTime?** Freshness duration vs inactive cache retention duration. Invalidation marks data stale and can trigger refetch.

**12. Optimistic versus pessimistic?** Optimistic improves responsiveness but must reconcile; pessimistic waits for authoritative confirmation. Unknown outcomes must be checked, not blindly retried.

**13. Why use normalization?** Maintain unique shared live entities and refer by ID; reduces inconsistencies but adds complexity. Avoid mirroring query cache unnecessarily.

**14. Why runtime validation?** API JSON is untrusted; TypeScript annotations and utility types do not validate data at runtime. Decode unknown, validate then adapt.

**15. How to avoid stale updates?** Stable query keys/abort for reads, server-generated versions and conflict checks for updates, operation IDs for safe retries.

**16. Offset vs cursor pagination?** Offset handles page jumps but can shift under writes; cursor uses a stable position for traversal. Neither automatically guarantees consistent snapshots.

**17. Why preserve purchase price?** It is a historical business fact, independent of current catalog price; preserves invoices and refunds.

**18. How to find a frontend bottleneck?** Establish user-journey timing, inspect Network, Performance and React Profiler; compare same workload after targeted change.

## Planned practical questions

Do not memorize these as completed topics. Answer after relevant labs.

- Design a typed API client with timeout, cancellation, retry and idempotency.
- Compare browser cache, CDN and server-state cache; prevent tenant leakage.
- Explain layout, paint, compositing, event loop, SSR and hydration trade-offs.
- Design an accessible modal/autocomplete, complex form and keyboard task board.
- Design tenant permission checks and explain XSS, CSRF, CORS and CSP.
- Compare polling, SSE and WebSocket; design reconnection, versioning and offline replay.
- Explain file chunking/resume, streaming rendering and cleanup.
- Design a testing and observability approach with SLOs and rollback strategy.

## Self-assessment rubric (independent)

| Dimension | Marks |
| --- | ---: |
| Requirements, scope and estimation | 20 |
| Architecture and ownership | 20 |
| Data, API and TypeScript correctness | 20 |
| Failure, security, accessibility and scalability | 20 |
| Trade-offs, clear communication and evidence | 20 |

Aim for 80/100, explain errors, reattempt independently. Only new assessments count in the fresh-start progress tracker.
