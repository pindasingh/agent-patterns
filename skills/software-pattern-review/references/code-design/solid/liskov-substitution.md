# Liskov Substitution: preserve the caller’s contract

**Use** implementations that honor the same preconditions, outcomes, and failure semantics. If a replacement cannot meet the contract, give it a different contract or adapt it.

**Avoid:** Swap in a lookup that throws for an ordinary miss when the contract says to return `null`.

```csharp
public sealed record Product(Guid Id);
public interface IProductLookup { Product? Find(Guid id); }

public sealed class ThrowingLookup(IReadOnlyDictionary<Guid, Product> products) : IProductLookup
{
    public Product? Find(Guid id) => products[id];
}
```

**Use:** Keep the contract when translating from the underlying store.

```csharp
public sealed class Lookup(IReadOnlyDictionary<Guid, Product> products) : IProductLookup
{
    public Product? Find(Guid id) => products.TryGetValue(id, out var product) ? product : null;
}
```

**Check:** Run the same caller-facing tests against each implementation, including missing data and genuine failures.
