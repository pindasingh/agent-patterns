# Composition root: wire dependencies at the host

**Use** `Program.cs`, or registration methods called from it, to select implementations and build the object graph. Application classes receive their dependencies through constructors.

**Avoid:** Assemble infrastructure or call `GetRequiredService` inside a use case.

**Use:**

```csharp
builder.Services.AddScoped<IOrderStore, SqlOrderStore>();
builder.Services.AddScoped<PlaceOrder>();
```

The example assumes the SQL adapter’s own dependencies are registered as part of host setup. Registration factories can resolve dependencies here; application code need not see the container.

**Check:** The use case can be built with a test adapter without starting the host.

Source: [Mark Seemann, Composition Root](https://blog.ploeh.dk/2011/07/28/CompositionRoot/).
