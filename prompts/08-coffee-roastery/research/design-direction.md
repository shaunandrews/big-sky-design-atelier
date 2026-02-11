# Coffee Roastery — Design Direction

## Source: Wiener Werkstätte / Vienna Secession

### Key Visual Elements
- **Hoffmann checkerboard** — The signature motif. Black/white grid used on everything from silver boxes to architecture (Fledermaus Cabaret floors). Tight, rectilinear, obsessive repetition.
- **Moser's geometric precision** — Bold geometry, clean lines, simplified sans-serif lettering. Interlocking forms. The WW letterhead as blueprint: regimented boxes, borders, same line weights throughout.
- **Gesamtkunstwerk** — "Total work of art." Every element unified: type, layout, ornament, spacing all share the same geometric DNA.
- **Gold + Black + White** — The Klimt palette. Precious metallic accents against severe monochrome. Gold as luxury signal, not decoration.
- **Sunburst / radial patterns** — Art Deco inheritance. Stepped geometric frames. Zigzag moderne details.
- **Ornamental geometry, not organic ornament** — Unlike Art Nouveau's curves, Werkstätte ornament is built from squares, circles, and straight lines.

### Design Principles for the Site
1. **Grid as religion** — Everything snaps to a visible geometric system
2. **Checkerboard as texture** — Used structurally (navigation, section dividers, backgrounds), not just decoratively
3. **Gold sparingly** — Accent color for CTAs, key typography, interactive states
4. **Stepped/layered frames** — Products and sections presented in geometric borders that reference Hoffmann's architecture
5. **Typography** — Strong geometric sans-serifs mixed with elegant serifs. All-caps for navigation. Generous letter-spacing.
6. **Black dominance** — Dark mode by default. The gold glows against it.
7. **Intentional severity** — Let white space and geometry create the luxury, not photos

### Palette
- `#0a0a0a` — Near black (primary background)
- `#151515` — Dark gray (card/section backgrounds)
- `#e8e8e8` — Off-white (primary text)
- `#c9a84c` — Werkstätte gold (accent)
- `#8a7435` — Muted gold (secondary accent)
- `#ffffff` — Pure white (geometric patterns, high contrast)
- `#333333` — Medium gray (borders, subtle elements)

### Typography Direction
- **Display/Headings:** Geometric, high-contrast. Think: tight letter-spacing, all-caps, gold accents.
- **Body:** Clean serif for warmth and coffeehouse culture reference.
- **Monospace touches** for technical details (origin, altitude, tasting notes).

### Pattern Library (CSS)
- Hoffmann checkerboard (repeating 8px squares)
- Sunburst radials (conic-gradient)
- Stepped Art Deco frames (nested borders with offset)
- Zigzag borders (clip-path or SVG)
- Geometric dividers (lines + circles + squares)

### Pages & Approach
1. **Home** — Full-bleed hero with geometric sunburst. Featured roast in stepped frame. Navigation as geometric bar with checkerboard accent.
2. **Coffee Collection** — Grid of cards, each in stepped frame. Filterable. Flavor profiles as geometric icons (circle = fruity, triangle = bright, square = bold).
3. **Subscriptions** — Three columns, increasing ornamentation. Stepped borders get more elaborate with price.
4. **FAQs** — Accordion with geometric toggle icons. Clean, severe.
5. **Contact** — Form styled as a Werkstätte correspondence. Geometric frames around inputs.

### Provocative Moves
- Navigation that uses checkerboard pattern as interactive hover state
- Product cards with Art Deco stepped borders that animate on hover
- A geometric pattern system that subtly shifts per page (different Moser pattern per section)
- Typography mixing that feels museum-catalog meets specialty coffee
- Subscription tiers visualized as architectural elevations (more ornate = higher tier)
