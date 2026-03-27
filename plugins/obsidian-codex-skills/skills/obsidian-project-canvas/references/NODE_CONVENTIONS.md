# Node Conventions

Use a small set of predictable node roles so canvases stay readable.

## Preferred Node Roles

- `file`: Canonical vault note. Use for services, ADRs, projects, incidents, runbooks, and diagrams.
- `text`: Summary, hypothesis, legend, question, or short checklist.
- `group`: Visual boundary around a subsystem, phase, owner, or topic.
- `link`: External URL that should remain outside the vault.

## Practical Rules

- Prefer `file` nodes when a note already exists.
- Prefer `text` nodes when the content is canvas-only scaffolding, not durable knowledge.
- Keep text nodes short enough to scan without opening them.
- Use groups to reduce clutter, not to replace labels on nodes and edges.

## Suggested Colors

- `"4"` for stable system or project areas.
- `"2"` for warnings, risks, or fragile integrations.
- `"5"` for references, observability, or external inputs.
- `"1"` for incidents or critical failure paths.

Treat colors as cues, not the only way to communicate meaning.
