# Bastard Injection: remove constructors that quietly choose dependencies

**Use** one constructor that requires the collaborator. If the application needs a default, choose it in the host or an explicit convenience factory at the boundary.

**Avoid:** Offer a constructor for tests and a separate default constructor that chooses production infrastructure.

```csharp
public DispatchOrders() : this(new SqlDispatchQueue()) { }
public DispatchOrders(IDispatchQueue queue) { _queue = queue; }
```

**Use:** Require the queue for all callers.

```csharp
public interface IDispatchQueue { void Enqueue(Guid orderId); }
public sealed class DispatchOrders(IDispatchQueue queue)
{
    public void Execute(Guid orderId) => queue.Enqueue(orderId);
}
```

**Check:** Every construction path supplies the same visible dependency. Contrast [Control Freak](control-freak.md), where the class constructs its collaborators internally.

Source: [Mark Seemann, *Dependency Injection in .NET*, §5.2](https://www.manning.com/books/dependency-injection-in-dot-net).
