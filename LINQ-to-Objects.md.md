# LINQ to Objects

LINQ to Objects queries in-memory collections such as arrays and `List<T>`.

```csharp
var expensiveProducts = products
    .Where(p => p.Price >= 5000)
    .OrderByDescending(p => p.Price)
    .Select(p => new { p.Name, p.Price });
```

- `Where` filters.
- `OrderByDescending` sorts.
- `Select` projects each item into a result shape.
- The anonymous type avoids defining a named class for a small temporary result.

Many LINQ operators use deferred execution: the query is evaluated when enumerated. Methods such as `ToList()` and `ToArray()` materialize results. Materialization can be useful to snapshot results, but it also allocates memory and runs the query at that point.
