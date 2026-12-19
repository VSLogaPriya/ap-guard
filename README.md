# AP Guard

AP Guard is a clickable prototype of an invoice and fraud review workspace for a Finance Operations Manager.

Invoices that an automated (n8n + AI) pipeline can safely approve go through on their own. Anything risky, such as changed vendor bank details, an OCR mismatch, or a missing PO match, stops and waits for a person. The manager can see every team's queue, review the evidence for each invoice, and then approve, hold, or reject it. Every decision is recorded in an audit log, and the manager can reverse a decision if needed.

## What's inside

| Folder | What it holds |
| --- | --- |
| `prototype/` | The working prototype. `index.html` is the page. `support.js` and `offline.js` are small helper files it needs to run. |
| `screens/` | Pictures of the 23 main screens (latest indigo design), so you can browse the design without opening anything. |
| `design-system/` | The color palette page, the design tokens (colors, fonts, shadows) and a guide to what each color means. See its [README](design-system/README.md). |

## How to open the prototype

1. On this GitHub page, click the green **Code** button and choose **Download ZIP**.
2. Unzip the file on your computer. On Windows, right-click the ZIP and choose **Extract All** first. Don't open the page from inside the ZIP, because then the helper files are missing.
3. Open the `prototype` folder and double-click `index.html`. It opens in your web browser.

Keep `index.html`, `support.js` and `offline.js` together in the same folder, or the page won't load. Fonts load from the internet. Without a connection the page still works, just with a plainer font.

The prototype uses sample data only. Nothing is saved and no real payments or emails happen.

## Design files

- Figma: https://www.figma.com/design/3Xj4E7RUkm55pMM3rvVZ5P
- Screen pictures: see the [`screens/`](screens/) folder.
- Colors and fonts: see the [`design-system/`](design-system/) folder. Double-click `design-system/palette.html` to view the palette.
