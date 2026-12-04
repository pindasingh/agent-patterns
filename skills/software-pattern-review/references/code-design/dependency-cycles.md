# Dependency cycles: make ownership and direction explicit

**Type:** design smell. **Example:** .NET 11 and .NET 10.

A cycle can mean that two responsibilities should be one module, or that one side depends on the other's concrete implementation. Inspect why the references exist before moving them. In this example, Catalog needs an availability answer; it does not need an Inventory implementation or record type.

```text
Before: Catalog.Application -> Inventory.Infrastructure -> Catalog.Application
After:  Inventory.Infrastructure -> Catalog.Application
        Host -> Catalog.Application, Inventory.Infrastructure
```

Define the capability where it is consumed. Infrastructure implements the port, translating from inventory terminology. At runtime the call can still conceptually go from Catalog to Inventory; the compile-time dependency stays inward.

```csharp
namespace Catalog.Application
{
    public interface IProductAvailability
    {
        Task<bool> IsAvailableAsync(Guid productId, CancellationToken cancellationToken);
    }
}

namespace Inventory.Infrastructure
{
    public interface IStockReader
    {
        Task<int> ReadAvailableUnitsAsync(Guid productId, CancellationToken cancellationToken);
    }

    public sealed class InventoryAvailability(IStockReader stock)
        : Catalog.Application.IProductAvailability
    {
        public async Task<bool> IsAvailableAsync(Guid productId, CancellationToken cancellationToken) =>
            await stock.ReadAvailableUnitsAsync(productId, cancellationToken) > 0;
    }
}
```

Do not move both implementations into a shared project to make the graph look acyclic. Align ownership or introduce a port at the real boundary. If the modules are independently deployed, choose an integration adapter that fits their runtime needs and failure behavior.

**Review:** Inspect the actual project references and public types, not only namespaces. Verify Catalog can exercise its use case with a test implementation of the port without importing Inventory. Build the affected projects together to catch residual references.

Sources: [Steven van Deursen and Mark Seemann, *Dependency Injection: Principles, Practices, Patterns*, §6.3](https://www.manning.com/books/dependency-injection-principles-practices-patterns), [Mark Seemann, Decomposing the book’s sample](https://blog.ploeh.dk/2023/09/04/decomposing-ctfiyhs-sample-code-base/).
