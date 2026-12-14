<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo/svg/hwdojo-lockup-horizontal-color-on-dark.svg">
    <img src="logo/svg/hwdojo-lockup-horizontal-color-on-light.svg" alt="HWDOJO" width="420">
  </picture>
</p>

# HWDOJO brand

Logos, favicons, social images and design tokens for [hwdojo.com](https://hwdojo.com), the hardware hacker's workbench.

![HWDOJO brand sheet](guidelines/hwdojo-brand-sheet@2x.png)

The mark is a torii gate cut out of the same flat-topped hexagon as [HEXGUARD](https://github.com/HexGuard-Security/hexguard-brand), with matching cut widths.

| Folder | Contents |
|---|---|
| `logo/svg/` | Vector logos, transparent, text converted to outlines (no fonts needed) |
| `logo/png/` | The same logos as transparent PNGs at 3 sizes each |
| `favicon/` | `favicon.ico`, `favicon.svg`, PNG sizes, Apple and Android icons, `site.webmanifest`, `head-snippet.html` |
| `social/` | Profile images, ready to upload |
| `guidelines/` | Brand sheet |
| `tokens/` | Colour and font tokens as CSS variables |

## Which file to use

| Need | File |
|---|---|
| Website header, light background | `hwdojo-lockup-horizontal-color-on-light.svg` |
| Website header, dark background | `hwdojo-lockup-horizontal-color-on-dark.svg` |
| HWDOJO shown as a HexGuard product | `hwdojo-lockup-*-endorsed-*.svg` ("BY HEXGUARD SECURITY") |
| One-colour print, engraving, PCB silkscreen | `hwdojo-lockup-*-black.svg` / `-white.svg`, or `hwdojo-mark-black.svg` / `-white.svg` |
| Square spaces (slides, stickers, merch) | `hwdojo-lockup-stacked-*.svg` |
| Mark only | `hwdojo-mark-signal.svg` (orange), `-black`, `-white`, `-bone` |
| App icon or opaque tile | `hwdojo-app-icon-dark.svg` (orange on black) or `hwdojo-app-icon-signal.svg` (black on orange) |

Every lockup comes in four colour versions: `color-on-light` (orange mark, black text), `color-on-dark` (orange mark, bone text), `black` and `white`.

## Social images

| Platform | Upload |
|---|---|
| Profile photo (LinkedIn, GitHub, Instagram, X, YouTube) | `social/hwdojo-profile-image-1000x1000.png` (works with circle crops) |

## Favicons

Copy everything in `favicon/` to the root of the website, then paste `favicon/head-snippet.html` into the page's `<head>`.

## Colour

Tokens: [`tokens/colors.css`](tokens/colors.css), shared by HEXGUARD and HWDOJO.

| Name | Hex | Use |
|---|---|---|
| Void | `#000000` | Page background on screens: pitch black |
| Ink | `#121212` | Text on light backgrounds; cards, panels and headers on Void |
| Bone | `#EDE9E1` | Light backgrounds, text on Ink |
| Signal | `#FF5A1F` | The mark and accents. Keep it to one or two touches per layout. |
| Stone (dark) | `#4D4840` | Secondary text on Bone |
| Stone (light) | `#A39C90` | Secondary text on Ink |

Use Void for the page and Ink for anything raised on it. Signal on Void, Signal on Ink and Ink on Signal all have good contrast. Don't set small text in Signal on Bone.

## Type

- **Archivo**, ExtraBold (800), condensed (width 75), set in capitals: wordmarks and headlines.
- **IBM Plex Mono**, 400 or 500: labels, sub-lines and body detail. Short labels are set in widely spaced capitals.

Both are free on Google Fonts: [Archivo](https://fonts.google.com/specimen/Archivo), [IBM Plex Mono](https://fonts.google.com/specimen/IBM+Plex+Mono).

## Rules

- Don't redraw, stretch, rotate, outline or add effects to the mark.
- Leave clear space around a logo at least as wide as one of the mark's uprights.
- Smallest sizes: 16 px for the mark, 24 px tall for a horizontal lockup.
- Wordmarks are always set in capitals: HEXGUARD and HWDOJO.

## Licence

These assets are shown publicly for reference. They are not open source: see [LICENSE](LICENSE).
