# Design System: Yoga Studio — Risograph / Zine Culture

## Concept

A community yoga studio that feels like it was designed by the people who go there, not a branding agency. Inspired by risograph printing — limited color palette, grain textures, deliberate misregistration effects — and zine culture's DIY ethos. The brand is called **"Soft Riot Yoga"** — a contradiction that captures the spirit: gentle practice, rebellious aesthetic. Think hand-stapled class schedules on a co-op bulletin board, but on the internet.

## Palette

White/cream-dominant backgrounds with bold risograph ink colors. The limited palette is the constraint that makes it feel printed, not digital.

```css
:root {
  /* Core */
  --bg-primary: #F5F0E6;           /* Warm cream — like uncoated paper stock */
  --bg-white: #FFFDF7;             /* Slightly warm white for cards */
  --text-primary: #1A1A1A;         /* Near-black — like rich black ink */
  --text-secondary: #4A4A4A;       /* Softer black for body */
  --text-muted: #8A8577;           /* Faded ink */

  /* Risograph Inks — the 3 core colors */
  --riso-coral: #E8385D;           /* Fluorescent pink/coral — PRIMARY accent */
  --riso-blue: #2D5BE3;            /* Bright blue — SECONDARY accent */
  --riso-yellow: #F5C542;          /* Yellow — TERTIARY, used sparingly */

  /* Derived */
  --riso-coral-light: #FCEEF1;     /* Coral at 10% — for tinted backgrounds */
  --riso-blue-light: #EBF0FC;      /* Blue at 10% */
  --riso-yellow-light: #FDF6E0;    /* Yellow at 10% */
  --riso-overlap: #8B3FA0;         /* Coral + Blue overlap — purple, for misregistration effects */

  /* Utility */
  --border: #D4CFC3;               /* Warm gray border — like pencil lines */
  --border-heavy: #1A1A1A;         /* Black rules */
  --grain-opacity: 0.08;           /* Base grain texture opacity */
}
```

### Palette Rules
- **CREAM backgrounds dominate.** This is uncoated paper, not a screen.
- **Maximum 2 riso colors per section.** Real riso is limited by ink drums.
- **The overlap purple (#8B3FA0) is ONLY for misregistration effects** — never use it as a standalone color.
- **No gradients.** Riso prints in flat, opaque layers.

## Typography

Two typefaces: one chunky display, one utilitarian body. The contrast between expressive headlines and workhorse body text is pure zine energy.

```html
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;700&family=Space+Mono:wght@400;700&display=swap" rel="stylesheet">
```

| Role | Font | Weight | Size | Notes |
|------|------|--------|------|-------|
| Display / H1 | Space Grotesk | 700 | 3.5-5rem | Uppercase, tight letter-spacing (-0.03em). THE headline font. |
| Section / H2 | Space Grotesk | 700 | 2-2.5rem | Uppercase, wide letter-spacing (0.15em) |
| Card Title / H3 | Space Grotesk | 500 | 1.2-1.5rem | Sentence case |
| Body | Space Mono | 400 | 0.95rem | Monospaced body = typewriter/zine energy. Line-height 1.6 |
| Metadata / Labels | Space Mono | 400 | 0.75rem | Uppercase, letter-spacing 0.1em |
| Nav | Space Grotesk | 500 | 0.85rem | Uppercase, letter-spacing 0.12em |
| Buttons | Space Grotesk | 700 | 0.85rem | Uppercase, letter-spacing 0.1em |

### Typography Rules
- **Display type can be rotated slightly** (-2deg to 3deg) for that hand-placed feeling
- **Occasional "misregistered" text shadows:** `text-shadow: 2px 1px 0 var(--riso-coral)` behind blue text (or vice versa)
- **ALL CAPS for headings.** Mixed case for body. This is a zine, not a novel.

## Grain & Texture System

The grain is what sells the risograph illusion. Every major surface gets a noise overlay.

```css
/* Base grain texture — apply to body or main sections */
.grain::before {
  content: '';
  position: absolute;
  inset: 0;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.08'/%3E%3C/svg%3E");
  background-size: 256px 256px;
  pointer-events: none;
  z-index: 1;
  mix-blend-mode: multiply;
}

/* Heavy grain for hero/accent areas */
.grain-heavy::before {
  /* Same as above but opacity 0.15 */
}

/* Dithered circle decoration */
.dither-dot {
  width: 200px;
  height: 200px;
  border-radius: 50%;
  background: radial-gradient(circle, var(--riso-coral) 1px, transparent 1px);
  background-size: 4px 4px;
}
```

### Misregistration Effect

The signature "off-register" look where color layers don't quite align:

```css
/* Apply to accent elements — headings, decorative shapes */
.misregistered {
  position: relative;
}
.misregistered::before {
  content: attr(data-text);
  position: absolute;
  top: 2px;
  left: -2px;
  color: var(--riso-blue);
  opacity: 0.5;
  z-index: -1;
}
/* The element itself is in coral, the pseudo-element bleeds blue underneath */
```

### Halftone Dot Pattern

```css
.halftone {
  background-image: radial-gradient(circle, var(--riso-coral) 1px, transparent 1px);
  background-size: 6px 6px;
}

.halftone-blue {
  background-image: radial-gradient(circle, var(--riso-blue) 1px, transparent 1px);
  background-size: 6px 6px;
}
```

## Grid & Layout

```css
:root {
  --max-width: 1200px;
  --base-unit: 8px;
  --section-padding: 80px;
  --gutter: 24px;
  --columns: 12;
}
```

### Layout Rules
- **Intentionally imperfect alignment.** Some elements can break the grid by 8-16px — like they were hand-pasted.
- **Overlapping elements are encouraged.** A heading that overlaps into the next section. A decorative shape that bleeds over a card edge.
- **Collage-style image/element placement.** Slight rotations (-3deg to 3deg), varied sizes, elements that look arranged by hand.
- **Generous section spacing (80-120px).** Zines breathe between spreads.
- **Visible "tape" or "staple" decorations** — CSS borders/pseudo-elements that suggest physical attachment.

## Component Vocabulary

### Navigation
- Horizontal bar, cream background, black text
- Items in Space Grotesk, uppercase, widely spaced
- Active item gets a **coral underline that's slightly too thick** (3-4px) and slightly offset (misregistered)
- Logo is the studio name in display type, potentially with a small riso-style icon (a circle with halftone fill, or a simple hand-drawn-looking SVG)
- Mobile: hamburger menu styled like a zine fold mark (three uneven lines)

### Hero Section
- **BIG typography** — studio name at 5rem+, overlapping with a large decorative halftone circle
- Misregistered text shadow on the main heading
- A rotated tagline (-2deg) in a different color
- Grain overlay on the entire hero
- CTA button that looks like it was rubber-stamped (thick border, slightly rough)

### Cards (for classes, teachers, pricing)
- White (#FFFDF7) background on cream page
- **No border-radius.** Sharp corners = print, not digital.
- 1px border in warm gray, OR a thicker black border on one side (like a zine column rule)
- Slight rotation on hover (1-2deg) — like picking up a card from a table
- Category labels as small colored tags (filled rectangles, no radius)

### Buttons
- **Primary:** Coral background, white text, no border-radius, thick (3px) black border. `text-transform: uppercase`. On hover: background shifts to blue (ink change!).
- **Secondary:** Transparent, black border (2px), black text. On hover: fills with coral.
- **Stamp style:** For CTAs, add a slight rotation and a double-border effect suggesting a rubber stamp.

### Schedule/Timetable
- **Grid layout mimicking a printed schedule** — heavy black rules between cells
- Day headers in coral, time slots in blue, class names in black
- The grid itself should feel like a photocopied weekly schedule pinned to a studio wall
- Alternating row tints using riso-light colors

### Section Dividers
- NOT subtle hairlines. Use **thick black rules (2-3px)**, or a row of halftone dots, or a torn-paper-edge SVG
- Occasional decorative elements: a hand-drawn star ✦, a riso circle, a zigzag line made of repeated characters

### Footer
- Dense, utilitarian, like the colophon of a zine
- Small monospaced text
- Studio info laid out in a newspaper-classified style (tight columns)
- A "Printed on recycled pixels" or similar tongue-in-cheek colophon line

## Provocative Design Moves

These are the specific choices that make this feel handmade and un-AI-generated:

1. **The grain is everywhere.** Not just hero — every section. It should feel like you're looking at paper, not a screen.

2. **Misregistration on key headings.** The text-shadow offset technique creates that two-color-pass-that-didn't-quite-align effect. Use on H1s and hero elements.

3. **Halftone circles as decorative elements.** Large (200-400px) circles made of dot patterns, positioned semi-randomly around the page. They overlap content slightly.

4. **Collage-style layout breaks.** At least one section per page where elements are rotated, overlapping, or positioned as if arranged by hand on a paste-up board.

5. **Rubber-stamp CTAs.** Buttons that look like they were stamped onto the page — slightly rotated, thick borders, maybe a slight opacity variation suggesting ink coverage.

6. **"Tape" marks.** Small CSS rectangles at 45deg angles at the top of cards/images, suggesting they're taped to the page. Semi-transparent cream/yellow.

7. **Torn paper edges.** SVG or CSS clip-path on section transitions that suggests ripped paper rather than clean edges.

8. **Visible "print marks."** Small circles or crosshairs in the margins — registration marks from the printing process, used decoratively.

9. **Zine-style pull quotes.** Important text (class descriptions, teacher quotes) styled in oversized type with coral or blue backgrounds, positioned at an angle.

10. **Community board energy.** The overall layout should feel like a well-curated community bulletin board, not a corporate website. Varied rhythm, mixed media, personal touch.

## Page Assignments

### 1. Home
Community welcome with big typography, studio vibe, featured class types, drop-in info, membership CTA. The first impression should scream "this is not your average yoga website." Hero with misregistered studio name, halftone decorative circles, quick class category overview, community testimonials styled as zine pull-quotes.

### 2. Schedule
Weekly class timetable — the photocopied-schedule-on-the-wall approach. Grid with heavy rules, color-coded by style (vinyasa=coral, yin=blue, restorative=yellow). Teacher names, times, levels. Filterable by day or style. Should feel functional and beautiful, like a well-designed printed schedule.

### 3. Classes & Workshops
Ongoing class descriptions (vinyasa, yin, restorative, beginner), special workshops, teacher trainings. Card-based layout with collage energy — cards at slight angles, varied sizes, zine-style descriptions. Each class type gets its own riso color accent.

### 4. Pricing
Drop-in rates, class packages, unlimited memberships, community discounts. Present as a simple, honest pricing grid — no sales psychology, just clear information. Styled like a rate card or printed price list. Include a "Community Pricing" section for reduced rates.

### 5. Teachers
Instructor profiles — teaching style, training background, when they teach. Photo placeholders as dithered/halftone circles. Each teacher card has personality — different accent colors, pull-quote of their teaching philosophy. Arranged in a collage layout, not a rigid grid.

### 6. Contact
Location, parking, class questions, private sessions. Styled as the back page of a zine — colophon energy, dense useful info, maybe a hand-drawn-style map placeholder. Include studio hours in a bold typographic treatment.

## Technical Rules

- **Self-contained HTML.** One file per page. All CSS embedded in `<style>`.
- **Google Fonts CDN only.** Space Grotesk + Space Mono via the link tag.
- **CSS-only interactions.** Hover states, transitions. No JavaScript.
- **No external images.** All visual elements are CSS (gradients, patterns, shapes, SVG inline).
- **Responsive breakpoints:** 768px (tablet), 480px (mobile). Mobile-first isn't required but responsiveness is.
- **Grain texture via inline SVG data URI** — no external files.
- **HTML entities and CSS shapes for decorative elements** (✦, ◉, ※, zig-zag borders).
