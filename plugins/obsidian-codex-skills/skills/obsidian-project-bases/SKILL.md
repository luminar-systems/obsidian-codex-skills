---
name: obsidian-project-bases
description: Create and edit Obsidian Bases (`.base` files) for software-project knowledge vaults. Use when working with `.base` files, building database-like views of project notes, or when the user mentions Obsidian Bases, table views, card views, filters, formulas, dashboards, ADR registers, meeting indexes, or incident trackers.
---

# Obsidian Project Bases

Create Bases that read standardized project note metadata and turn it into dashboards, registries, and operational views. Assume notes follow shared frontmatter conventions for fields like `type`, `status`, `project`, `area`, `owners`, `created`, and `updated`.

## Workflow

1. Define the question the Base must answer: backlog, decision log, meeting feed, incident radar, or project overview.
2. Scope the dataset with global filters.
3. Add formulas only when the answer cannot come directly from note properties.
4. Configure one or more views with a clear display order.
5. Validate YAML syntax, quoting, and formula references.
6. Open the Base in Obsidian and confirm the views render.

## Canonical Property Model

Read [PROPERTY_SCHEMA.md](references/PROPERTY_SCHEMA.md) before defining filters or formulas.

- Prefer properties already present in note frontmatter over derived formulas.
- Treat `type`, `status`, `project`, `area`, `owners`, `created`, `updated`, `reviewed`, and `due` as the main cross-note fields.
- Use `file.*` properties for note metadata such as path, name, mtime, links, and tags.
- Keep display names friendly, but keep underlying property names stable.

## Minimal Base Template

```yaml
filters:
  and:
    - 'project == "payments-platform"'
    - 'status != "deprecated"'

formulas:
  age_days: '(today() - date(created)).days'

properties:
  project:
    displayName: "Project"
  status:
    displayName: "Status"
  formula.age_days:
    displayName: "Age (days)"

views:
  - type: table
    name: "Active notes"
    order:
      - file.name
      - type
      - status
      - owners
      - formula.age_days
```

## Common View Patterns

Read [VIEW_PATTERNS.md](references/VIEW_PATTERNS.md) for ready-to-adapt examples.

- ADR register: filter `type == "adr"` and show decision date, status, owners, and related project.
- Meeting index: filter `type == "meeting"` and sort by date or modified time.
- Incident tracker: filter `type == "incident"` and show severity, status, owners, and follow-up links.
- Project overview: filter by one `project` and split views into active notes, open questions, and recent changes.

## Formula Rules

Read [FORMULAS.md](references/FORMULAS.md) for common patterns.

- Quote formulas and string filters with single quotes in YAML.
- When subtracting dates, the result is a Duration; use `.days`, `.hours`, or another field before numeric formatting.
- Prefer small formulas with clear names over deeply nested expressions.
- If a formula becomes the main source of truth, consider moving that data into note frontmatter instead.

## Validation

Before finishing a Base:

- Confirm the file is valid YAML.
- Confirm every property in `order`, `properties`, or `summaries` exists.
- Confirm every `formula.X` referenced is defined.
- Confirm filters match the real frontmatter values used in the vault.
- Confirm the view answers one clear question instead of trying to be a universal dashboard.
