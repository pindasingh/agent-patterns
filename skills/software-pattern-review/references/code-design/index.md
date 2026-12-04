# Code design: smells, anti-patterns, and refactorings

Start with the symptom. A **smell** suggests a problem worth investigating. An **anti-pattern** describes a recurring design whose costs outweigh its apparent convenience in this context. A **pattern** is a candidate solution: use it when it removes a concrete problem. The examples are written in C#; the design choices apply across stacks.

| When you see this | Read |
| --- | --- |
| `Initialize`, `SetOptions`, or another call must happen before the object is usable | [Temporal coupling](temporal-coupling.md) |
| One method reads data, decides policy, writes state, and does more work afterward | [Decomposition: separate decisions from I/O](decompose-policy-and-io.md) |
| A constructor has many collaborators and different methods use different subsets | [Constructor over-injection](constructor-over-injection.md) |
| A use case calls `IServiceProvider.GetRequiredService` to find a collaborator | [Service Locator](service-locator.md) |
| A use case constructs its own infrastructure or selects an implicit default | [Control Freak](control-freak.md) |
| Business logic reads the clock or other hidden environment state | [Ambient Context](ambient-context.md) |
| An activation convention forces the use case to have a parameterless constructor | [Constrained Construction](constrained-construction.md) |
| A use case takes a factory only to get around a service lifetime | [Misused factories](factory-abuse.md) |
| Two modules need to reference each other | [Dependency cycles](dependency-cycles.md) |
| Several use cases repeat the same behavior around a call | [Decorator](decorator.md) |
| A caller catches exceptions to handle ordinary outcomes | [Explicit results](../dotnet/result-pattern.md) |
| Handlers enforce every domain rule while entities only hold data | [Rich domain model](../domain-modeling/rich-domain-model.md) |
| Dependencies are visible, but services are wired in multiple places | [Composition root and .NET DI](../dotnet/dependency-injection.md) |
| Should a collaborator be passed to a constructor, a method, or an optional property? | [Injection choices](injection-choices.md) |

## Reading

- Mark Seemann, [*Code That Fits in Your Head*](https://www.informit.com/store/code-that-fits-in-your-head-heuristics-for-software-9780137464401); see also his [decomposition of the book’s sample](https://blog.ploeh.dk/2023/09/04/decomposing-ctfiyhs-sample-code-base/) for the link to inward dependencies.
- Steven van Deursen and Mark Seemann, [*Dependency Injection: Principles, Practices, Patterns*](https://www.manning.com/books/dependency-injection-principles-practices-patterns), chapters 4–6 and 9 for composition, anti-patterns, refactoring, and decorators.
