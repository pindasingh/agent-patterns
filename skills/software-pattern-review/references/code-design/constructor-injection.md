# Constructor injection: declare required collaborators

**Use** a constructor parameter for every service the object requires to work. Let the [composition root](../dotnet/composition-root.md) supply the implementation.

**Avoid:** Resolve `IOrderQueue` using a service locator or assign it after constructing the handler.

**Use:**

```csharp
public interface IOrderQueue { void Enqueue(Guid orderId); }

public sealed class SubmitOrder(IOrderQueue queue)
{
    public void Execute(Guid orderId) => queue.Enqueue(orderId);
}
```

**Check:** A caller can see and supply the dependencies without inspecting the method body or constructing a container. See [Service Locator](service-locator.md).
