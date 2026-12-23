# claude-skills

Skills for [Claude Code](https://code.claude.com/docs/en/skills), collected from their original authors.

| Skill | Source | License |
|-------|--------|---------|
| `ponytail` and `ponytail-*` | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) 5.4.0 | MIT |
| `grill-me` | [mattpocock/skills](https://github.com/mattpocock/skills) (earlier, self-contained version) | MIT |
| `llm-wiki` | [sammcj/agentic-coding](https://github.com/sammcj/agentic-coding/tree/main/Skills/llm-wiki) | MIT |
| `systematic-debugging` | [sammcj/agentic-coding](https://github.com/sammcj/agentic-coding/tree/main/Skills/systematic-debugging) | Apache 2.0 |
| `graphify` (Windows version) | [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) 0.9.132 | Apache 2.0, parts MIT |
| `frontend-design` | [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/frontend-design) | Apache 2.0 |

Each skill folder includes its license.

## Use

Open this repo in Claude Code and the skills load automatically. To use them in every project, copy the folders in `.claude/skills/` to `~/.claude/skills/`.

## Secret check

Before committing to this repo, install [gitleaks](https://github.com/gitleaks/gitleaks) and turn on the check once per clone:

```
git config core.hooksPath .githooks
```
