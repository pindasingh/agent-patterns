# Temporal coupling: remove hidden setup steps

**Type:** code smell. **Example:** C# on .NET 11 and .NET 10.

Require the inputs needed for a usable object at creation.

**Avoid:** Allow `CountDays` before the caller invokes `Initialize`.

```csharp
public sealed class MutableStay
{
    private DateOnly? _start;
    private DateOnly? _end;

    public void Initialize(DateOnly start, DateOnly end)
    {
        _start = start;
        _end = end;
    }

    public int CountDays() =>
        _end!.Value.DayNumber - _start!.Value.DayNumber;
}
```

**Use:** Create the range with required inputs, return failure for invalid dates, and keep it immutable.

```csharp
public sealed class Stay
{
    private Stay(DateOnly start, DateOnly end)
    {
        Start = start;
        End = end;
    }

    public DateOnly Start { get; }
    public DateOnly End { get; }
    public int Days => End.DayNumber - Start.DayNumber;

    public static Stay? TryCreate(DateOnly start, DateOnly end) =>
        end > start ? new Stay(start, end) : null;
}
```

If input is already valid and guaranteed by the caller, a constructor may be enough. When real business states have an order, keep that sequence inside the domain: for example, an order can only be shipped after it is paid. The goal is to remove hidden setup requirements, not business transitions.

**Review:** Instantiate the object and inspect what operations its public API allows immediately. Check that all successfully created instances are usable and that invalid input returns an explicit result.

Source: [Mark Seemann, Design Smell: Temporal Coupling](https://blog.ploeh.dk/2011/05/24/DesignSmellTemporalCoupling/).
