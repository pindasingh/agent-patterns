# Ambient Context: pass business context explicitly

**Type:** DI anti-pattern. **Example:** C# on .NET 11 and .NET 10.

A hidden clock, global current user, or mutable static business setting makes the same call produce different results with no visible change in inputs. Here the expiration rule cannot be exercised at the exact deadline without controlling the environment.

```csharp
public sealed record ImplicitHold(DateTimeOffset ExpiresAt)
{
    public bool IsExpired() => DateTimeOffset.UtcNow >= ExpiresAt;
}
```

Pass the relevant value to the rule. The calling use case obtains a clock through an explicit dependency and reads it once per decision. Register `TimeProvider.System` in production; a test can supply a fixed clock or call the rule directly.

```csharp
public sealed record Hold(DateTimeOffset ExpiresAt)
{
    public bool IsExpiredAt(DateTimeOffset now) => now >= ExpiresAt;
}

public sealed class CheckHold(TimeProvider clock)
{
    public bool IsExpired(Hold hold) => hold.IsExpiredAt(clock.GetUtcNow());
}
```

Read framework context at the boundary and pass the business data needed by the operation. An HTTP adapter can read the authenticated caller and pass their ID, for example. Framework-managed tracing and logging context are separate infrastructure concerns; do not use hidden context to provide business inputs.

**Review:** Identify where the time, caller, locale, or configuration comes from. Test exactly at the deadline and just before it. If tests must mutate global state to exercise the rule, look for an explicit input or dependency.

Source: [Steven van Deursen and Mark Seemann, *Dependency Injection: Principles, Practices, Patterns*, §5.3](https://www.manning.com/books/dependency-injection-principles-practices-patterns).
