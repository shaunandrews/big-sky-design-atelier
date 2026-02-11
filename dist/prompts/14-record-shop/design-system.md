# Reel Noir Records — Design System

> "Create a record shop website through Saul Bass's title sequence aesthetic crossed with film noir atmosphere. Bold cut-paper shapes, dramatic diagonals, limited palette (black, cream, vermillion). Every album displayed like a movie poster. Vertigo spirals as loading states, Anatomy of a Murder's dismembered typography as section headers. High contrast, deep shadows, typographic drama. The shop as cinema."

**Brand Name:** Reel Noir Records
**Tagline:** "Every record tells a story. Every story deserves a title sequence."

---

## Concept

The website treats vinyl records as cinema. Each album is presented like a film poster — bold typography, dramatic composition, a sense of narrative tension. The visual language draws from two sources:

1. **Saul Bass's title sequences** — cut-paper shapes, bold diagonals, fragmented typography, geometric abstraction, the marriage of graphic design and motion
2. **Film noir atmosphere** — high contrast, deep shadows cast across light surfaces, venetian blind stripe patterns, dramatic angles, the tension between what's seen and hidden

The palette is deliberately restrained: an off-white/cream ground with sharp black and vermillion accents. This is NOT a dark site — it's a light, airy canvas where dramatic graphic elements create tension through contrast. Think of a white gallery wall where bold black and red posters command attention.

---

## Palette

White-dominant with bold accents. The drama comes from restraint — large areas of cream punctuated by sharp black and vermillion.

```css
:root {
  /* Ground */
  --color-cream:        #FAF7F2;   /* Primary background — warm white */
  --color-white:        #FFFFFF;   /* Cards, overlays */
  --color-paper:        #F0EDE6;   /* Subtle alternate sections */

  /* Drama */
  --color-black:        #1A1A1A;   /* Primary text, bold shapes */
  --color-ink:          #2D2D2D;   /* Body text */
  --color-charcoal:     #4A4A4A;   /* Secondary text */

  /* Accent */
  --color-vermillion:   #D4230E;   /* Primary accent — Saul Bass red */
  --color-vermillion-dark: #A81B0B; /* Hover/active state */
  --color-vermillion-light: #F2D4D0; /* Subtle tint for backgrounds */

  /* Supporting */
  --color-smoke:        #E8E5DE;   /* Borders, dividers */
  --color-shadow:       rgba(26, 26, 26, 0.08); /* Soft shadows */
  --color-shadow-deep:  rgba(26, 26, 26, 0.20); /* Dramatic shadows */

  /* Semantic */
  --color-bg:           var(--color-cream);
  --color-text:         var(--color-ink);
  --color-heading:      var(--color-black);
  --color-accent:       var(--color-vermillion);
  --color-border:       var(--color-smoke);
}
```

### Usage Rules
- **80%+ cream/white** — backgrounds, breathing room
- **15% black** — typography, shapes, graphic elements
- **5% vermillion** — accent highlights, CTAs, dramatic moments
- Never use vermillion for large background areas — it's the spark, not the fire
- Black shapes on cream create the Saul Bass cut-paper effect
- Vermillion appears as surprise — a price tag, a "New" badge, a diagonal slash

---

## Typography

<link href="https://fonts.googleapis.com/css2?family=DM+Serif+Display:ital@0;1&family=Inter:wght@400;500;600;700&family=Space+Mono:wght@400;700&display=swap" rel="stylesheet">

```css
:root {
  /* Type Scale */
  --font-display:   'DM Serif Display', Georgia, serif;
  --font-body:      'Inter', -apple-system, sans-serif;
  --font-mono:      'Space Mono', 'SF Mono', monospace;

  /* Sizes */
  --text-hero:      clamp(4rem, 8vw, 8rem);
  --text-h1:        clamp(2.5rem, 5vw, 4.5rem);
  --text-h2:        clamp(1.75rem, 3vw, 2.5rem);
  --text-h3:        clamp(1.25rem, 2vw, 1.5rem);
  --text-body:      1rem;
  --text-small:     0.875rem;
  --text-caption:   0.75rem;

  /* Line Heights */
  --leading-tight:  1.1;
  --leading-snug:   1.3;
  --leading-normal: 1.6;

  /* Letter Spacing */
  --tracking-tight:  -0.02em;
  --tracking-normal:  0;
  --tracking-wide:    0.08em;
  --tracking-ultra:   0.2em;
}
```

### Type Roles
- **DM Serif Display** — Headlines, album titles, section headers. Used large, often with dramatic letter-spacing or rotated. This is our "movie title" font.
- **Inter** — Body text, navigation, UI elements. Clean and legible at all sizes.
- **Space Mono** — Prices, catalog numbers, metadata, timestamps. The "credits" font — like end-of-film technical details.

### Dismembered Typography (Section Headers)
Inspired by Anatomy of a Murder: section headers are broken apart, with individual words or letters offset, rotated, or separated by graphic elements.

```css
.section-header--dismembered {
  font-family: var(--font-display);
  font-size: var(--text-h1);
  line-height: var(--leading-tight);
  color: var(--color-black);
  text-transform: uppercase;
  letter-spacing: var(--tracking-wide);
}

.section-header--dismembered span {
  display: inline-block;
}

.section-header--dismembered span:nth-child(odd) {
  transform: translateY(-0.1em) rotate(-2deg);
  color: var(--color-vermillion);
}

.section-header--dismembered span:nth-child(even) {
  transform: translateY(0.15em) rotate(1deg);
}
```

---

## Grid & Layout

```css
:root {
  --grid-columns:   12;
  --grid-gutter:    24px;
  --grid-margin:    clamp(24px, 5vw, 80px);
  --max-width:      1400px;

  /* Spacing Scale */
  --space-xs:   4px;
  --space-sm:   8px;
  --space-md:   16px;
  --space-lg:   32px;
  --space-xl:   64px;
  --space-2xl:  128px;

  /* Diagonal angle */
  --angle:      -5deg;
  --angle-steep: -12deg;
}

.container {
  max-width: var(--max-width);
  margin: 0 auto;
  padding: 0 var(--grid-margin);
}
```

### Diagonal Composition
Saul Bass used dramatic angles. Sections can break the grid with rotated containers:

```css
.diagonal-section {
  transform: rotate(var(--angle));
  margin: var(--space-2xl) calc(var(--grid-margin) * -1);
  padding: var(--space-2xl) var(--grid-margin);
}

.diagonal-section > * {
  transform: rotate(calc(var(--angle) * -1)); /* Counter-rotate content */
}
```

### Layout Patterns
1. **Full-bleed hero** — Edge-to-edge with diagonal cut-paper shapes
2. **Asymmetric two-column** — 7/5 or 8/4 splits, never centered
3. **Poster grid** — Album cards in a masonry-like layout
4. **Venetian blind** — Horizontal stripe overlays on images

---

## Pattern System

### Cut-Paper Shapes
Bold geometric shapes that float over or behind content:

```css
.shape-circle {
  width: 200px;
  height: 200px;
  border-radius: 50%;
  background: var(--color-vermillion);
  position: absolute;
}

.shape-diagonal {
  width: 100%;
  height: 120px;
  background: var(--color-black);
  clip-path: polygon(0 40%, 100% 0, 100% 60%, 0 100%);
}

.shape-arm {
  /* Anatomy of a Murder silhouette-inspired */
  width: 60px;
  height: 200px;
  background: var(--color-black);
  border-radius: 30px 30px 0 0;
  transform: rotate(25deg);
}
```

### Venetian Blind Pattern
Film noir's signature lighting effect:

```css
.venetian-blind {
  background: repeating-linear-gradient(
    0deg,
    transparent 0px,
    transparent 8px,
    rgba(26, 26, 26, 0.15) 8px,
    rgba(26, 26, 26, 0.15) 12px
  );
}
```

### Vertigo Spiral (Loading State)

```css
@keyframes vertigo-spin {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

.loader-vertigo {
  width: 80px;
  height: 80px;
  border-radius: 50%;
  background: conic-gradient(
    from 0deg,
    var(--color-cream) 0deg,
    var(--color-black) 60deg,
    var(--color-cream) 120deg,
    var(--color-black) 180deg,
    var(--color-cream) 240deg,
    var(--color-black) 300deg,
    var(--color-cream) 360deg
  );
  animation: vertigo-spin 3s linear infinite;
}

.loader-vertigo::after {
  content: '';
  position: absolute;
  inset: 15%;
  border-radius: 50%;
  background: conic-gradient(
    from 30deg,
    var(--color-cream) 0deg,
    var(--color-vermillion) 60deg,
    var(--color-cream) 120deg,
    var(--color-vermillion) 180deg,
    var(--color-cream) 240deg,
    var(--color-vermillion) 300deg,
    var(--color-cream) 360deg
  );
}
```

### Halftone Dots (Print texture)

```css
.halftone {
  background-image: radial-gradient(
    circle,
    var(--color-black) 1px,
    transparent 1px
  );
  background-size: 8px 8px;
  opacity: 0.06;
}
```

---

## Component Vocabulary

### Album Card (The Movie Poster)
Each album is a film poster. Bold title treatment, dramatic layout.

```
┌─────────────────────────┐
│                         │
│    [Album Art]          │  ← Full bleed, slight shadow
│    with diagonal        │
│    vermillion slash     │
│                         │
├─────────────────────────┤
│  ARTIST NAME            │  ← Space Mono, uppercase, tracked wide
│  Album Title            │  ← DM Serif Display, large
│  $24.99  ●  Vinyl / LP  │  ← Mono price + dot separator
│                         │
│  [ADD TO CART ↗]        │  ← Black button, vermillion on hover
└─────────────────────────┘
```

### Navigation
Minimal, cinematic. Think opening credits.

```css
.nav {
  font-family: var(--font-body);
  font-size: var(--text-small);
  text-transform: uppercase;
  letter-spacing: var(--tracking-wide);
  display: flex;
  justify-content: space-between;
  padding: var(--space-lg) var(--grid-margin);
  border-bottom: 2px solid var(--color-black);
}

.nav-link {
  color: var(--color-charcoal);
  text-decoration: none;
  position: relative;
}

.nav-link:hover {
  color: var(--color-vermillion);
}

.nav-link::after {
  content: '';
  position: absolute;
  bottom: -4px;
  left: 0;
  width: 0;
  height: 2px;
  background: var(--color-vermillion);
  transition: width 0.3s ease;
}

.nav-link:hover::after {
  width: 100%;
}
```

### Hero Section
Full-width. Giant serif headline broken across lines. Black cut-paper shapes floating. A vermillion circle anchoring the composition.

### Price Badge
```css
.price-badge {
  font-family: var(--font-mono);
  font-weight: 700;
  font-size: var(--text-body);
  color: var(--color-white);
  background: var(--color-vermillion);
  padding: var(--space-sm) var(--space-md);
  transform: rotate(-3deg);
  display: inline-block;
}
```

### Event Listing
Film-credits style: date left-aligned in mono, event name in serif, time right-aligned.

### Search Bar
Spotlight effect — a bright white bar on the cream background with a deep shadow, like a shaft of light through a window blind.

---

## Provocative Design Moves

1. **The Vertigo Scroll** — As users scroll, a faint spiral pattern follows the viewport center, barely visible, creating subliminal unease
2. **Dismembered Navigation** — On mobile, the hamburger menu opens with letters of "MENU" scattered and then assembling, Anatomy-of-a-Murder style
3. **Shadow Play** — Album cards cast long diagonal shadows that shift based on scroll position, mimicking venetian blind light movement
4. **The Red Slash** — Sale items get a dramatic vermillion diagonal slash across the card, like a censor mark or film splice
5. **Title Sequence Transitions** — Page transitions use bold geometric shapes that wipe across the screen, Saul Bass style
6. **Rotating Record** — Hover on album art causes it to spin slowly, with grooves visible — the record plays in your imagination
7. **Credits Roll Footer** — The footer scrolls like end credits: staff names, address, hours in centered mono type rolling upward
8. **Film Grain Overlay** — A subtle animated noise texture over hero images gives everything a 35mm film quality
9. **Specimen Display** — New Arrivals section shows one album HUGE — full-width, poster-scale — before the grid. The featured act.
10. **Spiral Search** — The search results radiate outward from center in a Vertigo spiral pattern before settling into a grid

---

## Page Assignments

### Home
- Hero: Giant dismembered headline "REEL NOIR RECORDS" with floating cut-paper shapes
- Featured album: Full-width poster treatment
- New Arrivals: Horizontal scroll of album cards
- Events preview: Film-credits style listing
- About teaser: Diagonal section with venetian blind overlay

### Shop
- Filter bar: Horizontal, minimal, uppercase mono
- Album grid: 3-4 columns of poster-style cards
- Sidebar: Genre list styled as a film program
- Sort controls: Understated, top-right

### New Arrivals
- Hero: Single massive featured album (the premiere)
- Timeline: Albums arranged by arrival date, film-credits style
- "Coming Soon" section with teaser silhouettes

### Sell & Trade
- Bold headline with Anatomy-style dismembered type
- Step-by-step process with numbered circles (vermillion)
- Condition guide with dramatic before/after contrast
- Drop-off form: Clean, minimal, spotlight-lit input fields

### Events
- Calendar in film-schedule format
- Each event: poster-style card with date, artist, description
- Past events: Faded to grayscale with venetian blind overlay

### About
- Story told in chapter format with large serif pull quotes
- Team photos with noir lighting treatment
- Store photos with film grain overlay
- Timeline of shop history as film credits

### Contact
- Minimal: address, hours, form
- Map with custom noir styling (grayscale + vermillion pins)
- Hours displayed as showtimes: "NOW SHOWING: Monday–Saturday, 10am–8pm"

---

## Technical Rules

1. **Performance** — No web fonts above 200KB total. Subset if necessary.
2. **Animations** — All animations respect `prefers-reduced-motion`. Spiral and diagonal effects become static.
3. **Contrast** — Minimum WCAG AA. Black on cream exceeds requirements. Vermillion on cream must be tested — use only for large text or decorative elements, not body text.
4. **Responsive** — Mobile-first. Diagonal effects reduce on small screens. Album grid collapses to 1-2 columns.
5. **Images** — Album art in WebP with JPEG fallback. Lazy load below fold. Art direction via `<picture>` element.
6. **Print** — Vermillion maps to black for print. Remove diagonal transforms. Simple grid.
7. **Dark mode** — Not supported initially. The cream-on-drama aesthetic IS the brand. If added later, invert cream→deep charcoal, keep vermillion.
8. **Z-index scale** — `--z-base: 0`, `--z-shapes: 10`, `--z-content: 20`, `--z-nav: 100`, `--z-modal: 200`.
9. **Border radius** — 0px everywhere. Sharp edges only. This is cut paper, not rounded corners.
10. **Shadows** — Use angled box-shadows (offset-x larger than offset-y) to create diagonal shadow effects consistent with noir lighting.

```css
.card-shadow {
  box-shadow: 12px 6px 0 var(--color-shadow-deep);
}
```
