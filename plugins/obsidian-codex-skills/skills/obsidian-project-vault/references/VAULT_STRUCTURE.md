# Vault Structure

Use a structure that scales from one project to many projects without changing the schema every month.

## Recommended Folders

```text
Projects/
Architecture/
ADRs/
Meetings/
Incidents/
Runbooks/
People/
Assets/
Dashboards/
Canvas/
```

## Recommended Note Types

- `project`
- `service`
- `adr`
- `meeting`
- `incident`
- `runbook`
- `concept`
- `person`

## Shared Conventions

- Use one H1 per note.
- Match the H1 with the `title` frontmatter when practical.
- Use ISO dates for all date properties.
- Keep tags broad and reusable.
- Prefer prefixes such as `Project -`, `Service -`, `Runbook -`, and `ADR-`.
