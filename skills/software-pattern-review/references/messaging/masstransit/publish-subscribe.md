# MassTransit: publish an event to independent subscribers

**Type:** messaging pattern. **Example:** MassTransit 8.5.10, RabbitMQ transport; Azure Service Bus equivalent below.

An event states a fact. Publish by contract; the broker copies the message to each subscribed destination. Give Billing and Fulfillment separate queue names when both must react independently. Replica instances of Billing share Billing's name. Sharing one endpoint between services that need independent copies makes them compete for deliveries. Multiple matching consumers configured together inside one endpoint can also run on the same delivery; independent subscribers need their own queues or subscriptions for their own retry and availability boundaries.

```csharp
public sealed record OrderSubmitted(Guid OrderId);
```

```csharp
// Producer: IPublishEndpoint from DI (or ConsumeContext inside a consumer).
await publishEndpoint.Publish(new OrderSubmitted(orderId), cancellationToken);
```

```csharp
// Example shows both subscribers in one host for clarity; each can be deployed separately.
builder.Services.AddMassTransit(x =>
{
    x.AddConsumer<BillingOrderSubmittedConsumer>();
    x.AddConsumer<FulfillmentOrderSubmittedConsumer>();
    x.UsingRabbitMq((context, cfg) =>
    {
        cfg.ReceiveEndpoint("billing-order-submitted", endpoint =>
            endpoint.ConfigureConsumer<BillingOrderSubmittedConsumer>(context));
        cfg.ReceiveEndpoint("fulfillment-order-submitted", endpoint =>
            endpoint.ConfigureConsumer<FulfillmentOrderSubmittedConsumer>(context));
    });
});
```

Each consumer implements `IConsumer<OrderSubmitted>`. Default RabbitMQ consume topology binds the message exchange to each receive endpoint. On Azure Service Bus, configure a separate `SubscriptionEndpoint<OrderSubmitted>` on the topic for each logical subscriber, or use separate queues with explicit forwarding subscriptions.

**Review:** Verify the names in the broker, then publish one event and check each intended subscriber receives it once in an ordinary successful delivery. Check retry separately; do not assume exactly-once delivery. Provision subscriber topology before relying on earlier events being delivered. If a subscriber uses a filter or routing key, read [explicit consume topology](explicit-consume-topology.md).

Sources: [MassTransit producers](https://masstransit.massient.com/concepts/producers), [RabbitMQ](https://masstransit.massient.com/configuration/transports/rabbitmq), [Azure Service Bus](https://masstransit.massient.com/configuration/transports/azure-service-bus).
