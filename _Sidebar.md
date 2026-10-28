# Encapsulation

Encapsulation keeps an object's state and the rules for changing it together. Instead of allowing any caller to change a field, expose meaningful methods that enforce valid transitions.

```csharp
public void Borrow()
{
    if (IsBorrowed)
        throw new BookAlreadyBorrowedException(Title);

    IsBorrowed = true;
}
```

The method protects the rule that a book cannot be borrowed twice at the same time. Encapsulation improves consistency and makes future changes easier because callers depend on the public interface, not internal implementation.

**Discuss:** access modifiers (`public`, `private`, `protected`, `internal`), properties, validation, invariants, and why public setters can be risky.
