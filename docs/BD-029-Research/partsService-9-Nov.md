# partsService.ts Research
#### Conducted by Tiffany-Jade Nel on 9 November 2026
#### Conducted on file partsService.ts

## Which functions are exported, and are they real (Prisma calls) or return hardcoded or mock data?

### Exported Funtions

- interface `ICreatePartPayload`
- interface `ICreatePartsRequestPayload`
- interface `ICreateSupplierResponsePayload`
- async function `getTenantCatalogParts()`
- async function `createCatalogPartEntry(data: ICreatePartPayload)`
- async function `getTenantPartsRequests(jobCardId: string)`
- async function `createPartsRequestDraft(input: ICreatePartsRequestPayload)`
- async function `addPartToCatalogAction(payload: ICreatePartPayload)`
- async function `createPartsRequestAction(payload: ICreatePartsRequestPayload)`

### Hardcoded Data

No hardcoding found. It is real database backed calls.

>const tenant = await requireTenantContext()

= The tenant pattern, and it returns an object with `tenant.tenantId`. Search function copies this.

>const tenant = await requireTenantContext();
  const [newPart] = await db

`createCatalogPartEntry` really inserts into the DB.

>const tenant = await requireTenantContext()

>const tenant = await requireTenantContext()

>const jobCard = await db.query.jobCards.findFirst({
    where: and(
      eq(jobCards.id, input.jobCardId),
      eq(jobCards.tenantId, tenant.tenantId)
    )

= The tenant-scoped query pattern: always `and(eq(table.tenantId, tenant.tenantId), ...)`.

>for (const item of input.items) {
    const qty = Number(item.quantity);
    if (isNaN(qty) || qty <= 0) {
      throw new Error('Invalid quantity');
    }

= Hand-written validation, so the service doesn't use Zod today. Zod for search input would be new here, though the guide links to it. Check whether Zod is used elsewhere before adopting it.
    
>const [partsRequest] = await tx

>const itemValues = input.items.map((item) => ({
      notes: item.notes,
      partName: String(item.partId),
      partNumber: String(item.partId),
      partsRequestId: partsRequest.id,
      quantity: String(item.quantity),
      tenantId: tenant.tenantId,
    }));

>const item = await createCatalogPartEntry(payload)

>const requestDraft = await createPartsRequestDraft(payload);

## Is there already a search or list function? What are its parameters?

No search filter exists in partsService. `getTenantCatalogParts()` takes no arguments, and nothing found does text matching or pagination yet.

`createPartsRequestDraft` doesn't resolve catalogue details. It builds request items with `partName: String(item.partId)` and `partNumber: String(item.partId)`, so the part's name and number are both just the ID string, and quantity is stored as a string. Whether this is deliberate or a placeholder is for the lead to say. It's not necessarily BD-029's job to fix, but it's relevant: once search returns real parts, the request flow will need to carry real names and numbers.

### Searchable Fields

From `ICreatePartPayload`: `name`, `partNumber`, `sku`, `brand`, `category`, `description`, `costPrice`, `retailPrice`, `quantityOnHand`. This is the write shape, so confirm the actual columns (and id) in `@/db/schema/parts`.

## Where is the parts DTO or type defined?

### Typed Search DTO

None. The only output type is whatever `.select()` infers from parts.

## Does anything take a tenantId or session, or is it unscoped?

Good pattern: `requireTenantContext()` then `eq(parts.tenantId, tenant.tenantId)`, combined with `and(...)` for extra filters.

## Tests

None in this file.

## Most Important Finding

`getTenantCatalogParts()` calls `.select()` with no columns, so `costPrice` flows out with every row. `costPrice` is supplier-commercial data, and the guide says to keep that separate. Your search result type should be an explicit allow-list that leaves out `costPrice`. If the lead wants cost visible to some roles, that's a permissions decision to raise with them rather than something to decide yourselves.

---

# Drafted Search Fucntion
>import { and, asc, count, eq, ilike, or, type SQL } from 'drizzle-orm';

>export interface IPartsSearchQuery {
  q?: string;
  brand?: string;
  category?: string;
  page?: number;
  pageSize?: number;
}

>export interface IPartSearchItem {
  id: string;
  name: string;
  partNumber: string;
  sku: string | null;
  brand: string | null;
  category: string | null;
  description: string | null;
  retailPrice: string;
  quantityOnHand: string;
  source: 'manual';
  // costPrice deliberately omitted
}

>export interface IPartsSearchResult {
  items: IPartSearchItem[];
  total: number;
  page: number;
  pageSize: number;
}

>const MAX_PAGE_SIZE = 50;

>const escapeLike = (value: string) => value.replace(/[\\%_]/g, (c) => `\\${c}`);

>export async function searchTenantCatalogParts(
  query: IPartsSearchQuery
): Promise<IPartsSearchResult> {
  const tenant = await requireTenantContext();

  >const page = Math.max(1, Math.floor(query.page ?? 1));
  const pageSize = Math.min(MAX_PAGE_SIZE, Math.max(1, Math.floor(query.pageSize ?? 20)));

  >const conditions: SQL[] = [eq(parts.tenantId, tenant.tenantId)];

  >const q = query.q?.trim().slice(0, 100);
  if (q) {
    const pattern = `%${escapeLike(q)}%`;
    const textMatch = or(
      ilike(parts.name, pattern),
      ilike(parts.partNumber, pattern),
      ilike(parts.sku, pattern)
    );
    if (textMatch) conditions.push(textMatch);
  }
  if (query.brand?.trim()) conditions.push(eq(parts.brand, query.brand.trim()));
  if (query.category?.trim()) conditions.push(eq(parts.category, query.category.trim()));

  >const where = and(...conditions);

  >const [rows, [totalRow]] = await Promise.all([
    db
      .select({
        id: parts.id,
        name: parts.name,
        partNumber: parts.partNumber,
        sku: parts.sku,
        brand: parts.brand,
        category: parts.category,
        description: parts.description,
        retailPrice: parts.retailPrice,
        quantityOnHand: parts.quantityOnHand,
      })
      .from(parts)
      .where(where)
      .orderBy(asc(parts.name), asc(parts.id)) // stable order so pages don't overlap
      .limit(pageSize)
      .offset((page - 1) * pageSize),
    db.select({ value: count() }).from(parts).where(where),
  ]);

  >return {
    items: rows.map((r) => ({ ...r, source: 'manual' as const })),
    total: totalRow?.value ?? 0,
    page,
    pageSize,
  };
}

## Design Choices Behind It

- Every filter is `and`-ed with the tenant condition, so a filter can never widen the scope.
- It clamps page and page size, and escapes `%` and `_` in the search text.
- The `orderBy` has a tiebreaker on `id`, which keeps pagination deterministic.
- If the repo already uses Zod, swap the manual clamping for a schema at the boundary. Check `package.json` first and follow what the codebase does.
- If this is exposed to the browser as a server action, it takes untrusted input, so validate there too. Don't add a new action or route without checking whether the lead has to approve it.