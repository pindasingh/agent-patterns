# Dependency Inversion: make implementation details depend on policy

**Use** a port owned by the application when a business operation needs an external capability. Infrastructure implements it; the host composes both. Injecting a concrete adapter does not by itself reverse the project reference.

**Avoid:** `ConfirmOrder` in Application takes `SqlOrderStore` from Infrastructure.

**Use:** Express the required operation in application terms.

```csharp
public interface IOrderStore
{
    Task SaveConfirmedAsync(Guid id, CancellationToken cancellationToken);
}

public sealed class ConfirmOrder(IOrderStore orders)
{
    public Task PersistConfirmationAsync(Guid id, CancellationToken cancellationToken) =>
        orders.SaveConfirmedAsync(id, cancellationToken);
}
```

**Check:** Application builds without the SQL adapter and the port exposes no provider-specific types. See [Clean Architecture](../../architecture/clean-architecture.md) for the project graph.
