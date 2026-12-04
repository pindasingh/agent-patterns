# Component boundaries: keep HTTP, domain, and SQL models separate

**Use** a model owned by each boundary that evolves independently. Map with plain C#; each model can use the names and types appropriate to its responsibility.

**Avoid:** Use one `Product` type as the JSON response, the entity that governs price changes, and the Dapper row.

**Use:**

| Owner | Model | Responsibility |
| --- | --- | --- |
| API | `CreateProductRequest`, `ProductResponse` | HTTP contract, binding, and serialization |
| Application | `ProductView`, `CreateProductResult` | Use-case inputs and outcomes |
| Domain, when needed | `Product` | Business behavior and invariants |
| Infrastructure | `ProductRow` | Column names and stored representation |

**Check:** A column rename changes the SQL or row mapper. It does not require a change to the domain or public HTTP contract. See the [complete product component](../../examples/product-component/index.md) for the code.
