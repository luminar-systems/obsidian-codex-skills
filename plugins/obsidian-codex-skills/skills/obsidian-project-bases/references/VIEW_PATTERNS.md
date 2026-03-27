# View Patterns

Adapt these patterns instead of inventing every Base from scratch.

## ADR Register

```yaml
filters: 'type == "adr"'

views:
  - type: table
    name: "ADRs"
    order:
      - file.name
      - status
      - decision_date
      - owners
      - related
```

## Meeting Feed

```yaml
filters:
  and:
    - 'type == "meeting"'
    - 'project == "payments-platform"'

views:
  - type: list
    name: "Meetings"
    order:
      - file.name
      - date
      - attendees
```

## Incident Radar

```yaml
filters: 'type == "incident"'

views:
  - type: cards
    name: "Open incidents"
    filters:
      and:
        - 'status != "resolved"'
    order:
      - file.name
      - severity
      - status
      - owners
```

## Project Overview

```yaml
filters: 'project == "payments-platform"'

views:
  - type: table
    name: "Notes"
    order:
      - file.name
      - type
      - status
      - updated

  - type: cards
    name: "Open questions"
    filters:
      and:
        - 'status == "blocked" || status == "draft"'
    order:
      - file.name
      - type
      - owners
```
