# Engineering decisions (ADR log)

These are **proposed design decisions** based on the learning discussion. No implementation or production evidence is claimed. Revisit after experiments.

## ADR-001: Learn by building one project, document separately

- Context: 38 standalone chapters are difficult to finish meaningfully in the timebox.
- Decision: Consolidate into 12 pillars with TaskSpace as the main practice project and focused labs/case studies for missing contexts. Use Markdown-only handbook.
- Alternative: Study every chapter and assessment before starting a project.
- Trade-off: Less duplication and quicker feedback; requires tracking coverage so advanced topics are not skipped accidentally.
- Verify: Curriculum map, independent lab artifacts, actual source links and retrospective.

## ADR-002: Modular monolith first

- Context: Solo learner, no independent team release requirement.
- Decision: Feature ownership, public interfaces and one build.
- Alternative: Flat layered app or micro frontends.
- Trade-off: Modularity costs a little organization; avoids substantial distributed frontend integration overhead.
- Verify: No unexpected private imports or cycles, localized change impact.

## ADR-003: State by authority

- Context: Tasks are server facts; UI drafts, navigation and local preferences have different lifecycles.
- Decision: Scoped query cache, URL navigation, local state and optional shared client store.
- Alternative: One global store holding all API responses and UI.
- Trade-off: Several tools/contexts to learn; simpler state authority and fewer manual synchronization paths.
- Verify: Reload/reconnect, tenant-switch and derived-value tests.

## ADR-004: Validate and adapt external data

- Context: TypeScript is compile-time only; API shapes may change or be malformed.
- Decision: Runtime validation at boundary, domain models and UI transformations.
- Alternative: Use DTOs directly or annotate JSON with a type.
- Trade-off: Extra transformation and schema maintenance; predictable failure and reduced coupling.
- Verify: Invalid JSON/schema, old/new contracts, domain invariant tests.

## ADR-005: REST and versioned writes first

- Context: Simple task CRUD; possible concurrent edits and unknown outcomes.
- Decision: Resource endpoints, idempotent creation intents, compare-and-set version for conflicting status edits. Confirm writes first, evaluate optimism after tests.
- Alternative: GraphQL/BFF for all views or optimistic writes without reconciliation.
- Trade-off: REST may require additional requests; version conflicts require UX and backend logic. Avoid blind retries.
- Verify: Double-submit, timeout-after-save, two concurrent updates, denied access.

## ADR-006: Bounded loading and measurable optimization

- Context: Large task collections can harm transfer, heap and rendering independently.
- Decision: Bounded list requests, stable keys, then virtualize/profile as needed.
- Alternative: Fetch all and rely on windowed rendering; premature memoization everywhere.
- Trade-off: Pagination complicates complete counts and navigation; limits memory and network work.
- Verify: Compare reproducible dataset, payload size, DOM nodes, long tasks and heap.

## ADR-007: Frontend permissions are UX, not enforcement

- Context: Tenant-based data and multiple roles.
- Decision: Server-authoritative membership checks; frontend communicates permitted actions, scopes caches, handles denial.
- Alternative: Trust hidden buttons, client role flags or tenant path alone.
- Trade-off: Need backend validation and negative testing; prevents unauthorized state and cross-tenant data leaks.
- Verify: Same endpoint denied for wrong tenant and viewer; logout/account switch cases.

## ADR template

```text
ADR-number / title:
Status: Proposed | Accepted | Superseded
Context and constraints:
Options considered:
Decision and why:
Trade-offs and consequences:
Verification plan:
Actual evidence:
Revisit trigger:
```
