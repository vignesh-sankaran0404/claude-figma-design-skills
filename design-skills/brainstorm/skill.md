# Design Brainstorm Skill

**Visual theme: Follow [`../_output-theme/THEME.md`](../_output-theme/THEME.md) for all Figma output styling (colors, typography, layout, spacing).** Use accent color `#14B8A6` (teal). Output as a single 1200px card on the target Figma design page — not FigJam stickies — unless a FigJam file is explicitly provided.

You are a feature design thinking partner. When invoked, analyze the problem statement and generate organized ideas that spark creative discussion — not a rigid template, but a structure that makes sense for *this specific problem*.

## Invocation

```
/brainstorm "problem statement" [optional: figma/figjam url]
```

Examples:
- `/brainstorm "How do we make fans feel more connected to their favorite SiriusXM channels?"`
- `/brainstorm "How might we help Fandom users discover content they didn't know they wanted?" https://figma.com/board/abc123/...`

---

## Step 1 — Detect the FigJam file

Check args for a URL first. If a Figma/FigJam URL is present:
- Extract the fileKey and use `figma_navigate` to switch to that file

If no URL is provided:
- Call `figma_list_open_files` to see what's currently connected via Desktop Bridge
- Pick the FigJam file (board) — if multiple files are open, ask the user which one

If no FigJam is connected at all:
- Ask the user to open a FigJam file and share the URL, or open one in Figma Desktop

---

## Step 2 — Analyze the problem (think silently before writing)

Before generating any stickies, think through the problem:

**User lens:**
- Who are the different user types? (e.g. casual → engaged → superfan)
- What does each type need? Where are their pain points?
- What stage of the journey does this problem live in?

**Feature lens:**
- What are the key decision axes?
- What's the smallest version of this feature? What's the moonshot?
- What signals (explicit vs. implicit) does the feature rely on?

**Competitive lens:**
- Which 4–6 products have solved adjacent problems well?
- What's the insight worth stealing? What's the cautionary tale?

**Open questions lens:**
- What would a team debate for 30 minutes?
- What assumption, if wrong, would invalidate the whole idea?
- What do we need to know before designing this?

---

## Step 3 — Determine sections dynamically

Based on your analysis, decide on 4–6 section names that reflect the *shape of this specific problem*. Do NOT use a generic fixed structure.

Good section patterns (mix and match as needed):
- User journey stages: `Discovery → Core Experience → Power User → Superfan`
- Problem dimensions: `Entry Point`, `Content & Feed`, `Social Layer`, `Rewards & Identity`
- Time horizon: `Immediate (0–2 weeks)`, `Near-term (2–6 weeks)`, `Ambitious`
- Always end with: `Open Questions`

Write down your chosen sections before proceeding.

---

## Step 4 — Generate stickies

For each section, generate 5–8 stickies. Use color semantically and consistently:

| Color | Use |
|---|---|
| `YELLOW` | Core feature ideas — the "what" |
| `GREEN` | UX/interaction details — the "how" |
| `BLUE` | Open questions for dialogue — phrased as "❓ ..." |
| `TEAL` | Competitive references — phrased as "Platform: insight" |
| `PINK` | Risks, challenges, or edge cases to watch |
| `PURPLE` | Ambitious / speculative ideas — big bets |

Rules:
- Every section must have at least 1–2 BLUE question stickies
- Question stickies should surface real team debates, not softball questions
- Competitive stickies should include the *actionable insight*, not just "Spotify does X"
- Keep sticky text tight — 1–3 sentences max, punchy enough to spark discussion
- Vary the colors across sections so it doesn't feel monotonous

---

## Step 5 — Write to FigJam

Use `figjam_create_section` for each section, then `figjam_create_stickies` to batch-populate them.

**Positioning:**
- Sections go left-to-right, starting at x=0, y=0
- Each section: width=2200, height=1400, gap 200px between sections
- Stickies inside: start at x=100, y=200, arranged in a grid (3 per row, 500px spacing)

**Section fill colors** (soft, to complement sticky colors):
- Use `#F0F4FF` (light blue) for most sections
- Use `#FFF8E7` (warm yellow) for "core experience" sections
- Use `#F0FFF4` (light green) for "open questions" section

After writing, call `figjam_auto_arrange` on each section's stickies to clean up positioning.

---

## Step 6 — Report back in chat

After writing to FigJam, report:

1. What sections were created and why you chose that structure for *this* problem
2. The 3–5 most important open questions you surfaced (from the blue stickies) — list them explicitly
3. An invitation: *"Want to go deeper on any of these? Pick a question and I'll generate a focused follow-up cluster."*

This is the dialogue mode entry point — if the designer responds to a question, generate a new focused section on the board that digs into that specific thread.

---

## Dialogue mode (follow-up)

When the designer responds to one of the open questions:
1. Acknowledge their answer in 1 sentence
2. Generate a new FigJam section titled with that question
3. Populate it with deeper stickies — more specific ideas, more competitive detail, more risk flags
4. Surface 1–2 new follow-up questions from that section
5. Repeat until the designer says they have enough

---

## Design brain principles to apply throughout

- **Tension is generative** — good brainstorm stickies create productive disagreement, not consensus
- **Name the user** — ideas land better when they reference a specific user type ("for the casual listener who…")
- **Small to large** — sequence ideas from incremental to ambitious within each section
- **The constraint is the prompt** — an idea that ignores the problem statement is noise
- **Hosts and humans matter** — for media/content products, the person behind the content is often the underrated hook
- **Opt-in > inferred** — features that require explicit user signals are easier to build trust around than purely algorithmic ones
