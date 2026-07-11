# Database Schema

## Overview

The WasteWise database is PostgreSQL, provisioned from `schema.sql`
(structure) and `data.sql` (seed data) in
`docs/db/production-db-dump`, as described in the [Backend
Overview](Overview.md) and the [Data Access Layer](DataAccess.md)
pages. The schema is not fully normalized around foreign keys: only
the tables that belong to the **Analysis domain** are linked by
relational constraints. The **reference/lookup tables** used by the
calculation engine (waste, technology, fuel, transport, MCDA data) are
standalone tables, matched to a scenario at query time by the
application code rather than by a database-level relationship.


```mermaid
erDiagram
    ANALYSES ||--|| ANALYSIS_INPUTS : "has (1:1)"
    ANALYSES ||--o{ ANALYSIS_RESULTS : "has (1:N, one per business model)"

    ANALYSES {
        uuid id PK
        text name
        uuid owner
        text input
        text results
    }

    ANALYSIS_INPUTS {
        uuid analysis_id FK
    }

    ANALYSIS_RESULTS {
        uuid analysis_id FK
    }

    USERS {
        uuid id PK
        text email
        text password
        text role
        boolean enabled
    }

    WASTE_CATEGORIES {
        int Id PK
        text Name
        text WasteType
        text BusinessModels
    }

    WASTE_DATA_NEW {
        text wasteid
        text wastecategory
        text wastetype
    }

    FUELS_DB {
        text id
        text type
        numeric emission
        numeric netcalorificvaluek
    }

    TRANSPORT_DB {
        text id
        text type
        numeric consumptionrate
        numeric carryingcapacity
    }

    TECHDB {
        text techid
        text techname
        numeric capex
        numeric opex
    }

    MCDMDB {
        text businessmodel
    }

    PROD_DB {
        text product
        text unit
    }

    VALUEADDEDPRODUCTS {
        int Id PK
        text Name
    }
```


Notice that the Reference/lookup tables:

- `waste_categories`
- `waste_data_new`
- `fuels_db`
- `transport_db`
- `techdb`
- `mcdmdb`
- `prod_db`
- `ValueAddedProducts`

are shown without relationships to `analyses` or to each other, since
none exist at the database level: matching is done in application
code. Values are always copied, not referenced.

## Analysis Domain Tables

`analyses` is the core table of the Analysis domain.

The schema also defines two related tables through foreign key
constraints, both referencing `analyses(id)` with `ON DELETE CASCADE`:

- `analysis_inputs`: a **1:1** relationship with `analyses`.
- `analysis_results`: a **1:N** relationship with `analyses`.

`users` holds application accounts: `id` (UUID, primary key), `email`, `password` (hashed), `role`, and `enabled` (boolean, defaults to `true`).

## Reference & Lookup Tables

These tables hold the data consumed by the Calculation Engine, and are
not linked to `analyses` or to each other by foreign keys. They are
matched programmatically instead.

| Table                | Description                                                                                                                                                                                                                                                                               |
|----------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `waste_categories`   | Waste classification, with an identity `Id`, `Name`, `WasteType`, and associated `BusinessModels`/`ValueAddedProduct`/`BusinessModelDescription` text fields                                                                                                                              |
| `waste_data_new`     | The most granular reference table, holding detailed physical/chemical waste characteristics per waste type (moisture content, carbon/hydrogen/oxygen/nitrogen/sulphur content, heating values, biogas/bio-oil yields, nutrient content, emission factors, and related conversion figures) |
| `fuels_db`           | Fuel type, emission factor, net calorific value, bulk density                                                                                                                                                                                                                             |
| `transport_db`       | Transport type, fuel consumption rate, carrying capacity                                                                                                                                                                                                                                  |
| `techdb`             | Treatment technology reference data: efficiency, electricity consumption, CAPEX/OPEX (both aggregate and broken down into land preparation, capital equipment, land, utilities, labour, maintenance, feedstock, and misc costs), land/water use, labour requirement                       |
| `mcdmdb`             | The MCDA reference scores consumed by the Feasibility Index calculation (technology, environment, people, health, institutions, and markets sub-scores), keyed by `businessmodel`                                                                                                         |
| `prod_db`            | Production reference values per product, by country (`ghana`, `vietnam` columns)                                                                                                                                                                                                          |
| `ValueAddedProducts` | The value-added product catalog, with `Id`, `Name`, and audit timestamps (`CreatedAt`/`UpdatedAt`) |

## Naming Conventions

Notice that in the current version Table and column naming is not
uniform across the schema.  Most reference tables use `snake_case`
table names with lowercase, unseparated column names
(e.g. `fuels_db.netcalorificvaluek`, `techdb.technologyefficiency`). A
smaller set of tables: `waste_categories` and `ValueAddedProducts`:
use quoted `PascalCase` identifiers instead (e.g. `"Id"`, `"Name"`,
`"WasteType"`). Both conventions are handled explicitly in code
through the `HasColumnName(...)` mapping shown in each entity's
`IEntityTypeConfiguration<T>`, so the inconsistency is contained at
the database boundary and does not leak into the application's C#
models.

This is because of the DataBase inherits from an old and way more
complex version. Overtime, the naming convention will be stabilized.
