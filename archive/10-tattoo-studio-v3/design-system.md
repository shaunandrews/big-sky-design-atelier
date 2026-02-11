# Design System — NEEDLE & GRID

## Concept

**NEEDLE & GRID** is a tattoo studio where Swiss International Typographic Style collides with psychedelic art. Müller-Brockmann's mathematical grids contain swirling gradients and optical illusions. The background is WHITE — always white. Color enters only through gradient fills, borders, and interactive states. Every element is grid-locked; every color vibrates. The tension between absolute order and hallucinogenic chaos is the entire brand.

**Brand Name:** NEEDLE & GRID

---

## Palette

WHITE-dominant. Psychedelic color lives in gradients and accents, never in backgrounds.

```css
:root {
  /* Backgrounds */
  --bg-primary: #FFFFFF;
  --bg-secondary: #F5F5F5;
  --bg-card: #FAFAFA;

  /* Text */
  --text-primary: #0A0A0A;
  --text-secondary: #4A4A4A;
  --text-muted: #8A8A8A;
  --text-inverse: #FFFFFF;

  /* Swiss Black Structure */
  --black: #0A0A0A;
  --border: #E0E0E0;
  --border-heavy: #0A0A0A;
  --divider: #D0D0D0;

  /* Psychedelic Accent Palette */
  --acid-magenta: #FF00FF;
  --electric-cyan: #00FFFF;
  --acid-green: #39FF14;
  --hot-orange: #FF6B00;
  --deep-violet: #7B2FBE;
  --neon-pink: #FF1493;

  /* Gradient Definitions */
  --gradient-psychedelic: linear-gradient(135deg, #FF00FF, #00FFFF, #39FF14);
  --gradient-acid: linear-gradient(90deg, #FF00FF, #FF6B00, #39FF14, #00FFFF, #FF00FF);
  --gradient-warm: linear-gradient(135deg, #FF1493, #FF6B00, #FFD700);
  --gradient-cool: linear-gradient(135deg, #7B2FBE, #00FFFF, #39FF14);
  --gradient-vibrate: linear-gradient(90deg, #FF00FF, #00FF00);

  /* Functional */
  --success: #39FF14;
  --warning: #FF6B00;
  --error: #FF1493;
}
```

---

## Typography

**Primary (Swiss precision):** Inter — the modern web Helvetica. Clean, neutral, mathematical.
**Display (Impact moments):** Space Grotesk — geometric with slightly more personality for headings.
**Mono (Technical details):** JetBrains Mono — for metadata, prices, codes.

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;900&family=Space+Grotesk:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;700&display=swap" rel="stylesheet">
```

### Type Scale

| Role | Font | Weight | Size | Tracking | Transform |
|------|------|--------|------|----------|-----------|
| **Display / H1** | Space Grotesk | 700 | 72px / 4.5rem | -0.03em | uppercase |
| **Section / H2** | Space Grotesk | 600 | 42px / 2.625rem | -0.02em | uppercase |
| **Card Title / H3** | Inter | 700 | 24px / 1.5rem | -0.01em | uppercase |
| **Body** | Inter | 400 | 16px / 1rem | 0 | none |
| **Body Large** | Inter | 400 | 18px / 1.125rem | 0 | none |
| **Technical / Meta** | JetBrains Mono | 400 | 13px / 0.8125rem | 0.05em | uppercase |
| **Navigation** | Inter | 500 | 14px / 0.875rem | 0.12em | uppercase |
| **Button** | Inter | 600 | 14px / 0.875rem | 0.08em | uppercase |
| **Caption** | Inter | 400 | 13px / 0.8125rem | 0.02em | none |

---

## Grid & Layout

Based on Müller-Brockmann's modular grid system.

```css
/* Base unit: 8px */
--unit: 8px;

/* Page container */
--max-width: 1280px;
--page-padding: 64px; /* 8 units */

/* Section spacing */
--section-gap: 120px; /* 15 units */
--component-gap: 48px; /* 6 units */

/* Column grid: 12 columns, 24px gutter */
--columns: 12;
--gutter: 24px;

/* Responsive */
@media (max-width: 1024px) {
  --page-padding: 32px;
  --section-gap: 80px;
}
@media (max-width: 640px) {
  --page-padding: 20px;
  --section-gap: 60px;
  --columns: 4;
}
```

### Grid CSS

```css
.grid {
  display: grid;
  grid-template-columns: repeat(12, 1fr);
  gap: 24px;
  max-width: 1280px;
  margin: 0 auto;
  padding: 0 64px;
}

/* Common spans */
.col-3 { grid-column: span 3; }
.col-4 { grid-column: span 4; }
.col-6 { grid-column: span 6; }
.col-8 { grid-column: span 8; }
.col-12 { grid-column: span 12; }
```

---

## Pattern System

### 1. Psychedelic Gradient Text

Use for: Display headings, hero text, section titles.

```css
.gradient-text {
  background: linear-gradient(135deg, #FF00FF, #00FFFF, #39FF14);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

/* Animated version for hero */
.gradient-text-animate {
  background: linear-gradient(90deg, #FF00FF, #FF6B00, #39FF14, #00FFFF, #FF00FF);
  background-size: 300% 100%;
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  animation: gradient-shift 8s linear infinite;
}

@keyframes gradient-shift {
  0% { background-position: 0% 50%; }
  100% { background-position: 300% 50%; }
}
```

### 2. Vibrating Border (Moscoso Effect)

Use for: Cards on hover, active states, featured elements.

```css
.vibrating-border {
  position: relative;
  border: 3px solid #0A0A0A;
}

.vibrating-border::before,
.vibrating-border::after {
  content: '';
  position: absolute;
  inset: -6px;
  border: 2px solid #FF00FF;
  pointer-events: none;
}

.vibrating-border::after {
  inset: -10px;
  border-color: #00FFFF;
}
```

### 3. Swiss Grid Lines (Background Pattern)

Use for: Section backgrounds, subtle structural reinforcement.

```css
.swiss-grid-bg {
  background-image:
    linear-gradient(to right, #E0E0E0 1px, transparent 1px),
    linear-gradient(to bottom, #E0E0E0 1px, transparent 1px);
  background-size: calc(100% / 12) 48px;
}
```

### 4. Moiré Interference Pattern

Use for: Section dividers, decorative backgrounds on hover.

```css
.moire-pattern {
  background:
    repeating-linear-gradient(
      0deg,
      transparent,
      transparent 4px,
      #0A0A0A 4px,
      #0A0A0A 5px
    ),
    repeating-linear-gradient(
      3deg,
      transparent,
      transparent 4px,
      #0A0A0A 4px,
      #0A0A0A 5px
    );
  opacity: 0.15;
}
```

### 5. Gradient Orb (Floating Background Element)

Use for: Hero backgrounds, section accents — always behind content.

```css
.gradient-orb {
  position: absolute;
  width: 400px;
  height: 400px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(255,0,255,0.3), rgba(0,255,255,0.1), transparent 70%);
  filter: blur(60px);
  pointer-events: none;
  z-index: 0;
}
```

### 6. Psychedelic Divider

Use for: Between major sections.

```css
.psychedelic-divider {
  height: 4px;
  background: linear-gradient(90deg, #FF00FF, #FF6B00, #39FF14, #00FFFF, #7B2FBE);
  border: none;
  margin: 0;
}
```

### 7. Op Art Checker (Optical Distortion)

Use for: Hover states on portfolio thumbnails, decorative backgrounds.

```css
.op-art-checker {
  background:
    repeating-conic-gradient(#0A0A0A 0% 25%, transparent 0% 50%)
    0 0 / 20px 20px;
}
```

---

## Component Vocabulary

### Navigation

- Fixed top bar, white background, 2px black bottom border
- Logo "NEEDLE & GRID" in Space Grotesk 700, uppercase, tracking 0.08em
- Nav links in Inter 500, 14px, uppercase, tracking 0.12em, color: --text-secondary
- On hover: nav links get gradient text fill (psychedelic shift)
- Mobile: hamburger with full-screen overlay, gradient background
- CTA button "BOOK NOW" in nav — black fill, white text, gradient border on hover

### Hero Section

- Full viewport height, white background
- Display heading: massive Space Grotesk (72–96px), black, uppercase
- Key words get gradient text treatment
- Subtle gradient orb floating in background
- Grid lines visible as faint background pattern
- Swiss-style subtext in mono (JetBrains Mono), uppercase, muted
- Single bold CTA button

### Cards

- White background, 2px black border
- On hover: border gets vibrating color treatment (magenta + cyan offset borders)
- Image or gradient fill area at top
- Title in Inter 700 uppercase
- Body in Inter 400
- Metadata in JetBrains Mono, uppercase, muted, small
- Consistent padding: 32px

### Buttons

**Primary:**
```css
.btn-primary {
  background: #0A0A0A;
  color: #FFFFFF;
  font-family: 'Inter', sans-serif;
  font-weight: 600;
  font-size: 14px;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  padding: 16px 40px;
  border: 2px solid #0A0A0A;
  cursor: pointer;
  transition: all 0.3s;
}

.btn-primary:hover {
  background: transparent;
  color: #0A0A0A;
  border-image: linear-gradient(135deg, #FF00FF, #00FFFF) 1;
}
```

**Secondary:**
```css
.btn-secondary {
  background: transparent;
  color: #0A0A0A;
  font-family: 'Inter', sans-serif;
  font-weight: 600;
  font-size: 14px;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  padding: 16px 40px;
  border: 2px solid #0A0A0A;
  cursor: pointer;
  transition: all 0.3s;
}

.btn-secondary:hover {
  border-image: linear-gradient(135deg, #FF00FF, #00FFFF, #39FF14) 1;
  color: #7B2FBE;
}
```

**Accent/CTA:**
```css
.btn-accent {
  background: linear-gradient(135deg, #FF00FF, #00FFFF);
  color: #0A0A0A;
  font-family: 'Inter', sans-serif;
  font-weight: 700;
  font-size: 14px;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  padding: 16px 40px;
  border: none;
  cursor: pointer;
  transition: all 0.3s;
}

.btn-accent:hover {
  background: linear-gradient(135deg, #00FFFF, #39FF14);
  transform: translateY(-2px);
  box-shadow: 0 4px 20px rgba(255, 0, 255, 0.3);
}
```

### Section Dividers

Between major sections: psychedelic gradient line (4px) OR thick black rule (2px) alternating. Never both adjacent.

### Footer

- Black background (#0A0A0A)
- White text, grid layout (4 columns)
- Logo in gradient text
- Links in Inter 400, white, hover gradient
- Social links as monospaced text labels
- Bottom bar with copyright in JetBrains Mono, muted
- Psychedelic divider line above footer

---

## Provocative Design Moves

These are what make the design feel hand-crafted and un-AI-generated:

1. **Gradient text fills on headings** — Key words in hero and section titles get the psychedelic gradient, while surrounding text stays black. Creates the collision visually.

2. **Vibrating double-border on hover** — Cards get offset magenta and cyan borders creating a Moscoso-style optical vibration effect on hover. Feels alive.

3. **Swiss grid visible as background** — Faint grid lines show the mathematical structure, like an exposed skeleton. The order is visible.

4. **Moiré patterns as section transitions** — Where two content sections meet, overlapping line patterns create interference effects. Order creating chaos.

5. **Monospaced metadata everywhere** — Prices, dates, dimensions in JetBrains Mono uppercase with wide tracking. Clinical, scientific, Swiss.

6. **Gradient orbs that bleed through** — Soft, blurred gradient spheres float behind white content areas, giving a lysergic glow that seeps through the grid.

7. **Black-and-white photos with gradient overlay on hover** — Portfolio images are desaturated in their resting state. On hover, a psychedelic gradient wash animates across.

8. **Asymmetric grid breaks** — While the base grid is strict 12-column, occasionally one element bleeds into an adjacent column's space. Controlled chaos.

9. **Op art loading/empty states** — When content areas are loading or empty, they show subtle op-art patterns (checkerboard distortion) instead of blank space.

10. **Counter-clockwise gradient animation** — The hero gradient text shifts slowly in the opposite direction you'd expect. Subtle disorientation.

---

## Page Assignments

### 1. Home (`home.html`)
- Grid-locked hero with massive gradient-text heading: "NEEDLE & GRID"
- Studio philosophy as typographic manifesto (2-3 bold statements in Swiss layout)
- Featured artist spotlight card
- Booking CTA with gradient accent button
- Grid lines visible in background

### 2. Artists (`artists.html`)
- Strict 3-column grid of artist cards
- Each card: B&W photo (gradient overlay on hover), name in H3, specialty in mono, brief bio
- Artist style tags (blackwork, color realism, etc.) as pill labels
- Portfolio preview: 3 thumbnail images per artist

### 3. Portfolio (`portfolio.html`)
- Style filter bar at top (blackwork, color realism, geometric, traditional, Japanese) in mono uppercase
- Rigid 4-column masonry grid of work
- On hover: images get vibrating border + gradient wash
- Lightbox-style expanded view (CSS-only with :target)

### 4. Flash (`flash.html`)
- Available flash designs in collector's specimen grid (4 columns)
- Each flash: image, size spec in mono, price in mono, availability status
- Walk-in availability banner at top
- Pricing tiers: Small / Medium / Large with Swiss-style pricing table

### 5. Booking (`booking.html`)
- Clean Swiss form layout (single column, generous spacing)
- Form fields with black borders, gradient focus states
- Consultation request: name, email, design description, placement, size, preferred artist
- Deposit info in monospaced sidebar
- Preparation guidelines as numbered list in Swiss typographic style
- Aftercare preview link

### 6. Aftercare (`aftercare.html`)
- Clinical, Swiss-style informational layout
- Numbered healing stages (Day 1-3, Week 1-2, Month 1-3)
- Product recommendations in card grid
- Touch-up policy in monospaced callout box
- Important warnings in gradient-bordered alert boxes

### 7. Contact (`contact.html`)
- Two-column layout: info left, form right
- Location with hours in monospaced format
- Parking info, age policy, walk-in vs appointment guidance
- Map placeholder (gradient-filled rectangle with address overlay)
- Contact form: minimal, black borders, gradient submit button

---

## Technical Rules

1. **Self-contained HTML** — Each page is a single .html file with embedded CSS
2. **Google Fonts CDN** — Use the `<link>` tag above, no self-hosted fonts
3. **CSS-only interactions** — Hover states, focus states, transitions. No JavaScript
4. **No external images** — Use CSS gradients, patterns, and shapes for all visuals. Placeholder boxes with gradient fills for image areas
5. **Responsive** — Mobile-first breakpoints at 640px and 1024px
6. **White background** — `#FFFFFF` is the dominant background. Black and gradient as structure and accent only
7. **Performance** — Keep gradient animations subtle (no heavy keyframe chains). Use `will-change: transform` sparingly
8. **Consistent nav/footer** — Every page shares the same navigation and footer structure
