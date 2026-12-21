# AP Guard design system

This folder is the code side of the AP Guard design system in Figma:
https://www.figma.com/design/3Xj4E7RUkm55pMM3rvVZ5P (version "Design system v2").

Figma comes first. When the design changes, it changes in Figma, and this folder is updated to match.

| File | What it is |
| --- | --- |
| `tokens.css` | Every Figma variable as a CSS variable: colors (Light and Dark), spacing, corner radius, font sizes, line heights, font weights and shadows. It also has one CSS class for each of the 24 Figma text styles. |
| [`FIGMA-TO-CODE.md`](FIGMA-TO-CODE.md) | A plain-language guide that matches Figma to code: variables, text styles, components and the 23 screens. Start here if you want to rebuild a screen from code in Figma. |
| `palette.html` / `palette.png` | The Figma page "Color palette – from references", where the colors came from. |

## What the design system covers

- **Color:** 86 base colors (`--indigo-600`) and 60 color tokens with a meaning (`--color-text-primary`). Each token has a Light and a Dark value. Dark mode switches on with `data-theme="dark"` on the page.
- **Typography:** 2 fonts and 24 text styles in Material-style groups: Display, Headline, Title, Body, Label and Mono.
- **Spacing:** one scale based on 4px, from `--space-0` to `--space-96`.
- **Corner radius:** 6 steps: `xs` 4, `sm` 8, `md` 12, `lg` 16, `xl` 24 and `full`.
- **Elevation:** 3 shadow levels plus the blur behind drawers and modals.
- **Components:** buttons, status pills, tabs, dropdowns, search, KPI cards, table cells, drawer and modal parts, and more. Each one has Hover, Focus and Disabled states where it needs them.

## Fonts

- **Plus Jakarta Sans** for all interface text, including dropdowns.
- **JetBrains Mono** for invoice IDs, amounts, timestamps and record IDs.

## How the prototype uses it

`prototype/index.html` has the whole of `tokens.css` built in, and its styles use only these variables. So a change to a token value changes the prototype everywhere that token is used.
