# Interface Segregation: expose the role each caller needs

**Use** a role interface shaped by the caller’s needs. A read path should not depend on write methods it never calls.

**Avoid:** Make a price display take the entire catalog administration contract.

```csharp
public interface ICatalogAdmin
{
    decimal? GetPrice(Guid id);
    void SetPrice(Guid id, decimal price);
    void Retire(Guid id);
}

public sealed class PriceDisplay(ICatalogAdmin catalog)
{
    public decimal? Get(Guid id) => catalog.GetPrice(id);
}
```

**Use:** Give the price display the read role. A single adapter can still implement both read and write roles.

```csharp
public interface IPriceLookup { decimal? GetPrice(Guid id); }

public sealed class DisplayPrice(IPriceLookup prices)
{
    public decimal? Get(Guid id) => prices.GetPrice(id);
}
```

**Check:** A caller or test can implement the role without stubbing irrelevant operations. Group operations that callers genuinely use together.
