# Service Locator: make dependencies visible

**Type:** DI anti-pattern. **Example:** C# on .NET 11 and .NET 10.

Declare required collaborators directly so callers can see them and wiring fails at construction rather than mid-operation.

**Avoid:** Give the handler a general registry and look up its real dependency in the method.

```csharp
using Microsoft.Extensions.DependencyInjection;

public interface IShipmentQueue
{
    Task EnqueueAsync(Guid shipmentId, CancellationToken cancellationToken);
}

public sealed class LocatedShipmentHandler(IServiceProvider services)
{
    public Task ExecuteAsync(Guid shipmentId, CancellationToken cancellationToken) =>
        services.GetRequiredService<IShipmentQueue>().EnqueueAsync(shipmentId, cancellationToken);
}
```

**Use:** Declare the port in the constructor and move resolution to the composition root.

```csharp
public sealed class QueueShipment(IShipmentQueue queue)
{
    public Task ExecuteAsync(Guid shipmentId, CancellationToken cancellationToken) =>
        queue.EnqueueAsync(shipmentId, cancellationToken);
}
```

Resolving dependencies in a host registration factory or starting a worker scope is composition, not service location inside application code. If the use case genuinely needs to choose a collaborator based on input, inject a narrowly typed selector for that choice; do not pass a general-purpose resolver.

**Review:** Find the actual requirements behind each lookup. Verify the composition root wires them and check that tests can call the use case without configuring a service provider.

Source: [Mark Seemann, Service Locator is an Anti-Pattern](https://blog.ploeh.dk/2010/02/03/ServiceLocatorisanAnti-Pattern/).
