# Hexagonal architecture: ports and adapters

**Type:** architecture pattern. **Example targets:** .NET 11 and .NET 10.

A port describes an interaction at the application boundary. An inbound port exposes an operation an adapter can drive, such as placing an order. An outbound port describes a capability that operation needs, such as saving an order. HTTP routes, message consumers, and tests are inbound adapters; SQL and HTTP clients are outbound adapters. A port can be a public use-case method, so an interface for every class is unnecessary. [Clean architecture](clean-architecture.md) describes the dependency direction; ports and adapters describe the roles at the boundary.

```csharp
// Orders.Application — the input and the outbound port belong here.
public sealed record PlaceOrderCommand(Guid CustomerId);
public sealed record NewOrder(Guid Id, Guid CustomerId);

public interface IOrderStore
{
    Task InsertAsync(NewOrder order, CancellationToken cancellationToken);
}

public sealed class PlaceOrder(IOrderStore store)
{
    public async Task<Guid> ExecuteAsync(
        PlaceOrderCommand command, CancellationToken cancellationToken)
    {
        var order = new NewOrder(Guid.NewGuid(), command.CustomerId);
        await store.InsertAsync(order, cancellationToken);
        return order.Id;
    }
}
```

```csharp
// Orders.Api — an inbound adapter, after PlaceOrder and IOrderStore are registered.
app.MapPost("/orders", async (
    PlaceOrderCommand command, PlaceOrder useCase, CancellationToken cancellationToken) =>
{
    var id = await useCase.ExecuteAsync(command, cancellationToken);
    return Results.Created($"/orders/{id}", new { id });
});
```

The short example shares its request shape with the use case. Map a separate API request in the adapter when the wire contract must evolve independently. An outbound implementation can store `NewOrder` through a database adapter; Application owns what it needs from the port, and the adapter owns how the database does it.

**Review:** Drive the use case directly with a test implementation of the outbound port. Check that adding a worker or changing the database does not require changing use-case policy. Avoid ports that simply expose a vendor SDK or a database query interface to the core.

Source: [Alistair Cockburn: Hexagonal Architecture](https://alistair.cockburn.us/hexagonal-architecture).
