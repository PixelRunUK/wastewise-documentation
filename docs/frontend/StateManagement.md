# State Management

The frontend runs two separate, parallel state systems side by side: a
Redux store for authentication, map/measurement UI state, and a
handful of cross-cutting values, and a React Context (`AppProvider`,
`data/context.tsx`) dedicated entirely to the analysis wizard's input
data. They are not connected to each other; a component that needs
both reads from Redux via `useSelector` and from the wizard context
via `useAppContext` separately.


```mermaid
flowchart TD
    subgraph Redux["Redux Store (store/store.js)"]
        Auth["auth<br/>(AuthReducer, session-persisted)"]
        Map["MapchangerSlice"]
        Measure1["MeasurmentchangerSlice"]
        Measure2["MeasurmentvalueSlice"]
        Layer["LayerChangerSlice"]
        Theme["ThemeChangeSlice"]
        Point["AddedPointSlice"]
        Suitability["SiteSuitablitySlice"]
        Country["SelectedCountrySlice"]
    end

    subgraph Context["Wizard Context (data/context.tsx)"]
        WizardState["AppState<br/>country / region / district / objective /<br/>waste category & type / business model(s) /<br/>focus areas / plant settings / plant location"]
    end

    Components["Components / Pages"]

    Components -->|"useSelector"| Redux
    Components -->|"useAppContext()"| Context

    Auth -.->|"isLoggedIn"| Router["AppRouter loaders"]

    style Auth fill:#d4edda,stroke:#4c9a5b
```


## Redux Store

### Store Composition & Persistence

`store/store.js` combines nine reducers under `combineReducers`:
`auth` (`AuthReducer`), `MapchangerSlice`, `MeasurmentchangerSlice`,
`MeasurmentvalueSlice`, `LayerChangerSlice`, `ThemeChangeSlice`,
`AddedPointSlice`, `SiteSuitablitySlice`, `SelectedCountrySlice`.

The whole store is wrapped with `redux-persist`, backed by **session
storage** (`redux-persist/lib/storage/session`), not local storage, so
persisted state survives a page reload but not closing the browser
tab. The persist configuration whitelists only the `auth` reducer:
`auth` is the only slice restored after a reload, while
map/measurement/layer/site-suitability/theme/point/country state
resets to its initial value on every page load.

`configureStore` is given `middleware: [thunk]` as a plain array
rather than through the `getDefaultMiddleware` callback
pattern. Passing an array this way replaces Redux Toolkit's default
middleware stack entirely, so `thunk` is the only middleware
active. Redux DevTools are enabled outside of production (`devTools:
process.env.NODE_ENV !== 'production'`).

### Slice Pattern

`MapchangerSlice`, `LayerChangerSlice`, and `SiteSuitablitySlice` all
follow the same minimal shape: a single-key initial state
(`analysisInfo`, `layerName`, `siteSuitablityDetails` respectively),
and a single reducer action that replaces the entire slice state with
a new object built from the action payload. This pattern repeats
across the other UI-oriented slices in `store/slice/` as well.

### Auth State

`auth` is not built with `createSlice`; it is a classic Redux reducer
(`authentication/AuthReducer.js`), switching on `LOGIN_SUCCESS` /
`LOGOUT_SUCCESS` action types from
`authentication/ActionTypes.js`. Its state is `{ isLoggedIn, user
}`. This is the exact value read by `AppRouter` as
`state.auth.isLoggedIn` to guard routes, as covered on the Routing
page, and it is the one piece of Redux state that survives a page
reload thanks to the persistence whitelist.

## React Context (Wizard State)

This will be also covered in [Wizard Data
Model](WizardDataModel.md).  
`AppProvider`, in `data/context.tsx`, manages the wizard's input data
through `useReducer`, entirely independent of Redux. Its state
(`AppState`) covers the full scenario being built up across the
wizard: country, region, district, objective, waste category, waste
type, selected business models, focus areas, plant settings, and
plant location.

The reducer initializes directly from persisted storage:
`useReducer(appReducer, loadFromStorage())`, rather than starting from
a blank `INITIAL_STATE` and loading asynchronously afterward. An
earlier version of that loading logic (an initial `INITIAL_STATE` plus
a `useEffect` dispatching `LOAD_STATE` after mount) is left in the
file as commented-out code. On every state change, a separate
`useEffect` calls `saveToStorage(state)`, persisting the wizard state
after each update. The storage mechanism itself
(`saveToStorage`/`loadFromStorage`) is covered in the Wizard Data
Model page.

Several actions implement cascading resets:

- choosing a country clears region, objective, waste category, waste
type, and selected business model(s);
- choosing a region clears district, objective, waste category, waste
type, and business model(s);
- choosing a waste category clears waste type and business
model(s).

This keeps the wizard from holding a stale selection lower in the
funnel once a higher-level choice changes.

`toggleBusinessModel` is typed to accept `model: string` in
`AppContextType`, but the corresponding reducer case compares `m.type
=== model.type` against the existing selections, treating `model` as
an object with a `type` field rather than as a plain string.

## Two State Systems Compared

|              | Redux                                                           | Wizard Context                                                                                 |
|--------------|-----------------------------------------------------------------|------------------------------------------------------------------------------------------------|
| Scope        | Auth, map/measurement UI, theme, selected country (map-related) | Full wizard scenario input                                                                     |
| Persistence  | Session storage, `auth` only                                    | Its own storage mechanism, entire state                                                        |
| Update style | Action creators via `dispatch`, mostly whole-slice replacement  | Typed setter functions (`setCountry`, `updatePlantSetting`, ...) calling `dispatch` internally |
| Consumed via | `useSelector`                                                   | `useAppContext()`                                                                              |
