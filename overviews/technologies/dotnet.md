# .NET

For new code and examples, prefer the latest stable release unless the project requires LTS or has another compatibility constraint. Check the [official .NET support table](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core). As of December 2026, that means .NET 11 (latest stable) and .NET 10 (latest LTS); .NET 8 is a legacy target. Review existing projects against their actual targets. Use newer language or framework features where they clarify the solution and are supported.

- [Dependency injection](dotnet-dependency-injection.md) — composition root, service lifetimes, and keyed registrations.
- [Outbound HTTP clients](../../references/dotnet-http-clients.md) — application ports, typed adapters, and `IHttpClientFactory`.
- [ASP.NET Core](aspnet-core.md) — HTTP endpoints and request validation.
- [Dapper persistence](../../references/dapper-persistence.md) — use parameterized SQL and map row DTOs without EF Core.

Related: [C#](../languages/csharp.md), [architecture](../areas/architecture.md), [domain modeling](../areas/domain-modeling.md), and [MassTransit](masstransit.md).
