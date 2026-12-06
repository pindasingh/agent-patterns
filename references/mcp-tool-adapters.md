# ASP.NET Core MCP tools as application adapters

**Type:** implementation pattern. **Verified stack:** .NET 10 and C# MCP SDK 2.4.1.

Expose the same application operation to an MCP tool and an HTTP endpoint when users can act through either interface. Keep permission checks, idempotency and business rules in the shared operation. Each adapter owns its input schema and translates the result for its caller.

**Avoid:** Put availability and duplicate-request rules in an MCP method, then repeat them in a web handler.

**Use:** Register tools and Streamable HTTP with `ModelContextProtocol.AspNetCore`. Return structured results with explicit business states. Apply read-only, destructive, idempotent and open-world annotations according to the operation's actual behaviour. Treat annotations as client hints and enforce permission checks at the application boundary.

```csharp
builder.Services.AddMcpServer()
    .WithHttpTransport()
    .WithTools<ReservationTools>();

// Map after building the ASP.NET Core app.
app.MapMcp("/mcp");
```

A tool can map a typed result into fields such as `operationId` and `status`. A web adapter can return HTTP 202 with a status URL for the same accepted operation. Keep request IDs stable on replay and include the affected record's version on changes that act on previously reviewed details.

**Review:** Call the MCP tool and the web handler against the same data. Verify that writes honour the same rules and are visible from both surfaces. Test initialize, tool discovery, representative calls and errors using the SDK version and MCP client intended for deployment.

Sources: [Microsoft's C# MCP quickstart](https://learn.microsoft.com/en-us/dotnet/ai/quickstarts/build-mcp-server) · [ASP.NET Core MCP SDK](https://csharp.sdk.modelcontextprotocol.io/) · [MCP tools](https://modelcontextprotocol.io/specification/2025-11-25/server/tools)
