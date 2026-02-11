# Design Direction — Organic Skincare × Viennese Secession

## What the References Reveal

The Viennese Secession wasn't decoration *on* things — it was decoration *as* the thing. Klimt's gold patterns aren't wallpaper behind figures; the pattern IS the composition. Moser's borders don't frame content; they're content themselves. This is the critical insight: **ornamentation must be structural, not cosmetic.**

The luxury skincare industry (Aesop, Byredo, Drunk Elephant) has settled into a clean minimalist consensus — lots of whitespace, sans-serif type, restrained palettes. This is our opportunity: maximum ornamentation reads as radical differentiation. Nobody in this space is doing what we're about to do.

## Key Design Decisions

1. **White gallery walls, gold ornament** — The Secession building itself: white structure crowned with gold. Not a dark/moody site. Cream/white backgrounds let the gold sing.

2. **Every element framed** — Product cards, text sections, navigation items, buttons — all get decorative borders. This is the Gesamtkunstwerk philosophy: nothing left undesigned.

3. **CSS-only ornamentation** — All patterns built with gradients, pseudo-elements, SVG inlines, and border techniques. No image dependencies for ornament. This keeps it performant and resolution-independent.

4. **Klimt spiral as signature motif** — The Tree of Life spiral becomes our recurring element: in corners, as dividers, in loading states, as hover effects. One motif, infinite applications.

5. **Botanical illustration meets skin science** — The Botanical Garden page is where Art Nouveau botanical plates meet modern ingredient transparency. Each plant rendered in decorative detail but backed by real science.

6. **Typography does the heavy lifting** — Ornate serif display type (Cormorant Garamond) carries the Secession feeling in text-heavy sections. The font itself is ornamental.

## Risks & Mitigations

- **Cluttered feel** → Generous padding inside frames. Ornament frames space, doesn't fill it.
- **Performance** → CSS-only patterns, no heavy images for decoration. SVGs inlined and optimized.
- **Accessibility** → Gold on white needs careful contrast ratios. Black line work ensures readability. Ornamental elements are decorative (aria-hidden).
- **Dated feel** → Keep the ornament vocabulary tight (spirals, botanicals, geometric frames) rather than grabbing every Art Nouveau motif. Consistency prevents pastiche.
