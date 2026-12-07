# mySKILLS

A collection of custom skills, plugins, and slash commands for [Oh My Pi (OMP)](https://github.com/) / Pi coding agent harness.

## Skills Catalog

| Skill / Command | Description | Directory |
|---|---|---|
| **`/html` (`html`)** | Structured, minimalist dark-gray HTML implementation plans, architecture designs, reviews, and interactive decision trees with large Mermaid diagrams and tables. | [`html/`](./html) |
| **`use-gemini-neon`** | Hand reviews, research and builds to Gemini's Neon model in the Gemini web app, with full access to your machine through [fatmpc-mcp](https://github.com/Wizhill05/fatmpc-mcp). Useful if you have a free AI Pro account with Neon in the Gemini app but not in Antigravity. Includes first-time setup. | [`use-gemini-neon/`](./use-gemini-neon) |

---

## Installation into OMP

To install all skills into your local OMP environment:

```bash
# Copy skills into OMP agent directories
cp -r html ~/.omp/agent/skills/
cp html/commands/html.md ~/.omp/agent/commands/
```

## Installation into Claude Code

Skills that are plain `SKILL.md` folders also work in Claude Code:

```bash
cp -r use-gemini-neon ~/.claude/skills/
```
