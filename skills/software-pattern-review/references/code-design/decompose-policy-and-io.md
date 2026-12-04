# Decomposition: separate decisions from I/O

**Use** an explicit input for each business decision. Let the use case fetch inputs, apply policy, and carry out the result.

**Avoid:** Query storage, read the clock, decide eligibility, and write state inside one indivisible method.

**Use:** Extract the rule so a caller can test it without storage or a clock.

```csharp
static bool IsWithinReturnWindow(DateOnly deliveredOn, DateOnly today) =>
    today.DayNumber - deliveredOn.DayNumber <= 30;
```

In this refactoring, the use case supplies the agreed business date. Preserve existing behavior while extracting; deciding how to treat a future delivery date is a separate change.

**Check:** Test day 30 and day 31 directly, then exercise a [complete return operation](../../examples/return-window.md) to verify that only the allowed path writes.

Source: [Mark Seemann, Functional architecture is Ports and Adapters](https://blog.ploeh.dk/2016/03/18/functional-architecture-is-ports-and-adapters/).
