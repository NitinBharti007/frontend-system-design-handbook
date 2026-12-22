# 04 — Data Modeling and Contracts

**Status: Not started (fresh-start track).** Existing explanations are reference notes, not completed learning or practical evidence. [Progress](../../PROGRESS.md)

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

[Next: API and Networking Engineering](../05-api-and-networking/README.md)
