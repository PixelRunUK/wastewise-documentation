# Map and Spatial Features

## Overview

`external-library/ol-map/MapComponent.jsx` wraps an OpenLayers `Map`
instance directly (thet is no React-OpenLayers binding library), and
is the shared map surface used across the plant location, spatial
query, and site suitability parts of the application.

It reads several pieces of Redux state, receives point and selection
data through props, and exposes the created `Map` instance both
through a prop callback and as a global (`window.map`).


```mermaid
flowchart TD
    subgraph Redux
        LayerSlice["LayerChangerSlice.layerName"]
        CountrySlice["SelectedCountrySlice.selectedCountry"]
        PointSlice["AddedPointSlice.addedPointList"]
    end

    subgraph Props
        AllPoints["allPoints"]
        SelectedLocation["selectedLocation"]
        Callbacks["setMapInfo / setIsActivefeatureInfo /<br/>addNewPointToTheMap / setSelectedLocation"]
    end

    LayerSlice --> BaseMapChoice["Base map + LayerGroup"]
    CountrySlice --> InitialCenter["Initial center<br/>(Ghana / Vietnam / [0,0])"]

    subgraph MapComponent
        InitLoop["initializeMap<br/>(retries until #map has size)"]
        MapInstance["Map (module-level variable)"]
        LegendUrls["Legend URLs<br/>(GeoServer WMS GetLegendGraphic)"]
        PointLayers["Per-point VectorLayers"]
    end

    BaseMapChoice --> InitLoop
    InitialCenter --> InitLoop
    InitLoop --> MapInstance
    LayerSlice --> LegendUrls
    AllPoints --> PointLayers
    PointLayers --> MapInstance
    SelectedLocation -->|"fit + animate"| MapInstance

    MapInstance --> WindowMap["window.map"]
    MapInstance --> Callbacks

    style WindowMap fill:#f5f5f5,stroke:#999,stroke-dasharray: 4 3
```


## Component Responsibilities & Props

`MapComponent` takes `setMapInfo`, `setIsActivefeatureInfo`, `isActivefeatureInfo`, `addNewPointToTheMap`, `allPoints`, `selectedLocation`, and `setSelectedLocation` as props: the parent controls which points are shown, requests new points to be added, and drives "fly to" behavior by setting `selectedLocation`, while the map component reports its internal `Map` instance and feature-info activation state back up through the two `set*` callbacks.

From Redux, it reads `state.auth.user`,
`state.LayerChangerSlice.layerName` (the selected base map and layer
list), `state.SelectedCountrySlice.selectedCountry` (the country
driving initial framing), and `state.AddedPointSlice.addedPointList`.

The `Map` instance itself is held in a module-level variable (`var
map`, declared outside the component function) rather than in React
state, and is also attached to `window.map` once created, so other
code (event handlers, sibling components) can reach the live map
instance directly rather than through props or context.

## Map Initialization

Map creation is guarded by a retry loop: `initializeMap` checks for
the `#map` DOM container and its rendered width/height, and retries
every 100ms if the container isn't present yet or hasn't been given
real dimensions by the surrounding flex layout. Once the container is
ready, the `Map` is constructed with three fixed `TileLayer`s
(OpenStreetMap, ArcGIS World Topo, ArcGIS World Imagery), one of which
is set visible based on the currently selected base map; `ScaleLine`
and `MousePosition` controls are added, along with a `LayerGroup`
built from the currently selected layer list. After creation,
`map.updateSize()` is called on a short delay to correct for any
layout sizing that finished after the map was built.

The initialization effect re-runs whenever the selected country, base map, selected layer count, or point count changes, and disposes the previous `Map` instance on cleanup.

## Base Maps & Country Framing

The view is created in `EPSG:3857`, centered on a hardcoded coordinate
pair depending on the selected country: a fixed point for Vietnam, a
fixed point for Ghana, and `[0, 0]` for any other value. Only these
two countries are given a real initial center, consistent with the two
GeoServer country layers already covered on the Report Generation
page.

`proj4` is used to register `EPSG:32630` (UTM zone 30N) with
OpenLayers via `register(proj4)`, and the registered projection is
retrieved into a `projection` constant; the map's `View`, however, is
created directly with the literal `"EPSG:3857"` rather than this
constant.

## Layers & Legend

The selected layer list (from `LayerChangerSlice`) is added to the map
as a `LayerGroup`. Separately, for layers marked as `type ===
"raster"` (or named `ghanarain_vec` specifically), a legend image URL
is built for each one, pointing at GeoServer's WMS `GetLegendGraphic`
request (`${rooApiUrl}/wms?...`), using `workspaceName` and the
layer's original name. These URLs back a legend panel, toggled by
`showLedgend`, that displays each raster layer's legend image or a
warning message if no raster layer is currently selected.

## Points on the Map

`addAllVectorLayerTotheMap` renders each point in `allPoints`
(filtered to the currently selected country) as its own `VectorLayer`,
each with a single-feature `VectorSource`. Each point is styled with
an `Icon` loaded from a public CDN URL and a text label showing the
point's name.

`goToSelectedLocation` fits the view to the selected feature's extent
with a one-second animation, then clears the selection
(`setSelectedLocation(null)`) so the same location isn't re-triggered
on the next render.

## Measurement

A separate `Measurment` component is rendered inside a conditionally
shown panel (`hidden={!isMeasure}`), given the live `map` instance and
the `isMeasure` flag. Showing the measurement panel and showing the
legend panel are mutually exclusive: toggling one
(`handleMeasurement`, `showLedgend`) turns the other off.

## Other Details

`Ghana_Country` and `Vietnam_Country` are imported from
`utilities/layerStorage`, but the lines that would add them to the map
(`map.addLayer(Vietnam_Country)` / `map.addLayer(Ghana_Country)`) are
commented out.

`zoomIn`, `zoomOut`, `handleGotoHome`, and `newPointAdd` are defined
as handlers, along with MUI-based popover/tab styling
(`CustomPopover`, `StyledTabs`, `StyledTab`) and related state
(`anchorEl`, `value`), but none of these are referenced in the JSX
this component returns; the default OpenLayers zoom control is
explicitly disabled (`zoom: false`), and the `.button` class in
`MapComponent.css` suggests custom zoom/navigation buttons are meant
to use these handlers elsewhere. A commented-out block at the bottom
of the render output would have displayed the live zoom level and
mouse coordinates on screen; the underlying `zoomLevel` and
`mousePosition` state is still computed, just not currently shown.
