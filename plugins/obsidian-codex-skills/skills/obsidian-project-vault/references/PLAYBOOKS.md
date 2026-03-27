# Vault Playbooks

These playbooks show how to combine notes, Bases, and Canvas for common software workflows.

## ADR Playbook

1. Create an ADR note with decision context and consequences.
2. Add the note to an ADR register Base filtered by `type == "adr"`.
3. Build a decision Canvas that links the ADR to affected services and alternatives.

## Incident Playbook

1. Create an incident note with timeline, impact, cause, and follow-up actions.
2. Add it to an incident tracker Base showing severity, status, and owners.
3. Create a timeline Canvas that connects events, dashboards, and remediation notes.

## Architecture Playbook

1. Create one note per service or bounded context.
2. Link related services with wikilinks in the notes.
3. Create a dependency Canvas that maps upstream and downstream systems.
4. Add a Base to surface stale service notes that need review.
