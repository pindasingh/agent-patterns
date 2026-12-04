# MassTransit: receive RabbitMQ messages by routing key

**Use** a direct message exchange, an explicit routing-key binding, and `ConfigureConsumeTopology = false` on the receiving endpoint. Example: MassTransit 8.5.10.

**Avoid:** Leave an automatic message binding alongside an explicit keyed binding when the key should control delivery.

**Use:** Keep the exchange type and key consistent on publisher and receiver.

```csharp
// Publisher topology
cfg.Publish<OrderSubmitted>(exchange => exchange.ExchangeType = RabbitMQ.Client.ExchangeType.Direct);

// Receiver topology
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

Publish using `context => context.SetRoutingKey("billing")`.

**Check:** Test matching and nonmatching keys. Inspect the actual broker for old bindings; changing configuration does not remove them.

Source: [MassTransit RabbitMQ bindings](https://masstransit.massient.com/configuration/transports/rabbitmq).
