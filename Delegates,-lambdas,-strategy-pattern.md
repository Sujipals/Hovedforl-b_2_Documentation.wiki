# Delegates, lambdas and Strategy Pattern

A delegate represents a method signature and can be passed around as a value. A lambda is a concise way to write an anonymous function, often used for filtering or supplying behaviour.

```csharp
Func<int, bool> isLarge = number => number > 100;
Console.WriteLine(isLarge(150));
```

The **Strategy Pattern** puts interchangeable algorithms behind a common contract. In Heltevagten, `IDispatchStrategy` can have implementations such as `BestMatchStrategy` and `FirstAvailableStrategy`. The dispatch centre can use a strategy without hard-coding one selection algorithm.

**Exam prompts:** Why inject a strategy? What does `=>` mean in a lambda? How would you add a new dispatch strategy without rewriting the dispatch centre?
