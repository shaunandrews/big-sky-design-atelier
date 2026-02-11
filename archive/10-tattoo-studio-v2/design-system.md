# Tattoo Studio — Swiss International × Psychedelia — Design System Brief

## Concept

A tattoo studio website where Müller-Brockmann's mathematical grids and Helvetica precision collide with psychedelic art's swirling gradients, optical illusions, and lysergic color shifts. Every element is placed with Swiss exactitude; every color vibrates with hallucinogenic intensity. The tension between absolute order and chromatic chaos IS the design — don't blend, COLLIDE.

**Mood:** Clinical Swiss precision electrified by psychedelic color — a laboratory where the grid is sacred but the fills are lysergic.
**Brand name:** NEEDLEWERK

---

## Palette

White-dominant backgrounds. Psychedelic color enters through gradient fills, text effects, and interaction states — never as background color.

```css
:root {
  /* Backgrounds — WHITE IS PRIMARY */
  --white:         #FFFFFF;    /* Primary background — dominant */
  --off-white:     #F7F7F5;    /* Alternate section backgrounds */
  --pale-gray:     #ECECEA;    /* Card backgrounds, subtle panels */

  /* Text — Swiss precision */
  --black:         #0A0A0A;    /* Primary text, headings */
  --dark-gray:     #2B2B2B;    /* Secondary text */
  --mid-gray:      #7A7A78;    /* Metadata, captions, muted text */
  --light-gray:    #C8C8C4;    /* Borders, dividers, rules */

  /* Psychedelic Accents — vibrating complementaries */
  --acid-magenta:  #FF00FF;    /* Primary psychedelic accent */
  --electric-cyan: #00FFFF;    /* Complementary accent */
  --acid-green:    #39FF14;    /* Tertiary accent, CTAs */
  --uv-violet:     #7B2FBE;    /* Deep psychedelic, hover states */
  --solar-orange:  #FF6B00;    /* Warning/urgency, flash highlights */

  /* Gradient Presets */
  --gradient-acid:     linear-gradient(135deg, #FF00FF 0%, #00FFFF 50%, #39FF14 100%);
  --gradient-sunset:   linear-gradient(90deg, #FF6B00 0%, #FF00FF 50%, #7B2FBE 100%);
  --gradient-vibrate:  linear-gradient(45deg, #FF00FF 0%, #FF6B00 25%, #39FF14 50%, #00FFFF 75%, #7B2FBE 100%);
  --gradient-subtle:   linear-gradient(135deg, #FF00FF08 0%, #00FFFF08 100%);
}
```

**Rule:** Psychedelic color is ALWAYS contained within Swiss structure — gradient fills inside grid cells, colored text within aligned blocks, vibrating borders on precisely placed elements. Color never bleeds into the white canvas randomly. Think of it as: the grid is the container, the psychedelia is the liquid inside.

---

## Typography

**Google Fonts to load:**
```html
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;900&family=Space+Grotesk:wght@300;400;500;600;700&display=swap" rel="stylesheet">
```

We use Inter as our Helvetica-equivalent (free, web-optimized, Swiss-influenced) and Space Grotesk for display moments where we need more geometric character.

| Role | Font | Weight | Style |
|------|------|--------|-------|
| **Display / H1** | Space Grotesk | 700 | ALL-CAPS, letter-spacing: 0.08em, color: var(--black). On hero: apply `background: var(--gradient-acid); -webkit-background-clip: text; -webkit-text-fill-color: transparent;` |
| **H2 / Section titles** | Inter | 700 | ALL-CAPS, letter-spacing: 0.12em, font-size: 0.875rem (small + loud), color: var(--black) |
| **H3 / Card titles** | Space Grotesk | 600 | Title Case, letter-spacing: 0.02em, font-size: 1.5rem |
| **Body text** | Inter | 400 | 16px/1.65, color: var(--dark-gray), max-width: 65ch |
| **Technical / metadata** | Inter | 300 | 12px, ALL-CAPS, letter-spacing: 0.15em, color: var(--mid-gray) |
| **Navigation** | Inter | 500 | ALL-CAPS, letter-spacing: 0.1em, font-size: 0.8125rem (13px) |
| **Buttons / CTAs** | Inter | 600 | ALL-CAPS, letter-spacing: 0.12em, font-size: 0.8125rem |

**Display type sizing:** H1 on hero = clamp(3rem, 8vw, 7rem). H1 on interior pages = clamp(2rem, 5vw, 4rem).

---

## Grid & Layout

- **Max content width:** 1200px, centered with `margin: 0 auto`
- **Base unit:** 8px (all spacing in multiples of 8)
- **Section padding:** 96px (12 units) vertical minimum; 120px on hero sections
- **Column grid:** 12 columns, 24px gutter
- **Side margins:** 48px (desktop), 24px (mobile)
- **Layout philosophy:** RIGID. Every element snaps to the 12-column grid. No floating, no organic placement. Even when content feels chaotic (portfolio, flash), the container grid is mathematically perfect. Psychedelia happens INSIDE the cells, never in the layout structure.

---

## Pattern System (CSS)

### 1. Acid Gradient Fill
```css
.pattern-acid-fill {
  background: var(--gradient-acid);
}
.pattern-acid-text {
  background: var(--gradient-acid);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}
```
**Use for:** Hero headlines, featured artist names, CTA buttons on hover, section accent text. This is the primary psychedelic move.

### 2. Moiré Grid (Op Art Background)
```css
.pattern-moire {
  background:
    repeating-linear-gradient(
      0deg,
      transparent,
      transparent 2px,
      var(--light-gray) 2px,
      var(--light-gray) 3px
    ),
    repeating-linear-gradient(
      3deg,
      transparent,
      transparent 2px,
      var(--light-gray) 2px,
      var(--light-gray) 3px
    );
  background-size: 100% 100%;
}
```
**Use for:** Section backgrounds (subtle), empty states, decorative panels. Creates an optical shimmer from overlapping grids — Swiss geometry producing psychedelic effects.

### 3. Vibrating Border
```css
.pattern-vibrate-border {
  border: 3px solid var(--acid-magenta);
  box-shadow:
    3px 3px 0 var(--electric-cyan),
    -1px -1px 0 var(--acid-green);
  transition: box-shadow 0.3s ease;
}
.pattern-vibrate-border:hover {
  box-shadow:
    -3px -3px 0 var(--electric-cyan),
    1px 1px 0 var(--acid-green);
}
```
**Use for:** Featured cards, active navigation items, focused form inputs. Creates the optical vibration effect of complementary colors slightly offset — Moscoso's technique as UI element.

### 4. Swiss Divider (Precise Rule)
```css
.pattern-swiss-divider {
  width: 100%;
  height: 1px;
  background: var(--black);
  margin: 0;
}
.pattern-swiss-divider--accent {
  height: 3px;
  background: var(--gradient-acid);
}
```
**Use for:** Section dividers, card separators. Default is a precise 1px black line (pure Swiss). Accent variant adds psychedelic gradient for emphasis moments.

### 5. Warping Grid Hover
```css
.pattern-warp {
  display: grid;
  grid-template-columns: repeat(8, 1fr);
  gap: 2px;
}
.pattern-warp span {
  aspect-ratio: 1;
  background: var(--black);
  transition: transform 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
}
.pattern-warp:hover span:nth-child(odd) {
  transform: scale(1.3) rotate(2deg);
  background: var(--acid-magenta);
}
.pattern-warp:hover span:nth-child(even) {
  transform: scale(0.7) rotate(-2deg);
  background: var(--electric-cyan);
}
```
**Use for:** Decorative grid element on hero or portfolio sections. An 8×8 grid of squares that warps on hover — Swiss grid literally becoming psychedelic through interaction.

### 6. Concentric Rings (Op Art)
```css
.pattern-rings {
  background: repeating-radial-gradient(
    circle at center,
    var(--black) 0px,
    var(--black) 2px,
    transparent 2px,
    transparent 12px
  );
}
.pattern-rings--psychedelic {
  background: repeating-radial-gradient(
    circle at center,
    var(--acid-magenta) 0px,
    var(--acid-magenta) 2px,
    var(--electric-cyan) 2px,
    var(--electric-cyan) 4px,
    var(--acid-green) 4px,
    var(--acid-green) 6px,
    transparent 6px,
    transparent 18px
  );
}
```
**Use for:** Background decorative elements, portfolio section accents. Bridget Riley-inspired concentric rings. Default version is monochrome Swiss; psychedelic variant adds color vibration.

---

## Component Vocabulary

### Navigation
- **Position:** Fixed top, full-width, `background: rgba(255,255,255,0.95); backdrop-filter: blur(8px);`
- **Layout:** Logo left (NEEDLEWERK in Space Grotesk 700, ALL-CAPS, letter-spacing: 0.08em), nav links right
- **Links:** Inter 500, 13px, ALL-CAPS, letter-spacing: 0.1em, color: var(--black)
- **Hover:** Text gets `background: var(--gradient-acid); -webkit-background-clip: text; -webkit-text-fill-color: transparent;`
- **Active:** 3px bottom border in var(--acid-magenta)
- **Border:** 1px solid var(--light-gray) bottom
- **Height:** 72px, items vertically centered
- **Book Now CTA:** Right-most, `background: var(--black); color: var(--white); padding: 10px 24px;` On hover: `background: var(--gradient-acid);`

### Hero Section
- **Background:** var(--white) — always white
- **Layout:** Full-bleed within max-width, 12-column grid
- **Typography:** H1 in Space Grotesk 700, clamp(3rem, 8vw, 7rem), with gradient text fill (pattern-acid-text)
- **Subheadline:** Inter 300, 1.25rem, color: var(--mid-gray), max-width: 50ch
- **Decorative element:** Pattern-warp grid (8×8 squares) positioned in one grid column, providing the Swiss-to-psychedelic interaction moment
- **CTA:** Primary button (see Buttons below)
- **Section padding:** 120px top, 96px bottom

### Cards
- **Background:** var(--white) or var(--pale-gray)
- **Border:** 1px solid var(--light-gray)
- **Padding:** 32px
- **Hover:** Border shifts to var(--black); a 3px gradient bottom-border appears (var(--gradient-acid))
- **Title:** Space Grotesk 600, 1.5rem
- **Metadata:** Inter 300, 12px, ALL-CAPS, letter-spacing: 0.15em, var(--mid-gray)
- **No border-radius.** Sharp corners only — Swiss precision.

### Buttons
- **Primary:** `background: var(--black); color: var(--white); padding: 14px 32px; border: none; font: 600 0.8125rem/1 Inter; text-transform: uppercase; letter-spacing: 0.12em;`
  - Hover: `background: var(--gradient-acid); color: var(--black);`
- **Secondary:** `background: transparent; color: var(--black); border: 2px solid var(--black); padding: 12px 30px;` same font treatment
  - Hover: `border-color: var(--acid-magenta); color: var(--acid-magenta);`
- **Ghost:** Text-only with underline, hover applies gradient text
- **No border-radius.** Sharp rectangular buttons only.

### Section Dividers
- Between major sections: 1px solid var(--light-gray), full-width
- Between subsections: 1px solid var(--light-gray), width constrained to content area
- Accent dividers (between key sections like hero→content): 3px height, var(--gradient-acid), full-width

### Footer
- **Background:** var(--black) — inverted from the white site
- **Text:** var(--white) for primary, var(--mid-gray) for secondary
- **Layout:** 12-column grid matching site grid. Logo + tagline left, nav links center, contact right
- **Top border:** 3px var(--gradient-acid) — the psychedelic strip transitioning to dark
- **Typography:** Same system but inverted colors. Navigation links in var(--white), hover applies gradient text
- **Bottom bar:** var(--mid-gray) text, copyright + legal links, 12px

---

## Provocative Design Moves

1. **Gradient text on Swiss grid:** Headlines use acid gradient fills but are set in rigid ALL-CAPS tracking with mathematical grid alignment. The text is psychedelic; the placement is clinical.

2. **Moiré section backgrounds:** Overlapping 0° and 3° line grids create subtle optical shimmer — Swiss grid lines producing psychedelic interference patterns. Entirely CSS, entirely mathematical.

3. **Warping grid interaction:** An 8×8 grid of black squares that distort into colorful chaos on hover — the moment where Swiss order literally transforms into psychedelia through user interaction.

4. **Vibrating complementary borders:** Cards and focus states use offset colored shadows (magenta + cyan + green) creating the Victor Moscoso vibrating-color effect. Precision-placed optical chaos.

5. **Inverted typography scale:** Section headers (H2) are TINY (0.875rem) but LOUD (ALL-CAPS, extreme letter-spacing). Body text is larger. This inverts conventional hierarchy — a Swiss move that feels almost clinical, almost institutional.

6. **White space as aggression:** While every tattoo studio uses dark, moody backgrounds, NEEDLEWERK is aggressively WHITE. The white space isn't calm — it's confrontational, surgical. Psychedelic color hits harder against white than it ever could against black.

7. **Flash sheet as specimen grid:** Flash designs displayed in a scientific specimen grid with taxonomy-style labels (style, size, price) — treating tattoo art with the clinical precision of a Swiss design manual.

---

## Page Assignments

### Page 1: Home
Grid-locked hero with NEEDLEWERK in giant gradient text. Studio philosophy as typographic manifesto (short, punchy, Swiss-precise). Featured artist spotlight card. Booking CTA. 8×8 warping grid as decorative element. Sections: Hero → Philosophy statement → Featured Artists (3-card grid) → Studio Stats (numbers in big type) → CTA strip → Footer.

### Page 2: Artists
Artist profiles in strict 3-column grid. Each card: large portrait area (CSS gradient placeholder), name in Space Grotesk, specialty in metadata type, brief bio. Hover reveals vibrating border. Page intro: tiny ALL-CAPS header + brief copy. Sections: Header → Artist Grid (6 artists) → Guest Artist Callout → Footer.

### Page 3: Portfolio
Gallery organized by style categories (Blackwork, Color Realism, Geometric, Traditional) with tabbed/filtered navigation. Images as CSS gradient placeholders in rigid columns. On hover, cards get vibrating border + slight scale. Swiss category labels. Sections: Header → Style Filter Bar → Gallery Grid → Load More → Footer.

### Page 4: Flash
Available flash designs as scientific specimen grid. Each item: gradient placeholder, taxonomy label (style, size, placement, price), availability indicator. Collector's grid feel. Sections: Header → Availability Note → Specimen Grid (12+ items) → Walk-in Info → Footer.

### Page 5: Booking
Consultation request form with Swiss precision. Clean form fields, black borders, gradient focus states. Deposit info, preparation guidelines, aftercare preview. Sections: Header → How It Works (numbered steps) → Consultation Form → Deposit & Pricing Info → What to Expect → Footer.

### Page 6: Aftercare
Detailed healing instructions in structured, clinical format. Timeline-based layout (Day 1-3, Week 1-2, Month 1-3). Product recommendations as cards. Touch-up policy. Sections: Header → Healing Timeline → Do's and Don'ts (two-column) → Product Recommendations (card grid) → Touch-Up Policy → Footer.

### Page 7: Contact
Location with hours, clean info layout. Walk-in vs appointment guidance. Age policy. Parking. Map placeholder as moiré pattern background. Sections: Header → Location Info (grid: address/hours left, policies right) → Map Placeholder → FAQ Accordion → Footer.

---

## Technical Rules

- **Self-contained HTML** files with embedded `<style>` blocks
- **Google Fonts** via CDN `<link>` tag (Inter + Space Grotesk)
- **CSS-only interactions:** hover, focus, transitions — no JavaScript
- **No external images:** All visual elements via CSS gradients, patterns, SVG, and emoji/unicode
- **Sharp corners everywhere:** `border-radius: 0` on all elements. Swiss precision = no rounded corners.
- **Desktop-first** with responsive breakpoints at 1024px (tablet) and 640px (mobile)
- **Each file viewable standalone** in a browser
- **Gradient placeholder for images:** Use `background: var(--gradient-acid);` or `background: var(--gradient-sunset);` as placeholder for portfolio/artist images, with aspect-ratio constraints
