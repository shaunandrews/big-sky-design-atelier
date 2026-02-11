# Dog Groomer — De Stijl / Mondrian — Design System Brief

## Concept

A dog grooming website that IS a Mondrian painting. Every page is a rigid composition of primary-colored rectangles divided by heavy black grid lines. Dogs are abstracted into geometric CSS shapes — no photos, no illustrations. The humor comes entirely from the contrast: Neo-Plasticism's severe mathematical rules applied to poodle haircuts and belly rubs. Rietveld's furniture logic (intersecting planes, primary colors at joints) becomes the page structure.

**Mood:** A Mondrian painting walked into a dog salon and refused to leave.
**Brand name:** BLOK & BORSTEL (Dutch: "Block & Brush" — a grooming brush, a geometric block)

---

## Palette

White-dominant backgrounds. Color is used in BLOCKS — large rectangular areas, never gradients, never subtle. Each color occupies its own grid cell.

```css
:root {
  /* Backgrounds */
  --white:         #FFFFFF;    /* Primary background — most grid cells are white */
  --off-white:     #F5F5F0;   /* Subtle alternate for empty grid cells */

  /* Mondrian Primaries — sampled from actual paintings */
  --mondrian-red:    #D40920;  /* Composition with Red, Yellow, and Blue (1930) */
  --mondrian-yellow: #FCBA04;  /* Warm cadmium yellow */
  --mondrian-blue:   #1356A2;  /* Deep cobalt blue */

  /* Structure */
  --black:         #1A1A1A;   /* Grid lines, primary text, borders */
  --grid-line:     #1A1A1A;   /* THE defining element — 4-6px black lines */

  /* Text */
  --text-primary:  #1A1A1A;   /* Headlines, body */
  --text-on-red:   #FFFFFF;   /* White text on red blocks */
  --text-on-blue:  #FFFFFF;   /* White text on blue blocks */
  --text-on-yellow:#1A1A1A;   /* Black text on yellow blocks */

  /* Functional */
  --gray:          #888880;   /* Metadata, secondary info */
  --light-gray:    #D4D0C8;   /* Subtle borders within white cells */
}
```

**Rule:** Colors appear ONLY as full rectangular blocks within the grid. No color bleeds, no rounded corners, no gradients. A cell is red OR yellow OR blue OR white — nothing else. The grid lines (black, 4-6px) are ALWAYS visible as the primary structural element.

---

## Typography

De Stijl typography is geometric, constructed, sans-serif. We use two fonts: one geometric display face for the Mondrian aesthetic, one humanist sans for readable body text.

**Google Fonts to load:**
```html
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
```

| Role | Font | Weight | Style |
|------|------|--------|-------|
| **Display / H1** | Space Grotesk | 700 | ALL-CAPS, letter-spacing: 0.08em, 3.5-5rem. Always black or white depending on cell color. |
| **H2 / Section titles** | Space Grotesk | 600 | ALL-CAPS, letter-spacing: 0.12em, 1.5-2rem |
| **H3 / Card titles** | Space Grotesk | 500 | Title case, 1.2rem |
| **Body text** | Inter | 400 | 1rem/1.6, --text-primary |
| **Technical details / prices** | Space Grotesk | 500 | Tabular figures, 0.9rem |
| **Navigation** | Space Grotesk | 600 | ALL-CAPS, letter-spacing: 0.15em, 0.85rem |
| **Buttons / CTAs** | Space Grotesk | 700 | ALL-CAPS, letter-spacing: 0.1em |

---

## Grid & Layout

Every page is literally a Mondrian composition. The CSS Grid IS the design.

- **Max content width:** 1400px, centered
- **Base unit:** 8px (all spacing in multiples of 8)
- **Grid lines:** 4px solid #1A1A1A — this is NON-NEGOTIABLE. Use `border` or `outline` or `gap` with background-color on the container.
- **Grid gap:** 4px (the gap IS the black grid line — set container background to --black)
- **Section padding:** Content within cells has 24-40px padding
- **Column grid:** Asymmetric — different per section. Typical: `grid-template-columns: 2fr 1fr 1fr` or `1fr 3fr 1fr 2fr`. NEVER equal columns — Mondrian compositions are always asymmetric.
- **Row heights:** Mix explicit heights (`200px`, `300px`, `auto`) with `minmax()`. Rows should feel composed, not auto-generated.

### The Mondrian Grid Technique

```css
.mondrian-section {
  display: grid;
  grid-template-columns: 2fr 1fr 1fr 3fr;
  grid-template-rows: 200px 150px auto;
  gap: 4px;
  background: var(--black); /* Gap color = grid lines */
  border: 4px solid var(--black); /* Outer frame */
}

.mondrian-section > * {
  background: var(--white); /* Default cell color */
  padding: 24px;
}

.cell-red { background: var(--mondrian-red); color: var(--text-on-red); }
.cell-yellow { background: var(--mondrian-yellow); color: var(--text-on-yellow); }
.cell-blue { background: var(--mondrian-blue); color: var(--text-on-blue); }
```

**Layout rule:** Each section uses a DIFFERENT grid composition. No two sections on a page should have the same column/row template. The overall page reads like a vertical stack of distinct Mondrian paintings.

---

## Pattern System (CSS)

### 1. Mondrian Grid Frame
```css
.mondrian-frame {
  border: 4px solid var(--black);
  display: grid;
  gap: 4px;
  background: var(--black);
}
.mondrian-frame > * {
  background: var(--white);
}
```
**Use for:** Every major section wrapper. This is the core technique — the gap between cells becomes the black grid line.

### 2. Color Block Accent
```css
.block-red { background: var(--mondrian-red); color: #fff; padding: 32px; }
.block-yellow { background: var(--mondrian-yellow); color: #1A1A1A; padding: 32px; }
.block-blue { background: var(--mondrian-blue); color: #fff; padding: 32px; }
```
**Use for:** Feature cells within any Mondrian grid — CTAs, pricing highlights, key info. Use sparingly: most cells remain white. A typical section has 1-2 colored cells out of 6-8 total.

### 3. Geometric Dog Shapes (CSS-only)
```css
.geo-dog {
  width: 120px; height: 160px; position: relative;
}
.geo-dog .body {
  width: 80px; height: 60px; background: var(--black);
  position: absolute; top: 50px; left: 20px;
}
.geo-dog .head {
  width: 50px; height: 50px; background: var(--black);
  position: absolute; top: 10px; left: 35px;
}
.geo-dog .ear {
  width: 20px; height: 30px; background: var(--mondrian-red);
  position: absolute; top: 0; left: 65px;
}
.geo-dog .tail {
  width: 8px; height: 40px; background: var(--mondrian-yellow);
  position: absolute; top: 30px; left: 0;
  transform: rotate(-20deg);
}
.geo-dog .legs {
  display: flex; gap: 40px;
  position: absolute; bottom: 0; left: 15px;
}
.geo-dog .leg {
  width: 8px; height: 40px; background: var(--black);
}
```
**Use for:** Decorative elements, hero sections, team member icons. Each dog variant uses different proportions and colored parts. NEVER use emoji or icon fonts for dogs.

### 4. Rietveld Joint Pattern
```css
.rietveld-joint {
  position: relative;
}
.rietveld-joint::before {
  content: '';
  position: absolute;
  width: 12px; height: 12px;
  background: var(--mondrian-red);
  top: -6px; left: -6px;
}
```
**Use for:** Grid intersections where lines cross — small colored squares at the joints, like Rietveld's chair construction where different planes meet.

### 5. Asymmetric Divider
```css
.divider-mondrian {
  display: grid;
  grid-template-columns: 3fr 1fr 2fr;
  gap: 4px;
  background: var(--black);
  height: 24px;
  border: 4px solid var(--black);
}
.divider-mondrian > :nth-child(1) { background: var(--white); }
.divider-mondrian > :nth-child(2) { background: var(--mondrian-yellow); }
.divider-mondrian > :nth-child(3) { background: var(--white); }
```
**Use for:** Section breaks. Each divider has a different column ratio and color placement.

---

## Component Vocabulary

### Navigation
- Background: var(--white)
- Bottom border: 4px solid var(--black)
- Layout: grid with asymmetric columns (logo cell + nav items + colored accent cell)
- Logo "BLOK & BORSTEL" in Space Grotesk 700, ALL-CAPS, letter-spacing 0.15em
- Nav items: Space Grotesk 600, ALL-CAPS, 0.85rem
- Active state: item sits inside a colored cell (red/yellow/blue rotating)
- Hover: cell background flips to --black, text to --white
- One cell at the far right is always a solid color block (decorative, no content) — like a Mondrian painting's corner

### Hero Section
- Full Mondrian composition grid — 4-6 columns, 2-3 rows
- Headline in the largest cell (typically spans 2 columns)
- One cell is solid red, one is solid yellow — containing short tagline text
- One small cell is blue — purely decorative
- Several white cells with secondary content (hours, phone, address)
- CTA button lives in its own grid cell
- A geometric CSS dog in one of the white cells

### Cards (Service Cards, Team Cards)
- Each card IS a mini Mondrian composition
- Card has internal grid: 2 columns, 2-3 rows, 4px gap, --black background
- Top-left cell: colored (rotates red/yellow/blue per card)
- Other cells: white with content (title, description, price)
- Hover: one white cell flips to a different primary color
- No rounded corners. No shadows. Rectangles only.

### Buttons
- **Primary:** background: var(--mondrian-red); color: #fff; padding: 16px 32px; border: 4px solid var(--black); text-transform: uppercase; letter-spacing: 0.1em; font-weight: 700;
- **Secondary:** background: var(--white); color: var(--black); border: 4px solid var(--black);
- **Accent:** background: var(--mondrian-blue); color: #fff; border: 4px solid var(--black);
- **Hover (all):** background: var(--black); color: var(--white);
- **NO border-radius. EVER.** Rectangles only.

### Section Dividers
Asymmetric Mondrian divider strips (see pattern #5). Each one has a different ratio and color. They function as both visual breaks and tiny compositions.

### Footer
- Full Mondrian grid composition — the most complex on the page
- Multiple cells of varying sizes
- Contact info in one cell, hours in another, social links in another
- At least 2 colored cells (blue + yellow typical for footer)
- The final row is a thin strip: `grid-template-columns: 5fr 1fr 2fr` with one red cell containing "© 2026"

---

## Provocative Design Moves

1. **Every section is a unique Mondrian composition.** No two sections share the same grid template. The page scrolls through a gallery of distinct geometric compositions, each serving different content. This is the #1 differentiator.

2. **Dogs are CSS rectangles.** No photos, no SVGs, no illustrations. Every dog on the site is built from positioned `<div>` elements with primary-colored accents (red ears, yellow tails, blue collars). They're deliberately abstract and charming.

3. **The grid lines are the design.** The 4px black lines aren't just borders — they're the most prominent visual element. Remove the colors and you still have a complete design. The lines do the work.

4. **Service names are absurdly formal.** "The Composition in Clean" (basic wash), "Neoplastic Nail Trim," "The Schröder House Full Treatment." De Stijl terminology applied deadpan to grooming services.

5. **Color is rationed like Mondrian rationed it.** Most cells are white. A page might have 70% white, 10% red, 8% yellow, 5% blue, 7% black grid. The restraint makes each color block feel significant.

6. **Rietveld joints at grid intersections.** Small colored squares (12×12px) appear where grid lines cross — a direct reference to how Rietveld's Red Blue Chair has colored joints where wooden planes intersect.

7. **The booking form IS a Mondrian painting.** Each form field occupies its own grid cell. The submit button is a solid red cell. Date/time pickers are yellow cells. The form as a whole is a composition.

---

## Page Assignments

### Page 1: Home
The manifesto page. Hero is the largest Mondrian composition on the site (6+ cells). Features: brand intro, "Our Philosophy" (tongue-in-cheek De Stijl manifesto about grooming), featured services (3 cards), and a CTA to book. One geometric CSS dog prominently placed.

### Page 2: Services
Grid of service cards, each a mini Mondrian composition. Services: "The Composition in Clean" (wash), "Neoplastic Nail Trim," "The Boogie Woogie Blowout" (styling), "The Schröder House Full Treatment" (deluxe), "Broadway Boogie Brushout" (de-shedding), "Vertical-Horizontal Ear Clean." Each card has a colored cell showing the price.

### Page 3: Gallery
A Mondrian mega-grid showing "before & after" — but since we can't use photos, each pet is a geometric CSS dog shape. Before: messy rectangles at angles. After: perfectly aligned rectangles. The gallery IS the art.

### Page 4: Meet the Team
Each team member gets a Mondrian card composition. Names are Dutch-inspired: "Piet" (head groomer), "Gerrit" (nail specialist), "Theo" (bath master). Each person's card has a unique grid layout and color accent. Their "photo" is a geometric CSS face made of rectangles.

### Page 5: Book
The booking form as a Mondrian composition. Each field (name, pet name, service, date, time, notes) is a grid cell. Required fields have colored borders. The submit button is a full red cell. The form grid is the most rigidly proportioned on the site.

### Page 6: Contact
Address, hours, phone, email — each in its own Mondrian grid cell. A "map" that's actually a De Stijl composition (colored blocks representing streets and the salon location). Hours displayed in a tabular Mondrian grid. Blue cell for email, yellow cell for phone.

---

## Technical Rules

- Self-contained HTML files with embedded `<style>` blocks
- Link to Google Fonts via CDN (Space Grotesk + Inter)
- No JavaScript — CSS-only interactions (hover, focus-within)
- No external images — ALL visuals are CSS shapes, backgrounds, and borders
- No border-radius anywhere — rectangles only, per De Stijl principles
- No gradients — flat color only
- No shadows — depth comes from grid structure, not drop shadows
- Desktop-first, responsive breakpoint at 768px (stack to single column, maintain black grid lines)
- Each file viewable standalone in browser
- Grid gap technique: container background-color: var(--black) + gap: 4px = automatic grid lines
