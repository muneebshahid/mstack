# Modeling and Types

Which states are valid, and what makes a transition legal? Flags that move together or repeated checks for impossible combinations often point to a missing domain concept.

Keep a single source of truth. Where a schema owns the contract, derive types from it.

Use the language's type system to make mistakes hard to express. Distinct types can prevent mixing up IDs or units. Variants with exhaustive handling can expose missed cases when a new state appears. A function that needs a nonempty collection can take a first item and the rest.

Carry those guarantees through callers. A constructor can establish an invariant. A cast alone cannot.
