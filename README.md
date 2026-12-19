# REST API with ASP.NET Core 10

A hands-on backend engineering project that implements a REST API for people and books, with authentication, relational persistence, API documentation, and automated tests.

**Status:** technical portfolio project; not intended for production deployment.

## Technology stack

| Area | Technologies |
| --- | --- |
| Runtime | C#, .NET 10, ASP.NET Core Web API |
| Persistence | SQL Server, EF Core, Microsoft.Data.SqlClient, Evolve SQL migrations |
| API | REST, versioned routes, JSON/XML content negotiation, OpenAPI, Swagger, Scalar |
| Authentication | JWT Bearer, custom login/token services |
| Mapping & logging | Mapster, Serilog |
| Testing | xUnit, Moq, FluentAssertions, ASP.NET Core MVC Testing, Testcontainers for SQL Server, Coverlet |

## Architecture

```text
HTTP request
    -> ASP.NET Core controller (Auth / Person / Book)
    -> service (business logic / DTO mapping)
    -> repository / EF Core
    -> SQL Server

Cross-cutting services: authentication, CORS, OpenAPI, logging, migrations
```

The application uses dependency injection and separates controllers, services, repositories, models and DTOs. Evolve manages versioned SQL migration scripts. The Book controller demonstrates JWT-protected CRUD operations and an explicit v1 route.

## Repository layout

```text
api-rest-with-aspnet-10/
    Auth/                Authentication contracts and tools
    Configurations/      Database, JWT, CORS, API and other registrations
    Context/             Database context
    Controllers/         Auth, Person and Book endpoints
    Data/                DTOs and mapping
    Models/              Entities
    Repositories/        Data access
    Services/            Business logic
    db/                  Migration and dataset SQL scripts
    Program.cs           Application composition
api-rest-with-aspnet-10-tests/
    UnitTests/
    IntegrationTests/
```

## Run locally

Prerequisites: .NET 10 SDK, a local or disposable SQL Server instance, and Docker for the SQL Server integration tests.

1. Clone this repository and open the root directory.
2. Configure a disposable development database and JWT settings. The application reads the `ConnectionStrings:DefaultConnection` and `TokenConfigurations` sections. Use environment variables or a local configuration override for secrets (never commit real credentials).
3. Restore and run the application:

```bash
dotnet restore api-rest-with-aspnet-10/api-rest-with-aspnet-10.csproj
dotnet run --project api-rest-with-aspnet-10/api-rest-with-aspnet-10.csproj
```

Use the configured development URL and the OpenAPI/Swagger or Scalar UI to explore the current endpoints. Generate a token through the authentication endpoint before calling protected routes. The exact settings and request schemas are defined in `Configurations/` and `Controllers/`.

### Tests

```bash
dotnet test api-rest-with-aspnet-10-tests/api-rest-with-aspnet-10-tests.csproj
```

The test project includes unit and integration test folders, SQL Server Testcontainers, migration/dataset resources, mocking and coverage tooling. Docker must be running for container-based tests.

## Engineering notes

- This project is a learning environment, not a hardened authentication implementation.
- Use development-only credentials and sample data. Review authentication and authorization before any deployment.
- A project-file reference to a machine-local SQL dataset may need to be corrected for clean-machine portability.
- Build/test commands are documented from the repository structure; a clean build and test run should be performed before release.

## Author

Kelvim Rodrigues — Software Engineer | Backend .NET  
[Portfolio](https://kelvimrodrigues.vercel.app/en) · [LinkedIn](https://www.linkedin.com/in/kelvim-rodrigues-dev/) · [Português](https://kelvimrodrigues.vercel.app/pt-br)
