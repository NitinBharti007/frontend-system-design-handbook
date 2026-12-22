# 03 — State Management and Data Flow

**Status: Not started (fresh-start track).** Existing explanations are reference notes, not completed learning or practical evidence. [Progress](../../PROGRESS.md)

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

[Next: Data Modeling and Contracts](../04-data-modeling-and-contracts/README.md)
