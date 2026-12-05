# Constructor over-injection: find the responsibilities

**Type:** code smell. **Example:** C# on .NET 11 and .NET 10.

A long constructor is a signal to look for independent responsibilities, not a threshold to enforce.

**Avoid:** Combine lookup and dispatch just because they concern the same records; this read path does not need the dispatch policy or queue.

```csharp
public interface IDispatchQueue { void Enqueue(Guid orderId); }
public interface IDispatchHistory { bool WasDispatched(Guid orderId); }
public interface IDispatchPolicy { bool CanDispatch(Guid orderId); }

public sealed class DispatchService(
    IDispatchQueue queue, IDispatchHistory history, IDispatchPolicy policy)
{
    public bool Dispatch(Guid orderId)
    {
        if (!policy.CanDispatch(orderId))
            return false;

        queue.Enqueue(orderId);
        return true;
    }

    public bool WasDispatched(Guid orderId) => history.WasDispatched(orderId);
}
```

**Use:** Split by responsibility. If lookup is a pass-through, inject the read port directly. Extract a capability only if its collaborators work together; avoid dependency bags.

```csharp
public sealed class DispatchOrder(IDispatchQueue queue, IDispatchPolicy policy)
{
    public bool Execute(Guid orderId)
    {
        if (!policy.CanDispatch(orderId))
            return false;

        queue.Enqueue(orderId);
        return true;
    }
}
// The read entry point can use IDispatchHistory directly.
```

If logging or metrics inflate every constructor, consider a [decorator](decorator.md) or an existing middleware boundary. Leave a cohesive orchestration with several genuine collaborators alone if splitting it would merely hide its dependencies.

**Review:** List which collaborators each operation uses. Compare the dependency lists after refactoring and test behavior, including denied dispatch and lookups.

Source: [Mark Seemann, On Constructor Over-injection](https://blog.ploeh.dk/2018/08/27/on-constructor-over-injection/).
