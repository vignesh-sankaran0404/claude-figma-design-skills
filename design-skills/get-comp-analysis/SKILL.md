---
name: get-comp-analysis
description: Search for and place competitor screenshots on the current Figma canvas based on a feature description. Focused on streaming and media competitors.
---

# Get Comp Analysis

Fetch competitor reference screenshots for a described feature and place them on the current Figma canvas for design research.

This skill is write-oriented. It searches the web for competitor screenshots, fetches images, and organizes them on the user's active Figma canvas with labels and annotations.

---

## Competitor Pool

Default streaming/media competitors (search across these unless the user narrows the scope):

- Spotify
- Apple Music
- YouTube Music
- Amazon Music
- Tidal
- Pandora
- Deezer
- Netflix
- HBO Max
- Disney+
- Hulu
- Peacock

When the user names specific competitors, restrict searches to those. When no competitors are named, search across the full pool but prioritize the most relevant based on the feature described.

---

## Workflow

### 1. Parse the Input

The input can be either a **specific feature description** or a **broad problem statement**. Handle both:

**If it's a specific feature** (e.g., "now playing screen", "playlist creation", "onboarding flow"):
- Extract the feature/pattern, any named competitors, and platform preference
- Proceed directly to Step 2

**If it's a broad problem statement** (e.g., "How do we help users discover fandoms?" or "fan engagement and identity"):
- Interpret it into 2–4 concrete, searchable UI patterns that are relevant to the problem
- Briefly state what patterns you're searching for before proceeding (one line each)
- Example: *"Fan discovery and engagement"* → artist/channel pages, follow/join moments, recommendation surfaces, superfan badges
- Then proceed to Step 2 using those patterns as the search targets

If the input is so ambiguous that you can't derive any searchable pattern at all, ask one clarifying question before proceeding.

### 2. Search for Competitor Screenshots

For each relevant competitor (3-6 competitors unless the user requests more):
- Use web search to find UI screenshots of that feature in that app
- Search queries should combine: `[competitor name] [feature] UI screenshot [platform] [year]`
- Prefer recent screenshots (current year or last year)
- Prefer high-quality images that clearly show the UI pattern

Search strategies:
- Try the feature name directly: `"Spotify search UI mobile 2025"`
- Try synonyms if initial results are poor: `"Spotify explore discover UI"`
- Try app store screenshots if product UI screenshots are unavailable
- Try design review sites (Mobbin, Screenlane, Pttrns) for curated references

### 3. Fetch and Validate Images

For each search result:
- Fetch the image via URL
- Validate it actually shows UI (not a logo, marketing banner, or article thumbnail)
- Prefer images where the feature is clearly visible and legible
- Skip duplicates or near-duplicates

Aim for 1-2 strong images per competitor. Quality over quantity.

### 4. Determine Canvas Type

Check whether the current file is FigJam or a Design file:
- FigJam: use sections, stickies, and image frames
- Design file: use frames, rectangles with image fills, and text layers

### 5. Create the Research Section

Create a new section or frame on the canvas for this comp research:
- Name it clearly: `Comp Analysis - [Feature Name]`
- Position it in clear space (not overlapping existing content)
- Set a reasonable size to contain the grid of screenshots

### 6. Place Screenshots in a Grid

Arrange competitor screenshots in an organized layout:
- Use a grid with consistent spacing (e.g., 2-3 columns)
- Each cell contains:
  - The screenshot image (sized consistently, e.g., 375x812 for mobile)
  - A label below or above with the competitor name
  - The platform if mixed (mobile/web/TV)

### 7. Add Annotations

For each placed screenshot, add a brief annotation noting what's notable:
- Key interaction pattern visible
- Unique layout or hierarchy choice
- Content strategy approach
- Any standout detail relevant to the feature

In FigJam: use colored stickies (one per screenshot)
In Design files: use text layers below each image

### 8. Final Organization

After all screenshots are placed:
- Auto-arrange if needed to clean up spacing
- Add a title text at the top of the section: `Comp Analysis: [Feature Name]`
- Add a subtitle with date and competitor count: `[Date] · [N] competitors reviewed`

---

## Figma Tool Usage

### For FigJam boards:
- `figjam_create_section` — create the research container
- `figjam_create_stickies` — add annotation stickies
- `figma_execute` — create image frames and set image fills
- `figma_set_image_fill` — apply fetched screenshots to frames
- `figjam_auto_arrange` — organize the grid

### For Design files:
- `figma_execute` — create frames, rectangles, text nodes, set layout
- `figma_set_image_fill` — apply fetched screenshots
- `figma_create_section` — outer container

---

## Quality Rules

- Never place an image without a label identifying the competitor
- Never leave the section disorganized — grid alignment matters for research readability
- Prefer mobile screenshots unless the user specifies another platform
- If a competitor's feature cannot be found, skip it and note which competitors had no results
- Do not fabricate or hallucinate screenshots — only place images actually fetched from the web
- If web search returns no usable images for any competitor, report that clearly instead of placing irrelevant content

---

## Output

When complete, report:
- How many competitors were covered
- Which competitors had no usable screenshots (if any)
- The section/frame name and location on the canvas
- A brief note on what patterns are visible across the set

---

## Example Trigger Phrases

- "Get comp analysis for the search experience"
- "Find competitor references for onboarding flows"
- "Show me how Spotify, Apple Music, and YouTube Music handle the now playing screen"
- "Comp analysis: playlist creation on mobile"
- "Pull competitor screenshots for the home feed layout"
