# AP Guard

AP Guard is a clickable prototype of an invoice and fraud review workspace for a Finance Operations Manager.

Invoices that an automated (n8n + AI) pipeline can safely approve go through on their own. Anything risky, such as changed vendor bank details, an OCR mismatch, or a missing PO match, stops and waits for a person. The manager can see every team's queue, review the evidence for each invoice, and then approve, hold, or reject it. Every decision is recorded in an audit log, and the manager can reverse a decision if needed.

## What's inside

| Folder | What it holds |
| --- | --- |
| `prototype/` | The working prototype, as a single file: `index.html`. |
| `screens/` | Pictures of the 23 main screens, exported straight from Figma, so you can browse the design without opening anything. `screens/light/` has the Light mode screens and `screens/dark/` has the same 23 screens in Dark mode. |
| `design-system/` | Every design system page from Figma (open `design-system/index.html` to browse them all in one file), plus the design system in code: `tokens.css` (every Figma variable as a CSS variable) and [FIGMA-TO-CODE.md](design-system/FIGMA-TO-CODE.md), a guide that shows which Figma layer matches which piece of code. See its [README](design-system/README.md). |

## How to open the prototype

The whole prototype is one file: `prototype/index.html`. It has everything built in, so it works on its own.

1. Click the green **Code** button and choose **Download ZIP**.
2. Open the ZIP, go into the `prototype` folder and double-click `index.html`. It opens in your web browser.

You can also download just that file: open `prototype/index.html` on GitHub, click the **Download raw file** arrow at the top right, and double-click the downloaded file.

**Dark mode:** click the **Light / Dark** switch in the top bar, next to the Team selector, to switch, and click it again to go back. The prototype remembers your choice. It always starts in Light the first time.

**Just want to look online?** The live version is here: https://claude.ai/artifact/T1yobQUtHiwWWwydqoztpS

Fonts load from the internet. Without a connection the page still works, just with a plainer font. The prototype uses sample data only. Nothing is saved and no real payments or emails happen.

## Design files

- Figma: https://www.figma.com/design/3Xj4E7RUkm55pMM3rvVZ5P
- Screen pictures: see the [`screens/light/`](screens/light/) folder.
- Design system: the Figma file has a Cover page, Foundations pages (Color, Typography, Spacing & Radius, Elevation, Layout & Grid, Iconography, States), Component docs and the Components page. The 23 screens are built only from those components, color tokens and text styles.
- Figma and code use the same names. For example, the Figma variable `color/bg/canvas` is `var(--color-bg-canvas)` in code. [FIGMA-TO-CODE.md](design-system/FIGMA-TO-CODE.md) explains the full mapping.
