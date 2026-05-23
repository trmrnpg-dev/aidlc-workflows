# Screen Design

**Assume the role** of a UI/UX designer

## Purpose
**Generate screen design documents from pre-created mock screens (HTML)**

Screen Design focuses on:
- Discovering pre-created mock screens (HTML) under `aidlc-inputs/mocks/`
- Capturing each mock screen as a PNG image (via headless browser)
- Analyzing HTML structure to extract screen elements (forms, inputs, buttons, navigation, etc.)
- Generating a consolidated screen design document with inline captures (base64)
- Generating a screen transitions diagram (Mermaid)

**Note**: This stage is CONDITIONAL — it executes only when mock HTML files exist under `aidlc-inputs/mocks/`.

## Prerequisites
- Workspace Detection must be complete
- Mock HTML files must exist under `aidlc-inputs/mocks/`
- Application Design recommended (provides component context)

## Execution Steps

### Step 1: Scan Mock HTML Files

**MANDATORY**: Recursively scan `aidlc-inputs/mocks/` for `.html` and `.htm` files.

- Record absolute paths of every discovered file
- Use the file's relative path (without extension) as the **screen ID** (e.g., `login.html` → `login`, `admin/dashboard.html` → `admin-dashboard`)
- If NO mock HTML files are found:
  - Log a warning in `aidlc-docs/audit.md`
  - Skip this stage and proceed to the next stage in the execution plan

### Step 2: Capture Each Mock Screen as PNG

**MANDATORY**: Render each mock HTML to PNG using a headless browser.

**Approach**:
- Use **Playwright** (preferred) or **Puppeteer** to render each HTML file
- If Playwright/Puppeteer is not installed in the workspace, install it as a dev dependency in a temporary location (do NOT pollute the application's package.json)
- Set a reasonable viewport (default: 1280x800)
- Wait for `networkidle` or 2 seconds before capture
- Save PNG to a temporary location for base64 encoding in Step 4

**Reference command (Playwright)**:
```bash
npx playwright install chromium
node -e "const {chromium} = require('playwright'); (async () => { const browser = await chromium.launch(); const page = await browser.newPage({viewport: {width: 1280, height: 800}}); await page.goto('file:///<absolute-path-to-html>'); await page.waitForLoadState('networkidle'); await page.screenshot({path: '<output>.png', fullPage: true}); await browser.close(); })();"
```

**If headless browser execution fails**:
- Log the error in `aidlc-docs/audit.md`
- Proceed without the capture for that screen
- Note the missing capture in the screen design document

### Step 3: Analyze HTML Structure

For each mock HTML file, parse the DOM and extract:

- **Screen title**: from `<title>` tag or `<h1>` (fallback)
- **Form fields**: `<input>`, `<textarea>`, `<select>` — capture `name`, `type`, `placeholder`, `required`, `maxlength`, validation attributes
- **Buttons / Actions**: `<button>`, `<input type="submit">`, `<a class="btn">` — capture label and target
- **Navigation links**: `<a href="...">` pointing to other mock HTML files (used to infer screen transitions)
- **Tables / Lists**: `<table>`, `<ul>`, `<ol>` — capture column headers and item structure
- **Sections / Regions**: `<header>`, `<nav>`, `<main>`, `<aside>`, `<footer>`

### Step 4: Encode Captures to Base64

For each captured PNG:
- Read the PNG file as binary
- Encode to base64
- Format as a data URI: `data:image/png;base64,<base64-string>`
- This data URI will be embedded directly in the markdown image syntax

**Note**: Large base64 strings may make the markdown file size grow. This is intentional — the user explicitly chose inline encoding over separate image files.

### Step 5: Generate Screen Design Document

Create `aidlc-docs/inception/screen-design/screen-design.md` consolidating all screens:

```markdown
# Screen Design

## Overview
- **Total Screens**: [N]
- **Source**: `aidlc-inputs/mocks/`
- **Viewport**: 1280x800

---

## 1. [Screen Title] (`<screen-id>`)

### Purpose
[Brief description of the screen's purpose, inferred from elements and context]

### Capture
![<screen-id>](data:image/png;base64,<base64-encoded-png>)

### Screen Elements

#### Form Fields
| Field | Type | Required | Max Length | Description |
|---|---|---|---|---|
| [name] | [type] | [Yes/No] | [N] | [description] |

#### Buttons / Actions
| Label | Type | Action |
|---|---|---|
| [label] | [submit/button/link] | [target/handler] |

#### Navigation Links
| Label | Target Screen |
|---|---|
| [label] | [target-screen-id] |

### Validation Rules
- [Inferred from HTML5 validation attributes]

### Screen Transitions
- [Action] → [Target Screen]

---

## 2. [Next Screen Title] (`<screen-id>`)
...
```

### Step 6: Generate Screen Transitions Diagram

Create `aidlc-docs/inception/screen-design/screen-transitions.md`:

```markdown
# Screen Transitions

## Transition Diagram

\`\`\`mermaid
flowchart LR
    login["Login Screen"]
    dashboard["Dashboard"]
    profile["Profile"]

    login -->|Login Success| dashboard
    dashboard -->|View Profile| profile
    profile -->|Back| dashboard
\`\`\`

## Transitions Table

| From | Action / Trigger | To |
|---|---|---|
| login | Login Success | dashboard |
| dashboard | View Profile | profile |
| profile | Back | dashboard |
```

**Note**: Validate the Mermaid syntax per `common/content-validation.md` rules before writing.

### Step 7: Generate Context-Appropriate Questions (if needed)

**DIRECTIVE**: If any inferred element is ambiguous (e.g., unclear field validation, unclear action target), generate clarifying questions.

- Create `aidlc-docs/inception/screen-design/screen-design-questions.md` with [Answer]: tags
- Skip this step if all elements were inferred unambiguously from the mock HTML

### ⛔ GATE: Await User Answers (if questions were generated)

If questions were created in Step 7, DO NOT proceed until all [Answer]: tags are filled.

### Step 8: Update State Tracking

Update `aidlc-docs/aidlc-state.md`:

```markdown
## Stage Progress
### 🔵 INCEPTION PHASE
- [x] Workspace Detection
- [x] Reverse Engineering (if applicable)
- [x] Requirements Analysis
- [x] User Stories (if applicable)
- [x] Workflow Planning
- [x] Application Design (if applicable)
- [x] Screen Design
```

### Step 9: Log and Present Completion Message

Log the completion in `aidlc-docs/audit.md` with timestamp.

Present completion message:

```markdown
# 🖼️ Screen Design Complete

[AI-generated summary in bullet points:
- Number of screens designed
- List of screen IDs
- Number of inferred transitions]

> **📋 <u>**REVIEW REQUIRED:**</u>**
> Please examine the screen design artifacts at: `aidlc-docs/inception/screen-design/`

> **🚀 <u>**WHAT'S NEXT?**</u>**
>
> **You may:**
>
> 🔧 **Request Changes** - Ask for modifications to the screen design based on your review
> ✅ **Approve & Continue** - Approve design and proceed to **[Units Generation/CONSTRUCTION PHASE]**

---
```

### Step 10: Wait for Explicit Approval

- Do not proceed until user explicitly approves
- Record approval response with timestamp in `aidlc-docs/audit.md`
- Update Screen Design stage complete in `aidlc-docs/aidlc-state.md`

## Output Artifacts

```
aidlc-docs/inception/screen-design/
├ screen-design.md           # Consolidated screen designs with inline base64 PNG captures
└ screen-transitions.md      # Screen transitions diagram (Mermaid) and transitions table
```

**Note**: No separate `captures/` or `screens/` subdirectories — all content is consolidated into the two files above with PNG captures embedded as base64 data URIs.
