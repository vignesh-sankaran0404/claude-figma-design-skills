# Design Sprint — Full Design Thinking Pipeline

**Visual theme: Follow [`../_output-theme/THEME.md`](../_output-theme/THEME.md) for all Figma output styling.**

Run a complete design thinking sprint from a single problem statement. Chains all 11 skills across 3 phases, producing a full page of research, synthesis, and ideation output.

## Invocation

```
/design-sprint "problem statement"
```

Example:
- `/design-sprint "How might we make SiriusXM listeners feel more connected to their favorite channels?"`

## What it does

Executes all 3 design thinking phases in sequence:

**Phase 1 — Understand** (cards 01–03)
- Empathy Map → Persona → Customer Journey Map

**Phase 2 — Define** (cards 04–06)
- Problem Statement → How Might We → Affinity Diagram

**Phase 3 — Ideate** (cards 07–11)
- Brainstorm → Crazy 8s → Storyboard → I Like/I Wish/What If → Feedback Capture Grid

Total: 11 themed cards on one Figma page.

## Process

### Phase 1: Understand
Run the `/understand` skill process:
1. Generate empathy map from the problem statement (card 01)
2. Synthesize a persona from empathy data (card 02)
3. Map the persona's journey (card 03)

Collect Phase 1 context: key empathy insights, persona identity, journey pain points.

**Brief chat checkpoint:** Report the persona name and the single biggest journey pain point.

### Phase 2: Define
Run the `/define` skill process, passing Phase 1 context:
1. Articulate the refined problem statement grounded in research (card 04)
2. Generate HMW questions from persona needs and journey gaps (card 05)
3. Cluster into affinity themes (card 06)

Collect Phase 2 context: refined problem, top HMW, theme clusters.

**Brief chat checkpoint:** Report the refined problem statement and top theme.

### Phase 3: Ideate
Run the `/ideate` skill process, passing Phase 1+2 context:
1. Brainstorm across problem dimensions (card 07)
2. Generate 8 distinct concepts (card 08)
3. Storyboard top 2–3 concepts (card 09)
4. Expansive I Like/I Wish/What If feedback (card 10)
5. Structured Feedback Capture Grid evaluation (card 11)

## Context cascade (full pipeline)

```
"Problem statement"
    ↓
┌─ PHASE 1: UNDERSTAND ─────────────────────┐
│ Empathy Map → Persona → Journey Map       │
│ Output: user insights, persona, journey    │
└────────────────────────────────────────────┘
    ↓ (empathy + persona + journey context)
┌─ PHASE 2: DEFINE ─────────────────────────┐
│ Problem Statement → HMW → Affinity        │
│ Output: refined problem, themes            │
└────────────────────────────────────────────┘
    ↓ (all prior context + problem frame)
┌─ PHASE 3: IDEATE ─────────────────────────┐
│ Brainstorm → Crazy 8s → Storyboard →      │
│ ILIWWI → Feedback Grid                    │
│ Output: concepts, evaluation, next steps   │
└────────────────────────────────────────────┘
```

## Output

### Figma
- 11 cards on the active page, numbered 01–11
- All following the shared Material theme
- Stacked vertically at x:0 with 80px gaps
- Consistent 1200px width, white backgrounds, accent color bars

### Final chat synthesis
After all 11 cards are complete, provide a sprint wrap-up:

1. **Persona** — who we're designing for (1 sentence)
2. **Core problem** — the refined problem statement
3. **Top concept** — the strongest solution from ideation
4. **Key risk** — the assumption most likely to invalidate the concept
5. **Recommended prototype** — what to build and test first
6. **Open question** — the one debate the team should have next

## Tips
- The full sprint takes several minutes — each card is generated and placed sequentially
- You can interrupt at any phase boundary if you want to redirect
- After the sprint, invoke individual skills to go deeper on any specific output
- Use `/understand`, `/define`, or `/ideate` independently when you only need one phase
