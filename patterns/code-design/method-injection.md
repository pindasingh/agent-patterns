# Method injection: supply a collaborator for one operation

**Use** a method parameter when a caller selects a collaborator for that call, such as a destination chosen from the request. Keep dependencies that apply to the whole object in the constructor.

**Avoid:** Assign the writer on a shared export service before calling it. Concurrent calls can overwrite each other’s selection.

**Use:**

```csharp
public interface IReportWriter { Task WriteAsync(string content, CancellationToken cancellationToken); }

public sealed class ExportReport
{
    public Task ExecuteAsync(string content, IReportWriter writer, CancellationToken cancellationToken) =>
        writer.WriteAsync(content, cancellationToken);
}
```

**Check:** Two calls can choose different writers without changing shared state.
