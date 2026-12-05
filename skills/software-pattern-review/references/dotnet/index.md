# .NET

For new code and examples, prefer the latest stable release unless the project requires LTS or has another compatibility constraint. Check the [official .NET support table](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core). As of December 2026, that means .NET 11 (latest stable) and .NET 10 (latest LTS); .NET 8 is a legacy target. Review existing projects against their actual targets. Use newer language or framework features where they clarify the solution and are supported.

- [Dependency injection](dependency-injection.md) — composition root, service lifetimes, and keyed registrations.
- [MCP tool adapters](mcp-tool-adapters.md) — expose shared use cases through ASP.NET Core and MCP.
- [Azure remote MCP](azure-remote-mcp.md) — authentication, deployment and gateway streaming.
- [Thin HTTP APIs](thin-http-api.md) — bind, call a use case, and map to HTTP.
- [FluentValidation](fluentvalidation-request-validation.md) — run validation before a Minimal API handler.
- [Outbound HTTP clients](http-clients.md) — application ports, typed adapters, and `IHttpClientFactory`.
- [Plain C# mapping](object-mapping.md) — map at boundaries without AutoMapper or a new dependency.
- [C# result pattern](result-pattern.md) — use enum statuses and typed results for expected outcomes; handle them with branches or a switch expression.
- [Dapper persistence](dapper-persistence.md) — use parameterized SQL and map row DTOs without EF Core.

Related subjects: [architecture](../architecture/index.md), [domain modeling](../domain-modeling/index.md), and [MassTransit messaging](../messaging/masstransit/index.md).
