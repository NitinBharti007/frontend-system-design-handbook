# 02 — Application Architecture

> **Scope:** Frontend architecture fundamentals, styles, feature boundaries, dependencies, SOLID, presentation patterns, adapters, repositories, and architectural trade-offs.  
> **Running example:** TaskSpace — a collaborative workspace, project, task, and Kanban-board application.  
> **Status:** Eight theory topics documented. Guided architecture exercise and independent assessment remain pending.

## 1. Architecture fundamentals: boundaries, cohesion, and coupling

Frontend architecture defines where responsibilities live, how modules collaborate, how data moves, and which parts can change independently. A directory tree is not an architecture by itself: dependency direction, ownership, and contracts determine whether the boundaries are real.

**High cohesion** means related behavior stays together. **Low coupling** means one module needs minimal knowledge of another's internals. **Separation of concerns** assigns different reasons for change to appropriate owners.

TaskSpace example: **Tasks** owns task identity, status, assignment, and update operations. **Boards** owns Kanban presentation, column layout, drag interactions, and board-specific filtering. **Projects** owns project metadata. **Workspaces** owns workspace metadata and membership. A Board can request a task mutation through a Tasks contract; it must not mutate a private Tasks store.

A useful architectural design sequence:

1. Define user journeys and functional/non-functional requirements.
2. Identify business capabilities and authoritative data owners.
3. Assign responsibilities and decide which concerns must be shared.
4. Draw dependency arrows and define public contracts.
5. Choose server/client boundaries and state ownership.
6. Specify failure handling, testing, and enforcement.
7. Revisit the design when measured complexity warrants change.

**Common mistake:** creating a separate file for every function. Cohesion is about responsibilities, not maximizing file count.

## 2. Architecture styles: monolith, modular monolith, micro frontends

| Style | Strengths | Costs | Appropriate use |
| --- | --- | --- | --- |
| Basic monolith | One application, simple build and deployment | Can become tangled without discipline | Small scope or short-lived prototypes |
| Modular monolith | One deployment with explicit business modules | Shared release lifecycle; boundaries require enforcement | TaskSpace's current team and domain |
| Micro frontends | Independently owned/deployed frontend slices | Cross-app navigation, auth, state, design, versions, monitoring, performance, and integration complexity | Teams with proven independent release requirements |

**TaskSpace decision:** begin with a **Next.js App Router modular monolith**. Workspaces, Projects, Tasks, Boards, Auth, and Activity are cohesive business capabilities. They need coordinated flows, but independent deployments are not an established requirement.

Scale alone does not imply micro frontends. Consider extracting a domain only when organizational autonomy, release frequency, and integration economics justify the added overhead. A modular monolith is not an unstructured monolith; it is a deployment choice combined with strong source-code boundaries.

## 3. Feature organization and module ownership

Prefer business-feature organization over one giant global `components/`, `hooks/`, and `services/` directory. Internal technical layers can exist **inside** features when complexity justifies them.

```text
src/
  app/
    (auth)/login/page.tsx
    (dashboard)/workspaces/[workspaceId]/projects/[projectId]/board/
      page.tsx
      loading.tsx
      error.tsx
  features/
    auth/
    workspaces/
    projects/
    tasks/
      api/
        task.schema.ts
        task.adapter.ts
        http-task.repository.ts
      application/
        task.repository.ts
        get-board-tasks.ts
        update-task-status.ts
      model/task.ts
      presentation/
        task-card.vm.ts
        TaskCard.tsx
      client.ts
      server.ts
    boards/
      components/
      hooks/
      index.ts
    activity/
  shared/
    ui/
    lib/
    config/
```

This is a **proposed reference structure**, not an assertion that TaskSpace has been implemented.

| Module | Owns | Does not own |
| --- | --- | --- |
| Auth | Session integration and authentication UX | Workspace-specific permission decisions in the browser |
| Workspaces | Workspace identity, membership, roles | Task rendering |
| Projects | Project lifecycle and metadata | Task status mutation |
| Tasks | Task domain, assignment, status, task operations | Kanban layout |
| Boards | Columns, drag/drop, board filters and interactions | Canonical task persistence |
| Activity | Activity feed and history presentation | The authoritative task transaction |
| Shared | Domain-neutral UI primitives and utilities | Business-feature rules |

Authorization is always enforced by the trusted backend, regardless of frontend visibility rules.

## 4. Dependencies, public contracts, and enforcement

A dependency is created when one module needs another module's exports or behavior. Deep imports into another feature's private store, repository, or API implementation create implementation coupling.

```mermaid
flowchart TD
  App[App routes / composition] --> Board[Boards]
  App --> Projects[Projects]
  App --> Activity[Activity]
  Board --> TaskAPI[Tasks public contract]
  Projects --> WorkspaceAPI[Workspaces public contract]
  TaskAPI --> Shared[Shared utilities]
  Board --> Shared
  Activity --> TaskAPI
```

Arrows represent **source dependencies**, not the order of runtime network responses. The exact Activity-to-Tasks relationship depends on the chosen public contracts; Activity may instead consume an independent event API.

**Boundary rules:** App composes features. Feature-to-feature imports use approved public entry points. Shared never imports business features. Avoid cycles. Server-only modules cannot be imported as runtime values into Client Components.

```ts
// features/tasks/client.ts — client-safe public entry
export { useUpdateTaskStatus } from "./hooks/use-update-task-status";
export type { TaskStatus } from "./model/task";

// features/tasks/server.ts — server-only composition
import "server-only";
export { createGetBoardTasks } from "./application/server-composition";
```

A public `index.ts` is a convention, **not access control**. Enforce it with lint boundary rules, dependency-cruiser cycle checks, code review, and required CI checks. Be careful with broad ESLint glob restrictions: they can accidentally block legitimate same-feature imports. Use path-aware boundary rules and test their configuration.

**Circular dependency example:** Boards imports Tasks; Tasks imports Boards to derive column labels. Break the cycle by moving presentation labels into Boards while Tasks exposes domain status values.

**Dependency inversion:** a high-level use case depends on a stable `TaskRepository` contract, while the HTTP adapter implements that contract. Dependency injection is the technique of supplying the implementation; dependency inversion is the architectural dependency rule. They are related but not synonymous.

## 5. SOLID principles applied to TaskSpace

SOLID originated in object-oriented design. Its ideas also apply to TypeScript functions, React components, hooks, and feature modules. Do not introduce classes or interfaces solely to demonstrate a principle.

### S — Single Responsibility Principle

A module should have one coherent **reason to change**, not necessarily one function. A `TaskBoard` that fetches raw JSON, maps DTOs, enforces task permissions, computes labels, persists updates, and renders columns has unrelated change drivers. Separate transport handling, domain behavior, presentation mapping, and rendering as appropriate.

A small dialog can own both rendering and local open state if they serve one cohesive responsibility.

### O — Open/Closed Principle

Stable behavior can be extended through a strategy, configuration, or composition point.

```ts
type Task = { id: string; title: string; priority: number };
type TaskComparator = (a: Task, b: Task) => number;

function sortTasks(tasks: readonly Task[], compare: TaskComparator) {
  return [...tasks].sort(compare);
}

const byTitle: TaskComparator = (a, b) =>
  a.title.localeCompare(b.title);
const byPriority: TaskComparator = (a, b) =>
  a.priority - b.priority;
```

New comparators do not require rewriting `sortTasks`. However, a small exhaustive switch is often clearer for a genuinely closed set. OCP is not a mandate to build plugin systems prematurely.

### L — Liskov Substitution Principle

Implementations must preserve **behavioral promises**, not just structural TypeScript compatibility. If `getById` returns `null` for a missing task and rejects on operational failure, an HTTP repository and a fake repository must both follow that contract.

```ts
interface TaskReader {
  getById(id: string): Promise<Task | null>;
}

const fake: TaskReader = {
  async getById(id) {
    return id === "t1"
      ? { id: "t1", title: "Design board", priority: 1 }
      : null;
  },
};
```

Contract tests should cover missing entities, failures, and invariants. A fake that silently turns server errors into `null` is not substitutable.

### I — Interface Segregation Principle

Consumers should depend on the capabilities they need, not a giant `TaskManagementEverythingService`.

```ts
interface TaskReader {
  getById(id: string): Promise<Task | null>;
}
interface TaskStatusWriter {
  updateStatus(id: string, status: TaskStatus): Promise<Task>;
}
```

A read-only task summary needs only `TaskReader`. Do not split an already cohesive small interface into dozens of one-method interfaces without a reason.

### D — Dependency Inversion Principle

```ts
interface TaskRepository {
  findByProject(projectId: string): Promise<Task[]>;
}

class GetBoardTasks {
  constructor(private readonly repository: TaskRepository) {}

  async execute(projectId: string) {
    const tasks = await this.repository.findByProject(projectId);
    return {
      todo: tasks.filter((task) => task.status === "todo"),
      inProgress: tasks.filter((task) => task.status === "inProgress"),
      done: tasks.filter((task) => task.status === "done"),
    };
  }
}
```

A composition root supplies `HttpTaskRepository` in production and a fake in tests. The service has no dependency on `fetch` or HTTP response formats. This abstraction is justified when it protects meaningful logic or testing; trivial pure utilities do not need injection frameworks.

## 6. MVC, MVP, and MVVM in React and Next.js

These patterns describe **responsibility separation inside a feature**; feature-based architecture describes **which business capability owns code**. They can coexist.

| Pattern | Core roles | Frontend application | Risk |
| --- | --- | --- | --- |
| MVC | Model, View, Controller | A controller-like request coordinator invokes domain operations and selects a view | Oversized controller |
| MVP | Model, View, Presenter | A presenter receives a View interface and orchestrates interactions | Excessive wiring for simple UI |
| MVVM | Model, View, ViewModel | A custom hook or pure mapper exposes display-ready state and actions | Giant view-model hook |

Classic MVC variants differ in whether the View observes the Model directly. Next.js routes and Server Actions are **not automatically** classic MVC controllers. A React custom hook is **not automatically** a ViewModel either.

TaskSpace can use an MVVM-inspired presentation boundary:

```ts
type TaskCardVM = {
  id: string;
  title: string;
  priorityLabel: string;
  assigneeLabel: string;
};

function toTaskCardVM(task: Task): TaskCardVM {
  return {
    id: task.id,
    title: task.title,
    priorityLabel: task.priority === 1 ? "High" : "Normal",
    assigneeLabel: task.assigneeName ?? "Unassigned",
  };
}
```

The React `TaskCard` renders the resulting values and does not know transport field names. A pure mapping function is often simpler than a class-based ViewModel.

Use MVP-style presenters for genuinely complex presentation orchestration that benefits from explicit View contracts. Use composition and ordinary hooks for straightforward React screens.

## 7. DTO validation, adapters, repositories, and application services

Backend transport data is untrusted. TypeScript assertions do not validate JSON. Keep DTO, domain, and presentation models distinct when their representations or responsibilities differ.

**Illustrative TaskSpace API response:**

```json
{
  "task_id": "t101",
  "project_id": "p1",
  "task_title": "Build board",
  "task_status": "IN_PROGRESS",
  "priority_level": 1,
  "assignee_name": null,
  "due_date": null
}
```

**Runtime validation with Zod 4:**

```ts
import { z } from "zod";

const TaskDTOSchema = z.object({
  task_id: z.string().min(1),
  project_id: z.string().min(1),
  task_title: z.string().min(1),
  task_status: z.enum(["TODO", "IN_PROGRESS", "DONE"]),
  priority_level: z.union([z.literal(1), z.literal(2), z.literal(3)]),
  assignee_name: z.string().nullable(),
  due_date: z.iso.datetime().nullable(),
});

type TaskDTO = z.infer<typeof TaskDTOSchema>;
type TaskStatus = "todo" | "inProgress" | "done";
type Task = {
  id: string;
  projectId: string;
  title: string;
  status: TaskStatus;
  priority: "high" | "medium" | "low";
  assigneeName: string | null;
  dueAt: Date | null;
};

const statusMap = {
  TODO: "todo",
  IN_PROGRESS: "inProgress",
  DONE: "done",
} as const;

const priorityMap = {
  1: "high",
  2: "medium",
  3: "low",
} as const;

function toTask(dto: TaskDTO): Task {
  return {
    id: dto.task_id,
    projectId: dto.project_id,
    title: dto.task_title,
    status: statusMap[dto.task_status],
    priority: priorityMap[dto.priority_level],
    assigneeName: dto.assignee_name,
    dueAt: dto.due_date ? new Date(dto.due_date) : null,
  };
}

function parseTasks(body: unknown): Task[] {
  const dtoList = z.array(TaskDTOSchema).parse(body);
  return dtoList.map(toTask);
}
```

A `TaskRepository` returns domain `Task[]`, not raw `TaskDTO[]`. An HTTP implementation handles fetching, response status, parsing, and mapping; an application service coordinates a use case such as grouping tasks by status; a presentation mapper formats labels for the card.

```mermaid
flowchart TD
  API[Backend JSON] --> Validate[Zod runtime validation]
  Validate --> DTO[Validated Task DTO]
  DTO --> Adapter[DTO-to-domain adapter]
  Adapter --> Domain[Task domain model]
  Domain --> UseCase[Board use case]
  UseCase --> VM[TaskCard presentation mapper]
  VM --> UI[React TaskCard]
```

This diagram shows **conceptual data processing**. In source code the repository implementation usually encapsulates the fetch, validation, and adapter steps. The use case depends on the repository interface, not its HTTP implementation.

**Failure semantics matter:** an empty task array is a successful empty result; a missing or inaccessible project is not the same as an empty board; a 500 is an operational error; an invalid DTO is a contract violation. Avoid swallowing every failure and returning `[]`.

**Server safety:** validate access on the backend, use trusted API origins, avoid leaking credentials, sanitize diagnostics, and decide cache freshness explicitly. A server-only repository should use `import "server-only"`. Avoid exposing server-only runtime values through a client barrel. Dates and other values crossing server/client boundaries require deliberate serialization semantics; calendar due dates and deadline instants are not interchangeable.

## 8. Complete TaskSpace architecture and trade-offs

### Requirements and assumptions

TaskSpace supports authentication, workspaces, projects, tasks, assignment, Kanban boards, collaboration, and activity history. Important quality requirements are responsive interactions, permission isolation, accessibility, recoverability, maintainability, and concurrency safety.

**Illustrative planning assumptions, not measured production figures:** 25,000 daily active users, eight frontend developers, up to 1,000 tasks in a large project, and up to 100 active collaborators in a busy workspace.

These assumptions justify module ownership, measured large-list strategies, and conflict-aware updates. They do **not** automatically justify micro frontends.

### Server and client boundaries

A Next.js Server Component can load the initial board through a server-side application service. A focused Client Component handles drag/drop, local selection, filters, and optimistic interactions.

```text
Server board page
  -> authorized server data loader / application service
  -> initial serializable board data
  -> Client interactive board
       -> BoardColumn
       -> TaskCard
       -> task mutation contract
```

Do not serialize huge data sets unnecessarily. For large boards, consider incremental loading, pagination, virtualization, and smaller payloads after measuring real bottlenecks.

### State ownership

| State | Default owner |
| --- | --- |
| Authoritative task data | Backend; TanStack Query or server data layer caches it |
| Workspace and project selection | URL route parameters |
| Shareable search and filters | URL search parameters |
| Dragged task and hover state | Local component or hook |
| Sidebar preference | Local state or small client store |
| Authentication/session | Trusted authentication integration |
| Mutation pending/error | Mutation or query layer |

Avoid copying the entire TanStack Query cache into Zustand by default: two mutable copies create synchronization risk. Zustand is useful for genuinely client-owned shared state.

### Optimistic updates and collaboration

A drag/drop mutation may update the board optimistically, then reconcile with the backend. On failure, roll back or refetch authoritative data. If the outcome is unknown after a timeout, refetch before assuming failure. The backend should enforce permissions and concurrency rules.

```ts
type UpdateTaskStatusInput = {
  taskId: string;
  status: TaskStatus;
  expectedVersion: number;
};
```

A conditional update can reject stale versions (for example with HTTP 409). Atomic conflict detection must occur on the server; the frontend cannot guarantee it. The UI should explain conflicts and offer a safe recovery path.

### Team collaboration

A possible eight-developer allocation: two on Workspaces/Projects, two on Tasks, two on Boards, one on Auth/integration, one on shared UI/accessibility/quality. This is an example, not a mandated staffing plan. Public contract changes require coordination: adding a new task status may affect schemas, domain types, columns, filters, labels, and tests.

### Architecture verification and CI

Recommended pull-request checks:

1. Install dependencies with a pinned package manager/lockfile.
2. Run TypeScript typechecking.
3. Run linting and import-boundary rules.
4. Run dependency-cycle checks.
5. Run unit, component, and contract tests.
6. Run the Next.js production build.
7. Require review for public-contract changes.

```bash
pnpm typecheck
pnpm lint
pnpm test
pnpm build
pnpm exec depcruise src --config dependency-cruiser.config.cjs
```

These commands are **illustrative**; scripts and dependency-cruiser configuration must exist in the actual project before running them.

Test Zod with valid/invalid payloads, adapters with enum/date cases, repository implementations against shared behavior contracts, application services using fake repositories, presentation mappers as pure functions, React components for accessible rendering, and the board flow with integration/E2E tests.

### Decision record

| Decision | Choice | Revisit when |
| --- | --- | --- |
| Architecture | Modular monolith | Teams genuinely require independent deployment |
| Modules | Business-feature ownership | Ownership boundaries repeatedly conflict |
| Cross-feature use | Public contracts | Contracts become too broad or cyclic |
| Server data | Server loading and/or TanStack Query | Freshness, cache, and interaction needs change |
| Client state | Local first; Zustand selectively | Multiple distant consumers need shared client-owned state |
| API safety | Runtime validation and adapters where valuable | Backend contract or validation guarantees change |
| Presentation | Focused components and pure ViewModels | UI behavior becomes complex enough for a presenter |
| Concurrency | Backend-authoritative conditional updates | Collaboration requirements or conflict model change |

## 9. Common pitfalls and engineering checklist

- **Folders without enforced boundaries:** private deep imports undermine modularity.
- **Giant global store:** mixes server state, URL state, local UI state, and domain state.
- **DTOs rendered directly:** transport changes spread across UI components.
- **Type assertions used as validation:** malformed JSON reaches business logic.
- **Every feature forced into five layers:** boilerplate obscures simple behavior.
- **Frontend-only permissions:** hiding controls is not authorization.
- **Optimistic UI without rollback:** rejected updates appear saved.
- **Deep cloning everything:** destroys useful reference stability and can increase rendering work.
- **Micro frontends chosen for scale alone:** operational complexity without clear autonomy benefit.
- **Unclear error semantics:** missing data, malformed responses, and server failures become indistinguishable.

Before accepting an architecture, verify: responsibility ownership, source of truth, dependency direction, public contracts, runtime validation, server/client separation, permission authority, failure and conflict behavior, testing seams, and CI enforcement.

## 10. Summary

A maintainable frontend architecture is a collection of explicit decisions about **ownership, dependency direction, state authority, runtime boundaries, and failure behavior**. For TaskSpace, a feature-based Next.js modular monolith provides a strong default. SOLID helps keep modules changeable, MVC/MVP/MVVM offer alternative presentation separations, and repository/adapter layers protect application behavior from external contracts when that complexity is justified.

**Study coverage:** eight theory topics complete. **Learning milestone:** Pillar 2 remains in progress until guided TaskSpace architecture practice and the independent assessment are completed.
