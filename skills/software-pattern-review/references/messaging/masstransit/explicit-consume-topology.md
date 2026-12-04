# MassTransit: explicit subscriptions and consume topology

**Type:** transport-specific configuration pattern. **Applies to:** MassTransit 8.5.10 receive endpoints using explicit broker routes.

`ConfigureConsumeTopology = false` on a receive endpoint disables automatic subscriptions or bindings based on the message types its consumers implement. Use it when that endpoint's routes are deliberately configured through explicit subscriptions, filters, or routing keys. Set it before attaching consumers. It does not create routes, change publish topology, or split consumers that were registered on the same endpoint. Keep automatic topology on ordinary fan-out endpoints that rely on it.

## Azure Service Bus: per-subscriber subscriptions

For independent readers of one topic, configure separate named subscriptions. These examples assume the two consumer types have been added in `AddMassTransit`, and the code is inside the `UsingAzureServiceBus((context, cfg) => { ... })` configuration after configuring the host.

```csharp
cfg.SubscriptionEndpoint<OrderSubmitted>("billing", endpoint =>
    endpoint.ConfigureConsumer<BillingOrderSubmittedConsumer>(context));
cfg.SubscriptionEndpoint<OrderSubmitted>("fulfillment", endpoint =>
    endpoint.ConfigureConsumer<FulfillmentOrderSubmittedConsumer>(context));
```

To forward a filtered subscription to a receive queue instead, configure the filter on the explicit subscription and disable the queue's automatic consume topology. This replaces the direct Billing subscription above. The example assumes publishers set the Azure Service Bus application property `audience` to `billing` on messages meant for this route; SQL rules evaluate broker properties, not the JSON body.

```csharp
cfg.ReceiveEndpoint("billing-order-submitted", endpoint =>
{
    endpoint.ConfigureConsumeTopology = false;
    endpoint.Subscribe<OrderSubmitted>("billing-to-queue", subscription =>
        subscription.Filter = new Azure.Messaging.ServiceBus.Administration.SqlRuleFilter("audience = 'billing'"));
    endpoint.ConfigureConsumer<BillingOrderSubmittedConsumer>(context);
});
```

Check the broker for an unfiltered rule or a leftover parallel route. Sharing one subscription name for the same topic makes instances share that subscription's delivery.

## RabbitMQ: explicit routing-key bindings

The equivalent problem on RabbitMQ is an extra automatic binding that bypasses the intended routing key. The publisher and receiver must agree on the exchange type and routing keys:

```csharp
// Set on the publisher for OrderSubmitted; use the same topology if this host publishes too.
cfg.Publish<OrderSubmitted>(exchange => exchange.ExchangeType = RabbitMQ.Client.ExchangeType.Direct);

// Receiver: explicitly accept only the "billing" routing key.
cfg.ReceiveEndpoint("billing-order-submitted", endpoint =>
{
    endpoint.ConfigureConsumeTopology = false;
    endpoint.Bind<OrderSubmitted>(binding =>
    {
        binding.ExchangeType = RabbitMQ.Client.ExchangeType.Direct;
        binding.RoutingKey = "billing";
    });
    endpoint.ConfigureConsumer<BillingOrderSubmittedConsumer>(context);
});
```

```csharp
await publishEndpoint.Publish(new OrderSubmitted(orderId),
    context => context.SetRoutingKey("billing"));
```

When manually configuring endpoints, avoid additionally auto-registering the same consumer on a generated endpoint.

**Review:** Inspect the actual topology, including leftover entities from previous deployments: disabling automatic declaration does not remove existing bindings or subscriptions. Test both a matching route and a nonmatching route, and test that each independent subscriber gets its own copy when fan-out is intended.

Sources: [Azure Service Bus subscriptions and filters](https://masstransit.massient.com/configuration/transports/azure-service-bus), [Azure receive endpoint API at v8.5.10](https://github.com/MassTransit/MassTransit/blob/v8.5.10/src/Transports/MassTransit.Azure.ServiceBus.Core/Configuration/IServiceBusReceiveEndpointConfigurator.cs), [RabbitMQ exchange bindings](https://masstransit.massient.com/configuration/transports/rabbitmq), [MassTransit consumer configuration](https://masstransit.massient.com/configuration/consumers).
