# Titan Clone — Editorial Wealth Management UI

A static landing page inspired by [Titan](https://www.titan.com)'s paper-and-ink editorial design system. Built as a design reference and front-end exercise — not affiliated with Titan.

## Design System

| Token | Value | Usage |
|-------|-------|-------|
| Onyx | `#000000` | Primary CTA fill |
| Obsidian | `#111111` | Text, borders, icons |
| Graphite | `#615e5b` | Secondary body text |
| Ash | `#888888` | Tertiary / disabled |
| Sand | `#d8d3cc` | Accent surface |
| Linen | `#e9eaeb` | Card wash, nav pills |
| Paper | `#ffffff` | Page canvas |

**Typography:** Inter (Geist substitute) + JetBrains Mono for financial figures.

**Shape:** 160px pill buttons, 140px nav pills, 32px cards — flat, no shadows.

## Sections

- Sticky header with pill navigation
- Hero with AUM / client stats
- Value proposition & specialist advice cards
- Fee comparison (Titan vs traditional advisor)
- Horizontal advisor carousel
- Client stories & key facts
- Footer with offerings links

## Run Locally

No build step required. Open `index.html` in a browser, or serve with any static server:

```bash
npx serve .
```

## Deploy

Works with GitHub Pages — set source to the root branch `/ (root)`.

## Disclaimer

This is an independent UI recreation for educational purposes. All content is illustrative. Titan® is a trademark of Titan Global Capital Management USA LLC.
