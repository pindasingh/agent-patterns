# Pattern library

Browse by subject, or start with the question closest to your task. Both routes lead to the same pattern pages. Each page names its pattern type and example stack.

## By subject

- [Architecture](architecture/index.md) — project and dependency structure.
- [Code design](code-design/index.md) — code smells, anti-patterns, and before-and-after refactorings.
- [Domain modeling](domain-modeling/index.md) — domain boundaries, language, and behavior.
- [.NET](dotnet/index.md) — dependency injection, HTTP, mapping, results, and SQL persistence.
- [Messaging](messaging/index.md) — MassTransit commands, events, and topology.

## By problem

| Question | Read |
| --- | --- |
| Which projects can reference each other? | [Clean architecture](architecture/clean-architecture.md) |
| Does a CRUD component need a Domain project? | [When to add a Domain project](domain-modeling/when-to-add-a-domain.md) |
| Where do HTTP DTOs, use cases, domain entities, and SQL rows belong in a component? | [Component boundaries](architecture/component-boundaries.md) |
| How can I drive a use case without HTTP, or replace an external dependency? | [Hexagonal architecture](architecture/hexagonal-architecture.md) |
| How can I recognize and refactor a code smell or anti-pattern? | [Code design symptom index](code-design/index.md) |
| Which SOLID principle addresses this design problem? | [SOLID index](code-design/solid/index.md) |
| How should I divide the business model and name its concepts? | [Domain-driven design](domain-modeling/domain-driven-design.md) |
| How do I stop services from changing entity state around business rules? | [Rich domain model](domain-modeling/rich-domain-model.md) |
| Where do I wire dependencies, and what lifetime fits? | [.NET dependency injection](dotnet/dependency-injection.md) |
| How can a web app and an MCP tool share a business operation? | [ASP.NET Core MCP tool adapters](dotnet/mcp-tool-adapters.md) |
| How do I expose an authenticated MCP server on Azure? | [Hosting remote MCP on Azure](dotnet/azure-remote-mcp.md) |
| How do I recover an uncertain provider write and notify the caller? | [Durable provider operations](messaging/durable-provider-operations.md) |
| What belongs in an ASP.NET Core endpoint? | [Thin HTTP APIs](dotnet/thin-http-api.md) |
| How do I run FluentValidation before a bound request reaches the handler? | [FluentValidation request validation](dotnet/fluentvalidation-request-validation.md) |
| Where should an outbound HTTP client live and how should I register it? | [.NET HTTP clients](dotnet/http-clients.md) |
| How do I map DTOs and application data without AutoMapper? | [Plain C# mapping](dotnet/object-mapping.md) |
| How should a caller handle validation failures, conflicts, or other expected outcomes without catching exceptions? | [C# result pattern](dotnet/result-pattern.md) |
| How do I store domain state with SQL without coupling the entity to the database? | [Dapper persistence](dotnet/dapper-persistence.md) |
| How do I route a command to one logical handler? | [MassTransit point-to-point commands](messaging/masstransit/point-to-point-commands.md) |
| How do multiple independent subscribers each get the same event? | [MassTransit publish/subscribe](messaging/masstransit/publish-subscribe.md) |
| Why did an endpoint receive messages outside its explicit subscriptions or bindings? | [MassTransit explicit consume topology](messaging/masstransit/explicit-consume-topology.md) |
