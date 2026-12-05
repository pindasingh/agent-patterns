# MassTransit: forward only matching Azure Service Bus messages

**Use** a named filtered subscription and disable automatic consume topology on the receiving queue. Example: MassTransit 8.5.10.

**Avoid:** Attach the filtered subscription to a receive endpoint while leaving an automatic unfiltered route in place.

**Use:** Inside `UsingAzureServiceBus`, after registering the consumer, filter on the broker's `audience` application property.

```csharp
cfg.ReceiveEndpoint("billing-order-submitted", endpoint =>
{
    endpoint.ConfigureConsumeTopology = false;
    endpoint.Subscribe<OrderSubmitted>("billing-to-queue", subscription =>
        subscription.Filter = new Azure.Messaging.ServiceBus.Administration.SqlRuleFilter("audience = 'billing'"));
    endpoint.ConfigureConsumer<BillingOrderSubmittedConsumer>(context);
});
```

**Check:** Publish a matching property and a nonmatching one. Inspect for an unfiltered rule or stale parallel subscription. SQL rules evaluate broker properties, not JSON fields.

Sources: [MassTransit Azure Service Bus filters](https://masstransit.massient.com/configuration/transports/azure-service-bus), [v8.5.10 subscription API](https://github.com/MassTransit/MassTransit/blob/v8.5.10/src/Transports/MassTransit.Azure.ServiceBus.Core/Configuration/IServiceBusReceiveEndpointConfigurator.cs).
