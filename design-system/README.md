# AP Guard design system

This folder holds the colors, fonts and shadows used in the AP Guard prototype, so anyone building the real product can match the design.

| File | What it is |
| --- | --- |
| `palette.html` | A page showing every color with its name, hex code and job. It works on its own: download it and double-click to open. |
| `palette.png` | A picture of that page, shown below. |
| `tokens.css` | The same values as CSS variables, ready for developers to drop into a project. |

The palette comes from the Figma page "Color palette – from references":
https://www.figma.com/design/3Xj4E7RUkm55pMM3rvVZ5P/?node-id=37-2

## Preview

![AP Guard color palette](palette.png)

## What each color is for

A color always means the same thing, so people can read status at a glance.

- **Indigo (brand)** `#5B4BDB` is for actions: primary buttons, links, the active tab and selected filters. It is never used for status.
- **Lavender surfaces** (`#F5F4FC` page, `#FFFFFF` cards, `#ECEBF5` headers) and **soft lines** (`#E4E4F0`, `#CCCCD8`) form the calm background.
- **Ink** has three steps: `#181830` for main text, `#5B5B76` for labels, `#6E6E88` for hints.
- **Green (success)** means Approved or Verified. The solid green `#0B7A60` is only for Approve & Release and Verify.
- **Amber (warning)** means Pending, On Hold or Medium risk. The solid amber `#B45309` is only for Hold Payment.
- **Red (danger)** means High risk, Rejected or Reversed. The solid red `#C9303C` is only for Reject & Notify.
- **Blue (info)** means Escalated to Manager.
- **Grey (neutral)** is for any other short state.

Status pills use a light tint, a 1px border, a darker text color and a small dot. Only short states get pills. Reasons and notes stay as plain text. There are no gradients.

## Type and shadows

- **Plus Jakarta Sans** for all interface text. Headings use slightly tighter letter spacing (-0.02em).
- **JetBrains Mono** with even-width numbers for invoice IDs, amounts and timestamps, so columns line up.
- Three shadow levels: `--elev1` for cards, `--elev2` for menus, `--elev3` for drawers and dialogs.
