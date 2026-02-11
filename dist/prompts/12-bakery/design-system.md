# Bakery / Pâtisserie — Design System Brief

## Concept

A bakery website that channels Mexican muralism's monumental scale and folk art's handcrafted warmth. Rivera's social realism reimagined for bread-making — bakers as heroic figures, ingredients as cultural artifacts, the oven as communal hearth. Every page feels hand-painted, warm, and communal — like walking into a panadería where the walls tell stories and the bread is art.

**Mood:** Warm, monumental, celebratory, handcrafted — like a mural on a sun-baked wall
**Brand name:** LA MASA SAGRADA

---

## Palette

The palette is WARM and SATURATED — this is not a minimal design. Cream/warm white backgrounds with bold terracotta, cobalt, and marigold as primary accents. Think sun-baked adobe, cobalt Talavera, and cempasúchil marigolds.

```css
:root {
  /* Backgrounds */
  --cream:           #FDF6EC;   /* Primary background — warm parchment */
  --warm-white:      #FFF9F0;   /* Alternate sections */
  --adobe:           #F5E6D0;   /* Card backgrounds, warm panels */
  --tile-bg:         #E8DCC8;   /* Pattern section backgrounds */

  /* Text */
  --espresso:        #2C1810;   /* Primary text — deep warm brown */
  --dark-clay:       #4A3228;   /* Secondary text */
  --warm-gray:       #8B7D6B;   /* Muted text, metadata */
  --clay-border:     #C4A882;   /* Borders, dividers */

  /* Primary Accents */
  --terracotta:      #C44B28;   /* Primary accent — fired clay red */
  --terracotta-deep: #9E3A1E;   /* Hover/active state */
  --cobalt:          #1B4F8A;   /* Secondary accent — Talavera blue */
  --cobalt-deep:     #143D6B;   /* Hover/active state */
  --marigold:        #E8A917;   /* Tertiary accent — cempasúchil */
  --marigold-bright: #F5BD1F;   /* Highlight state */

  /* Supporting Colors */
  --sage:            #6B8E5A;   /* Fresh ingredients, herbs */
  --chile-red:       #D4342E;   /* Urgent/special items */
  --masa-gold:       #D4A043;   /* Warm metallic for decorative elements */
}
```

**Rule:** Terracotta for primary CTAs and hero elements. Cobalt for secondary actions and decorative tile patterns. Marigold for highlights, badges, and accents. All three appear in Talavera tile patterns. Background is always warm cream/white — never dark.

---

## Typography

**Google Fonts to load:**
```html
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;0,900;1,400&family=Libre+Baskerville:ital,wght@0,400;0,700;1,400&family=Source+Sans+3:wght@400;600;700&display=swap" rel="stylesheet">
```

| Role | Font | Weight | Style |
|------|------|--------|-------|
| **Display / H1** | Playfair Display | 900 (Black) | ALL-CAPS, letter-spacing: 0.06em, color: var(--espresso). Size: 4.5rem–6rem. Feels monumental, like painted signage. |
| **H2 / Section titles** | Playfair Display | 700 | Title case, letter-spacing: 0.03em, color: var(--espresso). Size: 2.5rem–3rem. Optional terracotta underline. |
| **H3 / Card titles** | Libre Baskerville | 700 | Title case, color: var(--dark-clay). Size: 1.4rem. Warm serif character. |
| **Body text** | Libre Baskerville | 400 | 1.1rem/1.75, color: var(--dark-clay). Readable, warm, bookish. |
| **Technical details** | Source Sans 3 | 400 | 0.85rem, color: var(--warm-gray). Prices, hours, metadata. ALL-CAPS letter-spacing: 0.08em. |
| **Navigation** | Source Sans 3 | 700 | ALL-CAPS, 0.85rem, letter-spacing: 0.14em, color: var(--espresso). |
| **Buttons / CTAs** | Source Sans 3 | 700 | ALL-CAPS, 0.9rem, letter-spacing: 0.12em. |

---

## Grid & Layout

- **Max content width:** 1200px, centered
- **Base unit:** 8px (all spacing in multiples of 8)
- **Section padding:** 96px vertical minimum (generous — mural-scale breathing room)
- **Column grid:** 12 columns, 32px gutter
- **Layout notes:** Mostly symmetrical with intentional asymmetric breaks for "hand-placed" feel. Full-bleed color/pattern sections alternate with contained content. Hero sections are MONUMENTAL — 80vh minimum.

---

## Pattern System (CSS)

### 1. Papel Picado Border
```css
.papel-picado-top {
  position: relative;
  padding-top: 32px;
}
.papel-picado-top::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 24px;
  background:
    linear-gradient(135deg, var(--cream) 33.33%, transparent 33.33%) 0 0,
    linear-gradient(225deg, var(--cream) 33.33%, transparent 33.33%) 0 0;
  background-size: 24px 24px;
  background-color: var(--terracotta);
}
.papel-picado-bottom {
  position: relative;
  padding-bottom: 32px;
}
.papel-picado-bottom::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  height: 24px;
  background:
    linear-gradient(315deg, var(--cream) 33.33%, transparent 33.33%) 0 0,
    linear-gradient(45deg, var(--cream) 33.33%, transparent 33.33%) 0 0;
  background-size: 24px 24px;
  background-color: var(--terracotta);
}
```
**Use for:** Section dividers, hero bottom edges, card top borders. Alternate colors: terracotta, cobalt, marigold.

### 2. Talavera Tile Pattern
```css
.talavera-bg {
  background-color: var(--tile-bg);
  background-image:
    radial-gradient(circle at 50% 50%, var(--cobalt) 2px, transparent 2px),
    radial-gradient(circle at 0% 0%, var(--terracotta) 2px, transparent 2px),
    radial-gradient(circle at 100% 0%, var(--terracotta) 2px, transparent 2px),
    radial-gradient(circle at 0% 100%, var(--terracotta) 2px, transparent 2px),
    radial-gradient(circle at 100% 100%, var(--terracotta) 2px, transparent 2px),
    linear-gradient(0deg, var(--clay-border) 1px, transparent 1px),
    linear-gradient(90deg, var(--clay-border) 1px, transparent 1px);
  background-size: 48px 48px;
}
```
**Use for:** Section backgrounds for featured items, wholesale page, special sections. Subtle enough to layer content on top.

### 3. Mural Stripe Band
```css
.mural-band {
  background: linear-gradient(
    to right,
    var(--terracotta) 0%,
    var(--terracotta) 25%,
    var(--cobalt) 25%,
    var(--cobalt) 50%,
    var(--marigold) 50%,
    var(--marigold) 75%,
    var(--sage) 75%,
    var(--sage) 100%
  );
  height: 8px;
}
```
**Use for:** Header underlines, footer top border, section accent bands. The four-color stripe references Rivera's murals and Talavera tile borders.

### 4. Woven Textile Border
```css
.textile-border {
  border: 3px solid var(--espresso);
  border-image: repeating-linear-gradient(
    90deg,
    var(--terracotta) 0px,
    var(--terracotta) 8px,
    var(--marigold) 8px,
    var(--marigold) 16px,
    var(--cobalt) 16px,
    var(--cobalt) 24px,
    var(--cream) 24px,
    var(--cream) 32px
  ) 3;
}
```
**Use for:** Card borders, image frames, blockquote borders. Evokes Oaxacan textile patterns.

### 5. Sun Medallion (CSS-only decorative)
```css
.sun-medallion {
  width: 120px;
  height: 120px;
  border-radius: 50%;
  background: var(--marigold);
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
}
.sun-medallion::before {
  content: '';
  position: absolute;
  inset: 8px;
  border-radius: 50%;
  border: 3px solid var(--espresso);
}
.sun-medallion::after {
  content: '';
  position: absolute;
  inset: 16px;
  border-radius: 50%;
  background: var(--terracotta);
}
```
**Use for:** Decorative accents at section intersections, price badges, category icons. Evokes folk art sun motifs.

---

## Component Vocabulary

### Navigation
- Background: var(--cream) with 1px var(--clay-border) bottom border
- Below border: 8px mural-band stripe (terracotta/cobalt/marigold/sage)
- Brand name "LA MASA SAGRADA" left-aligned in Playfair Display 700, var(--espresso)
- Nav links right-aligned in Source Sans 3 700, ALL-CAPS, letter-spacing 0.14em
- Hover: color transitions to var(--terracotta)
- Active page: var(--terracotta) color + 3px terracotta underline offset 6px
- Sticky on scroll

### Hero Section
- Full-width, min-height 80vh
- Background: var(--adobe) with subtle talavera-bg pattern at 0.15 opacity
- Large display text in Playfair Display 900, 5–6rem, var(--espresso)
- Subtitle in Libre Baskerville italic, 1.3rem
- Large CSS-only illustration zone: geometric shapes forming abstract baker/bread figures using terracotta, cobalt, marigold blocks (boxes, circles, triangles)
- CTA button: var(--terracotta) background, var(--cream) text, textile-border on hover
- Papel picado border at bottom edge

### Cards
- Background: var(--warm-white)
- Border: 2px solid var(--clay-border)
- Top accent: 6px solid terracotta (or cobalt/marigold rotating)
- Padding: 32px
- Title in Libre Baskerville 700
- Description in Libre Baskerville 400
- Price/metadata in Source Sans 3 ALL-CAPS
- Hover: border-color transitions to var(--espresso), slight translateY(-4px) with shadow
- Optional: papel picado top border instead of solid accent

### Buttons
- **Primary:** background var(--terracotta), color var(--cream), padding 16px 32px, border: none, letter-spacing 0.12em ALL-CAPS
- **Secondary:** background transparent, color var(--cobalt), border: 2px solid var(--cobalt), padding 14px 30px
- **Accent:** background var(--marigold), color var(--espresso)
- **Hover (all):** darken background by one step (use deep variants), translateY(-2px), subtle box-shadow

### Section Dividers
- Between sections: papel-picado border in alternating colors (terracotta → cobalt → marigold → repeat)
- OR: mural-band stripe (8px) with 48px margin above and below
- OR: centered sun-medallion with thin lines extending left and right

### Footer
- Background: var(--espresso) (dark warm brown)
- Text: var(--adobe) for primary, var(--warm-gray) for secondary
- Mural-band stripe at top edge
- Three columns: About/Hours, Navigation, Location/Contact
- Brand name in Playfair Display 700, var(--marigold)
- Small papel-picado pattern at very bottom in var(--espresso) tones (subtle)

---

## Provocative Design Moves

1. **Mural-scale hero illustrations built entirely from CSS shapes** — geometric rectangles, circles, and triangles composed into abstract baker figures holding oversized bread. No images needed — the constraint forces a folk-art-meets-constructivist aesthetic that feels hand-placed.

2. **Papel picado borders as the primary section-transition language** — instead of horizontal rules or whitespace, every section boundary gets a saw-tooth papel picado edge in rotating colors. The entire page feels like it's strung with festive cut paper.

3. **Talavera tile grid for product catalogs** — bread/pastry cards arranged in a tile-like grid where the gaps between cards ARE the pattern (colored grid lines visible between white cards, creating a tile-grout effect in cobalt).

4. **Rotating accent colors by section** — each major section shifts its accent: terracotta for bread, cobalt for custom orders, marigold for classes, sage for wholesale. Creates a mural-like progression down the page.

5. **Monumental pull quotes** — key phrases ("Every loaf tells a story") rendered at 4–5rem in Playfair Display 900, filling the full viewport width, with textile-border frame. Like words painted on a wall.

6. **CSS-only ingredient medallions** — each bread type gets a circular badge (sun-medallion pattern) with the origin/tradition name inside. These float alongside product descriptions like folk art stamps.

7. **Hand-drawn imperfection via CSS** — slightly rotated cards (transform: rotate(-0.5deg) to rotate(0.5deg)), uneven border-radius on decorative elements (48% 52% 50% 50%), borders that vary in thickness. Nothing pixel-perfect.

---

## Page Assignments

### Page 1: Home
Mural-scale hero with CSS-illustrated baker figures, daily bread board section with rotating card colors, seasonal specials in decorative tile frames, bakery hours and location card, community quote in monumental type. Full papel picado border treatment between every section.

### Page 2: Breads & Pastries
Full catalog organized by tradition (Pan Dulce, Sourdough, Viennoiserie, Seasonal). Each category gets its own accent color. Cards show item name, brief origin story, and ingredient medallion. Talavera tile grid layout. Category navigation as horizontal scroll with textile-border active state.

### Page 3: Custom Orders
Wedding cakes, celebration cakes, catering trays. Visual examples section using CSS geometric art to suggest cake tiers. Lead time table, consultation booking form with decorative frame. Cobalt as primary accent color for this page.

### Page 4: Our Story
Family history told as mural narrative — large text blocks alternating with CSS illustration panels. Timeline as vertical mural scroll. Sourcing philosophy, community connections. The oven section with sun-medallion centerpiece. Most text-heavy page — Libre Baskerville shines here.

### Page 5: Classes
Bread-making workshops in card grid. Seasonal baking class calendar. Private group sessions section. Gift certificate CTA. Marigold as primary accent. Each class card gets a unique CSS pattern top (rotating through all patterns).

### Page 6: Wholesale
Restaurant and café partnerships. Minimum orders table with textile-border. Delivery schedule as visual timeline. Sample request form. Professional tone but still warm. Sage green as page accent.

### Page 7: Visit
Hand-illustrated CSS map section (geometric blocks for neighborhood). Hours displayed in decorative tile frame. "What's Baking Today" rotating board. Café seating section. Full contact info. Most visually warm and inviting page — all patterns present.

---

## Technical Rules

- Self-contained HTML files with embedded `<style>` blocks
- Link to shared Google Fonts via CDN (Playfair Display, Libre Baskerville, Source Sans 3)
- No JavaScript required (CSS-only interactions: hover, focus, transitions)
- No external images — use CSS patterns, gradients, shapes, and SVG for all visual elements
- Desktop-first with responsive breakpoints at 768px and 480px
- Each file viewable standalone
- Color palette repeated in every file's `:root` for independence
- Minimum 5 distinct sections per page
- Every page uses at least 2 different pattern types from the pattern system
