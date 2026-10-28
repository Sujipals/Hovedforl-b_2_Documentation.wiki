# Collections and generics

Collections hold groups of values. Common C# choices include `List<T>` for ordered items, `Dictionary<TKey,TValue>` for key-based lookup, `HashSet<T>` for uniqueness, and arrays for fixed-size sequences.

```csharp
List<Book> books = new();
books.Add(new Book("The Hobbit"));

foreach (Book book in books)
    Console.WriteLine(book.Title);
```

Generics (`T`) allow reusable, type-safe code without casting every value to `object`. A `List<Book>` communicates that only books belong in that list.

**Exam prompts:** When would you use a dictionary rather than a list? What does type safety mean? What are the trade-offs of searching a list versus a dictionary?
