# Hosting an authenticated remote MCP server on Azure

**Type:** deployment pattern. **Applies to:** an application-owned Streamable HTTP MCP server exposed to remote agents.

Use Azure App Service's bring-your-own MCP server model when the application owns its tool schemas or permission rules. Run the SDK endpoint alongside the app and configure an OAuth issuer and discovery flow supported by the target MCP clients.

**Avoid:** Proxy an unauthenticated development endpoint to the public internet. Treat a tool argument or tool annotation as proof of identity, ownership or approval. Buffer Streamable HTTP responses at the gateway.

**Use:** Require HTTPS and verify token issuer, audience, delegated scope and application-level resource ownership. Bind sensitive writes to a reviewed action and authenticated principal. Keep downstream credentials separate from the agent's access token. Use API Management for gateway policies when there is a gateway requirement, preserving the streaming response and protected-resource discovery.

For clients using the 2025-11-25 MCP authorization flow, verify discovery through the protected-resource metadata and the supported client registration flow. When clients and servers support multiple protocol revisions, test discovery and tools for each negotiated path in use.

**Review:** Connect a real client through the deployed hostname. Test OAuth discovery and token acquisition, then tool listing and calls. Verify that an expired or wrong-audience token fails, and verify that a valid token for one account cannot act on another account's record. Inspect gateway diagnostics to ensure that they preserve streaming and omit sensitive payloads.

Sources: [Azure App Service MCP hosting](https://learn.microsoft.com/en-us/azure/app-service/scenario-ai-model-context-protocol-server) · [Azure App Service MCP authorization](https://learn.microsoft.com/en-us/azure/app-service/configure-authentication-mcp) · [Azure API Management for existing MCP servers](https://learn.microsoft.com/en-us/azure/api-management/expose-existing-mcp-server) · [MCP authorization, 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization)
