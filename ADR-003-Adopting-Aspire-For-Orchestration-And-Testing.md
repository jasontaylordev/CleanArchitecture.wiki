## Title
ADR 003: Adopting Aspire for Orchestration and Testing

## Status
Accepted

## Context

Before Aspire, the template had no built-in solution for orchestrating the full application stack. Running `Application.FunctionalTests` required a database server to be installed and a connection string manually configured. Running `Web.AcceptanceTests` required the developer to manually launch the database, the backend, and the frontend dev server before tests could run. The template also provided no opinionated baseline for observability, service discovery, or HTTP resilience — these were left as exercises for the user.

## Decision

[Aspire](https://aspire.dev) is now included by default in all solution variants. It serves as the orchestration layer for both local development and testing.

Two orchestration projects are included:

- **`AppHost`**: orchestrates the full stack (Web API, database, frontend) for local development and acceptance testing.
- **`TestAppHost`**: a lightweight counterpart that orchestrates only the database, used by `Application.FunctionalTests`.

## Consequences

### Application.FunctionalTests

`TestAppHost` is started programmatically via `DistributedApplicationTestingBuilder`. It spins up only the database service, waits for it to report healthy, and provides its dynamically assigned connection string to the `WebApplicationFactory`. Respawn resets the database to a clean state between each test. No database server installation, no manual connection string configuration — `dotnet test` is all that is needed.

### Web.AcceptanceTests

The full `AppHost` is started programmatically. It spins up the Web API, database, and frontend, and waits for all services to report healthy. Playwright is pointed at the dynamically assigned frontend URL via `App.GetEndpoint(Services.WebFrontend)` — no hardcoded ports. What previously required manually launching three separate processes is now a single `dotnet test` invocation.

### Development experience

Beyond testing, Aspire provides meaningful benefits out of the box via the `ServiceDefaults` project:

- **Aspire Dashboard**: a built-in UI showing all running services, logs, traces, and metrics
- **OpenTelemetry**: distributed tracing, metrics, and structured logging configured automatically
- **Service discovery**: services reference each other by name, not hardcoded URLs or ports
- **Smart defaults**: HTTP resilience (retry, circuit breaker, timeout) and health check endpoints (`/health`, `/alive`) auto-configured on all services

### Docker requirement

Docker (or Podman) is required for the **PostgreSQL and SQL Server** variants, as these run as containers. Docker is **not** required for the SQLite variant (the default), which is file-based.

For those who need to use PostgreSQL or SQL Server without Docker (e.g. pointing at an externally managed server), the container resource in `AppHost` and `TestAppHost` can be replaced with a connection string reference:

```csharp
var database = builder.AddConnectionString("CleanArchitectureDb",
    environmentVariableName: "ConnectionStrings__CleanArchitectureDb");

var web = builder.AddProject<Projects.Web>(Services.WebApi)
    .WithReference(database);
```

This preserves Aspire for orchestration and observability while removing the Docker dependency entirely.

## Rationale

The value delivered by Aspire — zero-friction test setup, a production-ready observability foundation, and a consistent local development experience across all solution variants — justifies its inclusion as a default. It allows the overall template design to be simplified, and removes a significant category of "getting started" friction for new users.
