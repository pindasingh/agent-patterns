# MassTransit: keep automatic topology from bypassing an explicit route

`ConfigureConsumeTopology = false` disables the receive endpoint's automatic subscriptions or bindings for its consumer message types. It does not create a route, change publish topology, or split consumers sharing an endpoint.

- [Azure Service Bus: filtered forwarding subscription](masstransit-azure-filtered-subscription.md)
- [RabbitMQ: routing-key binding](masstransit-rabbitmq-routing-key.md)

For independent subscribers, see [publish/subscribe](masstransit-publish-subscribe.md) or [named Azure subscriptions](masstransit-azure-topic-subscribers.md).
