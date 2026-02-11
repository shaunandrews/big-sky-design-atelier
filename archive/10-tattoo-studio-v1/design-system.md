# Tattoo Studio: Swiss International × Psychedelia — Design System Brief

## Concept

A tattoo studio website where Müller-Brockmann's mathematical grid precision collides with lysergic psychedelic color. The site is built on a white canvas with black grid lines — pure Swiss International Typographic Style — but the fills, gradients, and hover states erupt with vibrating complementary colors, optical illusions, and swirling gradients. The tension between absolute order and hallucinogenic chaos IS the design. Don't blend them. COLLIDE them.

**Mood:** Clinical precision holding back a psychedelic explosion — a lab coat with tie-dye underneath
**Brand name:** CHROMATIC INK

---

## Palette

White-dominant. The Swiss framework is black on white. Psychedelic color enters through gradient fills, accent zones, and interaction states — not through the background.

```css
:root {
  /* Backgrounds */
  --white:          #ffffff;    /* Primary background */
  --off-white:      #f7f7f7;   /* Alternate sections */
  --cream:          #f2f0ec;   /* Card backgrounds (resting state) */

  /* Text & Structure */
  --black:          #0a0a0a;   /* Primary text, grid lines */
  --dark-gray:      #2a2a2a;   /* Secondary text */
  --mid-gray:       #7a7a7a;   /* Metadata, captions */
  --light-gray:     #d0d0d0;   /* Subtle borders */
  --grid-line:      #0a0a0a;   /* Visible grid lines — 1px solid */

  /* Psychedelic Accent Pairs (vibrating complementaries) */
  --magenta:        #ff00ff;   /* Pair 1: magenta/cyan */
  --cyan:           #00ffff;
  --hot-pink:       #ff1493;   /* Pair 2: hot pink/electric green */
  --electric-green: #39ff14;
  --orange:         #ff6600;   /* Pair 3: orange/violet */
  --violet:         #8b00ff;
  --acid-yellow:    #ccff00;   /* Pair 4: acid yellow/deep blue */
  --deep-blue:      #0000ff;

  /* Gradient Presets */
  --gradient-psychedelic-1: linear-gradient(135deg, #ff00ff, #00ffff, #39ff14, #ff1493);
  --gradient-psychedelic-2: linear-gradient(270deg, #ff6600, #8b00ff, #00ffff, #ff00ff);
  --gradient-psychedelic-3: linear-gradient(45deg, #ccff00, #0000ff, #ff00ff, #ff6600);
  --gradient-radial:        radial-gradient(circle, #ff00ff, #00ffff, #39ff14, #0000ff);
  --gradient-conic:         conic-gradient(from 0deg, #ff00ff, #00ffff, #39ff14, #ff6600, #8b00ff, #ff00ff);
}
```

**Rules:**
- Default state: black text on white. Pure Swiss.
- Psychedelic gradients appear ONLY in: hero fills, card hover states, grid-line fills on hover, button backgrounds, section divider decorations, and display type gradient fills.
- Never use psychedelic colors as flat fills — always as gradients with 3+ stops.
- Grid lines are always visible as 1px solid black in default state; on hover/interaction, they can shift to gradient-filled (use `border-image`).

---

## Typography

**Google Fonts to load:**
```html
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&family=Space+Mono:ital,wght@0,400;0,700;1,400&display=swap" rel="stylesheet">
```

| Role | Font | Weight | Style |
|------|------|--------|-------|
| **Display / H1** | Inter | 900 (Black) | ALL-CAPS, letter-spacing: 0.04em, line-height: 0.95. Can use `background-clip: text` with psychedelic gradients for hero headlines. |
| **H2 / Section titles** | Inter | 700 (Bold) | ALL-CAPS, letter-spacing: 0.08em, font-size: 1.5rem. Black text, underlined with gradient border-bottom on hover. |
| **H3 / Card titles** | Inter | 600 (Semibold) | Title case, letter-spacing: 0.02em. Black text. |
| **Body text** | Inter | 400 (Regular) | 16px/1.65, color: var(--dark-gray). Max line width: 65ch. |
| **Technical / metadata** | Space Mono | 400 | 13px, color: var(--mid-gray). Used for: prices, dates, categories, form labels, navigation metadata. ALL-CAPS, letter-spacing: 0.1em. |
| **Navigation** | Inter | 500 (Medium) | 14px, ALL-CAPS, letter-spacing: 0.12em. Black text. Hover: gradient text fill via `background-clip: text`. |
| **Buttons / CTAs** | Inter | 700 (Bold) | 14px, ALL-CAPS, letter-spacing: 0.1em. |

**Gradient text technique (use for display type and hover states):**
```css
.gradient-text {
  background: var(--gradient-psychedelic-1);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}
```

---

## Grid & Layout

- **Max content width:** 1440px, centered with `margin: 0 auto`
- **Base unit:** 8px (all spacing in multiples of 8)
- **Section padding:** 80px vertical minimum (10 base units)
- **Column grid:** 12 columns, 24px gutter
- **Visible grid:** The grid is a DESIGN ELEMENT. Render visible grid lines using CSS.
- **Grid line style:** 1px solid var(--grid-line). Lines visible at column edges.

**Visible grid overlay (decorative, behind content):**
```css
.grid-visible {
  background-image:
    repeating-linear-gradient(
      90deg,
      transparent,
      transparent calc(100% / 12 - 1px),
      var(--grid-line) calc(100% / 12 - 1px),
      var(--grid-line) calc(100% / 12)
    );
  background-size: 100% 100%;
}
```

**Grid proportions (Müller-Brockmann inspired):**
- Hero: spans full 12 columns
- Content blocks: 8 columns main + 4 columns sidebar, or 6+6 split
- Cards: 4 columns each (3-up grid) or 3 columns each (4-up grid)
- Artist grid: 3 columns (4-up), strict equal sizing
- Flash grid: 4 columns (3-up) or 6 columns (2-up)

---

## Pattern System (CSS)

### 1. Moiré Grid
```css
.pattern-moire {
  background:
    repeating-linear-gradient(
      0deg,
      transparent 0px,
      transparent 3px,
      rgba(255, 0, 255, 0.3) 3px,
      rgba(255, 0, 255, 0.3) 4px
    ),
    repeating-linear-gradient(
      87deg,
      transparent 0px,
      transparent 3px,
      rgba(0, 255, 255, 0.3) 3px,
      rgba(0, 255, 255, 0.3) 4px
    );
}
```
**Use for:** Hero background accents, section dividers, hover overlays on cards

### 2. Concentric Rings (Op Art)
```css
.pattern-rings {
  background: repeating-radial-gradient(
    circle at center,
    #ff00ff 0px,
    #ff00ff 2px,
    #00ffff 2px,
    #00ffff 4px,
    #39ff14 4px,
    #39ff14 6px,
    transparent 6px,
    transparent 12px
  );
}
```
**Use for:** Card hover backgrounds, decorative elements in empty grid cells

### 3. Vibrating Stripes
```css
.pattern-vibrate {
  background: repeating-linear-gradient(
    45deg,
    #ff1493 0px,
    #ff1493 4px,
    #39ff14 4px,
    #39ff14 8px
  );
}
```
**Use for:** Button hover fills, active states, small accent decorations. The complementary colors at equal width create perceptual vibration.

### 4. Swiss Grid Lines (Decorative)
```css
.pattern-swiss-grid {
  background-image:
    linear-gradient(var(--grid-line) 1px, transparent 1px),
    linear-gradient(90deg, var(--grid-line) 1px, transparent 1px);
  background-size: 80px 80px;
}
```
**Use for:** Page backgrounds (very subtle), empty sections, behind hero content. The mathematical regularity of the grid is the Swiss half of the equation.

### 5. Conic Gradient Burst
```css
.pattern-conic-burst {
  background: conic-gradient(
    from 0deg at 50% 50%,
    #ff00ff, #00ffff, #39ff14, #ff6600, #8b00ff, #ccff00, #0000ff, #ff00ff
  );
  opacity: 0.15;
}
```
**Use for:** Hero section background (low opacity), decorative fills for large empty grid areas. Full opacity on hover for explosive reveals.

---

## Component Vocabulary

### Navigation
- **Position:** Fixed top, full width
- **Background:** var(--white) with 1px solid var(--grid-line) bottom border
- **Layout:** Logo flush left (CHROMATIC INK in Inter Black, ALL-CAPS), nav links flush right
- **Typography:** Inter Medium, 14px, ALL-CAPS, letter-spacing: 0.12em, color: var(--black)
- **Hover:** Text fills with `var(--gradient-psychedelic-1)` via `background-clip: text` — instant transition from Swiss to psychedelic
- **Active state:** Underline with 2px gradient border-bottom
- **Height:** 72px (9 base units)

### Hero Section
- **Background:** White with visible Swiss grid overlay (`.pattern-swiss-grid` at 0.06 opacity)
- **Psychedelic zone:** One or more grid cells filled with conic/radial gradient at low opacity, bleeding to edges
- **Typography:** Inter Black, 6-8rem, ALL-CAPS, tight leading (0.95). Use gradient text fill for the main headline
- **Subtitle:** Space Mono, 13px, ALL-CAPS, letter-spacing: 0.15em, var(--mid-gray)
- **CTA:** Primary button (see below)
- **Section height:** 100vh minimum, content vertically centered
- **Grid:** Visible 12-column grid lines behind all content

### Cards (Artist / Flash / Portfolio)
- **Background:** var(--white)
- **Border:** 1px solid var(--grid-line)
- **Padding:** 0 (image bleeds to edges), 24px text area
- **Title:** Inter Semibold, 18px
- **Metadata:** Space Mono, 12px, var(--mid-gray), ALL-CAPS
- **Hover state:** Border transitions to gradient via `border-image: var(--gradient-psychedelic-1) 1`. Background gains subtle moiré pattern overlay at 0.08 opacity. Title text shifts to gradient fill. Transition: 0.3s ease.
- **Image area:** Fixed aspect ratio (4:3 for portfolio, 1:1 for artists)

### Buttons
- **Primary:** Background: var(--black). Text: var(--white), Inter Bold 14px, ALL-CAPS, letter-spacing: 0.1em. Padding: 16px 32px. Border: none. Hover: background shifts to `var(--gradient-psychedelic-1)`, text stays white, transform: translateY(-2px).
- **Secondary:** Background: transparent. Text: var(--black). Border: 1px solid var(--black). Hover: border becomes gradient via `border-image`, text becomes gradient fill.
- **Transition:** All 0.3s cubic-bezier(0.4, 0, 0.2, 1)

### Section Dividers
- **Default:** 1px solid var(--grid-line), full width
- **Decorative variant:** A band (4-8px tall) filled with `var(--gradient-psychedelic-1)`, spanning full width. Used between major sections. Contained within the grid — precisely placed, wild color.

### Footer
- **Background:** var(--black)
- **Text:** var(--white) for headings, rgba(255,255,255,0.5) for body
- **Typography:** Inter for headings, Space Mono for details
- **Layout:** 4-column grid matching main grid. Studio name, nav links, contact info, hours.
- **Accent:** Thin gradient line (2px) along the top edge: `border-top: 2px solid; border-image: var(--gradient-psychedelic-1) 1`
- **The footer is the one section that inverts to dark** — creating a visual "grounding" after the white psychedelic tension above.

---

## Provocative Design Moves

1. **Visible grid as decoration:** The 12-column grid lines are rendered on-screen at all times (very low opacity). They're not hidden infrastructure — they're the Swiss design statement itself. On hover near grid lines, they flash with gradient color.

2. **Gradient text headlines:** Hero H1s use `background-clip: text` with multi-stop psychedelic gradients. The letterforms are Swiss-perfect Inter Black ALL-CAPS — but the fill is pure acid trip.

3. **Clinical-to-chaos hover transitions:** Every card and interactive element starts in pure Swiss mode (black, white, grid). On hover, it erupts: moiré patterns appear, borders become gradient, text fills shift. The user's cursor is the trigger for the psychedelic break.

4. **Moiré interference patterns:** Overlapping fine-line grids at slightly different angles create authentic optical moiré effects using pure CSS. These appear as backgrounds in specific sections, creating genuine perceptual vibration.

5. **Mathematical gradient containment:** All psychedelic gradients are contained within perfectly Swiss grid cells. The chaos never breaks the grid. A conic gradient explosion might fill one cell while its neighbors remain pure white. The grid is the cage; the color is the beast.

6. **Vibrating color accent pairs:** Buttons, links, and small accents use complementary pairs (magenta/cyan, pink/green) at equal saturation — creating authentic optical vibration that makes the screen seem to shimmer.

7. **Section rhythm via Swiss proportions:** Sections follow Müller-Brockmann's mathematical ratios (1:1, 2:3, 3:5). The vertical rhythm is as precise as the horizontal grid. Even the psychedelic chaos respects the vertical mathematics.

---

## Page Assignments

### Page 1: Home
- Grid-locked hero with Inter Black headline using gradient text fill, visible grid overlay behind
- Studio philosophy as a typographic manifesto block (left-aligned, Swiss style, 8-column width)
- Featured artist spotlight: 1 large card (6 columns) + text block (4 columns), bordered by visible grid
- Booking CTA: Primary button in a centered, grid-aligned band
- Section dividers use the gradient band pattern
- **Design note:** This page establishes the Swiss×Psychedelic collision immediately. The hero is the strongest statement.

### Page 2: Artists
- Header: page title in Inter Bold ALL-CAPS, left-aligned with grid
- Artist grid: 3 columns (4-up), strict equal sizing, 1:1 aspect ratio portrait areas
- Each card: Portrait area (CSS gradient placeholder), name (Inter Semibold), specialty (Space Mono), brief description
- Hover: Card border goes gradient, portrait overlay gains moiré pattern, name text shifts to gradient fill
- **Design note:** Clinical Swiss grid presentation — like specimen cards in a museum. The hover states reveal the psychedelic soul underneath.

### Page 3: Portfolio
- Category filter bar at top: style categories (blackwork, color realism, geometric, traditional) as pill buttons
- Gallery: 3-column rigid grid of portfolio thumbnails (4:3 ratio)
- Each item: image area with CSS gradient placeholder, title, artist attribution (Space Mono)
- Hover: Image area gains conic gradient overlay, card lifts slightly (translateY), border goes gradient
- **Design note:** The rigidity of the grid is paramount. Images are organized with Swiss precision, but hover interactions let the psychedelic energy bleed through.

### Page 4: Flash
- Flash designs displayed as specimens in a collector's grid (4-up, equal cells)
- Each flash card: design area (square), title, price (Space Mono, prominent), availability status
- Pricing tiers section: 3-column comparison layout with gradient accent headers
- Walk-in availability: status banner at top with Space Mono text
- **Design note:** Think museum specimen display — numbered, catalogued, precisely placed. But the designs themselves (represented by gradient placeholders) burst with color.

### Page 5: Booking
- Two-column layout: form (8 columns) + info sidebar (4 columns)
- Form fields: minimal Swiss styling — 1px bottom border only, no boxes. Focus state: border becomes gradient
- Consultation request fields: name, email, phone, artist preference (select), style, placement, size, description (textarea)
- Deposit info block: Space Mono, structured data, clear pricing
- Preparation guidelines: numbered list, Inter Regular
- **Design note:** The most "Swiss" page — functional, clear, clinical. Psychedelic color appears only in focus states and the CTA button. The grid is very visible here.

### Page 6: Aftercare
- Single-column reading layout (8 columns centered)
- Healing timeline: numbered stages with Space Mono headers and Inter body text
- Product recommendations: cards in a 3-up grid with product name, description
- Touch-up policy: bordered callout box
- **Design note:** Clinical, instructional, almost medical in its Swiss precision. Minimal psychedelic — perhaps just gradient section dividers and a gradient-text page title.

### Page 7: Contact
- Two-column: info (6 columns) + map placeholder (6 columns)
- Location details: address, hours (table-style with Space Mono), phone, email
- Policies: age policy, walk-in vs appointment, parking info — structured with clear headings
- Map area: filled with conic gradient pattern as placeholder (no external images)
- **Design note:** Functional Swiss layout. The map placeholder gradient is the one psychedelic moment — a burst of color representing the studio's location as an energy center.

---

## Technical Rules

- Self-contained HTML files with embedded `<style>` blocks
- Google Fonts CDN: Inter (300–900) + Space Mono (400, 700, 400 italic)
- CSS custom properties for all colors, gradients, and spacing
- CSS-only interactions: `:hover`, `:focus`, `:focus-within`, CSS transitions (0.3s default)
- No JavaScript
- No external images — all visuals via CSS gradients, patterns, `repeating-linear-gradient`, `conic-gradient`, `radial-gradient`, and inline SVG
- Desktop-first at 1440px, responsive breakpoints at 1024px and 768px
- Each page is a standalone HTML file, viewable independently
- Visible grid lines use `background-image` with `repeating-linear-gradient`, not actual grid borders
- All gradient patterns use standard CSS (no vendor-specific except `-webkit-background-clip: text`)
