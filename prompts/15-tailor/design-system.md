# КРАСНЫЙ ПОРТНОЙ (Krasniy Portnoy) — "The Red Tailor"
## Design System — Constructivist Propaganda Tailoring

---

## Concept

A bespoke tailoring atelier website conceived as Constructivist propaganda. Every page is a manifesto. The craft of tailoring is reframed as revolutionary act — scissors as weapons of class liberation, the measuring tape as tool of precision revolution, the suit as uniform of the new order.

Visual language draws from Rodchenko's photomontage, El Lissitzky's dynamic diagonals, Stepanova's textile geometries. **Cream/off-white dominant backgrounds** — the drama comes from composition, typography, and bold red+black accents, not dark backgrounds. Think propaganda posters pinned to plaster walls.

**Brand Name:** КРАСНЫЙ ПОРТНОЙ (Krasniy Portnoy) — "The Red Tailor"
**Tagline:** "Every Stitch a Declaration. Every Suit a Revolution."

---

## Pages

1. **Home** — "The Manifesto"
2. **Services** — "The Programme"
3. **Process** — "The Method"
4. **Fabrics** — "The Arsenal"
5. **Pricing** — "The Five-Year Plan"
6. **About** — "The Collective"
7. **Contact** — "Join the Movement"

---

## Palette

Cream-dominant with revolutionary red and black accents. The palette of a propaganda poster on aged paper.

```css
:root {
  /* Primary — Backgrounds */
  --cream:           #F5F0E8;
  --cream-light:     #FAF7F2;
  --cream-warm:      #EDE7DB;

  /* Accent — Revolutionary Red */
  --red:             #CC1A1A;
  --red-dark:        #991111;
  --red-light:       #E84242;

  /* Accent — Constructivist Black */
  --black:           #1A1A1A;
  --black-soft:      #2D2D2D;
  --charcoal:        #444444;

  /* Utility */
  --paper:           #F2EDE3;
  --ink:             #1A1A1A;
  --pencil:          #888880;
  --rule:            #D4CFC5;
  --highlight:       #CC1A1A;

  /* Semantic */
  --bg-primary:      var(--cream);
  --bg-secondary:    var(--cream-warm);
  --bg-accent:       var(--red);
  --bg-dark:         var(--black);
  --text-primary:    var(--black);
  --text-secondary:  var(--charcoal);
  --text-muted:      var(--pencil);
  --text-on-red:     var(--cream-light);
  --text-on-dark:    var(--cream-light);
  --border:          var(--rule);
  --border-bold:     var(--black);
}
```

### Usage Rules
- **80%+ cream/off-white** — backgrounds, negative space
- **15% black** — text, lines, geometric shapes
- **5% red** — accents, highlights, call-to-action, diagonal bars
- Red on cream: headlines, prices, buttons, diagonal slashes
- Black on cream: body text, borders, structural elements
- Full-red or full-black panels: used SPARINGLY (max 1 per page) for impact

---

## Typography

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Oswald:wght@400;500;600;700&family=Playfair+Display:ital,wght@0,400;0,700;1,400&family=Source+Serif+4:ital,wght@0,400;0,600;1,400&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
```

```css
:root {
  /* Display — Propaganda headlines */
  --font-display: 'Oswald', 'Arial Narrow', sans-serif;

  /* Serif — Elegant body, manifesto prose */
  --font-body: 'Source Serif 4', 'Georgia', serif;

  /* Accent — Tailoring details, prices */
  --font-accent: 'Playfair Display', 'Georgia', serif;

  /* Mono — Technical specs, measurements */
  --font-mono: 'JetBrains Mono', 'SF Mono', monospace;
}
```

### Type Scale

| Role | Font | Size | Weight | Transform | Spacing |
|------|------|------|--------|-----------|---------|
| Hero headline | Oswald | 6rem–8rem | 700 | UPPERCASE | 0.08em |
| Section headline | Oswald | 3rem–4rem | 600 | UPPERCASE | 0.12em |
| Subhead | Playfair Display | 1.5rem | 400 italic | None | 0.02em |
| Body | Source Serif 4 | 1.05rem | 400 | None | normal |
| Caption | Source Serif 4 | 0.85rem | 400 | None | 0.01em |
| Label/Tag | Oswald | 0.75rem | 500 | UPPERCASE | 0.15em |
| Price | Playfair Display | 2rem | 700 | None | 0.02em |
| Code/Spec | JetBrains Mono | 0.8rem | 400 | None | normal |

### Typography Rules
- Headlines: ALWAYS Oswald, ALWAYS uppercase, ALWAYS tracked wide
- Red headlines on cream for impact; black headlines for structural
- Diagonal text rotated -12° to -20° for propaganda energy
- Body text stays horizontal, legible, Source Serif 4
- Pull quotes in Playfair Display italic, oversized, with red quotation marks

---

## Grid & Layout

### Base Grid
```css
.layout {
  display: grid;
  grid-template-columns: repeat(12, 1fr);
  gap: 24px;
  max-width: 1440px;
  margin: 0 auto;
  padding: 0 60px;
}
```

### Constructivist Principles
- **Asymmetric layouts** — never center-balanced. Content pushes to edges.
- **Diagonal overlays** — CSS transforms for angled bars, text, and dividers
- **Broken grid** — elements intentionally overlap, bleed past columns
- **White space as weapon** — large empty cream areas create tension
- **Z-composition** — eye travels diagonally across each section

### Diagonal System
```css
.diagonal-bar {
  transform: rotate(-12deg);
  transform-origin: left center;
}

.diagonal-text {
  transform: rotate(-15deg);
  display: inline-block;
}

.diagonal-section {
  clip-path: polygon(0 8%, 100% 0, 100% 92%, 0 100%);
}

.wedge-divider {
  width: 100%;
  height: 80px;
  background: var(--red);
  clip-path: polygon(0 0, 100% 40%, 100% 100%, 0 60%);
}
```

---

## Pattern System

### Constructivist Grid Pattern
```css
.pattern-grid {
  background-image:
    linear-gradient(var(--rule) 1px, transparent 1px),
    linear-gradient(90deg, var(--rule) 1px, transparent 1px);
  background-size: 48px 48px;
}
```

### Diagonal Stripes
```css
.pattern-stripes {
  background-image: repeating-linear-gradient(
    -45deg,
    transparent,
    transparent 10px,
    var(--red) 10px,
    var(--red) 12px
  );
}
```

### Propaganda Dots (halftone effect)
```css
.pattern-halftone {
  background-image: radial-gradient(
    circle, var(--black) 1px, transparent 1px
  );
  background-size: 8px 8px;
  opacity: 0.08;
}
```

### Geometric Accent Border
```css
.border-constructivist {
  border: 3px solid var(--black);
  position: relative;
}
.border-constructivist::before {
  content: '';
  position: absolute;
  top: -6px;
  left: -6px;
  right: -6px;
  bottom: -6px;
  border: 1px solid var(--red);
  pointer-events: none;
}
```

### Red Wedge Accent
```css
.red-wedge {
  position: relative;
}
.red-wedge::after {
  content: '';
  position: absolute;
  top: 0;
  right: -20px;
  width: 60px;
  height: 100%;
  background: var(--red);
  clip-path: polygon(40% 0, 100% 0, 60% 100%, 0 100%);
}
```

---

## Component Vocabulary

### 1. Propaganda Banner
Full-width cream bar with oversized Oswald text, red accents. Diagonal red stripe behind.
```
┌──────────────────────────────────────────┐
│  ▓▓▓ EVERY STITCH A DECLARATION ▓▓▓     │
│  ///  [red diagonal stripe underneath]   │
└──────────────────────────────────────────┘
```

### 2. Service Card — "Decree"
Black border, cream fill, Oswald header, Source Serif description. Small red triangle accent in corner.
```
┌─────────────────────┐
│ ◢ RED               │
│ BESPOKE SUIT        │
│ ─────               │
│ The complete         │
│ revolutionary        │
│ garment...           │
│         [ENLIST →]   │
└─────────────────────┘
```

### 3. Process Step — "Order of Operations"
Numbered with oversized Oswald numbers in red, horizontal rule, descriptive text. Arranged in a staggered diagonal.

### 4. Fabric Swatch Card
Photo with high-contrast treatment (Rodchenko style), cream caption bar, diagonal label.

### 5. Pricing Table — "Five-Year Plan"
Columns with Oswald headers, red dividers, Playfair prices. Most prominent tier has red background with cream text.

### 6. Testimonial — "Comrade's Report"
Oversized red quotation marks, Playfair italic text, small Oswald attribution.

### 7. CTA Button — "Mobilization Order"
```css
.btn-primary {
  background: var(--red);
  color: var(--cream-light);
  font-family: var(--font-display);
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.15em;
  padding: 16px 40px;
  border: none;
  position: relative;
  clip-path: polygon(0 0, calc(100% - 8px) 0, 100% 8px, 100% 100%, 8px 100%, 0 calc(100% - 8px));
}

.btn-secondary {
  background: transparent;
  color: var(--black);
  font-family: var(--font-display);
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.15em;
  padding: 14px 38px;
  border: 3px solid var(--black);
}
```

### 8. Navigation — "Directorate"
Horizontal bar, Oswald uppercase links, red active state underline at diagonal angle.

### 9. Footer — "Central Committee"
Black background, cream text, geometric grid layout, red accent lines.

---

## Provocative Design Moves

1. **The Red Wedge** — El Lissitzky's iconic red triangle appears as a recurring motif: corner accents, section dividers, hover states
2. **Diagonal Text Overlay** — Key phrases rotated -15° overlaid on photos/sections like propaganda slogans stamped on posters
3. **Photomontage Hero** — Hero images use high-contrast black-and-white photos with red geometric overlays (Rodchenko technique)
4. **Manifest Numbering** — Oversized red numbers (01-07) for process steps, like revolutionary decrees
5. **Broken Borders** — Elements bleed past their containers; content escapes grid to create dynamism
6. **Stamp/Seal Motif** — Circular stamp-like elements with "APPROVED" or "CERTIFIED" in Oswald, rotated slightly
7. **Constructivist Collage** — Mix of photo cutouts, geometric shapes, and text at different angles
8. **The Diagonal Rule** — At least ONE diagonal element per viewport height
9. **Revolutionary Scroll** — As user scrolls, diagonal bars and geometric shapes animate in from edges
10. **Counter-Propaganda** — Tooltips and hover states reveal "classified" tailoring details

---

## Page Assignments

### Home — "The Manifesto"
- Photomontage hero: high-contrast tailoring photo with red geometric overlays
- Diagonal propaganda banner with tagline
- Three "decree" cards for key services
- Full-width diagonal-divided section with atelier philosophy
- Testimonial from "comrade" clients
- Red CTA wedge: "JOIN THE MOVEMENT"

### Services — "The Programme"
- Grid of service cards as "decrees," each with red triangle accents
- Diagonal section dividers between service tiers
- Oversized Oswald service names, Source Serif descriptions
- Staggered asymmetric layout (not uniform grid)

### Process — "The Method"
- Numbered decree steps (01–07) in oversized red Oswald
- Staggered diagonal layout — each step offset from the last
- Black-and-white process photos with red overlay accents
- Timeline rendered as diagonal ascending line

### Fabrics — "The Arsenal"
- Grid of fabric swatches with Rodchenko-style photo treatment
- Diagonal label overlays on each swatch
- Filter controls styled as propaganda toggles
- Category headers in red diagonal bars

### Pricing — "The Five-Year Plan"
- Three-column pricing styled as propaganda posters
- Featured tier has red background with cream text
- Prices in Playfair Display, large and commanding
- Inclusions listed as "provisions" with checkmarks in red

### About — "The Collective"
- Team photos in Rodchenko photomontage style (high contrast, geometric crops)
- Diagonal timeline of atelier history
- Manifesto-style mission statement in oversized Playfair italic
- Geometric accent shapes framing content

### Contact — "Join the Movement"
- Form styled as "enlistment form" with constructivist borders
- Large diagonal red bar across top with "ENLIST" text
- Map (if used) with red pin markers
- Contact details in mono font, styled as dispatch coordinates

---

## Technical Rules

1. **Cream backgrounds by default** — `background: var(--cream)` on body. Dark sections are EXCEPTIONS.
2. **Max one dark/red panel per page** — restraint creates impact
3. **Diagonal elements** — use CSS transforms, not images. `transform: rotate(-12deg)` standard.
4. **Photos** — apply `filter: grayscale(100%) contrast(1.3)` for Rodchenko effect, with red overlay via `mix-blend-mode`
5. **Line-height** — body text 1.65, headlines 1.0–1.1
6. **Border-radius: 0** everywhere. Constructivism has no curves.
7. **Clip-path** over border-radius for geometric shapes
8. **Minimum touch target** — 44px despite aggressive typography
9. **Responsive** — diagonals reduce angle on mobile (-8° vs -15°), text sizes scale down proportionally
10. **Animation** — minimal, purposeful. Elements slide in from diagonal directions. No bounce, no ease-out. `cubic-bezier(0.25, 0, 0.2, 1)` for sharp movements.
11. **Print styles** — remove diagonals, normalize to black-on-white
12. **Accessibility** — all red text on cream must pass WCAG AA (our red #CC1A1A on #F5F0E8 = 5.2:1 ✓)
