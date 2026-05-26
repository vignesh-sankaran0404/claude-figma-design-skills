# Unified Output Theme — Material Light

All design thinking skill outputs rendered to Figma MUST follow this theme specification. This ensures visual consistency across the full skill library regardless of which skill produces the output.

---

## Card Structure

Every skill output is a single auto-layout frame (vertical) appended directly to the canvas page. No Figma Sections — just cards.

```
Card (auto-layout VERTICAL)
├── Title Row (auto-layout HORIZONTAL, accent bar + title text)
├── Context line (optional subtitle)
├── Content sections (varies per skill)
└── Summary/synthesis section (optional)
```

### Card Properties

| Property | Value |
|---|---|
| Width | 1200px (fixed) |
| Height | HUG (auto) |
| Layout | VERTICAL auto-layout |
| Item spacing | 20px |
| Padding | 32px all sides |
| Background | `#FFFFFF` (white) |
| Border | 1px solid `#E4E4E7` (zinc-200) |
| Corner radius | 12px |

### Positioning

- Single column at x:0
- Vertical gap between cards: 80px
- Cards stack top-to-bottom in design thinking process order

---

## Title Row

Every card starts with a title row containing an accent color bar and the skill name.

```js
// Title row structure
const titleRow = figma.createAutoLayout('HORIZONTAL');
titleRow.itemSpacing = 12;
titleRow.counterAxisAlignItems = 'CENTER';
card.appendChild(titleRow);
titleRow.layoutSizingHorizontal = 'FILL';

// Accent bar (4×28px, 2px corner radius)
const acc = figma.createRectangle();
acc.resize(4, 28);
acc.fills = [{ type: 'SOLID', color: ACCENT_COLOR }];
acc.cornerRadius = 2;
titleRow.appendChild(acc);

// Title text
const title = figma.createText();
title.characters = 'Skill Name';
title.fontSize = 22;
title.fontName = { family: 'Inter', style: 'Semi Bold' };
title.fills = [{ type: 'SOLID', color: ZINC_900 }];
titleRow.appendChild(title);
```

---

## Accent Colors (one per skill)

Each skill has a unique accent color used ONLY on the title bar and badges. Everything else stays neutral.

| Skill | Accent | Hex |
|---|---|---|
| Empathy Map | Violet | `#8B5CF6` |
| Persona | Pink | `#EC4899` |
| Customer Journey Map | Sky | `#0EA5E9` |
| Problem Statement | Indigo | `#6366F1` |
| How Might We | Indigo | `#6366F1` |
| Affinity Diagram | Amber | `#F59E0B` |
| Brainstorm | Teal | `#14B8A6` |
| Crazy 8s | Emerald | `#10B981` |
| Storyboard | Violet | `#6D28D9` |
| I Like / I Wish / What If | Cyan | `#06B6D4` |
| Feedback Capture Grid | Orange | `#F97316` |

---

## Typography (Inter family only)

| Role | Weight | Size | Color | Extra |
|---|---|---|---|---|
| Card title | Semi Bold | 22px | `#18181B` (zinc-900) | — |
| Context/subtitle | Regular | 13px | `#71717A` (zinc-500) | — |
| Section labels | Medium | 11px | `#A1A1AA` (zinc-400) | letter-spacing 6%, UPPERCASE |
| Body text | Regular | 13px | `#3F3F46` (zinc-700) | line-height 20px |
| Sub-card headings | Semi Bold | 14px | `#27272A` (zinc-800) | — |
| Sub-card body | Regular | 12px | `#52525B` (zinc-600) | line-height 18px |
| Small labels | Regular | 11px | `#71717A` (zinc-500) | — |

---

## Internal Sub-Cards / Sections

Used for grouping content within a card (quadrants, columns, clusters, flow states, etc.)

| Property | Value |
|---|---|
| Background | `#F9FAFB` (gray-50) |
| Border | 1px solid `#F0F0F0` |
| Corner radius | 8px |
| Padding | 14–16px all sides |
| Item spacing | 8–10px |

---

## Semantic Background Colors (for items/chips)

Use these sparingly for categorized items within grids or lists:

| Meaning | Background | Use |
|---|---|---|
| Positive / Likes / Goals | `#F0FDF4` (green-50) | Things working well |
| Negative / Risks / Frustrations | `#FEF2F2` (red-50) | Problems, warnings |
| Questions / Neutral info | `#EFF6FF` (blue-50) | Open questions, info |
| Wishes / Caution | `#FFFBEB` (amber-50) | Desires, gaps |
| Ideas / Ambitious | `#FAF5FF` (purple-50) | Speculative, big bets |
| Quote / Highlight | `#FDF2F8` (pink-50) | Persona quotes, callouts |
| Feature ideas | `#FEFCE8` (yellow-50) | Core feature concepts |

---

## Color Constants (copy-paste for use_figma scripts)

```js
// Surface
const white = { r: 1, g: 1, b: 1 };
const border = { r: 228/255, g: 228/255, b: 231/255 };       // #E4E4E7
const subBg = { r: 249/255, g: 250/255, b: 251/255 };        // #F9FAFB
const subBorder = { r: 240/255, g: 240/255, b: 240/255 };    // #F0F0F0

// Typography
const zinc900 = { r: 24/255, g: 24/255, b: 27/255 };         // #18181B
const zinc800 = { r: 39/255, g: 39/255, b: 42/255 };         // #27272A
const zinc700 = { r: 63/255, g: 63/255, b: 70/255 };         // #3F3F46
const zinc600 = { r: 82/255, g: 82/255, b: 91/255 };         // #52525B
const zinc500 = { r: 113/255, g: 113/255, b: 122/255 };      // #71717A
const zinc400 = { r: 161/255, g: 161/255, b: 170/255 };      // #A1A1AA

// Semantic backgrounds
const green50 = { r: 240/255, g: 253/255, b: 244/255 };      // #F0FDF4
const red50 = { r: 254/255, g: 242/255, b: 242/255 };        // #FEF2F2
const blue50 = { r: 239/255, g: 246/255, b: 255/255 };       // #EFF6FF
const amber50 = { r: 255/255, g: 251/255, b: 235/255 };      // #FFFBEB
const purple50 = { r: 250/255, g: 245/255, b: 255/255 };     // #FAF5FF
const pink50 = { r: 253/255, g: 242/255, b: 248/255 };       // #FDF2F8
const yellow50 = { r: 254/255, g: 252/255, b: 232/255 };     // #FEFCE8
```

---

## Layout Rules

1. **One card per skill invocation** — never multiple frames
2. **1200px fixed width** — all cards are the same width
3. **Content fills width** — internal sections use `layoutSizingHorizontal = 'FILL'`
4. **2-column grids** for paired content (Goals/Frustrations, Likes/Wishes)
5. **3-column grids** for triads (I Like/I Wish/What If)
6. **4-column grids** for states/phases (Journey Map stages, Storyboard beats)
7. **Horizontal rows with equal FILL children** for multi-column layouts
8. **No heavy colored backgrounds** — color is used only on chips, badges, and the accent bar
9. **Auto-layout everything** — no absolute positioning within cards

---

## Skill Process Order

When multiple skills are output to the same page, they follow design thinking phase order:

### Understand
1. Empathy Map
2. Persona
3. Customer Journey Map

### Define
4. Problem Statement
5. How Might We
6. Affinity Diagram

### Ideate
7. Brainstorm
8. Crazy 8s
9. Storyboard
10. I Like / I Wish / What If
11. Feedback Capture Grid

---

## Font Loading (required at start of every script)

```js
await figma.loadFontAsync({ family: 'Inter', style: 'Semi Bold' });
await figma.loadFontAsync({ family: 'Inter', style: 'Medium' });
await figma.loadFontAsync({ family: 'Inter', style: 'Regular' });
```

---

## Quality Checklist

Before considering output complete:
- [ ] Card is exactly 1200px wide
- [ ] Background is white with 1px zinc-200 border
- [ ] Title row has accent bar + Semi Bold 22px title
- [ ] Section labels are Medium 11px, uppercase, zinc-400, 6% letter-spacing
- [ ] Body text is readable (12-13px, proper line-height)
- [ ] Internal sections use #F9FAFB background with 8px radius
- [ ] No heavy colored blocks or dark backgrounds
- [ ] All text uses Inter family only
- [ ] Card uses vertical auto-layout with HUG height
