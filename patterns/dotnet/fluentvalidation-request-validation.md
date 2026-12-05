# FluentValidation: run request validation before a Minimal API handler

**Use** assembly scanning to register `IValidator<TRequest>`, then attach an endpoint filter that awaits `ValidateAsync` on the bound DTO. Example: FluentValidation 12 on .NET 10 and 11.

**Avoid:** Assume that registration runs validation, or use the legacy synchronous MVC auto-validation pipeline for a Minimal API.

**Use:** Register the validator in the host and attach the filter to the route.

```csharp
builder.Services.AddValidatorsFromAssemblyContaining<CreateProductRequestValidator>();
// After building the app:
app.MapPost("/products", CreateProduct)
    .AddEndpointFilter<ValidateRequest<CreateProductRequest>>();
```

The filter passes `HttpContext.RequestAborted`, returns `Results.ValidationProblem` for invalid input, and calls the handler only on success. See the [complete filter and DTO](../../examples/product-component/api.md).

**Check:** A malformed request returns a validation response without invoking the use case. Business rules still run below HTTP.

Source: [FluentValidation: ASP.NET Core and Minimal APIs](https://docs.fluentvalidation.net/en/latest/aspnet.html).
