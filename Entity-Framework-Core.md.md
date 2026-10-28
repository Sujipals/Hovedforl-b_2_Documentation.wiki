# Entity Framework Core

EF Core is an object-relational mapper (ORM): C# entity objects map to relational database records. A `DbContext` tracks entities and coordinates queries and saves.

```csharp
var laptops = await db.Products
    .Where(p => p.Category == "Laptop")
    .OrderBy(p => p.Price)
    .ToListAsync();
```

Typical workflow: define entity classes; configure a context and provider; create migrations; apply migrations to a database; query with LINQ; change tracked entities; call `SaveChanges`/`SaveChangesAsync`.

A migration records schema changes, such as adding `UnitsSold`. After changing the model, create and apply a migration according to the project setup. Be careful: not every .NET LINQ expression can be translated to SQL. Use asynchronous database operations where appropriate and parameterized ORM queries rather than constructing SQL from user input.
