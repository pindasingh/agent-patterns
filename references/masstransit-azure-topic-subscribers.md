# MassTransit: give each Azure Service Bus subscriber its own subscription

**Use** a unique subscription name per logical reader of a topic. Replicas of the same reader share its subscription. Example: MassTransit 8.5.10.

**Avoid:** Put Billing and Fulfillment on the same subscription when each must receive its own copy.

**Use:** Inside `UsingAzureServiceBus`, connect both registered consumers using distinct names.

```csharp
cfg.SubscriptionEndpoint<OrderSubmitted>("billing", endpoint =>
    endpoint.ConfigureConsumer<BillingOrderSubmittedConsumer>(context));
cfg.SubscriptionEndpoint<OrderSubmitted>("fulfillment", endpoint =>
    endpoint.ConfigureConsumer<FulfillmentOrderSubmittedConsumer>(context));
```

**Check:** One publish reaches both subscriptions. For a filtered subscription forwarded to a queue, see [filtered forwarding](masstransit-azure-filtered-subscription.md).

Source: [MassTransit Azure Service Bus subscriptions](https://masstransit.massient.com/configuration/transports/azure-service-bus).
