# Customer Journey Map — Design Thinking Skill

Visualize the user's end-to-end experience across time, revealing emotional highs/lows, pain points, and opportunity moments. Maps what the user does, thinks, and feels at each stage — exposing where the experience breaks down and where design can intervene.

## When to use
- After empathy mapping, to extend understanding across time
- When you need to identify specific moments of intervention
- To align the team on the full experience (not just one screen or feature)
- When comparing current state vs. desired future state
- To identify service gaps between touchpoints

## Invocation
```
/customer-journey-map
```

## Modes

### Solo mode (default)
The agent generates the journey map from provided context. Best for synthesizing existing research into a visual timeline.

### Facilitate mode
The agent generates a workshop template with stage prompts. Team fills in actions, thoughts, and emotions collaboratively.

**To use facilitate mode:** `/customer-journey-map facilitate`

## Input
Accepts either:
- **A brief/context dump** — problem statement, empathy map, research data, analytics
- **Interactive Q&A** — if no context is provided, the skill asks:
  1. Who is the user and what's the scenario?
  2. What's the starting trigger and end state?
  3. What stages or phases does the experience have?
  4. What data do we have (analytics, research, observations)?

## Process
1. Define the user, scenario, and timeframe
2. Identify 4-7 stages of the journey (beginning → end)
3. For each stage, map:
   - **Actions** — What is the user physically doing?
   - **Thoughts** — What's going through their mind?
   - **Emotions** — How are they feeling? (plotted as high/low curve)
   - **Touchpoints** — What products/interfaces/people are they interacting with?
   - **Pain points** — Where does friction or frustration occur?
   - **Opportunities** — Where could design make a difference?
4. Plot an emotional curve across the journey
5. Highlight the critical "moment of truth" — the point where the experience succeeds or fails

## Output (Figma)

**Visual theme: Follow [`../_output-theme/THEME.md`](../_output-theme/THEME.md) for all styling (colors, typography, layout, spacing).** Use accent color `#0EA5E9` (sky). Content structure below:

- Horizontal timeline with labeled stages
- Rows for actions, thoughts, emotions, touchpoints
- Emotional curve (high to low) plotted across stages
- Pain points highlighted in red
- Opportunity moments highlighted in green
- "Moment of truth" callout at the critical juncture

## Quality criteria
- Grounded in real time/data — not abstract "phases"
- Emotional curve tells a story — if it's flat, push harder
- Pain points are specific and actionable, not vague
- Opportunities connect back to the problem statement
- Each stage has a clear transition trigger to the next
