---
name: html
description: Generate clean, minimal monochrome dark HTML plans and decision trees. Contains strictly Overview and Key Decisions sections with custom override textareas and automatic remote publishing to vps.aryansingh.space/imp. Use when the user asks for an HTML plan, architecture review, or executes /html.
---

# Minimal Monochrome HTML Plan & Decision Generator (`/html`)

Generates clean, focused, monochrome dark-mode HTML documents containing strictly the **Overview & Plan** and **Key Decisions**.

---

## 1. Document Structure (Strictly 2 Sections)

Do not generate bloated extra pages (no separate tabs for data models, protocols, roadmaps, diagrams, compliance, etc.). Keep the document strictly to:
1. **`[01. Overview & Plan]`**: Problem statement, proposed solution, architectural rationale, and concise execution steps.
2. **`[02. Key Decisions]`**: Interactive decision cards with choices (2+ options) and custom specification textareas for user overrides.

*Note: Do NOT generate Mermaid diagrams. They are brittle and cause syntax errors in browser rendering. Use clean text, code blocks, or HTML tables if structured data is needed.*

---

## 2. Remote Access & Publishing (`vps.aryansingh.space/imp`)

Whenever generating or updating an HTML plan:
1. Save the file to `<project_root>/omp-html/<slug>.html`.
2. **Deploy Remotely**: Run the deployment script via bash:
   ```bash
   /home/azureuser/.local/bin/deploy-html-plan <path_to_html_file> <slug>.html
   ```
3. **Present Links**:
   ```text
   Plan generated and accessible remotely:
   - Remote URL: https://vps.aryansingh.space/imp/<slug>.html
   - Remote Index: https://vps.aryansingh.space/imp/
   - Local File: file:///<absolute_path>/omp-html/<slug>.html
   ```

---

## 3. Styling & Color Rules

- **Palette**: Dark background (`#0c0c0c`), cards (`#121212`, `#141414`), borders (`#262626`), white text (`#ffffff` headings, `#d4d4d4` body).
- **Typography**: `Inter` and `JetBrains Mono`.
- **Accents (3 only)**: Yellow (`#eab308` / `#fef08a`), Red (`#ef4444` / `#fca5a5`), Green (`#22c55e` / `#86efac`).
- **Corners**: `border-radius: 8px` (cards/tables), `6px` (inputs/buttons/callouts), `4px` (badges). Zero emojis.

---

## 4. Key Decision Component

```html
<div class="decision-block">
  <div class="decision-title">[DECISION] Title</div>
  <div class="options-grid">
    <label class="option-label selected" onclick="handleAutoSaveOption('choice_name', 'Option A', this)">
      <input type="radio" name="choice_name" value="Option A" checked="checked">
      <div>
        <div class="option-name">Option A <span class="badge badge-done">RECOMMENDED</span></div>
        <div class="option-desc">Description of Option A...</div>
      </div>
    </label>
    <label class="option-label" onclick="handleAutoSaveOption('choice_name', 'Option B', this)">
      <input type="radio" name="choice_name" value="Option B">
      <div>
        <div class="option-name">Option B</div>
        <div class="option-desc">Description of Option B...</div>
      </div>
    </label>
  </div>
  <div class="custom-answer-block">
    <label class="custom-answer-title" for="custom-spec-choice_name">[CUSTOM OVERRIDE / SPECIFICATION NOTES]</label>
    <textarea id="custom-spec-choice_name" class="custom-answer-textarea" placeholder="Type custom constraints..." oninput="handleCustomAnswer('choice_name', this.value, this)"></textarea>
  </div>
  <span id="auto-sync-status" class="sync-status">[STATUS: AUTO-SAVED]</span>
</div>
```

---

## 5. Inspection Protocol

When the user returns with "proceed", "apply choices", or "implement":
1. Read `<project_root>/omp-html/<slug>.html` and inspect `<meta name="omp-decisions">`, `checked="checked"` inputs, and `.custom-answer-textarea` text content.
2. Execute the implementation strictly adhering to the user's chosen options and custom notes.
