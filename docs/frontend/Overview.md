# Frontend Overview

The frontend is a React single-page application, bootstrapped with
Create React App (`react-scripts`). 

The codebase mixes TypeScript (`.tsx`) and plain JavaScript (`.jsx`).


```mermaid
flowchart TD
    IndexJs["index.js"]
    StrictMode["React.StrictMode"]
    ReduxProvider["Provider (react-redux)<br/>store"]
    PersistGate["PersistGate<br/>(redux-persist)"]
    AppComp["App.tsx"]
    ThemeProvider["ThemeProvider<br/>(theming/ThemeContext)"]
    AppRouter["AppRouter"]
    Pages["pages/*<br/>(wizard steps)"]

    IndexJs --> StrictMode --> ReduxProvider
    ReduxProvider --> PersistGate
    ReduxProvider --> AppComp
    AppComp --> ThemeProvider --> AppRouter --> Pages

    style PersistGate fill:#f5f5f5,stroke:#999,stroke-dasharray: 4 3
```


## Technology Stack

| Component             | Description                                                                                                                                                                                                                                                                                                  |
|-----------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Core.**             | React 18.3, React Router 6 (`react-router-dom`) for client-side routing.                                                                                                                                                                                                                                     |
| **State management.** | Redux Toolkit (`@reduxjs/toolkit`) with `react-redux`, plus `redux-persist` for persisting store state (likely to local storage) across sessions, and `redux-thunk` for async action handling.                                                                                                               |
| **UI.**               | Material UI (`@mui/material`, `@mui/icons-material`, `@mui/lab`, `@mui/x-date-pickers`, `@mui/x-tree-view`) is the primary component library, alongside Bootstrap 5 CSS. Icons are drawn from three separate libraries at once: Font Awesome, `lucide-react`, and `react-icons`.                             |
| **Mapping.**          | OpenLayers (`ol`) is the mapping engine, with `proj4` for coordinate/projection transforms and `@turf/boolean-point-in-polygon` for spatial point-in-polygon checks, consistent with the site suitability features already noted in the Application Overview.                                                |
| **Charting.**         | Two charting libraries are present: `react-google-charts` and `recharts`.                                                                                                                                                                                                                                    |
| **Forms & input.**    | `react-hook-form` for form state and validation, `react-dropzone` for file uploads, `country-state-city` for location pickers (relevant to the plant location step of the wizard).                                                                                                                           |
| **PDF & export.**     | `@react-pdf/renderer` enables PDF generation directly in the browser, separate from the backend-generated PDF report already covered in the Report Generation page. `html-to-image` is available for exporting DOM content (e.g. charts) as images. **Notice**: this will be replaced with backend reporting |
| **HTTP.**             | `axios`, used through the interceptor covered in the API Integration page.                                                                                                                                                                                                                                   |
| **Utilities.**        | `es-toolkit` (a modern, smaller alternative to lodash) and `dayjs` for date handling.                                                                                                                                                                                                                        |
| **Testing.**          | Testing Library (`@testing-library/react`, `jest-dom`, `user-event`), the default CRA testing setup.                                                                                                                                                                                                         |
|                       |                                                                                                                                                                                                                                                                                                              |

## Local Development

`package.json` sets `"proxy": "https://localhost:7116"`, so during
local development (`npm start`), API requests made by the frontend dev
server are proxied to a locally running instance of the backend on
that port. Use the `backend/run.ps1` script to run the Backend.

## Application Root & Composition

`index.js` is the entry point. It wraps the application in Redux's
`Provider` (giving the whole tree access to the store) and renders
`App` inside `React.StrictMode`.

A `PersistGate` from `redux-persist` is also rendered here, but as a
sibling of `App` rather than as its parent: `App` is not nested inside
`PersistGate`'s children, so rendering of `App` is not currently gated
on the persisted Redux state finishing rehydration.

`App.tsx` wraps `AppRouter` in a `ThemeProvider` (from `theming/ThemeContext`), a custom React Context, separate from Redux, that will be covered in the State Management page.
