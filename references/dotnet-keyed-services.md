# .NET keyed DI: choose one of several implementations

**Use** an unkeyed registration for a single default. Use a concrete key when the host must pick one of several implementations of the same interface. Keyed DI arrived in .NET 8.

**Avoid:** Resolve from a general-purpose service provider inside application code, or use `KeyedService.AnyKey` to select one service.

**Use:** Keep the key at the host.

```csharp
builder.Services.AddKeyedScoped<IOrderTransport, PartnerOrderTransport>("partner");
builder.Services.AddKeyedScoped<IOrderTransport, SandboxOrderTransport>("sandbox");
builder.Services.AddScoped<DispatchOrders>(services =>
    new DispatchOrders(services.GetRequiredKeyedService<IOrderTransport>("partner")));
```

A host-owned constructor can use `[FromKeyedServices("partner")]` instead. Starting with .NET 10, a singular lookup with `AnyKey` throws and a plural lookup with `AnyKey` excludes fallback registrations. Use `AnyKey` for fallback registration rather than selection.

**Check:** Verify which implementation the real entry point gets.

Sources: [.NET 8 keyed services](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-8/runtime#keyed-di-services), [.NET 10 `AnyKey` behavior](https://learn.microsoft.com/en-us/dotnet/core/compatibility/extensions/10.0/getkeyedservice-anykey).
