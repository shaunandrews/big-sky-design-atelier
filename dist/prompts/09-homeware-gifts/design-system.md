# Homeware & Gifts — Italian Radical Design — Design System Brief

## Concept

A homeware and gifts website channeling the Italian Radical Design movement — specifically the Memphis Group's explosive rejection of good taste. Bold clashing colors, geometric pattern systems, and deliberately provocative layout choices create a shopping experience that feels like an intellectual rebellion wrapped in an ecommerce site. Products breathe against white, but the chrome around them screams.

**Mood:** A Memphis Group exhibition opening in a Milan gallery — champagne, clashing patterns everywhere, someone's wearing geometric earrings the size of their face, and every surface is a statement.

**Brand name:** OGGETTO

---

## Palette

```css
:root {
  /* Backgrounds */
  --white:          #FFFFFF;    /* Primary background — products need to breathe */
  --off-white:      #F5F0EB;   /* Warm alternate sections */
  --cream:          #FFF8E7;   /* Card backgrounds, subtle warmth */
  --black:          #1A1A1A;   /* Bold section backgrounds, structure */

  /* Text */
  --text-primary:   #1A1A1A;   /* Primary text */
  --text-secondary: #4A4A48;   /* Secondary text, descriptions */
  --text-muted:     #8A8A82;   /* Metadata, captions */

  /* Memphis Primaries — use BOLDLY */
  --memphis-pink:   #FF6B9D;   /* Hot pink — heroes, accents, borders */
  --memphis-blue:   #3D5AFE;   /* Electric blue — links, CTAs, section fills */
  --memphis-yellow: #FFD600;   /* Chrome yellow — highlights, badges, pattern fills */
  --memphis-green:  #00E5A0;   /* Mint green — hover states, accents */
  --memphis-red:    #FF5252;   /* Coral red — alerts, sale badges, pattern accents */
  --memphis-coral:  #FF8A65;   /* Warm coral — secondary accent, card borders */
  --memphis-purple: #B388FF;   /* Lavender purple — tertiary, footer accents */

  /* Structural */
  --border-light:   #E0DCD6;   /* Subtle borders */
  --border-bold:    #1A1A1A;   /* Strong borders, 2-3px */
}
```

**Color Rules:**
- White/off-white backgrounds for product grids and body content — let products breathe
- Memphis colors for section backgrounds, geometric overlays, pattern fills, and navigation accents
- ALWAYS pair at least two Memphis colors per section — single accent is too timid
- Black borders (2-3px) provide structural contrast against color explosions
- Never use Memphis colors at low opacity — commit fully or don't use them
- Each page should feature a different dominant Memphis color pair (pink+blue, yellow+green, red+purple, etc.)

---

## Typography

**Google Fonts to load:**
```html
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=Syne:wght@400;500;600;700;800&family=DM+Serif+Display:ital@0;1&display=swap" rel="stylesheet">
```

| Role | Font | Weight | Style |
|------|------|--------|-------|
| **Display / H1** | Syne | 800 (ExtraBold) | ALL-CAPS, letter-spacing: 0.04em, color: --black or Memphis color. Large scale (4-6rem). |
| **H2 / Section titles** | Space Grotesk | 700 | Title case or ALL-CAPS, letter-spacing: 0.08em. 2-2.5rem. |
| **H3 / Card titles** | Space Grotesk | 600 | 1.25-1.5rem. Normal case. |
| **Body text** | Space Grotesk | 400 | 1rem/1.6 line-height, color: --text-primary |
| **Accent / Callouts** | DM Serif Display | 400, italic | Use for pull quotes, editorial asides, price displays. The serif deliberately clashes with Space Grotesk. |
| **Navigation** | Syne | 700 | ALL-CAPS, letter-spacing: 0.12em, 0.85rem |
| **Buttons / CTAs** | Space Grotesk | 700 | ALL-CAPS, letter-spacing: 0.1em, 0.85rem |
| **Metadata / Tags** | Space Grotesk | 500 | 0.75rem, ALL-CAPS, color: --text-muted |

**Typography Provocations:**
- Mix DM Serif Display italic with Syne bold in the same headline for deliberate historical collision
- Oversized display text (6-8rem) that breaks conventional scale
- Rotated text labels (-90deg or small angles like -3deg) for section markers
- Price displayed in DM Serif Display italic — ironic elegance for commerce

---

## Grid & Layout

- **Max content width:** 1400px, centered
- **Base unit:** 8px (all spacing in multiples of 8)
- **Section padding:** 80px vertical minimum, 60px horizontal
- **Column grid:** 12 columns, 24px gutter
- **Product grid:** 3-4 columns for product cards, 2 on tablet, 1 on mobile
- **Layout philosophy:** Mostly grid-based for usability, but with deliberate "breaks" — elements that overlap grid lines, rotated cards, asymmetric hero layouts
- **Anti-grid moments:** At least one element per page should break the grid (a rotated label, an overlapping geometric shape, a card slightly larger than its neighbors)

**Breakpoints:**
```css
/* Desktop first */
@media (max-width: 1200px) { /* Tablet landscape */ }
@media (max-width: 900px)  { /* Tablet portrait — 2-col grid */ }
@media (max-width: 600px)  { /* Mobile — single column, reduce padding to 24px */ }
```

---

## Pattern System (CSS)

### 1. Memphis Confetti / Terrazzo
```css
.pattern-confetti {
  background-color: var(--off-white);
  background-image:
    radial-gradient(circle, var(--memphis-pink) 2px, transparent 2px),
    radial-gradient(circle, var(--memphis-blue) 1.5px, transparent 1.5px),
    radial-gradient(circle, var(--memphis-yellow) 2.5px, transparent 2.5px),
    radial-gradient(circle, var(--memphis-green) 1px, transparent 1px);
  background-size: 80px 80px, 60px 70px, 90px 90px, 50px 60px;
  background-position: 0 0, 30px 40px, 15px 20px, 45px 10px;
}
```
**Use for:** Hero backgrounds, section fills, footer backgrounds

### 2. Diagonal Stripes (Sottsass)
```css
.pattern-stripes {
  background: repeating-linear-gradient(
    -45deg,
    transparent,
    transparent 8px,
    var(--memphis-pink) 8px,
    var(--memphis-pink) 10px,
    transparent 10px,
    transparent 18px,
    var(--memphis-blue) 18px,
    var(--memphis-blue) 20px
  );
}
```
**Use for:** Card borders (as a thick border element), section dividers, hover overlays

### 3. Memphis Squiggle Grid
```css
.pattern-squiggle {
  background-color: var(--white);
  background-image:
    radial-gradient(ellipse 6px 3px at 50% 50%, var(--memphis-coral) 100%, transparent 100%),
    radial-gradient(ellipse 3px 6px at 50% 50%, var(--memphis-purple) 100%, transparent 100%);
  background-size: 40px 40px, 60px 60px;
  background-position: 0 0, 20px 20px;
}
```
**Use for:** Subtle page backgrounds, card hover states

### 4. Bold Zigzag Border
```css
.pattern-zigzag {
  background: linear-gradient(135deg, var(--memphis-yellow) 25%, transparent 25%) -16px 0,
              linear-gradient(225deg, var(--memphis-yellow) 25%, transparent 25%) -16px 0,
              linear-gradient(315deg, var(--memphis-yellow) 25%, transparent 25%),
              linear-gradient(45deg, var(--memphis-yellow) 25%, transparent 25%);
  background-size: 32px 32px;
  background-color: var(--black);
}
```
**Use for:** Section divider strips (32px tall), decorative borders

### 5. Dot Grid (Superstudio-inspired)
```css
.pattern-dotgrid {
  background-color: var(--white);
  background-image: radial-gradient(circle, var(--black) 1px, transparent 1px);
  background-size: 24px 24px;
}
```
**Use for:** Subtle background texture, empty state backgrounds, blog content areas

---

## Component Vocabulary

### Navigation
- **Background:** var(--white) with 3px bottom border in var(--black)
- **Logo:** "OGGETTO" in Syne 800, ALL-CAPS, letter-spacing: 0.08em, left-aligned
- **Nav links:** Syne 700, ALL-CAPS, letter-spacing: 0.12em, 0.85rem
- **Layout:** Logo left, nav links right, spread horizontally
- **Hover state:** Text color changes to a Memphis color (rotate: pink, blue, yellow per link) + underline offset 4px in that same color, 3px thick
- **Active state:** Background fill in Memphis color, white text, slight rotation transform: rotate(-2deg)
- **Provocative touch:** One nav item (e.g., "Blog") styled differently — DM Serif Display italic instead of Syne, as if it wandered in from another website
- **Mobile:** Full-screen overlay with giant stacked links, each in a different Memphis color background

### Hero Section
- **Height:** 85vh minimum
- **Background:** Pattern-confetti OR solid Memphis color, varies by page
- **Typography:** Syne 800, 5-7rem, with a line in DM Serif Display italic for contrast
- **Decorative elements:** 2-3 geometric shapes (CSS circles, triangles, rectangles) in Memphis colors, positioned absolute, overlapping content slightly
- **CTA button:** Large, bold, black background with Memphis color text, 3px border. Hover inverts.
- **Layout:** Asymmetric — text block offset left or right, not centered. Geometric shapes balance the composition.

### Product Cards
- **Background:** var(--white)
- **Border:** 3px solid var(--black)
- **Image area:** Square aspect ratio, background: var(--cream) (placeholder for product photos)
- **Product name:** Space Grotesk 600, 1.1rem
- **Price:** DM Serif Display italic, 1.25rem, var(--memphis-blue) — the serif feels ironic for pricing
- **Category tag:** Space Grotesk 500, 0.7rem, ALL-CAPS, Memphis color background pill
- **Hover state:** Border color shifts to a Memphis color + card gets subtle transform: rotate(1deg) + box-shadow in same Memphis color offset 4px 4px
- **Provocative touch:** Every 5th card in a grid gets a different colored thick border or a pattern-stripe background behind the image

### Buttons
- **Primary:** background: var(--black); color: var(--memphis-yellow); border: 3px solid var(--black); padding: 16px 32px; font: Space Grotesk 700 ALL-CAPS; letter-spacing: 0.1em
- **Secondary:** background: transparent; color: var(--black); border: 3px solid var(--black); same padding/font
- **Accent:** background: var(--memphis-pink); color: var(--white); border: 3px solid var(--memphis-pink)
- **Hover (all):** transform: translate(-2px, -2px); box-shadow: 4px 4px 0 var(--black); — bold offset shadow effect
- **Active:** transform: translate(0, 0); box-shadow: none; — pressed-in feel

### Section Dividers
- **Option A:** 32px tall strip of pattern-zigzag spanning full width
- **Option B:** Thick black line (3px) with a geometric shape (circle or triangle) centered on it, filled with Memphis color
- **Option C:** Color block transition — section ends in one Memphis color, next begins in another, with a 2px black line between
- **Use variety** — don't repeat the same divider on one page

### Category Section Blocks
- Each product category (Textiles, Lighting, Tabletop, Decorative) gets a signature Memphis color:
  - Textiles: --memphis-pink
  - Lighting: --memphis-yellow
  - Tabletop: --memphis-blue
  - Decorative: --memphis-green
- These colors appear in section headers, hover states, and accent elements for that category

### Footer
- **Background:** var(--black)
- **Text:** var(--white), Space Grotesk 400
- **Accent elements:** Geometric shapes in Memphis colors scattered (absolute positioned)
- **Layout:** 4 columns — About, Shop (category links), Connect (social/contact), Newsletter signup
- **Newsletter input:** White background, black border, Memphis color submit button
- **Pattern:** Subtle pattern-confetti on black (adjust dot colors to be translucent)
- **Brand mark:** "OGGETTO" large, Syne 800, var(--memphis-yellow)
- **Provocative touch:** A rotating geometric shape (CSS animation, subtle) in the corner

---

## Provocative Design Moves

1. **Rotated navigation item** — One nav link sits at a slight angle (-2deg), styled in a different typeface, as if it crashed into the nav bar from another site
2. **Clashing card borders** — Product cards alternate between 3 different border pattern styles; no two adjacent cards match
3. **Oversized floating geometry** — Each page has 2-3 large (200-400px) geometric shapes (circles, triangles, half-circles) in Memphis colors, positioned behind or overlapping content via absolute positioning and z-index
4. **Serif price tags** — All prices in DM Serif Display italic, creating an ironic tension between elegance and commerce
5. **Color block section transitions** — Instead of smooth transitions, sections slam into each other: a pink section ends, a yellow section begins, separated only by a 3px black line
6. **Pattern border cards** — Some cards have a 12px border that's actually a CSS pattern (diagonal stripes or confetti) instead of a solid color
7. **Deliberately off-kilter elements** — Occasional transform: rotate(1-3deg) on headings, pull quotes, or feature cards. Not enough to feel broken, enough to feel alive.

---

## Page Assignments

### Page 1: Home
**File:** `index.html`
**Sections:**
1. **Hero:** Full-width, pattern-confetti background. "OGGETTO" brand statement in Syne 800 (6rem), tagline in DM Serif Display italic. 2-3 floating geometric shapes. CTA: "Explore the Collection"
2. **Featured Categories:** 4-column grid showing Textiles, Lighting, Tabletop, Decorative — each as a large card with category's signature Memphis color background, category name in Syne, and a geometric icon
3. **Editorial Feature:** Asymmetric 2-column layout — large pull quote in DM Serif Display on left ("Design is not about solving problems — it's about starting conversations"), product grid teaser on right
4. **New Arrivals:** Horizontal scroll or 4-column grid of product cards, zigzag divider above
5. **Manifesto Strip:** Full-width black background, large white text: the collective's design philosophy in Syne 800, with Memphis color keywords highlighted
6. **Footer**

### Page 2: New In
**File:** `new-in.html`
**Sections:**
1. **Hero:** Smaller hero (40vh), solid --memphis-blue background, "NEW IN" in Syne 800 white, floating yellow circle and pink triangle
2. **Filter Bar:** Horizontal category filters as pill buttons in Memphis colors
3. **Product Grid:** 3-column product cards, every 5th card enlarged (spans 2 columns), zigzag pattern borders on featured items
4. **Load More:** Bold CTA button, centered
5. **Footer**

### Page 3: Textiles
**File:** `textiles.html`
**Sections:**
1. **Hero:** --memphis-pink dominant, diagonal stripe pattern overlay. "TEXTILES" display heading, DM Serif Display italic subhead: "Fabric as provocation"
2. **Subcategory Nav:** Horizontal tabs — Throws, Cushions, Table Linens, Wall Hangings — in pink tones
3. **Product Grid:** 3-column, cards have pink-tinted hover states
4. **Editorial Insert:** Mid-page feature on a textile designer, pull quote style, pattern-confetti background
5. **Footer**

### Page 4: Lighting
**File:** `lighting.html`
**Sections:**
1. **Hero:** --memphis-yellow dominant, black background, yellow geometric shapes. "LIGHTING" in Syne 800 yellow on black. Tahiti lamp reference aesthetic.
2. **Subcategory Nav:** Table Lamps, Pendants, Floor Lamps, Sconces — yellow accent
3. **Product Grid:** 3-column, dark background cards (--black with white text) — dramatic for lighting
4. **Featured Piece:** Full-width spotlight on a hero product, asymmetric layout
5. **Footer**

### Page 5: Tabletop
**File:** `tabletop.html`
**Sections:**
1. **Hero:** --memphis-blue dominant, dot-grid pattern overlay. "TABLETOP" heading, geometric cup/plate shapes as CSS decorations
2. **Subcategory Nav:** Plates & Bowls, Glasses, Serving, Cutlery — blue tones
3. **Product Grid:** 3-column, blue accent hover states
4. **Setting Inspiration:** Full-width image-free editorial section with large typography about the radical table setting
5. **Footer**

### Page 6: Decorative
**File:** `decorative.html`
**Sections:**
1. **Hero:** --memphis-green dominant, squiggle pattern background. "DECORATIVE" heading, organic shapes floating
2. **Subcategory Nav:** Vases, Objects, Frames, Clocks — green tones
3. **Product Grid:** 3-column, green hover accents
4. **Curator's Pick:** Highlighted product with extended description, pattern border treatment
5. **Footer**

### Page 7: Blog
**File:** `blog.html`
**Sections:**
1. **Hero:** Smaller (30vh), pattern-dotgrid background, "DISPATCHES FROM THE COLLECTIVE" in mixed Syne + DM Serif Display
2. **Featured Post:** Large card spanning full width, diagonal stripe border, provocative headline
3. **Post Grid:** 2-column grid of blog post cards with category color coding (Design History = purple, Studio Visits = coral, Polemics = red)
4. **Archive/Tags:** Tag cloud using Memphis color pills
5. **Footer**

### Page 8: Contact the Collective
**File:** `contact.html`
**Sections:**
1. **Hero:** --memphis-purple dominant, confetti pattern, "CONTACT THE COLLECTIVE" in Syne 800
2. **Contact Form:** Asymmetric layout — form on right (name, email, subject, message), manifesto text on left. Form inputs: thick black borders, Memphis color focus states
3. **Location/Info:** Address, hours, email displayed in large DM Serif Display italic — treated as typography art, not data
4. **Social Links:** Large geometric buttons for each social platform, each a different Memphis color
5. **Footer**

---

## Technical Rules

- Self-contained HTML files with embedded `<style>` blocks
- Link to shared Google Fonts via CDN (use the link tag above)
- No JavaScript required (CSS-only interactions: hover, focus, transitions)
- No external images — use CSS patterns, gradients, geometric shapes, and solid color blocks for ALL visual elements
- Product "images" are colored rectangles or pattern-filled squares representing where photos would go
- Desktop-first with responsive breakpoints at 1200px, 900px, 600px
- Each file viewable standalone in a browser
- Maintain the shared palette and typography exactly — consistency across pages comes from this system
- Geometric decorative elements use `position: absolute` within `position: relative` containers
- All transitions: 0.2s ease for hover states
- Box shadows for depth: offset style (4px 4px 0) not blur style — keeps it graphic, not soft
