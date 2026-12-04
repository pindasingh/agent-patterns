# Control Freak: let the host choose external dependencies

**Type:** DI anti-pattern. **Example:** C# on .NET 11 and .NET 10.

A use case owns its inputs and decisions. When it constructs a specific database, file, or HTTP adapter, it also controls deployment choices that should belong to the host. Here the use case silently chooses the file system and a relative directory. Adding a second constructor that takes an adapter but retaining a default that creates its own does not remove that hidden path. The first edition calls the hidden-default constructor form *Bastard Injection*.

```csharp
public sealed class FixedReceiptHandler
{
    private readonly FileReceiptArchive _archive = new("receipts");

    public Task ExecuteAsync(Guid id, string contents, CancellationToken cancellationToken) =>
        _archive.SaveAsync(id, contents, cancellationToken);
}
```

Give the application a port and inject it. Keep the file adapter and its directory in Infrastructure and host composition. In a small program, assembling the object graph with `new` in `Program.cs` is enough.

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

Sources: [Mark Seemann, *Dependency Injection in .NET*, §5.2](https://www.manning.com/books/dependency-injection-in-dot-net), [Steven van Deursen and Mark Seemann, *Dependency Injection: Principles, Practices, Patterns*, §5.1](https://www.manning.com/books/dependency-injection-principles-practices-patterns).
