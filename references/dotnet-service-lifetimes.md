# .NET DI: choose a service lifetime

**Use** scoped for one request or unit of work, transient for inexpensive independent instances, and singleton for safely shared state or services. A long-lived service must not retain a shorter-lived instance past its intended lifetime.

**Avoid:** Register as singleton a use case that retains the current request's `IOrderStore`.

**Use:**

```csharp
builder.Services.AddScoped<IOrderStore, SqlOrderStore>();
builder.Services.AddScoped<PlaceOrder>();
```

**Check:** Follow dependencies transitively and verify scopes are not captured by singletons. For a singleton worker, create a [scope around each work item](dotnet-worker-scopes.md).

Source: [Microsoft: .NET service lifetimes](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/service-lifetimes).
