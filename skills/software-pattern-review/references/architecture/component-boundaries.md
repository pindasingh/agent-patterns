# Component architecture: separate HTTP, business, and persistence models

**Type:** architecture pattern. **Example targets:** .NET 11 and .NET 10.

Make each boundary own its representation. The API binds and validates requests, maps inputs to use cases, and translates outcomes to HTTP DTOs and status codes. Application coordinates work. In a complex component, Domain owns business behavior. Persistence owns SQL and the DTOs used to read and write rows. Use plain mapping at each boundary. A column rename should be absorbable in the SQL adapter; an HTTP contract change should be absorbable in the HTTP adapter when the underlying behavior is unchanged.

```text
Catalog.Api             CreateProductRequest, ProductResponse, request validator
    -> Catalog.Application
                         ProductUseCases, CreateProductResult, ProductView, IProductStore
           -> Catalog.Domain
                         Product, price changes and retirement rules
Catalog.Infrastructure  SqlProductStore, ProductRow, SQL statements
    -> Catalog.Application, Catalog.Domain
```

The API host's composition root also references Infrastructure to register the adapter. The domain entity's identity and behavior are independent of an HTTP contract or a table. For CRUD or a thin wrapper with no meaningful business behavior, omit Domain; the application and its persistence adapter can still use separate representations.

In this example, prices are integer cents in the component's single currency. A product cannot be repriced once discontinued. Expected invalid input or rejection does not throw.

```csharp
namespace Catalog.Domain;

public sealed class Product
{
    private Product(Guid id, string name, long priceInCents, bool isDiscontinued)
    {
        Id = id;
        Name = name;
        PriceInCents = priceInCents;
        IsDiscontinued = isDiscontinued;
    }

    public const int MaxNameLength = 120;
    public Guid Id { get; }
    public string Name { get; }
    public long PriceInCents { get; private set; }
    public bool IsDiscontinued { get; private set; }

    public static Product? TryCreate(Guid id, string name, long priceInCents) =>
        IsValid(name, priceInCents) ? new Product(id, name, priceInCents, false) : null;

    public static Product Restore(Guid id, string name, long priceInCents, bool isDiscontinued) =>
        IsValid(name, priceInCents)
            ? new Product(id, name, priceInCents, isDiscontinued)
            : throw new InvalidOperationException("Product state violates an invariant.");

    public bool TryChangePrice(long priceInCents)
    {
        if (IsDiscontinued || priceInCents <= 0)
            return false;

        PriceInCents = priceInCents;
        return true;
    }

    public void Discontinue() => IsDiscontinued = true;

    private static bool IsValid(string name, long priceInCents) =>
        !string.IsNullOrWhiteSpace(name) && name.Length <= MaxNameLength && priceInCents > 0;
}
```

```csharp
using Catalog.Domain;

namespace Catalog.Application;

public sealed record ProductView(Guid Id, string Name, long PriceInCents, bool IsDiscontinued);
public enum CreateProductStatus { Created, InvalidProduct }
public sealed record CreateProductResult(CreateProductStatus Status, ProductView? Product = null);

public interface IProductStore
{
    Task InsertAsync(Product product, CancellationToken cancellationToken);
    Task<Product?> FindAsync(Guid id, CancellationToken cancellationToken);
}

public sealed class ProductUseCases(IProductStore store)
{
    public async Task<CreateProductResult> CreateAsync(
        string name, long priceInCents, CancellationToken cancellationToken)
    {
        var product = Product.TryCreate(Guid.NewGuid(), name, priceInCents);
        if (product is null)
            return new(CreateProductStatus.InvalidProduct);

        await store.InsertAsync(product, cancellationToken);
        return new(CreateProductStatus.Created, ToView(product));
    }

    public async Task<ProductView?> FindAsync(Guid id, CancellationToken cancellationToken)
    {
        var product = await store.FindAsync(id, cancellationToken);
        return product is null ? null : ToView(product);
    }

    private static ProductView ToView(Product product) =>
        new(product.Id, product.Name, product.PriceInCents, product.IsDiscontinued);
}
```

**Review:** Trace one operation from the [HTTP adapter](../dotnet/thin-http-api.md) through the use case and into the [SQL adapter](../dotnet/dapper-persistence.md). Check that only the API serializes response DTOs, only Infrastructure materializes row DTOs, and domain rules still run for non-HTTP callers. Restore stored state explicitly instead of replaying creation rules that may change a saved status.

Related: [Clean architecture](clean-architecture.md), [plain C# mapping](../dotnet/object-mapping.md), [explicit results](../dotnet/result-pattern.md).
