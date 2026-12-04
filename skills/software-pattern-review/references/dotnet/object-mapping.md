# .NET 8 and 10: plain C# mapping

**Type:** stack-specific implementation convention. **Applies to:** C# on .NET 8 and 10.

Use constructors, object initializers, or small mapping methods. Do not introduce AutoMapper or another mapping dependency. A one-off mapping can stay inline. Extract a named method when the same translation is reused or when a meaningful conversion deserves a name. A stateless mapping needs no DI registration, interface, or shared mapping framework.

Keep the mapping where both types are already visible. An API adapter maps application results to API responses; Infrastructure maps database rows and vendor DTOs to application-owned types. The domain stays independent of outer contracts.

```csharp
// Application owns this result.
namespace Catalog.Application
{
    public sealed record ProductSummary(Guid Id, string Name, bool IsAvailable);
}

// API owns this response and can reference Application.
namespace Catalog.Api
{
    using Catalog.Application;

    public sealed record ProductResponse(Guid Id, string Name, string Availability);

    internal static class ProductMapping
    {
        public static ProductResponse ToResponse(ProductSummary product) => new(
            product.Id,
            product.Name,
            product.IsAvailable ? "in_stock" : "unavailable");
    }
}
```

The mapping owns the API’s representation of availability. It does not decide whether a product is available. Similarly, when handling a write in a rich domain, map the request to an input and call an entity method such as `order.AddLine(productId, quantity)` rather than copying request fields into entity setters. For database reads that support projection, use an explicit `Select(row => new ProductSummary(...))` the provider can translate. Verify translation rather than assuming an arbitrary C# mapping method can run in SQL.

**Review:** Follow the fields through the boundary. Look for a mapping package or wrapper added for simple field copies, implicit conversions that hide a contract change, and mapping code that bypasses an entity’s rules. Exercise conversions where a naming, unit, null, or enum mistake would change behavior.
