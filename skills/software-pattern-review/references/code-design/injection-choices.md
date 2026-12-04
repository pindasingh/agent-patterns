# Constructor, method, and property injection

**Type:** dependency injection design patterns. **Example:** C# on .NET 11 and .NET 10.

Use constructor injection for collaborators required by an instance. Use method injection when the caller supplies a collaborator for this particular operation, such as a destination selected at runtime. In this example the source is required for every export, while the writer is selected for the invocation. A report ID is ordinary method input rather than a collaborator.

```csharp
public interface IReportSource
{
    Task<string> ReadAsync(Guid reportId, CancellationToken cancellationToken);
}

public interface IReportWriter
{
    Task WriteAsync(string content, CancellationToken cancellationToken);
}

public sealed class ExportReport(IReportSource source)
{
    public async Task ExecuteAsync(
        Guid reportId, IReportWriter writer, CancellationToken cancellationToken)
    {
        var content = await source.ReadAsync(reportId, cancellationToken);
        await writer.WriteAsync(content, cancellationToken);
    }
}
```

Reserve property injection for a genuinely optional extension point with a safe local default. For example, a diagnostic sink on a reusable tool may default to a no-op logger. Never put a required authorization check or repository behind an optional property. Prefer `init` when callers may configure the extension at creation but should not swap it later.

```csharp
using Microsoft.Extensions.Logging;
using Microsoft.Extensions.Logging.Abstractions;

public sealed class ReportDiagnostics
{
    public ILogger<ReportDiagnostics> Logger { get; init; } = NullLogger<ReportDiagnostics>.Instance;

    public void ReportWritten() => Logger.LogDebug("Report written.");
}
```

**Review:** Check that construction declares the dependencies needed for a usable instance. For a method dependency, identify why it varies per call. For an optional property, exercise behavior without setting it. If a required property or setup method must be called first, see [temporal coupling](temporal-coupling.md).

Source: [Steven van Deursen and Mark Seemann, *Dependency Injection: Principles, Practices, Patterns*, §§4.2–4.5](https://www.manning.com/books/dependency-injection-principles-practices-patterns).
