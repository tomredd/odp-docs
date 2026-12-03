---
nav_order: 7
---

# Reference

## Supported file formats

| Format | Upload | Export |
|---|---|---|
| CSV | Yes | Yes |
| TSV | Yes | No |
| Parquet | Yes | Yes |
| Arrow | Yes | No |
| NetCDF | Yes | No |

For geospatial tables, the platform expects geometry stored as WKB in a binary column. Ingestion will attempt to detect and normalise geometry columns automatically.

## Expression language

Filters and Select steps use a simple expression language. Supported operators:

| Operator | Example |
|---|---|
| Comparison | `depth < 200`, `species == 'tuna'`, `count != 0` |
| Logical | `depth < 200 and species == 'tuna'` |
| Membership | `status in ['active', 'pending']` |
| Null test | `region != null` |
| Arithmetic | `sqrt(area) > 50` |

Field names that contain spaces or special characters should be quoted with double quotes: `field("my field") > 0`.

## Getting help

If you have a question or run into a problem, reach out to the team directly. During beta, support is provided by email and through your onboarding contact.

You can also ask Whaley — it can answer many questions about the platform and your data without needing to contact anyone.
