# 04 — Data Modeling and Contracts

**Pillar 4 · Beginner-friendly, simple English study guide**

> **Start here:** A data model describes what information your application understands and how different pieces relate. Start with the examples below, then read the deeper reference and TaskSpace source walkthrough later in this chapter.
>
> **Learning status:** TaskSpace implementation merged in [PR #5](https://github.com/NitinBharti007/taskspace/pull/5) with passing CI. Combined assessment Section C passed (10/10, 28 December 2026); advanced backend versioning exercises remain pending.

## What you will learn

1. Identify entities, IDs, attributes, relationships and business rules.
2. Understand one-to-one, one-to-many and many-to-many relationships.
3. Recognize value objects and immutable historical snapshots.
4. Normalize collections by ID and select UI data efficiently.
5. Separate DTO, domain model and ViewModel.
6. Use TypeScript safely with unknown, optional, nullable and utility types.
7. Validate network data with Zod at runtime.
8. Understand immutability, structural sharing and update costs.
9. Evolve backend contracts without breaking old clients.
10. Handle pagination overlaps, stale data and version conflicts.

## 1. What is a data model?

Imagine a school register. Every student has a roll number, name and class. The roll number identifies the student even if their name changes. In software, that is an **entity** with a stable **identity**.

TaskSpace has two real core entities today:

```ts
type Project = {
  id: string;
  name: string;
  description: string;
  status: "active" | "completed";
  createdAt: string;
};

type Task = {
  id: string;
  projectId: string;
  title: string;
  status: "todo" | "in_progress" | "done";
  createdAt: string;
};
```

- **Entity:** A thing with identity, e.g. task `task-101`.
- **Attribute:** A property, e.g. `title`.
- **Primary key:** A unique identifier, e.g. `id`.
- **Foreign key/reference:** A link to another entity, e.g. `projectId`.
- **Invariant:** A rule that must always hold, e.g. a task belongs to an existing project.

**Why not identify tasks by title?** Two tasks can both be named “Fix login”. Titles can change; IDs should remain stable.

## 2. Relationships: one-to-one, one-to-many, many-to-many

| Relationship | Meaning | Example |
| --- | --- | --- |
| One-to-one | One record links to at most one other | User and optional profile |
| One-to-many | One parent has many children | Project has many tasks |
| Many-to-many | Both sides can have many links | Users belong to multiple projects |

A many-to-many relationship is often represented by a **join entity**:

```ts
type ProjectMember = {
  projectId: string;
  userId: string;
  role: "owner" | "editor" | "viewer";
};
```

Why a separate `ProjectMember`? It can hold role and membership dates. Duplicating a full User object inside every Project creates multiple copies that can disagree.

```mermaid
erDiagram
  USER ||--o{ PROJECT_MEMBER : joins
  PROJECT ||--o{ PROJECT_MEMBER : has
  PROJECT ||--o{ TASK : contains
  USER o|--o{ TASK : assigned_to
```

**Important:** This multi-user relationship diagram is a **proposed future TaskSpace model**. The current app has not implemented user memberships or assignment authorization.

**Practice:** If one project has 10 tasks, how many Project records do you need? **One**, with 10 Task records referencing its ID.

## 3. Business rules and value objects

A **business rule** is not merely a TypeScript annotation. For example, `quantity: number` permits -5 and 2.5 at compile time. A real cart may require a whole number from 1 through 5.

```ts
function validQuantity(quantity: number) {
  return Number.isInteger(quantity) && quantity >= 1 && quantity <= 5;
}
```

A **value object** represents a meaningful value rather than a separate identity. Money is a classic example:

```ts
type Money = { amountInPaise: number; currency: "INR" };
const price: Money = { amountInPaise: 2599, currency: "INR" };
```

Here, 2,599 paise = ₹25.99. Store money in the smallest currency unit where appropriate to avoid common floating-point mistakes. Never silently change the unit from paise to rupees: that changes meaning even if the TypeScript type remains `number`.

**Historical snapshot:** An order should preserve the product name and price paid at checkout, even if the product is renamed or repriced later. Live references and historical transaction snapshots solve different problems.

## 4. Why normalization matters

Imagine the same task appears in a project page, a search result and a board. If each place stores its own editable copy, one might say Done while another still says To do.

**Normalization** keeps entities by ID and ordering separately.

Before:

```ts
const tasks = [
  { id: "t1", title: "Design" },
  { id: "t2", title: "Test" },
  { id: "t1", title: "Design updated" },
];
```

After:

```ts
const collection = {
  ids: ["t1", "t2"],
  entities: {
    t1: { id: "t1", title: "Design updated" },
    t2: { id: "t2", title: "Test" },
  },
};
```

This gives one entity per ID. **But:** last incoming is not automatically newest. If the second `t1` is an old network response, it may overwrite newer information unless the server provides versions.

### Complexity, step by step

For `n = 50,000` input tasks and `u = 48,000` unique IDs:

- A linear array search by ID is O(n) in the worst case.
- Building a normalized collection is typically O(n) time.
- The map and ID list need O(u) additional space.
- Map-style ID lookup is typically O(1) on average.
- Rendering or selecting all tasks still takes O(u).

**Do not confuse fast lookup with fast rendering.** A browser should not render 48,000 task cards at once. Virtualization and pagination belong to later performance lessons.

## 5. Selectors and structural sharing

A **selector** is a function that reads existing data and returns what a component needs.

```ts
const selectDoneTasks = (tasks: Task[]) =>
  tasks.filter(task => task.status === "done");
```

A selector should not secretly change the source collection.

**Structural sharing** means unchanged objects keep their original references when one item changes:

```ts
const nextTasks = tasks.map(task =>
  task.id === "t1" ? { ...task, status: "done" as const } : task,
);
```

This is usually better than deep-cloning the entire collection. It helps reference-based memoization and avoids unnecessary object creation. However, copying a large record map or array still has a cost; immutability does not make all operations constant-time.

## 6. DTO vs Domain Model vs ViewModel

Think of ordering food:

- The **DTO** is the message delivered from the restaurant's ordering system.
- The **domain model** is the meaning the kitchen uses to prepare the order.
- The **ViewModel** is the friendly receipt text the customer sees.

For TaskSpace:

```ts
// Example transport shape from a hypothetical future API
type TaskDto = {
  task_id: string;
  task_title: string;
  task_status: "todo" | "in_progress" | "done";
};

type TaskDomain = {
  id: string;
  title: string;
  status: "todo" | "in_progress" | "done";
};

function mapTask(dto: TaskDto): TaskDomain {
  return {
    id: dto.task_id,
    title: dto.task_title,
    status: dto.task_status,
  };
}
```

The real TaskSpace DTO currently uses the **same field names** as the domain Task. We still keep a mapper boundary, so a future API rename does not force changes throughout the UI.

A ViewModel adds presentation-specific fields:

```ts
const viewModel = {
  id: "t1",
  title: "Build dashboard",
  status: "in_progress",
  statusLabel: "In progress",
  isCompleted: false,
};
```

**Common mistake:** Treating the backend response as the perfect UI shape. The backend and UI have different reasons to change.

## 7. TypeScript is not runtime validation

TypeScript checks your source code before it runs. JSON received from a network is not automatically safe.

```ts
const raw: unknown = await response.json();
// This is unsafe without validation:
// const task = raw as Task;
```

Use Zod to inspect real values:

```ts
import { z } from "zod";

const taskDtoSchema = z.object({
  id: z.string().min(1),
  projectId: z.string().min(1),
  title: z.string(),
  status: z.enum(["todo", "in_progress", "done"]),
  createdAt: z.string().datetime(),
});

const task = taskDtoSchema.parse(raw);
```

**What if validation fails?** Zod throws. The query should enter an error state and show a retry/error message, rather than render an impossible status.

### unknown versus any

- `any` disables many safety checks.
- `unknown` forces you to narrow or validate before use.

### Optional versus nullable

```ts
type Example = {
  description?: string;       // may be absent
  assigneeId: string | null;  // present, but may explicitly be null
};
```

### Useful TypeScript utilities

- `Pick<Task, "id" | "title">`: choose specific fields.
- `Omit<Task, "id">`: remove fields.
- `Partial<Task>`: make fields optional; does not validate a patch.
- `Record<string, Task>`: map IDs to tasks; lookup can still be missing at runtime.

**Nullish coalescing:** `value ?? defaultValue` preserves valid zero and false values. `value || defaultValue` replaces them.

## 8. API contract evolution without breaking users

Suppose the backend wants to rename `task_title` to `title`. Removing the old field immediately breaks older clients.

Use **expand → migrate → contract**:

1. **Expand:** Backend returns both fields for a compatibility period.
2. **Migrate:** Frontend adapter supports the new field and old fallback.
3. **Test:** Verify old-only, new-only, both and invalid payloads.
4. **Monitor:** Check which clients still use the old field.
5. **Contract:** Remove the old field only after supported clients have migrated.

```ts
type OldDto = { task_title: string };
type NewDto = { title: string };

function getTitle(dto: OldDto | NewDto): string {
  return "title" in dto ? dto.title : dto.task_title;
}
```

This is a simplified teaching example; production validation should also handle conflicting fields and empty strings.

| Backend change | Usually compatible? | Reason |
| --- | --- | --- |
| Add optional response field | Often yes | Old clients can ignore it |
| Rename required field | No | Old clients cannot find it |
| Change price number to string | No | Type changes |
| Change paise to rupees, still number | No | Meaning changes |

## 9. Pagination, duplicates and stale responses

**Offset pagination:** “Skip 20, return next 10.” Simple page navigation, but insertions can shift results and cause duplicates or skipped records.

**Cursor pagination:** “Continue after this stable ordered position.” Better for changing lists, but cursors alone do not guarantee a consistent snapshot.

```ts
type OffsetPage<T> = { items: T[]; offset: number; limit: number; total: number };
type CursorPage<T> = { items: T[]; nextCursor: string | null };
```

**Example:** Page 1 returns `[A, B, C]`. A new record is inserted at the beginning. Page 2 using offset 3 may return `[C, D, E]`. The UI must deduplicate `C`, but also consider whether some item was skipped.

### Version-aware merging

Suppose task `t1` arrives with version 8, then an older response with version 6 arrives. Keep version 8. Never use browser wall-clock arrival time as a substitute for authoritative versions.

TaskSpace implements a **version-aware merge helper** and tests it, but the live backend **does not yet issue versions**. The helper therefore demonstrates the concept rather than enforcing production concurrency safety.

## 10. Real TaskSpace files and how they connect

```mermaid
flowchart TD
  JSON[API JSON: unknown] --> Schema[task.dto.ts: Zod schema]
  Schema --> Mapper[task.mapper.ts: Domain Task]
  Mapper --> Collection[task.collection.ts: dedupe]
  Collection --> Cache[use-project-tasks.ts: TanStack Query]
  Cache --> View[task.viewmodel.ts]
  View --> UI[TaskBoard.tsx]
```

| File | Why we created/updated it |
| --- | --- |
| `models/task.dto.ts` | Define and validate incoming task payloads |
| `models/task.mapper.ts` | Separate transport data from domain data |
| `models/task.viewmodel.ts` | Produce display-friendly labels and flags |
| `models/task.collection.ts` | Normalize, select, deduplicate and merge versioned data |
| `models/task.models.test.ts` | Test contracts and merge rules |
| `api/task-api.ts` | Validate successful network responses before returning Task values |
| `hooks/use-project-tasks.ts` | Deduplicate fetched tasks while preserving the existing query cache |
| `components/TaskBoard.tsx` | Render ViewModel labels without changing backend data |

The current task API and repository still store the original Task shape. No database migration was needed.

## 11. Common mistakes and their fixes

1. **Use title as identity.** Use a stable ID.
2. **Duplicate entire User objects in every Project.** Use references and membership entities where appropriate.
3. **Trust `as Task` on JSON.** Parse `unknown` with Zod.
4. **Put UI labels in backend entities.** Derive them in a ViewModel.
5. **Normalize everything.** Normalize where shared identity and merging justify it.
6. **Assume duplicate removal prevents stale data.** Add server versions or reconciliation.
7. **Deep-clone every object on every update.** Preserve unchanged references.
8. **Rename a required API field in one deployment.** Use expand–migrate–contract.
9. **Treat an order's historical price as live catalog price.** Preserve a transaction snapshot.
10. **Assume a frontend type enforces business permissions.** Validate and authorize on the server.

## 12. Worked exercise and interview practice

**Scenario:** A project has 100 tasks. An API returns 105 rows because five task IDs repeat.

- Normalize by ID: **100 unique tasks**.
- Display order: Preserve first-seen IDs in the collection's ID list.
- Duplicate values: Current unversioned helper keeps the last incoming task object.
- Stale risk: Without server versions, last incoming might be older.
- UI: Convert domain tasks to ViewModels for readable labels.

**Questions:**

1. Why is a task ID more reliable than its title?
2. Draw Project → Task and User ↔ ProjectMember ↔ Project relationships.
3. Explain a value object using Money.
4. What is normalization? When is an array better?
5. What is the difference between a DTO, domain model and ViewModel?
6. Why can't TypeScript alone validate a network response?
7. Explain `any`, `unknown`, optional and nullable.
8. How does structural sharing help React?
9. Explain expand–migrate–contract with a field rename.
10. What can go wrong with offset pagination during insertions?
11. How do server versions prevent stale overwrites?
12. Which Pillar 4 features are actually merged into TaskSpace, and which are future plans?

**Revision sheet:** Entity = identity; foreign key = relationship; invariant = always-true rule; DTO = transport; domain = business meaning; ViewModel = UI-ready data; Zod = runtime validation; normalization = unique entities by ID; version = server-defined freshness; adapter = change-isolation boundary.

---

## Deeper reference notes and source walkthrough

## 1. Entities, value objects, relationships and invariants

Models represent business meaning, not just database columns. Entity identity persists across modifications. A value object represents a value by its attributes, e.g. Money with amount in minor units and currency. Derive IDs and relationships from access patterns and business constraints rather than duplicating every response shape.

```ts
type Product = { id: string; name: string; priceInPaise: number; stock: number };
type CartItem = { productId: string; quantity: number };
type OrderItem = {
  id: string; orderId: string; productId: string; productName: string;
  quantity: number; purchasePriceInPaise: number;
};
```

Within a specific cart, productId identifies the item if each product may occur only once. Variants would need variant IDs or another key. Historical purchase price/name snapshots must not change when the catalog changes.

| Relationship | Example |
| --- | --- |
| One-to-one | User → optional profile |
| One-to-many | Workspace → projects; order → order items |
| Many-to-many | Users ↔ workspaces via memberships; products ↔ categories via junction records |

```mermaid
erDiagram
  USER ||--o{ MEMBERSHIP : has
  WORKSPACE ||--o{ MEMBERSHIP : includes
  WORKSPACE ||--o{ PROJECT : owns
  PROJECT ||--o{ TASK : contains
  TASK ||--o{ COMMENT : has
  USER ||--o{ COMMENT : authors
```

Business invariants must hold in authoritative state. Example: cart quantity must be an integer 1–5, not simply a TypeScript number. Types do not prevent NaN, decimals or invalid external data. In TaskSpace a task must belong to its project and tenant; a member must be authorized for task updates; status transitions and versions must be checked server-side.

```ts
function validQuantity(quantity: number): boolean {
  return Number.isInteger(quantity) && quantity >= 1 && quantity <= 5;
}
```

## 2. Normalization and lookup

Store live entities once in a normalized collection when multiple client views share a coordinated copy. Use ID references rather than duplicating entity objects. Do not automatically normalize every query or mirror query results in Zustand. Small isolated lists and conventional query caches often suffice.

```ts
type Entity = { id: string; version: number };
type Normalized<T extends Entity> = {
  byId: Partial<Record<string, T>>;
  allIds: string[];
};

function normalize<T extends Entity>(entities: readonly T[]): Normalized<T> {
  const byId: Normalized<T>["byId"] = Object.create(null);
  const allIds: string[] = [];
  for (const entity of entities) {
    const previous = byId[entity.id];
    if (!previous) allIds.push(entity.id);
    if (!previous || entity.version > previous.version) byId[entity.id] = entity;
  }
  return { byId, allIds };
}
```

Highest version wins; equal versions keep the first value under the assumption that equal versions represent the same entity state. Without authoritative versions, last-arrival does not imply newest data. Using Partial acknowledges that a lookup may be missing. Treat ID strings safely; a null-prototype object avoids inherited keys. A Map is another option.

| Container | Lookup by ID | Use |
| --- | --- | --- |
| Array | O(n) search | Ordered, small/isolated lists |
| Record/map-like object | Typically O(1) lookup | Serializable entity maps; explicit missing keys |
| Map | Typically constant/sublinear in common implementations | Dynamic keys and iteration; custom serialization required |

Normalizing n input records is typically O(n), using O(u) space for u distinct keys. Collection ordering is independent of entity identity; maintain page/list IDs with appropriate ordering.

## 3. Selectors and structural sharing

```ts
type CartRow =
  | { productId: string; quantity: number; status: "missing" }
  | { productId: string; quantity: number; status: "available"; name: string; subtotalInPaise: number };

function selectCartRows(items: readonly CartItem[], products: Partial<Record<string, Product>>): CartRow[] {
  return items.map(item => {
    const product = products[item.productId];
    if (!product) return { ...item, status: "missing" };
    return {
      ...item,
      status: "available",
      name: product.name,
      subtotalInPaise: product.priceInPaise * item.quantity,
    };
  });
}
```

Missing product references should be visible and reconciled, not silently removed. Calculate subtotal from data; authoritative checkout still validates price and stock. Do not confuse presence of a record with actual availability.

```ts
function updateEntity<T extends Entity>(state: Normalized<T>, incoming: T): Normalized<T> {
  const previous = state.byId[incoming.id];
  if (previous && previous.version >= incoming.version) return state;
  const byId: Normalized<T>["byId"] = Object.assign(Object.create(null), state.byId);
  byId[incoming.id] = incoming;
  return {
    byId,
    allIds: previous ? state.allIds : [...state.allIds, incoming.id],
  };
}
```

Structural sharing copies affected containers/entities and preserves references for unchanged values. Deep cloning changes references everywhere and consumes extra CPU/memory, potentially invalidating memoization. Spreading or copying an n-entry object still costs O(n); lookup complexity does not prove update complexity. Selectors that create new objects every time may need memoization or equality-aware subscriptions.

## 4. DTO → validated domain → presentation

```mermaid
flowchart LR
  API[External JSON] --> V[Runtime validation]
  V --> A[DTO adapter]
  A --> D[Domain model]
  D --> C[Query cache]
  C --> VM[Presentation transformation]
  VM --> UI[React component]
  V -->|Invalid| E[Safe error state]
```

```ts
import { z } from "zod";

const ProductDTOSchema = z.object({
  product_id: z.string().min(1),
  product_name: z.string().min(1),
  price_in_paise: z.number().int().nonnegative(),
  stock_quantity: z.number().int().nonnegative(),
});
type ProductDTO = z.infer<typeof ProductDTOSchema>;

function toProduct(dto: ProductDTO): Product {
  return {
    id: dto.product_id, name: dto.product_name,
    priceInPaise: dto.price_in_paise, stock: dto.stock_quantity,
  };
}

function decodeProduct(raw: unknown): Product {
  const result = ProductDTOSchema.safeParse(raw);
  if (!result.success) throw new Error("Invalid product response");
  return toProduct(result.data);
}

type ProductCardVM = {
  id: string; title: string; formattedPrice: string;
  stockLabel: string; canAddToCart: boolean;
};
function toProductCardVM(p: Product): ProductCardVM {
  return {
    id: p.id, title: p.name,
    formattedPrice: new Intl.NumberFormat("en-IN", {
      style: "currency", currency: "INR",
    }).format(p.priceInPaise / 100),
    stockLabel: p.stock > 0 ? `${p.stock} available` : "Out of stock",
    canAddToCart: p.stock > 0,
  };
}
```

Check HTTP status before parsing a success payload. Handle malformed JSON, invalid schema and meaningful business errors. Numeric bounds, currency and semantic invariants may need stronger validators than shape alone. An error log should not expose raw private payloads. This example is documentation, not executed application code.

## 5. TypeScript safety and utility types

- any bypasses type checking; unknown requires narrowing or validation before use.
- `const data: Product = await response.json()` is not runtime validation. Runtime data can have any shape, regardless of annotation.
- Optional means a property may be absent; nullable means a value can explicitly be null.
- `discount || 10` returns 10 for zero; `discount ?? 10` preserves zero. Use nullish coalescing when falsy values are valid.

```ts
type ProductDetails = { description?: string; discount: number | null };
type CreateProductInput = Omit<Product, "id">;
type UpdateProductInput = Partial<Omit<Product, "id">>;
type ProductCardData = Pick<Product, "id" | "name" | "priceInPaise">;
```

In actual applications input schemas and permissions can differ from domain shape. Partial permits an empty object; validate whether that is allowed. Do not accept server-managed fields simply because they exist on a domain type.

## 6. Contract evolution

Adding an optional field is usually compatible if consumers tolerate unknown keys. Renaming a required field or changing its type is breaking. Changing paise to rupees while retaining the numeric type is a semantic breaking change.

**Expand → migrate → contract:** backend adds title alongside product_name; frontend validates both shapes and maps title or fallback; test old-only, both, new-only, conflicting values and invalid shape. Deploy compatible clients, monitor supported consumer versions, deprecate and later remove old field only after the agreed compatibility window. Avoid silently accepting divergent fields without a policy.

## 7. Pagination, stale updates and consistency

```ts
type OffsetPage<T> = { items: T[]; offset: number; limit: number; total: number };
type CursorPage<T> = { items: T[]; nextCursor: string | null };
```

Offset supports direct page navigation but concurrent insertions can shift records, causing duplicate/skipped items. Cursor supports traversal through a stable ordered sequence (e.g. updatedAt plus unique ID); it does not automatically guarantee a snapshot under concurrent edits. Treat cursors as opaque server tokens. If exact snapshots are required, design server snapshot semantics. Dedupe by ID at presentation and preserve authoritative versions when merging.

Use explicit versions/ETags for concurrency: reject conflicting writes or reconcile according to documented policy. Do not use client wall clocks as authoritative ordering. Optimistic concurrency complements, rather than replaces, server authorization and validation.

## 8. Interview answers

**Why normalize?** Reduce duplicate live entity copies and make shared updates predictable; preserve references and select by ID. Avoid over-normalization and duplication of authoritative caches.

**What is a DTO vs domain model?** DTO is an external transfer contract, domain data reflects business semantics, a view model is presentation-ready. Validation protects the boundary; adapters reduce coupling.

**Why immutable updates?** They preserve previous state and enable reference-based change detection, though copying containers still has cost.

**How do you evolve API contracts?** Add compatible fields, support overlapping versions with validated adapters and contract tests, deploy in safe order, monitor old consumers, then remove only after migration.

## 9. Manual verification — pending

- [ ] Design TaskSpace entity relationships, identifiers, status/role invariants and authorization boundaries.
- [ ] Write runtime validators and DTO-to-domain adapters for task creation and task responses.
- [ ] Implement normalization, missing references and version-aware merge tests.
- [ ] Demonstrate structural sharing with identity assertions and compare cost with deep cloning.
- [ ] Design a safe rename migration and test old/new payloads.

[Next: API and Networking Engineering](../05-api-and-networking/notes.md)

---

## 10. TaskSpace implementation walkthrough — Pillar 4

This section connects the theory above to the **actual TaskSpace implementation** merged in [TaskSpace PR #5](https://github.com/NitinBharti007/taskspace/pull/5). The existing application uses Next.js App Router, TypeScript, TanStack Query, Zod, and a local JSON repository. We intentionally kept the persisted Project and Task shapes unchanged. This is a practical exercise, not a production multi-tenant system.

### 10.1 What was wrong with trusting API JSON?

A TypeScript return type describes what the compiler expects. It does **not** inspect bytes arriving over the network. Suppose the server accidentally returns:

```json
{ "id": "t1", "projectId": "p1", "title": "Review", "status": "finished", "createdAt": "yesterday" }
```

The task's status and timestamp do not match our contract. If the frontend merely casts `response.json()` to `Task`, the invalid values enter the UI silently. A Zod schema catches this before the data enters the query cache.

**Real-life analogy:** A delivery label says a package contains a laptop, but the label does not guarantee what is inside. Runtime validation is opening the package and checking it.

### 10.2 The implemented data flow

```mermaid
flowchart TD
  HTTP[HTTP response: unknown] --> Validate[Zod taskDtoSchema]
  Validate -->|valid| Mapper[toTaskDomain / toTaskDomains]
  Validate -->|invalid| Error[Query error state]
  Mapper --> Dedupe[mergeTaskPages: unique IDs]
  Dedupe --> Query[TanStack Query cache: Task array]
  Query --> VM[toTaskViewModel]
  VM --> Board[TaskBoard UI]
```

We did **not** replace TanStack Query with a second global normalized store. Query continues to own server data. Normalization is currently a pure transformation at the query boundary.

### 10.3 File-by-file guide

| File in TaskSpace | Why it exists | Main responsibility |
| --- | --- | --- |
| `src/features/tasks/models/task.dto.ts` | Define the external contract | Zod validates id, projectId, title, status and ISO timestamp |
| `src/features/tasks/models/task.mapper.ts` | Isolate API shape from business shape | Parse unknown data, return domain `Task`, map domain to DTO |
| `src/features/tasks/models/task.viewmodel.ts` | Keep display formatting outside domain | Convert status into a label and expose isCompleted |
| `src/features/tasks/models/task.collection.ts` | Manage identity and duplicate records | Normalize by ID, select ordered tasks, merge overlapping pages, compare versions |
| `src/features/tasks/models/task.models.test.ts` | Prove the contracts work | Test invalid payloads, mapping, ViewModels, duplicate IDs and older versions |
| `src/features/tasks/api/task-api.ts` | Guard the network boundary | Check HTTP errors, then validate successful JSON before returning Task values |
| `src/features/tasks/hooks/use-project-tasks.ts` | Keep server state in one owner | Fetch validated data, dedupe it and preserve optimistic mutation behavior |
| `src/features/tasks/components/TaskBoard.tsx` | Present tasks to users | Consume ViewModel labels while keeping task interactions intact |

**Why so many files?** Each file has a different reason to change. If the backend changes a field, update the DTO and mapper. If design copy changes, update the ViewModel. If list merging changes, update the collection helper. If UI layout changes, update TaskBoard. Separating responsibilities is useful when changes occur independently; it is not a rule to split every tiny function into a file.

### 10.4 DTO, domain and ViewModel — one example

The current API DTO and domain Task have the same property names. That is intentional: **the boundary is present before the external contract diverges**.

```ts
// Simplified TaskSpace domain type
type TaskStatus = "todo" | "in_progress" | "done";
type Task = {
  id: string;
  projectId: string;
  title: string;
  status: TaskStatus;
  createdAt: string;
};

// The DTO is parsed from unknown network data.
const taskDtoSchema = z.object({
  id: z.string().min(1),
  projectId: z.string().min(1),
  title: z.string(),
  status: z.enum(["todo", "in_progress", "done"]),
  createdAt: z.string().datetime(),
});

function toTaskDomain(raw: unknown): Task {
  const dto = taskDtoSchema.parse(raw);
  return { ...dto };
}
```

In the real mapper, the properties are explicitly copied. This matters when the API evolves; we can rename or convert fields without leaking transport details.

The ViewModel is a separate presentation step:

```ts
function toTaskViewModel(task: Task) {
  const labels = {
    todo: "To do",
    in_progress: "In progress",
    done: "Done",
  } as const;
  return {
    id: task.id,
    title: task.title,
    status: task.status,
    statusLabel: labels[task.status],
    isCompleted: task.status === "done",
  };
}
```

A domain object should not need to know whether a UI says “Done”, “Completed”, or a translated phrase.

### 10.5 Normalization and deduplication

Suppose an offset-paginated API returns page A with tasks `[t1, t2]` and page B with `[t2, t3]`. Concatenating them gives four visible rows even though there are only three unique tasks.

TaskSpace's `normalizeTasks()` produces:

```ts
{
  ids: ["t1", "t2", "t3"],
  entities: {
    t1: { /* task t1 */ },
    t2: { /* last incoming t2 */ },
    t3: { /* task t3 */ }
  }
}
```

The implementation uses a null-prototype record to avoid inherited property-name collisions. `selectTasks()` turns that collection back into an ordered array. `mergeTaskPages(existing, incoming)` combines and deduplicates records.

**Important limitation:** With no authoritative version number, **last incoming** does not necessarily mean **newest**. A delayed stale response can still replace a fresher value. Deduplication solves duplicate identity, not concurrency correctness.

For `n` incoming records, normalization takes approximately **O(n) time**, and the entity map uses **O(u) space** for `u` unique task IDs. The selector is O(u). This is not proof that every immutable update to a large record is O(1).

### 10.6 Version-aware merge: when the server is authoritative

The additional `mergeVersionedTasks()` helper compares explicit numeric versions:

```ts
const current = { task: { ...task, title: "Latest" }, version: 5 };
const stale = { task: { ...task, title: "Old" }, version: 3 };

// Current version 5 is retained when version 3 arrives later.
mergeVersionedTasks([current], [stale]);
```

It chooses the higher version for each task ID. Equal versions keep the first encountered record in this implementation. In a real API, the backend must define version semantics, reject conflicting writes when appropriate, and provide authoritative versions. **TaskSpace's current task API does not return a version field**, so this helper is not yet wired into its live mutation flow.

### 10.7 Validation errors, loading and caching

`task-api.ts` checks `response.ok` before parsing a successful payload. A bad HTTP response becomes a request error. A successful HTTP response with an invalid task shape becomes a Zod validation error. Both reach TanStack Query's error handling, rather than silently entering the UI.

The existing optimistic status update remains: update the cached task immediately, roll back on a confirmed error, and invalidate to reconcile. An invalid response from a mutation will also be treated as an error; handling uncertain network outcomes robustly requires further design.

### 10.8 What is implemented and what is not

| Capability | Status |
| --- | --- |
| Task response runtime validation | Implemented |
| DTO-to-domain mapping | Implemented |
| Task ViewModel | Implemented |
| ID-based normalization and deduplication helper | Implemented |
| Normalization at task-query boundary | Implemented; cache still stores an array |
| Version-aware merge helper and tests | Implemented as a standalone utility |
| Server-issued versions / optimistic concurrency control | Not implemented |
| User, workspace membership and assignee entities | Conceptual only |
| Cursor pagination and snapshot consistency | Not implemented |
| Backward-compatible API field rename migration | Theory only |
| Production authentication, authorization and database | Not implemented |

This distinction matters in system-design interviews: explain the architecture that exists, and identify the future design as a proposal.

### 10.9 Common mistakes and their corrections

1. **Mistake:** `const task: Task = await response.json()` is safe. **Correction:** Parse `unknown` with a runtime schema first.
2. **Mistake:** Put raw API fields into every component. **Correction:** Use DTO adapters and domain models.
3. **Mistake:** Duplicate the same task across many independent stores. **Correction:** Keep server state in the query cache; normalize only where useful.
4. **Mistake:** Last response wins means latest data wins. **Correction:** Use authoritative versions, ETags or reconciliation.
5. **Mistake:** Normalize every tiny list. **Correction:** Use an array when it is simpler and independent; normalize for shared identity and merge needs.
6. **Mistake:** A ViewModel is the database schema. **Correction:** A ViewModel is presentation data derived from domain values.
7. **Mistake:** A passing unit test proves production concurrency safety. **Correction:** Test the real backend's version and conflict contracts.

### 10.10 Practice and assessment questions

Try these without opening the code first:

1. Explain why TypeScript alone cannot validate an API response.
2. Trace a task response from HTTP JSON to TaskBoard.
3. Why does `task.dto.ts` exist if its fields currently match `Task`?
4. Given `[t1, t2]` and `[t2, t3]`, write the normalized IDs and explain which `t2` wins.
5. If version 8 arrives before version 6, which should be retained? What if no versions exist?
6. Distinguish a DTO, domain model and ViewModel with one TaskSpace example.
7. Explain why TaskSpace keeps TanStack Query rather than duplicating tasks in Zustand.
8. Design an expand–migrate–contract strategy if the API renames `title` to `task_name`.
9. Describe the complexity of building a normalized collection from 50,000 tasks.
10. Explain what would still be needed to support multiple users safely.

**Assessment status:** Combined assessment Section C passed (10/10, 28 December 2026). Merging code and passing CI demonstrate implementation progress; advanced backend-version and contract-evolution exercises are still pending.

### 10.11 Quick revision sheet

- **Entity:** Has a stable identity, such as Task ID.
- **DTO:** Data transfer shape from an external boundary.
- **Domain:** Application-level business representation.
- **ViewModel:** UI-ready representation derived from domain data.
- **Zod:** Runtime parsing/validation for unknown input.
- **Normalization:** Keep unique entities by ID and ordering separately.
- **Selector:** Derive the records or values a consumer needs.
- **Deduplication:** Remove repeated IDs, but do not assume freshness.
- **Version:** Server-defined ordering of entity changes.
- **Contract migration:** Support old and new formats during a safe transition.

**TaskSpace source:** [Pillar 4 merged PR](https://github.com/NitinBharti007/taskspace/pull/5). Review the five new model files and three updated integration files while studying this section.
