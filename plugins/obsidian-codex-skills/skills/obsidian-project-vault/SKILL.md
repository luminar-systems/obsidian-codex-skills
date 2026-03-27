---
name: obsidian-project-vault
description: Plan, structure, and evolve an Obsidian knowledge vault for software projects. Use when the user wants to design a vault layout, define note conventions, connect Markdown notes with Bases and Canvas, or asks for a second-brain workflow for engineering projects, ADRs, meetings, incidents, systems, or team knowledge.
---

# Obsidian Project Vault

Use this skill as the coordinator for a software-project vault. It helps decide what should become a note, a Base, or a Canvas, and keeps the vault consistent so the specialized skills can operate without schema drift.

## Workflow

1. Identify the vault goal: project execution, architecture memory, incident response, meeting capture, or all of them.
2. Define the core note types and frontmatter conventions. See [VAULT_STRUCTURE.md](references/VAULT_STRUCTURE.md).
3. Decide which recurring views should exist as Bases. See [PLAYBOOKS.md](references/PLAYBOOKS.md).
4. Decide which concepts deserve Canvas maps instead of plain notes.
5. Create or update the supporting notes, Bases, and Canvas files with the specialized skills.
6. Re-check that naming, tags, and properties are consistent across the vault.

## Routing Guide

- Use `obsidian-project-markdown` for `.md` notes with frontmatter, wikilinks, embeds, tags, and callouts.
- Use `obsidian-project-bases` for `.base` dashboards, registries, and filters powered by note metadata.
- Use `obsidian-project-canvas` for `.canvas` architecture maps, timelines, dependency maps, and decision graphs.
- Use more than one skill in the same task when the vault artifact should exist in several forms, such as an ADR note plus an ADR register plus a decision map.

## Design Principles

- Prefer one canonical place for each fact.
- Keep notes atomic enough to be linked and reused.
- Use consistent frontmatter so Bases stay simple.
- Use Canvas to clarify relationships, not to hide missing note structure.
- Favor durable names over clever or temporary names.

## Common Deliverables

Read [PLAYBOOKS.md](references/PLAYBOOKS.md) for more detailed patterns.

- Project hub note plus a project overview Base.
- ADR note plus an ADR register Base plus a decision Canvas.
- Incident note plus an incident tracker Base plus a timeline Canvas.
- Service note plus a dependency Canvas plus a stale-notes Base for upkeep.

## Validation

Before considering the vault structure complete:

- Confirm naming, tags, and property names are reused consistently.
- Confirm each repeated concept has a canonical note instead of several partial notes.
- Confirm each Base answers a clear operational question.
- Confirm each Canvas links back to durable notes instead of becoming an isolated artifact.
