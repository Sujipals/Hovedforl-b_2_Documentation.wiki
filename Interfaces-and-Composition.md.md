# Interfaces and composition

An interface describes a capability or contract without requiring callers to know the implementation.

```csharp
public interface IFlyable
{
    void FlyTo(string destination);
}
```

A class can implement several interfaces. This lets code depend on a capability such as `IFlyable` rather than a concrete class. **Composition** means an object contains or uses other objects to accomplish work. It often gives more flexibility than a deep inheritance tree.

Use an interface when multiple implementations should be interchangeable. Use composition when an object delegates part of its work to a collaborator.

**Discuss:** contract, dependency, implementation, substitutability, and how to test code by replacing a collaborator.
