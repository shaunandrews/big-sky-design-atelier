# Massage Therapy / Spa — Design System Brief

## Concept

A spa website with Nordic GEOMETRIC SEVERITY. This is NOT the same as Japanese minimalism — it's colder, harder, more architectural. Think Finnish concrete architecture, Scandinavian brutalism softened just enough by organic stone textures. Grid-locked precision. Clinical cleanliness. The site should feel like a concrete building with perfect proportions where every surface is intentional.

**Mood:** A Nordic bathhouse in raw concrete. Geometric tiles. Cold plunge pool. Steam rising against hard edges. Alvar Aalto meets a Finnish sauna.

**Brand name:** STILLE

---

## Palette

```css
:root {
  /* The Gray Spectrum — COOL grays, not warm */
  --white:       #f4f5f6;   /* Primary background — cool, slightly blue-gray */
  --silver:      #e8eaec;   /* Alternate sections — visible difference */
  --concrete:    #d0d3d6;   /* Card backgrounds — like actual concrete */
  --steel:       #a0a5ab;   /* Borders, structural lines — VISIBLE */
  --graphite:    #6b7078;   /* Secondary text */
  --carbon:      #3d4148;   /* Primary text */
  --obsidian:    #1c1f24;   /* Maximum emphasis — blue-black */

  /* The Accent */
  --ice:         #8fb5c8;   /* Pale blue — colder, more saturated than before */
  --ice-deep:    #5d94ad;   /* Hover/active */
  --ice-wash:    #d8e6ed;   /* Background tint for sections */
}
```

**Rule:** COOL grays only — every gray has a blue undertone, not warm. This immediately differentiates from the cooking workshop's warm earth tones. The blue accent is used more boldly than before — it's the one relief from the gray.

---

## Typography

**Google Fonts to load:**
```html
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600&family=IBM+Plex+Mono:wght@300;400&display=swap" rel="stylesheet">
```

| Role | Font | Weight | Style |
|------|------|--------|-------|
| **Display / H1** | Inter | 600 | UPPERCASE, letter-spacing: 0.12em, carbon, 40-48px |
| **H2 / Section titles** | Inter | 500 | UPPERCASE, letter-spacing: 0.08em, 20px |
| **H3 / Card titles** | Inter | 500 | Normal case, 18px |
| **Body text** | Inter | 300-400 | 15px/1.7, graphite |
| **Technical** | IBM Plex Mono | 400 | Duration, prices — 13px, steel |
| **Navigation** | Inter | 500 | UPPERCASE, letter-spacing: 0.12em, 12px |
| **Buttons / CTAs** | Inter | 500 | UPPERCASE, letter-spacing: 0.1em |

**Typography philosophy:** NO SERIFS. All geometric sans-serif (Inter). UPPERCASE headings and navigation — the opposite of SHUN's lowercase delicacy. This creates a clinical, architectural feel. The letter-spacing creates structure and formality.

---

## Grid & Layout

- **Max content width:** 1200px (WIDER than SHUN's 1080px — more room for grid layouts)
- **Base unit:** 8px
- **Section padding:** 80px vertical (LESS than SHUN's 120px — tighter, more disciplined)
- **Column grid:** STRICT 2, 3, or 4 column grids. Everything aligns. Nothing floats free.
- **Symmetry is mandatory** — Centered headings, equal-width columns, consistent card sizes. The grid IS the design.
- **Full-width sections** — Some sections span edge-to-edge with concrete/silver backgrounds. No narrow single-column — that's SHUN's move.

---

## Pattern System (CSS)

### 1. Concrete Texture
```css
.texture-concrete {
  background-color: var(--silver);
  background-image: 
    radial-gradient(ellipse at 20% 50%, rgba(0,0,0,0.03) 0%, transparent 50%),
    radial-gradient(ellipse at 80% 50%, rgba(0,0,0,0.02) 0%, transparent 50%);
}
```
**Use for:** Alternate section backgrounds. Subtle but VISIBLE — more present than SHUN's washi texture.

### 2. Structural Border
```css
.border-structural {
  border: 2px solid var(--steel);
}
```
**Use for:** Cards, containers. 2px, not 1px — visible structure. These borders are load-bearing.

### 3. Grid Line Divider
```css
.divider-grid {
  width: 100%;
  height: 2px;
  background: var(--steel);
}
```
**Use for:** Full-width horizontal dividers between sections. Not short centered rules (that's SHUN) — these span the full content width like architectural lines.

### 4. Ice Accent Block
```css
.accent-block {
  background: var(--ice-wash);
  border-left: 4px solid var(--ice);
  padding: 24px 32px;
}
```
**Use for:** Callout blocks, featured content, pull quotes. The ice blue used as a structural element, not a thin line.

### 5. Geometric Tile Pattern
```css
.pattern-tile {
  background-image: 
    linear-gradient(var(--steel) 1px, transparent 1px),
    linear-gradient(90deg, var(--steel) 1px, transparent 1px);
  background-size: 48px 48px;
}
```
**Use for:** Background texture on hero or featured sections. A visible grid — like bathroom tiles in a Nordic spa.

---

## Component Vocabulary

### Navigation
- Fixed top, white (#f4f5f6) background
- 2px steel border-bottom (not 1px — structural)
- "STILLE" left in Inter 600 UPPERCASE, letter-spacing 0.15em, obsidian
- Links right in Inter 500 UPPERCASE, 12px, graphite
- Hover: color → obsidian, 2px ice underline appears
- Active: ice underline stays
- The nav should feel like an architectural header bar — rigid, precise

### Hero Section
- ~70vh, ice-wash background (#d8e6ed) — NOT white (differ from SHUN)
- Geometric tile pattern overlay at very low opacity
- UPPERCASE heading in Inter 600, 48px, obsidian
- Body text in Inter 300, graphite
- Full-width grid line divider below the hero
- CTA inside the hero (NOT below the fold — differ from SHUN)

### Service Cards
- Concrete (#d0d3d6) background
- 2px steel border (VISIBLE)
- Service name in Inter 500
- Duration + price in IBM Plex Mono 400
- Description in Inter 300
- UNIFORM grid — 2 or 3 columns, all cards exactly the same size
- Hover: border → ice, background → ice-wash
- Tight padding (24px) — less airy than SHUN

### Buttons
- **Primary:** Obsidian bg, white text, Inter 500 UPPERCASE
- **Ice accent:** ice bg, obsidian text — for the main CTA
- **Secondary:** Transparent, 2px steel border, carbon text
- **Hover:** Background shifts darker/lighter. Clean transitions.
- Square corners. No radius. Padding: 14px 36px.

### Section Dividers
- Full-width 2px steel line (NOT short centered rules)
- OR a full-width silver/concrete background band
- The dividers create ARCHITECTURAL STRUCTURE, not gentle breathing room

### Footer
- Obsidian (#1c1f24) background — DARK (differs from SHUN's light footer)
- Ice-colored links
- White text
- Inter UPPERCASE for headings
- IBM Plex Mono for hours/address
- The footer grounds the page like a foundation slab

---

## Provocative Design Moves

1. **All geometric sans-serif, all uppercase headings** — Zero serifs anywhere. Every heading is UPPERCASE Inter with wide letter-spacing. Clinical. Architectural. The opposite of SHUN's delicate lowercase Cormorant.
2. **Cool blue-gray monochrome** — Every gray has a blue undertone. This immediately reads as "cold Nordic" vs SHUN's warm earth tones.
3. **Visible structural borders** — 2px steel borders that create visual weight. Cards feel like concrete panels, not paper.
4. **Ice-wash hero background** — The hero is NOT white — it's a pale blue wash. Immediately different from SHUN's white void.
5. **Full-width dividers** — Architectural lines spanning the full content width, creating a blueprint/schematic feel.
6. **Dark footer** — A heavy obsidian footer anchors the page. SHUN has a light footer — this is the opposite.
7. **Tight grid, wider layout** — Content fills the 1200px width in strict columns. No narrow single-column. The grid density creates a feeling of precision.
8. **Geometric tile texture** — Visible grid pattern on sections, evoking Nordic bathhouse tiles.

---

## Page Assignments

### Page 1: Home
Ice-wash hero with tile texture. UPPERCASE brand statement. Featured services in a strict 3-column grid. Practitioner preview. Dark footer.

### Page 2: Services
All modalities in uniform 3-column grid on concrete backgrounds. Categories separated by full-width steel dividers. Clinical precision.

### Page 3: Practitioners
2-3 profiles in a wide 2-column layout (not narrow essays). Photo placeholder blocks. Training and specialties in structured format, not prose.

### Page 4: Pricing & Packages
Grid-based pricing table. Membership cards in 3 columns. Steel horizontal rules. All numbers in IBM Plex Mono.

### Page 5: Book Now
Structured form with 2px borders on inputs. Practitioner and service selection as grid of options. Ice accent submit button.

### Page 6: Contact
Two-column grid. Form left, details right. Dark contact bar. Geometric location block.

---

## Technical Rules

- Self-contained HTML with embedded `<style>`
- Google Fonts CDN (Inter, IBM Plex Mono) — NO SERIFS
- CSS-only interactions
- No external images — CSS textures and minimal SVG only
- Desktop-first, responsive at 960px and 640px
- **Everything on a grid. Everything aligned. Everything structural.**
