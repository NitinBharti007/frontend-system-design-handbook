# 08 — Performance, Caching and Scalability

**Status: Planned.** This is a learning outline, not a completed chapter or verified implementation.

## Learning objective

Make performance measurable and improve the limiting layer instead of blindly adding abstractions.

## Coverage checklist

- [ ] HTTP/browser/CDN/service-worker/app caches, Cache-Control, ETag/304, Last-Modified, Vary, tenant-sensitive keys and invalidation
- [ ] Bundle splitting, tree shaking, compression, HTTP behavior, CDN, assets, responsive images/fonts, preload and cache busting
- [ ] Core Web Vitals, performance budgets, lab/field profiles, long tasks, memory leaks, CPU/network throttling, frame budgets
- [ ] Pagination, infinite scrolling, virtualization, sorting, windowed rendering and focus; workers and charts for large calculations
- [ ] Prefetch trade-offs, stale cache and invalidation strategies, third-party script costs, measure before and after

## TaskSpace application

Load deterministic sample tasks; compare bounded pagination to unbounded data and windowed rendering. Record transfer, heap, rendered DOM and responsiveness under the same workload.

## Manual lab and evidence

Implement TTL cache with injected clock and invalidation; profile an intentionally slow list using browser tools and compare one targeted improvement.

- [ ] Implement the core mechanism independently.
- [ ] Record a diagram, design decision and alternatives.
- [ ] Test success, failure and recovery; link real code or measurement.
- [ ] Answer the interview question without notes.

## Interview prompt

How do browser HTTP cache and TanStack Query cache differ? Explain where staleTime fits and why virtualization alone cannot reduce retained data memory.

## Notes to complete after study

- Problem and requirements:
- Proposed design and data flow:
- TypeScript / React example:
- Why this design; alternative and drawback:
- Failure and security handling:
- Actual test results / commit links:

[Handbook](../../README.md) · [Progress](../../PROGRESS.md)

[Next: Security, Authentication and Authorization](../09-security-authentication-authorization/README.md)
