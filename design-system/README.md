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

## Figma and the prototype match

On 19 Dec 2026 the Figma page was updated to the adjusted palette the prototype uses, so the two now agree:

- **Amber** replaces orange for warnings (Pending, On Hold, Medium risk), with an Amber scale in the primitives.
- Status text is darker: success `#075E4A`, danger `#9B1D29`, info `#2F4482`, neutral `#45455F`.
- Status pills have a 1px border, like in the prototype.
- There is no orange accent. `brand/accent` is indigo-400 `#8E7FF0`.

`tokens.css` uses the same values.
