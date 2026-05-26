# Ideate — Phase 3: Generate & Evaluate

**Visual theme: Follow [`../_output-theme/THEME.md`](../_output-theme/THEME.md) for all Figma output styling.**

Run the Ideate phase of design thinking — generate diverse solutions, develop top concepts into stories, then evaluate with structured feedback. Produces 5 themed cards on the Figma page.

## Invocation

```
/ideate "problem statement"
```

Example:
- `/ideate "How might we make SiriusXM listeners feel more connected to their favorite channels?"`

## What it does

Chains 5 skills sequentially, with each output informing the next:

1. **Brainstorm** (card 07) — divergent idea generation across multiple dimensions
2. **Crazy 8s** (card 08) — 8 distinct solution concepts
3. **Storyboard** (card 09) — narrative flow for the top 2–3 concepts
4. **I Like / I Wish / What If** (card 10) — expansive feedback on concepts
5. **Feedback Capture Grid** (card 11) — structured evaluation (likes, wishes, questions, ideas)

## Process

### Step 1: Brainstorm
- Use the problem statement + any prior phase context (themes, HMWs, persona needs)
- Generate organized ideas across multiple dimensions of the problem
- Follow the `/brainstorm` skill instructions exactly
- Output card 07 to Figma using the shared theme
- Summarize top idea clusters in chat

### Step 2: Crazy 8s
- Use brainstorm themes as design directions
- Generate 8 fundamentally different solution concepts
- Follow the `/crazy-eights` skill instructions exactly
- Output card 08 to Figma, positioned below card 07
- List the 8 concepts with one-liners in chat, star top 2–3

### Step 3: Storyboard
- Take the top 2–3 concepts from Crazy 8s
- Develop each into a narrative user flow (scenario → steps → outcome)
- Follow the `/storyboard` skill instructions exactly
- Output card 09 to Figma, positioned below card 08
- Summarize the story arcs in chat

### Step 4: I Like / I Wish / What If
- Reflect on the developed concepts from Steps 1–3
- Generate expansive feedback: what works, what's missing, what could be transformative
- Follow the `/i-like-i-wish-what-if` skill instructions exactly
- Output card 10 to Figma, positioned below card 09
- Highlight the most provocative "What If" ideas in chat

### Step 5: Feedback Capture Grid
- Provide structured evaluation of the top concepts
- Organize into Likes, Wishes, Questions, Ideas quadrants
- Follow the `/feedback-capture-grid` skill instructions exactly
- Output card 11 to Figma, positioned below card 10
- Report final recommendation and priority next steps in chat

## Context cascade

```
Phase 1+2 context (optional: persona, journey, problem, themes)
    ↓
[Brainstorm] → idea clusters, dimensions explored
    ↓
[Crazy 8s] → 8 concepts, top 2–3 starred
    ↓
[Storyboard] → narrative flows for top concepts
    ↓
[I Like/I Wish/What If] → expansive feedback, provocative possibilities
    ↓
[Feedback Capture Grid] → structured evaluation, recommendation
```

## Output

### Figma
- 5 cards on the active page, numbered 07–11
- All following the shared Material theme from `_output-theme/THEME.md`
- Stacked vertically with 80px gaps (continuing below any Phase 1–2 cards if present)

### Chat summary
After all 5 cards are placed, report:
1. **Top concept** — the strongest solution based on feedback evaluation
2. **Key risk** — the biggest question mark or assumption to test
3. **Recommended next step** — what to prototype or validate first
4. **Wild card** — the most provocative "What If" worth keeping alive

## When invoked as part of a chain

If called by `/design-sprint`, do NOT print the transition prompt. Instead, include all findings in the final sprint synthesis.
