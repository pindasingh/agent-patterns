# Factory abuse: keep lifetime management out of application code

**Type:** DI misuse and refactoring. **Example:** .NET 11 and .NET 10.

Scope the operation at the host so the use case can receive a scoped collaborator directly.

**Avoid:** Make a use case take a factory just to acquire a fresh scoped reader.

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

**Use:** Register `CheckPrice` and the concrete `IPriceReader` implementation as scoped. The host creates and owns the scope.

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

If a caller is choosing a collaborator for a single operation, see [method injection](method-injection.md).

**Review:** Ask what the caller knows at runtime that composition does not. When the answer is only “I need a fresh scoped instance,” move scope ownership outward. Check async work completes before disposal.

Source: [Steven van Deursen and Mark Seemann, *Dependency Injection: Principles, Practices, Patterns*, §6.2](https://www.manning.com/books/dependency-injection-principles-practices-patterns).
