# Constrained Construction: keep activation rules at the boundary

**Type:** DI anti-pattern. **Example:** C# on .NET 11 and .NET 10.

Keep framework activation constraints at the boundary so required dependencies remain visible.

**Avoid:** Force use cases to implement a parameterless constructor.

```csharp
public interface IReportJob
{
    Task RunAsync(CancellationToken cancellationToken);
}

public static class ParameterlessJobActivator
{
    public static Task RunAsync<T>(CancellationToken cancellationToken)
        where T : IReportJob, new() =>
        new T().RunAsync(cancellationToken);
}
```

**Use:** Accept an already composed object. The host can construct it with DI or plain `new`.

```csharp
public interface IReportGenerator
{
    Task GenerateAsync(CancellationToken cancellationToken);
}

public sealed class DailyReportJob(IReportGenerator generator) : IReportJob
{
    public Task RunAsync(CancellationToken cancellationToken) =>
        generator.GenerateAsync(cancellationToken);
}

public static class JobRunner
{
    public static Task RunAsync(IReportJob job, CancellationToken cancellationToken) =>
        job.RunAsync(cancellationToken);
}
```

If a framework owns activation, use its DI or factory hook. If it has none, keep its parameterless object as an adapter at the integration boundary. Avoid giving the application a service locator or a partially initialized object to satisfy the framework.

**Review:** Locate the actual activation point. Check that application classes avoid framework constructor constraints and that required dependencies are supplied before an operation runs.

Source: [Steven van Deursen and Mark Seemann, *Dependency Injection: Principles, Practices, Patterns*, §5.4](https://www.manning.com/books/dependency-injection-principles-practices-patterns).
