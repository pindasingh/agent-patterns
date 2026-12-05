# .NET background workers: scope each unit of work

**Use** an explicit scope inside a singleton `BackgroundService` when work needs scoped collaborators. Await the operation before disposing the scope.

**Avoid:** Constructor-inject a scoped use case directly into the singleton or start unawaited work in the scope.

**Use:** Inject `IServiceScopeFactory` into the worker.

```csharp
await using var scope = scopeFactory.CreateAsyncScope();
var dispatch = scope.ServiceProvider.GetRequiredService<DispatchOrders>();
await dispatch.RunAsync(stoppingToken);
```

**Check:** Each work item uses its own appropriate scope. Cancellation flows through and asynchronous disposal follows completion.

Source: [Microsoft: use scoped services within a BackgroundService](https://learn.microsoft.com/en-us/dotnet/core/extensions/scoped-service).
