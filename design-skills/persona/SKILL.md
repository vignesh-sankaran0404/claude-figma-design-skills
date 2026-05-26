# Persona — Design Thinking Skill

Create a research-grounded character that represents a key user segment. Not a demographic profile — a living, breathing person with goals, frustrations, behaviors, and context that makes design decisions tangible. A good persona makes "would Marcus use this?" a meaningful question.

## When to use
- After empathy mapping and research synthesis — to crystallize findings into a decision-making tool
- When the team keeps saying "the user" generically — personas force specificity
- Before ideation, to anchor solutions in real human needs
- When multiple user segments exist — one persona per key segment
- To communicate user understanding to stakeholders who weren't in research sessions

## Invocation
```
/persona
```

## Modes

### Solo mode (default)
The agent generates a complete persona from provided research, empathy maps, or problem context. Includes demographics, goals, behaviors, frustrations, context, and a narrative quote.

### Facilitate mode
The agent generates a workshop template for collaborative persona building. Team contributes observations and votes on key attributes.

**To use facilitate mode:** `/persona facilitate`

## Input
Accepts either:
- **Research data** — empathy maps, interview transcripts, survey results, analytics
- **Problem context** — problem statement + what you know about the user
- **Interactive Q&A** — if no context provided:
  1. Who are the key user segments?
  2. What research or data do we have about them?
  3. What decisions will this persona help us make?
  4. Are there existing personas to update (not duplicate)?

## Process
1. Identify the key user segment this persona represents
2. Build the persona across these dimensions:
   - **Identity** — Name, age, role, location (make them memorable, not generic)
   - **Bio** — 2-3 sentence narrative that captures who they are
   - **Goals** — What are they trying to achieve? (functional + emotional)
   - **Frustrations** — What blocks them? What causes friction?
   - **Behaviors** — What do they actually DO (not what they say they do)?
   - **Context** — Environment, devices, constraints, daily routine
   - **Motivations** — Why do they use the product? What's the underlying need?
   - **Quote** — One sentence that captures their essence (from research or synthesized)
   - **Scenario** — The specific situation/moment this persona operates in
3. Add behavioral spectrum indicators (tech-savvy ↔ tech-averse, etc.)
4. Flag assumptions vs. research-backed attributes

## Output (Figma)

**Visual theme: Follow [`../_output-theme/THEME.md`](../_output-theme/THEME.md) for all styling (colors, typography, layout, spacing).** Use accent color `#EC4899` (pink). Content structure below:

- Persona card with structured layout
- Photo placeholder or avatar
- Key attributes organized visually
- Behavioral spectrum sliders
- Quote highlighted prominently
- Goals vs. Frustrations balanced view
- "Day in the life" or scenario context

## Quality criteria
- SPECIFIC, not generic — "listens to Alt Nation and Howard Stern" beats "likes music and talk"
- Grounded in evidence — mark assumptions clearly
- Includes contradictions — real people are messy
- Actionable — you can answer "would [persona] use this?" with confidence
- Not aspirational — describes who they ARE, not who you wish they were
- Scenario-bound — tied to a specific context, not a universal profile
