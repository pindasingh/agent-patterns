# Dapper persistence: query with SQL and map row DTOs

**Use** parameterized SQL with Dapper for straightforward queries. Keep SQL and row DTOs in Infrastructure. Map a row to a domain entity when its behavior is needed, or straight to an application read model when it is not. Do not introduce EF Core.

**Avoid:** Build SQL by concatenating values, or materialize a domain entity directly from columns.

**Use:** Bind parameters and cancellation, then rehydrate explicitly.

```csharp
const string sql = """
    SELECT Id, DisplayName, UnitPriceMinor, Retired FROM dbo.Products WHERE Id = @Id;
    """;
var command = new CommandDefinition(sql, new { Id = id }, cancellationToken: cancellationToken);
var row = await connection.QuerySingleOrDefaultAsync<ProductRow>(command);
return row is null
    ? null
    : Product.Restore(row.Id, row.DisplayName, row.UnitPriceMinor, row.Retired);
```

**Check:** Exercise a missing row and a stored state against the real schema. See the [complete SQL adapter](../../examples/product-component/persistence.md) for connection ownership, insert, and Dapper version.

Source: [Dapper parameterized queries](https://github.com/DapperLib/Dapper#parameterized-queries).
