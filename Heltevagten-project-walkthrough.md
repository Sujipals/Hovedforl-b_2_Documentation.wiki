# Heltevagten project

## Remembered structure
- `Hero` base type with `FlyingHero`, `StrongHero`, `HealingHero`, and `TechHero`
- `Incident`, `DispatchCenter`
- `BestMatchStrategy` and `FirstAvailableStrategy`
- `SearchHelper`
- Interfaces: `IFlyable`, `ISuperStrong`, `IHealAble`, `IDispatchStrategy`
- `Severity` enum
- Exceptions: `HeroUnavailableException`, `NoSuitableHeroFoundException`

## Main concepts
- **Inheritance:** specialised heroes extend the common `Hero` type.
- **Interfaces:** capability contracts separate what a hero can do from the hero's concrete type.
- **Polymorphism:** dispatch code can operate on heroes through shared types.
- **Strategy Pattern:** selection logic can be switched without rewriting the dispatch centre.
- **Generics/lambdas:** may help write reusable searches and predicates; verify the exact implementation in code.
- **Exceptions:** represent dispatch situations where no valid hero can be assigned.

## Oral walkthrough
Explain how an incident enters the system, how candidates are searched, how the strategy chooses a hero, and how the system handles no suitable hero. Compare `BestMatchStrategy` with `FirstAvailableStrategy`, and explain how a new hero type or strategy could be added.
