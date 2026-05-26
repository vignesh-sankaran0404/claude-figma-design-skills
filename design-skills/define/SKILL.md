# Define — Phase 2: Synthesize & Frame

**Visual theme: Follow [`../_output-theme/THEME.md`](../_output-theme/THEME.md) for all Figma output styling.**

Run the Define phase of design thinking — articulate the core problem, generate "How Might We" questions, and cluster themes into an affinity diagram. Produces 3 themed cards on the Figma page.

## Invocation

```
/define "problem statement"
```

Example:
- `/define "How might we make SiriusXM listeners feel more connected to their favorite channels?"`

## What it does

Chains 3 skills sequentially, with each output informing the next:

1. **Problem Statement** (card 04) — crisp articulation of the core problem
2. **How Might We** (card 05) — reframe the problem as opportunity questions
3. **Affinity Diagram** (card 06) — cluster HMWs and insights into actionable themes

## Process

### Step 1: Problem Statement
- If Phase 1 context is available (empathy map, persona, journey map), use it to ground the problem statement in real user evidence
- If no prior context, work directly from the raw problem statement
- Follow the `/problem-statement` skill instructions exactly
- Output card 04 to Figma using the shared theme
- Report the synthesized problem statement in chat

### Step 2: How Might We
- Use the refined problem statement as the seed
- If Phase 1 context is available, draw HMW questions from journey pain points and persona frustrations
- Follow the `/how-might-we` skill instructions exactly
- Output card 05 to Figma, positioned below card 04
- List the HMW questions in chat

### Step 3: Affinity Diagram
- Cluster the HMW questions (and any insights from Phase 1) into 4–6 themes
- Follow the `/affinity-diagram` skill instructions exactly
- Output card 06 to Figma, positioned below card 05
- Report the theme clusters and their key items in chat

## Context cascade

```
Phase 1 context (optional: empathy, persona, journey)
    ↓
[Problem Statement] → refined problem articulation
    ↓
[How Might We] → 5–7 opportunity questions
    ↓
[Affinity Diagram] → 4–6 themed clusters
```

If this phase is being run before `/ideate`, the combined output (problem frame + HMWs + themes) becomes the input context for Phase 3.

## Output

### Figma
- 3 cards on the active page, numbered 04–06
- All following the shared Material theme from `_output-theme/THEME.md`
- Stacked vertically with 80px gaps (continuing below any Phase 1 cards if present)

### Chat summary
After all 3 cards are placed, report:
1. **Refined problem** — the synthesized problem statement in one sentence
2. **Top HMW** — the single most promising "How Might We" question
3. **Dominant theme** — the strongest cluster from the affinity diagram
4. A transition prompt: "Ready for Phase 3? Run `/ideate` to generate solutions, or explore individual skills."

## When invoked as part of a chain

If called by `/design-sprint`, do NOT print the transition prompt. Instead, return your findings as structured context for the next phase to consume.
