# Rich domain model: put invariants behind behavior

**Type:** domain design pattern. **Example:** C# on .NET 8 and 10.

An anemic domain model has domain entities that store mutable state while handlers and services enforce the business rules for changing it. If an HTTP handler, consumer, and recurring job can all confirm an order, each path has to remember the same rules. Put behavior on the entity or aggregate root that owns the state. The application service loads the aggregate, calls its operation, and saves the result. Database I/O, actor authorization, and transaction management remain at the application or infrastructure boundary.

```csharp
public enum OrderStatus { Draft, Confirmed }

public sealed class Order(Guid id)
{
    private readonly List<OrderLine> _lines = [];

    public Guid Id { get; } = id;
    public OrderStatus Status { get; private set; } = OrderStatus.Draft;
    public IReadOnlyList<OrderLine> Lines => _lines.AsReadOnly();

    public void AddLine(Guid productId, int quantity)
    {
        EnsureDraft();
        if (quantity <= 0)
            throw new ArgumentOutOfRangeException(nameof(quantity));

        _lines.Add(new OrderLine(productId, quantity));
    }

    public void Confirm()
    {
        EnsureDraft();
        if (_lines.Count == 0)
            throw new InvalidOperationException("An empty order cannot be confirmed.");

        Status = OrderStatus.Confirmed;
    }

    private void EnsureDraft()
    {
        if (Status != OrderStatus.Draft)
            throw new InvalidOperationException("Only a draft order can be changed.");
    }
}

public sealed record OrderLine(Guid ProductId, int Quantity);
```

These are domain types; persistence mapping and API error mapping are separate. If two writers can load and save the same version independently, protect the persisted aggregate with concurrency control as well. Domain checks on one in-memory object do not serialize two writers. A DTO or CRUD record without behavior is a data model; the anti-pattern is using property bags to represent a complex domain while implementing its real rules elsewhere. For simple CRUD, skip the Domain project entirely.

**Review:** Find every path that changes state. Test that an empty order cannot be confirmed, a confirmed order cannot be edited, and valid operations succeed without a database or host. Check that callers cannot bypass the operation with a public setter or mutable collection.

Source: [Microsoft: implement a domain model](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/microservice-domain-model).
