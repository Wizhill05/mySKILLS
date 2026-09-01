---
description: Create a clean monochrome HTML plan containing strictly Overview & Plan and Key Decisions with custom override textareas and remote publishing to vps.aryansingh.space/imp
---

Generate a focused, clean monochrome dark-gray HTML plan based on the following request:

$ARGUMENTS

Follow the rules from `skill://html`:
1. **Strictly 2 Sections**: Generate only `[01. Overview & Plan]` and `[02. Key Decisions]`. Do NOT create extra pages for data models, protocols, roadmaps, compliance, or diagrams.
2. **No Mermaid Diagrams**: Do not use Mermaid.js diagrams to avoid syntax errors.
3. **Decisions with Custom Overrides**: Include interactive decision cards (radios) plus custom specification textareas for user input.
4. **Modern Monochrome Design**: Dark background (`#0c0c0c`), cards (`#121212`), crisp white headings, yellow/red/green accents, and zero emojis.
5. **Mandatory Remote Publishing**: Save to `<project_root>/omp-html/<slug>.html`, deploy via `/home/azureuser/.local/bin/deploy-html-plan <path> <slug>`, and present the remote URL `https://vps.aryansingh.space/imp/<slug>.html`.
