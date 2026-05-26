# Affinity Diagram — Design Thinking Skill

Cluster raw insights, observations, and data points into meaningful themes. The bridge from divergent research/discovery to convergent design direction. Takes scattered inputs and reveals the underlying patterns.

## When to use
- After gathering multiple sources of insight (empathy maps, journey maps, research notes, HMWs)
- When overwhelmed with data and need to find signal in the noise
- To move from "what we know" to "what it means" — synthesis, not just collection
- Before ideation, to define clear design directions
- After brainstorming, to group and prioritize ideas

## Invocation
```
/affinity-diagram
```

## Modes

### Solo mode (default)
The agent clusters provided insights into themes automatically. Best for rapid synthesis when you have clear data but need structure.

### Facilitate mode
The agent generates a workshop structure: individual silent writing → group clustering → naming themes → voting on priority.

**To use facilitate mode:** `/affinity-diagram facilitate`

## Input
Accepts either:
- **Raw data dump** — paste all insights, notes, quotes, observations from prior work
- **Structured prior outputs** — reference previous skill outputs (empathy maps, journey maps, HMWs) and the agent pulls key insights
- **Interactive Q&A** — if no context provided:
  1. What sources of insight do you have?
  2. What are you trying to decide or clarify?
  3. Are there any themes you already suspect?

## Process
1. Extract individual insight "atoms" from all input sources
2. Initial clustering — group by natural affinity (not predetermined categories)
3. Name each cluster with a theme statement (insight, not just a label)
4. Identify relationships between clusters (hierarchy, tension, dependency)
5. Prioritize clusters by:
   - Frequency (how many data points support this theme?)
   - Impact (how much does this affect the user experience?)
   - Actionability (can we actually design for this?)
6. Synthesize into 3-5 design directions that emerge from the clusters

## Output (Figma)

**Visual theme: Follow [`../_output-theme/THEME.md`](../_output-theme/THEME.md) for all styling (colors, typography, layout, spacing).** Use accent color `#F59E0B` (amber). Content structure below:

- Clusters of items grouped by theme
- Theme labels as headers (written as insight statements, not single words)
- Connecting lines showing relationships between themes
- Priority indicators (size, border, position)
- Summary section with top design directions

## Quality criteria
- Themes are INSIGHTS, not categories — "Discovery requires zero visual attention" beats "Discovery"
- No orphan stickies — every insight belongs somewhere (or gets its own micro-cluster)
- Clusters are balanced — if one has 15 items and another has 2, consider splitting/merging
- Cross-references visible — some insights live in tension (show that)
- Design directions are specific enough to ideate against
