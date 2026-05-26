---
name: sxm-heuristic-eval
description: Evaluate SiriusXM designs against 6 platform-specific heuristics (mental model alignment, discovery, liveness, feedback, sports utility, host connection) plus standard UX principles. Generates severity-rated findings, predicted user friction, and actionable recommendations.
---

# SiriusXM Heuristic Evaluation Skill

Use this skill to evaluate SiriusXM app designs, prototypes, or concepts against platform-specific heuristics that reflect the unique challenges of the SiriusXM product.

This skill combines 6 SiriusXM-specific heuristics with standard UX principles (Nielsen's 10, Laws of UX) to produce a comprehensive evaluation tailored to the streaming audio + live radio + fandom hybrid model.

---

## Invocation

```txt
/sxm-heuristic-eval selected frames
```

```txt
/sxm-heuristic-eval --prototype "https://figma.com/proto/..."
```

```txt
/sxm-heuristic-eval selected frames --focus "mental model"
```

```txt
/sxm-heuristic-eval selected frames --focus "sports"
```

```txt
/sxm-heuristic-eval --prototype "https://figma.com/proto/..." --focus "liveness"
```

```txt
/sxm-heuristic-eval selected frames --write-to-figjam
```

```txt
/sxm-heuristic-eval selected frames --source ~/Desktop/research.pdf
```

---

## What This Skill Does

Given a design, prototype, or selected Figma frames from a SiriusXM product surface:

1. Evaluates against 6 SiriusXM-specific heuristics.
2. Evaluates against standard UX principles (Nielsen + Laws of UX).
3. Rates each finding by severity (0–4 scale per NN/g methodology).
4. Predicts user friction points and likely reactions.
5. Generates actionable design recommendations prioritized by impact.
6. Optionally writes findings to Figma or FigJam.

---

## The 6 SiriusXM Heuristics

### H1: Mental Model Alignment — The "What is SiriusXM?" Factor

```txt
Heuristic: The interface must explicitly differentiate SiriusXM's value proposition
(human-curated, live, exclusive) from "pick-and-play" services or standard radio.
```

Evaluation criteria:

```txt
- Does the UI make clear what is LIVE vs on-demand vs curated channel?
- Can the user distinguish SiriusXM content from what they'd get on Spotify/Apple Music?
- Are exclusivity signals present (exclusive interviews, live events, original shows)?
- Is the human curation visible (DJ picks, host-curated playlists, editorial voice)?
- Does the design avoid mimicking pure on-demand patterns that set wrong expectations?
- Is there a clear mental model for "what happens when I press play" (channel vs episode vs track)?
```

Common violations:

```txt
- Presenting channels like playlists (no indication of live/curated nature)
- Missing "LIVE" indicators or host presence signals
- No differentiation between SXM-exclusive content and commodity content
- UI patterns that make users expect on-demand control over live content
- Failing to communicate "why this, why now" for curated programming
```

---

### H2: Discovery & Navigation — The "Browse" Experience

```txt
Heuristic: Users should navigate high-density content without decision fatigue,
leveraging clear entry points for specific fandoms or topics.
```

Evaluation criteria:

```txt
- Can the user find content by fandom, mood, topic, or activity — not just genre?
- Are there clear entry points that reduce the paradox of choice?
- Does the information architecture match how listeners think (fandom-first, not channel-number-first)?
- Are recommendations contextual (time of day, listening history, current events)?
- Can users drill from broad interest to specific content without dead ends?
- Is the content density appropriate — not overwhelming but not too sparse?
```

Common violations:

```txt
- Flat channel lists with no contextual grouping
- Genre-only navigation that forces users to know SXM's internal taxonomy
- Too many choices at the top level with no curated entry points
- No "start here" for users new to a content area
- Missing bridge between casual interest and deep fandom
- Search as the only path to specific content
```

---

### H3: Interaction & Participation — "Liveness" Beyond Listening

```txt
Heuristic: For live content, the interface should offer unambiguous pathways for
participation that feel timely and authenticated.
```

Evaluation criteria:

```txt
- Is it clear when content is live vs recorded?
- Are participation affordances (call-in, vote, react) visible during live content?
- Do participation CTAs feel timely — present only when relevant?
- Is it clear what happens after the user participates (confirmation, queue position)?
- Does the experience communicate that participation is authenticated (not shouting into void)?
- Is there a sense of shared experience with other listeners during live moments?
```

Common violations:

```txt
- No visual distinction between live and on-demand playback states
- Call-in or participation CTAs buried in menus or absent entirely
- Participation affordances visible on pre-recorded content (confusing)
- No feedback after user attempts to participate
- Missing "you and X others are listening" social proof during live
- Live content that looks/feels identical to podcast playback
```

---

### H4: Feedback Mechanisms — Nuanced Personalization

```txt
Heuristic: Feedback controls (Likes/Dislikes) must accurately reflect user expectations
for algorithmic impact (e.g., "Play less" vs "Never play again").
```

Evaluation criteria:

```txt
- Is it clear what "thumbs up" and "thumbs down" actually DO to the experience?
- Can users express nuance (dislike this song vs dislike this artist vs not right now)?
- Does the system communicate what changed after feedback is given?
- Are expectations set about how quickly feedback takes effect?
- Can users review or undo their feedback choices?
- Does the personalization feel transparent vs black box?
```

Common violations:

```txt
- Binary thumbs up/down with no explanation of impact
- User expects "never play again" but system interprets as "play less"
- No confirmation or visible change after providing feedback
- Feedback controls identical to Spotify/Pandora but with different actual behavior
- No way to see or manage cumulative feedback history
- Personalization that feels random despite user input
```

---

### H5: Sports & Utility — High-Density Needs

```txt
Heuristic: Sports fans require immediate access to "Play-by-Play" feeds, scores,
and home/away broadcast options.
```

Evaluation criteria:

```txt
- Can the user get to their team's live game in 2 taps or fewer?
- Are home/away broadcast options clearly presented?
- Are live scores visible without leaving the listening experience?
- Is game status clear (pre-game, live, halftime, final)?
- Can users switch between analysis, play-by-play, and simulcast easily?
- Does the UI accommodate multi-game tracking for fantasy/betting users?
```

Common violations:

```txt
- Sports content buried under generic "Talk" or "Sports" categories
- No clear home/away broadcast distinction
- Having to leave the player to check scores
- Game start times displayed without timezone context
- No quick-switch between concurrent games
- Missing pre-game / in-progress / post-game state indicators
- Fantasy-relevant info (stats, player updates) absent from the experience
```

---

### H6: Talent & Host Connection

```txt
Heuristic: The UI should leverage host affinity as a primary discovery driver,
as users often follow specific personalities across different shows.
```

Evaluation criteria:

```txt
- Can users find content by host/personality, not just show or channel?
- Are host profiles or landing pages available?
- Can users set notifications for when specific hosts are live?
- Does the UI surface host-driven content (recommendations, picks, commentary)?
- Is host presence visible in the player (who is on-air right now)?
- Does the design leverage the parasocial relationship (host feels accessible, not distant)?
```

Common violations:

```txt
- Content organized only by show/channel with no host-centric navigation
- No host profiles or cross-show content aggregation for a single personality
- Missing "host is live now" notifications or indicators
- Player that shows channel name but not who is currently on-air
- No way to follow a host across multiple shows they appear on
- Host recommendations invisible or buried in show descriptions
```

---

## Evaluation Methodology

Follow a two-pass approach (per NN/g heuristic evaluation guidelines):

```txt
Pass 1 — Familiarization:
Walk through the design/prototype without evaluating. Understand the flow,
note what content is presented, identify the intended user journey.

Pass 2 — Evaluation:
Systematically evaluate each screen against all 6 SXM heuristics + relevant
standard UX principles. Document violations and strengths.
```

### Severity Ratings

Rate each finding on the NN/g 0–4 scale:

```txt
0 = Not a usability problem
1 = Cosmetic — fix only if extra time available
2 = Minor — low priority fix, causes slight friction
3 = Major — high priority, significant user friction or confusion
4 = Catastrophic — prevents task completion or causes serious misunderstanding
```

Determine severity based on:

```txt
- Frequency: How often will users encounter this?
- Impact: How much does it block or frustrate the user?
- Persistence: One-time problem or recurring friction?
- SXM-specific weight: Does it undermine a core differentiator?
```

---

## Standard UX Principles (Secondary Layer)

In addition to the 6 SXM heuristics, evaluate against standard principles when relevant:

```txt
Nielsen's 10 Heuristics:
1. Visibility of system status
2. Match between system and real world
3. User control and freedom
4. Consistency and standards
5. Error prevention (slips vs mistakes)
6. Recognition over recall
7. Flexibility and efficiency of use
8. Aesthetic and minimalist design
9. Help users recover from errors
10. Help and documentation

Laws of UX:
- Hick's Law (choice overload)
- Jakob's Law (familiar patterns)
- Tesler's Law (irreducible complexity)
- Fitts's Law (target size and distance)
- Miller's Law (chunking)
- Doherty Threshold (response time < 400ms)
- Peak-End Rule (memorable peaks and endings)
- Occam's Razor (simplest solution)

Additional:
- Progressive disclosure
- Cognitive load (intrinsic / extraneous / germane)
- Plain language
- Consent design (when data/permissions involved)
- Gestalt principles (proximity, similarity, connectedness)
- Error prevention and recovery (slips vs mistakes)
- Onboarding for active users (paradox of active user)
```

Do not evaluate every standard principle on every screen. Apply only those relevant to what the screen is trying to accomplish.

---

## Combining with Research Sources

This skill can optionally accept research sources to strengthen findings:

```txt
/sxm-heuristic-eval selected frames --source ~/Desktop/research.pdf
```

When source material is provided:

```txt
- Cross-reference heuristic findings with research evidence
- Upgrade confidence when research and heuristic both flag the same issue
- Note when research contradicts a heuristic finding (research wins over assumption)
- Cite specific research evidence alongside principle-based findings
```

Evidence levels:

```txt
- SXM heuristic violation — flagged by SXM-specific heuristic
- UX principle violation — flagged by standard UX principles
- Research-backed — supported by attached source material
- Combined (heuristic + research) — both point to the same problem (highest confidence)
```

---

## Focus Modes

```txt
--focus "mental model"        → Evaluate only H1
--focus "discovery"           → Evaluate only H2
--focus "liveness"            → Evaluate only H3
--focus "feedback"            → Evaluate only H4
--focus "sports"              → Evaluate only H5
--focus "host connection"     → Evaluate only H6
--focus "ux principles"       → Standard UX principles only (skip SXM-specific)
--focus "full"                → All heuristics + all principles (default)
```

---

## Output Structure

```txt
SXM Heuristic Evaluation: [Screen/Flow Name]

1. Flow summary
   - What was evaluated
   - User journey being assessed
   - Platform/context

2. SXM Heuristic Findings
   For each of the 6 heuristics:
   - Rating: Pass / Minor issues / Major issues / Critical failure
   - Findings (with severity 0–4)
   - Evidence (from research if available)
   - Recommendations

3. Standard UX Principle Findings
   - Relevant violations with severity ratings
   - Strengths

4. Predicted User Friction
   - Screen-by-screen friction points
   - Likely user reactions (hypothesis, not real data)
   - Drop-off risk points

5. Severity Summary
   - Critical (4): [count and list]
   - Major (3): [count and list]
   - Minor (2): [count and list]
   - Cosmetic (1): [count and list]

6. Prioritized Recommendations
   - Top 5 fixes by impact (combining severity + frequency + SXM differentiation weight)
   - Quick wins (low effort, high impact)
   - Strategic improvements (high effort, high impact)

7. Research Questions
   - What should be validated with real users
   - Suggested test tasks for usability testing
```

---

## Prototype Walkthrough Mode

When a prototype link is provided or frames represent a sequential flow:

```txt
Walk through each screen in order, generating:
- What the user sees and their likely first impression
- Which SXM heuristic(s) are relevant to this screen
- Violations and strengths at this step
- Emotional state (confident / curious / uncertain / frustrated / delighted)
- Drop-off risk at this step
- The "what would a user say?" hypothesis
```

Use present tense, as if narrating the experience in real time:

```txt
Screen 3: The user taps into the Bravoverse hub. They see a dense list of shows
with no clear "start here" for someone new to Bravo content on SXM. This violates
H2 (no curated entry point for new fandom explorers) and Hick's Law (12 shows with
no recommendation hierarchy). A Bravo superfan may power through, but a curious
newcomer will likely bounce. Severity: 3 — major, recurring friction for new users.
```

---

## Optional Figma/FigJam Output

If `--write-to-figjam` is passed:

```txt
Create a board with sections:
- Evaluation Summary (section header with overall scores)
- Per-heuristic findings (grouped stickies)
- Severity heatmap (color-coded)
- Recommendations (prioritized list)

Sticky colors:
- Red — Critical/Major finding (severity 3-4)
- Orange — Minor finding (severity 2)
- Yellow — Cosmetic (severity 1)
- Green — Strength/well-done
- Blue — Research question or hypothesis
- Purple — Recommendation
- Gray — Context or evidence note
```

---

## Quality Rules

- Always evaluate against ALL 6 SXM heuristics unless a focus mode narrows scope.
- Do not invent user quotes — use "users may..." language for predictions.
- When research is attached, prioritize evidence over assumption.
- Be specific — "the channel list on screen 2" not "some screens have too many options."
- Make recommendations actionable — a designer should be able to sketch a fix from the recommendation.
- Acknowledge strengths, not just problems — note what works well.
- Severity ratings must be justified — explain frequency, impact, and persistence.
- A heuristic evaluation does not replace usability testing — say this clearly in the output.
- If a screen doesn't trigger any SXM-specific heuristic, say so and evaluate on standard UX only.
