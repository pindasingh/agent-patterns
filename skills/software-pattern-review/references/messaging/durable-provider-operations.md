# Durable operations against external providers

**Type:** architecture pattern. **Applies to:** external mutations that can outlive the initiating request or return an ambiguous result.

Persist an operation and return its identifier before calling a provider asynchronously. Record the provider outcome independently of the connection that initiated the request. Commit each terminal outcome and its notification event in the same local transaction.

**Avoid:** Report success when a request enters the queue. After a timeout, send a fresh request with a new ID. Send the notification in a separate one-off call after committing the outcome.

**Use:** Keep one durable operation ID. Publish the operation through a transactional outbox, retry the dispatcher, and deduplicate handlers against that ID. At the provider boundary, use its idempotency key or a reliable lookup by client reference. When the provider's response is ambiguous, reconcile before retrying unless the provider guarantees that replay is safe.

| Provider outcome | Application response |
| --- | --- |
| Acceptance with a provider reference | Record confirmation and an outcome event in one transaction. |
| Definitive rejection | Record failure and an outcome event. Retain the current resource when an attempted replacement failed. |
| Timeout after submitting | Keep the operation pending while checking provider state. Escalate cases where a safe outcome cannot be determined. |

Use Azure Service Bus duplicate detection with a stable `MessageId` where it fits. The broker deduplication window has a finite duration, so keep application-level deduplication and test a replay outside that window. For an HTTP caller, use the status resource and retry guidance from the Asynchronous Request-Reply pattern. For MCP, return an operation ID and expose a read tool the client can call later. The notification worker delivers independently using a stable outcome event ID.

**Review:** Interrupt the response after a provider accepts a write and restart the worker. The application should resolve the operation without creating a second provider reservation or duplicate visible notification. Also test a rejection after a replacement request, a failed delivery, and a provider with no safe reconciliation capability.

Sources: [Azure Asynchronous Request-Reply](https://learn.microsoft.com/en-us/azure/architecture/patterns/asynchronous-request-reply) · [Microsoft transactional outbox](https://learn.microsoft.com/en-us/power-platform/architecture/reference-architectures/transactional-outbox-pattern) · [Azure Service Bus duplicate detection](https://learn.microsoft.com/en-us/azure/service-bus-messaging/duplicate-detection)
