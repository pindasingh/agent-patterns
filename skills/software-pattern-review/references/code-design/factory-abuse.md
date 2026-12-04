# Factory abuse: keep lifetime management out of application code

**Type:** DI misuse and refactoring. **Example:** .NET 11 and .NET 10.

A factory is useful when creation depends on real runtime input or when an operation deliberately creates an object. A factory used solely to acquire a scoped dependency from a long-lived caller exposes a lifetime problem through the application API. The caller now owns creation and may use or dispose the instance incorrectly.

```csharp
public interface IPriceReader
{
    Task<long?> FindPriceAsync(Guid productId, CancellationToken cancellationToken);
}

public interface IPriceReaderFactory
{
    IPriceReader Create();
}

public sealed class FactoryBackedPriceCheck(IPriceReaderFactory readers)
{
    public Task<long?> ExecuteAsync(Guid productId, CancellationToken cancellationToken) =>
        readers.Create().FindPriceAsync(productId, cancellationToken);
}
```

Scope one operation at the host boundary. Within that scope, inject the real collaborator directly. Register `CheckPrice` and the concrete `IPriceReader` implementation as scoped.

```csharp
using Microsoft.Extensions.DependencyInjection;

public sealed class CheckPrice(IPriceReader reader)
{
    public Task<long?> ExecuteAsync(Guid productId, CancellationToken cancellationToken) =>
        reader.FindPriceAsync(productId, cancellationToken);
}

public sealed class PricePollCycle(IServiceScopeFactory scopes)
{
    public async Task<long?> RunAsync(Guid productId, CancellationToken cancellationToken)
    {
        await using var scope = scopes.CreateAsyncScope();
        var check = scope.ServiceProvider.GetRequiredService<CheckPrice>();
        return await check.ExecuteAsync(productId, cancellationToken);
    }
}
```

If runtime data genuinely determines the action, model the choice explicitly. For example, let an export operation take a format and use a narrowly typed selector if it needs different writers. Do not replace one factory per dependency with a general factory that can resolve any service.

**Review:** Ask what the caller knows at runtime that composition does not. When the answer is only “I need a fresh scoped instance,” move scope ownership outward. Check async work completes before disposal.

Source: [Steven van Deursen and Mark Seemann, *Dependency Injection: Principles, Practices, Patterns*, §6.2](https://www.manning.com/books/dependency-injection-principles-practices-patterns).
