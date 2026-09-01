# Monochrome HTML Plan & Decision Generator (`/html`)

A focused skill and slash command plugin for generating clean, monochrome dark-mode HTML architecture proposals, implementation plans, code reviews, and decision matrices.

## Core Features

1. **Focused 2-Section Architecture**:
   - **`[01. Overview & Plan]`**: Problem context, architecture proposal, and execution steps.
   - **`[02. Key Decisions]`**: Interactive decision cards with choices and freeform override textareas.
   - Eliminates bloated extra pages (no brittle diagrams or unnecessary tabs) for clean, fast reviews.
2. **Decisions with Custom Answer Textareas**:
   - Support for multiple architectural options in responsive cards.
   - Dedicated `[CUSTOM ARCHITECTURAL OVERRIDE / SPECIFICATION NOTES]` textarea for typing custom constraints or modifications.
3. **Real-Time Auto-Save**:
   - Updates `<meta name="omp-decisions">`, local server, and DOM in real time.
4. **Remote Access & Forwarding**:
   - Seamlessly publishes plans to public HTTPS endpoints (e.g. `https://vps.aryansingh.space/imp/<slug>.html`) for remote browser access.
5. **Modern Monochrome Design**:
   - Pure dark neutral background (`#0c0c0c`), `#ffffff` bold headings, refined rounded corners, and strictly 3 accent colors (Yellow alert, Red error/risk, Green success). Zero emojis.

---

## Installation & Setup

This skill is registered in:
- `~/.config/opencode/skills/html/SKILL.md`
- `~/.claude/skills/html/SKILL.md`
- `~/.agents/skills/html/SKILL.md`
- `~/.config/opencode/command/html.md`

### Usage

In any agent session, run:

```bash
/html architecture plan for real-time notification service
```

Or in conversation:
> "Generate an HTML plan for our auth service migration"
