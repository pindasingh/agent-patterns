# .NET: outbound HTTP clients

**Type:** integration pattern. **Example targets:** .NET 11 and .NET 10 with `IHttpClientFactory`.

When a use case calls an external system, let Application own an interface in business terms. Infrastructure implements it with a typed HTTP client and keeps the remote endpoints, wire DTOs, and response translation there. Register it once from the host and configure the URL there. Callers receive application data and pass cancellation; they do not manage HTTP responses or know status codes. A single upstream with several related operations normally needs one typed client, not one client per route.

```csharp
// Application
public sealed record Product(Guid Id, string Name);

public interface ICatalog
{
    Task<Product?> FindAsync(Guid id, CancellationToken cancellationToken);
}
```

```csharp
// Infrastructure (references Application)
using System.Net;
using System.Net.Http.Json;

public sealed class CatalogClient(HttpClient http) : ICatalog
{
    public async Task<Product?> FindAsync(Guid id, CancellationToken cancellationToken)
    {
        using var response = await http.GetAsync($"products/{id:D}", cancellationToken);
        if (response.StatusCode == HttpStatusCode.NotFound)
            return null;

        response.EnsureSuccessStatusCode();
        var item = await response.Content.ReadFromJsonAsync<CatalogProduct>(
            cancellationToken: cancellationToken)
            ?? throw new InvalidDataException("The catalog returned an empty product.");
        return new Product(item.Id, item.Name);
    }

    private sealed record CatalogProduct(Guid Id, string Name);
}
```

```csharp
// Host composition root
var catalogUrl = builder.Configuration["Catalog:BaseUrl"]
    ?? throw new InvalidOperationException("Catalog:BaseUrl is required.");
builder.Services.AddHttpClient<ICatalog, CatalogClient>(client =>
    client.BaseAddress = new Uri(catalogUrl, UriKind.Absolute));
```

Configure a trailing slash on a base URL that includes a path prefix (e.g. `https://catalog.example/api/`) so relative requests keep that prefix. Treat only the documented product `404` as absence; other failures are errors. Add retries only after checking the upstream's semantics, particularly for writes.

**Review:** Do not register `CatalogClient` again for `ICatalog` or capture the typed client in a singleton. For singleton callers, inject `IHttpClientFactory` and create a named client as needed, or use an intentionally long-lived client with `SocketsHttpHandler.PooledConnectionLifetime`. Check cancellation, URL resolution, missing-resource behavior, and disposal using a controlled HTTP boundary.

Sources: [Microsoft: `IHttpClientFactory`](https://learn.microsoft.com/en-us/dotnet/core/extensions/httpclient-factory), [HTTP client lifetime guidelines](https://learn.microsoft.com/en-us/dotnet/fundamentals/networking/http/httpclient-guidelines).
