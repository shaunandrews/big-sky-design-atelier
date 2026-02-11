# Independent Bookshop — Bauhaus Pedagogical — Design System Brief

## Concept

A bookshop website reimagined through Bauhaus pedagogy. Every page is a lesson in form — Albers' color theory becomes the navigation system (genre = color), Kandinsky's point-line-plane becomes the layout logic (books are vertical lines, covers are color planes, sections are geometric compositions). The shop operates as a classroom where browsing is learning, and form follows function with radical clarity.

**Mood:** Academic precision meets warm bookish community — a geometry textbook that smells like old paper and coffee
**Brand name:** FORM & FOLIO

---

## Palette

White-dominant backgrounds with bold primary color accents used functionally (not decoratively). Each primary color maps to a meaning in the navigation system.

```css
:root {
  /* Backgrounds */
  --white:         #FFFFFF;    /* Primary background */
  --off-white:     #F5F3EF;    /* Alternate sections, card backgrounds */
  --warm-gray:     #E8E4DD;    /* Tertiary backgrounds, borders */

  /* Text */
  --black:         #1A1A1A;    /* Primary text, headings */
  --dark-gray:     #3D3D3B;    /* Secondary text, body */
  --mid-gray:      #8A8A82;    /* Muted text, metadata, captions */
  --light-gray:    #C8C4BC;    /* Borders, dividers, rules */

  /* Bauhaus Primary Colors — FUNCTIONAL, not decorative */
  --bauhaus-red:     #D62828;  /* Fiction / Narrative — the emotional triangle */
  --bauhaus-yellow:  #F2B705;  /* Events / Community — the active square */
  --bauhaus-blue:    #1D4E89;  /* Non-fiction / Knowledge — the contemplative circle */

  /* Extended Palette */
  --bauhaus-red-light:    #F5E0E0;  /* Red tint for backgrounds */
  --bauhaus-yellow-light: #FDF4DC;  /* Yellow tint for backgrounds */
  --bauhaus-blue-light:   #DDE6F0;  /* Blue tint for backgrounds */

  /* Kandinsky Shape-Color Mapping */
  /* Triangle = Yellow (dynamic, active) */
  /* Square = Red (grounded, structured) */
  /* Circle = Blue (infinite, contemplative) */
}
```

**Color Rules:**
- **Red (#D62828)** = Fiction, Staff Picks, narrative content. Used as left borders, card accents, triangle markers.
- **Yellow (#F2B705)** = Events, community, happenings. Used as highlights, calendar accents, call-to-action fills.
- **Blue (#1D4E89)** = Non-fiction, knowledge, reference. Used as section backgrounds (tinted), link color, circle markers.
- Never use all three at equal weight on one page. One color dominates per page, the other two support.
- Navigation items get a color dot/shape indicator matching their category.

---

## Typography

**Google Fonts to load:**
```html
<link href="https://fonts.googleapis.com/css2?family=DM+Sans:ital,opsz,wght@0,9..40,300;0,9..40,400;0,9..40,500;0,9..40,700;1,9..40,400&family=DM+Serif+Display&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
```

| Role | Font | Weight | Style |
|------|------|--------|-------|
| **Display / H1** | DM Serif Display | 400 | Normal case, `letter-spacing: -0.02em`, `font-size: 4rem`, `line-height: 1.05`. Large, architectural. Color: `--black` |
| **H2 / Section titles** | DM Sans | 700 | ALL-CAPS, `letter-spacing: 0.15em`, `font-size: 0.875rem`. Small, structural — Bauhaus labels. Color: `--mid-gray` |
| **H3 / Card titles** | DM Serif Display | 400 | Normal case, `font-size: 1.5rem`, `line-height: 1.2`. Color: `--black` |
| **Body text** | DM Sans | 400 | `font-size: 1.0625rem`, `line-height: 1.65`, `color: --dark-gray`. Comfortable reading. |
| **Technical / metadata** | JetBrains Mono | 400 | `font-size: 0.75rem`, `letter-spacing: 0.05em`, ALL-CAPS. For ISBNs, prices, dates, categories. Color: `--mid-gray` |
| **Navigation** | DM Sans | 500 | `font-size: 0.8125rem`, `letter-spacing: 0.12em`, ALL-CAPS. Each nav item prefixed with a colored geometric shape (●, ■, ▲) |
| **Buttons / CTAs** | DM Sans | 700 | `font-size: 0.8125rem`, `letter-spacing: 0.1em`, ALL-CAPS |

---

## Grid & Layout

- **Max content width:** 1200px, centered with `margin: 0 auto`
- **Base unit:** 8px (all spacing in multiples of 8: 8, 16, 24, 32, 48, 64, 80, 120)
- **Section padding:** 80px vertical minimum, 120px for major sections
- **Column grid:** 12 columns, 24px gutter
- **Asymmetric layouts encouraged:** Kandinsky's point-line-plane means compositions don't need to be symmetrical. Use 4/8, 5/7, 3/9 column splits.
- **Vertical lines as structure:** Thin 1px rules (in `--light-gray`) as column dividers — books are vertical lines
- **Horizontal planes as sections:** Full-width color bands (tinted primaries) as section backgrounds

### Kandinsky Layout Logic
- **Point** = A book cover, a dot marker, a single focused element
- **Line** = Book spines (vertical), divider rules, navigation bars, progress indicators
- **Plane** = Full-width color sections, card backgrounds, hero areas

---

## Pattern System (CSS)

### 1. Albers Nested Squares (Card Frame)
```css
.albers-frame {
  padding: 4px;
  background: var(--bauhaus-red);
  display: inline-block;
}
.albers-frame > .inner {
  padding: 4px;
  background: var(--bauhaus-yellow);
}
.albers-frame > .inner > .content {
  background: var(--white);
  padding: 24px;
}
```
**Use for:** Featured book cards, staff pick highlights. The nested border creates an Albers color-study effect. Swap outer/inner colors per genre.

### 2. Geometric Shape Markers
```css
.marker-fiction::before { content: "▲"; color: var(--bauhaus-red); margin-right: 8px; }
.marker-nonfiction::before { content: "●"; color: var(--bauhaus-blue); margin-right: 8px; }
.marker-events::before { content: "■"; color: var(--bauhaus-yellow); margin-right: 8px; }
```
**Use for:** Navigation items, category labels, list items. Kandinsky's shape-color pairings as functional indicators.

### 3. Vertical Line Grid (Book Spine Pattern)
```css
.spine-grid {
  background-image: repeating-linear-gradient(
    90deg,
    var(--light-gray) 0px,
    var(--light-gray) 1px,
    transparent 1px,
    transparent 48px
  );
}
```
**Use for:** Behind book card grids, browse page backgrounds. Books as vertical lines.

### 4. Bauhaus Diagonal Accent
```css
.bauhaus-diagonal {
  position: relative;
}
.bauhaus-diagonal::after {
  content: "";
  position: absolute;
  top: 0;
  right: 0;
  width: 80px;
  height: 80px;
  background: linear-gradient(135deg, var(--bauhaus-yellow) 50%, transparent 50%);
  pointer-events: none;
}
```
**Use for:** Corner accent on hero sections, featured cards. Asymmetric compositional tension.

### 5. Color Plane Section
```css
.plane-red { background: var(--bauhaus-red-light); border-top: 3px solid var(--bauhaus-red); }
.plane-yellow { background: var(--bauhaus-yellow-light); border-top: 3px solid var(--bauhaus-yellow); }
.plane-blue { background: var(--bauhaus-blue-light); border-top: 3px solid var(--bauhaus-blue); }
```
**Use for:** Full-width section backgrounds. Each page uses primarily one color plane with minor accents in the other two.

---

## Component Vocabulary

### Navigation
- Fixed top bar, white background, 1px bottom border in `--light-gray`
- Left: Brand wordmark "FORM & FOLIO" in DM Serif Display, normal case, `font-size: 1.25rem`
- Right: Nav items in DM Sans 500, ALL-CAPS, `letter-spacing: 0.12em`, `font-size: 0.8125rem`
- Each nav item prefixed with a colored geometric shape: `▲ BROWSE` (red), `■ EVENTS` (yellow), `● ABOUT` (blue)
- Active state: bottom border in the item's assigned color, 3px solid
- Hover: text color transitions to the item's assigned color

### Hero Section
- White or off-white background
- Asymmetric 5/7 or 4/8 column split
- Left column: large DM Serif Display heading (4rem), small ALL-CAPS label above in `--mid-gray`
- Right column: geometric composition — overlapping colored rectangles suggesting book spines/covers
- Composed purely with CSS (colored divs, not images)
- One primary color dominates the composition

### Cards (Book Cards)
- White background, 1px border `--light-gray`
- Top: colored rectangle (genre color, 100% width, 8px tall) as "cover plane"
- Body: title in DM Serif Display 1.25rem, author in DM Sans 400, metadata in JetBrains Mono
- Left border: 3px solid in genre color on hover
- Bottom: price in JetBrains Mono, small geometric shape matching genre
- No rounded corners anywhere. All sharp rectangles.

### Buttons
- **Primary:** `background: var(--black)`, `color: var(--white)`, `padding: 14px 32px`, `letter-spacing: 0.1em`, ALL-CAPS, DM Sans 700, sharp corners
- **Secondary:** `background: transparent`, `border: 2px solid var(--black)`, `color: var(--black)`, same padding/type
- **Color CTA:** `background: var(--bauhaus-yellow)`, `color: var(--black)`, used only for primary actions (Add to Cart, Register)
- **Hover (all):** `transform: translate(-2px, -2px); box-shadow: 4px 4px 0 var(--black)` — Bauhaus offset shadow effect

### Section Dividers
- Thin 1px rule in `--light-gray` with a centered colored geometric shape:
  ```css
  .divider { border-top: 1px solid var(--light-gray); position: relative; margin: 80px 0; }
  .divider::after { content: "●"; position: absolute; top: -10px; left: 50%; transform: translateX(-50%); background: var(--white); padding: 0 16px; color: var(--bauhaus-blue); font-size: 1rem; }
  ```

### Footer
- `--off-white` background, generous padding (80px top)
- Three-column layout: Links, Contact info, Newsletter signup
- Top border: composite stripe of all three primary colors (3px each, side by side)
  ```css
  .footer { border-top: 3px solid var(--bauhaus-red); box-shadow: inset 0 3px 0 var(--bauhaus-blue), inset 0 6px 0 var(--bauhaus-yellow); }
  ```
- Typography: DM Sans 400, small text in `--mid-gray`
- Bottom: "A lesson in form" tagline in JetBrains Mono, centered

---

## Provocative Design Moves

1. **Color-as-navigation-system:** Each primary color means something functional — red=fiction, yellow=events, blue=nonfiction. Users learn the color language as they browse, turning navigation into a Bauhaus lesson.

2. **Geometric shape prefixes on all navigation:** Every nav item and category label starts with ▲, ■, or ● in its assigned color. This is unusual for web design but directly references Kandinsky's shape-color pairings.

3. **No images anywhere — purely typographic and geometric:** Book covers are represented as colored rectangles with title typography. This is radical for a bookshop but treats the catalog as a design exercise. Each "cover" is a CSS composition.

4. **Albers nested-square card framing:** Featured items get concentric colored borders (like Albers' Homage to the Square) where the color combination encodes genre information.

5. **Asymmetric Kandinsky compositions instead of centered heroes:** Hero sections use deliberate 4/8 or 5/7 column splits with off-center geometric shapes. Nothing is centered unless it's a point (●) element.

6. **The Bauhaus curriculum wheel as site architecture:** The About page presents the shop's organization as a circular curriculum diagram (CSS-only), with departments radiating from the center like the famous Bauhaus teaching diagram.

7. **Book spines as vertical line grid:** The browse page uses a repeating vertical-line background pattern, treating the space between books as the primary visual rhythm, not the books themselves.

---

## Page Assignments

### Page 1: Home
Geometric book compositions as hero (CSS rectangles suggesting stacked books/covers), staff picks in Albers color-study frames, events calendar preview with yellow-dominant styling, newsletter signup with geometric input fields. **Dominant color: balanced — all three appear but in different sections.**

### Page 2: Browse
Full catalog page organized by Bauhaus principles. Color-coded genre filters (red/yellow/blue toggles). Book cards in a grid with vertical spine-line background. Each card shows a colored "cover plane" rectangle, title, author, price. Filterable by format (shape), genre (color), length (size). **Dominant color: red (fiction is the largest category).**

### Page 3: Staff Picks
Curated selections in large Albers-framed cards. Extended reviews with generous typography. Each pick presented as a "design exercise" with a rationale note about why it was chosen. Two-column asymmetric layout. **Dominant color: red with blue accents.**

### Page 4: Events
Author readings, book clubs, workshops as a Bauhaus curriculum schedule. Calendar-style layout with geometric time blocks. Each event type gets a shape marker. Past event archive below. **Dominant color: yellow.**

### Page 5: About
Shop history and philosophy. The team presented as "faculty" with geometric portrait placeholder shapes (circle for one, square for another, triangle for another). Community partnerships. Features the Bauhaus curriculum wheel diagram rendered in CSS. **Dominant color: blue.**

### Page 6: Visit
Location, hours, café menu, neighborhood guide. Clean informational layout. Map area represented as geometric grid. Accessibility info prominent. **Dominant color: yellow with blue accents.**

### Page 7: Contact
General inquiries form, book order requests, event proposals, press. Clean form with geometric input styling. Each form section labeled with a colored shape marker. **Dominant color: blue.**

---

## Technical Rules

- Self-contained HTML files with embedded `<style>` blocks
- Link to shared Google Fonts via CDN (DM Sans, DM Serif Display, JetBrains Mono)
- No JavaScript required (CSS-only interactions: hover, focus, transitions)
- No external images — use CSS patterns, gradients, geometric shapes, and Unicode symbols for all visual elements
- Desktop-first with responsive breakpoints at 900px and 600px
- Each file viewable standalone
- All corners sharp (no `border-radius`) — Bauhaus geometry is precise
- Consistent 8px base unit across all spacing
