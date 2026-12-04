# Decorator: wrap an operation without changing its policy

**Use** a wrapper that implements the same interface when multiple implementations need the same around-call behavior.

**Avoid:** Add the same infrastructure logging to every dispatch implementation.

**Use:** Log the attempt and delegate to the inner operation.

```csharp
public sealed class LoggedDispatchOrders(
    IDispatchOrders inner, ILogger<LoggedDispatchOrders> logger) : IDispatchOrders
{
    public Task ExecuteAsync(Guid orderId, CancellationToken cancellationToken)
    {
        logger.LogInformation("Dispatch requested for {OrderId}", orderId);
        return inner.ExecuteAsync(orderId, cancellationToken);
    }
}
```

**Check:** The wrapper delegates exactly once and preserves outcomes, failures, and cancellation. The [complete example](../../examples/dispatch-decorator.md) shows registration without recursively resolving the decorated interface.

Source: [Steven van Deursen and Mark Seemann, *Dependency Injection: Principles, Practices, Patterns*, §9.1](https://www.manning.com/books/dependency-injection-principles-practices-patterns).
