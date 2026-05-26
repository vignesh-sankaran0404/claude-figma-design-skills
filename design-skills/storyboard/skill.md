---
name: storyboard
description: Generate a product storyboard in Figma from any design problem. Creates 3-4 solution flows ordered from simplest to most ambitious, pairing narrative story beats with low-fidelity wireframe states, risks, assumptions, and open questions. Works across mobile, web, tablet, and desktop.
---

# Storyboard Skill

**Visual theme: Follow [`../_output-theme/THEME.md`](../_output-theme/THEME.md) for all Figma output styling (colors, typography, layout, spacing).** Use accent color `#6D28D9` (violet-700). Always produce low-fidelity wireframe mocks for each flow state, regardless of whether running standalone or as part of a design sprint. When outputting to a shared design thinking page (e.g., from `/design-sprint` or `/ideate`), render the storyboard as a 1200px card that includes miniature wireframe thumbnails (scaled to ~180×390px per state) arranged horizontally within each flow row, alongside the story beats and annotations.

Turn a product problem into a structured storyboard in Figma.

This skill helps designers compare multiple solution directions. It should not simply draw screens. It should tell a clear product story: what triggers the experience, what the user understands, what action they take, what changes afterward, and what design tradeoff each solution introduces.

The storyboard should adapt to the problem. Do not reuse a fixed fandom, gamification, Bravoverse, SiriusXM, or Radio Andy template unless the user's prompt is actually about that domain.

---

## Invocation

```txt
/storyboard "problem statement" [optional Figma URL]
```

Examples:

```txt
/storyboard "How do we help users build a fandom identity around their favorite shows?"
/storyboard "How might we reduce anxiety when users compare subscription plans?"
/storyboard "How can we help new users discover content they did not know they wanted?"
/storyboard "How do we help users recover after they miss a daily habit?"
/storyboard "How do we make search feel more forgiving when users do not know the exact title?"
/storyboard "How do we help analysts explore data without writing SQL?" web
/storyboard "How might we reduce friction in the desktop onboarding flow?" desktop
```

---

# Core Principles

1. Story first, UI second.
2. Generate multiple solution directions, not one long flow.
3. Order flows from simplest to most ambitious.
4. Adapt the flow patterns to the specific problem.
5. Pair every narrative beat with a low-fidelity wireframe at the right platform scale.
6. Keep assumptions, risks, and open questions visible.
7. Do not hallucinate real screenshots, logos, photos, album art, or brand imagery.
8. Do not ask for clarification unless the prompt is too vague to identify a user, product area, or desired outcome.
9. If Figma tools are available, create the storyboard in Figma. If Figma tools are unavailable, return a complete written storyboard spec instead of failing.

---

# Step 1 - Resolve the Figma Target

Check the invocation for a Figma URL.

Supported URL types:

```txt
figma.com/design/...
figma.com/file/...
figma.com/board/...
```

Target priority:

```txt
1. If a Figma design URL is provided:
   - Extract the file key.
   - Open the file.
   - Use the Figma design file as the target.

2. If no URL is provided:
   - Use the currently open Figma design file.

3. If only a FigJam file is open:
   - Create a FigJam-friendly storyboard using sections, stickies, simple cards, and wireframe placeholders.

4. If no Figma or FigJam file is available:
   - Return a written storyboard spec and clearly say that no canvas was available.
```

For Figma design files, create a new page named:

```txt
[Short Feature Name] Storyboard
```

Examples:

```txt
Fandom Identity Storyboard
Plan Comparison Storyboard
Habit Recovery Storyboard
Search Recovery Storyboard
Onboarding Confidence Storyboard
```

---

# Step 2 - Parse the Request

Extract the following from the prompt:

```ts
type StoryboardInput = {
  originalPrompt: string
  productContext?: string
  targetUser?: string
  problemType:
    | "discovery"
    | "onboarding"
    | "retention"
    | "conversion"
    | "community"
    | "identity"
    | "support"
    | "trust"
    | "errorRecovery"
    | "search"
    | "contentConsumption"
    | "commerce"
    | "education"
    | "generic"
  platform: "mobile" | "web" | "tablet" | "desktop" | "responsive"
  namedFeature?: string
  constraints: string[]
  namedCompetitors?: string[]
}
```

**Platform detection — infer from the problem if not stated:**

```txt
mobile    → app, phone, on-the-go, streaming, notifications, gestures, native iOS/Android
web       → dashboard, SaaS, browser, admin, CMS, checkout flow, landing page
tablet    → creative tools, reading apps, POS, field tools, split-screen
desktop   → productivity, IDE, complex data tools, heavy editing workflows
responsive → explicitly cross-platform or when platform is genuinely ambiguous
```

Default to `mobile` only when the product is clearly a consumer app. Default to `web` for SaaS, dashboards, and B2B products. Use `responsive` when the problem involves multiple surfaces.

If the prompt includes a company, product, brand, app, or domain, use it.

If the product context is missing, infer a neutral product context from the problem.

Examples:

```txt
Prompt:
"How might we reduce anxiety when users compare subscription plans?"

Inferred context:
A web or mobile product with subscription plan comparison and checkout.

Prompt:
"How do we help users recover after they miss a daily habit?"

Inferred context:
A mobile habit, wellness, or productivity app with recurring engagement.

Prompt:
"How do we help users feel connected to their favorite shows?"

Inferred context:
A mobile media or entertainment app with shows, hosts, episodes, or channels.

Prompt:
"How do we help analysts explore data without writing SQL?"

Inferred context:
A web-based analytics or BI dashboard — desktop-width layouts, data tables, filters.
```

Do not ask a clarifying question unless the prompt is too vague to proceed.

Too vague:

```txt
/storyboard "Make it better"
```

Good enough to proceed:

```txt
/storyboard "Help users feel more connected to their favorite shows"
```

---

# Step 3 - Analyze the Problem

Before creating Figma nodes, generate a concise storyboard plan.

The plan should identify:

```txt
- Primary user
- User's starting mindset
- Trigger moment
- Desired behavior change
- Product goal
- Emotional job
- Main friction
- Success signal
- Key assumption
```

Example:

```txt
Problem:
How do we help users feel more connected to their favorite shows?

Analysis:
The user may already listen, watch, or follow, but does not yet feel a sense of identity, membership, or ongoing relationship with the show. The experience should turn passive consumption into lightweight belonging without making the user feel pressured to join a community.
```

Example:

```txt
Problem:
How might we reduce anxiety when users compare subscription plans?

Analysis:
The user is interested but unsure which plan fits their needs. The experience should reduce cognitive load, explain tradeoffs in plain language, and help the user feel confident that they can change course later.
```

---

# Step 4 - Choose Storyboard Axes

Choose 2-3 decision axes that fit the problem.

Do not always use the same axes.

These axes guide how the flows increase in ambition.

Examples by problem type:

## Fandom, community, or identity

```txt
Passive consumption -> active participation
Private identity -> public belonging
One-time discovery -> persistent relationship
Lightweight recognition -> deeper membership
```

## Subscription or conversion

```txt
Browsing -> confident decision
Feature list -> personalized recommendation
Price anxiety -> perceived value
One-time checkout -> long-term trust
```

## Onboarding

```txt
Blank slate -> guided setup
Instruction -> learning by doing
Generic path -> personalized path
Setup completion -> first meaningful success
```

## Habit recovery or retention

```txt
Guilt -> encouragement
Streak loss -> flexible recovery
Reminder -> recommitment
Short-term return -> long-term resilience
```

## Search or discovery

```txt
Exact query -> forgiving exploration
Empty result -> useful recovery
User intent unknown -> guided refinement
Search result -> confident next action
```

## Support or error recovery

```txt
Confusion -> clarity
Dead end -> next best action
User blame -> system guidance
Issue resolution -> restored trust
```

---

# Step 5 - Generate 3-4 Flows

Create 3 strong flows by default. Add a 4th only if the problem supports a meaningfully different, more ambitious direction.

The flows should be ordered:

```txt
Flow 1 - Simplest / lowest effort / closest to existing behavior
Flow 2 - Guided, contextual, or personalized intervention
Flow 3 - Deeper commitment, identity, system, or behavioral loop
Flow 4 - Ambitious ecosystem, social, AI, automation, or long-term model
```

The actual flow names must be specific to the problem.

Bad flow names:

```txt
Flow 1 - Passive Discovery
Flow 2 - Light Nudge
Flow 3 - Gamified
```

Better flow names for a fandom problem:

```txt
Flow 1 - Save the Moment
Flow 2 - Join the Show Circle
Flow 3 - Earn Your Fan Identity
Flow 4 - Your Fan Home
```

Better flow names for a plan comparison problem:

```txt
Flow 1 - Clarify the Difference
Flow 2 - Recommend the Best Fit
Flow 3 - Simulate the Value
Flow 4 - Confidence Check Before Checkout
```

Better flow names for a habit recovery problem:

```txt
Flow 1 - Gentle Return
Flow 2 - Flexible Streak Repair
Flow 3 - Personalized Recovery Plan
Flow 4 - Long-Term Resilience System
```

Better flow names for a search problem:

```txt
Flow 1 - Recover from No Results
Flow 2 - Guide the Search
Flow 3 - Turn Intent into Recommendations
Flow 4 - Persistent Discovery Memory
```

---

# Step 6 - Flow Requirements

Each flow must include:

```ts
type StoryboardFlow = {
  id: string
  title: string
  ambitionLevel: "simple" | "moderate" | "advanced" | "ambitious"
  oneLineDescription: string
  userValue: string
  productValue: string
  primaryRisk: string
  successSignal: string
  states: StoryboardState[]
  openQuestions: string[]
}
```

Each flow should have 3-5 states.

Use 4 states by default:

```txt
A - Starting context
B - Trigger or discovery moment
C - Core interaction
D - Outcome or changed state
```

Add E only when return behavior, retention, persistence, notifications, or downstream behavior matters.

---

# Step 7 - State Requirements

Each state must include both narrative and UI information.

```ts
type StoryboardState = {
  id: "A" | "B" | "C" | "D" | "E"
  title: string
  storyBeat: string
  userEmotion: string
  screenPurpose: string
  screenType:
    | "home"
    | "detailPage"
    | "contentPage"
    | "search"
    | "modal"
    | "bottomSheet"
    | "onboarding"
    | "confirmation"
    | "hub"
    | "profile"
    | "settings"
    | "notification"
    | "emptyState"
    | "lockedState"
    | "comparison"
    | "recommendation"
    | "checkout"
    | "support"
    | "custom"
  navTitle: string
  primaryContent: string
  bodySections: string[]
  primaryAction?: string
  secondaryAction?: string
  specialElements: string[]
  annotation: string
}
```

The `storyBeat` should sound like a human journey moment, not a UI spec.

Good:

```txt
The listener realizes this is not just another episode - there is a fan space connected to the show they already love.
```

Bad:

```txt
User sees modal with CTA.
```

Good:

```txt
The user feels reassured because the recommendation explains why this plan fits their needs.
```

Bad:

```txt
Show plan recommendation screen.
```

---

# Step 8 - Storyboard Output Contract

Generate this structured storyboard plan before drawing anything.

```ts
type StoryboardOutput = {
  pageTitle: string
  originalProblem: string
  reframedProblem: string
  productContext: string
  targetUser: string
  userStartingMindset: string
  desiredOutcome: string
  productGoal: string
  successSignals: string[]
  assumptions: string[]
  decisionAxes: string[]
  flows: StoryboardFlow[]
  synthesis: {
    strongestDirection: string
    riskiestAssumption: string
    fastestPrototype: string
    researchQuestions: string[]
  }
}
```

Validation rules:

```txt
- Must generate 3-4 flows.
- Each flow must have 3-5 states.
- Each state must include a story beat and a wireframe description.
- Total wireframes should usually be 12-16.
- Do not create more than 20 frames.
- Flow titles must be specific to the problem.
- UI labels must match the product context.
- Do not reuse unrelated domain examples.
- Do not create empty states, empty frames, or unlabeled placeholders.
```

---

# Step 9 - Sticky Note Rules

Each state should have one yellow story sticky.

The sticky should answer:

```txt
What is happening to the user in this moment?
Why does it matter?
What changes after this moment?
```

Use concise, human language.

Examples:

```txt
The user is already listening, so the invitation feels contextual instead of promotional.
```

```txt
The recommendation explains the tradeoff in plain language, helping the user feel less afraid of choosing wrong.
```

```txt
The empty state becomes a recovery moment instead of a dead end.
```

Optional sticky colors:

```txt
Yellow - story beat
Green - UX detail
Blue - open question
Pink - risk or tradeoff
Violet - ambitious future idea
```

Use colored stickies sparingly. The main storyboard should stay readable.

---

# Step 10 - Canvas Layout

Use a storyboard-lane layout.

Each flow gets one horizontal lane.

```txt
Page title
Problem summary
Assumptions / success signals

Flow 1 lane:
[Flow summary card] [Sticky A + Frame A] -> [Sticky B + Frame B] -> [Sticky C + Frame C] -> [Sticky D + Frame D]

Flow 2 lane:
[Flow summary card] [Sticky A + Frame A] -> [Sticky B + Frame B] -> [Sticky C + Frame C] -> [Sticky D + Frame D]

Flow 3 lane:
[Flow summary card] [Sticky A + Frame A] -> [Sticky B + Frame B] -> [Sticky C + Frame C] -> [Sticky D + Frame D]

Optional Flow 4 lane:
[Flow summary card] [Sticky A + Frame A] -> [Sticky B + Frame B] -> [Sticky C + Frame C] -> [Sticky D + Frame D]

Synthesis area:
- Strongest direction
- Riskiest assumption
- Fastest prototype
- Research questions
```

Recommended layout constants:

```txt
PAGE_MARGIN_X = 120
PAGE_MARGIN_Y = 120

HEADER_W = 2200
HEADER_H = 360

FLOW_LANE_W = 3000
FLOW_LANE_H = 1220
FLOW_GAP_Y = 180

SUMMARY_CARD_W = 340
SUMMARY_CARD_H = 760

STATE_CARD_W = 430
STATE_CARD_H = 1080
STATE_GAP_X = 80

STICKY_W = 390
STICKY_H = 150

FRAME_W = 390
FRAME_H = 844

SYNTHESIS_W = 2200
SYNTHESIS_H = 520
```

Each state card should contain:

```txt
- State label
- Yellow story sticky
- Mobile wireframe
- Short annotation under the frame
```

Do not separate all stickies from all frames. The sticky and screen must stay together.

---

# Step 11 - Figma Rendering Order

For Figma design files, render in this order:

```txt
1. Create a new page.
2. Add page title and problem summary.
3. Add assumptions and success signals.
4. Add decision axes.
5. Create one horizontal lane per flow.
6. Add a flow summary card at the start of each lane.
7. Add state cards left to right.
8. Inside each state card, add the story sticky and wireframe.
9. Add arrows between states.
10. Add synthesis area.
11. Add open questions.
12. Visually validate spacing and completeness.
```

For FigJam files, render the same structure using:

```txt
- Sections
- Stickies
- Simple wireframe cards
- Arrows or connector lines
- Synthesis stickies
```

---

# Step 12 - Low-Fidelity Wireframe Rules

Create low-fidelity frames. The frame size and chrome depend on the platform detected in Step 2.

**Frame sizes by platform:**

```txt
mobile    →  390 × 844   (portrait phone)
tablet    →  768 × 1024  (portrait tablet)
web       → 1280 × 800   (browser viewport)
desktop   → 1440 × 900   (desktop window)
responsive → use mobile (390×844) for primary flows, note that layout adapts
```

Do not force every state to have the exact same structure. Let the screen type drive the layout.

**Structural chrome — always render as real shapes, never as a single gray box:**

```txt
Mobile:
  - Status bar (36px, top)
  - Nav bar / header (52px, below status bar)
  - Bottom nav (80px, bottom) — only for app-level browsing states
  - Modal or bottom sheet when appropriate

Web / Desktop:
  - Top navigation bar (56–64px)
  - Optional sidebar or left nav (240px) for dashboard layouts
  - Breadcrumb or page header for nested pages
  - Footer only when relevant to the flow

All platforms:
  - Primary CTA button — always render as a filled rectangle with label text
  - Input fields — render as a bordered rectangle with placeholder text
  - Progress bars — render as a track rectangle + filled segment
  - Cards — render as white rounded rectangles with child elements inside
```

**Content placeholders — use gray boxes only for these:**

```txt
- Images, photos, thumbnails, album art
- Avatar photos
- Map tiles or chart areas
- Video player area
- Large hero imagery
```

Gray boxes are for visual media placeholders only. UI structure (nav bars, buttons, tabs, lists, form fields, overlays) must always be drawn as distinct shapes.

**Wireframe quality gate — each frame must have at minimum:**

```txt
1. Background rectangle
2. At least one chrome element (status bar, nav, top bar)
3. Primary content area (with visible structure, not just a single gray box)
4. At least one interactive element (button, input, or tap target)
5. At least one text label or heading
```

If a frame cannot pass this check, it is incomplete — add the missing elements before moving on.

Never use domain-specific placeholders from an unrelated project.

Bad:

```txt
Radio Andy
Bravoverse Fandom
Channel 102
TSL + Content Diversity
```

Better:

```txt
[Show Name]
[Fan Space]
[Collection]
[Plan Recommendation]
[Search Results]
[Recovery Plan]
[Return Visits]
[Plan Confidence]
[Setup Completion]
```

If the prompt gives real names, use them. Otherwise use neutral labels.

---

# Step 13 - Screen Type Guidance

Use the `screenType` to determine the rough layout.

## `home`

Use for app-level entry or persistent return.

Should include:

```txt
- Header or greeting
- Content sections
- Optional recommendation module
- Bottom nav
```

## `detailPage`

Use for show, product, item, course, article, playlist, or plan detail.

Should include:

```txt
- Back navigation
- Hero/content placeholder
- Title
- Metadata
- Primary CTA
- Supporting sections
```

## `contentPage`

Use for a feed, article, episode list, playlist, lesson, or browsable surface.

Should include:

```txt
- Header
- Content cards or rows
- Section labels
- Clear action area
```

## `search`

Use for query, browse, or recovery from uncertainty.

Should include:

```txt
- Search bar
- Suggestions or filters
- Results, empty state, or guided refinement
- Recovery CTA if needed
```

## `modal`

Use for focused interruption.

Should include:

```txt
- Background context
- Overlay
- Modal card
- Title
- Description
- Primary CTA
- Dismiss option
```

## `bottomSheet`

Use for contextual prompt, preview, confirmation, or lightweight setup.

Should include:

```txt
- Background context
- Bottom sheet
- Handle
- Title
- Description
- Primary CTA
- Secondary action
```

## `onboarding`

Use for setup, preference capture, education, or first-run flow.

Should include:

```txt
- Progress indicator
- Plain-language prompt
- Selectable options
- Primary CTA
```

## `confirmation`

Use after a successful action.

Should include:

```txt
- Success state
- What changed
- Next best action
- Optional undo or manage option
```

## `hub`

Use for a persistent destination.

Should include:

```txt
- Hub title
- Hero or identity area
- Key modules
- Latest updates
- Personalized or member-specific area
```

## `profile`

Use for identity, status, settings, saved preferences, or visible user history.

Should include:

```txt
- Profile or identity header
- Status, preferences, or saved items
- Edit/manage action
```

## `notification`

Use for return loops.

Should include:

```txt
- Notification card or inbox row
- Message
- Timestamp
- Tap-through destination
```

## `emptyState`

Use when nothing is found, available, or completed yet.

Should include:

```txt
- Empty state message
- Reassurance
- Suggested next action
- Optional examples or shortcuts
```

## `lockedState`

Use for gated, earned, or unavailable experiences.

Should include:

```txt
- Locked card
- Explanation of why it is locked
- Progress or requirement
- Preview or continue action
```

## `comparison`

Use for comparing plans, options, products, settings, or recommendations.

Should include:

```txt
- Comparison rows or cards
- Highlighted difference
- Plain-language explanation
- Primary CTA
```

## `recommendation`

Use for personalized suggestions or guided choice.

Should include:

```txt
- Recommended option
- Why this fits
- Supporting alternatives
- Confidence-building CTA
```

## `checkout`

Use for payment, upgrade, confirmation, or purchase intent.

Should include:

```txt
- Selected option
- Price or summary placeholder
- Trust/reassurance copy
- Primary CTA
- Change/cancel/edit option
```

## `support`

Use for help, error recovery, or service resolution.

Should include:

```txt
- Issue summary
- Suggested resolution
- Contact or self-serve option
- Status or next step
```

---

# Step 14 - Figma Rendering Helpers

Use these working implementations. Copy them into your `use_figma` script and call them to build wireframes.

Load fonts first — always required before any text node creation:

```js
await figma.loadFontAsync({ family: "Inter", style: "Regular" });
await figma.loadFontAsync({ family: "Inter", style: "Medium" });
await figma.loadFontAsync({ family: "Inter", style: "Bold" });
```

**Core primitives:**

```js
function hexToRgb(hex) {
  hex = hex.replace("#", "");
  if (hex.length === 3) hex = hex.split("").map(c => c + c).join("");
  return {
    r: parseInt(hex.slice(0,2), 16) / 255,
    g: parseInt(hex.slice(2,4), 16) / 255,
    b: parseInt(hex.slice(4,6), 16) / 255
  };
}

// Rectangle: R(parent, name, x, y, w, h, hexFill, cornerRadius?)
function R(p, name, x, y, w, h, fill, cr) {
  const r = figma.createRectangle();
  r.name = name;
  r.resize(w, h);
  r.x = x; r.y = y;
  r.fills = [{ type: "SOLID", color: hexToRgb(fill) }];
  if (cr) r.cornerRadius = cr;
  p.appendChild(r);
  return r;
}

// Text: T(parent, text, fontSize, style, hexFill, x, y, maxWidth?, align?)
function T(p, chars, size, style, fill, x, y, maxW, align) {
  const t = figma.createText();
  p.appendChild(t);
  t.fontName = { family: "Inter", style: style || "Regular" };
  t.characters = chars;
  t.fontSize = size;
  t.fills = [{ type: "SOLID", color: hexToRgb(fill) }];
  t.textAutoResize = "HEIGHT";
  if (maxW) t.resize(maxW, 40);
  t.x = x; t.y = y;
  if (align) t.textAlignHorizontal = align;
  return t;
}

// Ellipse / circle: E(parent, name, x, y, w, h, hexFill)
function E(p, name, x, y, w, h, fill) {
  const e = figma.createEllipse();
  e.name = name;
  e.resize(w, h);
  e.x = x; e.y = y;
  e.fills = [{ type: "SOLID", color: hexToRgb(fill) }];
  p.appendChild(e);
  return e;
}

// Clear all children from a frame before rebuilding
function clearFrame(f) {
  while (f.children.length > 0) f.children[0].remove();
}
```

**Mobile chrome components:**

```js
function statusBar(f) {
  R(f, "status-bar", 0, 0, 390, 36, "#F5F4FA");
  T(f, "9:41", 11, "Medium", "#1A1830", 16, 10, 60, "LEFT");
  T(f, "... | WiFi | 100%", 11, "Regular", "#555555", 280, 10, 100, "LEFT");
}

function navBar(f, title, backLabel) {
  R(f, "nav-bar", 0, 36, 390, 52, "#FFFFFF");
  R(f, "nav-divider", 0, 87, 390, 1, "#E8E6F0");
  if (backLabel) T(f, "< " + backLabel, 13, "Medium", "#3838CC", 16, 50, 100, "LEFT");
  T(f, title, 15, "Bold", "#1A1830", 0, 50, 390, "CENTER");
}

// activeLabel: label string of the active nav item
function bottomNav(f, activeLabel) {
  R(f, "bottom-nav-bg", 0, 720, 390, 80, "#FFFFFF");
  R(f, "bottom-nav-border", 0, 720, 390, 1, "#E8E6F0");
  const labels = ["Home", "Search", "Browse", "Profile"];
  labels.forEach((l, i) => {
    const x = 20 + i * 90;
    const fill = l === activeLabel ? "#3838CC" : "#9B98B8";
    E(f, "nav-icon-" + i, x + 30, 730, 24, 24, fill);
    T(f, l, 10, "Regular", fill, x, 756, 84, "CENTER");
  });
}
```

**Web / desktop chrome components:**

```js
// Web top navigation bar (full-width, 1280px frame)
function webTopBar(f, siteName, activeNavLabel) {
  R(f, "top-bar-bg", 0, 0, 1280, 64, "#FFFFFF");
  R(f, "top-bar-border", 0, 64, 1280, 1, "#E8E6F0");
  T(f, siteName, 18, "Bold", "#1A1830", 32, 20, 160, "LEFT");
  const navItems = ["Home", "Explore", "Dashboard", "Account"];
  navItems.forEach((item, i) => {
    const fill = item === activeNavLabel ? "#3838CC" : "#555555";
    T(f, item, 14, item === activeNavLabel ? "Medium" : "Regular", fill, 240 + i * 100, 22, 90, "LEFT");
    if (item === activeNavLabel) R(f, "nav-active-" + i, 240 + i * 100, 62, 70, 2, "#3838CC");
  });
  R(f, "cta-btn", 1140, 16, 100, 36, "#3838CC", 6);
  T(f, "Get Started", 13, "Medium", "#FFFFFF", 1140, 28, 100, "CENTER");
}

// Left sidebar for dashboard layouts
function webSidebar(f, activeItem) {
  R(f, "sidebar-bg", 0, 64, 240, 736, "#F8F7FC");
  R(f, "sidebar-border", 240, 64, 1, 736, "#E8E6F0");
  const items = ["Overview", "Analytics", "Users", "Settings"];
  items.forEach((item, i) => {
    const active = item === activeItem;
    if (active) R(f, "sidebar-active-bg-" + i, 8, 96 + i * 48, 224, 40, "#EEF0FC", 6);
    T(f, item, 14, active ? "Medium" : "Regular", active ? "#3838CC" : "#555555", 24, 108 + i * 48, 180, "LEFT");
  });
}
```

**Reusable screen patterns:**

```js
// Player screen (mobile) — album art, progress bar, controls
// spec: { title, subtitle, showProgressWidget }
function playerScreen(f, spec) {
  R(f, "bg", 0, 0, 390, 800, "#1A1830");
  statusBar(f);
  T(f, "< Back", 13, "Medium", "#9B98B8", 16, 44, 100, "LEFT");
  R(f, "album-art", 95, 100, 200, 200, "#3D3260", 16);
  T(f, "[Art]", 12, "Regular", "#6B6880", 95, 190, 200, "CENTER");
  T(f, spec.title || "[Track Name]", 20, "Bold", "#FFFFFF", 0, 320, 390, "CENTER");
  T(f, spec.subtitle || "[Channel Name]", 13, "Regular", "#9B98B8", 0, 348, 390, "CENTER");
  R(f, "prog-track", 35, 378, 320, 3, "#3D3260");
  R(f, "prog-fill", 35, 378, 160, 3, "#7B7AE8");
  E(f, "scrubber", 189, 372, 12, 12, "#FFFFFF");
  T(f, "2:14", 11, "Regular", "#9B98B8", 35, 386, 50, "LEFT");
  T(f, "4:32", 11, "Regular", "#9B98B8", 305, 386, 50, "RIGHT");
  E(f, "prev-btn", 110, 410, 44, 44, "#2E2B50");
  T(f, "|<", 16, "Bold", "#FFFFFF", 118, 422, 28, "CENTER");
  E(f, "play-btn", 163, 402, 60, 60, "#3838CC");
  T(f, "||", 18, "Bold", "#FFFFFF", 178, 421, 30, "CENTER");
  E(f, "next-btn", 232, 410, 44, 44, "#2E2B50");
  T(f, ">|", 16, "Bold", "#FFFFFF", 241, 422, 28, "CENTER");
  if (spec.showProgressWidget) {
    R(f, "fan-widget", 20, 484, 350, 100, "#2E2B50", 12);
    T(f, "Fan Progress -- Level 3", 12, "Bold", "#C4B8E8", 36, 498, 280, "LEFT");
    R(f, "fan-prog-bg", 36, 522, 250, 6, "#1A1830", 3);
    R(f, "fan-prog-fill", 36, 522, 175, 6, "#7B7AE8", 3);
    T(f, "70%", 11, "Bold", "#7B7AE8", 294, 518, 50, "LEFT");
  }
}

// Bottom sheet overlay (mobile)
// spec: { title, subtitle, ctaLabel }
function bottomSheetScreen(f, spec) {
  R(f, "bg", 0, 0, 390, 800, "#1A1830");
  statusBar(f);
  R(f, "bg-content", 0, 36, 390, 684, "#1A1830");
  const overlay = R(f, "overlay", 0, 0, 390, 800, "#0D0B1A");
  overlay.opacity = 0.55;
  R(f, "sheet-bg", 0, 348, 390, 452, "#FFFFFF", 20);
  E(f, "sheet-handle", 171, 360, 48, 5, "#D0CED8");
  T(f, spec.title || "[Sheet Title]", 18, "Bold", "#1A1830", 24, 384, 342, "LEFT");
  T(f, spec.subtitle || "[Supporting description text]", 13, "Regular", "#6B6880", 24, 414, 342, "LEFT");
  R(f, "sheet-cta", 24, 640, 342, 52, "#3838CC", 12);
  T(f, spec.ctaLabel || "Continue", 15, "Bold", "#FFFFFF", 24, 660, 342, "CENTER");
  R(f, "sheet-dismiss", 24, 702, 342, 40, "#F5F4FA", 10);
  T(f, "Not now", 13, "Regular", "#9B98B8", 24, 716, 342, "CENTER");
}

// Detail / product page (mobile)
// spec: { title, subtitle, ctaLabel, listItems[] }
function detailPageScreen(f, spec) {
  R(f, "bg", 0, 0, 390, 800, "#F5F4FA");
  statusBar(f);
  navBar(f, spec.title || "[Page Title]", "Back");
  R(f, "hero", 0, 88, 390, 180, "#C4B8E8");
  T(f, "[Hero Image]", 13, "Regular", "#8C8A9E", 130, 168, 130, "CENTER");
  R(f, "content-card", 0, 256, 390, 460, "#FFFFFF");
  T(f, spec.title || "[Title]", 20, "Bold", "#1A1830", 20, 272, 340, "LEFT");
  T(f, spec.subtitle || "[Subtitle or metadata]", 13, "Regular", "#6B6880", 20, 302, 340, "LEFT");
  R(f, "stats-divider", 20, 330, 350, 1, "#E8E6F0");
  const stats = spec.stats || ["Stat 1", "Stat 2", "Stat 3"];
  stats.slice(0, 3).forEach((s, i) => {
    T(f, s, 12, "Regular", "#6B6880", 30 + i * 120, 342, 110, "CENTER");
  });
  const items = spec.listItems || ["[Item 1]", "[Item 2]", "[Item 3]"];
  items.slice(0, 4).forEach((item, i) => {
    E(f, "list-avatar-" + i, 24, 376 + i * 52, 36, 36, "#D4D2E8");
    T(f, item, 13, "Regular", "#1A1830", 72, 388 + i * 52, 280, "LEFT");
  });
  R(f, "detail-cta", 20, 628, 350, 52, "#3838CC", 12);
  T(f, spec.ctaLabel || "Continue", 15, "Bold", "#FFFFFF", 20, 648, 350, "CENTER");
}

// Confirmation / success screen (mobile)
// spec: { heading, subheading, badgeColor, ctaLabel }
function confirmationScreen(f, spec) {
  R(f, "bg", 0, 0, 390, 800, "#FFFFFF");
  statusBar(f);
  E(f, "badge-circle", 115, 100, 160, 160, spec.badgeColor || "#3838CC");
  T(f, spec.badgeLabel || "Done", 20, "Bold", "#FFFFFF", 115, 168, 160, "CENTER");
  T(f, spec.heading || "[Success Heading]", 22, "Bold", "#1A1830", 0, 288, 390, "CENTER");
  T(f, spec.subheading || "[What changed or what's next]", 14, "Regular", "#6B6880", 40, 322, 310, "CENTER");
  R(f, "confirm-cta", 20, 580, 350, 52, "#3838CC", 12);
  T(f, spec.ctaLabel || "Done", 15, "Bold", "#FFFFFF", 20, 600, 350, "CENTER");
}

// Web dashboard content area (right of sidebar)
// spec: { title, subtitle, showTable, showChart }
function webDashboardContent(f, spec) {
  R(f, "content-bg", 240, 64, 1040, 736, "#F8F7FC");
  R(f, "page-header-bg", 240, 64, 1040, 72, "#FFFFFF");
  R(f, "page-header-border", 240, 136, 1040, 1, "#E8E6F0");
  T(f, spec.title || "[Page Title]", 22, "Bold", "#1A1830", 272, 84, 600, "LEFT");
  T(f, spec.subtitle || "[Page subtitle or breadcrumb]", 13, "Regular", "#9B98B8", 272, 112, 600, "LEFT");
  if (spec.showChart) {
    R(f, "chart-card", 256, 152, 640, 280, "#FFFFFF", 8);
    R(f, "chart-area", 280, 176, 592, 220, "#F0F0F8", 6);
    T(f, "[Chart / Visualization]", 14, "Regular", "#9B98B8", 490, 278, 200, "CENTER");
  }
  if (spec.showTable) {
    const tableY = spec.showChart ? 452 : 152;
    R(f, "table-card", 256, tableY, 1008, 300, "#FFFFFF", 8);
    R(f, "table-header", 256, tableY, 1008, 44, "#F5F4FA", 8);
    const cols = spec.columns || ["Name", "Status", "Date", "Value"];
    cols.forEach((col, i) => {
      T(f, col, 12, "Bold", "#6B6880", 280 + i * 240, tableY + 14, 220, "LEFT");
    });
    [0, 1, 2, 3].forEach(row => {
      R(f, "table-row-border-" + row, 256, tableY + 44 + row * 56, 1008, 1, "#E8E6F0");
      cols.forEach((_, i) => {
        R(f, "cell-" + row + "-" + i, 280 + i * 240, tableY + 56 + row * 56, 180, 20, "#E8E6F0", 3);
      });
    });
  }
}
```

These helpers cover the most common screen patterns. For unique screens, compose primitives (`R`, `T`, `E`) directly following the wireframe quality gate in Step 12.

---

# Step 15 - Frame Requirements

Each wireframe must include:

```txt
- Frame name
- State label
- Appropriate platform chrome (status bar / top bar / sidebar)
- Clear screen purpose
- Primary content area with visible structure
- At least one visible user action or system response
- Annotation below the frame
```

Frame naming format:

```txt
F1-A - Listening to a Favorite Show
F1-B - Save Moment Prompt
F1-C - Saved Moment Detail
F1-D - Fan Identity Started
```

or for other domains:

```txt
F2-A - Browsing Plans
F2-B - Guided Questions
F2-C - Best Fit Recommendation
F2-D - Confident Checkout
```

---

# Step 16 - Visual Style

Use low-fidelity styling.

Recommended colors:

```txt
Canvas background: very light gray
Flow lane background: white or very light gray
Wireframes: white
UI placeholders: neutral grays
Story sticky: yellow
UX detail sticky: green
Question sticky: blue
Risk sticky: pink
Future idea sticky: violet
Text: dark gray or black
```

Avoid polished brand styling. This is a storyboard, not a final visual design.

---

# Step 17 - Arrows and Flow Direction

Each flow should read left to right.

Add arrows between state cards.

Arrow format:

```txt
A -> B -> C -> D
```

For each arrow, place it between state cards at mid-height of the wireframe frames.

Make sure the flow lane title and ambition level are visible at the left.

---

# Step 18 - Synthesis Area

Always create a synthesis area after the flow lanes.

Include:

```txt
Strongest direction:
[The flow or concept that seems most promising and why]

Riskiest assumption:
[The assumption most likely to break the solution]

Fastest prototype:
[The quickest way to test the idea]

Research questions:
- [Question 1]
- [Question 2]
- [Question 3]
- [Question 4]
```

The synthesis should help the designer decide what to do next.

---

# Step 19 - Open Questions

Add 3-6 open questions.

Questions should be specific to the storyboard.

Good:

```txt
Which moment is most appropriate for asking the user to join?
Should this identity be private, public, or selectively shareable?
What proof would make users trust the recommendation?
How much explanation is needed before the CTA feels safe?
```

Bad:

```txt
Is this good?
Do users like it?
Should we improve the UI?
```

---

# Step 20 - Visual Validation

After rendering, validate that:

```txt
- The page was created.
- There are 3-4 flow lanes.
- Each flow has 3-5 states.
- Each state has both a story sticky and a wireframe.
- Flow order is clear from left to right.
- Arrows connect states in the right order.
- Text is readable.
- No frames are empty.
- No unrelated placeholder names were used.
- The synthesis area exists.
- The final canvas is organized and not overlapping.
```

If screenshot validation is available, take a screenshot and inspect the result.

If screenshot validation is unavailable, still complete the storyboard and report what was created.

---

# Step 21 - Final Response

After creating the storyboard, respond with:

```txt
Created "[Page Name]" in Figma.

I explored [N] flows:
1. [Flow title] - [one-line description]
2. [Flow title] - [one-line description]
3. [Flow title] - [one-line description]
4. [Flow title] - [one-line description, if included]

The most interesting design tension is:
[Design decision or tradeoff]

The riskiest assumption is:
[Assumption]

Suggested next step:
[Prototype/test/deepen one flow]
```

If Figma tools were unavailable, respond with:

```txt
I could not access a Figma canvas in this session, so I created the storyboard as a written spec instead.

[Then include the same flow summary and synthesis.]
```

Do not end with only "Done." Explain what was created and how the designer should use it.

---

# Quality Rules

- The storyboard must be specific to the user's problem.
- Do not reuse Bravoverse, Radio Andy, SiriusXM, fandom, or media language unless the prompt is actually about that domain.
- Do not use the same 3 flow patterns for every problem.
- Every flow must represent a meaningfully different solution strategy.
- Every flow must be ordered from simpler to more ambitious.
- Every state must include a human story beat and a low-fidelity wireframe appropriate to the platform.
- Every wireframe must show a clear user action, system response, or changed state — never just a background and a label.
- Avoid generic CTAs like "Learn More" unless they fit the moment.
- Prefer realistic CTAs such as:
  - Join
  - Save
  - Compare
  - Continue
  - Preview
  - Set Up
  - Remind Me
  - See Why
  - Try Again
  - Choose Plan
  - Get Recommendation
  - Keep Listening
  - Start Recovery
- Keep the storyboard low fidelity.
- Do not hallucinate real screenshots, logos, album art, profile photos, or brand imagery.
- Use placeholders intentionally.
- Make assumptions visible.
- Include risks and open questions.
- Aim for 3 excellent flows before adding a 4th.
- Pair stickies and wireframes together. Do not put all stickies in one area and all screens somewhere else.
- Make the output useful for critique, alignment, and next-step prototyping.

---

# Example Behavior

## Input

```txt
/storyboard "How do we help SiriusXM users build a fandom identity around their favorite shows?"
```

## Strong output direction

```txt
Flow 1 - Save the Moment
A lightweight way for listeners to mark favorite show moments and begin building identity through repeat behavior.

Flow 2 - Join the Show Circle
A contextual invitation turns a favorite show into a persistent fan space.

Flow 3 - Earn Your Fan Identity
The product recognizes listening behavior and unlocks a more personal fan identity.

Flow 4 - Your Fan Home
A persistent destination collects shows, hosts, badges, updates, and community moments.
```

## Input

```txt
/storyboard "How might we reduce anxiety when users compare subscription plans?"
```

## Strong output direction

```txt
Flow 1 - Clarify the Difference
A simplified comparison view highlights what actually changes between plans.

Flow 2 - Recommend the Best Fit
The user answers a few lightweight questions and gets a plan recommendation.

Flow 3 - Simulate the Value
The product shows what the user would actually use, save, or unlock with each plan.

Flow 4 - Confidence Check Before Checkout
The final step reassures the user that they can switch, cancel, or adjust later.
```

## Input

```txt
/storyboard "How do we help users recover after missing a daily habit?"
```

## Strong output direction

```txt
Flow 1 - Gentle Return
The app welcomes the user back without shame and offers one simple next action.

Flow 2 - Flexible Streak Repair
The user can repair or reinterpret a missed streak in a way that keeps motivation intact.

Flow 3 - Personalized Recovery Plan
The app adjusts the user's plan based on what caused the lapse.

Flow 4 - Long-Term Resilience System
The product shifts from streak pressure to sustainable habit health.
```
