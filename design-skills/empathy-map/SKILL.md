# Empathy Map — Design Thinking Skill

Build a deep understanding of the user's inner world at a specific moment or context. Maps what they think, feel, say, do, hear, and see — plus their pains and gains. Forces the team to step out of their own perspective and into the user's shoes.

## When to use
- After defining a problem statement, before ideation
- When the team is making assumptions about user behavior without evidence
- To synthesize research findings into a shareable, visual format
- When aligning product + design + engineering on who the user really is
- Before creating personas or journey maps (empathy map feeds into both)

## Invocation
```
/empathy-map
```

## Modes

### Solo mode (default)
The agent generates the empathy map from provided context (research, problem statement, user data). Best for synthesizing existing knowledge quickly.

### Facilitate mode
The agent generates a workshop facilitation guide with prompts for each quadrant. Team fills in stickies collaboratively.

**To use facilitate mode:** `/empathy-map facilitate`

## Input
Accepts either:
- **A brief/context dump** — problem statement, research findings, interview quotes, analytics data
- **Interactive Q&A** — if no context is provided, the skill asks:
  1. Who is the user? (role, demographics, context)
  2. What specific moment or scenario are we mapping?
  3. What do we already know from research or observation?
  4. What are our biggest assumptions about this user?

## Process
1. Define the user and the specific moment/context being mapped
2. Generate content for each quadrant:
   - **THINKS** — What occupies their mind? What are their beliefs, worries, aspirations in this moment?
   - **FEELS** — What emotions are they experiencing? What's their energy level? Frustration vs. delight?
   - **SAYS** — What would they literally say out loud? What do they tell others about this experience?
   - **DOES** — What observable behaviors and actions are they taking? Body language? Workarounds?
   - **HEARS** — What are friends, colleagues, media, influencers telling them? What noise surrounds them?
   - **SEES** — What's in their physical/digital environment? What does the world look like from their POV?
3. Synthesize into:
   - **PAINS** — Frustrations, fears, obstacles, risks they face
   - **GAINS** — Wants, needs, measures of success, what "good" looks like

## Output (Figma)

**Visual theme: Follow [`../_output-theme/THEME.md`](../_output-theme/THEME.md) for all styling (colors, typography, layout, spacing).** Use accent color `#8B5CF6` (violet). Content structure below:

- Central user label (who + context)
- 6 quadrants arranged around the center with color-coded stickies
- Pains and Gains sections at the bottom
- Each sticky is a distinct insight (not generic — specific to this user/moment)

## Quality criteria for good empathy maps
- Specificity over generality — "I wonder if there's something better on channel 45" beats "They want good content"
- Grounded in evidence where possible — flag assumptions vs. observed behavior
- Captures tension and contradiction — real users are complex
- Time-bound to a specific moment — not a generic "user profile"
