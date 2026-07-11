# Wizard Data Model

## Overview

`data/types.ts`, `data/storage.ts`, and `data/useWizardTags.ts`
complete the wizard state system introduced on the [State Management
page](StateManagement): the shape of the data collected across the
wizard, how it is persisted to the browser, and a derived summary used
to show wizard progress.


```mermaid
flowchart TD
    Reducer["appReducer<br/>(data/context.tsx)"]
    State["AppState"]

    Reducer --> State
    State -->|"useEffect on every change"| SaveToStorage["saveToStorage"]

    SaveToStorage --> Blob["localStorage['wasteManagementApp']<br/>(full AppState JSON)"]
    SaveToStorage --> FlatKeys["localStorage['selectedCountry'], ['selectedRegion'], ...<br/>(individual keys, for mcdaResults)"]

    LoadFromStorage["loadFromStorage"] -->|"on AppProvider mount"| Reducer
    Blob -->|"merged onto INITIAL_STATE"| LoadFromStorage

    State --> UseWizardTags["useWizardTags()"]
    UseWizardTags --> Tags["TagState[]<br/>(wizard progress summary)"]

    style FlatKeys fill:#fff3cd,stroke:#c9a227
```


## AppState Shape

`AppState` (in `data/types.ts`) is the single object managed by the wizard context's reducer. It groups the wizard's fields into three parts:

| Part                                                                                     | Fields                                                                                                                                                                                                                                            | Description                                                                                              |
|------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|
| Flat selection fields                                                                    | `selectedCountry`, `selectedRegion`, `selectedDistrict`, `selectedObjective`, `selectedWasteCategory`, `selectedWasteType`, `selectedBusinessModel` (a single string), and `selectedBusinessModels` (a string array)                              | Matching the reducer cases already covered on the State Management page.                                 |
| `focusAreas: FocusAreas`                                                                 | Five numeric weights: `technology`, `people`, `environment`, `finance`, `institutionsAndMarket`                                                                                                                                                   | Corresponding to the RRR Objective weights consumed by the Feasibility Index calculation on the backend. |
| `plantSetting`                                                                           | PlantSettings`'s `wasteCollectionEfficiency`, `plantCapacityFactor`, `scaleOfPlant`, `operationalLife`, `truckCapacity`, `averageDistance`, and `selectedFuel` | Mirroring the plant configuration fields of `AnalysisInputModel` on the backend. |                                                                                                          |
| `plantLocation | PlantLocation`, a `{ coordinate: [number, number], name: string }` pair |                                                                                                                                                                                                                                                   |                                                                                                          |


## Persistence

`storage.ts` persists `AppState` to **`localStorage`**, under the key
`wasteManagementApp`, distinct from the Redux store's session-storage
persistence covered on the State Management page: the wizard's data
survives closing the browser entirely, not just a page reload.

`saveToStorage` writes the full `AppState` as a single JSON blob under
that key, and separately writes a handful of individual flat keys
(`selectedCountry`, `selectedRegion`, `selectedDistrict`,
`selectedObjective`, `selectedWasteCategory`, `selectedWasteType`,
`selectedBusinessModel`, `selectedBusinessModels`, `plantLocation`)
directly to `localStorage`, each under its own key. A comment in the
code marks this second write as being for the `mcdaResults` page's
compatibility, meaning some part of the wizard flow reads these values
from individual keys rather than from the single JSON blob.

`loadFromStorage` reads the JSON blob back and merges it onto
`INITIAL_STATE` (`{ ...INITIAL_STATE, ...parsedState }`), so any field
missing from a previously saved state falls back to its default rather
than being `undefined`. The function also leaves several `console.log`
debug statements in place, including a `"❌ NO DATA FOUND"` message
logged when nothing is found in storage.

`clearStorage` removes the main JSON blob and most of the individual
flat keys, but its removal list does not include `selectedDistrict`,
even though `saveToStorage` writes that key individually. Calling
`clearStorage` therefore leaves a stale `selectedDistrict` value in
`localStorage` after the rest of the wizard state has been cleared.

## Progress Tags

`useWizardTags` derives a `TagState[]` from the current wizard context
state, memoized with `useMemo` on `state`. It produces one tag per
wizard step: Country, Region, District, Goal, Category, Waste Type,
Value Added Product (from `selectedBusinessModel`), Business Models
(from `selectedBusinessModels`, showing a count rather than the values
themselves), and Location. Each tag's `checked` flag reflects whether
that piece of state has been filled in, making this hook a natural fit
for a progress indicator or step summary in the wizard UI. The
district's display value is run through a local `capitalize` helper
before being shown.

The hook imports `TagState` from `./types.tsx`, while the type itself
is defined in `types.ts`.
