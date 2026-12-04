# Decomposition: separate decisions from I/O

**Type:** refactoring heuristic and architecture pattern. **Example:** C# on .NET 11 and .NET 10.

A method can be hard to read because it mixes decisions with effects, even if it is short. A return-window decision below depends on time, a read, and a write. To test the boundary date, a caller must arrange both a store and an environment clock.

```csharp
public sealed record Delivery(Guid Id, DateOnly DeliveredOn);
public enum ReturnStatus { Opened, MissingDelivery, WindowClosed }

public interface IReturnStore
{
    Task<Delivery?> FindAsync(Guid id, CancellationToken cancellationToken);
    Task OpenAsync(Guid id, CancellationToken cancellationToken);
}

public sealed class MixedReturnHandler(IReturnStore store)
{
    public async Task<ReturnStatus> OpenAsync(Guid id, CancellationToken cancellationToken)
    {
        var delivery = await store.FindAsync(id, cancellationToken);
        if (delivery is null)
            return ReturnStatus.MissingDelivery;

        var today = DateOnly.FromDateTime(DateTime.UtcNow);
        if (today.DayNumber - delivery.DeliveredOn.DayNumber > 30)
            return ReturnStatus.WindowClosed;

        await store.OpenAsync(id, cancellationToken);
        return ReturnStatus.Opened;
    }
}
```

Extract the decision with explicit inputs. Leave the read, clock access, and write in a short use case. Here the business day is UTC; use the correct business time zone for your component.

```csharp
public static class ReturnWindow
{
    public static bool Includes(DateOnly deliveredOn, DateOnly today) =>
        today.DayNumber - deliveredOn.DayNumber <= 30;
}

public sealed class OpenReturn(IReturnStore store, TimeProvider clock)
{
    public async Task<ReturnStatus> ExecuteAsync(Guid id, CancellationToken cancellationToken)
    {
        var delivery = await store.FindAsync(id, cancellationToken);
        if (delivery is null)
            return ReturnStatus.MissingDelivery;

        var today = DateOnly.FromDateTime(clock.GetUtcNow().UtcDateTime);
        if (!ReturnWindow.Includes(delivery.DeliveredOn, today))
            return ReturnStatus.WindowClosed;

        await store.OpenAsync(id, cancellationToken);
        return ReturnStatus.Opened;
    }
}
```

This extraction preserves the existing behavior, including a delivery whose date is in the future. Decide separately whether to change that rule. If the policy naturally belongs to an existing entity, put the method there rather than creating an extra policy class. A private method can suffice when the rule is small and already easy to exercise through the use case.

For new work, start with one usable vertical slice: for example, open a return from its real entry point through its persistence boundary before generalizing handlers for other return operations. For existing work, exercise an equivalent slice before and after the refactoring to catch changes that a policy-only test would miss.

**Review:** Check the rule at its decision boundary (day 30 and day 31 here), then verify the use case saves only for the allowed result. A refactoring that moves the same mixed code into a larger helper has not separated the decisions from the effects.

Sources: [Mark Seemann, Functional architecture is Ports and Adapters](https://blog.ploeh.dk/2016/03/18/functional-architecture-is-ports-and-adapters/), [Decomposing the book’s sample](https://blog.ploeh.dk/2023/09/04/decomposing-ctfiyhs-sample-code-base/), [*Code That Fits in Your Head*](https://www.informit.com/store/code-that-fits-in-your-head-heuristics-for-software-9780137464401).
