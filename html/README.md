# Monochrome HTML Plan & Decision Generator (`/html`)

A minimalist, unboxed skill and slash command plugin for generating clean, fluid monochrome dark-mode HTML architecture proposals, implementation plans, and decision matrices with a single view-toggle button.

## Core Features

1. **Unboxed Layout & Single Toggle Button**:
   - Clean, fluid typography without heavy box containers or card wrappers.
   - Exactly **one toggle button** in the top bar (`View Decisions →` / `← Back to Plan`) to cleanly switch between the Plan view and Decisions view.
   - No complex multi-tab navigation bars or fragile diagrams.
2. **Key Decisions with Custom Answer Textareas**:
   - Interactive decision cards with radio choices.
   - Dedicated `[CUSTOM ARCHITECTURAL OVERRIDE NOTES]` textarea for typing freeform constraints or modifications.
3. **Real-Time Auto-Save**:
   - Updates `<meta name="omp-decisions">`, local server, and DOM in real time.
4. **Remote Access & Forwarding**:
   - Seamlessly publishes plans to public HTTPS endpoints (e.g. `https://vps.aryansingh.space/imp/<slug>.html`) for remote browser access.
5. **Modern Monochrome Design**:
   - Pure dark neutral background (`#0c0c0c`), `#ffffff` bold headings, refined rounded controls, and strictly 3 accent colors (Yellow alert, Red error/risk, Green success). Zero emojis.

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
