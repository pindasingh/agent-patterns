# C# result pattern: return expected outcomes explicitly

**Use** an enum when the caller needs only the status. Use a small typed result with the status and payload when the caller also needs a value or an error code.

**Avoid:** Throw and catch an exception to decide whether an ordinary lookup found an order.

**Use:** Return `Found` or `NotFound` and translate at the boundary. Keep state valid with named result factories, as in the [complete C# example](../../examples/find-order-result.md).

```csharp
return result switch
{
    { Status: FindOrderStatus.Found, Order: { } order } => Results.Ok(order),
    { Status: FindOrderStatus.NotFound } => Results.NotFound(),
    _ => throw new InvalidOperationException("Unhandled order lookup result.")
};
```

**Check:** Every expected status returns without throwing. Unexpected faults and cancellation retain their separate behavior.

Source: [Microsoft: handle common conditions to avoid exceptions](https://learn.microsoft.com/en-us/dotnet/standard/exceptions/best-practices-for-exceptions#handle-common-conditions-to-avoid-exceptions).
