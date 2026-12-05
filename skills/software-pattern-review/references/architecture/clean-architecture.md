# Clean Architecture: point project references inward

**Use** Application to own the capabilities its use cases need and Infrastructure to implement them. The host [wires both](../dotnet/composition-root.md). An outward call at runtime can go through an application-owned port.

**Avoid:** `Orders.Application` references the API, SQL adapter, or broker library to perform a use case.

**Use:**

```text
Orders.Domain          (if needed; no solution project references)
Orders.Application  -> Orders.Domain, if present
Orders.Infrastructure -> Orders.Application, Orders.Domain if present
Orders.Api            -> Orders.Application, Orders.Infrastructure
```

The API host needs the Infrastructure reference for composition; HTTP handlers can call Application directly. Keeping boundaries in separate projects makes the reference direction enforceable, but a small application can use fewer projects.

**Check:** Public application signatures mention no ASP.NET, broker, or SQL types. See [when to add a domain model](../domain-modeling/when-to-add-a-domain.md) and the [product component](../../examples/product-component/index.md).

Source: [Microsoft: Clean Architecture](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures#clean-architecture).
