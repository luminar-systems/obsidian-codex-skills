# Callout Conventions

Use callouts to compress meaning, not to decorate every section.

## Recommended Types

- `> [!info]`: Background or supporting context.
- `> [!tip]`: Practical shortcut or implementation advice.
- `> [!warning]`: Risk, caveat, migration hazard, or operational concern.
- `> [!danger]`: High-impact failure mode or security issue.
- `> [!success]`: Confirmed outcome, shipped milestone, or remediation completed.
- `> [!question]`: Open decision or unresolved assumption.
- `> [!example]`: Concrete usage example, request, payload, or scenario.
- `> [!quote]`: Exact statement from a meeting or source.

## Software-Project Patterns

```markdown
> [!warning] Rollout risk
> Enabling this flag before the migration finishes will cause write failures.

> [!question] Open dependency
> Do we still need Redis if the queue moves to Postgres?

> [!success] Decision
> Team agreed to store audit events in the warehouse, not in the OLTP database.
```

## Rules

- Prefer one strong callout over several weak ones.
- Give custom titles when scanning speed matters.
- Use foldable callouts only for long background or verbose evidence.
- Do not hide critical conclusions inside collapsed callouts.
