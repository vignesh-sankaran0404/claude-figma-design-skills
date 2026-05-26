---
name: summarize-comp-analysis
description: Read a Figma canvas full of comp research (screenshots, stickies, comments, text) and write a structured summary section directly onto the canvas.
---

# Summarize Comp Analysis

Read all content on a Figma canvas containing competitive analysis research and produce a structured summary written directly onto the canvas.

This skill is both read and write. It ingests existing research artifacts (screenshots, stickies, text, comments, annotations) and synthesizes them into an actionable summary section placed on the same canvas.

---

## Expected Input

The user points the skill at a Figma canvas (page, frame, or section) that contains comp research. This might include:

- Screenshots of competitor UIs
- Sticky notes with observations
- Text annotations or callouts
- Comments from collaborators
- Grouped sections by competitor or theme
- Tables or structured notes

The canvas does not need to be perfectly organized. The skill should handle messy research boards.

---

## Workflow

### 1. Identify the Scope

Determine what to read:
- If the user provides a specific frame or section ID, scope to that
- If the user says "this page" or "this board", read the entire current page
- If ambiguous, ask which page or section to summarize

### 2. Read All Canvas Content

Gather all text-bearing content from the target scope:

**For FigJam boards:**
- Use `figjam_get_board_contents` to get all stickies, shapes, text, tables, code blocks, and sections
- Use `figjam_get_connections` to understand relationship mapping if connectors exist
- Read section names for grouping context

**For Design files:**
- Use `figma_get_file_data` with appropriate depth to traverse the frame tree
- Use `figma_execute` to extract text content from text nodes
- Use `figma_get_comments` to pull any comment threads on the file

**For both:**
- Use `figma_capture_screenshot` on key frames/sections to visually understand the screenshots present
- Note spatial grouping (what's near what) as it implies thematic clustering

### 3. Extract and Categorize Observations

From the gathered content, extract:
- **Direct observations**: sticky text, annotations, comment text
- **Implied observations**: what the screenshots show (analyze via screenshot capture)
- **Groupings**: how the designer organized things (by competitor? by feature? by theme?)
- **Sentiment/emphasis**: any callouts, highlights, or repeated themes

Categorize each observation into:
- Pattern (something multiple competitors do)
- Differentiator (something unique to one competitor)
- Opportunity (a gap or weakness across competitors)
- Risk (something competitors do well that the product doesn't)

### 4. Synthesize Themes

Cluster observations into 3-6 key themes. Each theme should have:
- A clear label (2-5 words)
- 2-4 supporting observations from the research
- A relevance note (why this matters for the product)

### 5. Write the Summary Section

Create a new section on the canvas (positioned below or to the right of existing content, in clear space).

**Section structure:**

```
[Summary Section Title: "Comp Analysis Summary - [Feature/Topic]"]

├── Overview (1-2 sentence synthesis)
│
├── Common Patterns
│   └── What most competitors do similarly
│
├── Differentiators
│   └── Unique approaches worth noting
│
├── Opportunities
│   └── Gaps no competitor fills well
│
├── Key Takeaways
│   └── Actionable recommendations for the product
│
└── Metadata
    └── Date, number of competitors reviewed, source section
```

**For FigJam boards:**
- Create a section named `Comp Summary - [Topic]`
- Use colored stickies for each category:
  - GREEN: Common Patterns
  - BLUE: Differentiators
  - ORANGE: Opportunities
  - PINK: Key Takeaways
- Add a table for a quick-reference matrix if 3+ competitors were analyzed
- Use shapes with text for the overview and section headers

**For Design files:**
- Create a frame named `Comp Summary - [Topic]`
- Use auto-layout with text layers
- Use clear typography hierarchy (title, section headers, body)
- Optionally add colored rectangles as category indicators

### 6. Validate Placement

After writing the summary:
- Take a screenshot to confirm it's readable and well-organized
- Verify it doesn't overlap existing content
- Confirm all text is legible and properly sized

---

## Summary Quality Rules

- Every claim in the summary must trace back to something visible on the canvas (a sticky, a screenshot, a comment)
- Do not invent observations not supported by the research artifacts
- Do not editorialize beyond what the research shows — flag assumptions explicitly
- Keep each theme concise (2-3 sentences max per observation)
- Prioritize actionable insights over descriptive summaries
- If the canvas has very little content (fewer than 5 meaningful items), say so and produce a shorter summary rather than padding

---

## Handling Ambiguity

- If screenshots have no labels, describe what you can see in them and note that competitor attribution is uncertain
- If stickies are cryptic or shorthand, interpret conservatively and flag uncertainty
- If the canvas mixes multiple features or topics, ask whether to summarize everything together or split by topic
- If comments contain disagreements, note both perspectives in the summary

---

## Output Format on Canvas

The summary should be self-contained and scannable:
- Someone unfamiliar with the research board should be able to read just the summary section and understand the key findings
- Use bullet points, not paragraphs
- Lead with the most actionable insight
- End with clear next-step recommendations

---

## Figma Tool Usage

### Reading:
- `figjam_get_board_contents` — read all FigJam content
- `figjam_get_connections` — understand relationship diagrams
- `figma_get_file_data` — traverse design file structure
- `figma_execute` — extract text from nodes
- `figma_get_comments` — pull comment threads
- `figma_capture_screenshot` — visually analyze screenshots on the canvas

### Writing:
- `figjam_create_section` — create the summary container (FigJam)
- `figjam_create_stickies` — write categorized observations (FigJam)
- `figjam_create_shape_with_text` — section headers and overview (FigJam)
- `figjam_create_table` — comparison matrix (FigJam)
- `figma_execute` — create frames, text layers, auto-layout (Design files)
- `figma_create_section` — create the summary container (Design files)

---

## Example Trigger Phrases

- "Summarize the comp analysis on this page"
- "Give me a summary of all the research on this board"
- "Read through this comp research and write up key findings"
- "Synthesize the insights from this competitive analysis canvas"
- "What are the patterns across these competitor screenshots?"
- "/summarize-comp-analysis"
