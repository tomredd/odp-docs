---
nav_order: 1
---

# Getting started

## What is the Ocean Data Platform

The Ocean Data Platform is a collaborative workspace for ocean data. You can upload or import files, turn them into queryable tables, build processing workflows, explore results on a map or charts, and share your work with others.

The platform is built around a few simple ideas: data you publish is immutable, so results stay stable and reproducible. Work is organised in folders, which you can share with individuals or groups. Workflows are saved alongside the data they produce, so anyone with access can see how a result was made.

## Creating an account and signing in

This ODP is currently in Alpha and access is invite only.

## Understanding the platform structure

Everything in the platform lives in a **folder**. Folders can hold files, tables,  workflows, and outputs. You can nest folders, share them, and control who can read or edit their contents.

**Files** are the raw data you upload, CSVs, Parquet files, or [other supported formats](reference.md#supported-file-formats). Files are the starting point for most work.

**Tables** are queryable datasets. A table is produced by ingesting a file or by running a step in a workflow. Once published, a table is immutable: its contents will not change.

**Workflows** are saved processing graphs attached to a folder. A workflow connects sources, transformations, and exports into a repeatable pipeline.

The simplest path through the platform is: upload a file → convert it to a table → explore or filter it → export or share the result.
