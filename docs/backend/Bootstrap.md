# Application Bootstrap and Dependency Wiring

## Startup Sequence

The application bootstrap process begins in `Program.cs` which reads application settings and initializes logging before calling the `Startup.App()` method. The `Startup.cs` file contains the core application configuration, building the WebApplication instance using the `Registration.Builder()` method and setting up middleware components such as authentication, authorization, and Swagger.

## Composition Root

The application's composition is handled in `CompositionRoot.cs`, which builds a `CompositionRoot` record containing all the necessary services and controllers for the API. The `Build()` method creates database context and repositories, then instantiates services like `AnalysisService` that depend on various repository implementations.

## Route Registration

Routes are defined in `Routes.cs` where the application groups endpoints by functionality (analysis, health-check, etc.) and applies appropriate authorization policies. The route definitions use the composition root's methods to map HTTP endpoints to their corresponding handlers.

## Dependency Injection Configuration

Dependency injection is configured in `IoC/Registration.cs`, which sets up:
- Database context with Entity Framework
- Repository implementations for different data sources (TechDb, McdmDb, WasteDataNew, etc.)
- Authentication using JWT Bearer tokens
- Authorization policies defined in `Authorization.cs`
- Validation filters for request model validation

The `ValidationFilter.cs` handles both action-level and endpoint-level validation, ensuring that invalid requests return appropriate 400 BadRequest responses with detailed error information.

## Authorization and Validation Setup

Authorization is configured in `IoC/Authorization.cs` where policies are defined for "AdminOnly" and "Users" roles. The `ValidationFilter.cs` provides comprehensive validation at both action and endpoint levels, ensuring that API requests conform to expected data structures and constraints.