---
nav_order: 2
---

# Finding and understanding data

## Browsing the catalogue

The left-hand panel is your main navigation. It is divided into five sections:

- **My Data**: folders and datasets you own
- **Favourites**: folders you have starred for quick access
- **Shared with me**: content others have shared directly with you
- **Following**: datasets and folders you are following
- **HUB Ocean catalog**: curated datasets published by HUB Ocean

Use the search bar to find datasets by name, title, or description. Results update as you type.

## Understanding a dataset

Selecting a table opens its statistics panel. This shows you the row count, storage size, and a summary of each column, including data type, the range of values, estimated cardinality, and quantile distributions for numeric columns.

For tables with geospatial data, the bounding box and geometry type are shown alongside the column summary.

A **head preview** is available when a table was produced with preview rows enabled. This gives you a sample of the first rows without running a full scan.

## Filtering and previewing data

You can filter any table directly from its statistics view without building a workflow. Type an expression into the filter bar to narrow the rows shown. See the [expression language reference](reference.md#expression-language) for the full syntax.

Expressions follow a simple format:

```
speed > 10 and class == 'Tanker'
status in ['active', 'pending']
```

For geospatial tables, you can also draw a shape on the map to filter rows to a spatial area.

Filtered views are ephemeral. They are not saved unless you explicitly name and publish the result into a folder. To build a reusable pipeline, open the result in the [workflow editor](understanding-workflows.md). Use the browser back and forward buttons to move between filter states in a session.
