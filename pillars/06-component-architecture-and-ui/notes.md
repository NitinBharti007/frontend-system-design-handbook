# 06 — Component Architecture and UI Engineering

**Pillar 6 · Study notes**

> **Start here:** A component is more than a reusable piece of JSX. Good component architecture makes an interface easier to understand, change, test, and use with a keyboard or screen reader. This chapter explains how to choose boundaries, design component APIs, build forms, manage complex interactions, and make accessibility part of everyday engineering.

## What this chapter covers

1. Component boundaries, responsibility, and granularity.
2. Composition, slots, compound components, and headless behavior.
3. Props, TypeScript contracts, controlled and uncontrolled APIs.
4. State ownership and separation of server, URL, shared, and local state.
5. Design systems, tokens, primitives, variants, and responsive UI.
6. Form architecture, validation, async submission, and recovery.
7. Dialogs, menus, tabs, autocomplete, tables, and complex interactions.
8. Semantic HTML, keyboard navigation, focus, announcements, and testing.
9. Performance, trade-offs, mistakes, and real TaskSpace implementation.

---

## 1. What is component architecture?

Imagine a task management page with a search bar, filters, task list, task form, and a status dropdown. React allows all of these to live in one component. That may work for a prototype, but a single component eventually has to manage too many unrelated changes.

**Component architecture** is the set of decisions about what each component owns, how components communicate, and where reusable behavior belongs.

A useful component has:

- **One clear purpose:** someone can describe it in one sentence.
- **A small, understandable API:** props express what the caller needs.
- **Predictable behavior:** input and events have well-defined meaning.
- **Appropriate ownership:** it does not reach into unrelated features.
- **Accessible behavior:** semantics and keyboard interactions are part of its contract.
- **Reasonable independence:** it can change without forcing changes across the application.

### Example: a large TaskBoard

A poor design puts fetching, mutation, input validation, search debouncing, status filters, compact-view persistence, progress, and every task row in one file.

A better division is:

~~~mermaid
flowchart TD
  P[Project page] --> B[TaskBoard]
  B --> F[CreateTaskForm]
  B --> T[TaskToolbar]
  B --> G[TaskProgress]
  B --> L[TaskList]
  L --> I[Task item]
  F --> U[Shared TextField and Button]
  T --> U
  B --> Q[TanStack Query hooks]
  B --> H[URL filter hook]
~~~

**Why:** TaskBoard coordinates data and interactions. CreateTaskForm owns an unsaved draft. TaskToolbar displays search and filter controls. TaskList renders items. Shared fields and buttons do not know what a task is.

This is **separation of concerns**. It does not mean splitting every line into its own file.

### Cohesion and coupling

**High cohesion** means related responsibilities live together. **Low coupling** means one component does not depend on another component's internal details.

For example, a TaskList should receive task view models and an \`onStatusChange\` callback. It should not import a project-specific API client or directly edit a Zustand store just to render rows.

A component can be too large **or** too small. A one-line wrapper that has no semantic purpose, no reuse, and no behavior may only add navigation overhead.

### Practical boundary questions

Ask these before extracting a component:

1. Does this part have a distinct responsibility?
2. Does it need its own state or effects?
3. Will it be reused, or does extraction simply improve readability?
4. Can I describe its props without exposing internal implementation?
5. Does it belong to a feature or the shared UI layer?
6. Would changing it affect unrelated features?

**Trade-off:** More components improve isolation but increase the number of files and props. Start with clear feature components and extract shared pieces when a real pattern emerges.

---

## 2. Composition instead of prop explosion

**Composition** means building a larger UI from smaller pieces. React usually favors composition over class inheritance for UI reuse.

Consider:

~~~tsx
<TaskCard
  showHeader
  showFooter
  showAssignee
  showPriority
  showActions
  compact
  editable
/>
~~~

As options multiply, combinations become hard to reason about. What does \`compact + editable + no footer\` mean?

An alternative uses **slots** (ordinary React children passed into named places):

~~~tsx
type TaskCardProps = {
  title: string;
  metadata?: React.ReactNode;
  actions?: React.ReactNode;
  children?: React.ReactNode;
};

function TaskCard({ title, metadata, actions, children }: TaskCardProps) {
  return (
    <article className="task-card">
      <header><h3>{title}</h3>{actions}</header>
      {children}
      {metadata && <footer>{metadata}</footer>}
    </article>
  );
}

<TaskCard
  title="Review dashboard"
  metadata={<span>Due tomorrow</span>}
  actions={<button type="button">Edit</button>}
>
  <p>Check the responsive layout.</p>
</TaskCard>
~~~

The caller decides **what** to put in each slot; TaskCard decides **where** it belongs.

### When boolean props are fine

A small number of meaningful booleans is not a problem. \`disabled\`, \`required\`, and \`loading\` are understandable. Avoid combinations that turn one component into many unrelated components.

### Compound components

A compound component offers related building blocks under a shared API:

~~~tsx
<Dialog.Root open={open} onOpenChange={setOpen}>
  <Dialog.Trigger>Edit task</Dialog.Trigger>
  <Dialog.Content>
    <Dialog.Title>Edit task</Dialog.Title>
    <Dialog.Description>Update task details.</Dialog.Description>
    <TaskForm />
    <Dialog.Close>Cancel</Dialog.Close>
  </Dialog.Content>
</Dialog.Root>
~~~

This is a **usage example** of a compound-component library, not a custom Dialog implementation supplied by this chapter. The library must handle focus, keyboard behavior, dismissal, and accessible naming correctly.

Compound components help when pieces share context and need flexible arrangement. They can be overkill for a simple button or static badge.

### Headless versus styled components

- **Headless:** supplies behavior, state, keyboard interactions, and accessibility without enforcing a visual design.
- **Styled:** supplies appearance and usually some behavior.
- **Feature-specific:** understands domain concepts such as task priority or project status.

A headless dialog primitive is useful when many screens need the same reliable dialog behavior but different visual designs. A styled Button is useful when the product has one consistent visual system. A TaskStatusSelect should normally remain feature-specific because its values and labels are part of the task domain.

**Decision rule:** Reuse generic interaction behavior widely; keep domain meaning close to its feature.

---

## 3. Designing good component contracts with TypeScript

A component's props are a contract between the component and its callers.

Good contracts make invalid usage harder and common usage easy.

### Prefer native HTML props

~~~tsx
import type { ComponentPropsWithoutRef } from "react";

type ButtonProps = ComponentPropsWithoutRef<"button"> & {
  variant?: "primary" | "secondary" | "danger";
  size?: "sm" | "md" | "lg";
  loading?: boolean;
};

function Button({
  variant = "primary",
  size = "md",
  loading = false,
  disabled,
  type = "button",
  children,
  ...rest
}: ButtonProps) {
  return (
    <button
      {...rest}
      type={type}
      disabled={disabled || loading}
      aria-busy={loading || undefined}
      className={\`button button--\${variant} button--\${size}\`}
    >
      {loading ? "Working…" : children}
    </button>
  );
}
~~~

This preserves native \`onClick\`, \`name\`, \`aria-*\`, and keyboard behavior. Defaulting \`type\` to \`button\` prevents a reusable button from accidentally submitting a parent form. A form's primary action must explicitly pass \`type="submit"\`.

For a production design system, also consider forwarded refs, icon-only accessible names, loading labels, and how styles merge. Do not silently discard native attributes.

### Use discriminated unions for incompatible modes

~~~tsx
type ActionProps =
  | { kind: "link"; href: string; onClick?: never }
  | { kind: "button"; onClick: () => void; href?: never };
~~~

A discriminated union prevents callers from supplying a link destination and button-only action in an ambiguous combination.

### Controlled and uncontrolled contracts

A **controlled** input receives its current value from its parent:

~~~tsx
function SearchBox({
  value,
  onValueChange,
}: {
  value: string;
  onValueChange: (next: string) => void;
}) {
  return (
    <input
      aria-label="Search tasks"
      value={value}
      onChange={(event) => onValueChange(event.target.value)}
    />
  );
}
~~~

The parent is the source of truth. This is useful when search must update the URL, coordinate with other controls, or be reset externally.

An **uncontrolled** input keeps its current value in the DOM:

~~~tsx
function QuickNoteForm() {
  function submit(formData: FormData) {
    const note = String(formData.get("note") ?? "");
    // Send or save the note.
  }

  return (
    <form action={submit}>
      <label htmlFor="quick-note">Note</label>
      <input id="quick-note" name="note" defaultValue="" />
      <button type="submit">Save</button>
    </form>
  );
}
~~~

Uncontrolled inputs are useful for simple forms or form libraries that manage values through refs. Controlled inputs are useful when every change affects another part of the UI. Neither is universally faster or better.

For a reusable dialog, \`open + onOpenChange\` means controlled ownership; \`defaultOpen\` means the dialog manages its own initial state. A well-designed API should define which mode is active and warn against switching modes unexpectedly.

**Common mistakes:** Mutating props, mixing \`value\` and \`defaultValue\` without a clear contract, using \`any\` for callbacks, and inventing custom keyboard behavior for native controls.

---

## 4. State ownership: put each state in the right place

Not every state belongs in Zustand. The owner should be the smallest layer that genuinely needs to coordinate it.

| State | Natural owner | Why |
| --- | --- | --- |
| Unsaved task title | Task form | Temporary, local draft |
| Dialog open state | Dialog parent or dialog itself | Depends on who needs to control it |
| Search/status filter | URL, with local draft for debounce | Shareable, reload-safe view |
| Project task data | TanStack Query | Server-owned data with cache/invalidation |
| Compact/list preference | Persisted UI preference | Used across visits |
| Hover or tooltip visibility | Local UI primitive | Short-lived interaction state |
| Completed-task count | Derived from tasks | Avoid duplicated state |
| Current user identity | Auth/session layer | Shared security context |

### Derive instead of duplicating

~~~ts
const completed = tasks.filter((task) => task.status === "done").length;
const percent = tasks.length
  ? Math.round((completed / tasks.length) * 100)
  : 0;
~~~

Storing \`completed\`, \`percent\`, and \`tasks\` as independently editable state creates synchronization bugs.

### Keep URL state and draft input separate

When a user types \`desi\` into search, the text field can update immediately, while the URL changes after a short debounce. The committed URL value is used for shareable filtering. On browser Back/Forward navigation, the input should reflect the URL again.

Debouncing reduces update frequency; it does not by itself prevent stale network results. For server-side searches, include relevant inputs in TanStack Query keys and cancel obsolete requests when appropriate.

### Avoid accidental global stores

A global store is justified when unrelated components genuinely need the same client-owned state. It is not justified simply because a component uses \`useState\`.

---

## 5. Design systems: tokens, primitives, patterns, and features

A design system makes repeated decisions consistent.

~~~text
Design tokens
  ↓
UI primitives (Button, TextField, Badge)
  ↓
Composed patterns (FormField, Dialog, DataTable)
  ↓
Feature UI (TaskCard, ProjectList, TaskEditor)
  ↓
Pages
~~~

### Design tokens

Tokens name design decisions rather than hardcoding them everywhere:

~~~css
:root {
  --color-primary: #315edc;
  --color-danger: #b91c1c;
  --color-surface: #ffffff;
  --space-2: 0.5rem;
  --space-4: 1rem;
  --radius-control: 0.625rem;
}
~~~

Tokens can cover colors, spacing, typography, radius, elevation, and motion. Semantic tokens such as \`--color-danger\` are easier to evolve than arbitrary hex codes repeated in 40 files.

### Primitives versus domain components

A \`TextField\` should handle label association, input attributes, and error descriptions. It should not know whether the field is a task title or a project name.

A \`TaskCard\` can understand priority, assignee, due date, and status. Making a universal \`EntityCard\` for tasks, users, invoices, and notifications usually produces dozens of optional props and unclear behavior.

**Practical reuse rule:** Share the stable visual and interaction pattern; keep feature-specific meaning in the feature.

### Variants and consistency

A Button might have \`primary\`, \`secondary\`, and \`danger\` variants, plus sizes. Document the meaning of each variant and keep focus and disabled behavior consistent.

Avoid styling a clickable \`div\` to look like a button. A real \`button\` already supports keyboard activation, focus, disabled semantics, and assistive technology.

### Responsive layout

Design for narrow viewports, long labels, zoom, and touch. A task row that is horizontal on desktop may stack on mobile. Controls need adequate target size and should not rely on hover-only actions.

~~~css
.task-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
}
@media (max-width: 760px) {
  .task-row { flex-direction: column; align-items: stretch; }
}
~~~

Responsive design is not only about screen width. Consider keyboard users, 200% zoom, text enlargement, and reduced-motion preferences.

---

## 6. Form architecture: draft, validation, submission, and recovery

Forms are small state machines. They move through editing, invalid, submitting, success, and failure states.

~~~mermaid
flowchart TD
  E[Editing] --> V{Validate}
  V -- Invalid --> I[Show field errors and focus]
  I --> E
  V -- Valid --> P[Pending request]
  P -- Success --> S[Confirm and optionally reset]
  P -- Validation error --> I
  P -- Network or server error --> F[Keep draft and show error]
  F --> E
~~~

### Create and edit should share fields, not necessarily lifecycle

A reusable \`TaskFields\` component can render title, description, priority, assignee, and due date. A create screen supplies defaults; an edit screen supplies existing values. Their submit handlers can differ because creation and updating have different API operations, error cases, and post-success behavior.

A useful structure:

~~~text
CreateTaskDialog → TaskForm → TaskFields
EditTaskDialog   → TaskForm → TaskFields
~~~

Keep shared field rules in a schema or domain validation layer. Do not force create and edit into one giant component with dozens of branching props.

### Client validation and server validation

Client validation provides fast feedback. Server validation is the final authority because clients can be bypassed and data can change after a page loads.

~~~ts
import { z } from "zod";

const taskSchema = z.object({
  title: z.string().trim().min(1, "Title is required"),
  priority: z.enum(["low", "medium", "high"]),
  dueDate: z.string().optional(),
});

type TaskFormValues = z.infer<typeof taskSchema>;
~~~

For a real due-date field, also validate date format and business rules. The example is intentionally simplified.

**Field error:** \`title is required\`, tied to the title input.

**Form error:** \`Could not save task; please try again\`, describing a problem not limited to one field.

### Accessible field errors

~~~tsx
function TitleField({
  value,
  error,
  onChange,
}: {
  value: string;
  error?: string;
  onChange: (value: string) => void;
}) {
  return (
    <div>
      <label htmlFor="task-title">Task title</label>
      <input
        id="task-title"
        name="title"
        value={value}
        onChange={(event) => onChange(event.target.value)}
        aria-invalid={Boolean(error)}
        aria-describedby={error ? "task-title-error" : undefined}
      />
      {error && <p id="task-title-error">{error}</p>}
    </div>
  );
}
~~~

The label gives the input a name; \`aria-invalid\` marks invalid state; \`aria-describedby\` connects the explanation. A form-level alert or error summary can announce the failed submission. Avoid repeating the same error through several assertive live regions.

### Async submission

1. Validate the current draft.
2. If invalid, show errors and focus the first invalid field.
3. Prevent accidental duplicate submissions while pending.
4. Submit a validated payload.
5. On success, show confirmation; clear a create draft when appropriate or close an edit dialog.
6. On failure, **preserve the draft** and show a recoverable error.
7. If the outcome is unknown after a network failure, do not assume a write did not happen. Reconcile with the server or use a server-enforced idempotency mechanism.

Disabling the submit button is helpful but not sufficient alone for preventing every duplicate request; guard the submission handler and enforce server-side safety for critical writes.

### React Hook Form

For large forms, React Hook Form can reduce repetitive field bookkeeping and integrate with Zod. It does not replace thoughtful validation rules, error mapping, focus management, or server-side checks.

### Multi-step forms and field arrays

A multi-step task wizard should preserve data when moving between steps, validate the current step, and validate the whole payload before final submission. Dynamic assignee lists or subtasks need stable IDs for React keys, not array indexes when rows can be inserted or reordered.

---

## 7. Complex components need explicit interaction contracts

Some UI components look simple but have difficult keyboard and focus behavior.

### Dialogs

An accessible modal dialog needs:

- An accessible name, usually a visible title.
- Initial focus inside the dialog.
- Tab and Shift+Tab contained within the active modal.
- Escape to close, unless a specific interaction must prevent dismissal.
- Background content made inert to interaction.
- Focus restored to the trigger or a sensible fallback on close.
- An explicit plan for unsaved edits and pending operations.

Prefer a tested dialog primitive or native \`<dialog>\` with carefully verified behavior over a custom overlay assembled from clickable divs.

**Unsaved changes:** If the user edits a task and closes the dialog, show a confirmation before discarding the draft. If save fails, keep the dialog open and retain values. Do not silently lose edits.

### Autocomplete / combobox

An assignee search field may need:

- Debounced queries and cancellation.
- Loading, no-results, and error feedback.
- Arrow-key navigation through suggestions.
- Enter to select, Escape to dismiss.
- An accessible label and clear active-option semantics.
- A strategy for duplicate names and stale results.

A simple native select is often better for a small fixed set of options. A custom combobox is justified when searching many people, but its accessibility cost is higher.

### Tabs

Use a tablist with tabs and tabpanels only when the interface genuinely represents related panels. Implement the appropriate arrow-key and focus behavior. For page navigation, ordinary links are often a better semantic choice than tabs.

### Data tables

Use a semantic \`<table>\` for tabular data. Support understandable column headers, sorting indicators, pagination, and row actions. Virtualization may be needed for thousands of rows, but it complicates focus and screen-reader behavior.

### Task boards and drag-and-drop

A Kanban board needs more than pointer dragging:

- Move tasks with a keyboard-accessible alternative (for example, a status select or Move action).
- Announce the result of a move.
- Keep task IDs stable.
- Support optimistic feedback with rollback on failure.
- Define how concurrent moves or reordered positions are reconciled.
- Avoid making a task impossible to move on touch or keyboard devices.

For ordering, a backend may store a sortable rank or position. Concurrent reorder operations require a clear conflict strategy. **This is a future TaskSpace Pro design, not a feature already implemented in the current TaskSpace app.**

### Undo and toasts

Undo is helpful for reversible actions such as archiving. The backend must support restoring the previous state or delaying finalization safely. A toast is not a substitute for an error message placed near the control that needs correction.

---

## 8. Accessibility is part of the component contract

Accessibility means people can perceive, understand, and operate the interface using different devices and assistive technologies.

Start with **semantic HTML**. Native elements already implement much of the interaction contract:

| Need | Prefer |
| --- | --- |
| Trigger an action | \`<button>\` |
| Navigate | \`<a href>\` or Next.js Link |
| Choose one option | Radio group or select |
| Toggle a setting | Checkbox or switch with correct semantics |
| Enter text | Labeled input or textarea |
| Show tabular records | \`<table>\` |
| Show progress | Native progress or correctly labeled progressbar |

### Keyboard and focus

Every interactive control should be reachable by keyboard, show visible focus, and work without a mouse. Do not use positive \`tabIndex\` values to force a custom focus order. Match DOM order to visual reading order where possible.

**Focus recovery example:** A task is filtered to \`To do\`. The user changes its status to \`Done\`; the row disappears. If the focused status select is removed, move focus to a stable results heading or region so keyboard users are not stranded.

Do not move focus unexpectedly during ordinary background refreshes.

### Announcements

- \`role="status"\` or \`aria-live="polite"\`: nonurgent updates, such as "Task added."
- \`role="alert"\`: important errors needing attention, used sparingly.
- \`aria-pressed\`: toggle button selection, such as active status filter.
- \`aria-expanded\`: whether a disclosure or menu is expanded.
- \`aria-controls\`: optionally links a control to the region it operates.
- \`aria-invalid\` and \`aria-describedby\`: invalid field and its explanation.

A live region must be present and updated in a way assistive technology can detect; simply adding ARIA attributes does not guarantee a useful announcement.

### Visual and motion considerations

Provide sufficient text contrast, meaningful focus outlines, readable error text, and alternatives to color-only meaning. Respect \`prefers-reduced-motion\` for nonessential animation. Test layouts with zoom and long translated labels.

### Accessibility testing layers

1. **Static checks:** semantic HTML, labels, role and attribute tests.
2. **Automated browser checks:** axe or equivalent tooling for detectable issues.
3. **Keyboard tests:** Tab, Shift+Tab, Enter, Space, Escape, arrow keys.
4. **Screen-reader tests:** verify names, descriptions, errors, and announcements.
5. **Real user evaluation:** for important workflows when possible.

Automated tests cannot prove full accessibility. In particular, focus restoration, announcements, and complex widget behavior require interaction testing.

---

## 9. Component performance without premature optimization

A clean component boundary can make performance work easier, but splitting components does not automatically make them fast.

### Rerenders

React rerenders when props, state, or context change. A rerender is not automatically a DOM update or a performance problem.

Use React DevTools Profiler before optimizing. Common causes of unnecessary work include expensive filtering on every keystroke, large context providers changing frequently, and huge lists rendered at once.

### React.memo and memoization

\`React.memo\` can skip some renders when props are unchanged. It also adds complexity and may do little if callbacks or objects are recreated each time. \`useMemo\` is useful for genuinely expensive derived calculations, not every small expression.

### Lists and keys

Use stable task IDs as keys:

~~~tsx
{tasks.map((task) => <TaskRow key={task.id} task={task} />)}
~~~

Avoid array indexes when rows can be inserted, filtered, or reordered; React may otherwise reuse the wrong component state.

### Large datasets

For very large task collections, prefer server-side filtering/pagination and consider virtualization when rendering becomes expensive. Virtualization reduces mounted rows but can complicate accessibility and keyboard navigation.

**Trade-off:** Correctness and clarity come first. Measure before adding memoization, virtualized lists, or a complex shared abstraction.

---

## 10. TaskSpace: how these ideas appear in real code

The Pillar 6 implementation was merged into the TaskSpace \`main\` branch through [PR #8](https://github.com/NitinBharti007/taskspace/pull/8). It is a useful practical reference, but it is not a complete implementation of every advanced component described above.

| Concept | Actual TaskSpace implementation |
| --- | --- |
| Page coordination | \`src/features/tasks/components/TaskBoard.tsx\` |
| Form draft and mutation | \`src/features/tasks/components/CreateTaskForm.tsx\` |
| Search and filter UI | \`src/features/tasks/components/TaskToolbar.tsx\` |
| URL synchronization | \`src/features/tasks/hooks/use-task-filters.ts\` |
| Progress display | \`src/features/tasks/components/TaskProgress.tsx\` |
| Task rendering | \`src/features/tasks/components/TaskList.tsx\` |
| Shared primitives | \`src/components/ui/Button.tsx\`, \`TextField.tsx\`, \`Feedback.tsx\`, \`EmptyState.tsx\` |
| Presentation calculations | \`src/features/tasks/models/task-board.ts\` |
| Task data and mutations | \`src/features/tasks/hooks/use-project-tasks.ts\` |
| Accessibility unit checks | \`src/components/ui/ui.test.tsx\` |

### Real behavior retained

- Creating tasks through the existing task API and TanStack Query.
- Updating status with optimistic updates and rollback.
- URL-backed search and status filters.
- A persisted compact-view preference.
- Whole-project completion progress.
- Loading, empty, error, and retry states.

### What was improved

- TaskBoard no longer owns every form and toolbar concern.
- The create form validates with the existing task schema.
- Failed submissions keep the draft; successful creation clears it.
- Shared controls preserve native semantics.
- Errors and status messages have better accessibility associations.
- Keyboard focus recovery is considered after status changes.

### Important limits

TaskSpace does **not** currently have a production-grade modal/combobox framework, drag-and-drop board, multi-step task wizard, or real-time collaborative ordering. These are design examples for understanding future requirements, not claims about implemented features.

At the time of the Pillar 6 PR, typecheck, lint, unit tests, and production build passed, with one pre-existing lint warning. Browser and screen-reader regression testing was not verified because the Chromium executable was unavailable in the test environment. Passing static tests is not proof that every interaction is accessible.

For implementation details and a manual regression checklist, see [TaskSpace's Pillar 6 engineering notes](https://github.com/NitinBharti007/taskspace/blob/main/docs/pillar-6-component-architecture.md).

---

## 11. Architecture trade-offs and common mistakes

| Tempting choice | Why it causes problems | Better choice |
| --- | --- | --- |
| One 1,200-line page component | Too many unrelated responsibilities | Extract meaningful feature components |
| Every component becomes generic | Complicated APIs, unclear intent | Share stable primitives; keep domain UI local |
| Every state goes into Zustand | Tight coupling and stale duplicate state | Colocate local state; use URL and query cache appropriately |
| A single universal form | Many special cases and conditional branches | Share fields/schema; separate create/edit workflows |
| Clickable div instead of button | Missing native keyboard and semantics | Use native elements |
| Client validation only | Requests can bypass browser validation | Validate again on the server |
| Clear form after every response | Failed requests destroy user work | Reset only after confirmed success |
| Hide errors in a toast only | Hard to connect error to the field | Field errors near fields; form errors near form |
| Custom dialog from scratch | Focus and keyboard bugs | Use tested accessible primitives |
| Memoize every component | Complexity without measured benefit | Profile first |
| Use index as key in reordering list | Incorrect state reuse | Stable entity IDs |
| Assume CI means fully accessible | Automated coverage is incomplete | Manual keyboard and screen-reader testing |

### When to choose a simpler design

For a small team and a simple task list, a few focused components and native controls may be better than a large design-system package. As the product grows, extract primitives only when multiple screens need consistent behavior.

Good architecture is not the most abstract architecture. It is the one that makes the next correct change easier.

---

## 12. Revision sheet

**Component boundary:** One understandable responsibility with a clear API.

**Cohesion:** Related logic stays together.

**Coupling:** Components depend on as few unrelated details as possible.

**Composition:** Combine smaller UI pieces through children and slots.

**Compound components:** Related pieces coordinate through a shared parent/context contract.

**Headless component:** Reusable behavior without enforced appearance.

**Primitive:** Generic control such as Button or TextField.

**Feature component:** UI that understands tasks, projects, or another domain.

**Controlled input:** Parent owns current value and updates it through callbacks.

**Uncontrolled input:** DOM or component owns current value; caller supplies an initial value.

**State ownership:** Local draft in form, URL filters in URL, server data in query cache, persisted preferences in a suitable store.

**Validation:** Fast client feedback plus authoritative server checks.

**Form recovery:** Keep drafts on failure; reset only after confirmed success.

**Accessibility:** Semantic elements, labels, keyboard access, focus, and meaningful announcements.

**Performance:** Profile first, use stable keys, and optimize expensive work deliberately.

---

## 13. Interview questions with short answers

**1. How do you decide when to split a component?**  
Split when responsibilities differ, state can be isolated, or a clear API reduces complexity. Avoid extraction that only adds wrappers.

**2. Why is composition better than many boolean props?**  
Composition allows callers to choose content explicitly without forcing the component to handle every combination internally.

**3. What is the difference between a primitive and a feature component?**  
A primitive owns generic UI behavior; a feature component understands business meaning.

**4. Where should an unsaved form draft live?**  
Usually in the form. Lift it only when another component truly needs to control it.

**5. Why not store fetched tasks in Zustand?**  
TanStack Query already manages server-state caching, refetching, freshness, and invalidation. Duplicating it creates synchronization work.

**6. What makes a good reusable Button API?**  
Native attributes, clear variants, disabled/loading semantics, predictable callbacks, and \`type="button"\` by default.

**7. When would you use a headless component?**  
When multiple screens need the same difficult behavior and accessibility with different visual designs.

**8. Why do we validate on the server after validating in the browser?**  
Client checks improve UX, but requests can bypass the browser and server data may change.

**9. What should happen after a failed task creation request?**  
Keep the draft, show a useful error, and allow recovery without making the user retype.

**10. How should a dialog handle focus?**  
Move focus inside on open, keep focus within a modal, and restore it appropriately on close.

**11. Why are stable keys important?**  
They let React preserve the correct component identity when lists change.

**12. Does passing accessibility tests mean a component is fully accessible?**  
No. Automated checks catch some errors; keyboard and assistive-technology interactions still need testing.

---

## 14. Final checklist for designing a component

Before shipping a component, ask:

- Can I explain its responsibility in one sentence?
- Are its props clear and typed?
- Is its state owned by the right layer?
- Am I reusing a genuine pattern rather than creating a universal abstraction?
- Does it preserve native HTML behavior?
- Can keyboard users operate it?
- Are errors, loading, and success communicated?
- Does failure preserve user work?
- Are important behaviors covered by tests?
- Have I checked real browser interactions, not just rendered markup?

**Key takeaway:** Strong component architecture is about clear responsibilities and dependable user interactions. Build reusable primitives where behavior is genuinely shared, keep domain-specific components close to their features, and treat accessibility and failure recovery as part of the design from the beginning.

[Handbook](../../README.md) · [Next: Browser and Rendering Architecture](../07-browser-and-rendering/notes.md)
