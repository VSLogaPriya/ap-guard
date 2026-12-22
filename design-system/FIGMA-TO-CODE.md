# Figma to code: how the layers map to the prototype

This guide is for going back and forth between the Figma file and the prototype code. It shows how each part of the Figma design system (colors, spacing, text styles, components and screens) appears in `prototype/index.html`.

- Figma file: https://www.figma.com/design/3Xj4E7RUkm55pMM3rvVZ5P (version "Design system v2")
- Code: `prototype/index.html` (all the CSS is in one `<style>` block near the top)
- Tokens on their own: [`tokens.css`](tokens.css)

## The one rule

**A Figma name becomes a CSS name by swapping `/` for `-` and adding a prefix.** Nothing is renamed along the way. When you click a layer in Figma, the right-hand panel shows the variable, text style or component it uses. Search the code for the matching name and you will find where it is used.

| In Figma | Example | In the code |
| --- | --- | --- |
| Color variable (collection **Color**) | `bg/canvas` | `var(--color-bg-canvas)` |
| Primitive color (collection **Primitives**) | `indigo/600` | `var(--indigo-600)` |
| Spacing variable | `space/16` | `var(--space-16)` |
| Radius variable | `radius/sm` | `var(--radius-sm)` |
| Font size variable | `font/size/14` | `var(--text-14)` |
| Line height variable | `font/line-height/21` | `var(--leading-21)` |
| Font weight variable | `font/weight/semibold` | `var(--weight-semibold)` |
| Font family variable | `font/family/ui` | `var(--font-ui)` |
| Text style | `Body/Large` | class `.ts-body-large` |
| Effect style | `Elevation/1 Card` | `var(--elev-1)` |

Tip: in Figma's **Dev Mode**, every variable already shows its CSS name. We set it as the variable's "code syntax", so Figma shows `var(--color-bg-canvas)` and not just `bg/canvas`.

## 1. Colors

Colors come in two layers, just like Material Design:

1. **Primitives** are the raw palette, for example `indigo/600 = #5B4BDB`. Code: `--indigo-600`.
2. **Semantic tokens** say what a color is *for*, for example `brand/primary`. Each one points to a primitive. Code: `--color-brand-primary: var(--indigo-600)`.

Components and screens only use semantic tokens. To change the brand color, you change one line, and every button, tab and link follows.

**Light and Dark.** The Figma collection **Color** has two modes, Light and Dark. In code:

| Figma | Code |
| --- | --- |
| Mode **Light** | The default. Nothing to add. |
| Mode **Dark** | `data-theme="dark"` on the `<html>` tag (the `:root[data-theme="dark"]` block in `tokens.css`). |
| Follow the computer's setting | `data-theme="system"` picks Light or Dark from the computer's own setting. |

The token names never change between modes, only their values. For example, `var(--color-bg-surface)` is white in Light and `ink/900` (#181818) in Dark. A few Dark values in Figma are plain colors rather than base colors (for example `bg/subtle` = #1E1E1E), and `tokens.css` copies them exactly.

In the prototype, the **Theme Switch** in the top bar switches between the two, exactly like the Figma component of the same name. It shows the current mode (a sun and "Light", or a moon and "Dark"). The choice is remembered, and you can also open the prototype with `?theme=dark` at the end of its address.

| Group | Tokens | Used for |
| --- | --- | --- |
| `bg/*` | canvas, surface, surface-raised, subtle, row-hover, row-danger, nav | Page background, cards, table headers, hover rows, mismatch cells |
| `border/*` | default, strong, hover, control | Card and table lines, input borders, hover borders, checkbox border |
| `text/*` | primary, secondary, secondary-strong, tertiary, disabled, on-brand, on-accent, link | All text |
| `brand/*` | primary, primary-hover, primary-subtle, primary-subtle-text, primary-subtle-border, secondary, accent | Primary buttons, active tab, links, Inspect button |
| `focus/*` | ring, tint | Keyboard focus outline and its soft halo |
| `status/*` | success, warning, danger, info, neutral (each with -bg, -text, -border, and -solid or -dot) | Pills, banners, Approve / Hold / Reject buttons |
| `overlay/*` | scrim, scrim-strong | The dimmed page behind drawers and modals |
| `chart/1` to `chart/6` | | Reserved for charts |

Each token's purpose is written as a comment next to it in `tokens.css`, and as its description in Figma.

## 2. Spacing and corner radius

Every padding, gap and margin on the screens is one of 16 spacing steps:

`0, 2, 4, 6, 8, 10, 12, 14, 16, 20, 24, 32, 40, 48, 64, 96`

In Figma they are Auto Layout values bound to `space/*`. In code they are `var(--space-*)`. For example, a table cell in Figma has padding `space/14` all round, and in the code `.t td` has `padding: var(--space-14)`.

Corner radius has 6 steps:

| Figma | Code | Size | Used for |
| --- | --- | --- | --- |
| `radius/xs` | `--radius-xs` | 4px | Checkbox, small chips |
| `radius/sm` | `--radius-sm` | 8px | Buttons, inputs, selects, pagination, table boxes |
| `radius/md` | `--radius-md` | 12px | KPI cards, search field, menus |
| `radius/lg` | `--radius-lg` | 16px | Drawer and modal |
| `radius/xl` | `--radius-xl` | 24px | Empty-state panel |
| `radius/full` | `--radius-full` | 999px | Pills, count badges, avatar |

## 3. Typography

There are two typefaces: **Plus Jakarta Sans** for the interface and **JetBrains Mono** for IDs, amounts and timestamps.

There are 30 text styles, named like Material 3: **role / size**, plus an emphasis word where needed. Each one is a class in `tokens.css`, and it is written out under the style's description in Figma.

| Figma text style | Code class | Font, size / line height | Where it is used |
| --- | --- | --- | --- |
| Display/Number | `.ts-display-number` | Bold 28/34 | Big numbers on KPI cards |
| Headline/Large | `.ts-headline-large` | Bold 22/28 | Page title |
| Headline/Medium | `.ts-headline-medium` | Bold 20/26 | Drawer and modal titles |
| Title/Large | `.ts-title-large` | Bold 16/22 | Wordmark, card titles |
| Title/Medium | `.ts-title-medium` | Bold 15/20 | Section titles in drawers |
| Body/Large (+ Emphasized, Strong, Bold) | `.ts-body-large` … | 14/21 | Paragraphs, drawer values, vendor names, bold lead-ins in modals |
| Body/Medium (+ Emphasized, Strong, Bold) | `.ts-body-medium` … | 13/19 | Small tables, notes, helper text, actor names in timelines |
| Body/Small | `.ts-body-small` | 12/17 | Captions and sub-lines |
| Label/Large | `.ts-label-large` | SemiBold 15/20 | Workspace tabs |
| Label/Medium | `.ts-label-medium` | SemiBold 14/20 | Buttons |
| Label/Small | `.ts-label-small` | SemiBold 13/18 | Small buttons, pagination, filter labels |
| Label/XSmall | `.ts-label-xsmall` | SemiBold 12/16 | Pills and count badges |
| Label/Overline | `.ts-label-overline` | Bold 12/16, uppercase | Eyebrows such as OWNERSHIP & ACTIVITY |
| Label/Column Header | `.ts-label-column-header` | SemiBold 12/16, uppercase | Table column headers |
| Mono/Large … Mono/XSmall | `.ts-mono-large` … | JetBrains Mono 22 to 12 | Amounts, invoice IDs, PO numbers, timestamps |
| Mono/Title | `.ts-mono-title` | JetBrains Mono Medium 20/25 | Invoice ID in drawer titles |
| Mono/Inline (+ Emphasized, Strong) | `.ts-mono-inline` … | JetBrains Mono 12.5/auto | IDs inside running text, such as audit IDs |

"Emphasized" means Medium weight (500), "Strong" means SemiBold (600) on Plus Jakarta Sans, and "Bold" means Bold (700). On JetBrains Mono, "Strong" is Bold (700).

**Note on line height.** Figma text styles use fixed line heights in pixels. The prototype's component CSS still uses ratios in some places (for example `line-height: 1.45` on table cells). The difference is 1px at most. The `.ts-*` classes use the exact Figma values.

## 4. Elevation

| Figma effect style | Code |
| --- | --- |
| Elevation/1 Card | `var(--elev-1)` on `.elev1` (cards, tables, KPI tiles) |
| Elevation/1 Card Hover | `var(--elev-1-hover)` on `.kpi:hover` |
| Elevation/2 Menu | `var(--elev-2)` on `.menu` |
| Elevation/2 Footer Up | `var(--elev-2-up)` on `.foot2` (sticky drawer footer) |
| Elevation/3 Overlay | `var(--elev-3)` on the drawer and modal |
| Blur/Scrim | `backdrop-filter: var(--blur-scrim)` behind drawers and modals |

In Dark mode the same CSS names switch to the Figma styles **Elevation/Dark/1 Card**, **Elevation/Dark/1 Card Hover**, **Elevation/Dark/2 Menu**, **Elevation/Dark/2 Footer Up** and **Elevation/Dark/3 Overlay**. These are deeper black shadows, and the menu, footer and overlay levels also have a thin light line along the top edge (`inset 0 1px 0`), so the surfaces stay visible on a dark background.

## 5. Components

Each Figma component is a CSS class, or a small piece of HTML, in the prototype. Figma **variants** become extra classes, and the **State** property becomes `:hover`, `:focus-visible` or `:disabled` in CSS.

| Figma component | Variants / properties | Code |
| --- | --- | --- |
| Button | Style: Primary, Secondary, Inspect, Approve, Reject, Hold, Danger Outline, Hold Outline · Size: S, M, L · State | `.btn` plus `.btn-primary`, `.btn-inspect`, `.btn-approve`, `.btn-reject`, `.btn-hold-solid`, `.btn-danger`, `.btn-hold` · size `.btn-sm`, `.btn-lg` |
| Icon Button | State | `.btn` with only an icon (for example, the drawer close button) |
| Pagination Button | Default, Current, Disabled, Hover, Focus | `.pg`, current page `.pg-on` |
| Select | Size M / S · State | `.selw` wrapping `<select class="sel">`, small `.sel-sm`, chevron `.chev` |
| Filter Dropdown | | `.flabel` (label) + Select |
| Search Field | Default, Hover, Focus, Disabled | `<input class="field">` with a search icon |
| Text Area | Default, Focus, Disabled | `<textarea class="field">` |
| Checkbox | Checked, Unchecked | `<input type="checkbox">` (browser control, border `--color-border-control`) |
| Status Pill | Tone: Success, Warning, Danger, Info, Neutral | `.pill` plus `.p-green`, `.p-yellow` / `.p-amber` / `.p-orange`, `.p-red`, `.p-info`, `.p-neutral` |
| Count Badge | Active, Inactive | `.count` (active when inside `.tab-on`) |
| Avatar | | The round "LP" initials in the header |
| KPI Card | Default, Hover | `.elev1.kpi` |
| Tab | Active, Inactive, Hover, Focus | `.tab`, active `.tab-on` |
| Tab Bar | | The row of `.tab` buttons above each table |
| Theme Switch | Mode = Light, Dark; State = Default, Hover, Focus, Disabled | `.theme-sw` button with `data-theme-switch`. Mode follows `data-theme` on `<html>`, so only one button is needed |
| App Header | Signed in, Signed out | The top bar with logo, Team selector and Log out |
| Page Header | | `h1` "Finance Operations Workspace" and its description |
| Table Toolbar | 3 filters, 2 filters | Search field, filters and Download CSV above each table |
| Table Header Cell | | `.t th` |
| Table Cell | Content: Invoice ID, Reason, Status, Vendor + PO, Amount… (31 options) | `.t td`; small evidence tables use `.t-sm` inside `.t-box` |
| Field | Label + value (+ caption) | One label and value pair in the drawer's fact grid (`.ofield`) |
| Info Strip | Approval limits, Escalation note, Spot-check progress… | The tinted strip between the toolbar and the table |
| Empty State | | Shown when a team has no auto-approved items |
| Table Footer | With pagination, Compact | "Showing 1–10 of 12", Rows per page and `.pg` buttons |
| Drawer Header / Section / Footer | Queue item, Auto-approved item… | The evidence drawer; the footer is `.foot2` |
| Section Header | Panel title, Activity row, Title + meta… | Titles of drawer panels and rows of the activity timeline |
| Modal Header / Section / Footer | Hold, Verify, Reject… | The Hold Payment, Controlled approval, Reject and Verify dialogs |
| Sign-in Card | | The "You have signed out" screen |

## 6. Screens

The Figma page **AP Guard – Manager workspace** has 23 frames. Each one is a state of the same prototype page, not a separate file.

| Figma frames | How to reach it in the prototype |
| --- | --- |
| 01 to 04 | Needs Human Review tab, switching the Team selector |
| 05, 08 | Escalated to Manager tab |
| 06, 09 | Click **Inspect →** on a row |
| 07, 10, 11, 12 | In a drawer, click Hold Payment, Approve & Release, or Reject & Notify |
| 13 to 18 | Auto-Approved (Touchless) tab, its drawer and Verify |
| 19 to 22 | Activity & Audit Log tab, Inspect →, Reverse Decision |
| 23 | Log out |

Pictures of all 23 screens are in [`../screens/light/`](../screens/light/), and the Dark versions are in [`../screens/dark/`](../screens/dark/). They are exported from Figma: Light from the page **AP Guard – Manager workspace**, and Dark from the page **Dark mode**, which holds the same 23 frames with the Color collection set to Dark.

## How the Figma screens are built

This is the part to study if you want to learn how code turns into Figma layers:

- **Every `div` with `display: flex` is an Auto Layout frame.** `flex-direction: column` becomes vertical, `gap` becomes item spacing, and `padding` becomes padding. All of them are bound to `space/*` variables.
- **Every table is a Grid frame.** Columns have fixed widths taken from the code. Rows are set to "hug", so they grow with their content, just as table rows do in a browser.
- **Every cell, pill, button and panel is a component instance.** Click one and the right-hand panel shows which component and variant it is. That tells you which CSS class it matches in the table above.
- **Text that wraps is set to "Fill container"** (like `width: 100%` in CSS). Short labels are set to "Hug" (like `width: auto`).

## When something changes

1. Change it in Figma first.
2. Update `tokens.css` with the same name and value.
3. Copy the change into `prototype/index.html`. The tokens are pasted at the top of its `<style>` block, so update them there as well.
4. Export the changed screens from Figma into `screens/light/`.
