# Delivery and Migration

Group changes into steps that can be verified together. Check risky transitions along the way and run the project's required checks on the finished result.

During a migration, account for callers and versions that can coexist. Once consumers have moved and rollout constraints allow it, remove temporary adapters and obsolete APIs.

When commits are authorized, aim for steps that pass checks and can be reverted independently. Preparation can stand alone when it preserves behavior. Keep tests and generated files with the changes they cover so intermediate commits stay usable for bisecting.
