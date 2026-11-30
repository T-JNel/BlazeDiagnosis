# types.ts, mock.ts, and manualCatalog.ts Research
#### Conducted by Tiffany-Jade Nel on 11 November 2026
#### Conducted on files types.ts, implementations/mock.ts, implementations/manualCatalog.ts

|Finding|Evidence|
|---|---|
|Providers can't do catalogue search.|The interface only has `lookupByPartNumber` (exact) and an optional `searchByVehicle(make, model, year)`. There's no text query, brand/category filter or pagination.|
|The mock invents data for every input.|`MockPartsFitmentProvider.lookupByPartNumber` returns `success: true` with fabricated Toyota and Honda vehicles for any part number. `searchByVehicle` returns a made-up part, `MOCK-1234`.|
|The mock is always registered, and in my environment it's the only provider.|It's pushed unconditionally. With no `SA_PARTS_FITMENT_API_KEY` and `MANUAL_PARTS_CATALOG_ENABLED` unset, `lookupPartNumber` always succeeds with mock data.|
|The manual provider is a stub.|It always returns `success: false` (`MANUAL_CATALOG_NOT_CONFIGURED`/`NOT_IMPLEMENTED`), reads no database, and uses no tenant. This resolves my earlier tenant-leak concern: it can't leak anything because it does nothing. It also means the real manual catalogue is the local `parts` table, reached through `partsService`, not this provider.|
|No confidence field.|`PartsFitmentResult` has `success`, `data`, `error`, `source` and `cached`. "*Uncertain fitment*" has to be derived by you, from missing vehicle context, from `source`, and from the `notes` strings ("**Generic fitment*", "*Fallback match*").|
|The registry doesn't catch exceptions.|The loop only handles `success: false`. If a real provider throws (network error), `lookupPartNumber` throws and doesn't fall through to the next provider. The wrapper needs a try/catch.|

## Finding for the lead

The verification scenario says "*unavailable provider and empty response do not invent product matches*", and the current registry breaks that by design: any outage, or simply no API key, ends in the mock returning invented fitment. It's latent today because nothing calls `lookupPartNumber`, but BD-029 would be the first caller.

## Design that fits the contracts

>// features/parts/services/fitmentView.ts
import type { PartsFitmentResult } from '@/lib/providers/parts/types';

>export interface IVehicleContext {
  make: string;
  model: string;
  year: number;
}

>export type PartFitmentView =
  | { status: 'unavailable'; message: string }
  | { status: 'uncertain'; source: string; message: string; vehicleCount: number }
  | { status: 'confirmed'; source: string; message: string };

>// Sources that are placeholders, never real fitment data
const PLACEHOLDER_SOURCES = new Set(['mock']);

>const UNAVAILABLE_MESSAGE =
  'Fitment information is unavailable right now. Nothing has been assumed.';

>export function toFitmentView(
  result: PartsFitmentResult | null,
  vehicle?: IVehicleContext,
): PartFitmentView {
  if (!result || !result.success || !result.data) {
    return { status: 'unavailable', message: UNAVAILABLE_MESSAGE };
  }
  if (PLACEHOLDER_SOURCES.has(result.source)) {
    return {
      status: 'unavailable',
      message: 'Only development placeholder data is available. No fitment is claimed.',
    };
  }

  >const listed = result.data.compatibleVehicles;

  >if (!vehicle) {
    return {
      status: 'uncertain',
      source: result.source,
      vehicleCount: listed.length,
      message: 'Fitment is not confirmed. Choose a vehicle to check it against the provider list.',
    };
  }

  >const norm = (s: string) => s.trim().toLowerCase();
  const match = listed.some(
    (v) =>
      norm(v.make) === norm(vehicle.make) &&
      norm(v.model) === norm(vehicle.model) &&
      v.year === vehicle.year,
  );

  >return match
    ? { status: 'confirmed', source: result.source, message: 'Listed as compatible by the provider.' }
    : {
        status: 'uncertain',
        source: result.source,
        vehicleCount: listed.length,
        message: 'This vehicle is not in the provider’s compatibility list, so fit is not confirmed.',
      };
}

>// in partsService.ts (or a sibling file), additive
import { lookupPartNumber } from '@/lib/providers/parts/registry';

>export async function getPartFitment(partNumber: string, vehicle?: IVehicleContext) {
  await requireTenantContext(); // same auth gate as the other functions

  >const trimmed = partNumber.trim().slice(0, 100);
  if (!trimmed) return toFitmentView(null);

  >try {
    return toFitmentView(await lookupPartNumber(trimmed), vehicle);
  } catch {
    return toFitmentView(null); // provider threw: report unavailable, invent nothing
  }
}

## Desing notes:

- "*Confirmed*" requires a vehicle to compare against. Without one, the honest state is `uncertain`, which satisfies the guide's "never claim a weak fitment match is certain".
- Provider `description` and notes come from an external system. Not to be rendered as HTML, and if they are being shown, plain text only. That's the "*sanitise result display*" requirement.
- Whether BD-029 includes a vehicle picker isn't clear from the guide. If not, fitment will always show as uncertain, which is acceptable and honest. 

## Questions for the lead

1. Should the mock provider be registered only in development and test?
2. Does BD-029 include a vehicle selector, or is fitment shown as uncertain until one exists?
3. Should search exclude `status !== 'active'` parts?
4. Is a distinct brands and categories lookup for filter dropdowns acceptable as an additive function?

