---
name: show-me
description: "Explain a topic visually when the user asks to see how it works, fits together or changes."
---

# Show Me

Lead with the smallest visual that clarifies the point. Include only relevant calls, states and boundaries. Keep explanations brief and beside the visual.

## Choose a visual

For logic, try pseudocode.

```text
on save
  if unchanged, return
  write document
  show confirmation
```

For runtime order, a call tree can show where control goes.

```text
saveDocument
  validate
  writeDocument
  showConfirmation
```

For UI structure, show the components, state and module boundaries that matter.

```tsx
<Editor> (src/editor.tsx)
  useDraft()
  <Toolbar>
    <SaveButton> (packages/ui)
```

For file responsibilities, use a shallow tree.

```text
src/
├── editor/      # owns the draft
├── documents/   # validates documents
└── storage/     # reads and writes files
```

For interactions or data flow, try Mermaid. If it won't render, use an available inline visual tool or a text diagram.

```mermaid
sequenceDiagram
    participant User
    participant Editor
    participant Store
    User->>Editor: Save
    Editor->>Store: Write document
    Store-->>Editor: Saved
    Editor-->>User: Show confirmation
```

## Show a change

Use a diff when the surrounding structure is familiar. It can show changes to a call tree, layout, component tree or code.

```diff
 saveDocument
   validate
+  createBackup
   writeDocument
   showConfirmation
```

Show the full block when most of it is new, order or ownership would be unclear, or the user needs a copyable result.

```ts
async function saveDocument(draft: Draft) {
  validate(draft)
  await createBackup(draft.id)
  await writeDocument(draft)
  showConfirmation()
}
```

## Richer visuals

For a layout, state comparison or dense concept, a focused HTML diagram or short slide deck may help. Use the product's styling and real labels where available. Check desktop and mobile layouts.

In read-only work, stay inline. For a standalone preview, save `show-me-{description}.html` in a temporary directory outside the checkout unless the user requests a project file. Open it with an available preview tool or share its path.
