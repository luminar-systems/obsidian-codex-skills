# Formula Patterns

Keep formulas short, named, and tied to one question.

## Common Examples

```yaml
formulas:
  age_days: '(today() - date(created)).days'
  stale_days: '(today() - date(updated)).days'
  is_overdue: 'if(due, today() > date(due), false)'
  owner_count: 'if(owners, owners.length(), 0)'
  status_icon: 'if(status == "done", "done", if(status == "blocked", "blocked", "active"))'
```

## Notes

- `date(string)` is useful when the underlying property is stored as text.
- Date subtraction returns a Duration; access `.days` before applying number methods.
- Prefer formula names that explain intent, such as `stale_days` instead of `x1`.
- If a formula repeats across many Bases, keep the exact same name for consistency.
