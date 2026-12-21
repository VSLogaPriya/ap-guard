# AP Guard design system

This folder is the code side of the AP Guard design system in Figma:
https://www.figma.com/design/3Xj4E7RUkm55pMM3rvVZ5P (version "Design system v2").

Figma comes first. When the design changes, it changes in Figma, and this folder is updated to match.

| File | What it is |
| --- | --- |
| `index.html` | **Start here.** Every design system page from Figma in one file, with a menu on the left: Cover, the 7 Foundations pages, Component docs and the reference color palette the colors came from. Double-click it to open it in your browser. It works even from inside the ZIP. |
| `pages/` | The same 10 pages as separate pictures (PNG), shown below. |
| `tokens.css` | Every Figma variable as a CSS variable: colors (Light and Dark), spacing, corner radius, font sizes, line heights, font weights and shadows. It also has one CSS class for each of the 24 Figma text styles. |
| [`FIGMA-TO-CODE.md`](FIGMA-TO-CODE.md) | A plain-language guide that matches Figma to code: variables, text styles, components and the 23 screens. Start here if you want to rebuild a screen from code in Figma. |

## What the design system covers

- **Color:** 86 base colors (`--indigo-600`) and 60 color tokens with a meaning (`--color-text-primary`). Each token has a Light and a Dark value. Dark mode switches on with `data-theme="dark"` on the page. The Dark values and dark shadows match the Figma Dark mode exactly.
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

## All pages

These are exported straight from Figma (Light mode, version "Design system v2.1").

### Cover

![Cover](pages/00%20Cover.png)

### Foundations – Color

![Foundations – Color](pages/01%20Foundations%20%E2%80%93%20Color.png)

### Foundations – Typography

![Foundations – Typography](pages/02%20Foundations%20%E2%80%93%20Typography.png)

### Foundations – Spacing & Radius

![Foundations – Spacing & Radius](pages/03%20Foundations%20%E2%80%93%20Spacing%20%26%20Radius.png)

### Foundations – Elevation

![Foundations – Elevation](pages/04%20Foundations%20%E2%80%93%20Elevation.png)

### Foundations – Layout & Grid

![Foundations – Layout & Grid](pages/05%20Foundations%20%E2%80%93%20Layout%20%26%20Grid.png)

### Foundations – Iconography

![Foundations – Iconography](pages/06%20Foundations%20%E2%80%93%20Iconography.png)

### Foundations – States

![Foundations – States](pages/07%20Foundations%20%E2%80%93%20States.png)

### Component docs

![Component docs](pages/08%20Component%20docs.png)

### Color palette – from references

![Color palette – from references](pages/09%20Color%20palette%20%E2%80%93%20from%20references.png)

