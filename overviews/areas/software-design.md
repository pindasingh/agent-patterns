# Software design: smells, anti-patterns, and refactorings

Start with the symptom, or browse the [SOLID principles](solid.md). A **smell** is a signal to investigate; a **pattern** is a solution to apply when the problem calls for it.

| When you see this | Read |
| --- | --- |
| `Initialize`, `SetOptions`, or another call must happen before the object is usable | [Temporal coupling](../../references/temporal-coupling.md) |
| One method reads data, decides policy, writes state, and does more work afterward | [Decomposition: separate decisions from I/O](../../references/decompose-policy-and-io.md) |
| A constructor has many collaborators and different methods use different subsets | [Constructor over-injection](../../references/constructor-over-injection.md) |
| A use case calls `IServiceProvider.GetRequiredService` to find a collaborator | [Service Locator](../../references/service-locator.md) |
| A use case constructs its own infrastructure | [Control Freak](../../references/control-freak.md) |
| A default constructor chooses the production dependency | [Bastard Injection](../../references/bastard-injection.md) |
| Business logic reads the clock or other hidden environment state | [Ambient Context](../../references/ambient-context.md) |
| An activation convention forces the use case to have a parameterless constructor | [Constrained Construction](../../references/constrained-construction.md) |
| A use case takes a factory only to get around a service lifetime | [Misused factories](../../references/factory-abuse.md) |
| Two modules need to reference each other | [Dependency cycles](../../references/dependency-cycles.md) |
| A port exposes provider-specific behavior to callers | [Leaky abstraction](../../references/leaky-abstraction.md) |
| Several use cases repeat the same behavior around a call | [Decorator](../../references/decorator.md) |
| A caller catches exceptions to handle ordinary outcomes | [Explicit results](../../references/csharp-result-pattern.md) |
| Handlers enforce every domain rule while entities only hold data | [Rich domain model](../../references/rich-domain-model.md) |
| Dependencies are visible, but services are wired in multiple places | [Composition root](../../references/composition-root.md) |
| How do I make required dependencies visible? | [Constructor injection](../../references/constructor-injection.md) |
| A caller selects a collaborator for just one call | [Method injection](../../references/method-injection.md) |
| A reusable object has an optional extension with a safe default | [Property injection](../../references/property-injection.md) |

## Reading

- Mark Seemann, [*Code That Fits in Your Head*](https://www.informit.com/store/code-that-fits-in-your-head-heuristics-for-software-9780137464401); see also his [decomposition of the book’s sample](https://blog.ploeh.dk/2023/09/04/decomposing-ctfiyhs-sample-code-base/) for the link to inward dependencies.
- Steven van Deursen and Mark Seemann, [*Dependency Injection: Principles, Practices, Patterns*](https://www.manning.com/books/dependency-injection-principles-practices-patterns), chapters 4–6 and 9 for composition, anti-patterns, refactoring, and decorators.
