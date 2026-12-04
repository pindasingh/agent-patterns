# .NET: Dapper, explicit SQL, and persistence DTOs

**Type:** stack-specific persistence pattern. **Example targets:** .NET 11 and .NET 10, Dapper 2.1.66, SQL Server with Microsoft.Data.SqlClient.

Use parameterized SQL with Dapper for straightforward reads and writes. Do not introduce EF Core. Keep statements, connections, transactions, and row DTOs in Infrastructure. The application owns its persistence port; the adapter maps saved state to and from the domain when the use case needs business behavior. For read-only queries that do not apply domain rules, map a SQL row straight to an application read model.

In the [product example](../architecture/component-boundaries.md), `DisplayName`, `UnitPriceMinor`, and `Retired` are storage names. They can change without renaming `Product.Name`, `PriceInCents`, or `IsDiscontinued`. Assume `dbo.Products` has `Id` (`uniqueidentifier` primary key), `DisplayName` (`nvarchar(120)`), `UnitPriceMinor` (`bigint`), and `Retired` (`bit`), all non-null. Set up the schema through the project's SQL migration workflow.

```csharp
using Catalog.Application;
using Catalog.Domain;
using Dapper;
using Microsoft.Data.SqlClient;

namespace Catalog.Infrastructure;

public sealed class SqlProductStore(string connectionString) : IProductStore
{
    public async Task InsertAsync(Product product, CancellationToken cancellationToken)
    {
        const string sql = """
            INSERT INTO dbo.Products (Id, DisplayName, UnitPriceMinor, Retired)
            VALUES (@Id, @DisplayName, @UnitPriceMinor, @Retired);
            """;

        var row = new ProductRow
        {
            Id = product.Id,
            DisplayName = product.Name,
            UnitPriceMinor = product.PriceInCents,
            Retired = product.IsDiscontinued
        };

        await using var connection = new SqlConnection(connectionString);
        await connection.OpenAsync(cancellationToken);
        await connection.ExecuteAsync(new CommandDefinition(sql, row, cancellationToken: cancellationToken));
    }

    public async Task<Product?> FindAsync(Guid id, CancellationToken cancellationToken)
    {
        const string sql = """
            SELECT Id, DisplayName, UnitPriceMinor, Retired
            FROM dbo.Products
            WHERE Id = @Id;
            """;

        await using var connection = new SqlConnection(connectionString);
        await connection.OpenAsync(cancellationToken);
        var command = new CommandDefinition(sql, new { Id = id }, cancellationToken: cancellationToken);
        var row = await connection.QuerySingleOrDefaultAsync<ProductRow>(command);
        return row is null
            ? null
            : Product.Restore(row.Id, row.DisplayName, row.UnitPriceMinor, row.Retired);
    }

    private sealed class ProductRow
    {
        public Guid Id { get; set; }
        public string DisplayName { get; set; } = string.Empty;
        public long UnitPriceMinor { get; set; }
        public bool Retired { get; set; }
    }
}
```

Register `IProductStore` in the composition root using a connection string from configuration. For one logical operation requiring multiple statements to commit together, use the same open connection and explicit transaction across those commands. A missing row is an expected result; a connection failure is not.

**Review:** Check that values are passed as parameters and no callers pass SQL fragments. Exercise the adapter against the actual database schema: test a round trip, a missing row, and rehydration of a retired product. Check that changing storage names or types is handled in the SQL and mapper instead of leaking into the business or HTTP contract.

Sources: [Dapper parameterized queries](https://github.com/DapperLib/Dapper#parameterized-queries), [Dapper `CommandDefinition`](https://github.com/DapperLib/Dapper/blob/2.1.66/Dapper/CommandDefinition.cs), [Dapper async APIs](https://github.com/DapperLib/Dapper/blob/2.1.66/Dapper/SqlMapper.Async.cs).
