# Single Responsibility: separate independent reasons to change

**Use** one module for behavior that changes for the same reason. Split when independent policies or contracts force unrelated edits in the same place.

**Avoid:** A pricing rule owns how an invoice is displayed.

```csharp
static string Quote(decimal subtotal) => $"Tax included: {subtotal * 1.20m:F2}";
```

**Use:** Compute a number in the pricing policy and format it at the presentation boundary.

```csharp
static decimal ApplyTax(decimal subtotal) => subtotal * 1.20m;
static string FormatQuote(decimal taxInclusiveTotal) => $"Tax included: {taxInclusiveTotal:F2}";
```

**Check:** A change to display wording should leave the tax calculation untouched. Keep rules that change together in the same module; SRP does not require one class per method.
