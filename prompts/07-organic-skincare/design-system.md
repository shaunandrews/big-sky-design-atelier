# Organic Skincare — Viennese Secession — Design System Brief

## Concept

**AURUM BOTANICA** — An organic skincare atelier where Gustav Klimt meets clean beauty. Every element lives inside ornamental frames. Gold leaf CSS patterns, Art Nouveau botanical borders, and Secession geometric ornaments create a site that treats skincare as decorative art. White gallery walls crowned with gold — the Secession building philosophy applied to the web.

**Mood:** Opulent, gilded, maximally ornamental — yet breathable. A museum of botanical luxury.
**Brand name:** AURUM BOTANICA

---

## Palette

```css
:root {
  /* Backgrounds */
  --white:         #ffffff;    /* Primary background */
  --cream:         #faf8f3;    /* Alternate sections, card backgrounds */
  --warm-white:    #f5f0e8;    /* Tertiary background, ornamental panels */

  /* Gold spectrum */
  --gold:          #b8860b;    /* Primary gold — frames, accents, ornaments */
  --gold-light:    #d4a843;    /* Hover states, secondary ornaments */
  --gold-pale:     #e8d5a3;    /* Subtle borders, background tints */
  --gold-dark:     #8b6508;    /* Deep gold for text accents, active states */

  /* Text */
  --black:         #1a1715;    /* Primary text — warm black */
  --dark-brown:    #3d3529;    /* Secondary text */
  --mid-brown:     #7a6f5f;    /* Muted text, metadata, captions */
  --light-brown:   #c4b89a;    /* Borders, subtle dividers */

  /* Botanical accents */
  --sage:          #6b7c5e;    /* Botanical green — ingredients, nature */
  --sage-light:    #8fa67a;    /* Green hover, highlights */
  --rose:          #a65d6a;    /* Rose/burgundy — CTAs, warmth */
  --rose-light:    #c98490;    /* Rose hover */
  --ivory:         #f0ead6;    /* Ingredient cards, botanical panels */
}
```

**Rule:** Gold is used for ALL ornamental elements — frames, borders, decorative patterns, accents. Black line work provides structure. Sage green and rose appear sparingly for botanical and CTA elements. Background is ALWAYS white or cream. Gold never used as a background fill — only as line work, borders, and ornamental detail.

---

## Typography

**Google Fonts to load:**
```html
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;0,700;1,300;1,400&family=Cormorant+SC:wght@300;400;600;700&family=Raleway:wght@300;400;500;600&family=Cormorant+Infant:ital,wght@0,400;1,400&display=swap" rel="stylesheet">
```

| Role | Font | Weight | Style |
|------|------|--------|-------|
| **Display / H1** | Cormorant SC | 600 | ALL-CAPS, letter-spacing: 0.15em, color: var(--black), font-size: 3.5-5rem |
| **H2 / Section titles** | Cormorant Garamond | 600 | Title case, letter-spacing: 0.08em, font-size: 2-2.5rem |
| **H3 / Card titles** | Cormorant Garamond | 400 | Italic, font-size: 1.4rem, color: var(--dark-brown) |
| **Body text** | Raleway | 300 | font-size: 1rem, line-height: 1.8, color: var(--dark-brown) |
| **Technical / Ingredients** | Raleway | 400 | font-size: 0.85rem, letter-spacing: 0.04em, uppercase, color: var(--mid-brown) |
| **Navigation** | Cormorant SC | 400 | ALL-CAPS, letter-spacing: 0.2em, font-size: 0.85rem |
| **Buttons / CTAs** | Cormorant SC | 600 | ALL-CAPS, letter-spacing: 0.15em |
| **Decorative / Pull quotes** | Cormorant Infant | 400 italic | Large italic for decorative text, poetry, philosophy quotes |

---

## Grid & Layout

- **Max content width:** 1200px, centered
- **Base unit:** 8px (all spacing in multiples of 8)
- **Section padding:** 80px vertical minimum (generous — let ornaments breathe)
- **Column grid:** 12 columns, 32px gutter
- **Frame padding:** Always 40-60px inside ornamental frames — the space inside the frame IS the design
- **Layout notes:** Symmetrical by default (Secession was formal/classical in structure). Centered compositions. Content centered within ornamental frames.

---

## Pattern System (CSS)

### 1. Ornamental Frame (Primary)
```css
.ornate-frame {
  position: relative;
  border: 2px solid var(--gold);
  padding: 48px;
  margin: 24px;
}
.ornate-frame::before,
.ornate-frame::after {
  content: '';
  position: absolute;
  width: 24px;
  height: 24px;
  border: 2px solid var(--gold);
}
.ornate-frame::before {
  top: 8px;
  left: 8px;
  border-right: none;
  border-bottom: none;
}
.ornate-frame::after {
  bottom: 8px;
  right: 8px;
  border-left: none;
  border-top: none;
}
/* Add inner corners with a wrapper */
.ornate-frame-inner {
  position: relative;
}
.ornate-frame-inner::before {
  content: '';
  position: absolute;
  top: -40px;
  right: -40px;
  width: 24px;
  height: 24px;
  border: 2px solid var(--gold);
  border-left: none;
  border-bottom: none;
}
.ornate-frame-inner::after {
  content: '';
  position: absolute;
  bottom: -40px;
  left: -40px;
  width: 24px;
  height: 24px;
  border: 2px solid var(--gold);
  border-right: none;
  border-top: none;
}
```
**Use for:** All major content sections, cards, hero content, form containers. EVERY content block gets a frame.

### 2. Klimt Spiral Divider
```css
.spiral-divider {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 16px;
  padding: 40px 0;
  color: var(--gold);
}
.spiral-divider::before,
.spiral-divider::after {
  content: '';
  flex: 1;
  height: 1px;
  background: linear-gradient(to right, transparent, var(--gold-pale), var(--gold), var(--gold-pale), transparent);
}
.spiral-divider .spiral {
  width: 48px;
  height: 48px;
  border: 2px solid var(--gold);
  border-radius: 50%;
  position: relative;
}
.spiral-divider .spiral::before {
  content: '';
  position: absolute;
  top: 8px;
  left: 8px;
  right: 8px;
  bottom: 8px;
  border: 2px solid var(--gold-light);
  border-radius: 50%;
}
.spiral-divider .spiral::after {
  content: '';
  position: absolute;
  top: 16px;
  left: 16px;
  right: 16px;
  bottom: 16px;
  border: 2px solid var(--gold-pale);
  border-radius: 50%;
}
```
**Use for:** Between major sections. The concentric circles evoke the Klimt Tree of Life spiral.

### 3. Gold Leaf Shimmer Effect
```css
.gold-leaf {
  background: linear-gradient(
    135deg,
    var(--gold-dark) 0%,
    var(--gold) 20%,
    var(--gold-light) 40%,
    var(--gold) 60%,
    var(--gold-dark) 80%,
    var(--gold) 100%
  );
  background-size: 200% 200%;
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}
```
**Use for:** Brand name in hero, special headings, price displays. Gives text a gold leaf appearance.

### 4. Art Nouveau Botanical Border
```css
.botanical-border {
  position: relative;
  border: 1px solid var(--gold-pale);
  padding: 48px;
}
.botanical-border::before {
  content: '❧';
  position: absolute;
  top: -14px;
  left: 50%;
  transform: translateX(-50%);
  background: var(--white);
  padding: 0 16px;
  color: var(--gold);
  font-size: 1.5rem;
}
.botanical-border::after {
  content: '❧';
  position: absolute;
  bottom: -14px;
  left: 50%;
  transform: translateX(-50%) rotate(180deg);
  background: var(--white);
  padding: 0 16px;
  color: var(--gold);
  font-size: 1.5rem;
}
```
**Use for:** Testimonials, pull quotes, featured ingredient highlights, product descriptions.

### 5. Secession Geometric Band
```css
.secession-band {
  height: 32px;
  background: repeating-linear-gradient(
    90deg,
    var(--gold) 0px,
    var(--gold) 16px,
    transparent 16px,
    transparent 24px,
    var(--gold-pale) 24px,
    var(--gold-pale) 28px,
    transparent 28px,
    transparent 32px
  );
  opacity: 0.6;
}
```
**Use for:** Top of page (like the Secession building's golden dome band), footer top border, between major page zones. A geometric rhythm strip.

### 6. Ornamental Corner Flourish (SVG inline)
```css
.corner-flourish {
  position: relative;
}
.corner-flourish::before {
  content: '';
  position: absolute;
  top: -4px;
  left: -4px;
  width: 40px;
  height: 40px;
  border-top: 3px solid var(--gold);
  border-left: 3px solid var(--gold);
  border-top-left-radius: 8px;
}
.corner-flourish::after {
  content: '';
  position: absolute;
  bottom: -4px;
  right: -4px;
  width: 40px;
  height: 40px;
  border-bottom: 3px solid var(--gold);
  border-right: 3px solid var(--gold);
  border-bottom-right-radius: 8px;
}
```
**Use for:** Feature cards, image frames, individual product cards, testimonial boxes.

### 7. Dotted Gold Grid Pattern (Background)
```css
.gold-dot-bg {
  background-image: radial-gradient(circle, var(--gold-pale) 1px, transparent 1px);
  background-size: 24px 24px;
}
```
**Use for:** Subtle background texture on alternate sections (cream + dots). Evokes Klimt's decorative dot fields.

---

## Component Vocabulary

### Navigation
- Fixed at top, white/cream background with bottom border: 1px solid var(--gold-pale)
- Brand name left in Cormorant SC 600, gold-leaf gradient text
- Nav links in Cormorant SC 400, uppercase, letter-spacing 0.2em
- Hover: underline with gold, transition 0.3s
- Active: gold underline, 2px solid
- Optional: thin secession-band above nav (gold geometric strip)

### Hero Section
- Full width, cream or white background
- Large ornate-frame containing:
  - Brand name in Cormorant SC 700, 4-5rem, gold-leaf text
  - Tagline in Cormorant Infant italic, 1.5rem
  - Decorative spiral divider
  - CTA button
- Corner flourishes on the outer frame
- Generous vertical padding (120px+)

### Cards (Products/Ingredients)
- White background with ornate-frame border treatment
- Corner flourishes on each card
- Hover: border color transitions from gold-pale to gold, subtle box-shadow with gold-pale
- Card title in Cormorant Garamond italic
- Category/metadata in Raleway uppercase small
- Price in Cormorant SC with gold-leaf treatment
- Consistent inner padding (32-40px)

### Buttons
- **Primary:** Background var(--gold), color var(--white), Cormorant SC uppercase, letter-spacing 0.15em, padding 16px 40px, border: none, transition all 0.3s
- **Primary hover:** Background var(--gold-dark), subtle transform translateY(-1px)
- **Secondary:** Background transparent, border 2px solid var(--gold), color var(--gold), same typography
- **Secondary hover:** Background var(--gold), color var(--white)
- **Accent (CTA):** Background var(--rose), color var(--white). Hover: var(--rose-light)
- All buttons get subtle corner detail (2px notch corners or slight border-radius: 2px)

### Section Dividers
- Use spiral-divider between major sections
- Use secession-band for zone transitions (e.g., before footer)
- Use botanical-border ❧ symbols for lighter breaks within sections
- Never use plain `<hr>` — every divider is ornamental

### Footer
- Background var(--warm-white), border-top via secession-band pattern
- Three-column layout inside ornate-frame
- Brand name in gold-leaf treatment
- Links in Cormorant SC small caps
- Bottom: thin gold line + copyright in Raleway light
- Botanical ❧ ornaments between footer sections

---

## Provocative Design Moves

1. **EVERY element is framed.** No naked content blocks. Products, text, navigation, hero, testimonials — all wrapped in ornamental borders. This is the Gesamtkunstwerk philosophy: total design.

2. **Gold leaf text effect on key typography.** The brand name, prices, and section titles shimmer with CSS gradient gold. Luxury signaling through type treatment alone.

3. **Concentric circle spirals as section dividers.** Instead of lines or whitespace, Klimt-inspired nested circles mark rhythm. A unique visual motif that becomes brand signature.

4. **Decorative corners on EVERYTHING.** Every card, every panel gets corner flourishes. The cumulative effect creates overwhelming ornamentation that still feels systematic — not chaotic.

5. **Secession geometric bands as architectural elements.** The gold checkerboard/geometric strips at page top and section transitions reference the Secession building dome directly. Structural ornament.

6. **Botanical typography ornaments (❧ hedera).** Using the hedera punctuation symbol as a recurring botanical motif — in borders, dividers, list markers. A period-accurate typographic flourish.

7. **Anti-minimalist whitespace paradox.** Maximum ornamentation AROUND generous whitespace. The frames are dense; the space inside them is breathable. Ornament creates the breathing room, not the other way around.

---

## Page Assignments

### Page 1: Home
Ornate welcome with the full brand statement. Secession band at top, nav with gold-leaf brand name, hero inside massive ornate-frame with corner flourishes, featured collections in framed cards (3-column), philosophy statement in botanical-border pull quote, spiral dividers between all sections, CTA to shop, footer with full ornamental treatment.

### Page 2: Shop All
Product catalog grid. Every product in a corner-flourish card. Filter bar at top inside a subtle ornate frame (face / body / hair / concern / ingredient). Products displayed in 3-column Art Nouveau grid. Each card: product name in Cormorant italic, category in Raleway uppercase, price in gold-leaf, botanical ❧ between details. Hover reveals gold border animation.

### Page 3: Product Detail
Single product showcase. Large ornate-frame hero with product name and key details. Ingredient list as a botanical encyclopedia entry — each key ingredient in its own bordered section with CSS botanical illustration (leaf/flower shapes via CSS). Usage ritual as numbered steps in framed panels. Reviews in botanical-border quote blocks. Related products in corner-flourish cards below.

### Page 4: The Botanical Garden
Ingredient encyclopedia. Hero with "The Botanical Garden" in gold-leaf display type. Grid of ingredient entries, each in ornate frame with: plant name in Cormorant SC, botanical family in Raleway small, description of skin benefits, sourcing origin, traditional uses vs modern science. CSS botanical illustrations (leaf shapes, stem patterns using border-radius and transforms). Secession geometric accents between entries.

### Page 5: Our Atelier
Brand story page. Full-width ornate-frame hero with brand philosophy in Cormorant Infant italic. Timeline of the brand journey with ornamental connectors. Founder section in botanical-border frame. Craftsmanship philosophy as numbered principles in decorated panels. Studio description with gold-dot-bg background texture. Small-batch production explained with ornamental process steps.

---

## Technical Rules

- Self-contained HTML files with embedded `<style>` blocks
- Link to Google Fonts via CDN (Cormorant Garamond, Cormorant SC, Cormorant Infant, Raleway)
- No JavaScript required (CSS-only interactions: hover, focus, transitions)
- No external images — ALL visuals via CSS patterns, gradients, SVG inline, and Unicode ornaments
- Desktop-first with responsive breakpoints at 1024px and 768px
- Each file viewable standalone in browser
- All ornamental pseudo-elements use `aria-hidden` or are purely decorative (no accessibility impact)
- Gold on white: ensure text contrast meets WCAG AA — use var(--gold-dark) or var(--black) for readable text, var(--gold) only for ornamental/decorative elements
