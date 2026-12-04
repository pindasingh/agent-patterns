# Pattern library

Browse by subject, or start with the question closest to your task. Both routes lead to the same pattern pages. Each page names its pattern type and example stack.

## By subject

- [Architecture](architecture/index.md) — project and dependency structure.
- [Domain modeling](domain-modeling/index.md) — domain boundaries, language, and behavior.
- [.NET](dotnet/index.md) — dependency injection and outbound HTTP.
- [Messaging](messaging/index.md) — MassTransit commands, events, and topology.

## By problem

| Question | Read |
| --- | --- |
| Which projects can reference each other, and do I need a Domain project? | [Clean architecture](architecture/clean-architecture.md) |
| How can I drive a use case without HTTP, or replace an external dependency? | [Hexagonal architecture](architecture/hexagonal-architecture.md) |
| How should I divide the business model and name its concepts? | [Domain-driven design](domain-modeling/domain-driven-design.md) |
| How do I stop services from changing entity state around business rules? | [Rich domain model](domain-modeling/rich-domain-model.md) |
| Where do I wire dependencies, and what lifetime fits? | [.NET dependency injection](dotnet/dependency-injection.md) |
| Where should an outbound HTTP client live and how should I register it? | [.NET HTTP clients](dotnet/http-clients.md) |
| How do I map DTOs and application data without AutoMapper? | [Plain C# mapping](dotnet/object-mapping.md) |
| How should a caller handle validation failures, conflicts, or other expected outcomes without catching exceptions? | [C# result pattern](dotnet/result-pattern.md) |
| How do I route a command to one logical handler? | [MassTransit point-to-point commands](messaging/masstransit/point-to-point-commands.md) |
| How do multiple independent subscribers each get the same event? | [MassTransit publish/subscribe](messaging/masstransit/publish-subscribe.md) |
| Why did an endpoint receive messages outside its explicit subscriptions or bindings? | [MassTransit explicit consume topology](messaging/masstransit/explicit-consume-topology.md) |
