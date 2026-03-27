# Obsidian Codex Skills

Community Codex skills for building a software-project knowledge vault in Obsidian.

> **Disclaimer:** This is a community-created Codex plugin. It is not affiliated with, endorsed by, or officially connected to [Obsidian](https://obsidian.md/) (developed by Dynalist Inc.). "Obsidian" is a trademark of Dynalist Inc. This plugin simply provides Codex skills that help users work with Obsidian-flavored Markdown, Bases, and JSON Canvas files.

## Quick Start

1. Add this repository as a Codex plugin marketplace source, or open it locally in Codex as a repo marketplace.
2. Ask Codex: *"Create a linked Obsidian note for this feature decision."*
3. Install the `obsidian-codex-skills` plugin from this repository's marketplace entry.
4. The plugin routes your request to the right skill automatically: Markdown for notes, Bases for dashboards, Canvas for diagrams, and Vault for coordination.

## Skills Included

| Skill | Purpose | Use when... |
|---|---|---|
| `obsidian-project-vault` | Design and coordinate the vault structure | Planning the overall vault, choosing folders, defining note types |
| `obsidian-project-markdown` | Create linked Obsidian Markdown notes | Writing notes with wikilinks, callouts, frontmatter, tags |
| `obsidian-project-bases` | Build `.base` dashboards and registries | Creating filterable views, property schemas, formulas |
| `obsidian-project-canvas` | Create `.canvas` maps and diagrams | Building visual system maps, flowcharts, mind maps |

## Repository Structure

```text
.agents/plugins/marketplace.json
plugins/obsidian-codex-skills/
  .codex-plugin/plugin.json
  assets/
    icon.svg
    logo.svg
  skills/
    obsidian-project-vault/
    obsidian-project-markdown/
    obsidian-project-bases/
    obsidian-project-canvas/
```

## Local Testing

1. Open this repository in Codex.
2. Point Codex to the repo marketplace if needed.
3. Install the `obsidian-codex-skills` plugin from the marketplace entry in this repo.
4. Restart Codex if the new skills do not appear immediately.

## Before Publishing

- Confirm the final GitHub URL still matches `plugins/obsidian-codex-skills/.codex-plugin/plugin.json`.
- Add screenshots under `plugins/obsidian-codex-skills/assets/` if you want richer marketplace presentation.
- Keep trademark and affiliation language in this README and `NOTICE`, not inside the MIT license body.

## License

MIT. See [LICENSE](LICENSE).

Trademark and non-affiliation details are documented in [NOTICE](NOTICE).
