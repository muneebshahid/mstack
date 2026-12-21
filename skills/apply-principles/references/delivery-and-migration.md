# Delivery and Migration

Choose a check that would expose a wrong result. For a refactor, compare old and new behavior on the same inputs. For a workflow, try the real entry point and inspect the resulting state.

Group changes into verifiable steps. Check risky transitions along the way and run the project's required checks on the finished result.

During a migration, account for callers and versions that can coexist. Once consumers have moved and rollout constraints allow it, remove temporary adapters and obsolete APIs.

When commits are authorized, aim for steps that pass checks and can be reverted independently. Preparation can stand alone when it preserves behavior. Keep tests and generated files with the changes they cover so intermediate commits stay usable for bisecting.
