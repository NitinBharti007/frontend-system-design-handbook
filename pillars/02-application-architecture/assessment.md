# Pillar 2 — Independent Application Architecture Assessment

**Status:** Not attempted · **Total:** 100 marks · **Pass:** 80/100 · **Suggested time:** 90–120 minutes.

> **Assessment integrity:** Complete this without copying the TaskSpace lab or model answers. This is a different, unfamiliar scenario. This page contains questions and grading criteria, **not solutions**. You may use a blank editor and draw diagrams. State assumptions clearly.

## Scenario — CareFlow

A small healthcare appointment scheduling frontend supports **Patients**, **Clinicians**, **Appointments**, **Availability**, and **Notifications**. Six frontend engineers work in two teams. The application deploys as one product. Users search available appointment slots, book a slot, see their upcoming appointments, and receive confirmation. A clinician's availability may change while a patient is booking. The backend decides whether a slot is actually available. The frontend uses React and TypeScript. Backend DTOs may evolve.

Your task is to propose a maintainable **frontend application architecture**. Do not assume the frontend can enforce bookings or authorization.

## Section A — Architecture and boundaries (20 marks)

**Q1 (8):** Compare layered monolith, modular monolith and micro frontends for CareFlow. Recommend an approach and explain two benefits, two costs and the trigger for reconsideration.

**Q2 (12):** Draw a high-level module dependency diagram showing routing/composition, booking coordination, Availability, Appointments, Patients, Clinicians and shared infrastructure. Assign ownership of slot display, booking intent, booking confirmation and notification display. Explain why your arrows do not create a cycle.

## Section B — Module organization and dependency control (20 marks)

**Q3 (10):** Design a realistic TypeScript/React folder structure for CareFlow, including public entry points and private internals. Show one permitted cross-feature import and two prohibited imports, with reasons.

**Q4 (10):** A developer adds `Availability → Appointments → Notifications → Availability`. Explain the architectural problem, refactor the dependency direction, and describe two automated CI checks plus a code-review practice to prevent recurrence.

## Section C — SOLID and testability (20 marks)

**Q5 (10):** Apply SRP, ISP and DIP to an oversized `BookingPage` that fetches slots, formats dates, validates forms, submits booking requests and displays errors. Propose responsibilities and small TypeScript contracts.

**Q6 (10):** Define a `SlotRepository` interface and a `loadSlot` use case. Explain how an in-memory fake and an HTTP implementation should preserve **LSP** when slots are missing, responses are malformed, or the network fails. Include illustrative TypeScript.

## Section D — DTOs, adapters and presentation (20 marks)

The backend responds with `{ slot_id: string, clinician_id: string, starts_at: string, is_available: boolean }`.

**Q7 (12):** Define the DTO and a frontend domain model. Write a safe adapter path that checks untrusted JSON before mapping. Show how a future rename from `starts_at` to `start_time` could be handled during migration without changing every component.

**Q8 (8):** Design a `SlotCardViewModel` and describe the data flow from API to React card. Explain why the component should not parse raw backend DTOs or decide whether booking succeeded.

## Section E — Patterns and trade-offs (20 marks)

**Q9 (10):** Compare MVC, MVP and MVVM in the context of React. Show how a custom hook or presenter-style boundary could separate a booking form's UI from its behavior. Explain why React does not require a specific one of these patterns.

**Q10 (10):** Review this proposal: “Put all feature data in one global Zustand store, import internal files across features, and split the app into micro frontends now.” Identify at least four risks and propose a staged alternative with measurable criteria for revisiting the decision.

## How to submit

Write answers under **A–E**, numbered Q1–Q10. Include one module diagram, one folder tree and TypeScript for Q5–Q8. Explain assumptions and trade-offs. Avoid generic definitions without applying them to CareFlow. Submit your answer in the learning chat or a Markdown file for review.

## Grading rubric

| Section | Marks | What is evaluated |
| --- | ---: | --- |
| A | 20 | Requirement-driven choice, ownership and acyclic architecture |
| B | 20 | Public interfaces, boundary enforcement and cycle remediation |
| C | 20 | Practical SOLID, substitutable contracts and testability |
| D | 20 | Runtime-safe DTO adaptation, migration and view models |
| E | 20 | Accurate patterns, realistic trade-offs and evolution criteria |
| **Total** | **100** | **80 required to pass** |

**Evaluation procedure:** Score each question individually; explain lost marks with a corrected approach; identify any critical misconception. Allow targeted revision of weak sections and record the final reviewed result in [progress](../../PROGRESS.md). **Do not mark this assessment passed until the learner submits answers and they are evaluated.**

**Learning route:** [Pillar 2 notes](notes.md) → [TaskSpace practical lab](../../engineering-labs/L02-application-architecture.md) → this independent assessment.
