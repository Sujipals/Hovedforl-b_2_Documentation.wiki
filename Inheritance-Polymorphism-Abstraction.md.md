# Inheritance, polymorphism and abstraction

- **Inheritance:** a derived class reuses/extends a base class (`FlyingHero : Hero`).
- **Polymorphism:** code can work through a base type or interface while the actual object supplies its behaviour.
- **Abstraction:** show the essential contract and hide unnecessary implementation detail; abstract classes and interfaces can help.

```csharp
public abstract class Hero
{
    public string Name { get; }
    protected Hero(string name) => Name = name;
    public abstract bool CanHandle(Incident incident);
}
```

A dispatch centre can inspect several `Hero` objects without needing separate code for each concrete hero type. Avoid inheritance when the relationship is not genuinely “is-a”; composition may be a better fit.

**Exam prompts:** What is overridden? How is an interface different from an abstract class? How does runtime polymorphism help the dispatch centre?
