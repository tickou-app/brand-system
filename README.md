# Tickou brand system

The logo, the wordmark and the symbol of Tickou, a company of [actuar.group](https://actuar-group.github.io/brand-system/), with their construction, their usage rules and every file ready to download.

`index.html` is the brand system page (in Portuguese), live at https://tickou-app.github.io/brand-system/.

## The idea

A heart that is a check. The symbol is a block seen in perspective: its front face has the shape of a check mark, and the other three faces give it volume. Together, the outline is a heart.

In the logo, pink belongs to the symbol, in three tones. The name is graphite or white.

## Structure

```
.
├── index.html      Brand system page
├── logo/           Symbol and wordmark together
├── wordmark/       The name alone
└── symbol/         The symbol alone, the app icon and the favicon
```

### logo/ · symbol and wordmark

| File | Use |
|---|---|
| `tickou-logo-on-light` | Symbol in three pinks, name in graphite. On white and light backgrounds. **Default.** |
| `tickou-logo-on-dark` | Symbol in three pinks, name in white. On dark backgrounds. |
| `tickou-logo-mono-graphite` | One color, graphite. The faces become cuts. For one-color printing. |
| `tickou-logo-mono-white` | One color, white. On magenta or on photos. |

SVG, PNG (transparent background) and PDF (outlined).

### wordmark/ · the name alone

| File | Use |
|---|---|
| `tickou-wordmark-on-light` | Graphite. |
| `tickou-wordmark-on-dark` | White. |

SVG, PNG and PDF.

### symbol/ · the symbol alone

| File | Use |
|---|---|
| `tickou-symbol-color` | Three pinks. On light and dark backgrounds. **Default.** |
| `tickou-symbol-mono-graphite` | One color, graphite. |
| `tickou-symbol-mono-white` | One color, white. |
| `tickou-app-icon` | Color symbol on black, with rounded corners. |
| `favicon.ico` | 16 to 64 px. |

SVG and PNG.

## Where the drawing comes from

The symbol, the grid, the colors, the clear space and the minimum sizes come from the brand construction sheet ("Tickou: construção da marca", rev. 01, December 2026). The symbol follows the sheet's grid exactly: in the December 2026 revision every vertex was moved onto it. In the sheet's first drawing, the inner corner of the check (`J`) sat 14 px off the grid and the others up to 4.2 px.

The wordmark was fitted from the published logo at 2283 px wide, with clean curves and sharp corners. It has the same size and position as the one in the sheet.

The `mono` versions and the app icon are additions of this brand system, not official files.

## Construction

The symbol fits a grid of four columns by five rows, in px of the master file (459 × 411).

| | Value | |
|---|---|---|
| `a` | 114.75 | Grid column, a quarter of the width |
| `b` | 82.2 | Grid row, a fifth of the height |
| `a ÷ b` | 1.396 ≈ √2 | Isometric proportion, diagonals at 35.26° |
| `J` | 1a ; 2b | The inner corner of the check |
| `AJ : JD` | 1 : 2 | The arms of the check: the short one spans one column, the long one spans two |

All eleven vertices sit on the grid. In the color files, the back faces continue under the front ones, so no hairline shows between them at any size.

In the lockup, the symbol and the name share the grid: the space between them is about `1a`, and the tip of the heart rests on the baseline of the letters.

## Colors

| Name | Hex | Use |
|---|---|---|
| Magenta | `#F41E6B` | The face of the check, buttons, highlights |
| Raspberry | `#B71650` | The bottom face |
| Wine | `#960E45` | The side faces |
| Graphite | `#232323` | The wordmark on light backgrounds |
| Black | `#0A0A0A` | The background of the site |
| Deep magenta | `#D61459` | Labels and links on white (5.12:1) |

On black, only magenta holds text (4.94:1). Raspberry and wine are faces of the symbol, not text colors on dark. White on magenta measures 4.0:1, enough for buttons with bold text.

## Rules

- In the logo, never paint the name pink. It is graphite or white.
- Never swap the tones of the faces. The face of the check is always the lightest.
- Do not mirror or rotate the symbol. The short arm of the check stays on the left.
- Do not center the symbol on the name. The tip of the heart stays on the baseline.
- Keep a clear space of at least `1a` on every side, about a quarter of the height of the symbol.
- Minimum sizes on screen: 96 px wide for the logo, 20 px for the symbol as an interface icon, 32 px as an avatar.
- In the logo, "tickou" is always lowercase. In running text, write "Tickou".

## Typography

Space Grotesk for headings and Inter for text, the same typefaces as the site.

## Download

The whole kit in one file: [tickou-brand-kit.zip](https://github.com/tickou-app/brand-system/releases/latest/download/tickou-brand-kit.zip). It is rebuilt on every change to `main`.

## Brand systems of the group

- actuar.group: https://actuar-group.github.io/brand-system/
- Actuar: https://actuar.github.io/brand-system/
- Toletus: https://toletus.github.io/brand-system/
- Ediz: https://edizeducation.github.io/brand-system/
- FácilFit: https://facilfit.github.io/brand-system/
- Pague.lá: https://paguela.github.io/brand-system/
- trei.no: https://trei-no.github.io/brand-system/
