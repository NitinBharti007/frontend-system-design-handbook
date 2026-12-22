# 05 — API and Networking Engineering

**Status: Planned.** This is a learning outline, not a completed chapter or verified implementation.

## Learning objective

Understand browser-to-server communication and build a small typed HTTP client before a query library.

## Coverage checklist

- [ ] HTTP request/response, methods and semantics, status codes, headers, content negotiation, cookies and credentials
- [ ] REST resource design, GraphQL, RPC, BFF and aggregation; over/under-fetching; OpenAPI and contract tests; gRPC-Web and webhooks conceptually
- [ ] Network lifecycle, DNS/TLS/connection reuse, waterfalls, parallel requests, cancellation, debounce/throttle, request deduplication
- [ ] Timeouts, safe retry with exponential backoff and jitter, rate limits, partial failure and circuit-breaker concepts
- [ ] Intent-based writes, idempotency keys, status reconciliation, version checks and error contracts

## TaskSpace application

Design and manually implement a task-list and task-creation API client with typed success/errors and abortable search. Simulate a lost response with repeated operation ID.

## Manual lab and evidence

Use a mock server or deterministic fake fetch. Assert 200/201, 400, 401, 403, 409, 429, malformed JSON, abort, timeout and unknown mutation outcomes.

- [ ] Implement the core mechanism independently.
- [ ] Record a diagram, design decision and alternatives.
- [ ] Test success, failure and recovery; link real code or measurement.
- [ ] Answer the interview question without notes.

## Interview prompt

How would you prevent a duplicate task when a creation request times out? Explain what the client can and cannot guarantee.

## Notes to complete after study

- Problem and requirements:
- Proposed design and data flow:
- TypeScript / React example:
- Why this design; alternative and drawback:
- Failure and security handling:
- Actual test results / commit links:

[Handbook](../../README.md) · [Progress](../../PROGRESS.md)

[Next: Component Architecture and UI Engineering](../06-component-architecture-and-ui/README.md)
