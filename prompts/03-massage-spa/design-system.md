# Massage Therapy / Spa — Design System Brief

## Concept

A spa website with Nordic stark simplicity. Almost monochromatic — shades of gray with a single pale blue accent like winter light on stone. Geometric severity softened only by subtle organic textures. This isn't a luxury spa that pampers — it's a place of serious quiet, where the body is listened to with clinical attention and deep care.

**Mood:** A concrete room with one window. Cold light on warm stone. A glass of still water. The silence between breaths.

**Brand name:** STILLE (Norwegian/Danish for "quiet" / "still")

---

## Palette

```css
:root {
  /* Grays — the full spectrum IS the palette */
  --white:       #f7f7f6;   /* Primary background — not pure white, hint of warmth */
  --cloud:       #eeeded;   /* Alternate sections */
  --fog:         #e0dfdd;   /* Card backgrounds, subtle surfaces */
  --ash:         #c8c6c3;   /* Borders, dividers */
  --stone:       #918f8b;   /* Secondary text, metadata */
  --slate:       #5e5c58;   /* Body text */
  --charcoal:    #3a3937;   /* Primary text */
  --dark:        #232221;   /* Maximum emphasis */

  /* The Accent — one color only */
  --ice:         #a8bec8;   /* Pale blue — like winter sky reflected in water */
  --ice-deep:    #7a9bab;   /* Hover/active state — slightly deeper */
  --ice-faint:   #d4e0e6;   /* Very faint — background tint */
}
```

**Rule:** The site lives in GRAY. Every shade from near-white to near-black. The pale blue (ice) appears sparingly: one heading per page, one CTA, one decorative element. It should feel like discovering a sliver of sky through clouds. Too much blue ruins the monochrome discipline.

---

## Typography

**Google Fonts to load:**
```html
<link href="https://fonts.googleapis.com/css2?family=DM+Sans:ital,wght@0,300;0,400;0,500;1,300;1,400&family=DM+Serif+Display:ital@0;1&family=IBM+Plex+Mono:wght@300&display=swap" rel="stylesheet">
```

| Role | Font | Weight | Style |
|------|------|--------|-------|
| **Display / H1** | DM Serif Display | 400 | Normal case, charcoal, 48-56px, natural tracking |
| **H2 / Section titles** | DM Sans | 300 | Lowercase, letter-spacing: 0.06em, 28px, stone color |
| **H3 / Card titles** | DM Serif Display | 400 | Normal case, 22px |
| **Body text** | DM Sans | 300-400 | 16px/1.8, slate color |
| **Body italic** | DM Sans | 300 italic | Descriptions, sensory language |
| **Technical** | IBM Plex Mono | 300 | Duration, prices — 13px, stone color |
| **Navigation** | DM Sans | 400 | Lowercase, letter-spacing: 0.1em, 13px, stone color |
| **Buttons / CTAs** | DM Sans | 500 | Lowercase, letter-spacing: 0.08em |

**Typography philosophy:** Light weights create the airy, breathable quality. DM Serif Display for headings adds just enough personality — it's geometric but has subtle humanist curves, like stone that's been worn smooth. Lowercase everywhere except proper nouns.

---

## Grid & Layout

- **Max content width:** 1040px, centered
- **Base unit:** 8px
- **Section padding:** 100px vertical minimum
- **Column grid:** Simple — mostly single column (640px) or two equal columns
- **Symmetry preferred** — This is Nordic, not avant-garde. Centered content, balanced layouts. Calm, not clever.
- **Vertical rhythm** — Consistent spacing creates the meditative quality. Everything aligns to the baseline.

---

## Pattern System (CSS)

### 1. Stone Texture (subtle)
```css
.texture-stone {
  background-color: var(--cloud);
  background-image: url("data:image/svg+xml,%3Csvg width='40' height='40' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence baseFrequency='0.65' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.03'/%3E%3C/svg%3E");
}
```
**Use for:** Alternate section backgrounds. Must be BARELY visible — a texture you feel more than see.

### 2. Thin Rule
```css
.divider {
  width: 48px;
  height: 1px;
  background: var(--ash);
  margin: 0 auto;
}
```
**Use for:** Section separators. Short, centered, quiet.

### 3. Ice Accent Line
```css
.accent-ice {
  width: 32px;
  height: 2px;
  background: var(--ice);
  margin: 0 auto;
}
```
**Use for:** Sparingly — below the page title, above the main CTA. The one moment of color.

### 4. Soft Border
```css
.border-soft {
  border: 1px solid var(--ash);
}
```
**Use for:** Cards, form inputs. Barely there. The border should almost disappear.

---

## Component Vocabulary

### Navigation
- Fixed top, white background, 1px ash border-bottom
- "Stille" left in DM Serif Display 400, charcoal
- Links right in DM Sans 400, lowercase, stone color
- Hover: color → charcoal (subtle)
- Active: tiny ice-colored dot below the link (4px circle)
- Extremely minimal — almost not there

### Hero Section
- ~80vh, white background
- DM Serif Display heading, charcoal, 48-56px
- One line of DM Sans 300 body text below
- Ice accent line (32px) between heading and body
- Generous white space — the hero is mostly empty
- CTA below the fold

### Service Cards
- Cloud or fog background
- 1px ash border
- Service name in DM Serif Display
- Duration + price in IBM Plex Mono 300
- Brief sensory description in DM Sans 300 italic
- Hover: border → ice, very subtle
- Generous padding (32-40px)
- All cards same size — uniformity IS the design

### Buttons
- **Primary:** Charcoal bg, white text, DM Sans 500 lowercase
- **Secondary:** Transparent, 1px charcoal border, charcoal text
- **Ice accent:** ice bg, dark text — use ONCE per page maximum
- **Hover:** Subtle opacity change or slight color shift. No dramatic flips.
- Slim, refined. Padding: 14px 32px. No border-radius.

### Section Dividers
- Short centered rule (48px, 1px, ash) with generous vertical space around it
- OR just white space (100px gap)
- Minimal. Quiet.

### Footer
- Cloud background (not dark — stay monochrome and light)
- 1px ash border-top
- Centered content: address, hours (IBM Plex Mono), email, phone
- Everything in stone color, small type (13px)
- "Stille" in DM Serif Display as quiet sign-off
- Ice accent line above the brand name

---

## Provocative Design Moves

1. **Radical monochrome discipline** — An entire website in shades of gray. The pale blue appears maybe 5 times across all pages. This restraint IS the provocation.
2. **Sensory language instead of features** — Services described by how they FEEL, not what they are: "the slow unwinding of held tension" instead of "60-minute Swedish massage."
3. **Extreme uniformity** — All cards the same size. All sections the same padding. All rules the same width. The consistency creates a meditative rhythm.
4. **The near-invisible** — Borders at 1px in ash that almost disappear. Textures at 3% opacity. Type weights at 300. Everything is as light as possible while still existing.
5. **Single-column narrowness** — Body content in a 640px column within a 1040px container. The flanking gray space creates a corridor of calm.
6. **No imagery metaphors** — No stones, no water, no candles, no hands. Just typography, space, and the occasional ice-blue line. The absence suggests more than imagery could.

---

## Page Assignments

### Page 1: Home
The quietest welcome. Hero with the brand philosophy. Featured services (3 cards). A practitioner introduction. Ice accent line as the single color moment.

### Page 2: Services
All massage modalities and treatments. Uniform cards with sensory descriptions. Organized by category (massage, facials, body treatments). Duration and price in monospace.

### Page 3: Practitioners
2-3 therapist profiles. Name, specialties, training background, personal approach. Each profile is a quiet essay — no bullet points.

### Page 4: Pricing & Packages
Clear pricing table. Membership options. Series discounts. IBM Plex Mono for all numbers. Clean, functional, no decoration.

### Page 5: Book Now
Scheduling interface. Practitioner selection, service selection, date/time. Minimal form with soft borders. Ice-colored submit button (the one moment of color).

### Page 6: Contact
Location, hours, cancellation policy, questions. Minimal form. Abstract location representation. Everything whisper-quiet.

---

## Technical Rules

- Self-contained HTML with embedded `<style>`
- Google Fonts CDN (DM Sans, DM Serif Display, IBM Plex Mono)
- CSS-only interactions (hover, focus)
- No external images — CSS textures and minimal SVG only
- Desktop-first, responsive breakpoints at 960px and 640px
- **If it doesn't need to be there, remove it.**
