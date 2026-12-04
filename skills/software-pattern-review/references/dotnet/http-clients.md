# Outbound HTTP: put the remote API behind a typed client

**Use** an application-owned interface for the capability and a typed HTTP adapter in Infrastructure. The adapter owns remote URLs, wire DTOs, and translation; the host owns configuration.

**Avoid:** Parse HTTP status codes or remote JSON in a business use case, or keep a factory-created typed client in a singleton.

**Use:** Register the client once and inject the application interface.

```csharp
builder.Services.AddHttpClient<ICatalog, CatalogClient>(client =>
    client.BaseAddress = catalogBaseUri);
```

For a singleton caller, inject `IHttpClientFactory` and create a named client as needed. See the [complete client](../../examples/catalog-http-client.md) for response translation and cancellation.

**Check:** A documented `404` maps to absence; other outcomes match the upstream contract. Preserve relative paths when the base URI contains a path prefix.

Source: [Microsoft: IHttpClientFactory](https://learn.microsoft.com/en-us/dotnet/core/extensions/httpclient-factory).
