# Hair Salon — Design System Brief

## Concept

A brutalist hair salon website that hits you in the face. Raw, unpolished energy — like a zine printed on a photocopier at 3am. Heavy black and white contrast with electric blue as the single accent color. Intentionally asymmetric layouts, overlapping elements, and aggressive typography that breaks the grid. This isn't a salon that does blowouts for brunch — this is a salon that does art.

**Mood:** A punk show flyer meets a Swiss design school dropout. Controlled chaos. The confidence to be ugly on purpose and have it be beautiful.

**Brand name:** CHOP SHOP

---

## Palette

```css
:root {
  /* Core */
  --white:       #ffffff;    /* Background — stark, clinical */
  --black:       #000000;    /* TRUE black — no softening */
  --off-white:   #f0f0f0;   /* Alternate sections */

  /* The Accent */
  --electric:    #0055ff;    /* Electric blue — THE color. Bold, unapologetic */
  --electric-dim: #0044cc;   /* Hover state */
  --electric-bright: #3377ff; /* Active/highlight */

  /* Grays */
  --dark-gray:   #222222;    /* Secondary text */
  --mid-gray:    #666666;    /* Tertiary text */
  --light-gray:  #cccccc;    /* Borders when needed */
}
```

**Rule:** This is a BLACK and WHITE site with ELECTRIC BLUE as the only color. No gradients, no soft colors, no warmth. The blue is used for: key headings, CTAs, hover states, and accent elements. Everything else is black on white or white on black. The contrast should be almost uncomfortable.

---

## Typography

**Google Fonts to load:**
```html
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;700&family=Space+Mono:wght@400;700&family=Inter:wght@400;700;900&display=swap" rel="stylesheet">
```

| Role | Font | Weight | Style |
|------|------|--------|-------|
| **Display / H1** | Space Grotesk | 700 | UPPERCASE, letter-spacing: -0.03em (TIGHT), black or electric, MASSIVE (72-120px) |
| **H2 / Section titles** | Space Grotesk | 700 | UPPERCASE, tight tracking, 36-48px |
| **H3 / Card titles** | Space Grotesk | 500 | Mixed case, 24px |
| **Body text** | Inter | 400 | 16px/1.6, black |
| **Metadata / details** | Space Mono | 400 | Monospace for prices, times, technical info, 13px |
| **Navigation** | Space Grotesk | 700 | UPPERCASE, 14px, letter-spacing: 0.05em |
| **Buttons / CTAs** | Space Grotesk | 700 | UPPERCASE, 14px |

**Typography philosophy:** Type is the primary design element. Headings should be MASSIVE — filling the viewport width, sometimes overflowing. Negative letter-spacing makes it feel compressed and urgent. Mix sizes aggressively: 120px heading next to 13px monospace. The scale contrast IS the design.

---

## Grid & Layout

- **Max content width:** None. Full-bleed. Edge to edge.
- **Base unit:** 8px, but intentionally broken
- **Section padding:** Variable — some sections cramped (24px), others spacious (80px). Inconsistency is deliberate.
- **Column grid:** Deliberately irregular. 2 columns where you'd expect 3. Full-width where you'd expect columns. Off-center content.
- **OVERLAP IS ENCOURAGED** — Elements should bleed into adjacent sections. Text over text. Sections colliding.
- **Rotation** — Some elements rotated 1-3 degrees. Not enough to be illegible, enough to feel wrong.

---

## Pattern System (CSS)

### 1. Black Block
```css
.block-black {
  background: var(--black);
  color: var(--white);
  padding: 40px;
}
```
**Use for:** Alternating sections. Entire blocks flip to white-on-black. No gradual transition — hard cut.

### 2. Border Brutalism
```css
.border-brutal {
  border: 4px solid var(--black);
}
```
**Use for:** Cards, containers, images. THICK borders. 4px minimum. No rounded corners ever. Everything is sharp rectangles.

### 3. Overlap / Negative Margin
```css
.overlap-up {
  margin-top: -60px;
  position: relative;
  z-index: 2;
}
```
**Use for:** Making elements crash into each other. Cards overlapping sections. Headings bleeding into the section above.

### 4. Strikethrough / Redline
```css
.redline {
  text-decoration: line-through;
  text-decoration-color: var(--electric);
  text-decoration-thickness: 3px;
}
```
**Use for:** Crossed-out old prices, provocative text treatments, editorial marks.

### 5. Ticker / Scrolling Text (CSS animation)
```css
.ticker {
  overflow: hidden;
  white-space: nowrap;
}
.ticker-inner {
  display: inline-block;
  animation: scroll-left 20s linear infinite;
}
@keyframes scroll-left {
  0% { transform: translateX(0); }
  100% { transform: translateX(-50%); }
}
```
**Use for:** Horizontal scrolling text strip — repeating brand name or tagline. Punk energy.

---

## Component Vocabulary

### Navigation
- Full width, NO fixed position (scrolls with page)
- Black background, white text
- Brand name "CHOP SHOP" left in Space Grotesk 700, massive (28px+)
- Links right in Space Grotesk 700 uppercase
- Hover: text turns electric blue
- Border-bottom: 4px solid black
- Optional: "BOOK NOW" button in electric blue bg, black text, positioned overlapping the nav

### Hero Section
- Full viewport or larger
- MASSIVE typography — "CHOP SHOP" or a tagline spanning the full viewport width
- Text so large it clips or overflows
- Single accent element in electric blue
- Black and white, high contrast
- Possible: stacked text with slight overlap between lines
- The hero IS the typography — no illustrations, no images

### Service / Stylist Cards
- White or black background — alternate
- 4px black border (brutal)
- Name in Space Grotesk 700, large
- Details in Space Mono 400
- Hard corners, no radius, no shadow
- Hover: background flips (white→black or black→white), electric blue border
- Cards can be different sizes — intentional irregularity

### Buttons
- **Primary:** Electric blue bg, black text, Space Grotesk 700 uppercase, no radius
- **Secondary:** Black bg, white text, 4px black border
- **Hover:** Invert. Primary goes to black bg + electric text. Secondary goes to white bg + black text.
- **All:** THICK padding (16px 40px), square corners, no transitions (instant state change)

### Section Dividers
- NONE traditionally. Sections slam into each other.
- OR: A full-width ticker strip with repeating text
- OR: A 4px solid black line
- OR: Color flip (white section → black section, hard cut)

### Footer
- Black background, white text
- Minimal info: address, hours, phone, Instagram handle
- Space Mono for everything
- Electric blue links
- Maybe a final CHOP SHOP in massive type, rotated -2 degrees, overflowing

---

## Provocative Design Moves

1. **Viewport-spanning typography** — Headings that are literally too big. 120px+. Clipping off the edges. The text doesn't fit and that's the point.
2. **Hard color flips** — White section → black section with zero transition. No gentle fade. BAM.
3. **Overlapping elements** — The booking CTA overlaps the hero. Cards overlap section boundaries. Nothing stays in its lane.
4. **Ticker strip** — A horizontal scrolling text band with repeating "CHOP SHOP • CUT • COLOR • STYLE •" in Space Grotesk, creating a punk/industrial rhythm.
5. **Rotation on hover or static** — Some elements sit at -2 to 3 degrees. Cards, images, text blocks. Just enough to feel unhinged.
6. **Monospace for prices** — All pricing in Space Mono, creating a receipt/invoice aesthetic. Brutally functional.
7. **Intentional size irregularity** — Not all cards the same size. Not all sections the same padding. The asymmetry is designed, not random.
8. **BOOK NOW as a persistent disruption** — A booking button that appears in unexpected places, overlapping content, impossible to ignore.

---

## Page Assignments

### Page 1: Home
The statement. Massive typography hero. Ticker strip. Featured styles/work. Booking CTA that won't be ignored. Hard black/white section flips.

### Page 2: Services
All services: cuts, color, styling, treatments. Pricing in Space Mono. Organized in an intentionally irregular grid. Time estimates alongside prices.

### Page 3: Portfolio / Work
Before/after gallery concept. Grid of work with brutal borders. Style lookbook energy. Could use colored overlay blocks.

### Page 4: Stylists
Team profiles. Each stylist gets a card with their name massive, specialties in mono, a brief personal style statement. Cards alternate black/white.

### Page 5: Booking
Appointment scheduling UI. Stylist selection. Service selection. Date/time. All in brutal form styling — thick borders, hard corners, electric blue submit.

### Page 6: Shop
Retail products. Grid of products with thick borders, monospace prices, brief descriptions. Add-to-cart in electric blue.

### Page 7: Contact
Location, hours, parking, phone/text. Map placeholder (brutalist — just a thick-bordered box with an X marking the spot). Instagram handle prominent.

---

## Technical Rules

- Self-contained HTML files with embedded `<style>` blocks
- Google Fonts via CDN (Space Grotesk, Space Mono, Inter)
- CSS-only interactions (hover, focus) — CSS animations OK for ticker
- No external images — CSS, SVG, and pure typography
- Desktop-first with responsive breakpoints
- **Nothing rounded. Nothing soft. Nothing gentle.**
