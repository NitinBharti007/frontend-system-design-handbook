# 06 — Component Architecture and UI Engineering

**Status: Planned.** This is a learning outline, not a completed chapter or verified implementation.

## Learning objective

Design reusable and accessible UI contracts that scale with feature complexity.

## Coverage checklist

- [ ] Component granularity, composition vs inheritance, controlled/uncontrolled APIs; headless and compound components
- [ ] Design tokens, primitives, variants, shared UI versus domain-specific components, responsive layout and design system documentation
- [ ] Form states, schema-driven validation, multi-step workflows, form errors and focus, field arrays
- [ ] Component-level LLD: autocomplete, data table, modal, toast, tabs and task card; event contracts
- [ ] Complex board interactions: drag-and-drop with keyboard alternative; undo, ordering, interaction state and conflict UX

## TaskSpace application

Build task card, editable task form and a status board. Use semantic structure and test a keyboard-only status change.

## Manual lab and evidence

Design generic props in TypeScript, implement a controlled and uncontrolled input, manually build a small accessible dialog/autocomplete, validate focus and error behavior.

- [ ] Implement the core mechanism independently.
- [ ] Record a diagram, design decision and alternatives.
- [ ] Test success, failure and recovery; link real code or measurement.
- [ ] Answer the interview question without notes.

## Interview prompt

When should a generic component be headless rather than feature-specific? Explain API, ownership, accessibility and trade-offs.

## Notes to complete after study

- Problem and requirements:
- Proposed design and data flow:
- TypeScript / React example:
- Why this design; alternative and drawback:
- Failure and security handling:
- Actual test results / commit links:

[Handbook](../../README.md) · [Progress](../../PROGRESS.md)

[Next: Browser and Rendering Architecture](../07-browser-and-rendering/README.md)
