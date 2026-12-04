# Agent Patterns

A software pattern library for people and coding agents. [Browse by subject or problem](skills/software-pattern-review/references/index.md), or read the [software pattern review skill](skills/software-pattern-review/SKILL.md) to apply the references during design, implementation, and review.

One recipe solves one problem: when it applies, what to avoid, and what to do instead. The [code design index](skills/software-pattern-review/references/code-design/index.md) routes from symptoms to short C# refactorings. The [SOLID index](skills/software-pattern-review/references/code-design/solid/index.md) gives each principle its own recipe. Longer examples live separately; recipes grow only when supported versions need different answers.

## .NET starting point

Prefer the simplest structure that preserves the boundaries you need. Use [Clean Architecture](skills/software-pattern-review/references/architecture/clean-architecture.md) to keep application code independent of hosting and infrastructure. For CRUD and thin wrappers, skip the Domain project. For complex business rules, use [DDD](skills/software-pattern-review/references/domain-modeling/domain-driven-design.md) and put invariants inside [entities and aggregate roots](skills/software-pattern-review/references/domain-modeling/rich-domain-model.md). Use [plain C# mapping](skills/software-pattern-review/references/dotnet/object-mapping.md) at boundaries and [explicit results](skills/software-pattern-review/references/dotnet/result-pattern.md) for expected outcomes.

See the [product component example](skills/software-pattern-review/examples/product-component/index.md) for a thin HTTP API, separate HTTP and SQL DTOs, and a domain entity. For SQL persistence, prefer [explicit queries and Dapper](skills/software-pattern-review/references/dotnet/dapper-persistence.md); do not introduce EF Core.

Prefer the [latest stable .NET](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core) for new examples. Include the current LTS when relevant and compatibility notes when older targets need a different implementation.
