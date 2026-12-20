# Personas (ground truth)

This file documents how the synthetic data in `usage_data.csv` was designed.
It is the answer key for checking whether an analysis or bot can recover
the user groups from the raw data alone.

| Persona    | Users     | Behavior                                                        |
|------------|-----------|-----------------------------------------------------------------|
| Power user | u01-u05   | Uses all 8 features regularly                                   |
| Basic user | u06-u13   | Only uses `upload` and `search`, nothing else                   |
| Exporter   | u14-u17   | Very high `export` counts (8-20/day), never uses `template`     |
| Sharer     | u18-u20   | Very high `share` counts (8-17/day), never uses `approval_workflow` |

## Notes
- Date range: 2026-12-01 to 2026-12-14
- Exporters and sharers also use a few other features lightly (upload, search, tag, etc.)
- Only rows with count > 0 are included