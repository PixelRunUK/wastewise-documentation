# API Integration

## Overview

The frontend talks to the backend and to GeoServer through a single,
shared Axios instance, configured once with request/response
interceptors, and consumed by a set of per-domain service modules in
`services/`.

Environment-specific values (API base URLs, GeoServer workspace) are
centralized in `environment/Environment.js`.


```mermaid
sequenceDiagram
    participant Component
    participant Service as services/*.js
    participant Axios as axiosInstance
    participant Redux as Redux store
    participant Backend
    participant GeoServer

    Component->>Service: call (e.g. getAllBusinessModel())
    Service->>Axios: GET/POST homeServerUrl + path

    Axios->>Redux: getState() → auth.user.access_token

    alt request targets GeoServer
        Axios->>GeoServer: request (Authorization header removed)
        GeoServer-->>Axios: response
    else request targets backend
        Axios->>Backend: request (Authorization: Bearer token)
        Backend-->>Axios: response

        alt response is 401
            Axios->>Redux: dispatch(logoutSuccess())
        end
    end

    Axios-->>Service: response or rejected promise
    Service-->>Component: response or rejected promise
```

## Environment Configuration

`environment/Environment.js` exports three values, all read from
Create React App environment variables:

| Value           | Source                      | Purpose                                                                                                 |
|-----------------|-----------------------------|---------------------------------------------------------------------------------------------------------|
| `homeServerUrl` | `REACT_APP_HOME_SERVER_URL` | The backend API's base URL                                                                              |
| `rooApiUrl`     | `REACT_APP_GEOSERVER_URL`   | The GeoServer base URL (the exported constant is named `rooApiUrl`, not `rootApiUrl` or `geoServerUrl`) |
| `workspaceName` | `REACT_APP_WORKSPACE_NAME`  | Matching the GeoServer workspace name (`wastewise`) already covered in the Report Generation page       |


`Interceptor.js` reads `process.env.REACT_APP_GEOSERVER_URL` directly
for its own URL check, rather than importing `rooApiUrl` from
`Environment.js`; both end up reading the same underlying environment
variable through two separate references.

## Axios Instance & Interceptors

`external-library/axios-interceptor/Interceptor.js` creates one shared
Axios instance (`axiosInstance`), exported and reused by every service
module.

**Request interceptor.** For every outgoing request, it reads the
Redux store directly (`store.getState()`) and pulls the access token
from `state.auth.user.access_token`. If the request URL targets
GeoServer, any `Authorization` header is explicitly deleted, so
GeoServer requests are never sent with the backend's bearer token. For
every other request, if a token is present, it is attached as
`Authorization: Bearer <token>`.

**Response interceptor.** On any response with a `401` status, it
dispatches `logoutSuccess()` directly against the Redux store, logging
the user out automatically. Other error cases are passed through via
`Promise.reject`, with commented-out `console.error` logging left in
place for the network-error and unknown-error branches.

## Service Modules

Each domain gets its own file in `services/`, a flat set of exported
async functions, each wrapping one `axiosInstance` call against an
endpoint under `homeServerUrl`. `LoginService.js` and
`analysisService.js` are representative of the pattern.

### Login Service

`services/LoginService.js` is minimal: `doLogin` posts to
`${homeServerUrl}/Login/Login`, `doRegistration` posts to
`${homeServerUrl}/Login/Register`. These paths line up directly with
`LoginController`'s `[Route("[controller]")]` routing and its
`Login`/`Register` actions, as covered on the Authentication page.

### Analysis Service

`services/analysisService.js` is the largest service module, covering
waste categories, business models, value-added products, truck
capacity, expected plant life, RRR objectives, calculations, and
report download, among others.
