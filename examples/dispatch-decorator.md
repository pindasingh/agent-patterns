# Decorator: separate behavior that wraps an operation

**Type:** structural design pattern. **Example:** C# on .NET 11 and .NET 10.

If several use cases repeat logging or metrics around a call, separate that behavior at a shared boundary. In this example the use case coordinates publishing a dispatch request. Logging an attempt is not part of that policy.

```csharp
using Microsoft.Extensions.Logging;

public interface IDispatchOrders
{
    Task ExecuteAsync(Guid orderId, CancellationToken cancellationToken);
}

public interface IDispatchPublisher
{
    Task PublishAsync(Guid orderId, CancellationToken cancellationToken);
}

public sealed class DispatchWithLogging(
    IDispatchPublisher publisher, ILogger<DispatchWithLogging> logger) : IDispatchOrders
{
    public Task ExecuteAsync(Guid orderId, CancellationToken cancellationToken)
    {
        logger.LogInformation("Dispatch requested for {OrderId}", orderId);
        return publisher.PublishAsync(orderId, cancellationToken);
    }
}
```

Implement the same interface on the decorator and delegate. Use one decorator when several implementations of that interface need the same wraparound behavior.

```csharp
using Microsoft.Extensions.Logging;

public sealed class DispatchOrders(IDispatchPublisher publisher) : IDispatchOrders
{
    public Task ExecuteAsync(Guid orderId, CancellationToken cancellationToken) =>
        publisher.PublishAsync(orderId, cancellationToken);
}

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

In the composition root, register the inner class explicitly; resolving `IDispatchOrders` inside its own registration would be recursive. This assumes `IDispatchPublisher` is already registered.

```csharp
builder.Services.AddScoped<DispatchOrders>();
builder.Services.AddScoped<IDispatchOrders>(services => new LoggedDispatchOrders(
    services.GetRequiredService<DispatchOrders>(),
    services.GetRequiredService<ILogger<LoggedDispatchOrders>>()));
```

Prefer existing middleware when the concern belongs to the transport, or keep a one-off behavior inline if extraction would add indirection without a benefit. Business auditing that must commit with a write is part of the operation's consistency requirements and needs explicit transaction design.

**Review:** Check that each decoration runs in the intended order, calls the inner operation exactly once, and propagates failures and cancellation unless the contract explicitly changes.

Source: [Steven van Deursen and Mark Seemann, *Dependency Injection: Principles, Practices, Patterns*, §9.1](https://www.manning.com/books/dependency-injection-principles-practices-patterns).
