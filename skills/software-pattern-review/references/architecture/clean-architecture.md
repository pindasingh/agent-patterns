# Clean architecture: dependency direction in .NET

**Type:** architecture pattern. **Example targets:** .NET 11 and .NET 10.

Keep application code independent of the web host, database, and other implementation details. The key rule is the direction of **compile-time references**. Application owns abstractions for capabilities its use cases need. Infrastructure implements those abstractions. The host wires implementations together; its composition root can reference Infrastructure even when handlers call Application only. A use case can call outward at runtime through an interface without reversing a project reference.

## Start without a Domain project for CRUD

For straightforward CRUD or a thin wrapper around another system, keep use cases, request data, and results simple. Boundary validation, a database constraint, or calling another service does not by itself justify a domain model. Use Application and Infrastructure boundaries; keeping them in one assembly or separate projects is a packaging choice.

```text
Catalog.Application     (no solution project references)
Catalog.Infrastructure -> Catalog.Application
Catalog.Api            -> Catalog.Application, Catalog.Infrastructure
```

## Introduce a Domain project for meaningful business behavior

When operations depend on business state, enforce rules that several entry points must share, or need a group of changes to preserve an invariant, use [DDD](../domain-modeling/domain-driven-design.md) to model that behavior. Domain depends on no outer project. Application coordinates the use case and calls domain entities or aggregate roots to change state.

```text
Orders.Domain          (no solution project references)
Orders.Application  -> Orders.Domain
Orders.Infrastructure -> Orders.Application, Orders.Domain
Orders.Api            -> Orders.Application, Orders.Infrastructure
```

For example, these are the solution references in `Orders.Infrastructure.csproj` (each project is a sibling directory):

```xml
<ItemGroup>
  <ProjectReference Include="../Orders.Application/Orders.Application.csproj" />
  <ProjectReference Include="../Orders.Domain/Orders.Domain.csproj" />
</ItemGroup>
```

In `Orders.Api/Program.cs`, wire the application-owned `IOrderStore` to the infrastructure-owned `SqlOrderStore`:

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddScoped<IOrderStore, SqlOrderStore>();
var app = builder.Build();
app.Run();
```

The registration assumes the adapter's own dependencies, such as a database context, are also registered. Keep persistence types, ASP.NET request types, and broker envelopes outside Application and Domain.

**Review:** Follow project references and public signatures. If there is a Domain project, name the rules it protects and find the methods that enforce them. A Domain project full of property bags while handlers enforce state transitions is an [anemic domain model](../domain-modeling/rich-domain-model.md). A CRUD application that uses plain data records and has no Domain project is an appropriate simpler design. See [component boundaries](component-boundaries.md) for where each model belongs and [hexagonal architecture](hexagonal-architecture.md) for implementing the seams.

Source: [Microsoft: common web application architectures](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures#clean-architecture).
