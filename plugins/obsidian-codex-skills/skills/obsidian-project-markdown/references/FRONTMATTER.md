# Frontmatter Standards

Use a compact, repeatable property schema so notes can power Bases and Canvas without per-note guesswork.

## Shared Properties

Use these properties when they are known:

```yaml
---
title: Service - Billing API
type: service
status: active
project: payments-platform
area: backend
tags:
  - project/payments
  - backend
aliases:
  - Billing API
owners:
  - platform-team
created: 2026-03-26
updated: 2026-03-26
source:
  - https://internal.example/spec
related:
  - "[[ADR-012 - Use Postgres Read Replicas]]"
reviewed: 2026-04-15
---
```

## Recommended Fields

- `title`: Human-readable canonical title. Usually matches the H1.
- `type`: One of `project`, `service`, `adr`, `meeting`, `incident`, `concept`, `runbook`, `person`, `repo`, `task`.
- `status`: Lifecycle state such as `idea`, `draft`, `active`, `blocked`, `done`, `deprecated`.
- `project`: Stable machine-friendly project identifier.
- `area`: Broad domain such as `backend`, `frontend`, `infra`, `product`, `security`, `data`.
- `tags`: Broad taxonomy tags. Prefer reusable branches like `project/payments`.
- `aliases`: Alternate names, acronyms, or legacy names.
- `owners`: Team or person slugs.
- `created`, `updated`, `reviewed`: ISO dates.
- `source`: URLs, tickets, docs, or other origins.
- `related`: Canonical wikilinks to sibling notes.

## Templates

### ADR

```yaml
---
title: ADR-012 - Use Postgres Read Replicas
type: adr
status: accepted
project: payments-platform
area: backend
tags:
  - adr
  - project/payments
decision_date: 2026-03-26
owners:
  - platform-team
related:
  - "[[Service - Billing API]]"
---
```

### Meeting

```yaml
---
title: 2026-03-26 - API Planning
type: meeting
status: done
project: payments-platform
tags:
  - meeting
  - project/payments
date: 2026-03-26
attendees:
  - ana
  - luis
related:
  - "[[Project - Payments Platform]]"
---
```

### Incident

```yaml
---
title: Incident - Checkout Timeout - 2026-03-26
type: incident
status: mitigated
project: payments-platform
area: backend
tags:
  - incident
  - project/payments
severity: sev-2
started_at: 2026-03-26 09:12
ended_at: 2026-03-26 10:03
owners:
  - sre
related:
  - "[[Runbook - Checkout Recovery]]"
---
```

## Rules

- Use ISO dates so Bases formulas stay predictable.
- Keep property names stable across the vault.
- Prefer lists for multi-value fields like `tags`, `aliases`, `owners`, `related`, and `source`.
- Do not invent new property names when an existing shared field already fits.
