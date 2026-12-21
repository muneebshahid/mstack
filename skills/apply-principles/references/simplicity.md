# Simplicity

## Make behavior easy to trace

Prefer direct calls, local state and names that expose intent. A deep module hides substantial work behind a small interface. A layer earns its place when it simplifies callers, protects a contract or isolates something likely to change. Look for layers that only forward calls or force readers to piece one decision together across files.

Even with one caller, check which of its assumptions belong in the interface. Generalize when that makes the interface simpler for today's needs. Speculative modes and parameters make it harder to use.

## Write for the next reader

Where the language allows, putting the main flow before its helpers lets readers choose how far to dig.

For a complex entry point, start with its purpose and explain the main steps in order before exceptions. Use concrete conditions and plain language. A short helper may need no comment, while a subtle race or access rule deserves an explanation wherever it lives. When a review reveals confusion, rewrite the explanation as a whole.

## Keep complexity proportional to the risk

Check existing capabilities before adding machinery. Before deleting a path, check its callers, public contracts and compatibility requirements.

For a proposed safeguard, including one raised in review, name the input or state that could trigger the failure. Weigh its likelihood and cost against the complexity of the fix. If both are low, explaining why the risk is acceptable may suffice.

## Choose tests by what could break

What mistake in this project would the test catch? Prefer the layer that owns the behavior. Test another layer when it can fail differently. For example, a unique constraint rejects duplicates, while the application decides how to handle a conflict.

Exercise interfaces used in production. A branch added solely for tests suggests a design problem. Name the situation and the outcome the test actually asserts. If a coverage target rewards redundant tests, flag the mismatch.
