# Big Sky Design Atelier — Feb 2026

## What
Automattic Design Atelier to improve Big Sky design output quality. Two-day design sprint (Feb 19-20) producing high-quality site mockups from assigned prompts.

## Goal
Design sites that are provocative, risk-taking, and not "immediately doable." More Cargo/Readymag, less ThemeForest. Designs that AI wouldn't easily produce.

## Context
- **P2 Post:** https://designexp2.wordpress.com/2026/02/11/big-sky-design-atelier-feb-2026/
- **Posted by:** Melody Michaud (@melomichaud)
- **Event dates:** Feb 19-20, 2026
- **Target audience:** Small service businesses (CIAB)
- **Reviewers:** @pablohoneyhoney and @evilluendas
- **Connection:** Big Sky quality + CIAB + Dotcom store templates

## Status: COMPLETE ✅

**15 prompts · 100 pages · 15 reference boards = 115 total HTML files**

All prompts fully built with research (30-40 references each), design systems, and 7 mockup pages each. Deployed to Vercel.

## Deployment
- **Vercel (production):** https://big-sky-design-atelier.vercel.app
- **Local gallery:** http://localhost:3006 (auto-discovers all prompts)
- **dist/ directory** contains all 15 prompts for Vercel deployment

## All 15 Prompts

| # | Business | Design Movement | Brand Name |
|---|----------|----------------|------------|
| 1 | Hair Salon | Brutalist | CHOP SHOP |
| 2 | Cooking Workshops | Japanese Minimalism | SHUN 旬 |
| 3 | Massage Spa | Nordic | STILLE |
| 4 | Yoga Studio | Risograph / Zine Culture | SOFT RIOT YOGA |
| 5 | Plant Shop | *(claimed by Diana Costa)* | — |
| 6 | Ceramics Studio | Japanese Mingei Folk Craft | — |
| 7 | Organic Skincare | Viennese Secession | AURUM BOTANICA |
| 8 | Coffee Roastery | Wiener Werkstätte | WIEN RÖSTEREI |
| 9 | Homeware & Gifts | Italian Radical Design / Memphis | OGGETTO |
| 10 | Tattoo Studio | Swiss International × Psychedelia | NEEDLEWERK |
| 11 | Bookshop | Bauhaus Pedagogical | FORM & FOLIO |
| 12 | Bakery | Mexican Muralism × Folk Art | LA MASA SAGRADA |
| 13 | Dog Groomer | De Stijl / Mondrian | BLOK & BORSTEL |
| 14 | Record Shop | Saul Bass × Film Noir | REEL NOIR RECORDS |
| 15 | Tailor | Constructivist Propaganda | КРАСНЫЙ ПОРТНОЙ |

## GitHub
- **Repo:** https://github.com/shaunandrews/big-sky-design-atelier
- **Skill:** https://github.com/shaunandrews/agent-skills/tree/main/skills/design-atelier

## Structure
```
prompts/
├── 01-hair-salon/          # Brutalist — CHOP SHOP
├── 02-cooking-workshops/   # Japanese — SHUN
├── 03-massage-spa/         # Nordic — STILLE
├── 04-yoga-studio/         # Risograph — SOFT RIOT YOGA
├── 05-plant-shop/          # (Diana Costa)
├── 06-ceramics-studio/     # Mingei folk craft
├── 07-organic-skincare/    # Viennese Secession — AURUM BOTANICA
├── 08-coffee-roastery/     # Wiener Werkstätte — WIEN RÖSTEREI
├── 09-homeware-gifts/      # Memphis — OGGETTO
├── 10-tattoo-studio/       # Swiss × Psychedelia — NEEDLEWERK
├── 11-bookshop/            # Bauhaus — FORM & FOLIO
├── 12-bakery/              # Mexican Muralism — LA MASA SAGRADA
├── 13-dog-groomer/         # De Stijl — BLOK & BORSTEL
├── 14-record-shop/         # Saul Bass — REEL NOIR RECORDS
├── 15-tailor/              # Constructivist — КРАСНЫЙ ПОРТНОЙ
│   ├── research/           # References, mood boards, notes
│   ├── mockups/            # HTML/CSS prototypes
│   └── design-system.md   # Full design brief
dist/                       # All 15 prompts for Vercel deployment
```

## Known Issues
- **Cross-prompt pollution:** Sub-agents inherit session context from prior prompts, causing aesthetic and copy drift. Fix: isolate agents with only design system + prompt, write explicit brand voice guides, lean harder into each prompt's unique weirdness.
- **Prompt 1 (CHOP SHOP)** may still need revision from earlier cross-pollination issue.

## All prompts documented at `docs/prompts.md`
