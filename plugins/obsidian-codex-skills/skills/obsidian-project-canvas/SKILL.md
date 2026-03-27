---
name: obsidian-project-canvas
description: Create and edit JSON Canvas (`.canvas`) files for software-project knowledge vaults in Obsidian. Use when working with `.canvas` files or when the user mentions architecture maps, mind maps, flowcharts, dependency maps, incident timelines, or visual knowledge maps for a software project vault.
---

# Obsidian Project Canvas

Create Canvas files that complement notes instead of replacing them. Prefer file nodes for canonical notes, text nodes for summaries or questions, group nodes for bounded domains, and edges that express a single relationship clearly.

## Workflow

1. Decide what the canvas is for: architecture overview, dependency map, delivery flow, decision map, or incident timeline.
2. Create or parse the `.canvas` JSON and keep the top-level shape valid.
3. Add nodes with unique 16-character hex IDs and non-overlapping coordinates.
4. Prefer file nodes that point to canonical notes already in the vault.
5. Use edges to express one relationship at a time, optionally with labels.
6. Validate that JSON parses and every edge references an existing node.

## Core Structure

```json
{
  "nodes": [],
  "edges": []
}
```

- `nodes` holds text, file, link, and group nodes.
- `edges` connects nodes through `fromNode` and `toNode`.
- Keep IDs unique across nodes and edges.

## Node Strategy

Read [NODE_CONVENTIONS.md](references/NODE_CONVENTIONS.md) before adding or reshaping a canvas.

- Use `file` nodes for ADRs, service notes, runbooks, project notes, or architecture docs.
- Use `text` nodes for concise synthesis, open questions, legends, or next steps.
- Use `group` nodes to frame systems, phases, teams, or layers.
- Use `link` nodes only for external systems or references that should stay outside the vault.

## Example

```json
{
  "nodes": [
    {
      "id": "6f0ad84f44ce9c17",
      "type": "file",
      "x": 0,
      "y": 0,
      "width": 360,
      "height": 220,
      "file": "Architecture/Service - Billing API.md"
    },
    {
      "id": "a1b2c3d4e5f67890",
      "type": "text",
      "x": 460,
      "y": 0,
      "width": 320,
      "height": 180,
      "text": "## Key Risk\\n\\nRetries can duplicate downstream writes."
    }
  ],
  "edges": [
    {
      "id": "0123456789abcdef",
      "fromNode": "6f0ad84f44ce9c17",
      "fromSide": "right",
      "toNode": "a1b2c3d4e5f67890",
      "toSide": "left",
      "toEnd": "arrow",
      "label": "risk"
    }
  ]
}
```

## Layout Patterns

Read [LAYOUT_PATTERNS.md](references/LAYOUT_PATTERNS.md) to choose a layout before placing nodes.

- Architecture overview: left-to-right flow across user, edge, app, data, and external systems.
- Dependency map: central system in the middle with incoming and outgoing dependencies grouped around it.
- Incident timeline: horizontal timeline with file nodes for events and text nodes for observations or decisions.
- Decision map: one ADR in the center with surrounding alternatives, consequences, and related services.

## Validation

Before finishing a canvas:

- Confirm the file is valid JSON.
- Confirm every edge points to existing nodes.
- Confirm text nodes summarize instead of duplicating full note bodies.
- Confirm file node paths match real vault files.
- Confirm spacing is readable and groups do not hide key relationships.
