# Design System — NEEDLEWERK

## Concept

**NEEDLEWERK** is a tattoo studio where Swiss International Typographic Style collides with psychedelic art. Müller-Brockmann's mathematical grids and Helvetica precision contain swirling gradients, optical illusions, and lysergic color shifts. The tension between absolute order and hallucinogenic chaos — every element perfectly placed on a rigid grid, every color vibrating with psychedelic energy. WHITE-dominant backgrounds with color that erupts through gradients, hovers, and animated interactions only.

## Brand Name

**NEEDLEWERK** — Germanic precision meets craft. Logo treatment: all caps, tracked out, Helvetica Neue or Inter, weight 800. The "W" in WERK is rendered with a gradient fill as the only brand color moment.

---

## Palette

```css
:root {
  /* Backgrounds */
  --bg-primary: #FFFFFF;
  --bg-secondary: #F5F5F5;
  --bg-card: #FAFAFA;

  /* Text */
  --text-primary: #0A0A0A;
  --text-secondary: #3D3D3D;
  --text-muted: #8A8A8A;
  --text-caption: #B0B0B0;

  /* Structural */
  --border: #E0E0E0;
  --border-strong: #0A0A0A;
  --divider: #D4D4D4;

  /* Psychedelic Accent Gradients — used ONLY on hover, borders, fills, never as backgrounds */
  --gradient-acid: linear-gradient(135deg, #FF00FF, #00FFFF, #FFFF00);
  --gradient-neon: linear-gradient(90deg, #FF2D95, #7B2DFF, #00D4FF);
  --gradient-heat: linear-gradient(180deg, #FF4500, #FF00FF, #4400FF);
  --gradient-lysergic: linear-gradient(270deg, #00FF88, #FF00FF, #FFD700, #00CCFF);
  --gradient-mono: linear-gradient(135deg, #0A0A0A, #3D3D3D, #8A8A8A);

  /* Flat accents (for small UI elements) */
  --accent-magenta: #FF00FF;
  --accent-cyan: #00FFFF;
  --accent-yellow: #FFFF00;
  --accent-neon-pink: #FF2D95;
  --accent-electric-violet: #7B2DFF;
}
```

### Palette Rules
1. **Page backgrounds are ALWAYS white (#FFFFFF)**
2. **Psychedelic color appears ONLY through:** gradient text fills, gradient borders, hover state transitions, animated gradient backgrounds on specific components, section divider lines
3. **Default state is black and white.** Color is earned through interaction.
4. **Never use accent colors as flat section backgrounds**

---

## Typography

**Google Fonts link (copy exactly):**
```html
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&family=JetBrains+Mono:wght@400;500;700&display=swap" rel="stylesheet">
```

| Role | Font | Weight | Size | Transform | Letter-Spacing |
|------|------|--------|------|-----------|----------------|
| **Display / H1** | Inter | 900 (Black) | 72px / 4.5rem | uppercase | 0.08em |
| **Section Title / H2** | Inter | 800 (ExtraBold) | 48px / 3rem | uppercase | 0.06em |
| **Card Title / H3** | Inter | 700 (Bold) | 24px / 1.5rem | uppercase | 0.04em |
| **Body** | Inter | 400 (Regular) | 16px / 1rem | none | 0.01em |
| **Body Large** | Inter | 300 (Light) | 20px / 1.25rem | none | 0.02em |
| **Caption / Meta** | JetBrains Mono | 400 | 12px / 0.75rem | uppercase | 0.12em |
| **Navigation** | Inter | 600 (SemiBold) | 14px / 0.875rem | uppercase | 0.16em |
| **Button** | Inter | 700 (Bold) | 14px / 0.875rem | uppercase | 0.12em |

### Typography Rules
- All headings: uppercase, tracked out
- Body text: sentence case, moderate tracking
- Captions and metadata: monospace (JetBrains Mono), always uppercase
- Line height: headings 1.0–1.1, body 1.6, captions 1.4
- **Gradient text effect** for H1 on hero sections:
```css
.gradient-text {
  background: var(--gradient-neon);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}
```

---

## Grid & Layout

```css
:root {
  --max-width: 1440px;
  --content-width: 1200px;
  --base-unit: 8px;
  --section-padding: 120px; /* 15 × base unit */
  --section-padding-mobile: 64px;
  --grid-columns: 12;
  --grid-gap: 24px; /* 3 × base unit */
  --grid-gap-mobile: 16px;
  --page-margin: 48px;
  --page-margin-mobile: 20px;
}
```

### Grid System (Swiss precision)
- **12-column grid** with 24px gutters
- All elements snap to grid lines — NO exceptions
- Section spacing: exactly 120px between major sections
- Card grids: 3-column (desktop), 2-column (tablet), 1-column (mobile)
- **Asymmetric layouts allowed** but always grid-aligned: e.g., 4col + 8col, 5col + 7col

---

## Pattern System

### 1. Gradient Border
```css
.gradient-border {
  position: relative;
  border: 2px solid var(--border);
  transition: border-color 0.3s;
}
.gradient-border::after {
  content: '';
  position: absolute;
  inset: -2px;
  background: var(--gradient-neon);
  z-index: -1;
  opacity: 0;
  transition: opacity 0.4s;
}
.gradient-border:hover {
  border-color: transparent;
}
.gradient-border:hover::after {
  opacity: 1;
}
```
**Use for:** Cards, image frames, portfolio items — black border default, gradient on hover.

### 2. Psychedelic Section Divider
```css
.section-divider {
  height: 3px;
  background: var(--gradient-acid);
  background-size: 200% 100%;
  animation: gradient-shift 4s ease infinite;
}
@keyframes gradient-shift {
  0%, 100% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
}
```
**Use for:** Between major page sections. The ONLY horizontal color on the page.

### 3. Moiré Background Pattern (CSS only)
```css
.moire-pattern {
  background:
    repeating-linear-gradient(0deg, transparent, transparent 3px, rgba(10,10,10,0.03) 3px, rgba(10,10,10,0.03) 4px),
    repeating-linear-gradient(90deg, transparent, transparent 3px, rgba(10,10,10,0.03) 3px, rgba(10,10,10,0.03) 4px);
  background-size: 4px 4px;
}
```
**Use for:** Card backgrounds, form section backgrounds — subtle Swiss grid texture.

### 4. Op-Art Circle Pattern (CSS only)
```css
.op-art-circles {
  background: radial-gradient(circle, var(--border) 1px, transparent 1px);
  background-size: 24px 24px;
}
```
**Use for:** Hero section background, empty state areas.

### 5. Vibrating Hover Effect
```css
.vibrate-hover {
  transition: all 0.3s cubic-bezier(0.25, 0.46, 0.45, 0.94);
}
.vibrate-hover:hover {
  text-shadow:
    2px 0 #FF00FF,
    -2px 0 #00FFFF;
  letter-spacing: 0.2em;
}
```
**Use for:** Navigation links, CTA text — chromatic aberration on hover.

### 6. Animated Gradient Background (for hero/feature sections)
```css
.gradient-bg-animated {
  background: linear-gradient(-45deg, #FF00FF, #00FFFF, #FFFF00, #FF2D95, #7B2DFF);
  background-size: 400% 400%;
  animation: gradient-flow 8s ease infinite;
}
@keyframes gradient-flow {
  0% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}
```
**Use for:** ONE hero section accent element per page only (e.g., a thin banner, a geometric shape). Never the full section background.

---

## Component Vocabulary

### Navigation
- **Fixed top bar**, white background, 72px height
- Logo: NEEDLEWERK in Inter 800, uppercase, tracked 0.16em, left-aligned
- Nav links: Inter 600, 14px, uppercase, tracked 0.16em, right-aligned
- Divider: 1px solid `--border` bottom
- **Hover state:** Gradient text fill (chromatic shift) + letter-spacing expand
- **Active state:** Bottom border 3px gradient line
- Mobile: Hamburger menu, full-screen overlay with centered stacked links

### Hero Section
- Full-width, min-height 80vh
- **White background** with op-art circle pattern at 0.03 opacity
- H1: 72px Inter Black, uppercase, tracked — default black, gradient text fill option
- Subtitle: 20px Inter Light, max-width 600px
- CTA button below
- Grid: 2-column asymmetric (5col text + 7col geometric element)
- The geometric element: a CSS-only shape (circle, rectangle, or custom polygon) with `--gradient-bg-animated` fill

### Cards
- White background with `--border` (1px solid #E0E0E0)
- 24px padding
- Title: H3 style (Inter 700, 24px, uppercase)
- Body: Inter 400, 16px
- Meta/caption at bottom: JetBrains Mono 12px, uppercase, muted
- **Hover:** Border transitions to gradient (gradient-border pattern), subtle shadow `0 8px 32px rgba(0,0,0,0.08)`
- **Corners: 0px** (sharp corners only — Swiss precision)

### Buttons
**Primary:**
```css
.btn-primary {
  background: var(--text-primary);
  color: var(--bg-primary);
  font-family: 'Inter', sans-serif;
  font-weight: 700;
  font-size: 14px;
  text-transform: uppercase;
  letter-spacing: 0.12em;
  padding: 16px 40px;
  border: 2px solid var(--text-primary);
  cursor: pointer;
  transition: all 0.3s;
}
.btn-primary:hover {
  background: transparent;
  color: var(--text-primary);
  border-image: var(--gradient-neon) 1;
  text-shadow: 2px 0 #FF00FF, -2px 0 #00FFFF;
}
```

**Secondary:**
```css
.btn-secondary {
  background: transparent;
  color: var(--text-primary);
  font-family: 'Inter', sans-serif;
  font-weight: 700;
  font-size: 14px;
  text-transform: uppercase;
  letter-spacing: 0.12em;
  padding: 16px 40px;
  border: 2px solid var(--text-primary);
  cursor: pointer;
  transition: all 0.3s;
}
.btn-secondary:hover {
  border-image: var(--gradient-acid) 1;
  letter-spacing: 0.18em;
}
```

### Section Dividers
- 3px gradient line (psychedelic section divider pattern)
- OR: 1px solid `--border` for minor sub-sections

### Footer
- White background, 1px top border `--border`
- 3-column grid: Contact info | Navigation links | Social/hours
- All text: JetBrains Mono, 12px, uppercase, tracked
- Studio name repeated large: Inter 800, 48px, uppercase, 0.08em, `--text-muted`
- Bottom: gradient divider line, then copyright in caption style

---

## Provocative Design Moves

1. **The Grid Never Breaks** — Every single element aligns to the 12-column Swiss grid. Even seemingly chaotic psychedelic gradients are contained within precise geometric containers.

2. **Color is Interaction** — The page loads as nearly pure black and white. Color ONLY appears through: hover states (gradient borders, chromatic text), animated dividers, and one hero accent shape per page. This creates the "order vs chaos" tension.

3. **Chromatic Aberration Text** — On hover, text splits into magenta and cyan shadows (2px offset), mimicking a bad TV signal. Controlled, repeatable, on every interactive text element.

4. **Moiré Texture** — Subtle repeating grid texture on card backgrounds. At certain zoom levels it creates natural optical interference — real moiré, not simulated.

5. **Monospace Metadata** — All dates, categories, prices, and labels use JetBrains Mono in screaming uppercase with extreme letter-spacing (0.12em+). Clinical, pharmaceutical labeling aesthetic.

6. **The Gradient Shape** — Each page has ONE large geometric shape (circle, triangle, or rectangle) with an animated gradient fill. It's the psychedelic object contained by Swiss order. Different shape per page.

7. **Sharp Corners Everywhere** — Zero border-radius on everything. Cards, buttons, inputs, images. Brutally Swiss.

8. **Extreme Typographic Scale** — H1 at 72px creates massive visual impact. The jump from H1 (72px) to body (16px) is intentional — Swiss style uses dramatic scale contrast.

---

## Page Assignments

### 1. Home (`home.html`)
Grid-locked hero with animated gradient circle, studio manifesto as typographic statement, featured artist spotlights (3-card grid), booking CTA, testimonial strip.

### 2. Artists (`artists.html`)
Grid of artist profiles (2×3 or 3×2), each with CSS geometric portrait placeholder, name, specialty tag (JetBrains Mono), brief bio, "View Work" link. Hover: gradient border activation.

### 3. Portfolio (`portfolio.html`)
Filterable gallery grid (4 columns). Filter bar: style categories (BLACKWORK, COLOR REALISM, GEOMETRIC, TRADITIONAL) in mono uppercase. Cards: CSS geometric placeholder, title, artist name, style tag. Hover: gradient border + scale.

### 4. Flash (`flash.html`)
Collector's grid of flash designs. 3-column layout. Each: CSS placeholder shape, price in mono, availability status (AVAILABLE / CLAIMED), walk-in info. Section for pricing tiers.

### 5. Booking (`booking.html`)
2-column layout: left = form (name, email, preferred artist, style, placement, size, description, reference upload area), right = consultation info, deposit details, preparation guidelines. Form inputs: sharp corners, moiré background, gradient border on focus.

### 6. Aftercare (`aftercare.html`)
Long-form content page. Healing timeline (Day 1-3, Week 1-2, Month 1-3) in typographic hierarchy. Product recommendations in card grid. Touch-up policy section. Clean, informational, Swiss precision.

### 7. Contact (`contact.html`)
2-column: left = hours table, address, phone, age policy, walk-in vs appointment info. Right = map placeholder (CSS geometric), contact form. Footer-heavy page.

---

## Technical Rules

1. **Self-contained HTML** — Each page is a single .html file with all CSS embedded in `<style>`. No external stylesheets.
2. **Google Fonts CDN** — Use the exact `<link>` tag provided above. Only Inter + JetBrains Mono.
3. **CSS-only interactions** — All hover effects, transitions, animations via CSS. **No JavaScript.**
4. **No external images** — Use CSS shapes, gradients, patterns, and Unicode characters for all visual elements.
5. **Responsive** — Desktop-first, with breakpoints at 1024px (tablet) and 768px (mobile).
6. **Sharp corners** — `border-radius: 0` on everything. No exceptions.
7. **Consistent nav** — Every page has the same fixed navigation bar and footer.
8. **Page-specific gradient shape** — Each page gets ONE large animated gradient geometric element. Vary the shape: circle (home), triangle (artists), rectangle (portfolio), hexagon (flash), diamond (booking), oval (aftercare), square (contact).
