# 10 — Reliability, Real-Time and Offline Systems

**Status: Planned.** This is a learning outline, not a completed chapter or verified implementation.

## Learning objective

Design safe recovery from disconnection, competing changes and realtime events.

## Coverage checklist

- [ ] Optimistic/pessimistic writes, temporary IDs, ack ordering, reconciliation, idempotency and conflict/version checking
- [ ] Polling, long polling, SSE, WebSocket, heartbeat, reconnect and resume, event deduplication, ordering and backpressure
- [ ] Offline/PWA: service workers, IndexedDB, queues, schema migration, replay, conflict policy, cross-tab coordination
- [ ] Files/media: upload/download, progress, chunking/resume, ranges, object URL cleanup, adaptive streaming concepts and optional WebRTC overview
- [ ] Collaborative editing: OT/CRDT concepts, server-authoritative vs peer convergence, task ordering/ranks; deterministic streaming AI chat with cancel/resume

## TaskSpace application

After the core task workflow works, add one constrained realtime or offline task-update demonstration; document pending, conflict, duplicate and reconnect states.

## Manual lab and evidence

Simulate offline queued writes, out-of-order server events, version conflicts and duplicate replay. Separate lab for resumable file upload and streaming chunks.

- [ ] Implement the core mechanism independently.
- [ ] Record a diagram, design decision and alternatives.
- [ ] Test success, failure and recovery; link real code or measurement.
- [ ] Answer the interview question without notes.

## Interview prompt

What happens when both users move the same card while one is offline? Describe version checks, conflict UX and reconciliation.

## Notes to complete after study

- Problem and requirements:
- Proposed design and data flow:
- TypeScript / React example:
- Why this design; alternative and drawback:
- Failure and security handling:
- Actual test results / commit links:

[Handbook](../../README.md) · [Progress](../../PROGRESS.md)

[Next: Accessibility, Localization and UX](../11-accessibility-localization-ux/README.md)
