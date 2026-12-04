# Domain-driven design: bounded contexts and language

**Type:** domain modeling approach. **Example targets:** .NET 11 and .NET 10.

Use DDD when understanding the business rules and vocabulary materially changes the design. For simple CRUD and thin wrappers, keep [the application structure simple](../architecture/clean-architecture.md#start-without-a-domain-project-for-crud) and omit the Domain project. In a complex domain, start with business language and meaning. A bounded context is the boundary within which a model and its terms have a consistent meaning. In Ordering, an order captures a customer's purchase; in Fulfillment, a shipment captures work to dispatch it. The same identifier can connect the two without sharing an entity. A bounded context can start as a module in one deployment.

For example, expose a small integration contract from Ordering. Translate it at the inbound boundary of Fulfillment into that context's terminology:

```csharp
namespace Ordering.Contracts
{
    public sealed record OrderSubmitted(Guid OrderId, string ShipToPostalCode);
}

namespace Fulfillment.Application
{
    public sealed record OpenShipment(Guid SourceOrderId, string DestinationPostalCode);
}

namespace Fulfillment.Integration
{
    public static class OrderingMessageMapper
    {
        public static Fulfillment.Application.OpenShipment Translate(
            Ordering.Contracts.OrderSubmitted message) =>
            new(message.OrderId, message.ShipToPostalCode);
    }
}
```

The versioned contract is shared; the two domain models remain independent. Use value objects for concepts whose equality and rules are based on their value, and aggregates for state that must remain consistent as a unit. Start with boundaries and vocabulary before introducing tactical building blocks. For a model with business rules, see [rich domain model](rich-domain-model.md).

**Review:** Ask what each term means in the context that owns it, which state it owns, and what it shares. Look for another context importing domain entities directly or treating an external status as its own. Keep the integration contract intentional; split contexts when business meanings or ownership differ, even if deployment remains shared.

Source: [Microsoft: design a DDD-oriented application](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/ddd-oriented-microservice).
