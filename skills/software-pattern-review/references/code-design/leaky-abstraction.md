# Leaky abstraction: keep provider behavior out of the contract

**Use** a port that names what the caller needs and returns data or outcomes in its terms.

**Avoid:** Return `IQueryable<Product>` from a catalog port. A caller must know which expressions the provider can translate and whether the underlying session is still alive.

**Use:** Let the adapter own provider queries and return the data the use case asked for.

```csharp
public sealed record ProductPrice(Guid ProductId, long Cents);

public interface IProductPrices
{
    Task<ProductPrice?> FindAsync(Guid productId, CancellationToken cancellationToken);
}
```

**Check:** A caller can exercise the same contract against an in-memory implementation without relying on provider translation, tracking, or lifetime. See [Dapper persistence](../dotnet/dapper-persistence.md).

Source: [Steven van Deursen and Mark Seemann, *Dependency Injection: Principles, Practices, Patterns*, §6.2](https://www.manning.com/books/dependency-injection-principles-practices-patterns).
