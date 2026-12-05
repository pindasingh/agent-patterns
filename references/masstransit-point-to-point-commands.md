# MassTransit: send a point-to-point command

**Type:** messaging pattern. **Example:** MassTransit 8.5.10, RabbitMQ transport.

Use a command when one logical owner is asked to perform work. Give the command a destination queue and use `Send` to that address. Replicas of the owner consume from the same queue and compete for each message. Redelivery is possible, so the command's business effect should tolerate duplicates. Keep the sender and receiving endpoint on the same address convention.

```csharp
// Shared contract and explicit destination name.
public sealed record SubmitOrder(Guid OrderId);

public static class OrderQueues
{
    public const string Submit = "submit-order";
}
```

```csharp
// Receiving host: existing class SubmitOrderConsumer implements IConsumer<SubmitOrder>.
builder.Services.AddMassTransit(x =>
{
    x.AddConsumer<SubmitOrderConsumer>();
    x.UsingRabbitMq((context, cfg) =>
    {
        cfg.ReceiveEndpoint(OrderQueues.Submit, endpoint =>
        {
            endpoint.ConfigureConsumeTopology = false;
            endpoint.ConfigureConsumer<SubmitOrderConsumer>(context);
        });
    });
});
```

```csharp
// Producer: obtain ISendEndpointProvider through DI.
var endpoint = await sendEndpointProvider.GetSendEndpoint(new Uri($"queue:{OrderQueues.Submit}"));
await endpoint.Send(new SubmitOrder(orderId), cancellationToken);
```

This example uses the default local RabbitMQ host; configure real broker settings in the host. The command queue accepts addressed sends; disabling consume topology avoids automatically subscribing it to publishes of the command contract. If sending from inside a consumer, obtain the destination from its `ConsumeContext` to preserve message context.

**Review:** Check that the producer sends to the exact destination, that one logical owner defines behavior for it, and that all replicas use the same queue. Verify a broker-backed send reaches that queue and that redelivery does not duplicate the effect. See [publish/subscribe](masstransit-publish-subscribe.md) for independent listeners.

Sources: [MassTransit producers](https://masstransit.massient.com/concepts/producers), [consumer registration](https://masstransit.massient.com/configuration/consumers).
