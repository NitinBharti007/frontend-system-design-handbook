# 02 — Application Architecture

**Status: Not started (fresh-start track).** Existing explanations are reference notes, not completed learning or practical evidence. [Progress](../../PROGRESS.md)

## 1. Boundaries, responsibilities and coupling

A module has a business responsibility and exposes a small public contract. Internal implementation should change without forcing unrelated modules to change. High cohesion means related responsibilities stay together; low coupling means modules know little about each other's internals. Avoid splitting merely to create more files.

Example: ShopHub Products owns catalog queries and ProductCard; Cart owns cart operations and quantity rules; Orders owns purchase records; Checkout coordinates the workflow. A generic Button does not read Cart's store.

## 2. Choose architecture based on delivery requirements

| Approach | Choose when | Trade-offs |
| --- | --- | --- |
| Basic monolith | Small/simple app, tight schedule | Easy build and release; boundaries may erode as scope grows |
| Modular monolith | One deployment, multiple business features, growing team | Clear ownership with lower operational overhead; modules still share release lifecycle |
| Micro frontends | Independent teams genuinely need independent delivery | Independent releases and ownership; shared auth, routing, design, dependencies, integration, monitoring and tests become harder |

For LearnHub with six modules and six engineers deploying together, a modular monolith is sensible. When four autonomous teams require independent deployments, evaluate domain-based route composition and incremental extraction, not a rewrite based solely on headcount. This does not require introducing micro frontends for TaskSpace.

## 3. Folder organization

Layered organization groups files by technical kind. Feature organization groups by domain. A hybrid groups business code within features, with internal layers as needed. Shared infrastructure belongs in truly generic locations.

```text
src/
  app/                     # routing, composition, layouts
  features/
    auth/
    workspaces/
    projects/
    tasks/
      api/
      components/
      model/
      hooks/
      index.ts             # approved public interface
    collaboration/
  shared/
    ui/
    api/
    utils/
    config/
```

This is a proposed example, not a required structure or existing codebase. Extract a reusable UI primitive only after its contract is clear. Keep domain-specific rules and types with the owning feature.

```mermaid
flowchart TD
  App[App routes and composition] --> Board[Board feature]
  Board --> Tasks[Tasks public API]
  Board --> Members[Members public API]
  Tasks --> Shared[Shared infrastructure and UI]
  Members --> Shared
  Board --> Shared
```

Arrows mean imports/dependencies. Shared must not depend on business features. Feature-to-feature dependencies should be intentional, acyclic and through public contracts.

## 4. Public interfaces, orchestration and enforcement

```ts
// features/tasks/index.ts
export { TaskCard } from "./components/TaskCard";
export { useTasks } from "./hooks/useTasks";
export type { Task } from "./model/task";
```

A public entry point is an architectural convention, not access control. TypeScript erases type-only exports at runtime; it does not stop a developer importing an accessible private path. Lint boundaries, dependency graph analysis, typechecking, review and required CI checks are complementary: ESLint restricts imports, dependency-cruiser detects cycles, and tsc checks types.

If Lessons → Progress → Dashboard → Lessons, dependencies cycle. Redesign so Dashboard depends on Lessons and Progress; Lessons may depend on Progress's public contract, but Progress never imports Dashboard.

In a checkout workflow, a coordinator reads Cart, calls Orders to create an order, clears Cart only when appropriate confirmation arrives, then displays the result. A server owns authoritative transaction decisions. Avoid having independent features mutually call each other.

## 5. SOLID with TypeScript

| Principle | Practical meaning | Example |
| --- | --- | --- |
| SRP | One focused reason to change | Page composes; API client fetches; task model validates |
| OCP | Extend stable behavior through a contract | A new sorting strategy does not change the stable sort caller |
| LSP | Substitutable implementations preserve behavioral promises | A mock repository must not report failed writes as success |
| ISP | Require only what a consumer uses | TaskCard needs id, title and status, not entire workspace |
| DIP | High-level logic depends on abstractions | Inject a repository instead of hard-coding fetch |

```ts
type Task = { id: string; title: string; status: "todo" | "done" };

type TaskCardProps = Pick<Task, "id" | "title" | "status">;
type TaskComparator = (a: Task, b: Task) => number;

function sortTasks(tasks: readonly Task[], compare: TaskComparator): Task[] {
  return [...tasks].sort(compare);
}

const byTitle: TaskComparator = (a, b) => a.title.localeCompare(b.title);
const doneLast: TaskComparator = (a, b) =>
  Number(a.status === "done") - Number(b.status === "done");

interface TaskRepository {
  getById(id: string): Promise<Task | null>;
}

function createTaskReader(repository: TaskRepository) {
  return (id: string) => repository.getById(id);
}
```

Function injection is sufficient here; DI does not require classes or a framework. A concrete HTTP repository and an in-memory repository should share meaningful semantics (not-found vs errors). Test the common contract for both. Avoid abstractions created solely to satisfy SOLID vocabulary.

## 6. MVC, MVP and MVVM

- MVC: Model represents data/rules; View presents; Controller handles input and coordinates behavior.
- MVP: Presenter explicitly updates a View interface after interacting with the Model.
- MVVM: ViewModel exposes presentation state/actions and View observes that state.
- React does not enforce any of them. A custom hook can be a ViewModel-inspired boundary exposing loading, error, data and actions; presentational components render props.

```mermaid
flowchart LR
  API[Data source] --> Repo[Repository and adapter]
  Repo --> M[Domain model]
  M --> VM[ViewModel or custom hook]
  VM --> V[React view]
  V -->|User action| VM
  VM -->|Intent| Repo
```

## 7. Repositories, adapters and contract safety

A repository abstracts how data is acquired. An adapter translates external data to an internal model. A DTO is a transfer shape, a domain model represents meaningful business data, a presentation model contains UI-ready values. A TypeScript annotation does not validate runtime JSON.

```ts
type TaskDTO = { task_id: string; task_title: string; is_done: boolean };
function toTask(dto: TaskDTO): Task {
  return {
    id: dto.task_id,
    title: dto.task_title,
    status: dto.is_done ? "done" : "todo",
  };
}
```

Validate the external body before using the adapter. A repository can be mocked for tests without exposing HTTP to presentation. If backend field names change, update validation and adapter rather than changing every card. For straightforward CRUD, direct validated query functions may be enough; add repositories where substitutability or multiple sources justify the complexity.

## 8. Interview-ready answers

**Why modular monolith?** Separate business modules and public interfaces support parallel work and maintenance while retaining one build and deployment. When independent release requirements outweigh integration cost, consider incremental micro frontend extraction.

**How do you prevent cross-feature coupling?** Feature-owned contracts, generic shared primitives with no upward dependencies, orchestration at composition boundaries, static import restrictions, cycle checks and review.

**What is LSP beyond compiling?** A replacement implementation must maintain expected behavior, including correct failure results and invariants. The same structural type alone does not guarantee this.

**Where does validation go?** At untrusted boundaries before mapping data, with domain rules inside relevant business logic and authoritative enforcement on the server.

## 9. Manual verification — pending

- [ ] Draw TaskSpace modules and directed dependencies; identify three potential cycles.
- [ ] Write a public index.ts model and define private paths; explain how to enforce the boundary.
- [ ] Implement a task repository interface and two interchangeable implementations manually; run shared contract tests.
- [ ] Separate task UI, server data access and presentation state; explain why each belongs where it is.
- [ ] Record your reasoning in engineering decisions (discuss and practice in ChatGPT).

[Next: State Management and Data Flow](../03-state-management-and-data-flow/notes.md)


## 10. Worked example: why a boundary matters in a real application

Imagine TaskSpace has a board where a person drags a task from **To do** to **Done**. At first it seems simple: change the color of the card and update the status. But several responsibilities are involved:

1. The **Board** knows which column is displayed and how drag-and-drop works. This is presentation behavior.
2. The **Tasks** feature knows what a task is and exposes an operation for requesting a status change.
3. The **API boundary** sends that request to the server and translates the response into a safe domain object.
4. The **server** decides whether the current user is allowed to edit this task and whether the update is valid.
5. The **React UI** shows a pending state, then confirms the result or explains a failure.

Why not put everything inside `BoardCard.tsx`? Because a second screen, such as a task detail modal, would need the same update logic. Copying it would create two versions of the same business behavior. A small Tasks public API lets both screens use the same operation without knowing the network details.

**Bad coupling:** Board imports `features/tasks/api/private-http-client.ts` and directly constructs a request. A future backend change forces Board to change.

**Better boundary:** Board calls a Tasks public function, such as `updateTaskStatus({ taskId, status })`. Tasks owns validation and communication. Board owns interaction and display. The server remains authoritative.

```ts
type TaskStatus = "todo" | "in_progress" | "done";

type UpdateTaskStatusInput = {
  taskId: string;
  status: TaskStatus;
};

// Public feature contract; implementation is deliberately hidden.
type UpdateTaskStatus = (
  input: UpdateTaskStatusInput
) => Promise<{ id: string; status: TaskStatus }>;

async function moveTask(
  updateStatus: UpdateTaskStatus,
  taskId: string,
  nextStatus: TaskStatus
) {
  // The caller does not know whether the implementation uses fetch,
  // a server action, or a test fake.
  return updateStatus({ taskId, status: nextStatus });
}
```

**Failure case:** Suppose the request times out. That does **not** prove the update failed. The server may have saved it and the response may have been lost. A robust interface can refetch the authoritative task or use a version/idempotency mechanism when required. Do not blindly retry a non-idempotent operation.

## 11. Walk through dependency inversion without jargon

Dependency inversion sounds complicated, but the idea is practical: *the important logic should not be tied to a specific external tool*.

Imagine a reader that needs to load a task. If it calls `fetch()` internally, every test needs to intercept network requests. Instead, it accepts a tiny object that promises to provide tasks.

```ts
type Task = {
  id: string;
  title: string;
  status: "todo" | "in_progress" | "done";
};

interface TaskReader {
  getById(id: string): Promise<Task | null>;
}

function createTaskService(reader: TaskReader) {
  return {
    async getTaskTitle(id: string): Promise<string> {
      const task = await reader.getById(id);
      if (!task) return "Task not found";
      return task.title;
    },
  };
}

const fakeReader: TaskReader = {
  async getById(id) {
    return id === "t1"
      ? { id: "t1", title: "Write release notes", status: "todo" }
      : null;
  },
};

const service = createTaskService(fakeReader);
service.getTaskTitle("t1").then(console.log);
```

The fake is useful because it makes the result predictable. A real HTTP reader can implement the same interface. But **matching TypeScript types is not enough**: the fake and HTTP reader must agree about missing tasks and failures. If the fake returns `null` on a server error while the real reader throws, tests may hide a production bug. This is the practical meaning of the Liskov substitution principle.

**When not to add a repository:** If a small page has one straightforward, already validated query and no alternative data source or complex business behavior, a direct query function may be simpler. Architecture is about controlling change, not maximizing file count.

## 12. A step-by-step way to make architecture decisions

When someone asks you to design a frontend, avoid starting with folders. Work in this order:

1. **User journeys:** What must users actually accomplish? For TaskSpace: select a project, list tasks, edit status.
2. **Source of truth:** Which system has final authority? The server owns saved tasks and permissions; the browser owns temporary interaction state.
3. **Responsibilities:** Which feature should own each rule? Tasks owns task behavior; Board owns its visual arrangement.
4. **Dependencies:** Which module needs which public contract? Draw arrows before writing imports.
5. **Failure behavior:** What if a request is rejected, slow, duplicated, or returns malformed data?
6. **Team and delivery constraints:** One small team shipping together usually benefits from a modular monolith before considering micro frontends.
7. **Verification:** Can a test replace the network implementation? Can static checks detect cycles? Can a new feature reuse the public contract?

**Common beginner mistake:** Treating `src/features/` as proof of modular architecture. A folder structure alone changes nothing if every feature imports every other feature's private files. The real architecture is the dependency graph and the ownership rules.

**Another common mistake:** Thinking the frontend can guarantee authorization. A hidden Edit button is a UX choice, not security. The server must verify workspace membership and permissions for every protected operation.

## 13. Explain it in an interview

A useful answer is not “I use modular monolith because it is scalable.” Explain the situation and the trade-off:

> For TaskSpace, I would start with one React/Next.js application split into business features. Tasks owns task contracts, Board owns board interactions, and shared code contains only reusable infrastructure. Cross-feature imports go through public entry points. I would check dependency cycles and restricted imports in CI. This gives a small team manageable boundaries without micro-frontend deployment overhead. If independently deployed teams become a real requirement, I would evaluate extracting a boundary after measuring integration cost.

The key is **why this design fits this problem**, not whether a fashionable architecture name appears in your answer.

---
**Study note:** All hands-on exercises, labs, case studies and independent assessments for this pillar are conducted in ChatGPT. This GitHub file is only an explanation and reference, not a to-do list.
