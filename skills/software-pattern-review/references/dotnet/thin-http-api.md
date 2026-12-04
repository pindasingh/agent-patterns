# ASP.NET Core: thin HTTP APIs and request validation

**Type:** stack-specific integration pattern. **Example targets:** .NET 11 and .NET 10, FluentValidation 12.1.1.

The API owns request binding, HTTP validation, mapping, and HTTP responses. Use dedicated request and response DTOs; never serialize a domain entity, SQL row, or application result as the HTTP contract. Invoke a use case for behavior. Keep business rules in the application or domain where they also apply to non-HTTP callers.

`AddValidatorsFromAssemblyContaining<T>()` discovers validators and registers `IValidator<TRequest>` implementations. Registration alone does not execute them. In Minimal APIs, attach an endpoint filter to validate the bound request before the handler, or explicitly call `ValidateAsync` from the endpoint if only one route needs it. Prefer async-capable validation; legacy MVC automatic validation is synchronous and does not work for Minimal APIs.

```csharp
using FluentValidation;

namespace Catalog.Api;

public sealed record CreateProductRequest(string Name, long PriceInCents);
public sealed record ProductResponse(Guid Id, string Name, long PriceInCents, bool IsDiscontinued);

public sealed class CreateProductRequestValidator : AbstractValidator<CreateProductRequest>
{
    public CreateProductRequestValidator()
    {
        RuleFor(request => request.Name).NotEmpty().MaximumLength(120);
    }
}

public sealed class ValidateRequest<TRequest>(IValidator<TRequest> validator) : IEndpointFilter
    where TRequest : class
{
    public async ValueTask<object?> InvokeAsync(
        EndpointFilterInvocationContext context, EndpointFilterDelegate next)
    {
        // Apply this filter to endpoints with exactly one bound TRequest argument.
        var request = context.Arguments.OfType<TRequest>().Single();
        var result = await validator.ValidateAsync(request, context.HttpContext.RequestAborted);
        if (result.IsValid)
            return await next(context);

        var errors = result.Errors.GroupBy(error => error.PropertyName).ToDictionary(
            group => group.Key,
            group => group.Select(error => error.ErrorMessage).ToArray());
        return Results.ValidationProblem(errors);
    }
}
```

The endpoints use `ProductUseCases` from the [component example](../architecture/component-boundaries.md). The API validates the shape of the name; the domain still enforces name and price rules. The example uses route names to generate the `Location` header for a newly created product.

```csharp
using Catalog.Application;

namespace Catalog.Api;

public static class ProductEndpoints
{
    public static void MapProductEndpoints(this WebApplication app)
    {
        app.MapGet("/products/{id:guid}", async (
            Guid id, ProductUseCases useCases, CancellationToken cancellationToken) =>
        {
            var product = await useCases.FindAsync(id, cancellationToken);
            return product is null ? Results.NotFound() : Results.Ok(ToResponse(product));
        }).WithName("GetProduct");

        app.MapPost("/products", async (
            CreateProductRequest request, ProductUseCases useCases, CancellationToken cancellationToken) =>
        {
            var result = await useCases.CreateAsync(request.Name, request.PriceInCents, cancellationToken);
            return result switch
            {
                { Status: CreateProductStatus.Created, Product: { } product } =>
                    Results.CreatedAtRoute("GetProduct", new { id = product.Id }, ToResponse(product)),
                { Status: CreateProductStatus.InvalidProduct } =>
                    Results.Problem(statusCode: 422, title: "The product does not meet business rules."),
                _ => throw new InvalidOperationException("Unhandled product creation result.")
            };
        }).AddEndpointFilter<ValidateRequest<CreateProductRequest>>();
    }

    private static ProductResponse ToResponse(ProductView product) =>
        new(product.Id, product.Name, product.PriceInCents, product.IsDiscontinued);
}
```

The host references `FluentValidation.DependencyInjectionExtensions` and wires the pieces together in its composition root:

```csharp
using Catalog.Api;
using Catalog.Application;
using Catalog.Infrastructure;
using FluentValidation;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddValidatorsFromAssemblyContaining<CreateProductRequestValidator>();
builder.Services.AddScoped<ProductUseCases>();
var connectionString = builder.Configuration.GetConnectionString("Catalog")
    ?? throw new InvalidOperationException("Catalog connection string is required.");
builder.Services.AddScoped<IProductStore>(_ => new SqlProductStore(connectionString));

var app = builder.Build();
app.MapProductEndpoints();
app.Run();
```

**Review:** Send an invalid request and check the use case is not called. Then send a well-formed request that breaks a domain rule and check the business result maps to HTTP. Verify the response and `Location` on success. No handler should contain SQL or business decisions.

Sources: [FluentValidation for ASP.NET Core](https://docs.fluentvalidation.net/en/latest/aspnet.html), [asynchronous validation](https://docs.fluentvalidation.net/en/latest/async.html), [ASP.NET Core endpoint filters](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/minimal-apis/min-api-filters?view=aspnetcore-10.0).
