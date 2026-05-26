# Crazy 8s — Design Thinking Skill

Generate 8 distinct solution concepts rapidly, prioritizing volume and variety over polish. Forces divergent thinking by requiring quantity — prevents premature convergence on the first "good enough" idea. Each concept should be a fundamentally different approach, not variations of one idea.

## When to use
- After defining design directions (from affinity diagram or problem framing)
- When the team is stuck on one obvious solution and needs to explore alternatives
- At the start of a design sprint to generate raw material for refinement
- When you need to show stakeholders the breadth of possibility before narrowing

## Invocation
```
/crazy-eights
```

## Modes

### Solo mode (default)
The agent generates 8 distinct concepts from provided design directions. Each concept gets a title, one-line pitch, rough sketch description, and key differentiator.

### Facilitate mode
The agent generates a timed workshop exercise: 8 minutes, 1 concept per minute, with prompts for each round to push thinking in different directions.

**To use facilitate mode:** `/crazy-eights facilitate`

## Input
Accepts either:
- **Design directions** — synthesized themes or HMWs to ideate against
- **A specific HMW question** — generate 8 solutions for one focused challenge
- **Interactive Q&A** — if no context provided:
  1. What problem are we solving?
  2. Who are we solving it for?
  3. What constraints must we respect?
  4. What solutions have already been considered (to avoid repeating)?

## Process
1. Identify the core challenge and constraints
2. Generate 8 concepts using variety-forcing lenses:
   - What's the simplest possible version?
   - What's the most ambitious/magical version?
   - What if we borrowed from another industry?
   - What if we removed a key constraint?
   - What if the user did nothing (zero-interaction)?
   - What if we solved it socially?
   - What if we solved it with data/AI?
   - What's the most controversial or polarizing approach?
3. For each concept, define:
   - **Title** — memorable, evocative name
   - **One-liner** — elevator pitch in one sentence
   - **How it works** — 2-3 key mechanics
   - **Key differentiator** — what makes THIS approach unique
   - **Risk/tradeoff** — the biggest question mark
4. Rate each concept on feasibility × impact grid

## Output (Figma)

**Visual theme: Follow [`../_output-theme/THEME.md`](../_output-theme/THEME.md) for all styling (colors, typography, layout, spacing).** Use accent color `#10B981` (emerald). Content structure below:

- 8 concept cards in a 2×4 or 4×2 grid
- Each card: title, one-liner, mechanics, differentiator
- Color-coded by design direction it addresses
- Feasibility × Impact positioning noted
- Top 2-3 concepts starred for deeper exploration

## Quality criteria
- TRUE variety — each concept is a different approach, not a variation
- At least 2 concepts that feel uncomfortable or surprising
- Concepts respect the core constraint (safe for driving) but push elsewhere
- Each concept is concrete enough to prototype, not just a vague direction
- At least 1 "boring but effective" and 1 "wild but inspiring" concept
