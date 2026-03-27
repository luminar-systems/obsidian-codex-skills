# Linking and Embeds

Use wikilinks to make the vault navigable as a graph, not a pile of documents.

## Wikilink Patterns

```markdown
[[Project - Payments Platform]]
[[Service - Billing API|Billing API]]
[[ADR-012 - Use Postgres Read Replicas#Decision]]
[[Incident - Checkout Timeout - 2026-03-26#Timeline]]
```

## What to Link

- Projects, services, repos, teams, incidents, runbooks, and decisions.
- Any concept mentioned repeatedly across notes.
- Source notes that explain the rationale behind a statement.

## What Not to Link Excessively

- Every repeated noun in a paragraph.
- Temporary ideas that do not yet deserve a canonical note.
- Generic terms with no vault-specific meaning.

## Embed Patterns

```markdown
![[Architecture - Billing Overview.canvas]]
![[ADR-012 - Use Postgres Read Replicas#Consequences]]
![[images/checkout-sequence.png|700]]
```

## Naming Guidance

- Prefer durable titles over ambiguous short names.
- Date-first naming works well for meetings and incidents.
- Use prefixes like `ADR-`, `Runbook -`, `Service -`, or `Project -` when they help disambiguate.
