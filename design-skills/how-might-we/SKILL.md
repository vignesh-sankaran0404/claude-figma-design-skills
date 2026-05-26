# How Might We — Design Thinking Skill

Reframe a problem statement into divergent "How Might We" questions that open up the solution space. This is the bridge between problem definition and ideation.

## When to use
- After receiving a problem statement, brief, or research insight
- When a team is stuck thinking too narrowly about solutions
- To generate multiple angles of attack before ideation
- At the start of a design sprint or brainstorm session

## Invocation
```
/how-might-we
```

## Modes

### Solo mode (default)
The agent generates HMW questions from provided context. Best for individual exploration or when preparing for a workshop.

### Facilitate mode
The agent generates a facilitation guide with prompts for a team workshop. Outputs structure for collaborative HMW generation.

**To use facilitate mode:** `/how-might-we facilitate`

## Input
Accepts either:
- **A brief/context dump** — paste a problem statement, research findings, or feature brief
- **Interactive Q&A** — if no context is provided, the skill asks clarifying questions:
  1. What's the core problem or pain point?
  2. Who is the user/audience?
  3. What constraints or business goals exist?
  4. What do we already know from research?

## Process
1. Parse the problem statement to identify: user, pain point, context, constraints
2. Generate HMW questions across multiple lenses:
   - **Amplify the good** — How might we enhance what's already working?
   - **Remove the bad** — How might we eliminate the pain point entirely?
   - **Explore the opposite** — What if we flipped an assumption?
   - **Question assumptions** — What if a constraint didn't exist?
   - **Adjust the timeline** — What if this happened before/after?
   - **Change the audience** — What if we designed for an adjacent user?
   - **Break it down** — Can we decompose into smaller sub-problems?
3. Evaluate and star the top 3-5 HMWs that are:
   - Not too broad (impossible to act on)
   - Not too narrow (already implies a solution)
   - Generative (sparks multiple solution directions)

## Output (Figma)

**Visual theme: Follow [`../_output-theme/THEME.md`](../_output-theme/THEME.md) for all styling (colors, typography, layout, spacing).** Use accent color `#6366F1` (indigo). Content structure below:

- Card with title and description
- Color-coded stickies grouped by lens category
- Top HMWs highlighted/starred
- Summary text block with recommended focus areas

## Tips for good HMWs
- Start broad, then narrow — it's easier to converge later
- Avoid embedding solutions ("HMW add a button that...") — keep it open
- Each HMW should spark at least 3 different solution ideas
- If it feels obvious, push further — the best HMWs feel slightly uncomfortable
