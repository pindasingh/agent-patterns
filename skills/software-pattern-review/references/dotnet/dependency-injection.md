# .NET: dependency injection

**Type:** stack-specific implementation pattern. **Example targets:** .NET 11 and .NET 10. Keyed service registration was introduced in .NET 8.

Register dependencies at the host's composition root, usually `Program.cs` or feature registration methods called from it. Use constructor injection so each application's service requirements are visible. Use scoped lifetime for one unit of work (an ASP.NET Core request or an explicit worker scope), transient for inexpensive independent instances, and singleton for shared, thread-safe services. The consuming service must not keep a dependency longer than its intended scope.

Use unkeyed registration by default. Use keyed services when one interface has multiple implementations and a caller needs a specific one. This example keeps the key in host wiring; `DispatchOrders` declares a plain constructor dependency on `IOrderTransport`.

```csharp
// Program.cs. Names represent existing application and infrastructure types.
builder.Services.AddKeyedScoped<IOrderTransport, PartnerOrderTransport>("partner");
builder.Services.AddKeyedScoped<IOrderTransport, SandboxOrderTransport>("sandbox");
builder.Services.AddScoped<DispatchOrders>(services =>
    new DispatchOrders(services.GetRequiredKeyedService<IOrderTransport>("partner")));
```

At a host-owned injection site, `[FromKeyedServices("partner")]` is another way to select the implementation. Use a concrete key in either form. Starting with .NET 10, singular `GetKeyedService` with `KeyedService.AnyKey` throws, and plural lookup with `AnyKey` does not return fallback registrations. `AnyKey` is for fallback registration; it is not a portable service selector.

An `IHostedService` is singleton. For each work item create and dispose a scope; await the work within that scope:

```csharp
// Inside a BackgroundService that receives IServiceScopeFactory in its constructor.
await using var scope = scopeFactory.CreateAsyncScope();
var dispatch = scope.ServiceProvider.GetRequiredService<DispatchOrders>();
await dispatch.RunAsync(stoppingToken);
```

**Review:** Trace construction from the host. Look for singleton-to-scoped capture, scopes disposed before asynchronous work completes, duplicate registrations that override a configured binding, and service-provider lookup in business logic. When registering multiple implementations, verify which one the actual entry point resolves. See [injection choices](../code-design/injection-choices.md) for collaborators that vary per call or are genuinely optional.

Sources: [DI overview and scopes](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/overview), [.NET 8 keyed DI](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-8/runtime#keyed-di-services), [.NET 10 `AnyKey` changes](https://learn.microsoft.com/en-us/dotnet/core/compatibility/extensions/10.0/getkeyedservice-anykey).
