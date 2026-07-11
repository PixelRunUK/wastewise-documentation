# Data Access Layer

## Overview

WasteWise accesses PostgreSQL through **Entity Framework Core**, using
the **Npgsql** provider. Data access follows a consistent pattern
across every module: a single shared `DbContext`, one
`IEntityTypeConfiguration<T>` per entity for mapping, and a thin
per-module repository that wraps the `DbContext` for that module's
needs. There are no EF Core Migrations in this codebase: the database
schema and seed data are provisioned from the SQL scripts described in
the Backend Overview (`docs/db/production-db-dump/schema.sql` and
`data.sql`), not from migration history.


```mermaid
flowchart TD
    AppSettings["appsettings.json<br/>connection string"]
    PasswordHasher["IPasswordHasher&lt;UserEntity&gt;"]

    subgraph Startup["Startup / Composition Root"]
        CreateContext["Database.CreateContext"]
    end

    AppSettings --> CreateContext
    PasswordHasher --> CreateContext

    subgraph Context["DssDbContext"]
        direction TB
        DbSets["DbSet&lt;T&gt; per entity<br/>(Analyses, TechDb, FuelsDb, McdmDb, Users, ...)"]
        OnModelCreating["OnModelCreating<br/>ApplyConfigurationsFromAssembly"]
        Seed["SeedDataAsync<br/>(default Admin user)"]
    end

    CreateContext --> Context

    subgraph Configs["Entity Type Configurations<br/>(one per module)"]
        AnalysisConfig["AnalysisConfiguration"]
        TechConfig["TechDbConfiguration"]
        OtherConfig["... other *Configuration classes"]
    end

    OnModelCreating --> Configs

    subgraph Repos["Per-module Repositories"]
        TechRepo["TechDbRepository"]
        OtherRepo["... other *Repository classes"]
    end

    Services["Business Logic / Services"]
    Controllers["Controllers"]

    Controllers --> Services --> Repos
    Repos --> DbSets

    Postgres[("PostgreSQL")]
    Context --> Postgres

    SchemaSql["schema.sql / data.sql<br/>(docs/db/production-db-dump)"]
    SchemaSql -.->|"provisions schema<br/>(no EF Migrations)"| Postgres

    style Postgres fill:#f5f5f5,stroke:#999,stroke-dasharray: 4 3
    style SchemaSql fill:#f5f5f5,stroke:#999,stroke-dasharray: 4 3
```



## DbContext

`DssDbContext`, in `Models/DssDbContext.cs`, is the application's
 single `DbContext`. It exposes one `DbSet<T>` per entity used across
 the modules spanning both the Analysis domain and the
 reference/lookup data modules.

Entity mapping is not configured inline in `DssDbContext`. Instead,
`OnModelCreating` calls
`modelBuilder.ApplyConfigurationsFromAssembly(...)`, which discovers
and applies every `IEntityTypeConfiguration<T>` implementation in the
assembly automatically. This means each module owns its own entity
mapping, colocated with that module's code, rather than the
`DbContext` growing a central block of configuration for every entity.

`DssDbContext` also takes a dependency on
`IPasswordHasher<UserEntity>` (ASP.NET Core Identity's password
hasher), used exclusively for seeding the default admin user. This is
not used for authentication itself.

## Context Creation & Registration

`Database.CreateContext`, in `Database/Database.cs`, builds the
`DssDbContext`: it configures `DbContextOptionsBuilder` with
`UseNpgsql(...)`, using the PostgreSQL connection string from
`DatabaseConnectionString` (bound from `appsettings.json`, as
described in the Backend Overview), and constructs the context with
the injected password hasher. This is the single place where the
Npgsql provider is wired up: no other part of the codebase constructs
a `DssDbContext` directly.

## Entity Configuration Pattern

Every entity has a corresponding configuration class implementing
`IEntityTypeConfiguration<TEntity>`, using EF Core's fluent API to map
the entity explicitly to its table and
columns. `AnalysisConfiguration`, mapping `AnalysisEntity`, is
representative of the pattern used throughout the codebase:

```csharp
public class AnalysisConfiguration : IEntityTypeConfiguration<AnalysisEntity>
{
    void IEntityTypeConfiguration<AnalysisEntity>.Configure(EntityTypeBuilder<AnalysisEntity> builder)
    {
        builder.ToTable("analyses");
        builder.HasKey(e => e.Id);
        builder.Property(e => e.Id).HasColumnName("id");
        // ...
    }
}
```

Table and column names are set *explicitly* (snake_case, matching the
PostgreSQL convention) rather than relying on EF Core's default naming
conventions.

## Repository Pattern

Each module that needs data access exposes a small repository class
that takes `DssDbContext` as a constructor dependency and wraps the
specific queries that module needs. `TechDbRepository` is
representative:

```csharp
public class TechDbRepository(DssDbContext dbContext)
{
    public async Task<List<TechDbEntity>> ReadAll() => await dbContext.TechDb.ToListAsync();
}
```

Repositories in WasteWise are deliberately thin: most expose simple
read operations (e.g. `ReadAll`) directly against a `DbSet`, rather
than a generic repository abstraction shared across
entities.

Module-specific lookup logic, when needed, is added as extension
methods next to the repository rather than inside it:
e.g. `TechDbRepositoryExtensions.For(...)`, which finds the
`TechDbEntity` matching a given business model by name. This keeps the
repository itself focused on data access, and query/lookup convenience
logic separate from it.

Entities themselves are plain `record` types (e.g. `TechDbEntity`),
not EF Core-tracked mutable classes. This is consistent with the
immutable, functional style used across the calculation modules
covered in the Analysis Engine page.

## Seeding

`DssDbContext.SeedDataAsync` seeds a single default **Admin** user and
role on startup (`GetOrCreateRole`, `GetOrCreateUser`), hashing the
password through the injected `IPasswordHasher<UserEntity>`. This is
useful during setup.
