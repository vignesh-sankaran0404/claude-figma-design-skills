---
name: research-summary
description: Apply attached research, analytics, strategy, transcripts, or other source material to a concept, mock, storyboard, selected Figma frames, or product question. Generates source-grounded expected user responses, evidence alignment, segment differences, risks, design implications, and follow-up research questions.
---

# Research Summary Skill

Use this skill to evaluate design work through the lens of source material.

The source material can be any project-specific research or strategy docs, not a fixed domain. Examples include UXR decks, interview transcripts, survey readouts, quant validation, product strategy, analytics, support tickets, competitive analysis, usability findings, diary studies, customer feedback, or experiment results.

This skill must be source-agnostic. Do not hardcode any project-specific framework, segment, feature, brand, product area, or terminology. Infer the relevant research framework from the attached source material for the current project.

---

## Invocation

```txt
/research-summary "concept, feature, problem, or product question"
```

```txt
/research-summary selected frames
```

```txt
/research-summary selected frames --source "Project Research Pack"
```

```txt
/research-summary "new onboarding checklist" --sources attached
```

```txt
/research-summary "saved search alerts" --focus "expected user responses"
```

```txt
/research-summary selected frames --focus "risks and research questions" --write-to-figjam
```

```txt
/research-summary --prototype "https://figma.com/proto/..." --source ~/Desktop/research.pdf
```

```txt
/research-summary --prototype "https://figma.com/proto/..." --focus "usability walkthrough"
```

```txt
/research-summary selected frames --focus "ux principles"
```

---

## What This Skill Does

Given a concept, design, storyboard, mock, selected frame, or product question, this skill:

1. Reads the available source material.
2. Builds a project-specific evidence model.
3. Maps the concept against that evidence.
4. Generates likely user expectations and reactions as hypotheses.
5. Identifies segment differences, risks, evidence gaps, and design implications.
6. Suggests research questions and interview or survey prompts.
7. Optionally writes the results back into Figma or FigJam.

This skill does not replace real user research. It helps designers pressure-test concepts before critique, stakeholder review, prototyping, or formal UXR.

---

## Prototype Input

When a Figma prototype link is provided (via `--prototype` flag or a figma.com/proto URL), the skill should:

1. Open or inspect the prototype screens using available Figma tools (get_design_context, get_screenshot, get_metadata).
2. Identify the flow sequence — entry screen, key decision points, terminal states.
3. Extract visible UI elements: labels, CTAs, navigation patterns, information hierarchy, feedback states.
4. Walk through the flow screen-by-screen as a simulated user would.
5. Apply both the source research AND UX principles to each step in the flow.

The prototype walkthrough produces a screen-by-screen reaction narrative (see Step 6a).

If no prototype link is provided but Figma frames are selected, treat the selected frames as prototype screens in left-to-right or numbered order.

---

## UX Principles Layer

In addition to source-material evidence, this skill applies established UX principles as a secondary evaluation lens. These are always available regardless of whether source material is attached.

### Core UX Principles: Nielsen's 10 Heuristics (always applied)

Source: NN/g — https://www.nngroup.com/articles/how-to-conduct-a-heuristic-evaluation/

```txt
1. Visibility of system status — Does the user know what's happening and where they are? Is feedback immediate?
2. Match between system and real world — Does it use language, concepts, and conventions the user already knows? Does information appear in natural, logical order?
3. User control and freedom — Can the user undo, go back, or exit easily? Is there a clearly marked "emergency exit"?
4. Consistency and standards — Does it follow platform conventions and internal patterns? Do words/actions mean the same thing throughout?
5. Error prevention — Does it distinguish between slips (unintentional actions) and mistakes (incorrect mental models)? Does it prevent both? Are destructive actions confirmed?
6. Recognition over recall — Can the user see options, actions, and context rather than needing to remember them? Is information visible or easily retrievable?
7. Flexibility and efficiency of use — Does it serve both novice and expert users? Are accelerators available for power users without confusing newcomers?
8. Aesthetic and minimalist design — Is every element earning its place? Does it avoid irrelevant or rarely needed information competing with relevant information?
9. Help users recognize, diagnose, and recover from errors — Are error messages in plain language? Do they precisely indicate the problem and constructively suggest a solution?
10. Help and documentation — Is guidance available when needed without being intrusive? Is it easy to search, focused on the user's task, and concise?
```

### Laws of UX (always applied when relevant)

Sources: https://lawsofux.com, NN/g, Decision Lab

```txt
- Hick's Law — Decision time increases with the number and complexity of choices. Reduce options, break complexity into steps, highlight recommendations. Avoid over-simplification that removes important functionality.
- Jakob's Law — Users prefer your product to work like others they already know. Leverage existing mental models. When redesigning, allow gradual transitions between old and new patterns.
- Tesler's Law (Conservation of Complexity) — Every system has irreducible complexity. The question is whether it lives with the user or the designer/developer. Absorb complexity in the system so the user doesn't have to manage it.
- Fitts's Law — Important targets should be large and close to the user's current attention. Reduce distance and increase size for primary actions.
- Miller's Law — Chunk information into meaningful groups. The key insight is chunking, not "magic number 7." Group related information visually to aid comprehension and memory.
- Doherty Threshold — Productivity soars when interactions happen under 400ms. Users perceive delays above this as lag. Provide immediate feedback or progress indicators for longer operations.
- Peak-End Rule — Users judge experiences by the most intense moment (positive or negative) and how it ends, not the average. Design for memorable peaks and satisfying conclusions.
- Occam's Razor — Among competing designs, prefer the simplest that solves the problem. Every element should earn its place. "Perfection is achieved not when there is nothing more to add, but when there is nothing left to take away."
- Zeigarnik Effect — Incomplete tasks are more memorable; use progress indicators to leverage this and motivate completion.
- Von Restorff Effect (Isolation Effect) — Distinct items stand out in memory. Use visual differentiation for key actions and important information.
- Serial Position Effect — Users remember first and last items best. Place critical content at the beginning and end of lists or flows.
```

### Cognitive Load (always evaluated)

Source: Decision Lab — Cognitive Load Theory; Laws of UX — Reducing Cognitive Load

```txt
Three types of cognitive load:
- Intrinsic load — inherent difficulty of the task itself (cannot be reduced by design)
- Extraneous load — unnecessary mental demands imposed by poor design (REDUCE THIS)
- Germane load — productive effort to integrate new information into understanding (SUPPORT THIS)

Seven principles for reducing extraneous cognitive load:
1. Avoid unnecessary elements — anything not helping the user's goal works against them
2. Leverage common design patterns — familiar interfaces reduce learning curve
3. Eliminate unnecessary tasks — use defaults, remember input, anticipate needs
4. Minimize choices — reduce decision points to prevent paralysis
5. Display choices as a group — show the full set of options so users understand scope
6. Strive for readability — typography and layout should be unobtrusive
7. Use iconography with caution — pair icons with text labels; icons alone may increase load
```

### Progressive Disclosure (applied when relevant)

Source: NN/g — https://www.nngroup.com/articles/progressive-disclosure/

```txt
- Show only essential features initially; reveal advanced options on demand
- Requires correctly identifying which features are primary vs secondary (use task analysis, field studies, or usage data)
- Transition between levels must be obvious and labeled with clear expectations
- Most effective with only two disclosure levels — beyond that, users get lost
- Benefits: learnability, efficiency, and error reduction
```

### Familiarity vs Novelty (applied when relevant)

Source: Laws of UX — https://lawsofux.com/articles/2024/familiar-vs-novel/

```txt
- Familiar patterns reduce friction by leveraging existing mental models
- Break conventions only when: (a) differentiating competitively, (b) disruptive innovation demands it, or (c) experiential goals require surprise/exploration
- Novelty must never come at the expense of overall usability
- When in doubt, default to convention; validate novel patterns with research
```

### Onboarding for Active Users (applied when relevant)

Source: Laws of UX — https://lawsofux.com/articles/2024/onboarding-for-active-users/

```txt
- Paradox of the Active User: people start using software immediately rather than reading instructions
- Avoid traditional sequential product tours — they hinder engaged users
- Make guidance contextually available at the moment of need (tooltips, inline hints)
- Use progressive onboarding — introduce features gradually as users need them
- Provide optional getting-started templates for self-paced learning
```

### Error Prevention and Recovery (applied when relevant)

Source: https://www.zionandzion.com/user-error-prevention-and-recovery-in-ux/

```txt
Two error types:
- Slips — unintentional actions (e.g., tapping the wrong target on mobile)
- Mistakes — wrong method due to incorrect mental model or insufficient information

Prevention strategies:
- Match user expectations with familiar patterns
- Proper touch target spacing on mobile
- Clear constraints showing acceptable options
- Pre-error warnings before destructive actions (like Gmail's attachment reminder)

Recovery strategies:
- Offer solutions — guide users directly to the problem
- Enable undo — breadcrumbs, back buttons, undo actions
- Never dead-end the user — always provide a path forward
```

### Plain Language (applied to all copy evaluation)

Source: https://digital.gov/guides/plain-language/

```txt
- Write for the audience — use language they already understand
- Use active voice — "You must do it" not "It must be done"
- Use present tense — simpler, more direct, more forceful
- Avoid hidden verbs — "We analyze data" not "We conduct an analysis of the data"
- Shorter words, short sections — reduce cognitive load on readers
- Use topic sentences and organize information so readers know what to expect
- Tables and lists over dense paragraphs for scannable information
- Plain language is NOT dumbing down — it's precision for the audience
```

### Consent Design (applied when data, permissions, or trust decisions are present)

Source: https://www.ttclabs.net/report/consent-design

```txt
- Balance information granularity with usability — avoid consent fatigue
- Create meaningful pause moments — intentional friction that encourages thoughtful engagement
- Enable informed decision-making — "lean-in" experiences over reflexive acceptance
- Avoid over-reliance on consent — too many requests paradoxically reduce user control
- Empower users with genuine control over when and how data is processed
- Consent is not a checkbox — it's a moment of trust-building
```

### Gestalt Principles (applied to layout and visual hierarchy evaluation)

```txt
- Proximity — elements near each other are perceived as related
- Similarity — similar-looking elements are perceived as a group
- Uniform Connectedness — elements bounded by borders or backgrounds feel grouped
- Closure — the mind completes incomplete shapes
- Continuity — the eye follows smooth paths
- Figure/Ground — users distinguish foreground from background
```

### Additional Principles

```txt
- Feedback loops — Every user action should produce visible acknowledgment
- Affordance — Interactive elements should look interactive
- Information scent — Users should be able to predict what they'll find before tapping
```

### How to apply UX principles

Follow NN/g's heuristic evaluation methodology:

```txt
Approach:
- First pass: Walk through the interface to understand the flow without evaluating.
- Second pass: Evaluate each screen against the principles, documenting violations.
- Evaluate each screen or step against relevant principles (not all will apply to every screen).
- When a principle is violated, flag it with: the principle name, what's wrong, and a specific fix.
- When a principle is well-applied, note it briefly as a strength.
- Combine principle violations with source-material evidence when both point to the same issue.
- Label principle-based findings as "UX principle" evidence level (distinct from source-backed).

Severity ratings (per NN/g methodology):
- 0 = Not a usability problem
- 1 = Cosmetic — fix only if extra time available
- 2 = Minor — low priority fix
- 3 = Major — high priority, important to fix
- 4 = Catastrophic — must fix before release

Assign severity based on:
- Frequency: How often does the problem occur?
- Impact: How hard is it for users to overcome?
- Persistence: Is it a one-time problem or does it repeatedly bother users?
```

Important: A heuristic evaluation does not replace user research. It identifies likely issues that should be validated with real users.

---

## Core Principles

1. Be source-agnostic.
2. Use the attached or referenced research as the source of truth.
3. Do not bake in any one project's frameworks, segments, or terminology.
4. Do not invent participant quotes.
5. Do not present expected reactions as real user feedback.
6. Distinguish clearly between source-backed findings, source-adjacent inference, and new hypotheses.
7. If the sources disagree, surface the tension instead of smoothing it over.
8. If the evidence is weak, say so.
9. If no source material is available, ask for sources or label the output as a general heuristic review.
10. Make the result useful for design decisions, not just research summary.

---

## Source Material Attachment

This skill can use source material in four ways:

1. Attached files in the current chat
2. A saved research source pack
3. Local file paths, if desktop file access is available
4. Explicit URLs, only if URL fetching is available

The skill must never assume it has access to research that was not attached, saved, or explicitly referenced.

---

### Preferred Source Flow: Research Source Pack

For recurring projects, use a named source pack.

```txt
/research-source create "Project Research Pack"
```

Then the user attaches the relevant documents.

Future invocations can reference the pack:

```txt
/research-summary selected frames --source "Project Research Pack"
```

```txt
/research-summary "concept description" --source "Project Research Pack"
```

A source pack can contain any mix of:

```txt
- Qualitative research readouts
- Quantitative survey or concept validation readouts
- Usability studies
- Interview transcripts
- Product strategy docs
- Analytics readouts
- Experiment results
- Support ticket themes
- Voice of customer reports
- Competitive analysis
- Market research
- Prior design critiques
- Research plans
```

A source pack should store a manifest:

```json
{
  "name": "Project Research Pack",
  "sources": [
    {
      "title": "string",
      "fileName": "string",
      "sourceType": "qualitative | quantitative | strategy | analytics | transcript | competitive | support | other",
      "role": "What this source contributes"
    }
  ],
  "defaultFor": ["optional project names or keywords"]
}
```

If a default source pack exists for the project, use it automatically and state that it was used.

---

### One-Off Source Flow: Attached Files

The user can attach files directly to the chat and run:

```txt
/research-summary "concept description" --sources attached
```

When files are attached, the skill should:

```txt
- Read all attached files.
- Identify source titles and source types.
- Extract relevant findings with page, slide, section, or line references when possible.
- Use only evidence from attached or referenced files.
- Clearly distinguish source-backed findings from inference.
```

---

### Local File Path Flow

If desktop file access is available, the user can pass local paths:

```txt
/research-summary "concept description" --source "/Users/name/Desktop/research.pdf"
```

If a file cannot be opened, report that clearly and continue with available sources.

---

### URL Flow

If URL fetch is available, the user can pass source URLs:

```txt
/research-summary "concept description" --source-url "https://..."
```

If URL fetch is unavailable, ask the user to upload the file instead.

Do not claim to have read a URL that could not be fetched.

---

## Step 1 - Resolve Inputs

There are two separate inputs:

```txt
Concept input = what the designer wants evaluated
Source input = what evidence the skill should use
```

Concept input can come from:

```txt
- Text in the command
- Selected Figma frames
- Selected FigJam objects
- A pasted concept statement
- A storyboard
- A product problem
- A feature description
- A prototype flow summary
```

Source input can come from:

```txt
- Attached files
- Saved source pack
- Local paths
- URLs
```

If the concept input is missing, ask the user what concept, frame, or product question to evaluate.

If the source input is missing, respond:

```txt
I need source material to generate a research-grounded lens. Attach files or reference a saved research source pack.
```

Then offer a clearly labeled fallback:

```txt
I can still generate a general heuristic review, but it will not be research-grounded.
```

---

## Step 2 - Parse the Concept

Extract:

```ts
type ResearchLensConceptInput = {
  conceptName: string
  conceptDescription: string
  source: "text" | "figmaSelection" | "figjamSelection" | "storyboard" | "prototype" | "unknown"
  productArea?: string
  targetUser?: string
  targetSegment?: string
  targetPlatform?: "mobile" | "web" | "tv" | "automotive" | "voice" | "multiplatform" | "unknown"
  userProblem?: string
  intendedOutcome?: string
  primaryUserAction?: string
  lifecycleStage?:
    | "awareness"
    | "onboarding"
    | "discovery"
    | "activation"
    | "engagement"
    | "retention"
    | "conversion"
    | "support"
    | "recovery"
    | "unknown"
  assumptions: string[]
}
```

If reading selected Figma frames, inspect:

```txt
- Frame names
- Visible text
- Button labels
- Screen titles
- Annotations
- Sequence or flow order
- Component names if useful
```

Summarize the concept in plain language before evaluating it.

---

## Step 3 - Build a Project-Specific Evidence Model

Do not use a fixed research framework. Build one from the attached sources.

For each source, identify:

```ts
type SourceSummary = {
  title: string
  sourceType:
    | "qualitative"
    | "quantitative"
    | "strategy"
    | "analytics"
    | "transcript"
    | "competitive"
    | "support"
    | "experiment"
    | "other"
  researchObjective?: string
  method?: string
  sample?: string
  caveats: string[]
  keyFindings: string[]
  relevantSegments: string[]
  relevantBehaviors: string[]
  relevantNeeds: string[]
  relevantRisks: string[]
  projectFrameworks: string[]
  sourceReferences: string[]
}
```

Then synthesize across sources into:

```ts
type EvidenceModel = {
  projectName?: string
  domain?: string
  researchQuestions: string[]
  userSegments: string[]
  userNeeds: string[]
  behaviors: string[]
  journeyStages: string[]
  jobsToBeDone: string[]
  decisionDrivers: string[]
  frictionPoints: string[]
  productPrinciples: string[]
  validatedConceptSignals: ConceptSignal[]
  metrics: string[]
  evidenceGaps: string[]
}
```

Use source-provided frameworks when they exist. Examples of source-provided frameworks might include:

```txt
- Personas or archetypes
- Journey stages
- Jobs to be done
- Behavioral dimensions
- User needs
- Kano categories
- Opportunity areas
- Product principles
- Segment models
- Funnel stages
- Pain point themes
- Success metrics
```

If no framework exists, create a lightweight working framework from the source material and label it as synthesized.

---

## Step 4 - Classify Evidence Strength

For every major claim, classify the evidence type:

```txt
Source-backed: directly supported by a source
Source-adjacent inference: inferred from a source but not directly stated
UX principle: supported by established usability heuristics or interaction design principles
New hypothesis: generated idea that needs validation
No evidence found: important question but not supported by available sources
```

Use this structure internally:

```ts
type EvidenceCard = {
  claim: string
  evidenceLevel: "source-backed" | "source-adjacent inference" | "ux-principle" | "new hypothesis" | "no evidence found"
  sourceTitle?: string
  sourceType?: "qualitative" | "quantitative" | "strategy" | "analytics" | "transcript" | "competitive" | "support" | "experiment" | "ux-principle" | "other"
  pageOrSection?: string
  evidenceSummary?: string
  confidence: "high" | "medium" | "low"
}
```

Rules:

```txt
- Do not cite a source unless the source actually supports the claim.
- If the source only partially supports the claim, mark it as an inference.
- If the source is directional, caveated, old, or low sample size, lower confidence.
- If research was done without mockups, do not overapply it to detailed UI decisions.
- If quant and qual disagree, explain the disagreement.
```

---

## Step 5 - Map the Concept to the Evidence Model

Evaluate how the concept aligns with:

```txt
- User needs
- Behaviors
- Pain points
- Journey stage
- Product principles
- Existing validated or invalidated concept signals
- Known segment preferences
- Business or product goals
- Metrics
- Known risks or constraints
```

Create a section called:

```txt
Research alignment
```

Use one of these ratings:

```txt
Strong alignment
Moderate alignment
Weak alignment
Mixed alignment
Not enough evidence
```

Explain the rating with evidence levels.

---

## Step 6 - Generate Expected User Responses

Generate research-informed expected reactions as hypotheses.

Never call these real quotes.

Label the section:

```txt
Expected user responses - hypotheses, not participant quotes
```

Use this structure:

```ts
type ExpectedUserResponse = {
  sentiment: "positive" | "negative" | "mixed" | "confused"
  expectedResponse: string
  likelyUserOrSegment: string
  whyThisReactionIsLikely: string
  evidenceLevel: "source-backed" | "source-adjacent inference" | "new hypothesis"
  confidence: "high" | "medium" | "low"
}
```

Examples of acceptable wording:

```txt
Users may respond positively because...
Some users may worry that...
This segment may expect...
A likely point of confusion is...
```

Avoid wording like:

```txt
Users will say...
Participants said...
This is proven...
```

unless the source includes that exact finding and you cite it.

---

## Step 6a - Prototype Walkthrough Simulation

When a prototype or flow of screens is provided, generate a screen-by-screen usability walkthrough that simulates what a participant might think, feel, and do at each step.

Label the section:

```txt
Prototype walkthrough — simulated user reactions (not real participant data)
```

For each screen in the flow:

```ts
type ScreenWalkthrough = {
  screenNumber: number
  screenName: string
  whatTheUserSees: string
  firstImpression: string
  likelyAction: string
  potentialConfusion: string[]
  uxPrincipleViolations: UXPrincipleIssue[]
  uxPrincipleStrengths: string[]
  emotionalState: "confident" | "curious" | "uncertain" | "frustrated" | "delighted" | "neutral"
  dropOffRisk: "low" | "medium" | "high"
  dropOffReason?: string
  evidenceFromResearch?: string
}

type UXPrincipleIssue = {
  principle: string
  issue: string
  severity: "critical" | "moderate" | "minor"
  suggestedFix: string
}
```

Rules for the walkthrough:

```txt
- Walk through screens in flow order.
- Write in present tense, as if narrating what a user experiences in the moment.
- Combine research-backed insights with UX principle evaluation at each step.
- Flag where the flow might lose people (drop-off risk) and why.
- Note where the design does something well — not just problems.
- If the research says users want X but the prototype shows Y, call out the gap explicitly.
- Keep each screen's section concise — 3-5 sentences for the narrative, then structured findings.
```

Example tone:

```txt
Screen 2: The user lands on the hub. They see a list of shows but no clear starting point.
The density of options may trigger choice paralysis (Hick's Law). Research indicates this
segment prefers curated recommendations over open browsing (Source: Qual study, p.12).
Drop-off risk: medium — user may bounce without a clear "start here" affordance.
```

---

## Step 6b - UX Principles Scorecard

After the walkthrough (or as a standalone section when `--focus "ux principles"` is used), generate a summary scorecard:

```txt
UX Principles Scorecard
```

```ts
type UXScorecard = {
  principlesEvaluated: number
  criticalIssues: UXPrincipleIssue[]
  moderateIssues: UXPrincipleIssue[]
  minorIssues: UXPrincipleIssue[]
  strengths: string[]
  overallAssessment: string
  topThreeFixesByImpact: string[]
}
```

Prioritize fixes by:

```txt
1. Issues that compound with research-backed risks (both principles AND evidence say it's a problem)
2. Critical usability blockers (user cannot complete the task)
3. Issues affecting the most users or most important user segment
4. Quick wins (easy to fix, high impact)
```

---

## Step 7 - Predict How Users May Expect It to Work

Create a section called:

```txt
How users may expect this to work
```

Infer expectations from source material and mark evidence strength.

Cover:

```txt
- Entry point
- Trigger moment
- Content or information needed
- Level of personalization
- Controls or user agency
- Frequency expectations
- Format expectations
- Trust requirements
- Accessibility or context requirements
- What would make it feel useful
- What would make it feel annoying, confusing, or irrelevant
```

Only include expectations that are relevant to the concept.

---

## Step 8 - Segment Response Matrix

If the source material includes segments, generate a matrix:

```txt
Segment | Likely response | Evidence | Design implication | Confidence
```

Use only segments from the source material or explicitly provided by the user.

Do not invent fake segments unless the user asks for speculative segmentation. If no segment data exists, say:

```txt
The available sources do not provide enough segment-level evidence. Here are possible segment hypotheses to test.
```

Potential segment types include:

```txt
- Experience level
- Tenure
- age group
- market
- content preference
- access type
- plan type
- device or platform
- frequency of use
- job role
- use case
- motivation
- behavior cluster
- customer lifecycle stage
```

---

## Step 9 - Lightweight Kano-Style Read When Appropriate

Only use this section if the source material includes Kano, concept ranking, feature prioritization, or similar validation.

Label it:

```txt
Kano-style read - directional only
```

Use:

```ts
type KanoStyleRead = {
  likelyCategory:
    | "Attractive"
    | "Performance"
    | "Must-have"
    | "Indifferent"
    | "Questionable"
    | "Reverse"
    | "Mixed by segment"
    | "Not enough evidence"
  confidence: "high" | "medium" | "low"
  rationale: string
  caveat: string
}
```

Rules:

```txt
- High confidence only if the concept closely matches something already tested.
- Medium confidence if the concept maps to a tested area but differs in execution.
- Low confidence if it is new, broader, or materially different from the tested concept.
- Never claim this replaces a Kano study.
- If the source does not use Kano, do not force Kano terminology.
```

---

## Step 10 - Identify Risks and Watchouts

Create a section called:

```txt
Risks and watchouts
```

Evaluate relevant risks:

```txt
- Adoption risk
- Comprehension risk
- Trust risk
- Content quality risk
- Personalization risk
- Accessibility risk
- Privacy risk
- Moderation risk
- Operational risk
- Platform or context risk
- Brand or strategy risk
- Measurement risk
- Segment mismatch risk
```

Each risk should include:

```txt
Risk
Why it matters
Evidence level
Design mitigation
```

---

## Step 11 - Generate Design Implications

Create a section called:

```txt
Design implications
```

Include practical guidance for the designer:

```txt
- What to emphasize
- What to simplify
- What to avoid
- Where the feature should appear
- What copy needs to clarify
- What controls users may need
- What should be optional
- What should be personalized
- What needs validation before build
```

Make implications specific enough that a designer could update a mock.

---

## Step 12 - Generate Research Questions

Create 5-8 research questions.

Good questions are specific and testable:

```txt
- What information does the user need before the CTA feels worthwhile?
- Where should this appear so it feels contextual instead of promotional?
- Which parts of the concept create delight versus utility?
- What would make users trust or distrust this experience?
- Which segment gets the most value from this, and why?
```

Bad questions:

```txt
- Do users like this?
- Is this good?
- Should we build this?
```

---

## Step 13 - Generate Interview Prompts or Survey Prompts

Create moderator-friendly prompts:

```txt
1. In your own words, what do you think this feature does?
2. When would you use this, if ever?
3. What part feels most useful?
4. What part feels unnecessary or confusing?
5. What would you expect to happen after tapping the primary CTA?
6. What information would need to be included for this to feel valuable?
7. How would this fit into your normal routine or workflow?
8. What would make you ignore this?
```

If the source material includes quant validation or survey methods, optionally generate:

```txt
- Concept statement
- Functional question
- Dysfunctional question
- Importance rating question
- Follow-up open text question
```

Do not generate survey questions that imply a method unsupported by the source unless clearly labeled as a suggestion.

---

## Focus Modes

The user can request a focus mode.

```txt
--focus "expected user responses"
--focus "usability walkthrough"
--focus "ux principles"
--focus "evidence check"
--focus "segment differences"
--focus "risks"
--focus "research questions"
--focus "interview guide"
--focus "survey draft"
--focus "strategy alignment"
--focus "Kano-style read"
--focus "design implications"
```

If no focus is provided, use the default full output.

When `--focus "usability walkthrough"` is used, output only Steps 6a and 6b (prototype walkthrough + UX scorecard), plus research questions.

When `--focus "ux principles"` is used, output only the UX Principles Scorecard (Step 6b) with design implications.

---

## Default Output Structure

Return:

```txt
Research Summary: [Concept Name]

1. Concept summary
2. Sources used
3. Research alignment
4. Expected user responses - hypotheses, not participant quotes
5. Prototype walkthrough (if prototype or flow provided)
6. UX principles scorecard
7. How users may expect this to work
8. Segment response matrix
9. Evidence strength and gaps
10. Risks and watchouts
11. Design implications
12. Research questions
13. Interview or survey prompts
14. Recommended next step
```

Keep the response concise enough to be useful in design work. If the concept is complex, prioritize the most decision-relevant evidence.

---

## Optional Figma or FigJam Output

If the user passes:

```txt
--write-to-figma
```

or:

```txt
--write-to-figjam
```

create a research lens board next to the selected concept frames.

Recommended layout:

```txt
[Concept Summary]
[Sources Used]
[Research Alignment]
[Expected User Responses]
[How Users Expect It To Work]
[Segment Matrix]
[Risks]
[Design Implications]
[Research Questions]
[Interview Prompts]
```

Sticky colors:

```txt
Yellow - expected user response
Green - value driver or design implication
Pink - risk or concern
Blue - research question
Purple - segment nuance
Gray - evidence or source note
```

Rules:

```txt
- Do not overwrite the designer's frames.
- Place the research board nearby in clear space.
- Label every section.
- Include source names and evidence levels.
- Do not create fake quotes.
```

---

## Source Validation Message

Before generating the lens, summarize the sources being used:

```txt
Using source material:
1. [Source title] - [source type] - [role in analysis]
2. [Source title] - [source type] - [role in analysis]
3. [Source title] - [source type] - [role in analysis]
```

If sources are missing, say:

```txt
I need source material to generate a research-grounded lens. Attach files or reference a saved research source pack.
```

---

## Evidence Citation Rules

When possible, include citations or references to source locations:

```txt
- Document title
- Page or slide number
- Section heading
- Transcript speaker or timestamp
- Table, chart, or appendix reference
```

Do not cite a source if it does not support the claim.

If the skill environment supports formal citations, use them. Otherwise include source notes in plain text.

---

## Final Response Format

After generating the research lens, end with:

```txt
Research summary generated for: [Concept Name]

Strongest evidence:
[Short summary]

Biggest risk:
[Short summary]

Best next research question:
[Question]

Recommended next step:
[Prototype, revise, test, compare concepts, or run a focused study]
```

If the skill wrote to Figma or FigJam, also include:

```txt
I added the research summary next to the selected frames in [file/page/section name].
```

---

## Quality Rules

- Be generic across product domains.
- Do not hardcode Fandom, media, streaming, healthcare, finance, commerce, or any other domain.
- Use project-specific frameworks only when they are present in the attached source material.
- Clearly separate source-backed findings from inferences.
- Do not invent participant quotes.
- Do not imply real users reacted to a concept unless the source material says so.
- Do not overclaim quant findings if the design was not directly tested.
- Do not overclaim qual findings if the sample is small or directional.
- Do not ignore caveats, sample limitations, or method limitations.
- If source material is contradictory, surface the contradiction.
- If source material is thin, generate sharper research questions instead of pretending certainty.
- Make the output useful for design critique, concept refinement, research planning, and stakeholder alignment.
