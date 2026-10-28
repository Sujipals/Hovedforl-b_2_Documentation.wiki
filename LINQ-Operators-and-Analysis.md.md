# LINQ operators and analysis

| Purpose | Common operators |
|---|---|
| Filter | `Where` |
| Transform | `Select`, `SelectMany` |
| Sort | `OrderBy`, `ThenBy`, descending variants |
| Group | `GroupBy` |
| Aggregate | `Count`, `Sum`, `Average`, `Min`, `Max`, `Aggregate` |
| Check | `Any`, `All`, `Contains` |
| Single/result | `FirstOrDefault`, `SingleOrDefault` (choose semantics carefully) |
| Materialize | `ToList`, `ToArray`, `ToDictionary` |

Example:
```csharp
var totals = products
    .GroupBy(p => p.Category)
    .Select(g => new { Category = g.Key, Count = g.Count(), Value = g.Sum(p => p.Price) });
```

A custom extension method such as `ExpensiveProducts()` can give a meaningful name to a reusable query. Check edge cases: empty sequences, duplicate keys, nulls, and whether `First` or `Single` matches the requirement.

**Practice:** create filters, a report projection, category totals, and paging with `Skip`/`Take`.
