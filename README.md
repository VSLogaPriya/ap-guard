# AP Guard

AP Guard is a clickable prototype of an invoice and fraud review workspace for a Finance Operations Manager.

Invoices that an automated (n8n + AI) pipeline can safely approve go through on their own. Anything risky, such as changed vendor bank details, an OCR mismatch, or a missing PO match, stops and waits for a person. The manager can see every team's queue, review the evidence for each invoice, and then approve, hold, or reject it. Every decision is recorded in an audit log, and the manager can reverse a decision if needed.

## What's inside

| Folder | What it holds |
| --- | --- |
| `prototype/` | The working prototype, as a single file: `index.html`. |
| `screens/` | Pictures of the 23 main screens (latest indigo design), so you can browse the design without opening anything. |
| `design-system/` | The color palette page, the design tokens (colors, fonts, shadows) and a guide to what each color means. See its [README](design-system/README.md). |

## How to open the prototype

The whole prototype is one file: `prototype/index.html`. It has everything built in, so it works on its own.

1. Click the green **Code** button and choose **Download ZIP**.
2. Open the ZIP, go into the `prototype` folder and double-click `index.html`. It opens in your web browser.

You can also download just that file: open `prototype/index.html` on GitHub, click the **Download raw file** arrow at the top right, and double-click the downloaded file.

**Just want to look online?** The live version is here: https://claude.ai/artifact/T1yobQUtHiwWWwydqoztpS

Fonts load from the internet. Without a connection the page still works, just with a plainer font. The prototype uses sample data only. Nothing is saved and no real payments or emails happen.

## Design files

- Figma: https://www.figma.com/design/3Xj4E7RUkm55pMM3rvVZ5P
- Screen pictures: see the [`screens/`](screens/) folder.
- Colors and fonts: see the [`design-system/`](design-system/) folder. Its page on GitHub shows a picture of the full palette, and `palette.html` opens the same page on your computer.
