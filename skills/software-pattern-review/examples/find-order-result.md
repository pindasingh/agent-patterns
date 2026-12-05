# C#: return explicit results for expected outcomes

**Type:** error-handling design pattern. **Example targets:** .NET 11 and .NET 10. No .NET 11-specific API is required.

Never use exceptions to choose the next step for an expected outcome. Validation failures, a missing record, and a rejected state transition are normal outcomes even when they are unsuccessful. Use a `Try` method for two outcomes, an enum when the status is all callers need, or a small result type when success or failure carries data. Prefer a named result with an enum `Status` and typed payloads over a `KeyValuePair` or a string callers must parse. Reuse an adequate local result type; a new library or generic abstraction is unnecessary.

In this example, the application returns either the requested order summary or an explicit missing result. The factories keep a successful result paired with the value it promises.

```csharp
public enum FindOrderStatus { Found, NotFound }

public sealed record OrderSummary(Guid Id, string Number);

public sealed record FindOrderResult
{
    private FindOrderResult(FindOrderStatus status, OrderSummary? order, string? errorCode)
    {
        Status = status;
        Order = order;
        ErrorCode = errorCode;
    }

    public FindOrderStatus Status { get; }
    public OrderSummary? Order { get; }
    public string? ErrorCode { get; }

    public static FindOrderResult Found(OrderSummary order)
    {
        ArgumentNullException.ThrowIfNull(order);
        return new(FindOrderStatus.Found, order, null);
    }

    public static FindOrderResult NotFound() =>
        new(FindOrderStatus.NotFound, null, "order_not_found");

    public static FindOrderResult FromLookup(OrderSummary? order) =>
        order is null ? NotFound() : Found(order);
}
```

At an ASP.NET Core boundary, translate the result into a response. Other adapters can make their own decision from the same application contract.

```csharp
public static class FindOrderResponse
{
    public static IResult ToHttp(FindOrderResult result) => result switch
    {
        { Status: FindOrderStatus.Found, Order: { } order } => Results.Ok(order),
        { Status: FindOrderStatus.NotFound, ErrorCode: { } code } =>
            Results.NotFound(new { code }),
        _ => throw new InvalidOperationException("Unhandled order lookup result.")
    };
}
```

The fallback signals a programming error if the result contract or mapping changes. It does not handle any expected outcome. Let unexpected infrastructure failures and cancellation propagate to the appropriate boundary; configure centralized exception handling for unexpected HTTP errors. Never convert a database outage into a `NotFound` result or return raw exception details to clients.

**Review:** Trace every expected failure from the normal entry point. A caller catching an exception to decide whether an order exists is a smell. Verify each status and its boundary response, and verify that cancellation and unexpected faults are not disguised as business failures. See the [rich domain model](../references/domain-modeling/rich-domain-model.md) for the simpler enum-only form.

Sources: [Microsoft: handle common conditions without exceptions](https://learn.microsoft.com/en-us/dotnet/standard/exceptions/best-practices-for-exceptions#handle-common-conditions-to-avoid-exceptions), [C# switch expressions](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/switch-expression), [ASP.NET Core error handling](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/error-handling?view=aspnetcore-10.0).
