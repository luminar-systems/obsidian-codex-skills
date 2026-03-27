# Property Schema for Software Project Bases

Design Bases around stable frontmatter so filters and formulas remain reusable.

## Recommended Shared Fields

| Property | Type | Example |
|----------|------|---------|
| `type` | string | `adr` |
| `status` | string | `active` |
| `project` | string | `payments-platform` |
| `area` | string | `backend` |
| `owners` | list | `["platform-team"]` |
| `tags` | list | `["project/payments", "backend"]` |
| `created` | date string | `2026-03-26` |
| `updated` | date string | `2026-03-26` |
| `reviewed` | date string | `2026-04-15` |
| `due` | date string | `2026-04-01` |
| `severity` | string | `sev-2` |
| `decision_date` | date string | `2026-03-26` |

## File Properties to Use Often

- `file.name`
- `file.path`
- `file.folder`
- `file.mtime`
- `file.tags`
- `file.links`
- `file.backlinks`

## Guidance

- Use one canonical field name for each concept across the vault.
- Use ISO dates to simplify formulas and comparisons.
- Prefer `project` over multiple near-duplicate fields like `initiative`, `program`, and `workspace` unless those distinctions are truly needed.
