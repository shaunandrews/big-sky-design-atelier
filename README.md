# Big Sky Design Atelier

Coded prototypes for the Automattic Big Sky Design Atelier (Feb 2026).

## Structure

```
prompts/
├── 08-coffee-roastery/    # Wiener Werkstätte geometric craft
│   ├── research/          # References & mood boards
│   ├── mockups/           # HTML/CSS prototypes
│   └── styles.css         # Design system
└── XX-prompt-name/        # Future prompts follow same pattern
```

## Dev Server

```bash
npm start                  # http://localhost:3006
```

Auto-discovers mockups from `prompts/*/mockups/*.html`.
