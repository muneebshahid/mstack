# Simplicity

## Make behavior easy to trace

Prefer direct calls, local state and names that expose intent. A deep module hides substantial work behind a small interface. A layer earns its place when it simplifies callers, protects a contract or isolates something likely to change. Look for layers that only forward calls or force readers to piece one decision together across files.

Even with one caller, check which of its assumptions belong in the interface. Generalize when that makes the interface simpler for today's needs. Speculative modes and parameters make it harder to use.

## Write for the next reader

Where the language allows, putting the main flow before its helpers lets readers choose how far to dig.

Write a comment for a reader who opens the file cold, the way you would explain the code to someone who asked about it.

- An entry point's comment tells the whole story. Open with a plain sentence on what the function does, then give each step or case its own bullet in order, and say why the function exists when that isn't obvious. Edge cases, races and retries follow the plain job, however much effort they took.
- The lower the function, the shorter its comment. A helper whose name and signature say what it does needs one line or none. A subtle race, an access rule or a surprising choice deserves an explanation wherever it lives.
- Inside a function, a comment says why a line is as it is. The code already shows what it does.
- Use full sentences and plain words. Dense clauses and chains of colons read as notes for a reviewer.
- Name a condition by what it means, such as "no step for 10 minutes", not only by its constant. Give an abstract phrase a short example.
- A term coined while writing the code, such as "attempt" or "fence", needs a few plain words the first time it appears.
- Describe the code as it is. What it used to do and the options it didn't take belong in the project's decision record.
- When a review shows a comment was unclear, rewrite it so it still reads in this order. A sentence added to answer the question leaves the confusion in place.

## Keep complexity proportional to the risk

Check existing capabilities before adding machinery. Before deleting a path, check its callers, public contracts and compatibility requirements.

For a proposed safeguard, including one raised in review, name the input or state that could trigger the failure. Weigh its likelihood and cost against the complexity of the fix. If both are low, explaining why the risk is acceptable may suffice.

## Choose tests by what could break

What mistake in this project would the test catch? Prefer the layer that owns the behavior. Test another layer when it can fail differently. For example, a unique constraint rejects duplicates, while the application decides how to handle a conflict.

Exercise interfaces used in production. A branch added solely for tests suggests a design problem. Name the situation and the outcome the test actually asserts. If a coverage target rewards redundant tests, flag the mismatch.
