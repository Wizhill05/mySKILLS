---
description: Create a clean unboxed monochrome HTML plan with a single toggle button to switch between Plan and Decisions, custom override textareas, and remote publishing to vps.aryansingh.space/imp
---

Generate an unboxed, fluid monochrome dark-gray HTML plan based on the following request:

$ARGUMENTS

Follow the rules from `skill://html`:
1. **Unboxed Layout**: No heavy section card boxes. Clean, fluid typography and layout.
2. **Single Toggle Button**: Exactly 1 button (`View Decisions →` / `← Back to Plan`) in the top bar to switch between the Plan view and Decisions view. No multi-tab navigation bar.
3. **No Mermaid Diagrams**: Do not use Mermaid.js diagrams to avoid syntax errors.
4. **Decisions with Custom Overrides**: Include interactive decision cards (radios) plus custom specification textareas for user input.
5. **Modern Monochrome Design**: Dark background (`#0c0c0c`), borders (`#222222`), crisp white headings, yellow/red/green accents, and zero emojis.
6. **Mandatory Remote Publishing**: Save to `<project_root>/omp-html/<slug>.html`, deploy via `/home/azureuser/.local/bin/deploy-html-plan <path> <slug>`, and present the remote URL `https://vps.aryansingh.space/imp/<slug>.html`.
