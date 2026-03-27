# Layout Patterns

Pick one layout pattern early and keep it consistent across the canvas.

## Architecture Overview

- Arrange lanes from left to right: actor, entrypoint, app/service, data store, external dependency.
- Put summary text above or below the main flow, not in the middle of it.
- Use groups for bounded contexts or infrastructure layers.

## Dependency Map

- Place the focal service in the center.
- Put upstream dependencies on the left and downstream effects on the right.
- Group by domain when the number of nodes grows past a simple star layout.

## Incident Timeline

- Use a horizontal sequence of event nodes ordered by time.
- Add text nodes for impact, root cause, and remediation.
- Link the timeline to runbooks, dashboards, and ADRs with file nodes.

## Decision Map

- Put the canonical ADR in the center.
- Place alternatives on one side and consequences on the other.
- Use labeled edges such as `rejected`, `depends on`, `impacts`, or `validated by`.
