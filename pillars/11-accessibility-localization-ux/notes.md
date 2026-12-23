# 11 — Accessibility, Localization and UX

**Status: Planned.** This is a learning outline, not a completed chapter or verified implementation.

## Learning objective

Ensure users can operate interfaces across abilities, devices, languages and network conditions.

## Coverage checklist

- [ ] Semantic HTML, keyboard navigation, focus management, labels/forms, ARIA when semantics insufficient, screen-reader announcements
- [ ] Accessible dialog, autocomplete, virtualized list and drag/drop alternatives; reduced motion, color contrast and touch targets
- [ ] Responsive/mobile layout, loading/empty/error/partial/permission/offline states, progressive disclosure and recoverable actions
- [ ] Internationalization: Intl, locale-aware numbers, currency, timezones, pluralization, RTL, externalized strings, sort/search conventions
- [ ] UX performance, network feedback and accessibility test methodology

## TaskSpace application

Make task creation and status change usable by keyboard and at narrow viewport; display useful empty, error and pending states. Add a locale/date formatting example.

## Manual lab and evidence

Keyboard-only flow, screen-reader spot check, contrast and viewport audit; test focus restoration and non-drag alternative; check time/date locale edge cases.

- [ ] Implement the core mechanism independently.
- [ ] Record a diagram, design decision and alternatives.
- [ ] Test success, failure and recovery; link real code or measurement.
- [ ] Answer the interview question without notes.

## Interview prompt

How do you make a task board accessible without relying solely on drag-and-drop? Include keyboard, focus, semantic structure and announcements.

## Notes to complete after study

- Problem and requirements:
- Proposed design and data flow:
- TypeScript / React example:
- Why this design; alternative and drawback:
- Failure and security handling:
- Actual test results / commit links:

[Handbook](../../README.md) · [Progress](../../PROGRESS.md)

[Next: Testing, Production and Advanced Architecture](../12-testing-production-advanced-architecture/README.md)
