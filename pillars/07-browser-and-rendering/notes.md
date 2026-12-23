# 07 — Browser and Rendering Architecture

**Status: Planned.** This is a learning outline, not a completed chapter or verified implementation.

## Learning objective

Explain how code becomes pixels and choose rendering and navigation strategies deliberately.

## Coverage checklist

- [ ] DOM/CSSOM, style/layout/paint/compositing; event loop, microtasks, rendering frames, long tasks and browser memory
- [ ] CSR, SSR, SSG, ISR, RSC, streaming, hydration and islands; framework-specific trade-offs, SEO and data boundaries
- [ ] Routing, layouts, nested routes, deep links, search parameters, route splitting and error/loading boundaries
- [ ] Feature detection, progressive enhancement, browser interoperability, Web Components and Shadow DOM
- [ ] Why hydration mismatches happen; measure field versus lab behavior; understand client/server component boundaries

## TaskSpace application

Compare TaskSpace public landing page and authenticated board; document rendering choice, loading boundaries and deep-link behavior.

## Manual lab and evidence

Implement a tiny event-loop experiment, a simple server-render-to-hydrate demo and a route loading experiment. Record actual browser timings.

- [ ] Implement the core mechanism independently.
- [ ] Record a diagram, design decision and alternatives.
- [ ] Test success, failure and recovery; link real code or measurement.
- [ ] Answer the interview question without notes.

## Interview prompt

Why is SSR not always faster? Explain server work, network, hydration, interaction and caching.

## Notes to complete after study

- Problem and requirements:
- Proposed design and data flow:
- TypeScript / React example:
- Why this design; alternative and drawback:
- Failure and security handling:
- Actual test results / commit links:

[Handbook](../../README.md) · [Progress](../../PROGRESS.md)

[Next: Performance, Caching and Scalability](../08-performance-caching-and-scalability/README.md)
