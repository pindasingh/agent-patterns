# Code design: smells, anti-patterns, and refactorings

Start with the symptom, or browse the [SOLID principles](solid/index.md). A **smell** is a signal to investigate; a **pattern** is a solution to apply when the problem calls for it.

| When you see this | Read |
| --- | --- |
| `Initialize`, `SetOptions`, or another call must happen before the object is usable | [Temporal coupling](temporal-coupling.md) |
| One method reads data, decides policy, writes state, and does more work afterward | [Decomposition: separate decisions from I/O](decompose-policy-and-io.md) |
| A constructor has many collaborators and different methods use different subsets | [Constructor over-injection](constructor-over-injection.md) |
| A use case calls `IServiceProvider.GetRequiredService` to find a collaborator | [Service Locator](service-locator.md) |
| A use case constructs its own infrastructure | [Control Freak](control-freak.md) |
| A default constructor chooses the production dependency | [Bastard Injection](bastard-injection.md) |
| Business logic reads the clock or other hidden environment state | [Ambient Context](ambient-context.md) |
| An activation convention forces the use case to have a parameterless constructor | [Constrained Construction](constrained-construction.md) |
| A use case takes a factory only to get around a service lifetime | [Misused factories](factory-abuse.md) |
| Two modules need to reference each other | [Dependency cycles](dependency-cycles.md) |
| A port exposes provider-specific behavior to callers | [Leaky abstraction](leaky-abstraction.md) |
| Several use cases repeat the same behavior around a call | [Decorator](decorator.md) |
| A caller catches exceptions to handle ordinary outcomes | [Explicit results](../dotnet/result-pattern.md) |
| Handlers enforce every domain rule while entities only hold data | [Rich domain model](../domain-modeling/rich-domain-model.md) |
| Dependencies are visible, but services are wired in multiple places | [Composition root](../dotnet/composition-root.md) |
| How do I make required dependencies visible? | [Constructor injection](constructor-injection.md) |
| A caller selects a collaborator for just one call | [Method injection](method-injection.md) |
| A reusable object has an optional extension with a safe default | [Property injection](property-injection.md) |

## Reading

- Mark Seemann, [*Code That Fits in Your Head*](https://www.informit.com/store/code-that-fits-in-your-head-heuristics-for-software-9780137464401); see also his [decomposition of the book’s sample](https://blog.ploeh.dk/2023/09/04/decomposing-ctfiyhs-sample-code-base/) for the link to inward dependencies.
- Steven van Deursen and Mark Seemann, [*Dependency Injection: Principles, Practices, Patterns*](https://www.manning.com/books/dependency-injection-principles-practices-patterns), chapters 4–6 and 9 for composition, anti-patterns, refactoring, and decorators.
