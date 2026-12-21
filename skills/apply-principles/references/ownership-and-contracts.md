# Ownership and Contracts

## Who owns the rule?

Keep an invariant close to the code that changes the state and handles failure. Shared rules and reasons to change favor keeping code together. Different lifecycles or policies suggest a boundary.

## What can callers rely on?

Validate untrusted data where it enters, including stored data whose origin or format is uncertain. Parse it into domain values once. A default that hides a failed check can bypass the contract.

Where several paths write the same data, store constraints can protect shared rules such as uniqueness and ranges. Parsing can enforce richer content rules.

Make effects, failures and compatibility explicit where callers depend on them. Translate implementation errors into terms callers can act on.

## Which way do dependencies point?

Keep stable policy independent of changing infrastructure. A narrow interface can let policy call an adapter without depending on its implementation. Adding indirection to disguise a cycle leaves the cycle intact.
