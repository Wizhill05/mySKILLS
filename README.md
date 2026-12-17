# mySKILLS

A collection of custom skills, plugins, and slash commands for [Oh My Pi (OMP)](https://github.com/) / Pi coding agent harness.

## Skills Catalog

| Skill / Command | Description | Directory |
|---|---|---|
| **`/html` (`html`)** | Structured, minimalist dark-gray HTML implementation plans, architecture designs, reviews, and interactive decision trees with large Mermaid diagrams and tables. | [`html/`](./html) |
| **`agy-at-home`** | Hand reviews, research, and builds to the Gemini web app's Deeper analysis model, with direct access to your machine through [AGY at Home](https://github.com/Wizhill05/agy-at-home). Useful when you have Deeper analysis in the Gemini web app but not in your coding tools. Includes first-time setup. | [`agy-at-home/`](./agy-at-home) |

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
cp -r agy-at-home ~/.claude/skills/
```
