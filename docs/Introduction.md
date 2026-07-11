## Introduction & Overview

### Purpose of this Document

This document provides the technical reference for **WasteWise**, a decision-support web application for planning and evaluating waste-to-resource recovery projects. It is intended for developers, system administrators, and technical stakeholders who need to understand the application's architecture, infrastructure, and internal components in order to maintain, extend, or operate the system.

### Application Overview

WasteWise is a **Decision Support System (DSS)** that helps users assess the feasibility of waste treatment and resource recovery plants. Starting from user-defined inputs (location, waste streams, technology choices, and business parameters), the application performs spatial and quantitative analyses to support planning decisions, and produces a structured report summarizing the results.

At a high level, the application allows users to:

- Select a candidate site on an interactive map and run **site
  suitability analysis** using geospatial layers (e.g. land use, waste
  availability, etc).
- Configure a treatment/recovery scenario, including waste categories, treatment technologies, fuel and transport parameters, and scale of the plant.
- Run quantitative analyses covering:
  - **Resource recovery potential** (energy and nutrient recovery)
  - **Financial indicators** (e.g. NPV, IRR, payback period)
  - **Greenhouse gas impact**
  - **Feasibility index**, aggregating multiple criteria into an overall score
- Compare candidate **business models**, matched against the selected scenario and value-added products.
- Save, load, and manage analyses tied to individual user accounts.
- Generate a downloadable **PDF report** summarizing inputs, results, maps, and charts for a given analysis.
- Administer users and roles through a dedicated admin area.

The application is organized as a step-by-step workflow (Goal Setting, Plant Location, Plant Settings, Business Models, Results, and Save/Report), reflecting the typical process of evaluating a waste-to-resource project from initial concept to final report.

### Solution Architecture (Summary)


```mermaid
flowchart LR
    subgraph Internet["🌍 Internet"]
        Browser["User's Browser"]
        Frontend["React Frontend (SPA)<br/>runs in browser"]
        Browser --> Frontend
    end

    subgraph VM["Azure VM — 132.220.124.193"]
        IIS["IIS<br/>waste-wise.org"]
        Backend["ASP.NET Backend<br/>(WasteWise.Api)"]
        GeoServer["GeoServer<br/>listening on :8080"]
        Postgres[("PostgreSQL<br/>internal only")]

        IIS -->|reverse proxy| Backend
        IIS -->|"reverse proxy /geoserver"| GeoServer
        Backend -->|"local connection"| Postgres
    end

    Frontend -->|"HTTPS<br/>https://waste-wise.org"| IIS
    Frontend -->|"HTTPS<br/>https://waste-wise.org/geoserver"| IIS

    style Postgres fill:#f5f5f5,stroke:#999,stroke-dasharray: 4 3
```


WasteWise follows a classic **two-tier web application architecture**:

- **Backend**: an ASP.NET (Web API) application, `WasteWise.Api`, exposing a REST API that implements the business logic, calculations, data access, and PDF report generation.
- **Frontend**: a **React.js** single-page application (a mix of TypeScript/TSX and JSX components), providing the interactive UI, including a map-based interface, forms, dashboards, and charts.
- **Database**: **PostgreSQL**, used as the system of record for users, analyses, reference/lookup data (Waste Categories, Technologies, Fuels, Transport, Business Models, etc.), and calculation results.
- **GeoServer**: a dedicated **GeoServer** instance provides geospatial map layers (e.g. base maps, land use, elevation, suitability layers) consumed by the frontend's map component.

The backend and frontend are deployed and versioned in single project
and are designed to work together as a single application,
communicating over HTTPS via the backend's REST API.

### Deployment Environment

WasteWise is deployed on a single **Azure Virtual Machine**, which hosts all the core components of the system:

- **Web hosting**: both the backend API and the frontend static build are served through **IIS** (Internet Information Services) on the VM.
- **Database**: **PostgreSQL** is installed directly on the same VM and hosts the application's relational data.
- **Geospatial services**: **GeoServer** is installed on the same VM and serves the map layers used by the site suitability and mapping features.

This "all-in-one" deployment model means the application, database, and geospatial server currently share the same virtual machine, rather than being distributed across separate managed services.

> *Note: containerization artifacts (Dockerfile and docker-compose)
> are also present in the codebase. In the current version, though,
> Waste Wise is deployed as a non-containerized application*

### Intended Audience

This document is intended for:

- Developers who will maintain or extend the backend and/or frontend codebases.
- DevOps/infrastructure staff responsible for the Azure VM, IIS, PostgreSQL, and GeoServer setup.
- Technical leads who need an architectural understanding of the system without diving into the source code.
