---
name: html
description: Generate clean, unboxed monochrome dark HTML plans with a single toggle button to switch between Plan and Decisions. Includes custom override textareas and automatic remote publishing to vps.aryansingh.space/imp. Use when user asks for an HTML plan, architecture review, or executes /html.
---

# Unboxed Monochrome HTML Plan & Decision Generator (`/html`)

Generates clean, unboxed, fluid monochrome dark-mode HTML documents with a single view-toggle button (`[View Decisions →]` / `[← Back to Plan]`).

---

## 1. Unboxed Layout & Single Toggle Button

- **No Boxed Cards**: Content flows cleanly without heavy card borders or boxed container wrappers.
- **Single Toggle Button**: Exactly ONE button in the top bar to toggle between the **Plan** view (`#view-plan`) and **Decisions** view (`#view-decisions`). No navigation bar or multi-tab lists.
  - On Plan view: button shows `View Decisions →`
  - On Decisions view: button shows `← Back to Plan`
- **Strictly 2 Views**:
  1. `view-plan`: Problem context, architecture proposal, and execution steps.
  2. `view-decisions`: Decision cards (radio choices) with custom specification textareas for user overrides.
- **No Mermaid Diagrams**: Do not use Mermaid.js. Use clean text, lists, code blocks, or HTML tables.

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

- **Palette**: Dark background (`#0c0c0c`), borders (`#222222`), white text (`#ffffff` headings, `#d4d4d4` body).
- **Typography**: `Inter` and `JetBrains Mono`.
- **Accents (3 only)**: Yellow (`#eab308`), Red (`#ef4444`), Green (`#22c55e` / `#86efac`).
- **Corners**: `border-radius: 6px` (buttons/inputs), `4px` (badges). Zero emojis.

---

## 4. Single-Toggle Engine & Decision Pattern

```html
<header class="top-bar">
  <div class="title-group">
    <span class="badge">[PLAN] SPECIFICATION</span>
    <h1>Title</h1>
    <div class="meta-row"><span>DATE: ...</span> <span>HOSTED: <a href="https://vps.aryansingh.space/imp/">vps.aryansingh.space/imp</a></span></div>
  </div>
  <button type="button" id="viewToggleBtn" class="view-toggle-btn" onclick="toggleView()">View Decisions &rarr;</button>
</header>

<main id="view-plan" class="view-pane active">
  <h2>Overview</h2>
  <p>...</p>
</main>

<main id="view-decisions" class="view-pane">
  <h2>Key Decisions</h2>
  <div class="decision-section">
    <div class="decision-title">[DECISION] Title</div>
    <div class="options-grid">
      <label class="option-label selected" onclick="handleAutoSaveOption('choice', 'Option A', this)">
        <input type="radio" name="choice" value="Option A" checked="checked">
        <div><strong>Option A</strong><p>Details...</p></div>
      </label>
    </div>
    <div class="custom-override-block">
      <label class="custom-override-title" for="custom-spec-choice">[CUSTOM OVERRIDE NOTES]</label>
      <textarea id="custom-spec-choice" class="custom-override-textarea" placeholder="Type custom constraints..." oninput="handleCustomAnswer('choice', this.value, this)"></textarea>
    </div>
  </div>
  <span id="auto-sync-status" class="sync-status">[STATUS: AUTO-SAVED]</span>
</main>
```

---

## 5. Inspection Protocol

When the user returns with "proceed", "apply choices", or "implement":
1. Read `<project_root>/omp-html/<slug>.html` and inspect `<meta name="omp-decisions">`, `checked="checked"` inputs, and `.custom-override-textarea` text content.
2. Execute the implementation strictly adhering to the user's chosen options and custom notes.
