# Coffee Roastery — Design System Brief

## Concept
A specialty coffee roastery website channeling Wiener Werkstätte geometric craft. Every element is designed with the obsessive precision of Hoffmann's metalwork and Moser's graphic design. The site itself is a Gesamtkunstwerk — a total work of art where navigation, content, ornament, and typography share the same geometric DNA.

**Mood:** Viennese coffeehouse meets modernist gallery. Luxury through geometry, not photography. The site should feel like holding a beautifully crafted object.

**Brand name:** KAFFEEHAUS WIEN (or similar — the sub-agent can choose)

---

## Palette

```css
:root {
  --black:       #0a0a0a;    /* Primary background */
  --dark:        #141414;    /* Card/section backgrounds */
  --charcoal:    #1e1e1e;    /* Elevated surfaces */
  --gray:        #333333;    /* Borders, subtle elements */
  --light-gray:  #888888;    /* Muted text */
  --cream:       #e8e4dc;    /* Primary text (warm off-white) */
  --white:       #f5f2ed;    /* High emphasis text */
  --gold:        #c9a84c;    /* Primary accent — CTAs, headings, ornament */
  --gold-dim:    #8a7435;    /* Secondary accent — hover states, borders */
  --gold-bright: #dfc06b;    /* Highlight state */
}
```

**Rule:** Gold is used for emphasis only — navigation labels, headings, CTAs, geometric ornaments. Never for body text or large fills.

---

## Typography

**Google Fonts to load:**
```html
<link href="https://fonts.googleapis.com/css2?family=Josefin+Sans:wght@300;400;600;700&family=Cormorant+Garamond:ital,wght@0,400;0,600;1,400&family=JetBrains+Mono:wght@400&display=swap" rel="stylesheet">
```

| Role | Font | Weight | Style |
|------|------|--------|-------|
| **Display / H1** | Josefin Sans | 300-400 | ALL-CAPS, letter-spacing: 0.15em, gold color |
| **H2 / Section titles** | Josefin Sans | 600 | ALL-CAPS, letter-spacing: 0.1em |
| **H3 / Card titles** | Cormorant Garamond | 600 | Title case, normal spacing |
| **Body text** | Cormorant Garamond | 400 | 18px/1.7, cream color |
| **Body italic** | Cormorant Garamond | 400 italic | For descriptions, tasting notes |
| **Technical details** | JetBrains Mono | 400 | Origin, altitude, process — small, light-gray |
| **Navigation** | Josefin Sans | 400 | ALL-CAPS, letter-spacing: 0.2em, 13px |
| **Buttons / CTAs** | Josefin Sans | 600 | ALL-CAPS, letter-spacing: 0.15em |

---

## Grid & Layout

- **Max content width:** 1200px, centered
- **Base unit:** 8px (all spacing in multiples of 8)
- **Section padding:** 80px vertical minimum
- **Column grid:** 12 columns, 24px gutter
- **Asymmetry encouraged** — Content doesn't need to be centered. Off-grid placement for ornamental elements.

---

## Pattern System (CSS)

These are the Werkstätte-derived patterns to use as textures, dividers, and accents:

### 1. Hoffmann Checkerboard
```css
.pattern-checkerboard {
  background-image: 
    linear-gradient(45deg, var(--gray) 25%, transparent 25%),
    linear-gradient(-45deg, var(--gray) 25%, transparent 25%),
    linear-gradient(45deg, transparent 75%, var(--gray) 75%),
    linear-gradient(-45deg, transparent 75%, var(--gray) 75%);
  background-size: 16px 16px;
  background-position: 0 0, 0 8px, 8px -8px, -8px 0;
}
```
**Use for:** Navigation bar background, section dividers (as thin strips), card hover states.

### 2. Geometric Border Frame (Stepped Art Deco)
```css
.frame-stepped {
  border: 2px solid var(--gold);
  outline: 1px solid var(--gold-dim);
  outline-offset: 6px;
  /* Add a third border with box-shadow */
  box-shadow: 0 0 0 12px transparent, 0 0 0 13px var(--gray);
}
```
**Use for:** Product cards, hero featured roast, subscription tier cards.

### 3. Sunburst / Radial Pattern
```css
.pattern-sunburst {
  background: conic-gradient(
    from 0deg,
    var(--gold-dim) 0deg, transparent 2deg,
    transparent 18deg, var(--gold-dim) 18deg, transparent 20deg,
    transparent 36deg, var(--gold-dim) 36deg, transparent 38deg,
    /* ... repeat every 18-20 degrees */
  );
}
```
**Use for:** Hero background accent, decorative section headers.

### 4. Zigzag Border
```css
.border-zigzag {
  background: linear-gradient(135deg, var(--gold) 25%, transparent 25%) -8px 0,
              linear-gradient(225deg, var(--gold) 25%, transparent 25%) -8px 0,
              linear-gradient(315deg, var(--gold) 25%, transparent 25%),
              linear-gradient(45deg, var(--gold) 25%, transparent 25%);
  background-size: 16px 16px;
  background-color: transparent;
  height: 16px;
}
```
**Use for:** Decorative horizontal dividers between sections.

### 5. WW-Style Geometric Ornament (SVG)
Create small SVG ornaments using only: squares, circles, straight lines, and the diamond shape. Use as section decorators, bullet replacements, or card accents. Gold stroke, no fill.

---

## Component Vocabulary

### Navigation
- Fixed top bar, full width
- Black background with subtle checkerboard texture on hover
- Logo left (geometric wordmark), links right
- Gold text, ALL-CAPS Josefin Sans
- Active state: gold underline (2px, offset 4px)
- On scroll: add subtle gold bottom border

### Hero Section
- Full viewport height
- Geometric sunburst pattern as background (subtle, dark gold-dim on black)
- Featured coffee name in large Josefin Sans (60-80px)
- Tasting notes in Cormorant Garamond italic
- Stepped frame around the featured content block
- Single gold CTA button

### Product / Coffee Cards
- Dark background (#141414)
- Stepped double-border frame (gold + gray)
- Coffee name in Cormorant Garamond 600
- Origin / altitude / process in JetBrains Mono, small
- Flavor profile as small geometric icons (circle, triangle, square)
- Hover: checkerboard pattern fades in behind the card content

### Buttons
- **Primary:** Gold background, black text, ALL-CAPS Josefin Sans
- **Secondary:** Transparent with gold border, gold text
- **Both:** Slight letter-spacing, generous padding (16px 32px)
- **Hover:** Invert (primary becomes outlined, secondary becomes filled)

### Section Dividers
- Thin zigzag or checkerboard strip (16px tall)
- OR geometric ornament (diamond + lines) centered
- OR simple gold line with small square in center

### Footer
- Full checkerboard background strip (24px) at top of footer
- Black background
- Links in gold, body in cream
- Geometric ornament as separator

---

## Provocative Design Moves

These are the things that should make this feel un-AI-generated:

1. **Overlapping geometric frames** — Cards or sections where the stepped border from one element overlaps into adjacent space
2. **Pattern interruption** — A checkerboard strip that suddenly stops mid-row, or a sunburst that's cropped asymmetrically
3. **Typographic mixing at scale** — A huge Josefin Sans heading next to tiny JetBrains Mono technical details, with no medium sizes between
4. **Ornamental excess in the right places** — The subscription section gets progressively more ornate with each tier
5. **Geometric icons instead of emoji/illustrations** — Flavor profiles, navigation markers, and bullet points are all constructed from basic shapes
6. **Intentional asymmetry within a strict grid** — Content shifted to one side, ornaments bleeding off-screen
7. **The navigation checkerboard hover** — When hovering a nav link, a checkerboard pattern appears behind just that item

---

## Page Assignments

### Agent 1: Homepage
Build the hero statement, navigation bar, featured roast section, "Our Philosophy" section, and footer. This sets the entire tone.

### Agent 2: Coffee Collection
Build the product grid with stepped-frame cards, filter bar, individual coffee detail panel. Show 6-8 coffees with realistic data.

### Agent 3: Subscriptions + FAQ + Contact
Build the three subscription tiers (escalating ornamentation), accordion FAQ, and the Werkstätte correspondence-style contact form.

---

## Technical Rules

- Self-contained HTML files with embedded `<style>` blocks
- Link to shared Google Fonts via CDN
- No JavaScript required (CSS-only interactions: hover, focus)
- No external images — use CSS patterns, gradients, and SVG for all visual elements
- Mobile responsive (but desktop-first — this is a design atelier exercise)
- Each file should be viewable standalone at `http://localhost:3006/prompts/08-coffee-roastery/mockups/{page}.html`
