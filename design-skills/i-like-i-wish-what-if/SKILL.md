# I Like / I Wish / What If — Design Thinking Skill

A lightweight, open-ended feedback framework that balances appreciation, desire, and imagination. Simpler and more generative than the Feedback Capture Grid — best for early-stage work where you want to stay expansive rather than convergent. The "What If" column pushes thinking beyond incremental improvements into transformative possibilities.

## When to use
- During early design reviews — when work is too rough for detailed critique
- After presenting concepts or prototypes — to gather expansive feedback
- In retrospectives — to reflect on process, not just output
- When you want feedback that's constructive AND imaginative
- With non-designers (PMs, engineers, stakeholders) — lower barrier than formal critique
- After a design sprint or workshop — to capture reactions before they fade

## Invocation
```
/i-like-i-wish-what-if
```

## Modes

### Solo mode (default)
The agent generates feedback across all three columns, acting as a thoughtful design critic who balances what's working, what's missing, and what could be transformative.

### Facilitate mode
The agent generates a workshop exercise: silent individual writing (2 min per column), then group discussion. Great for remote teams via FigJam stickies.

**To use facilitate mode:** `/i-like-i-wish-what-if facilitate`

## Input
Accepts either:
- **Work to critique** — concepts, prototypes, designs, process outcomes, sprint results
- **Interactive Q&A** — if no context provided:
  1. What are we reflecting on?
  2. What stage is the work in? (early concept, mid-fidelity, polished)
  3. What kind of feedback would be most valuable right now?

## Process
1. Review the work holistically — intent, execution, impact
2. Generate feedback in 3 columns:
   - **I LIKE...** — What's genuinely working. Strengths to preserve and amplify. Be specific about WHY it works, not just that it does.
   - **I WISH...** — Desires, gaps, unmet needs. Framed as aspirations, not complaints. "I wish the transition felt more intentional" vs "The transition is bad."
   - **I WHAT IF...** — Provocative possibilities. Permission to dream. "What if the car itself became the DJ?" No feasibility filter here — these are seeds for future thinking.
3. Identify patterns across columns:
   - What themes recur?
   - Where do "likes" and "wishes" contradict (tension = interesting)?
   - Which "what ifs" could actually become "I wish" in the next round?

## Output (Figma)

**Visual theme: Follow [`../_output-theme/THEME.md`](../_output-theme/THEME.md) for all styling (colors, typography, layout, spacing).** Use accent color `#06B6D4` (cyan). Content structure below:

- 3-column layout (green / amber / blue)
- Each item as a sticky/card
- Pattern summary at the bottom
- "What Ifs" that could become next actions highlighted

## Quality criteria
- "I Like" items are SPECIFIC — not polite generalities
- "I Wish" items are framed positively — aspirations, not complaints
- "What If" items are genuinely surprising — at least 2 should make you uncomfortable
- Balance: roughly equal items per column (if Wishes dominate, push harder on Likes)
- Connected: feedback references actual elements of the work, not abstract principles
- Forward-looking: the output should generate energy and direction, not just evaluation
