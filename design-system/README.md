# AP Guard design system

This folder holds the AP Guard color system, copied straight from the Figma page "Color palette – from references":
https://www.figma.com/design/3Xj4E7RUkm55pMM3rvVZ5P/?node-id=37-2

| File | What it is |
| --- | --- |
| `palette.html` | The Figma palette page, exported as vector art so it looks exactly like Figma. It works on its own: download it and double-click to open, even from inside the ZIP. |
| `palette.png` | A picture of the same Figma page, shown below. |
| `tokens.css` | The colors, fonts and shadows the prototype uses, as CSS variables for developers. |

## Preview

![AP Guard color palette from Figma](palette.png)

## What the page covers

1. **Reference sources.** The three dashboards the colors were sampled from.
2. **Primitive scales.** Raw color families: Indigo, Plum, Mint, Orange, Coral, Red, Blue, Lavender neutral, Ink and Lilac.
3. **Semantic roles.** What to use where (surfaces, borders, text, brand, status, data viz), with Light and Dark values and contrast checks.
4. **AP Guard status mapping.** Which pill colors go with Approved, Pending, High risk, Escalated and other states.
5. **In use.** The same screen in Light and Dark mode.
6. **Rules of use.** For example, indigo is the only action color, and a status color always comes with a word.

## Fonts

- **Plus Jakarta Sans** for all interface text.
- **JetBrains Mono** for invoice IDs, amounts, timestamps and hex codes.

## Where Figma and the prototype differ

The Figma page was made before the "adjusted palette" was applied to the prototype on 18 Dec 2026. Most values match. These status colors are different:

| Role | Figma page | Prototype and `tokens.css` |
| --- | --- | --- |
| Warning pill (Pending, On Hold, Medium) | Orange: background `#FFF4EA`, text `#B4500F` | Amber: background `#FFFBEB`, text `#854D0E`, border `#FCD98A` |
| Warning solid (Hold Payment) | `#FC8A24` | `#B45309` |
| Success text | `#0B7A60` | `#075E4A` (solid button stays `#0B7A60`) |
| Danger text | `#B42330` | `#9B1D29` |
| Info text (Escalated) | `#3C549C` | `#2F4482` |
| Neutral pill text | `#5B5B76` | `#45455F` |
