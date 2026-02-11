# Big Sky Design Atelier — Feb 2026

## What
Automattic Design Atelier to improve Big Sky design output quality. Two-day design sprint (Feb 19-20) producing high-quality site mockups from assigned prompts.

## Goal
Design sites that are provocative, risk-taking, and not "immediately doable." More Cargo/Readymag, less ThemeForest. Designs that AI wouldn't easily produce.

## Context
- **P2 Post:** https://designexp2.wordpress.com/2026/02/11/big-sky-design-atelier-feb-2026/
- **Posted by:** Melody Michaud (@melomichaud)
- **Target audience:** Small service businesses (CIAB)
- **Reviewers:** @pablohoneyhoney and @evilluendas
- **Connection:** Big Sky quality + CIAB + Dotcom store templates

## Our Prompts

### Prompt 8: Coffee Roastery ✅
**Brand:** WIEN RÖSTEREI | **Style:** Wiener Werkstätte geometric craft
**Pages (5):** Home, Collection, Subscriptions, FAQ, Contact
**Design system:** `prompts/08-coffee-roastery/design-system.md`
**Status:** Complete. White-dominant palette with black geometric forms and gold accents. Josefin Sans + Cormorant Garamond + JetBrains Mono.

### Prompt 2: Cooking Workshops ✅
**Brand:** SHUN 旬 | **Style:** Japanese minimalism — ma (negative space), thin strokes, muted earth tones
**Pages (8):** Home, Workshops, Kitchen, About, Gift Certificates, FAQ, Book, Contact
**Design system:** `prompts/02-cooking-workshops/design-system.md`
**Status:** Complete. White space-forward, Cormorant + Karla + IBM Plex Mono.

### Prompt 1: Hair Salon ⚠️ Needs Revision
**Brand:** CHOP SHOP | **Style:** Brutalist punk — black/white/electric blue (#0055ff), massive type, 4px borders, overlapping elements
**Pages (7):** Home, Services, Portfolio, Stylists, Booking, Shop, Contact
**Design system:** `prompts/01-hair-salon/design-system.md`
**Status:** All 7 pages built but need revision. Feedback: too similar to cooking workshop aesthetic, missing organic/gritty texture from original prompt. Cross-pollination from prior prompts contaminating voice and visual language. Needs better isolation and stronger brand differentiation.

### Prompt 4: Yoga Studio ✅
**Brand:** SOFT RIOT YOGA | **Style:** Risograph / zine culture — grainy textures, misregistration, collage layouts, DIY community energy
**Pages (6):** Home, Schedule, Classes & Workshops, Pricing, Teachers, Contact
**Design system:** `prompts/04-yoga-studio/design-system.md`
**Status:** Complete. Warm cream paper background, 3-color riso inks (coral/blue/yellow). Space Grotesk + Space Mono. 22 references including Google/Bing image search moodboards.

### Prompt 6: Ceramics Studio ✅
**Brand:** (Mingei-inspired) | **Style:** Japanese mingei folk craft × contemporary gallery — wabi-sabi, warm clay tones, imperfect forms
**Pages (8):** Home, Shop, Tableware, Vessels, Planters, Home Objects, About, Contact
**Design system:** `prompts/06-ceramics-studio/design-system.md`
**Status:** Complete. Warm, sunlit studio feel. Celebrates irregularity and material honesty.

### Prompt 7: Organic Skincare ✅
**Brand:** AURUM BOTANICA | **Style:** Viennese Secession ornamental excess — Klimt gold leaf, Art Nouveau botanical borders, decorative frames on everything
**Pages (5):** Home, Shop All, Product Detail, Botanical Garden, Our Atelier
**Design system:** `prompts/07-organic-skincare/design-system.md`
**Status:** Complete. White/cream backgrounds with gold ornamental frames, CSS-only botanical illustrations, Cormorant Garamond + Cormorant SC + Raleway. 24 reference screenshots. Maximum ornamentation that still breathes.

### Prompt 9: Homeware & Gifts ✅
**Brand:** OGGETTO | **Style:** Italian Radical Design / Memphis Group — clashing colors, geometric chaos, intellectual rebellion
**Pages (8):** Home, New In, Textiles, Lighting, Tabletop, Decorative, Blog, Contact
**Design system:** `prompts/09-homeware-gifts/design-system.md`
**Status:** Complete. Bold Memphis colors, clashing patterns, deliberately provocative layouts.

## Deployment
- **Vercel (production):** https://big-sky-design-atelier.vercel.app
- **Local gallery:** http://localhost:3006 (auto-discovers all prompts)

## GitHub
- **Repo:** https://github.com/shaunandrews/big-sky-design-atelier
- **Skill:** https://github.com/shaunandrews/agent-skills/tree/main/skills/design-atelier

## Known Issues
- **Cross-prompt pollution:** Sub-agents inherit session context from prior prompts, causing aesthetic and copy drift. Fix: isolate agents with only design system + prompt, write explicit brand voice guides, lean harder into each prompt's unique weirdness.

## Structure
```
prompts/
├── 01-hair-salon/          # Brutalist punk — needs revision
├── 02-cooking-workshops/   # Japanese minimalism — complete
├── 04-yoga-studio/         # Risograph / zine culture — complete
├── 06-ceramics-studio/     # Mingei folk craft — complete
├── 07-organic-skincare/    # Viennese Secession — complete
├── 08-coffee-roastery/     # Wiener Werkstätte — complete
├── 09-homeware-gifts/      # Italian Radical Design — complete
│   ├── research/           # References, mood boards, notes
│   ├── mockups/            # HTML/CSS prototypes
│   └── design-system.md   # Full design brief
```

## Claimed Prompts (from P2)
- **Prompt 5 (Plant Shop):** Diana Costa
- **Prompt 8 (Coffee Roastery):** Shaun Andrews / Bond

## All 9 prompts documented at `docs/prompts.md`
