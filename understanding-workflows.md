---
nav_order: 3
---

# Understanding workflows

## The workflow canvas

A **workflow** is a graph of connected nodes saved on a folder. Each node represents one step in a data pipeline: importing data, transforming it, or exporting the result. Nodes are connected by edges that pass data from one step to the next.

The workflow canvas is where you build and run these pipelines. You can drag nodes onto the canvas, connect them, configure their parameters, and monitor execution progress, all in one view.

Workflows are saved as you build. You can close a workflow and reopen it later, and previously computed outputs are reused automatically when you rerun.

**Undo and redo** are available during a session. Use the standard keyboard shortcuts to step back and forward through canvas changes.

## Node types

Nodes fall into three categories: **Import**, **Transform**, and **Export**.

### Import nodes

Import nodes are the starting point of a workflow. They bring data onto the canvas from a file, a registry folder, or an external source.

| Node | Description |
|---|---|
| **Source** | Use an exported table or file by its path in the registry. |
| **Folder** | Use all of a folder's exported content as a single input. |
| **Upload file** | Upload a CSV, TSV, GeoJSON, or Parquet file directly onto the canvas. |
| **Fetch URL** | Download a file from a URL and bring it into the workflow. |
| **Create table** | Create a new table from scratch. |
| **ODP to table** | Load a dataset from the Ocean Data Platform as a table. |

### Transform nodes

Transform nodes take one or more tables as input, process them, and produce a new table as output.

| Node | Description |
|---|---|
| **File to table** | Convert a file to a table. NetCDF files yield one table per record dimension. |
| **Select** | Filter rows and pick columns. |
| **Join** _(multiple inputs)_ | Join two or more tables on expressions, then filter and project columns. |
| **Merge** _(multiple inputs)_ | Combine rows from multiple tables into one. |
| **Table to file** | Convert a table to a file. |

### Export nodes

Export nodes publish the output of a workflow as a file or a named registry entry.

| Node | Description |
|---|---|
| **Export content** | Export a table or file as named folder content. |
| **Map** | Preview one or more layers on a map. |
| **Scatter** | Plot numeric columns for each row. |
