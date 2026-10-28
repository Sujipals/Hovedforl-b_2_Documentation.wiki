# Async and thread-safety basics

`async` and `await` make it easier to write asynchronous code, especially for I/O such as network or database calls. They do not automatically make CPU-heavy work faster and do not mean that every operation runs on a new thread.

```csharp
public async Task<string> LoadAsync(HttpClient client, string url)
{
    return await client.GetStringAsync(url);
}
```

Thread safety concerns shared mutable state accessed concurrently. Prefer avoiding shared state where possible; otherwise use suitable synchronization and understand the lifetime of the data being protected. In GUI applications, asynchronous work should keep the interface responsive and should handle cancellation/errors.

**Exam prompts:** What does awaiting a task do? Why avoid `.Result` in asynchronous code? What is a race condition?
