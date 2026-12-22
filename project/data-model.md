# TaskSpace — Proposed data model

**Draft TypeScript and ERD, not implemented.** IDs are illustrative strings; production validation and database constraints must enforce relationships.

```mermaid
erDiagram
  USER ||--o{ MEMBERSHIP : has
  WORKSPACE ||--o{ MEMBERSHIP : includes
  WORKSPACE ||--o{ PROJECT : owns
  PROJECT ||--o{ TASK : contains
  TASK ||--o{ COMMENT : has
  USER ||--o{ COMMENT : writes
```

```ts
type ID = string;
type Role = "owner" | "member" | "viewer";
type Status = "todo" | "in_progress" | "done";

type User = { id: ID; displayName: string };
type Workspace = { id: ID; name: string };
type Membership = { workspaceId: ID; userId: ID; role: Role };
type Project = { id: ID; workspaceId: ID; name: string };
type Task = {
  id: ID;
  projectId: ID;
  workspaceId: ID;
  title: string;
  description: string | null;
  status: Status;
  assigneeId: ID | null;
  version: number;
  updatedAt: string;
};
type Comment = { id: ID; taskId: ID; authorId: ID; body: string; createdAt: string };
type CreateTaskInput = Pick<Task, "title" | "description">;
type ChangeStatusInput = { status: Status; expectedVersion: number };
type TaskCardData = Pick<Task, "id" | "title" | "status" | "assigneeId">;
```

## Invariants

- A membership is unique per workspace/user. A project belongs to one workspace. A task's workspace must match the owning project's workspace.
- Assignee, when not null, must be eligible for the workspace and any project-specific rules.
- Task title is nonempty after trimming; exact length limits must be agreed (proposed 1–200).
- Status must be a supported transition; server verifies permission and expected version. Server generates IDs, timestamps and versions. Do not accept those as arbitrary client changes.
- Current task status and historical activity events are distinct facts; immutable audit events should not be changed retroactively.

## Data contracts

Backend external DTOs may use snake_case; validate unknown payload, map to domain, transform into view data. Preserve optional/nullable semantics. Use cursor pages for large changing sets, with stable ordering and opaque cursor. Do not assume a cursor creates a consistent snapshot.

For collaborative ordering, compare position/rank strategies (integer indexes vs fractional ranks), rebalance costs, concurrent moves and conflict policy before adding an ordering field.

See [API contracts](api-contracts.md).
