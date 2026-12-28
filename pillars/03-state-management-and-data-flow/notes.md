# 03 — State Management and Data Flow

**Pillar 3 · Beginner-friendly, simple English study guide**

> **Start here:** State means information that can change while someone uses an app. This chapter teaches where state belongs, how updates travel, and how to keep the UI correct. No prior state-management library experience is required.
>
> **Learning status:** TaskSpace implementation merged in [PR #4](https://github.com/NitinBharti007/taskspace/pull/4), CI passed. Combined assessment Section B passed (10/10, 28 December 2026); advanced concurrency exercises remain pending.

## What you will learn

1. Explain state and the difference between local, shared, server, URL and derived state.
2. Use `useState` and `useReducer` for component interactions.
3. Explain lifting state up, prop drilling and context.
4. Understand one-way data flow, immutable updates and selectors.
5. Use Zustand for genuinely shared client preferences.
6. Use TanStack Query for server-owned data, caching and mutations.
7. Design optimistic updates with rollback and reconciliation.
8. Use URL parameters for search and filters.
9. Handle persistence, hydration, loading, errors and race conditions.
10. Trace the real TaskSpace files and understand why each exists.

## 1. What is state?

Imagine a shopping basket. When you add a product, the basket count changes from 0 to 1. That changing count is **state**. In TaskSpace, the task list, typed title, selected filter and compact-view preference are all state.

**State** is data whose current value affects behavior or rendering. **Props** are inputs a parent passes to a component. **Events** are actions such as clicking a button or receiving a server response.

```tsx
"use client";
import { useState } from "react";

export function Counter() {
  const [count, setCount] = useState(0);
  return (
    <button onClick={() => setCount(previous => previous + 1)}>
      Completed: {count}
    </button>
  );
}
```

The setter tells React to schedule an update. The updater function `previous => previous + 1` is safer when the new value depends on the old value.

**Common mistake:** Changing `count++` does not notify React. Use the state setter.

## 2. The five main types of state

| State type | Owner | TaskSpace example | Recommended tool |
| --- | --- | --- | --- |
| Local | One component | New-task input text | React `useState` |
| Shared client | Browser app/feature | Compact-view preference | Zustand when needed |
| Server | Backend | Task records | TanStack Query cache |
| URL | Browser address | Search and status filter | Search parameters |
| Derived | Calculated from other state | Completed count, progress | Pure calculation/selector |

**Why not put everything in Zustand?** The browser does not own task records; the server does. Search should survive sharing a URL. A task input does not need a global store. Derived progress should not be separately editable.

### Practice: classify these

- Is a modal open? **Local.**
- Which tasks exist? **Server.**
- `?status=done`? **URL.**
- Dark/compact view across routes? **Shared client.**
- 4 completed out of 10 tasks? **Derived.**

## 3. One-way data flow and controlled forms

React normally follows **one-way data flow**: a parent gives a child props; the child reports events through callbacks; state changes and React renders again.

```tsx
function TaskTitleForm() {
  const [title, setTitle] = useState("");
  return (
    <form onSubmit={event => {
      event.preventDefault();
      console.log(title.trim());
    }}>
      <input value={title} onChange={event => setTitle(event.target.value)} />
      <button type="submit">Add</button>
    </form>
  );
}
```

This is a **controlled input** because React state controls its value. An uncontrolled input instead stores its current value in the DOM and may be read through a ref or `FormData`.

**Lifting state up:** If two sibling components must use the same selected task, keep that selection in their nearest common parent and pass it down. Avoid copying the same editable value into two independent local states.

**Prop drilling:** Passing props through many unrelated intermediate components can become cumbersome. Context or a feature store can help when state is truly shared; prop drilling across one or two levels is not automatically bad.

## 4. Immutable updates, identity and derived values

React and many caches detect changes by comparing references. Avoid mutating existing arrays or objects directly.

```ts
type Task = { id: string; title: string; status: "todo" | "done" };
const updated = tasks.map(task =>
  task.id === "t1" ? { ...task, status: "done" as const } : task,
);
```

Here, unchanged tasks keep their object references; the changed task gets a new object. This is **structural sharing**.

**Do not store a second `completedCount` state** when it can be calculated:

```ts
const completed = tasks.filter(task => task.status === "done").length;
const progress = tasks.length === 0 ? 0 : Math.round(completed / tasks.length * 100);
```

Worked example: 7 Done tasks out of 20 total gives `7 ÷ 20 × 100 = 35%`. A zero-task project reports 0% rather than dividing by zero.

**Cost note:** Filtering `n` tasks costs O(n). Memoization helps when the computation is expensive and its inputs often stay unchanged; do not add `useMemo` everywhere automatically.

## 5. When to use useReducer

`useState` works well for independent values. `useReducer` is useful when many events change related fields together.

```ts
type State = { step: "edit" | "saving" | "done"; error: string | null };
type Action = { type: "submit" } | { type: "success" } | { type: "failure"; message: string };

function reducer(state: State, action: Action): State {
  switch (action.type) {
    case "submit": return { step: "saving", error: null };
    case "success": return { step: "done", error: null };
    case "failure": return { step: "edit", error: action.message };
  }
}
```

A reducer is still local unless you explicitly share it. A **state machine** describes permitted states and transitions; it helps prevent impossible combinations such as showing both “Saving” and “Saved”.

## 6. Zustand: shared client state and persistence

TaskSpace uses Zustand for the compact-view preference. This preference is not fetched from the backend, and several components could need it.

```ts
import { create } from "zustand";
import { persist } from "zustand/middleware";

type Preferences = { compactView: boolean; setCompactView(value: boolean): void };
const usePreferences = create<Preferences>()(
  persist(
    set => ({
      compactView: false,
      setCompactView: value => set({ compactView: value }),
    }),
    { name: "taskspace-preferences" },
  ),
);
```

**Persistence** saves the selected preference in browser storage, so refreshing the page can restore it. **Hydration** is the process of reading stored state into the running app.

**SSR warning:** The server cannot read browser localStorage. If the server renders one value and the browser immediately renders another, React can report a hydration mismatch. TaskSpace uses `skipHydration` and rehydrates the preference after mounting.

**Security warning:** Browser storage is not a secure place for access tokens or private business authority. Stored data can be edited by users and must not override server authorization.

## 7. TanStack Query: server state

Task records are server-owned. A query library helps manage fetching, cache reuse, loading, errors, retries and invalidation.

```ts
const taskKeys = {
  byProject: (projectId: string) => ["tasks", projectId] as const,
};

const tasksQuery = useQuery({
  queryKey: taskKeys.byProject(projectId),
  queryFn: () => fetchTasks(projectId),
});
```

**Query key:** Identifies which data a cached result belongs to. Project A and Project B must not share the same cache entry.

**staleTime:** How long fetched data is considered fresh. **gcTime:** How long inactive cached data may remain before garbage collection. **Invalidation:** Marks matching queries stale and typically triggers refetch for active queries.

**Important:** A cached copy is not the authoritative database. The server remains the source of truth.

### Example: why invalidation matters

1. The UI loads 3 tasks.
2. The user creates a fourth task.
3. The server confirms creation.
4. The query is invalidated.
5. The UI fetches the authoritative list and displays 4 tasks.

Without cache reconciliation, the UI could continue showing 3 tasks even after a successful write.

## 8. Optimistic and pessimistic mutations

**Optimistic update:** Change the UI before the server responds. Good for reversible, low-risk actions such as moving a task to Done.

**Pessimistic update:** Wait for server confirmation before showing success. Appropriate for payment confirmation or sensitive operations.

TaskSpace's optimistic status flow:

```mermaid
flowchart TD
  Click[User selects Done] --> Cancel[Cancel affected refetch]
  Cancel --> Snapshot[Save previous task list]
  Snapshot --> Optimistic[Update cache immediately]
  Optimistic --> Request[PATCH task status]
  Request -->|success| Reconcile[Invalidate and refetch]
  Request -->|error| Rollback[Restore previous cache]
  Rollback --> Reconcile
```

A simplified mutation:

```ts
useMutation({
  mutationFn: updateTaskStatus,
  onMutate: async input => {
    await queryClient.cancelQueries({ queryKey });
    const previous = queryClient.getQueryData<Task[]>(queryKey);
    queryClient.setQueryData<Task[]>(queryKey, old =>
      old?.map(task => task.id === input.id ? { ...task, status: input.status } : task),
    );
    return { previous };
  },
  onError: (_error, _input, context) => {
    if (context?.previous) queryClient.setQueryData(queryKey, context.previous);
  },
  onSettled: () => queryClient.invalidateQueries({ queryKey }),
});
```

**Advanced warning:** If two mutations run concurrently, a naive rollback snapshot may undo a later successful change. Per-entity pending state, server versions or ordered reconciliation may be needed. A network timeout is an **unknown outcome**, not proof the server rejected the operation.

## 9. URL state: shareable search and filters

TaskSpace uses query parameters such as:

```text
/projects/project-1?status=done&search=design
```

Why the URL? A user can bookmark, refresh or share the same view. The input can debounce typing (e.g., 350 ms) to avoid updating navigation on every keystroke. A status-button click can update immediately.

**Two values may exist briefly:** `searchInput` is what the user is typing, while `search` from the URL is the committed filter. This is intentional, not duplicate authoritative server state.

**Avoid:** Sensitive information in query strings, unvalidated filter values, or replacing URL parameters without preserving unrelated parameters.

## 10. Loading, errors, retries and race conditions

A query can be loading, successful or failed. It can also be refreshing while cached data remains visible. Show meaningful states: loading indicator, empty message, retry button and non-misleading errors.

**Race example:** A user searches “re”, then “react”. The “re” request finishes last. If manual code always applies the last response to arrive, the UI can show outdated results. Use query keys that include search inputs, cancellation via `AbortSignal` where supported, or request sequence guards.

**TaskSpace limitation:** Its current task filtering is local over the fetched project task list; it does not yet implement a server-search endpoint. The URL still represents the visible filter.

## 11. Real TaskSpace implementation — file by file

| File | Why it exists |
| --- | --- |
| `src/app/providers.tsx` | Creates the shared QueryClient and makes it available to client components |
| `src/app/layout.tsx` | Wraps routes with the provider |
| `src/features/tasks/hooks/use-project-tasks.ts` | Owns task queries, cache keys, create mutation and optimistic status mutation |
| `src/features/tasks/api/task-api.ts` | Sends GET, POST and PATCH requests from the browser |
| `src/features/tasks/stores/task-preferences.store.ts` | Stores and persists compact-view preference |
| `src/features/tasks/components/TaskBoard.tsx` | Connects form, task list, URL filters, progress, mutation and preference |
| `src/app/api/projects/[projectId]/tasks/route.ts` | Server GET/POST task endpoint |
| `src/app/api/projects/[projectId]/tasks/[taskId]/route.ts` | Server PATCH status endpoint |
| `src/features/tasks/server.ts` | Server-side task composition and project checks |
| `src/features/tasks/repositories/task.repository.ts` | Repository contract |
| `src/features/tasks/repositories/local-task.repository.ts` | Local JSON persistence |
| `src/features/tasks/repositories/in-memory-task.repository.ts` | Alternative in-memory implementation |
| `src/features/tasks/services/task.service.test.ts` | Tests task rules with repository mocks |
| `src/app/projects/[projectId]/page.tsx` | Composes the project page and Suspense boundary |
| `src/app/globals.css` | Consistent shared styling; not a state store |

The remaining changed Pillar 3 files include the homepage, project list/form pages, task public exports, dependency manifests and CSS type declaration. They support navigation, UI consistency and compilation, rather than introducing another category of state.

## 12. Mistakes to avoid

1. **Everything in Zustand:** server state becomes duplicated and stale. Use TanStack Query.
2. **Everything in URL:** form drafts and secrets do not belong there.
3. **Derived state stored separately:** progress may disagree with tasks. Calculate it.
4. **Mutating arrays in place:** React may miss reference changes. Return new arrays/objects.
5. **No rollback:** failed optimistic updates appear permanently successful.
6. **No project ID in query key:** different projects can share incorrect cached data.
7. **Persisting all data:** sensitive or stale server data may remain in localStorage.
8. **Ignoring hydration:** persisted browser preferences may conflict with server-rendered markup.
9. **Assuming timeout means failure:** reconcile with the server before repeating risky operations.

## 13. Worked exercise and interview practice

**Scenario:** A user opens project A, searches “login”, filters Done, toggles compact view, and marks a task complete.

- Project A tasks: **TanStack Query**, keyed by project ID.
- Search and Done filter: **URL**, with local draft input during debounce.
- Compact view: **Zustand**, persisted client preference.
- Completed count: **derived** from task list.
- Status change: **optimistic mutation**, then server reconciliation.

**Questions:**

1. Why is a QueryClientProvider necessary?
2. When would useReducer be preferable to useState?
3. Explain state lifting versus global state.
4. What happens if project IDs are missing from query keys?
5. What do staleTime, gcTime and invalidation each mean?
6. Why do optimistic updates need snapshots and rollback?
7. How does TaskSpace avoid hydration mismatch for compact view?
8. What happens if two status updates race?
9. Why does URL state improve refresh and sharing?
10. What must the backend still validate even when the UI appears correct?

**Revision sheet:** local = component; shared client = Zustand; server = Query cache; navigable = URL; calculated = derived. Mutations need clear success/error/unknown handling. **TaskSpace implementation merged; combined assessment Section B passed (10/10). Advanced concurrency practice remains pending.**

---

## Deeper reference notes

## 1. Start with ownership, not a store

| State | Authoritative owner | Suitable representation |
| --- | --- | --- |
| Task results, membership, order confirmation | Server | Query cache (e.g. TanStack Query) |
| Guest cart, shared non-authoritative preferences | Client feature | Feature-scoped Zustand if multiple routes need it |
| Search, filters, sort, page | Navigable URL | Validated search parameters |
| Address draft or task edit form | Form | React state or React Hook Form |
| Modal visibility and hover | Nearest component | useState |
| Cart subtotal, filtered rows, Done count | Derived from base state | Selector or pure computation |

Backend-owned state may have cached copies. The authoritative source is still the server; the browser cache can be stale. Prices, inventory, payment and authorization are never guaranteed by a client store. Historical purchase prices are separate business facts, not stale catalog prices.

## 2. Colocation and unidirectional data flow

Keep state as near as possible to the consumers; lift it to the nearest common parent when siblings need it. Introduce a shared store only if distant components or routes require common client-owned state or actions.

```mermaid
flowchart TD
  Owner[Feature state owner] -->|Props or selector| Search[Search bar]
  Owner -->|Query and results| List[Task list]
  Search -->|onChange action| Owner
  List -->|Edit intent| Owner
```

```tsx
function BoardPage() {
  const [draft, setDraft] = useState("");
  return (
    <>
      <SearchBar value={draft} onChange={setDraft} />
      <TaskGrid search={draft} />
    </>
  );
}
```

For navigable filters, draft text can be local, but the committed filter should be URL state. Reset the page when search/filter changes. Use debounce for frequent input, stable query keys and request cancellation for obsolete reads.

## 3. Derived state and immutable updates

Do not store a total independently if it can be calculated from the source. Do not store an entire copy of a task just to show it in a selected-item modal; store the ID, then select the current entity. Use memoization when computation is expensive or reference stability matters; measure first.

```ts
type CartItem = {
  productId: string;
  quantity: number;
  priceInPaise: number;
};

function summarize(items: readonly CartItem[]) {
  return items.reduce(
    (acc, item) => ({
      totalQuantity: acc.totalQuantity + item.quantity,
      subtotalInPaise: acc.subtotalInPaise + item.quantity * item.priceInPaise,
    }),
    { totalQuantity: 0, subtotalInPaise: 0 },
  );
}

function increment(items: readonly CartItem[], id: string): CartItem[] {
  return items.map(item =>
    item.productId === id && item.quantity < 5
      ? { ...item, quantity: item.quantity + 1 }
      : item,
  );
}
```

This preserves references for unchanged items; it creates a new array even if no update is needed. In real stores return the original array for no-op updates when useful. The server validates stock and quantity independently at checkout.

## 4. Model UI states explicitly

Unrelated booleans allow contradictory states (loading and success simultaneously). A discriminated union makes impossible combinations harder to represent.

```ts
type AsyncState<T> =
  | { status: "idle" }
  | { status: "loading" }
  | { status: "success"; data: T }
  | { status: "error"; message: string };

function describe<T>(state: AsyncState<T>): string {
  switch (state.status) {
    case "idle": return "Ready";
    case "loading": return "Loading";
    case "success": return "Loaded";
    case "error": return state.message;
    default: {
      const exhaustive: never = state;
      return exhaustive;
    }
  }
}
```

This simplified initial load model omits background refresh with cached data. Real systems may need distinct fetch status or a richer state machine.

Controlled inputs use React state with value and onChange; uncontrolled inputs retain values in DOM and can be read through FormData/ref. useState suits simple independent values; useReducer suits related transitions with explicit actions, such as a multi-step form or undo flow. A reducer is not automatically global state.

```mermaid
stateDiagram-v2
  [*] --> Editing
  Editing --> Saving: Submit valid intent
  Saving --> Saved: Server confirms
  Saving --> Editing: Confirmed rejection
  Saving --> Unknown: Timeout or disconnect
  Unknown --> Saved: Reconcile confirmed
  Unknown --> Editing: Reconcile not applied
```

Do not treat a timeout as proof that a write failed.

## 5. Feature store, selectors and persistence

```ts
import { create } from "zustand";
import { persist } from "zustand/middleware";

type GuestItem = { productId: string; quantity: number };
type CartStore = {
  items: GuestItem[];
  addItem: (id: string) => void;
  removeItem: (id: string) => void;
  clearCart: () => void;
};

const useCartStore = create<CartStore>()(
  persist(
    set => ({
      items: [],
      addItem: id => set(state => {
        const exists = state.items.find(x => x.productId === id);
        if (exists && exists.quantity >= 5) return state;
        return {
          items: exists
            ? state.items.map(x => x.productId === id
                ? { ...x, quantity: x.quantity + 1 }
                : x)
            : [...state.items, { productId: id, quantity: 1 }],
        };
      }),
      removeItem: id => set(s => ({ items: s.items.filter(x => x.productId !== id) })),
      clearCart: () => set({ items: [] }),
    }),
    { name: "guest-cart", partialize: state => ({ items: state.items }) },
  ),
);

const selectTotal = (state: CartStore) =>
  state.items.reduce((sum, item) => sum + item.quantity, 0);

// In a React component:
// const total = useCartStore(selectTotal);
```

Illustrative library snippet only. No dependency is installed in this handbook. Partial persistence keeps only required client data. Hydration restores saved values; avoid server/client markup mismatch in SSR and handle invalid or versioned storage. Do not persist secrets or assume stored values are authorized or current. Select minimal state; primitive selected values avoid unnecessary store-driven updates when unchanged. Parent renders or other subscriptions can still render a component.

## 6. Server state, keys, freshness and invalidation

```ts
const taskKey = (workspaceId: string, projectId: string, filters: {
  search: string; status: string; page: number;
}) => ["tasks", workspaceId, projectId, filters] as const;

// In a component:
// useQuery({
//   queryKey: taskKey(workspaceId, projectId, filters),
//   queryFn: ({ signal }) => fetchTasks({ workspaceId, projectId, filters, signal }),
// });
```

Include every input that changes the response and isolate user/tenant-specific entries (clear or scope cache when switching accounts). The query cache manages freshness and fetching. staleTime is how long fetched data is fresh; gcTime controls how long inactive entries are retained. Invalidation marks matching cached queries stale and typically refetches active queries; update or invalidate affected keys after mutations. Do not copy query responses into a separate global store by default.

URL state supports bookmarks, navigation and reload. Avoid storing sensitive values in URLs. Different request keys prevent one search response overwriting another key; cancellation helps avoid unnecessary work. When implementing manual fetching, also guard against late responses or use request versions.

## 7. Mutations, sync and unknown outcomes

| Strategy | Example | Trade-off |
| --- | --- | --- |
| Optimistic | Wishlist toggle or task move | Immediate feedback; snapshot/rollback and reconciliation required |
| Pessimistic | Payment confirmation or destructive access change | Avoid misleading success; slower visible result |

For optimistic task moves, cancel affected refetches or coordinate them, record previous state, show pending if needed, apply temporary change, reconcile authoritative version on success, roll back on confirmed rejection. On unknown result, refetch/reconcile rather than blindly reversing or repeating destructive actions. Concurrent optimistic edits need per-operation handling; a global rollback can undo a later success.

Guest cart merge: send validated product IDs/quantities, apply a defined additive or replace policy atomically on server, cap quantities and stock, make retries idempotent with an operation ID, return authoritative cart and warnings, clear guest cart only after confirmed merge. When authentication changes, avoid serving another user's cached state.

## 8. Interview answers

**Why not put everything in Zustand?** Ownership and lifecycle differ. Keep local state local; use URL for navigable values, query cache for server data, a shared client store for legitimate cross-route client state and selectors for derived values.

**What is a single source of truth?** One authoritative owner per distinct business fact, not a ban on intentional snapshots or cached copies.

**Why not optimistically confirm payment?** The server must verify and record payment. A timeout is unknown; query the attempt status with a safe identifier rather than charging again.

## 9. Manual verification — pending

- [ ] Make a state ownership matrix for the TaskSpace board and explain each decision.
- [ ] Implement controlled search, lifted state, URL commitment and derived Done count.
- [ ] Implement a tiny manual store with subscribe/getState/setState before comparing with a library.
- [ ] Simulate out-of-order search results, concurrent task changes and a timeout after successful save.
- [ ] Explain cache scoping when switching users and workspaces.

[Next: Data Modeling and Contracts](../04-data-modeling-and-contracts/notes.md)
