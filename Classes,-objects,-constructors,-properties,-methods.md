# Classes and objects

A **class** defines a type: the data it holds and the operations it offers. An **object** is a particular instance of that class.

```csharp
public class Book
{
    public string Title { get; private set; }
    public bool IsBorrowed { get; private set; }

    public Book(string title)
    {
        Title = title;
        IsBorrowed = false;
    }

    public void Borrow() => IsBorrowed = true;
}
```

- `Title` and `IsBorrowed` are properties describing state.
- The constructor establishes a valid starting state.
- `Borrow()` represents behaviour.
- `private set` prevents arbitrary external changes to those properties.

**Exam prompts:** What is the difference between a class and an object? Why use a constructor? What should a class be responsible for? What could make a property invalid?
