# Rich domain model: enforce a rule in the entity that owns it

**Use** domain methods to enforce state transitions. Application loads, calls, and saves; the domain decides whether the change is valid.

**Avoid:** Expose a public status setter and repeat the confirmation rule in each handler.

**Use:** Inside `Order`, protect confirmation and return an explicit result.

```csharp
public ConfirmOrderStatus Confirm()
{
    if (Status != OrderStatus.Draft)
        return ConfirmOrderStatus.OrderAlreadyConfirmed;
    if (_lines.Count == 0)
        return ConfirmOrderStatus.NoLines;

    Status = OrderStatus.Confirmed;
    return ConfirmOrderStatus.Confirmed;
}
```

**Check:** A rejected operation leaves state unchanged, and the rule holds without a host or database. See the [complete order entity](../../examples/order-aggregate.md) and [when to add a Domain project](when-to-add-a-domain.md).
