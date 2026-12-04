# Open–Closed: extend a stable operation at a known variation point

**Use** a narrow extension point when new variants repeatedly force edits to otherwise stable code. Keep a switch for a small, deliberately closed set of cases.

**Avoid:** Add an export format by changing the operation that reads the report and writes it to its destination.

```csharp
switch (format)
{
    case ReportFormat.Csv:
        await destination.WriteAsync(EncodeCsv(report), cancellationToken);
        break;
    case ReportFormat.Json:
        await destination.WriteAsync(EncodeJson(report), cancellationToken);
        break;
}
```

**Use:** Have the caller or the composition root select a supported encoder. Keep encoding behind the one operation that varies.

```csharp
public interface IReportEncoder { byte[] Encode(string report); }

public sealed class ExportReport(IReportEncoder encoder)
{
    public ValueTask WriteAsync(Stream destination, string report, CancellationToken cancellationToken) =>
        destination.WriteAsync(encoder.Encode(report).AsMemory(), cancellationToken);
}
```

**Check:** Add another supported encoder and register or select it without altering the write path. Handle unsupported formats as an explicit result at the boundary.
