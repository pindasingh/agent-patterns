# When to add a Domain project

**Use** simple Application and Infrastructure boundaries for CRUD or thin wrappers. Introduce a Domain project when business state transitions or invariants need to be shared and enforced across use cases.

**Avoid:** Add a Domain project of property bags for lookups and basic record updates, or let several handlers independently enforce the same order rules.

**Use:**

| Problem | Structure |
| --- | --- |
| List or edit a catalog entry with straightforward validation | Application use case, records, and persistence adapter |
| Confirm an order only when it has valid lines; forbid edits after confirmation | Domain `Order` with behavior such as `Confirm()` and `AddLine(...)` |

**Check:** Name the rules the Domain project owns. If the answer is just field types and mappings, skip the project. See [rich domain models](rich-domain-model.md) for an entity that protects its own state.
