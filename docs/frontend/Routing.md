# Routing

Routing is handled by React Router 6's data router API
(`createBrowserRouter` / `RouterProvider`), configured in
`router/AppRouter.jsx`.

Authentication guarding is implemented through route `loader`
functions, which redirect before a route renders, rather than through
a separate wrapper/guard component.


```mermaid
flowchart TD
    Root["GlobalLayout<br/>(AuthHeader + Outlet)"]

    Root --> Start["/start<br/>guest-only"]
    Root --> GoalSetting["/goal-setting<br/>open"]
    Root --> Welcome["/welcome<br/>open"]
    Root --> BusinessModel["/business-model<br/>open"]
    Root --> PlantLocation["/plant-location<br/>open"]
    Root --> McdaResults["/mcda-results<br/>open"]
    Root --> TestComp["/testcomp<br/>open"]
    Root --> Login["/login<br/>guest-only"]
    Root --> Register["/register<br/>open"]
    Root --> Home["/<br/>protected<br/>element: Welcome"]

    Home --> Index["index<br/>protected<br/>element: Home"]
    Home --> Suitability["/suitability-analysis/:id<br/>protected"]
    Home --> SpatialQuery["spatial-query<br/>protected"]

    style Start fill:#fff3cd,stroke:#c9a227
    style Login fill:#fff3cd,stroke:#c9a227
    style Home fill:#d4edda,stroke:#4c9a5b
    style Index fill:#d4edda,stroke:#4c9a5b
    style Suitability fill:#d4edda,stroke:#4c9a5b
    style SpatialQuery fill:#d4edda,stroke:#4c9a5b
```



## Global Layout

Every route in the application is nested under a single top-level
route whose element is `GlobalLayout`, which renders `AuthHeader`
followed by an `Outlet`. This means the header is present on every
page, including `/start` and `/login`, since there is no separate
route branch that omits it.

## Authentication State in the Router

`AppRouter` reads `isLoggedIn` from Redux (`state.auth.isLoggedIn`)
via `useSelector`, then mirrors it into local component state through
`useEffect`. The `router` object itself is built by calling
`createBrowserRouter` directly in the component body (not wrapped in
`useMemo`), so it is reconstructed on every render, with each route's
`loader` closing over the current value of `isLoggedIn` at that
render.

## Guarded vs Open Routes

Route loaders fall into three groups:


| Group          | Details                                                                                                                                              |
|----------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Guest-only** | Redirects to `/` if already logged in: `/start`, `/login`                                                                                            |
| **Protected**  | Redirects to `/start` if not logged in: `/` and its nested children: the index route rendering `Home`, `/suitability-analysis/:id`, `spatial-query`. |
| **No guard**   | `/goal-setting`, `/welcome`, `/business-model`, `/plant-location`, `/mcda-results`, `/testcomp`, `/register`                                         |

Several steps of the analysis wizard (goal setting, business model,
plant location) are reachable without being logged in, unlike `Home`,
the suitability analysis view, and the spatial query view, which are
nested under the protected `/` route.

This will change in the future.

## Root Path & Nested Routes

The `/` route renders `Welcome` as its element, and defines three
nested children under it: an index route rendering `Home`,
`/suitability-analysis/:id` rendering `SuitabilityCalculation`, and
`spatial-query` rendering `SpatialQuery`. For these nested routes to
appear on screen, `welcome.tsx` needs to render an `<Outlet />` in its
own markup.

Separately, the `/welcome` path also renders the same `Welcome` component directly, outside of this nested structure.

## Code Splitting

`Login`, `Home`, `SpatialQuery`, and `TestComponentPage` are loaded
through `React.lazy`, each wrapped in its own `<Suspense>` with a
route-specific loading message. The remaining page components
(`Start`, `Welcome`, `GoalSetting`, `BusinessModel`, `PlantLocation`,
`MCDAResults`, `Register`, `SuitabilityCalculation`) are imported
eagerly at the top of the file.

## App-Level Providers

`AppRouter` wraps the entire `RouterProvider` in `AppProvider` (from
`data/context.tsx`), so the wizard context described in the Wizard
Data Model page is available to every route in the application, not
just the wizard pages themselves.
