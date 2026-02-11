# Cooking Workshops — Design System Brief

## Concept

A cooking workshop website built with Japanese minimalist precision. Every element exists because it must — nothing decorative, nothing unnecessary. The design communicates through absence: what's *not* there is as important as what is. Muted earth tones ground the experience; thin strokes and generous negative space create breathing room. The site should feel like a beautifully empty room where one perfect object sits.

**Mood:** A quiet morning in a Kyoto kitchen. Stone, bamboo, warm light through paper screens. Ma (間) — the Japanese concept of negative space as a design element.

**Brand name:** SHUN (旬) — meaning "in season" / the peak moment of freshness

---

## Palette

```css
:root {
  /* Backgrounds */
  --white:       #ffffff;    /* Primary background — dominant */
  --warm-white:  #faf8f5;   /* Alternate sections — barely there warmth */
  --stone:       #f2efe9;   /* Card backgrounds, subtle surfaces */

  /* Text */
  --ink:         #2c2c2a;   /* Primary text — warm black, not pure */
  --charcoal:    #4a4a46;   /* Secondary text */
  --earth:       #8a8680;   /* Muted text, metadata, captions */
  --sand:        #c4bfb6;   /* Borders, dividers — barely visible */

  /* Accents */
  --bamboo:      #a69478;   /* Primary accent — warm, natural, muted */
  --miso:        #c8a96e;   /* Secondary accent — golden warmth */
  --clay:        #8b7355;   /* Interactive states, hover */
}
```

**Rule:** Color is used with extreme restraint. Most of the page is white + ink. Bamboo and miso appear only for interactive elements, key headings, and occasional warmth. The palette should feel like it was mixed from natural pigments — nothing saturated, nothing digital.

---

## Typography

**Google Fonts to load:**
```html
<link href="https://fonts.googleapis.com/css2?family=Cormorant:ital,wght@0,300;0,400;0,500;1,300;1,400&family=Karla:wght@300;400;500&family=IBM+Plex+Mono:wght@300;400&display=swap" rel="stylesheet">
```

| Role | Font | Weight | Style |
|------|------|--------|-------|
| **Display / H1** | Cormorant | 300 | Title case, letter-spacing: 0.02em, ink color, large (48-64px) |
| **H2 / Section titles** | Cormorant | 400 | Title case, normal spacing, 32px |
| **H3 / Card titles** | Cormorant | 500 | Title case, 22px |
| **Body text** | Karla | 300-400 | 16px/1.8, charcoal color, light weight preferred |
| **Body italic / quotes** | Cormorant | 300 italic | For philosophy quotes, descriptions |
| **Technical details** | IBM Plex Mono | 300 | Class times, dates, prices — small (13px), earth color |
| **Navigation** | Karla | 400 | Lowercase (!), letter-spacing: 0.08em, 13px, earth color |
| **Buttons / CTAs** | Karla | 500 | Lowercase, letter-spacing: 0.1em, 13px |

**Typography philosophy:** Thin weights dominate. The type should feel like it was written with a fine-point pen, not stamped. Lowercase navigation and CTAs — no shouting. Let the content speak quietly.

---

## Grid & Layout

- **Max content width:** 1080px, centered (narrower than typical — intimacy)
- **Base unit:** 8px
- **Section padding:** 120px vertical minimum (generous — this is the breathing room)
- **Column grid:** Flexible — single column for most content, occasional 2-column for balance
- **Asymmetry:** Subtle. Content might sit slightly left of center. Images offset from text.
- **White space is the primary design element.** When in doubt, add more space.

---

## Pattern System (CSS)

Minimal. The patterns here are about subtlety and texture, not decoration.

### 1. Thin Horizontal Rule
```css
.divider-thin {
  width: 60px;
  height: 1px;
  background: var(--sand);
  margin: 0 auto;
}
```
**Use for:** Section separators. Centered, short, barely there.

### 2. Dotted Texture (Washi Paper)
```css
.texture-washi {
  background-image: radial-gradient(var(--sand) 0.5px, transparent 0.5px);
  background-size: 12px 12px;
}
```
**Use for:** Subtle background texture on alternate sections. Very faint — almost invisible.

### 3. Thin-Stroke Border
```css
.frame-thin {
  border: 1px solid var(--sand);
}
```
**Use for:** Cards, form inputs. Single pixel, muted color. No heavy borders anywhere.

### 4. Vertical Line Accent
```css
.accent-line {
  width: 1px;
  height: 40px;
  background: var(--bamboo);
  margin: 0 auto;
}
```
**Use for:** Before section headings. A single vertical bamboo-colored line that draws the eye down.

### 5. Thin-Stroke Illustrations (SVG)
Create SVG illustrations using ONLY thin strokes (1-1.5px), no fills. Subject matter: knife, bowl, flame, leaf, whisk, steam. Stroke color: var(--earth) or var(--bamboo). These should feel like they were drawn with a single continuous line where possible.

---

## Component Vocabulary

### Navigation
- Fixed top, white background
- Logo "SHUN" left in Cormorant 400, ink color, normal case
- Small Japanese characters "旬" next to or below the logo in earth color
- Links right in Karla 400, **lowercase**, earth color, letter-spacing 0.08em
- Hover: color transitions to ink (subtle)
- Active: thin 1px underline in bamboo, offset 6px
- No borders, no backgrounds — just type floating in white space
- Mobile: minimal hamburger (thin stroke)

### Hero Section
- NOT full viewport height — approximately 70vh
- Generous white space above and below content
- Single large heading in Cormorant 300 (48-64px)
- One or two lines of body text in Karla 300
- A thin-stroke SVG illustration (knife, bowl, or steam)
- Thin horizontal rule below
- No CTA button in the hero — let the visitor breathe first
- CTA appears below the fold, after they've absorbed the atmosphere

### Cards (Workshop/Class Cards)
- White or stone background
- Thin 1px sand border (barely visible)
- Workshop name in Cormorant 500
- Date/time in IBM Plex Mono 300, earth color
- Brief description in Karla 300
- Generous internal padding (32px+)
- Hover: border transitions to bamboo
- No shadows, no rounding, no elevation effects

### Buttons
- **Primary:** Ink background, white text, Karla 500 lowercase, letter-spacing 0.1em
- **Secondary:** Transparent, 1px ink border, ink text
- **Both:** Slim padding (12px 28px), no border-radius
- **Hover:** Primary fades to charcoal; secondary fills with stone background
- Buttons should feel like quiet invitations, not demands

### Section Dividers
- Thin horizontal rule (60px wide, centered, 1px, sand color)
- OR vertical line accent (1px, 40px tall, bamboo)
- OR just white space (120px gap is a divider)
- NEVER decorative — the absence is the decoration

### Footer
- White background (no dark flip — stay consistent)
- Thin 1px sand border-top
- Minimal content: address, hours, email
- Everything in earth color, small type
- Thin-stroke SVG leaf or steam illustration as the only decorative element
- The footer should feel like the last quiet breath of the page

---

## Provocative Design Moves

1. **Extreme white space** — More than feels "safe." Sections should have 120px+ vertical padding. The page should feel like it has room to breathe.
2. **Lowercase everything** — Navigation, buttons, section labels. No all-caps anywhere. The quietness IS the confidence.
3. **No hero CTA** — The homepage hero has no button. Just a heading, a line of text, and a thin illustration. The first CTA appears only after scrolling. This breaks every conversion convention and that's the point.
4. **Thin-stroke SVGs as the only imagery** — No photos, no patterns. Hand-drawn-feeling single-weight line illustrations of culinary tools, ingredients, steam.
5. **Single-column dominance** — Most content in a narrow single column (max 680px within the 1080px container). The flanking white space IS the design.
6. **Typography weight as hierarchy** — Instead of size changes, use weight: Cormorant 300 for display, 400 for headings, 500 for emphasis. Size barely changes.
7. **Invisible borders** — Card borders and dividers in sand (#c4bfb6) against warm-white. They should be felt more than seen.

---

## Page Assignments

### Page 1: Home
Hero with workshop name and philosophy. Featured seasonal workshops (2-3 cards). Brief chef introduction. Thin-stroke illustration. The quietest homepage you've ever seen.

### Page 2: Workshops
Calendar/list of classes organized by type. Cards for each workshop with name, date, technique focus, skill level, and price. Filter by cuisine or skill level (minimal filter UI).

### Page 3: The Kitchen
Description of the studio space. What equipment is available. Class sizes (intimate, 6-8 people). This is about setting the scene — make the reader feel the space.

### Page 4: About the Chef
Culinary journey in Cormorant italic. Training, philosophy, specialties. This should read like a quiet essay, not a resume. Single column, generous margins.

### Page 5: Gift Certificates
Simple, elegant purchase interface. Gift card preview. Personal note option. This page should feel like choosing a beautifully wrapped present.

### Page 6: FAQ
Minimal accordion. Questions in Cormorant, answers in Karla. Thin borders between items. What to bring, skill requirements, cancellation, parking.

### Page 7: Book a Class
Workshop calendar with available dates. Registration form with clean inputs (bottom-border only). Payment not simulated — just the form design.

### Page 8: Contact
Location, questions, custom class inquiries. Minimal form. Map placeholder (abstract, not literal). Hours in IBM Plex Mono.

---

## Technical Rules

- Self-contained HTML files with embedded `<style>` blocks
- Link to shared Google Fonts via CDN
- No JavaScript required (CSS-only interactions: hover, focus)
- No external images — use thin-stroke SVG illustrations and CSS only
- Desktop-first with responsive breakpoints at 960px and 640px
- Each file viewable standalone
- **Every element should pass the test: "Is this necessary?" If not, remove it.**
