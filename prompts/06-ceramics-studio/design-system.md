# Handmade Ceramics Studio — Design System Brief

## Concept

A ceramics shop where Japanese mingei (folk craft) philosophy meets contemporary gallery presentation. Each piece is functional pottery elevated to art object. The site should feel like walking into a quiet, sunlit studio — warm wood, clay dust in the air, shelves of beautiful imperfect forms. Wabi-sabi is the governing aesthetic: celebrate irregularity, honor materials, find beauty in restraint.

**Mood:** A quiet gallery in a converted Japanese farmhouse — warm, textural, unhurried
**Brand name:** EARTH & KILN

---

## Palette

```css
:root {
  /* Backgrounds */
  --white:        #FEFDFB;   /* Primary background — warm white, not clinical */
  --off-white:    #F6F3ED;   /* Alternate sections — like unbleached paper */
  --cream:        #EDE8DF;   /* Card backgrounds — warm parchment */

  /* Text */
  --black:        #2C2825;   /* Primary text — warm charcoal, not pure black */
  --dark-gray:    #4A4540;   /* Secondary text */
  --mid-gray:     #8A8478;   /* Muted text, metadata, captions */
  --light-gray:   #D4CFC6;   /* Borders, dividers */

  /* Earth tones */
  --clay:         #B8845A;   /* Warm terracotta clay */
  --clay-light:   #D4A574;   /* Light clay / highlight */
  --stone:        #9B9488;   /* Cool stone gray */
  --ash:          #C8C2B8;   /* Kiln ash — warm light gray */
  --earth:        #6B5D4F;   /* Deep earth brown */

  /* Accent */
  --cobalt:       #2B4B8C;   /* Cobalt blue glaze — primary accent */
  --cobalt-light: #4A6BA8;   /* Lighter cobalt for hover */
  --cobalt-deep:  #1A3366;   /* Deep cobalt for active */

  /* Special */
  --gold:         #C4A46C;   /* Kintsugi gold — for special accents */
  --kiln-warm:    #E8B87A;   /* Kiln fire warm end */
  --kiln-cool:    #A8978A;   /* Kiln fire cool end */
}
```

**Rule:** Cobalt blue is used sparingly — like a glaze accent on pottery. Buttons, active states, key links. Never as background fill. The gold is even rarer — only for special decorative lines (kintsugi accents) and premium badges.

---

## Typography

**Google Fonts to load:**
```html
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,400&family=DM+Sans:ital,wght@0,400;0,500;0,700;1,400&display=swap" rel="stylesheet">
```

| Role | Font | Weight | Style |
|------|------|--------|-------|
| **Display / H1** | Cormorant Garamond | 300 | Lowercase or mixed case, letter-spacing: 0.04em, color: --black |
| **H2 / Section titles** | Cormorant Garamond | 400 | ALL-CAPS, letter-spacing: 0.15em, color: --dark-gray |
| **H3 / Card titles** | DM Sans | 500 | Normal case, color: --black |
| **Body text** | DM Sans | 400 | 16px/1.7, color: --dark-gray |
| **Technical details** | DM Sans | 400 | 13px, color: --mid-gray, uppercase letter-spacing: 0.08em |
| **Navigation** | DM Sans | 500 | 14px, ALL-CAPS, letter-spacing: 0.12em |
| **Buttons / CTAs** | DM Sans | 700 | 13px, ALL-CAPS, letter-spacing: 0.1em |

---

## Grid & Layout

- **Max content width:** 1200px, centered
- **Base unit:** 8px (all spacing in multiples of 8)
- **Section padding:** 80px vertical minimum, 120px for major sections
- **Column grid:** 12 columns, 32px gutter
- **Layout notes:** Embrace asymmetry. Product grids can be uneven (2+1, 1+2). Sections should breathe — generous whitespace is the wabi-sabi philosophy made digital. Some elements should intentionally break the grid by 20-40px to feel organic.

---

## Pattern System (CSS)

### 1. Kiln Fire Gradient
```css
.kiln-gradient {
  background: linear-gradient(135deg, #E8B87A 0%, #D4A574 25%, #B8A08A 50%, #A8978A 75%, #9B9488 100%);
}
.kiln-gradient-subtle {
  background: linear-gradient(180deg, #FEFDFB 0%, #F6F0E6 50%, #EDE5D8 100%);
}
```
**Use for:** Hero section backgrounds, section transitions, card accent strips

### 2. Clay Texture (CSS Noise)
```css
.clay-texture {
  background-color: #F6F3ED;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.03'/%3E%3C/svg%3E");
}
```
**Use for:** Section backgrounds that need subtle texture, card surfaces

### 3. Kintsugi Line
```css
.kintsugi-line {
  height: 1px;
  background: linear-gradient(90deg, transparent 0%, #C4A46C 20%, #C4A46C 80%, transparent 100%);
  margin: 48px auto;
  max-width: 200px;
}
.kintsugi-line-broken {
  height: 1px;
  background: linear-gradient(90deg, transparent 0%, #C4A46C 15%, transparent 30%, #C4A46C 45%, transparent 55%, #C4A46C 70%, transparent 85%, #C4A46C 95%, transparent 100%);
  margin: 48px auto;
  max-width: 300px;
}
```
**Use for:** Section dividers, decorative breaks between content blocks

### 4. Organic Border
```css
.organic-border {
  border: 1px solid var(--light-gray);
  border-radius: 2px 8px 2px 6px; /* intentionally irregular */
}
.organic-border-heavy {
  border: 2px solid var(--ash);
  border-radius: 4px 12px 2px 8px;
}
```
**Use for:** Cards, image frames, product containers — the slight irregularity evokes handmade

### 5. Wabi-Sabi Divider
```css
.wabi-divider {
  width: 60px;
  height: 2px;
  background: var(--clay);
  margin: 40px 0;
  transform: rotate(-1deg);
}
```
**Use for:** Between text sections, after headings — the slight rotation breaks digital perfection

---

## Component Vocabulary

### Navigation
Background: transparent over hero, --white when scrolled (CSS only: use position sticky). Text: --dark-gray in DM Sans 500, ALL-CAPS, letter-spacing: 0.12em. Logo "EARTH & KILN" in Cormorant Garamond 400, letter-spacing: 0.2em. Hover: --cobalt text color. Active: --cobalt with a 2px bottom border. Right side: minimal icons or text for Cart/Search.

### Hero Section
Full-width, generous height (min 600px). Background: --off-white or kiln-gradient-subtle. Large Cormorant Garamond headline (clamp(2.5rem, 5vw, 4.5rem)). Centered or left-aligned with asymmetric spacing. A wabi-sabi-inspired tagline in italic. Single CTA button below. Optional decorative kintsugi line.

### Cards (Product)
Background: --cream. Organic-border treatment. Top portion: solid color block representing the "product image" area (use earth tones, vary per card). Bottom: padding 24px, card title in DM Sans 500, price in --mid-gray, type label in uppercase small text. Hover: border darkens to --stone, slight translateY(-2px) lift. Aspect ratio of image area: roughly 4:5 (portrait, like pottery).

### Buttons
- **Primary:** Background --cobalt, text --white, padding 14px 32px, border-radius: 2px 6px 2px 4px (organic), ALL-CAPS DM Sans 700 13px, letter-spacing 0.1em
- **Secondary:** Background transparent, border 1.5px solid --cobalt, text --cobalt, same padding/radius
- **Hover:** Primary darkens to --cobalt-deep, secondary fills with --cobalt at 10% opacity
- **Ghost:** No border, text --dark-gray, underline on hover

### Section Dividers
Alternate between kintsugi-line, kintsugi-line-broken, and wabi-divider. Never use the same divider twice in a row. Some sections transition with a kiln-gradient-subtle background shift instead of an explicit divider.

### Footer
Background: --black (warm charcoal). Text: --ash for primary, --mid-gray for secondary. Kintsugi gold line as top border. Three columns: brand story snippet, navigation links, contact info. Cormorant Garamond for the brand name, DM Sans for everything else.

---

## Provocative Design Moves

1. **Organic border-radius** — No element has uniform border-radius. Every border-radius is intentionally irregular (e.g., 2px 8px 2px 6px) to evoke hand-thrown pottery. This is the #1 signature detail.

2. **Slightly rotated dividers** — Decorative lines have a subtle transform: rotate(-1deg) or rotate(0.5deg). Breaks the digital grid, whispers "handmade."

3. **Asymmetric grid breaks** — In product grids, one card per row is slightly larger or offset. Feature sections use 7/5 column splits instead of 6/6. Hero text sits at ~40% not dead center.

4. **Kintsugi gold accents** — Thin gold lines appear at "breaks" in the layout — between sections, at the edge of cards, as underlines on special elements. Like golden repair on broken pottery.

5. **Kiln gradient transitions** — Section backgrounds slowly shift from warm to cool (clay to stone tones), mimicking the temperature gradient inside a kiln. Never abrupt, always a long fade.

6. **Breath spacing** — Sections have 120px+ padding. The site should feel like it's breathing. Cramped layouts violate wabi-sabi. Empty space IS the design.

7. **Imperfect typography mixing** — Headlines in light-weight Cormorant (delicate, gallery-like) next to sturdy DM Sans body text. The contrast between refined and functional mirrors the mingei philosophy of "beauty in the everyday."

---

## Page Assignments

### Page 1: Home (home.html)
Hero with studio philosophy quote, featured collection (6 products in asymmetric grid), maker introduction section with bio, next kiln opening announcement with date, shop access CTA. The hero should use kiln-gradient-subtle background.

### Page 2: Shop All Ceramics (shop.html)
Filter bar (type, glaze color, size, dishwasher/microwave safe) using pill-shaped toggles. Product grid (12+ items) in 3-column layout with one featured large card. Gallery-style presentation with generous spacing.

### Page 3: Tableware (tableware.html)
Category hero, subcategory navigation (plates, bowls, cups, serving), product grid, "Complete Your Setting" section showing mix-and-match combinations, care instructions.

### Page 4: Vessels & Vases (vessels.html)
Tall hero emphasizing vertical forms, size comparison visual, product grid with "suggested use" tags, styling inspiration section.

### Page 5: Planters (planters.html)
Product grid with drainage/sealed badges, size options, "Plant Pairing Guide" section matching planter styles to plant types, care notes.

### Page 6: Home Objects (home-objects.html)
Gallery-wall layout (masonry-ish), mix of wall-mounted and freestanding pieces, "Art in the everyday" philosophy section, custom commission callout.

### Page 7: About the Maker (about.html)
Full bio with training journey (Japan apprenticeship narrative), philosophy section with mingei principles, studio photos (CSS representations), influences list, location info.

### Page 8: Contact (contact.html)
Studio location with hours, refund/exchange policy, delivery information (local and shipping), contact form area, FAQ section.

---

## Technical Rules

- Self-contained HTML files with embedded `<style>` blocks
- Link to shared Google Fonts via CDN (Cormorant Garamond + DM Sans)
- No JavaScript required (CSS-only interactions: hover, focus)
- No external images — use CSS patterns, gradients, colored blocks, and inline SVG for all visual elements
- Desktop-first with responsive breakpoints at 768px and 480px
- Each file viewable standalone
- Use CSS custom properties throughout for palette consistency
