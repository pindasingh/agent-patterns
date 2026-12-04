# Control Freak: let the host choose external dependencies

**Type:** DI anti-pattern. **Example:** C# on .NET 11 and .NET 10.

Inject external collaborators so the host chooses infrastructure.

**Avoid:** Let a use case choose the file system and relative directory.

```csharp
public sealed class FixedReceiptHandler
{
    private readonly FileReceiptArchive _archive = new("receipts");

    public Task ExecuteAsync(Guid id, string contents, CancellationToken cancellationToken) =>
        _archive.SaveAsync(id, contents, cancellationToken);
}
```

**Use:** Inject an application-owned port. Choose the file adapter and directory at the host; plain `new` is fine there.

```csharp
public interface IReceiptArchive
{
    Task SaveAsync(Guid id, string contents, CancellationToken cancellationToken);
}

public sealed class SaveReceipt(IReceiptArchive archive)
{
    public Task ExecuteAsync(Guid id, string contents, CancellationToken cancellationToken) =>
        archive.SaveAsync(id, contents, cancellationToken);
}

public sealed class FileReceiptArchive(string directory) : IReceiptArchive
{
    public Task SaveAsync(Guid id, string contents, CancellationToken cancellationToken) =>
        File.WriteAllTextAsync(Path.Combine(directory, $"{id:D}.txt"), contents, cancellationToken);
}
```

The directory is provisioned and selected by the host. Keep using `new` for value objects, collections, and other local values; constructing a value is different from choosing a replaceable service or side-effecting dependency.

**Review:** Can the same use case run with a different storage adapter without changing its implementation? Check that configuration and any default adapter choice live at the composition root and that the refactoring keeps the original operation and cancellation behavior.

Source: [Steven van Deursen and Mark Seemann, *Dependency Injection: Principles, Practices, Patterns*, §5.1](https://www.manning.com/books/dependency-injection-principles-practices-patterns).
