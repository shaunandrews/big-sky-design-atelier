# Plant Shop / Florist — Design System Brief

## Concept

A plant shop website that looks like a corrupted botanical database terminal — scientific herbarium archives viewed through a malfunctioning CRT monitor. Every plant is a taxonomic record in a system that's glitching out. Clinical precision meets digital decay. The shop is called **CHLOROPHYLL_DB** (styled as a database name).

**Mood:** Abandoned research terminal in a bio-lab, still running, still cataloging — but the data is corrupting beautifully.
**Brand name:** CHLOROPHYLL_DB

---

## Palette

```css
:root {
  /* Backgrounds */
  --black:          #0a0a0a;    /* Primary background — CRT off-black */
  --dark-green:     #0d1a0d;    /* Alternate sections — barely-there green tint */
  --panel-bg:       #0f150f;    /* Card/panel backgrounds */
  --terminal-bg:    #0a120a;    /* Code block / terminal areas */

  /* Text — phosphor greens */
  --green-bright:   #00ff41;    /* Primary text — classic terminal phosphor */
  --green-mid:      #00cc33;    /* Secondary text, labels */
  --green-dim:      #338033;    /* Muted text, metadata, borders */
  --green-ghost:    #1a3d1a;    /* Very faint — scanlines, subtle borders */

  /* Accents */
  --glitch-magenta: #ff00ff;    /* Glitch artifacts, error states, hover accents */
  --glitch-cyan:    #00ffff;    /* Secondary glitch, data highlights */
  --amber-warning:  #ffaa00;    /* Warnings, prices, CTAs */

  /* Utility */
  --white:          #e0ffe0;    /* High-emphasis text (green-tinted white) */
  --scanline:       rgba(0, 255, 65, 0.03); /* Scanline overlay */
}
```

**Rule:** Electric green is the primary color for ALL text and UI elements. Magenta and cyan appear ONLY as glitch artifacts — chromatic aberration offsets, hover states, and error indicators. Amber is reserved for prices and primary CTAs. The background is always near-black.

---

## Typography

**Google Fonts to load:**
```html
<link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:ital,wght@0,300;0,400;0,500;0,700;1,400&family=Space+Mono:wght@400;700&display=swap" rel="stylesheet">
```

| Role | Font | Weight | Style |
|------|------|--------|-------|
| **Display / H1** | Space Mono | 700 | ALL-CAPS, letter-spacing: 0.2em, green-bright, text-shadow glow |
| **H2 / Section titles** | IBM Plex Mono | 500 | ALL-CAPS, letter-spacing: 0.15em, green-mid, prefixed with `//` or `>` |
| **H3 / Card titles** | IBM Plex Mono | 700 | Sentence case italic, green-bright |
| **Body text** | IBM Plex Mono | 400 | 14px/1.7, green-mid |
| **Taxonomy labels** | IBM Plex Mono | 300 | 11px ALL-CAPS, letter-spacing: 0.3em, green-dim |
| **Navigation** | Space Mono | 400 | ALL-CAPS, 13px, letter-spacing: 0.15em |
| **Buttons / CTAs** | Space Mono | 700 | ALL-CAPS, amber-warning for primary, green-bright for secondary |

---

## Grid & Layout

- **Max content width:** 1200px, centered
- **Base unit:** 8px (all spacing in multiples of 8)
- **Section padding:** 80px vertical minimum
- **Column grid:** 12 columns, 24px gutter
- **Layout notes:** Rigid grid with intentional breaks — elements occasionally offset by 2-4px to simulate glitch displacement. Use `border: 1px solid var(--green-ghost)` extensively for panel framing. Everything feels like a database UI with bordered cells and panels.

---

## Pattern System (CSS)

### 1. Scanline Overlay
```css
.scanlines::after {
  content: '';
  position: absolute;
  inset: 0;
  background: repeating-linear-gradient(
    0deg,
    transparent,
    transparent 2px,
    var(--scanline) 2px,
    var(--scanline) 4px
  );
  pointer-events: none;
  z-index: 10;
}
```
**Use for:** Full-page overlay on body or hero sections. Subtle CRT effect.

### 2. Phosphor Glow
```css
.glow {
  text-shadow:
    0 0 4px var(--green-bright),
    0 0 8px rgba(0, 255, 65, 0.4),
    0 0 16px rgba(0, 255, 65, 0.15);
}
```
**Use for:** H1 headlines, brand name, hover states on nav items.

### 3. Glitch Displacement (CSS only)
```css
.glitch {
  position: relative;
}
.glitch::before,
.glitch::after {
  content: attr(data-text);
  position: absolute;
  inset: 0;
}
.glitch::before {
  color: var(--glitch-magenta);
  clip-path: inset(20% 0 50% 0);
  transform: translateX(-3px);
  opacity: 0.7;
}
.glitch::after {
  color: var(--glitch-cyan);
  clip-path: inset(60% 0 10% 0);
  transform: translateX(3px);
  opacity: 0.7;
}
```
**Use for:** Brand name in hero, section titles on hover, decorative text elements. Use `data-text` attribute to duplicate content.

### 4. Terminal Cursor Blink
```css
@keyframes blink {
  0%, 100% { opacity: 1; }
  50% { opacity: 0; }
}
.cursor::after {
  content: '█';
  animation: blink 1s step-end infinite;
  color: var(--green-bright);
  margin-left: 4px;
}
```
**Use for:** Search inputs, form fields, loading indicators.

### 5. Data Corruption Bar
```css
.corruption-bar {
  height: 2px;
  background: linear-gradient(
    90deg,
    var(--green-bright) 0%,
    var(--green-bright) 30%,
    var(--glitch-magenta) 31%,
    var(--glitch-magenta) 35%,
    transparent 36%,
    transparent 40%,
    var(--green-bright) 41%,
    var(--green-bright) 70%,
    var(--glitch-cyan) 71%,
    var(--glitch-cyan) 75%,
    var(--green-bright) 76%
  );
}
```
**Use for:** Section dividers, horizontal rules, decorative lines between content blocks.

---

## Component Vocabulary

### Navigation
- Black background with `border-bottom: 1px solid var(--green-ghost)`
- Brand name left-aligned with glitch effect, nav links right-aligned
- Links in green-dim, hover to green-bright with glow
- Active link has `border-bottom: 1px solid var(--green-bright)`
- Fixed position. Feels like a terminal menu bar.

### Hero Section
- Full-width, generous padding (120px+)
- Large ASCII-art or CSS-drawn botanical illustration (using box-drawing characters or CSS shapes)
- H1 with glitch effect + phosphor glow
- Subtitle styled as terminal output: `> INITIALIZING CATALOG... [OK]`
- Scanline overlay

### Cards (Plant Cards)
- `border: 1px solid var(--green-ghost)` on dark background
- Hover: border shifts to green-bright, subtle glow on card
- Top of card: CSS botanical illustration placeholder (geometric plant shape)
- Taxonomy label at top: `FAMILY: ARACEAE // GENUS: MONSTERA`
- Plant name as H3 in italic
- Common name, light/water needs as icon-less metadata in green-dim
- Price in amber-warning
- Layout resembles a database record or specimen card

### Buttons
- **Primary:** `background: var(--amber-warning); color: var(--black);` — bold, ALL-CAPS Space Mono. Hover: subtle flicker effect.
- **Secondary:** `border: 1px solid var(--green-bright); color: var(--green-bright); background: transparent;` — Hover: filled green with black text.
- **All buttons** have `font-family: 'Space Mono'` and slight letter-spacing.

### Section Dividers
- Use corruption-bar pattern
- Or: `── // SECTION_NAME // ──────────────` styled as terminal divider

### Footer
- Same black background, top border of green-ghost
- Three columns of metadata: links, location, system status
- "System status" column shows fake uptime: `UPTIME: 847d 12h 33m` and `RECORDS: 1,247 specimens`
- Very bottom: `© 2026 CHLOROPHYLL_DB // ALL RECORDS CLASSIFIED`

---

## Provocative Design Moves

1. **Taxonomy labels AS the primary design element.** Every plant card leads with its scientific classification in tiny ALL-CAPS tracking — family, genus, species — before the common name. The shop feels like browsing a research database, not a retail store.

2. **CSS-only botanical line drawings.** Use box-drawing characters (─ │ ┌ ┐ └ ┘ ├ ┤), Unicode botanical symbols, or CSS border/shape compositions to create abstract plant silhouettes. No images — everything is "rendered" by the terminal.

3. **Persistent glitch artifacts.** Random elements have permanent chromatic aberration (the magenta/cyan offset). Not on hover — always there. Some text appears to have "failed to render" with corrupted characters or `[DATA_CORRUPT]` placeholders.

4. **Terminal command aesthetic for all interactions.** The search bar shows `> QUERY:` with a blinking cursor. Filter options look like command flags: `--light:low`, `--size:large`, `--pet-safe:true`. Breadcrumbs show as file paths: `/shop/araceae/monstera-deliciosa`.

5. **Fake system metadata everywhere.** Timestamps, record IDs, file sizes, checksums scattered in margins and footers of cards. `REC#00847 | LAST_SCAN: 2026.02.11 | INTEGRITY: 94.7%`. It's decoration pretending to be data.

6. **Scanline overlay on the entire page.** The whole site has a subtle repeating scanline pattern as if viewed on an old CRT. It's barely visible but gives everything that "looking through a screen" quality.

7. **Section headers as terminal commands.** Instead of "Our Plants" it says `> ls /catalog/available --sort:family`. Instead of "About" it says `> cat /system/about.txt`. The navigation between sections feels like navigating a filesystem.

---

## Page Assignments

### Page 1: Home
The boot screen / main terminal. Hero with glitch brand name + ASCII plant art, featured "specimens" (3-4 plant cards), care philosophy as terminal output text, nav to catalog. Include a fake "boot sequence" at the very top: system messages loading. Section for "RECENTLY_CATALOGED" specimens and "SYSTEM_NOTICES" (seasonal care tips styled as system alerts).

### Page 2: Shop
The database browser. Grid of plant cards with terminal-style filter bar at top (`--light`, `--size`, `--difficulty`, `--pet-safe`). Cards show taxonomy, common name, care icons as text characters, price in amber. Sidebar or top bar shows active filters as command flags. Include pagination styled as `PAGE 1/12 | SHOWING RECORDS 1-24 OF 287`. 12-16 plant cards with varied data.

### Page 3: About
`cat /system/about.txt` — the shop story told as terminal output. Scrolling text blocks with `>` prefixes. Sustainability as "SYSTEM_PROTOCOLS." Growing methods as "CULTIVATION_ALGORITHMS." Staff as "AUTHORIZED_USERS" with terminal-style profiles. Include "system architecture" diagram showing the shop's values as a network/flowchart using box-drawing characters.

### Page 4: Visit Us
`locate /node/physical` — Location info styled as a network node description. Hours as a data table with terminal borders. "Browse-before-you-buy" policy as a `README.txt` file display. Parking info as `DOCKING_PROTOCOLS`. Map placeholder as ASCII art grid.

### Page 5: Contact
`open /comm/channel` — Contact form styled as terminal input. Each field is a command prompt. Plant questions, special requests, consultation booking as different "communication protocols." Include a FAQ section styled as `man chlorophyll_db` (manual page format).

---

## Technical Rules

- Self-contained HTML files with embedded `<style>` blocks
- Link to Google Fonts (IBM Plex Mono + Space Mono) via CDN
- No JavaScript — CSS-only interactions (hover, focus, animations)
- No external images — use CSS patterns, Unicode characters, and box-drawing characters for ALL visual elements
- Desktop-first with responsive breakpoints at 768px and 480px
- Each file viewable standalone
- Use `data-text` attributes on glitch elements for the CSS pseudo-element technique
- Box-drawing chars for borders/dividers: ─ │ ┌ ┐ └ ┘ ├ ┤ ┬ ┴ ┼ ═ ║ ╔ ╗ ╚ ╝
