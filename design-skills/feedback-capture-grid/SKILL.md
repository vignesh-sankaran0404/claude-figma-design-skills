# Feedback Capture Grid — Design Thinking Skill

Structure critique and feedback into four actionable quadrants: Likes, Wishes, Questions, and Ideas. Prevents vague or destructive feedback by forcing specificity and balance. Use after presenting concepts, prototypes, or designs to extract signal from reactions.

## When to use
- After generating concepts (Crazy 8s, brainstorm) — to evaluate and refine
- During design reviews or critiques — to structure the conversation
- After usability testing — to organize participant reactions
- When stakeholders give scattered feedback — to make it actionable
- Before converging on a direction — to validate assumptions

## Invocation
```
/feedback-capture-grid
```

## Modes

### Solo mode (default)
The agent acts as a critical reviewer, generating balanced feedback across all 4 quadrants. Identifies strengths, gaps, open questions, and improvement ideas. Best for self-critique before sharing with others.

### Facilitate mode
The agent generates a workshop structure where team members independently fill each quadrant, then discuss. Prevents groupthink and ensures quieter voices contribute.

**To use facilitate mode:** `/feedback-capture-grid facilitate`

## Input
Accepts either:
- **Concepts/designs to critique** — paste concepts, show screenshots, or describe what's being evaluated
- **Raw feedback to organize** — messy notes from a critique session that need structuring
- **Interactive Q&A** — if no context provided:
  1. What are you evaluating?
  2. What criteria matter most? (feasibility, desirability, viability)
  3. Who is the intended audience for this feedback?

## Process
1. Review each concept/design against:
   - User desirability (does it solve a real need?)
   - Technical feasibility (can we build it?)
   - Business viability (does it align with strategy/revenue?)
   - Design quality (is it elegant, simple, differentiated?)
2. Generate feedback in 4 quadrants:
   - **LIKES (✓)** — What's working well? What to preserve? Strengths to build on.
   - **WISHES (△)** — What's missing? What would make it better? Gaps and weaknesses.
   - **QUESTIONS (?)** — What's unclear? What assumptions need testing? Unknowns.
   - **IDEAS (💡)** — New directions sparked by the work. Combinations. Mutations.
3. Synthesize into:
   - Recommendation (proceed / pivot / combine / kill)
   - Priority risks to address
   - Next steps

## Output (Figma)

**Visual theme: Follow [`../_output-theme/THEME.md`](../_output-theme/THEME.md) for all styling (colors, typography, layout, spacing).** Use accent color `#F97316` (orange). Content structure below:

- 2×2 grid per concept (Likes, Wishes, Questions, Ideas)
- Color-coded quadrants (green, orange, blue, purple)
- Each item as a distinct sticky/card
- Overall recommendation section
- Priority action items

## Quality criteria
- Balanced — not all praise or all criticism
- Specific — "The auto-transition chime is a strong audio UX pattern" beats "I like it"
- Actionable — wishes and ideas point to concrete next steps
- Honest — flags real risks, doesn't protect feelings
- Connected — links back to user needs and design principles from earlier work
