# Thin HTTP API: translate at the boundary

**Use** an endpoint to bind and validate a request DTO, call a use case, and map its result to a response DTO and status. Business decisions stay in the use case or domain.

**Avoid:** Run SQL from the handler, enforce a domain rule there, or serialize the application result directly.

**Use:** Map explicitly. In the product endpoint, the response DTO is owned by the API.

```csharp
var result = await useCases.CreateAsync(request.Name, request.PriceInCents, cancellationToken);
return result switch
{
    { Status: CreateProductStatus.Created, Product: { } product } =>
        Results.CreatedAtRoute("GetProduct", new { id = product.Id }, ToResponse(product)),
    { Status: CreateProductStatus.InvalidProduct } => Results.UnprocessableEntity(),
    _ => throw new InvalidOperationException("Unhandled product creation result.")
};
```

**Check:** A non-HTTP caller gets the same business decision. See [request validation](fluentvalidation-request-validation.md) and the [complete HTTP adapter](../../examples/product-component/api.md).
