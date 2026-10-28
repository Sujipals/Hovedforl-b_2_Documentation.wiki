# Lambdas and query syntax

A lambda such as `p => p.Price > 1000` describes a function: take `p` and return whether its price is above 1000.

Method syntax:
```csharp
var result = products.Where(p => p.Category == "Laptop");
```

Query syntax:
```csharp
var result = from p in products
             where p.Category == "Laptop"
             select p;
```

Both express a query and are often translated into the same LINQ operations. Extension methods let methods such as `Where` be called with instance-method syntax on an enumerable sequence. Anonymous types are useful for compact projections. Expression trees represent code as data and are used by providers such as EF Core to translate supported expressions into another query language.
