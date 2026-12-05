---
name: design-md
description: >-
  Library of 134 ready-made DESIGN.md design systems (colors, typography, spacing, components, rules)
  analysed from real sites such as Stripe, Linear, Vercel, Apple, Notion, Figma, Airbnb, Spotify,
  Tesla, x.ai and Claude. Use when the user asks for a page, UI or restyle that should look like a
  named site or brand ("make it look like Linear", "Stripe-style"), wants a DESIGN.md for the
  project, or wants to pick a visual direction from established design languages.
---

# design-md

Source: https://github.com/VoltAgent/awesome-design-md (MIT, see `LICENSE`).

`designs/<site>.md` holds one DESIGN.md per site. `INDEX.md` lists every site with a one-line
summary of its design language.

## How to use

1. **Pick a design.** If the user named a site, open `designs/<site>.md` (file names are lowercase,
   e.g. `linear.app`, `mistral.ai`, `x.ai`, `together.ai`). Otherwise read `INDEX.md` and propose
   two or three that fit the brief, and let the user choose.
2. **Read the whole file** before writing UI: its frontmatter carries the tokens (colors,
   typography, radii, spacing), the body carries layout, component and do/don't rules.
3. **Apply it.** Map the tokens onto the project's CSS custom properties (this portfolio already
   uses `--accent`, `--ink`, `--bg`, `--display`, `--text` etc.), keep light and dark themes working,
   and follow the component rules.
4. **Project DESIGN.md (optional).** When the user wants a design language to stick for the
   project, copy the chosen file to the repo root as `DESIGN.md` and treat it as the source of truth
   for all later UI work.

## Rules

- These are *inspired interpretations*: use the design language (palette, type scale, spacing,
  component shapes), never the brand's logo, name, trademarks or copy. The page stays the user's.
- Proprietary fonts (Söhne, SF Pro, Circular, …) are not available: use the fallback stack the file
  lists or a close Google Font, and say which one you substituted.
- Combine with `design-taste-frontend` when it is installed: DESIGN.md decides the look, taste-skill
  decides structure, copy and quality gates.
