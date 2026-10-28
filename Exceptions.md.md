# Exceptions and error handling

Exceptions signal that an operation could not complete normally. Use `try/catch` where the program can respond meaningfully; do not hide failures with empty catch blocks.

```csharp
try
{
    library.BorrowBook(bookId);
}
catch (BookAlreadyBorrowedException ex)
{
    Console.WriteLine(ex.Message);
}
```

A custom exception can express a domain-specific failure such as `HeroUnavailableException`. Validate expected user input directly when that is clearer; exceptions are not a replacement for every `if` statement. Preserve useful diagnostic information and avoid exposing sensitive details to end users.

**Exam prompts:** What is the purpose of `finally`? When should you create a custom exception? What is the difference between validation and exceptional failure?
