## Backend Overview

The WasteWise's backend is an ASP.NET Web API application
(`WasteWise.Api`) that implements the business logic, data access, and
report generation for the platform. The backend and frontend live in
the **same repository**, versioned together alongside database
provisioning scripts and deployment scripts.

The backend follows a modular architecture: each business domain is
implemented as a self-contained module under the `Functionalities`
directory, with its own controller, entities, DTOs, and
repository. This keeps each domain independently understandable and
testable, while a shared composition root wires the modules together.

## Application Architecture

```mermaid
flowchart TD
    Frontend["React Frontend<br/>(HTTP requests)"]

    subgraph API["WasteWise.Api"]
        direction TB

        subgraph Entry["Entry Point & Routing"]
            Program["Program.cs / Startup.cs"]
            Routes["Routes.cs"]
        end

        subgraph CrossCutting["Cross-Cutting Concerns"]
            Composition["CompositionRoot.cs<br/>(DI)"]
            IoC["IoC<br/>Authorization.cs / ValidationFilter.cs"]
            Logging["Logging.cs<br/>Serilog → Console + File"]
            Settings["Configuration/Settings.cs"]
        end

        subgraph Controllers["Controllers (per module)"]
            AnalysisCtrl["Analysis"]
            LoginCtrl["Login"]
            AdminCtrl["Admin"]
            BusinessCtrl["BusinessModel"]
            OtherCtrl["... other modules"]
        end

        subgraph Services["Business Logic / Calculation Engines"]
            AnalysisService["AnalysisService.cs"]
            Financial["FinancialIndicators"]
            Feasibility["FeasibilityIndex"]
            Resource["ResourceRecoveryPotential"]
            GHG["GreenHouseGases"]
            LoginService["LoginService.cs"]
        end

        subgraph Reporting["Report Generation"]
            ReportOrchestrator["Reporting/Report.cs"]
            ReportComposer["Report/*<br/>Composers, Diagrams, PDF"]
        end

        subgraph DataAccess["Data Access Layer"]
            Repositories["Per-module Repositories<br/>(FuelsDbRepository, TechDbRepository, ...)"]
            DbContext["DssDbContext.cs<br/>(EF Core + Npgsql)"]
        end

        FileSeed["FileSeed<br/>(Excel_data/*.xlsx)"]
    end

    Postgres[("PostgreSQL")]

    Frontend --> Routes
    Program --> Routes
    Routes --> Controllers

    Controllers --> Services
    Controllers --> Reporting
    AnalysisService --> Financial
    AnalysisService --> Feasibility
    AnalysisService --> Resource
    AnalysisService --> GHG

    Services --> Repositories
    Reporting --> Repositories
    FileSeed --> Repositories
    Repositories --> DbContext
    DbContext --> Postgres

    Composition -.-> Controllers
    Composition -.-> Services
    Composition -.-> Repositories
    IoC -.-> Controllers
    Logging -.-> Controllers
    Logging -.-> Services
    Settings -.-> DbContext

    style Postgres fill:#f5f5f5,stroke:#999,stroke-dasharray: 4 3
    style CrossCutting fill:#fafafa,stroke:#ccc
```

The application's entry points are `Program.cs` and `Startup.cs`, which configure the ASP.NET pipeline, middleware, and routing. Routing is centralized in `Routes.cs`.

Dependency injection is configured in `CompositionRoot.cs`, which registers services, repositories, and other dependencies used across the application. Supporting configuration for authorization and request validation lives in the `IoC` directory (`Authorization.cs`, `ValidationFilter.cs`), applied as cross-cutting concerns across API endpoints rather than duplicated inside individual modules.

Application settings are defined in `Configuration/Settings.cs` and bound from `appsettings.json`. This includes the PostgreSQL connection string, GeoServer configuration, and other environment-specific values.

Data flows through the system in a layered fashion: repositories handle persistence, service classes implement business logic and calculations, and controllers expose that functionality through the API.

## Core Functionality Areas

| Area                                            | Description                                                                                                                                                                                                                                                                                                                                                                            |
|-------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Analysis Engine                                 | The Analysis module is the core of WasteWise. `AnalysisService.cs` (implementing `IAnalysisService.cs`) orchestrates the full analysis pipeline, coordinating the calculation types below and assembling their results into `AnalysisResult`. Input is captured through `AnalysisInputModel.cs` / `AnalysisInputDto.cs`, and output is exposed through DTOs in the `Output` directory. |
| Financial Indicators                            | The `FinancialIndicators` module calculates financial metrics for a given scenario, including Internal Rate of Return (IRR), payback period, and multi-year financial projections. Calculations are implemented in `FinancialIndicatorsCalculator.cs` and `FinancialProjection.cs`, supported by `DecimalMath.cs` for precision-sensitive arithmetic.                                  |
| Feasibility Index                               | The `FeasibilityIndex` module aggregates multiple analysis outputs into a single feasibility score, using selectors defined in `IndexSelectors.cs` to combine values from the other calculation domains.                                                                                                                                                                               |
| Resource Recovery & Greenhouse Gas Calculations | The `ResourceRecoveryPotential` module calculates recoverable energy and nutrients from waste streams (`Energy.cs`, `Nutrients.cs`, `Potential.cs`, `Conversions.cs`). The `GreenHouseGases` module calculates the greenhouse gas impact of a given scenario.                                                                                                                          |
| Business Model Management                       | The `BusinessModel` module defines business model entities and types, used to match a given analysis scenario against viable business models and value-added products (`ValueAddedProduct` module).                                                                                                                                                                                    |
| Reference Data Modules                          | A set of modules manage the reference and lookup data that feeds the calculation engine                                                                                                                                                                                                                                                                                                |

The Reference Data Modules are:

| Reference Data Module | Description                                                                               |
|-----------------------|-------------------------------------------------------------------------------------------|
| `Fuel`                | fuel types and properties                                                                 |
| `TransportDb`         | transport and logistics parameters, including truck carrying capacity                     |
| `WasteCategories`     | waste stream classification                                                               |
| `ValueAddedProduct`   | by-products tracked per business model                                                    |
| `McdmDb`              | Multi-Criteria Decision Analysis (MCDA) reference data, used for site suitability scoring |
| `ProdDb`              | production-related reference data                                                         |
| `TechDb`              | treatment technology and equipment data                                                   |
| `WasteDataNew`        | core waste stream data                                                                    |

Reference data for these modules is seeded from Excel workbooks stored
in `Excel_data/` (e.g. `BusinessModels.xlsx`, `EnergyTech.xlsx`,
`Fuel.xlsx`, `Transport.xlsx`, `MCDA_Datas.xlsx`, `Revenue.xlsx`,
`staff.xlsx`), loaded through the `FileSeed` module.

## Data Access & Entity Framework

WasteWise uses **Entity Framework Core** with the **Npgsql** provider
to access PostgreSQL. `DssDbContext.cs`, in the `Models` directory, is
the application's `DbContext`.

The database is **code-first, without EF Core Migrations**. Schema
changes are not applied through migration files; instead, the database
is provisioned from SQL scripts. `docs/db/production-db-dump` contains
`schema.sql` and `data.sql`, which together generate the database:
both for local development and for production deployment. These
scripts are versioned in the same repository as the backend and
frontend code.

Entity configuration is defined per module using EF Core's fluent API,
in dedicated configuration classes colocated with each module's entity
(e.g. `BusinessModelEntityTypeConfiguaration.cs`,
`WasteCategoryConfiguration.cs`, `ValueAddedProductConfiguration.cs`,
`McdmDbEntityConfiguration.cs`, `TechDbConfiguration.cs`). Data access
on top of `DssDbContext` is encapsulated in per-module repository
classes (e.g. `FuelsDbRepository.cs`, `TransportDbRepository.cs`,
`TechDbRepository.cs`), which expose the operations required by their
corresponding service or controller.

## Logging

Logging is implemented with **Serilog**, configured in
`Logging.cs`. Two sinks are enabled:

- **Console**: for real-time output during local development and for
  capture by the hosting environment
- **File**: for persisted logs on disk on the hosting VM

## Report Generation System

The reporting system produces a PDF report for a completed analysis.
It composes the report's content and produces the PDF. This includes
diagram generation (`Diagrams.cs`, `GenerateDiagrams.cs`), map
rendering (`OsmMapRenderer.cs`), and section composition for specific
report pages (`Pages/FrontPageComposer.cs`, `Pages/IntroComposer.cs`,
`Pages/Part1Composer.cs`, and the `Pages/EnergyRecovery` composers for
the energy recovery section).

Layout building blocks (`Section.cs`, `Table.cs`, `Components.cs`,
`Fonts.cs`, `CustomColors.cs`, `DiagramColors.cs`) are shared across
the report's pages to keep the generated PDF visually consistent.

## Supporting Functionality

| Functionality                        | Description                                                                                                                                                                                                                                                                       |
|--------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|                                      |                                                                                                                                                                                                                                                                                   |
| **Authentication and Authorization** | User authentication is handled by the `Login` module (`LoginController.cs`, `LoginService.cs`), with user/role data modeled through `UserTypeConfiguration.cs`, `UserEntity.cs`, `Role.cs`, and `UserRoleMap.cs`. Authorization rules are applied through `IoC/Authorization.cs`. |
| **Admin**                            | The `Admin` module (`AdminController.cs`) exposes user management functionality on top of the authentication layer.                                                                                                                                                               |
| **File Handling**                    | The `CSVDownload` module exports data as CSV. The `FileSeed` module imports reference data from the Excel workbooks described above.                                                                                                                                              |
| **Health Check**                     | The `HealthCheck` module exposes an endpoint reporting the operational status of the API, used for monitoring and deployment checks.                                                                                                                                              |

## Deployment and Configuration Notes

The repository includes Docker configuration (`Dockerfile`,
`docker-compose.yml`) for containerized deployment. This path is not
currently used in production: the backend is deployed to IIS on the
Azure VM described in the application overview.

`build.ps1` and `run.ps1` provide PowerShell scripts for building and
running the backend locally, and `Directory.Build.props` centralizes
shared MSBuild settings across the solution's projects.

## Testing Approach

The backend has a dedicated test project, `WasteWise.Api.Test`,
structured to mirror the production codebase. Test coverage includes
unit tests for the calculation engines (financial indicators,
feasibility index, conversions), API/controller-level tests for the
Analysis, Loading, and Saving flows, report generation tests, and
smoke tests that can run against both a local and a remote
environment.

## Detail Pages

- [Analysis Engine and Calculation Modules](AnalysisEngine.md):  Financial Indicators, Feasibility Index, Resource Recovery & GHG Calculations
- [Data Access Layer](DataAccess.md)
- [Database Schema](DbSchema.md)
- [Authentication, Authorization, and User Management](Authentication.md)
- [Report Generation Pipeline](Report.md)
- [Testing Strategy](Testing.md)
