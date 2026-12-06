# Property injection: allow a safe optional extension

**Use** an optional property only when the object works correctly without it. Supply a safe local default and prefer `init` when it need not change later.

**Avoid:** Make a caller remember to assign a required repository, authorizer, or other collaborator after construction.

**Use:** An optional diagnostic sink can default to a no-op logger.

```csharp
using Microsoft.Extensions.Logging;
using Microsoft.Extensions.Logging.Abstractions;

public sealed class ReportDiagnostics
{
    public ILogger<ReportDiagnostics> Logger { get; init; } = NullLogger<ReportDiagnostics>.Instance;
    public void ReportWritten() => Logger.LogDebug("Report written.");
}
```

**Check:** The operation works immediately with the default. Use [constructor injection](constructor-injection.md) for required collaborators.
