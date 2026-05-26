# Understand — Phase 1: Empathize & Research

**Visual theme: Follow [`../_output-theme/THEME.md`](../_output-theme/THEME.md) for all Figma output styling.**

Run the Understand phase of design thinking — build empathy for users, create a representative persona, and map their journey. Produces 3 themed cards on the Figma page.

## Invocation

```
/understand "problem statement"
```

Example:
- `/understand "How might we make SiriusXM listeners feel more connected to their favorite channels?"`

## What it does

Chains 3 skills sequentially, with each output informing the next:

1. **Empathy Map** (card 01) — explore what users think, feel, say, do, hear, see
2. **Persona** (card 02) — synthesize a representative user from the empathy data
3. **Customer Journey Map** (card 03) — map the persona's experience across stages

## Process

### Step 1: Empathy Map
- Take the problem statement and generate a full empathy map
- Follow the `/empathy-map` skill instructions exactly
- Output card 01 to Figma using the shared theme
- Summarize key findings in chat (pains, gains, surprises)

### Step 2: Persona
- Use the empathy map output as context (what the user thinks/feels/does, their pains and gains)
- Follow the `/persona` skill instructions exactly
- Output card 02 to Figma, positioned below card 01
- Summarize the persona in chat (name, role, key motivations, frustrations)

### Step 3: Customer Journey Map
- Use both the empathy map and persona as context
- Map the persona's journey through the experience described in the problem statement
- Follow the `/customer-journey-map` skill instructions exactly
- Output card 03 to Figma, positioned below card 02
- Summarize key journey insights in chat (pain points, opportunities)

## Context cascade

Each step passes its output forward:
```
Problem Statement
    ↓
[Empathy Map] → empathy data (pains, gains, behaviors)
    ↓
[Persona] → user identity, goals, frustrations
    ↓
[Journey Map] → stages, touchpoints, emotions, opportunities
```

If this phase is being run as part of `/design-sprint` or before `/define`, the combined output (empathy insights + persona + journey findings) becomes the input context for Phase 2.

## Output

### Figma
- 3 cards on the active page, numbered 01–03
- All following the shared Material theme from `_output-theme/THEME.md`
- Stacked vertically with 80px gaps

### Chat summary
After all 3 cards are placed, report:
1. **Key insight from empathy mapping** — the most surprising or actionable finding
2. **Persona snapshot** — one sentence about who this person is and what drives them
3. **Journey opportunity** — the biggest gap or pain point revealed by the journey map
4. A transition prompt: "Ready for Phase 2? Run `/define` to synthesize a problem frame, or continue exploring individually."

## When invoked as part of a chain

If called by `/design-sprint`, do NOT print the transition prompt. Instead, return your findings as structured context for the next phase to consume.
