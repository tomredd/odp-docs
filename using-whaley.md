---
nav_order: 5
---

# Using Whaley

Whaley is the platform's AI assistant. It can answer questions about your data and take actions on your behalf in the workflow canvas.

Whaley works in the context of your current session. It can see the data you have open, so you do not need to describe it from scratch.

## Acting in a workflow

When you are working in a [workflow](understanding-workflows.md), Whaley can do anything you can do with the canvas: add and configure nodes, connect them, adjust parameters, and run steps. Describe what you want to build and Whaley will build it, or ask it to modify what is already there.

Some examples:

- "Join these two tables on the species column and filter to depths below 200 metres"
- "Add a merge node and connect all three source tables to it"
- "Export the output of the Select node as a CSV"

Whaley will make the changes and explain what it did. You can undo any action it takes using the standard keyboard shortcuts.

## Asking about data

You can ask Whaley questions about your data at any point:

- "What columns does this table have?"
- "What are the most common values in the species column?"
- "How do I filter to a specific geographic area?"

Whaley will respond with an explanation or a suggested expression. You can apply a suggestion directly or adjust it before running it. See the [expression language reference](reference.md#expression-language) for the full syntax.
