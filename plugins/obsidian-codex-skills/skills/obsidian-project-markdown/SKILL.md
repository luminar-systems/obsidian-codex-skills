---
name: obsidian-project-markdown
description: Create and edit Obsidian Flavored Markdown for software-project knowledge vaults. Use when working with `.md` files in Obsidian or when the user mentions project notes, wikilinks, embeds, callouts, YAML frontmatter, tags, ADRs, meeting notes, incident notes, architecture notes, or a second-brain vault for software work.
---

# Obsidian Project Markdown

Create notes that are easy to browse by humans and predictable for Bases and Canvas. Prefer atomic notes, stable filenames, frontmatter-first structure, and explicit wikilinks between related concepts, decisions, people, systems, and meetings.

## Workflow

1. Choose a note type and filename.
2. Add standardized frontmatter from [FRONTMATTER.md](references/FRONTMATTER.md).
3. Write the body in standard Markdown with one H1 and scannable sections.
4. Add wikilinks to related notes, not plain-text mentions.
5. Use callouts sparingly to highlight decisions, risks, next steps, or caveats. See [CALLOUTS.md](references/CALLOUTS.md).
6. Embed relevant notes, diagrams, screenshots, or PDFs with `![[...]]`.
7. Validate that YAML parses, links resolve, and tags follow the vault taxonomy.

## Vault Conventions

- Prefer one note per durable concept: project, service, ADR, meeting, incident, glossary term, runbook, or person.
- Keep note titles stable and descriptive. Good examples: `ADR-012 - Use Postgres Read Replicas`, `2026-03-26 - API Planning`, `Service - Billing API`.
- Put durable metadata in frontmatter and keep inline tags for strong semantic emphasis only.
- Prefer `[[wikilinks]]` for anything inside the vault so renames stay safe.
- Use embeds for canonical assets or reusable context, not as a substitute for the current note's own summary.
- Keep each note understandable on its own before relying on outbound links.

## Core Syntax

```markdown
[[Note Name]]
[[Note Name|Display Text]]
[[Note Name#Heading]]
[[#Heading in same note]]

![[Architecture Diagram.png]]
![[ADR-012 - Use Postgres Read Replicas]]
![[ADR-012 - Use Postgres Read Replicas#Decision]]

> [!info]
> Context or background.

> [!warning] Risk
> Something that can break, drift, or require monitoring.

#backend
#project/payments
```

## Project Note Patterns

Use these note types often in software vaults. For field sets and templates, read [FRONTMATTER.md](references/FRONTMATTER.md).

- Project notes: goals, scope, stakeholders, repos, environments, and active links.
- ADRs: context, decision, consequences, alternatives, and implementation status.
- Meeting notes: date, attendees, decisions, blockers, and action items.
- Incident notes: timeline, impact, root cause, mitigations, and follow-up tasks.
- Concept notes: explain one architecture idea, domain term, API, or workflow.

## Linking Heuristics

Read [LINKING.md](references/LINKING.md) when building or refactoring note relationships.

- Link the first meaningful mention of a related note in each section.
- Prefer `[[canonical note]]` over linking many near-duplicates.
- When a concept deserves its own lifecycle, split it into its own note and link it.
- Use aliases in frontmatter when a note has common alternate names.
- Backfill links after drafting so the note participates in the vault graph.

## Validation

Before finishing a note:

- Confirm the frontmatter is valid YAML.
- Confirm tags use the approved taxonomy and not ad hoc variants.
- Confirm every important entity mentioned at least once is linked or intentionally plain text.
- Confirm embeds point to existing files.
- Confirm the note can be understood without opening several other notes first.
