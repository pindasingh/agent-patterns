# Patterns by problem

Start with the closest question, or [browse by subject](../patterns/index.md).

| Question | Read |
| --- | --- |
| Which projects can reference each other? | [Clean architecture](../patterns/architecture/clean-architecture.md) |
| How can I drive a use case without HTTP, or replace an external dependency? | [Hexagonal architecture](../patterns/architecture/hexagonal-architecture.md) |
| Where do HTTP DTOs, use cases, domain entities, and SQL rows belong in a component? | [Component boundaries](../patterns/components/component-boundaries.md) |
| Does a CRUD component need a Domain project? | [When to add a Domain project](../patterns/domain-modeling/when-to-add-a-domain.md) |
| How should I divide the business model and name its concepts? | [Domain-driven design](../patterns/domain-modeling/domain-driven-design.md) |
| How do I stop services from changing entity state around business rules? | [Rich domain model](../patterns/domain-modeling/rich-domain-model.md) |
| How can I recognize and refactor a code smell or anti-pattern? | [Code design symptom index](../patterns/code-design/index.md) |
| Which SOLID principle addresses this design problem? | [SOLID index](../patterns/code-design/solid/index.md) |
| Where do I wire dependencies, and what lifetime fits? | [.NET dependency injection](../patterns/dotnet/dependency-injection.md) |
| What belongs in an ASP.NET Core endpoint? | [Thin HTTP APIs](../patterns/dotnet/thin-http-api.md) |
| How do I run FluentValidation before a bound request reaches the handler? | [FluentValidation request validation](../patterns/dotnet/fluentvalidation-request-validation.md) |
| Where should an outbound HTTP client live and how should I register it? | [.NET HTTP clients](../patterns/dotnet/http-clients.md) |
| How do I map DTOs and application data without AutoMapper? | [Plain C# mapping](../patterns/dotnet/object-mapping.md) |
| How should a caller handle validation failures, conflicts, or other expected outcomes without catching exceptions? | [C# result pattern](../patterns/dotnet/result-pattern.md) |
| How do I store domain state with SQL without coupling the entity to the database? | [Dapper persistence](../patterns/dotnet/dapper-persistence.md) |
| How do I route a command to one logical handler? | [MassTransit point-to-point commands](../patterns/messaging/masstransit/point-to-point-commands.md) |
| How do multiple independent subscribers each get the same event? | [MassTransit publish/subscribe](../patterns/messaging/masstransit/publish-subscribe.md) |
| Why did an endpoint receive messages outside its explicit subscriptions or bindings? | [MassTransit explicit consume topology](../patterns/messaging/masstransit/explicit-consume-topology.md) |
