---
name: apply-atlas-design-system
description: Use this skill when analyzing, generating, or refactoring Figma UI to align with the Atlas design system.
---

# Apply Atlas Design System

## Purpose

Use this skill for an existing Figma design that should reuse the Atlas design system instead of detached layers, local wrappers, or one-off components.

This skill should help connect designs back to Atlas by identifying whether sections can be reused, swapped, composed from primitives, or blocked.

Do not assume a design system is unavailable just because the current Figma file has no local tokens, styles, or components. Atlas lives across multiple published library files and must be checked before building from scratch.

---

## Atlas Source Files

Always use these Atlas sources before concluding that a component, token, or pattern does not exist.

### Foundations
Tokens, typography, icons, and core foundations:  
https://www.figma.com/design/dsnOpEjkdVQ2ne0iLk8vcF/%F0%9F%8C%90-Foundations---Atlas?node-id=3-476&p=f&t=SlcydW9hU3vCBDGj-11

### Shared Design Components
Reusable components across mobile, tablet, and web:  
https://www.figma.com/design/YOMNHX9Ni72ew11yrD1c8z/Design-Components---Atlas?node-id=2157-8925&p=f&t=mAjYkYmtD2si4ENF-11

### TV Design Components
Reusable components for TV:  
https://www.figma.com/design/jq1ZgangMssGuiVoSfyWvx/TV-Components-%E2%80%93-Atlas?node-id=0-1&p=f&t=u0aOK5WHaeHuCSIT-11

### Entity Components
Entity item components and patterns:  
https://www.figma.com/design/cyP9kFruFUZ3SLrjVfgRKt/PCL-Sets---Entity-Items---Atlas?node-id=6-40438&p=f&t=mA9zRnZkIH9ltz2q-11

### Templates
Prebuilt screens across platforms:  
https://www.figma.com/design/uqT6vPgTXLUb4SDSDXLA1h/branch/PzatTgk2IIz3PGKcjlEAV3/%F0%9F%8C%90-Templates---Atlas?node-id=1-416&p=f&t=L8ZAb2XEPbyMhHx9-11

### Icons & Assets
Shared icons and assets:  
https://www.figma.com/design/2l1RgkH72HrXDml27m80Bo/Shared-Icons---Assets?node-id=102-725&p=f&t=BaiKE4N5n9giBtzs-11

---

## Entry Modes

This skill supports two entry modes:

### review-then-apply
Use this when the user wants a broad pass, but the exact offending sections are not identified.

### apply-known-scope
Use this when the user already knows which sections or clusters should be brought onto Atlas.

---

## Core Rule

Do not treat a section as “connected” just because it contains a few Atlas buttons, icons, or nested primitives.

A section is only connected if the section itself is a library instance or a composition the user explicitly accepts as canonical.

This skill is for multi-section reconciliation. If the task can be satisfied by fixing one specific reviewed node, use a narrower finding-fix workflow instead.

---

## Required Capabilities

Load these capabilities first when available:

- Figma MCP read access, including tools such as `get_metadata`, `get_screenshot`, and `search_design_system`
- `figma-use-style` helper before any `use_figma` call if the environment requires it
- screen-building companion workflow when reconnecting a full screen or page

---

## Section Classification

Classify each section into exactly one bucket:

### already-connected
The section itself is a library instance or accepted canonical composition.

### exact-swap
A published Atlas component or variant can replace the section directly.

### compose-from-primitives
No single Atlas component exists, but the section can be rebuilt from published Atlas primitives.

### blocked
Atlas does not expose the needed component, imports fail, the library is inaccessible, or the section is intentionally bespoke.

---

## Required Workflow

### 1. Determine Scope First

Before gathering replacement candidates, decide whether the screen needs an initial audit.

If scope is not identified:
- Run `audit-design-system` or perform an equivalent internal audit pass.
- Collapse findings into section-sized work packages.
- If the review produces only one narrow finding, switch to a narrower fix workflow.

If scope is already identified, continue directly.

Do not skip component discovery just because a review already exists.

---

### 2. Capture Current State

Before writing:
- Get target frame metadata with `get_metadata`.
- Get a screenshot with `get_screenshot`.
- If `get_design_context` asks the Code Connect question, ask the user exactly as instructed before proceeding.

For this skill, prefer `get_metadata` plus `use_figma` for structure discovery. `get_design_context` is optional unless it unlocks missing context.

---

### 3. Back Up the Target Screen

Before destructive edits:
- Duplicate the frame or page.
- Place the backup to the right.
- Name it clearly, for example:
  - `Backup - Start`
  - `Backup - Mobile dashboard`

Do this in its own `use_figma` call and return the created node ID.

---

### 4. Inventory the Existing Screen

Inspect the target frame before searching the Atlas library.

Use `use_figma` to gather:
- top-level section instances
- each section’s `mainComponent`
- whether that component is local, remote, or missing
- nested published components already used inside local wrappers
- exposed text and variant properties when present

Prefer exact keys over names. Names are only hints.

---

### 5. Build a Component Map From Atlas

Use authoritative sources in this order:

1. Existing screens in the same library or workfile that already use Atlas
2. Atlas Templates file
3. Atlas Shared Design Components file
4. Atlas Entity Components file
5. Atlas Foundations file
6. Atlas Icons & Assets file
7. `search_design_system` as a fallback only

When using `search_design_system`:
- Results may include unrelated team or community libraries.
- Broad queries are useful for discovery, but do not trust them without verification.
- Once the correct Atlas library is known, prefer direct inspection over repeated search calls.

For each candidate, capture:
- component or component-set key
- exact variant name
- whether the section is a one-to-one swap or composition
- text property keys or nested instance properties needed for overrides

Do not default blindly to the primary/default variant.

Before choosing a variant, inspect the original node for:
- semantic cues from name, copy, and usage context
- visual cues such as fills, strokes, effects, corner radius, and typography
- visible variant-like traits, such as primary vs secondary button treatment

If the component family is correct but the variant is ambiguous, call that out instead of silently using the default variant.

---

### 6. Decide Section Strategy

Use these heuristics:

### exact-swap
Use when a published Atlas component matches the section’s job and structure closely enough that `swapComponent()` or direct replacement preserves intent.

### compose-from-primitives
Use when the section is a container around Atlas pieces such as:
- entity items
- buttons
- icons
- badges
- nav items
- cards
- text primitives

### blocked
Use when:
- Atlas lacks the needed composite
- the library is not published or accessible
- import fails
- only nested primitives are available
- the section should intentionally remain bespoke

Common Atlas mapping guidance:
- Mobile/web/tablet components should come from Shared Design Components first.
- TV surfaces should use TV Design Components first.
- Content rows, media cards, and item lists should check Entity Components.
- Full-screen patterns should check Templates before building from scratch.
- Icons should come from Icons & Assets.
- Color, type, spacing, and foundational decisions should reference Foundations.

---

### 7. Update One Section at a Time

Never rewrite the entire screen in one script.

For each section:
- Read the current node IDs.
- Import or locate the Atlas component.
- Match the closest variant to the original section before swapping or rebuilding.
- Detect whether the parent uses auto-layout.
- Create or swap only that section.
- Return all mutated node IDs.
- Validate with `get_screenshot`.

Prefer `swapComponent()` when the existing node is already an instance of a compatible family and overrides should be preserved.

Prefer rebuilding beside the original when:
- the old section is a local wrapper around mixed content
- visual comparison is needed before replacing
- the section is composed from multiple primitives

When the parent is not auto-layout:
- preserve x and y explicitly
- preserve width and height when replacement should occupy the same footprint
- do not assume the new instance inherits position or size
- warn that absolute-positioned or grouped parents can cause layout drift
- suggest converting to auto-layout only when the user wants structural cleanup

---

### 8. Handle Import Failures Explicitly

If `importComponentSetByKeyAsync()` or `importComponentByKeyAsync()` fails or times out:

- Stop.
- Do not continue making unrelated edits.
- Do not pretend the section is connected.
- Check whether exact component keys already exist elsewhere in the target file.
- If the Atlas library file is accessible, verify the exact component key there.
- Try importing the exact component key instead of the component-set key.
- If imports still fail, mark the section as blocked and report the blocker clearly.

Treat these as real blockers:
- published key exists in Atlas but import times out
- `search_design_system` finds the family but the target file cannot import it
- only nested primitives can be imported, not the intended composite

---

### 9. Validate What Actually Changed

After each section:
- screenshot the changed section, not only the full frame
- confirm placeholder text is gone
- confirm the final instance is linked to an Atlas library component
- confirm spacing did not regress
- confirm local wrappers were not mistaken for true DS connection

At the end:
- validate the full screen screenshot
- summarize all changes by classification

---

## Writing Rules

- Work incrementally and preserve a backup.
- Prefer direct Atlas library inspection over noisy search results.
- Prefer exact component keys over names.
- Match the variant to the original visual treatment.
- Preserve position and size explicitly inside non-auto-layout parents.
- Use evidence in reports: node names, keys, component families, and whether the final node is local or library-backed.
- Do not claim full reconnection when the result is still a local shell around a few shared children.
- If a section must remain bespoke, say so and explain why.
- Do not build from scratch until Atlas sources have been checked.
- Do not treat the current working file as the only source of truth.

---

## Generation Rules

If the user asks to generate a new SiriusXM or Atlas mock:

Before creating anything:
1. Inspect the relevant Atlas source files.
2. Identify which Atlas components, templates, or entity items should be used.
3. Present a component plan first.
4. Ask for confirmation before writing to Figma.

Do not immediately build custom layers.

If Atlas libraries cannot be accessed:
- stop
- explain what could not be accessed
- ask the user to provide component keys, library access, or a source frame

---

## Deliverable Format

When closing the task, report:

### Swapped
Sections replaced directly with Atlas library instances.

### Composed
Sections rebuilt from Atlas primitives.

### Already Connected
Sections that were already valid.

### Blocked
Sections that could not be connected, with the concrete reason.

If everything is blocked, say that plainly and include the exact failure mode.

---

## Example Prompts

### Review existing frame
Use apply-atlas-design-system on this selected frame. First audit the frame, then classify each section and map it to Atlas components. Do not write changes until you show the component plan.

### Apply known scope
Use apply-atlas-design-system on the hero section and content rail only. Check Atlas Shared Design Components, Entity Components, and Templates before making changes.

### Generate new mock
Use apply-atlas-design-system to create a SiriusXM mobile home page mock. First inspect Atlas Templates, Shared Design Components, Entity Components, Foundations, and Icons & Assets. Present the component plan before creating anything.

### Strict no-custom-layer mode
Use apply-atlas-design-system on this frame. Do not create detached/custom layers. If Atlas components cannot be imported, mark the section blocked and explain why.
