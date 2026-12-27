# Ordo

Ordo is a quiet, minimal [Obsidian](https://obsidian.md) theme with dark and light color schemes: neutral gray surfaces, hairline borders, soft radii, and very little color.

<picture><source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/images/cover-dark-still.webp"><source media="(prefers-reduced-motion: reduce)" srcset="assets/images/cover-light-still.webp"><source media="(prefers-color-scheme: dark)" srcset="assets/images/cover-dark.webp"><img src="assets/images/cover-light.webp" alt="Ordo, a quiet theme for Obsidian: desktop windows and a phone in light and dark" width="100%"></picture>

- A flat sidebar column, tabs as a segmented selector, and settings as grouped cards.
- Continuous hairline dividers between the title bar, the ribbon, the sidebars, and the notes.
- Round window controls on Linux and Windows; macOS keeps its native ones.
- A terracotta accent for links, tags, checkboxes, focus, and active controls. Change it under **Settings → Appearance**.
- Callouts as quiet cards with color only on the icon; code blocks on a flat, soft panel.
- On phones: a serif note title, round controls, and a pill-shaped navigation bar.
- Icon gestures: the gear turns, the terminal cursor blinks, and a checked task is stamped.
- Through the Style Settings plugin: tint the grays, adjust radii, fonts, and reading width, and turn on block lift on hover, alternating table rows, still icons, and more.

[Fluvent](https://github.com/LubrieDev/Fluvent) is used when installed: Sans Serif for the interface and text, Serif for note titles and top headings, and Mono for code. Without it, Ordo uses [Inter](https://rsms.me/inter/) and [JetBrains Mono](https://www.jetbrains.com/lp/mono/) if they are installed.

## Screenshots

<br><br><br><br><br><br><br><br>

<picture><source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/images/split-dark-still.webp"><source media="(prefers-reduced-motion: reduce)" srcset="assets/images/split-light-still.webp"><source media="(prefers-color-scheme: dark)" srcset="assets/images/split-dark.webp"><img src="assets/images/split-light.webp" alt="The same window split between the light and dark schemes" width="100%"></picture>

<br><br><br><br><br><br><br><br>

<picture><source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/images/stack-dark-still.webp"><source media="(prefers-reduced-motion: reduce)" srcset="assets/images/stack-light-still.webp"><source media="(prefers-color-scheme: dark)" srcset="assets/images/stack-dark.webp"><img src="assets/images/stack-light.webp" alt="Several notes in offset windows, light and dark" width="100%"></picture>

<br><br><br><br><br><br><br><br>

<picture><source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/images/layout-dark-still.webp"><source media="(prefers-reduced-motion: reduce)" srcset="assets/images/layout-light-still.webp"><source media="(prefers-color-scheme: dark)" srcset="assets/images/layout-dark.webp"><img src="assets/images/layout-light.webp" alt="A desktop window and a phone screen" width="100%"></picture>

<br><br><br><br><br><br><br><br>

<picture><source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/images/callouts-dark-still.webp"><source media="(prefers-reduced-motion: reduce)" srcset="assets/images/callouts-light-still.webp"><source media="(prefers-color-scheme: dark)" srcset="assets/images/callouts-dark.webp"><img src="assets/images/callouts-light.webp" alt="Callouts, lists and headings" width="100%"></picture>

<br><br><br><br><br><br><br><br>

<picture><source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/images/code-dark-still.webp"><source media="(prefers-reduced-motion: reduce)" srcset="assets/images/code-light-still.webp"><source media="(prefers-color-scheme: dark)" srcset="assets/images/code-dark.webp"><img src="assets/images/code-light.webp" alt="Code blocks and tables" width="100%"></picture>

<br><br><br><br><br><br><br><br>

<picture><source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/images/settings-dark-still.webp"><source media="(prefers-reduced-motion: reduce)" srcset="assets/images/settings-light-still.webp"><source media="(prefers-color-scheme: dark)" srcset="assets/images/settings-dark.webp"><img src="assets/images/settings-light.webp" alt="Appearance settings grouped in cards" width="100%"></picture>

<br><br><br><br><br><br><br><br>

<picture><source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/images/details-dark-still.webp"><source media="(prefers-reduced-motion: reduce)" srcset="assets/images/details-light-still.webp"><source media="(prefers-color-scheme: dark)" srcset="assets/images/details-dark.webp"><img src="assets/images/details-light.webp" alt="File list, window controls, tabs, tags and checkboxes" width="100%"></picture>

<br><br><br><br><br><br><br><br>

The full captures — typography, lists and tasks, tables, math, the editor, the graph, and more — are in [`assets/screenshots`](assets/screenshots).

<br><br><br><br><br><br><br><br>

## Installation

### Manual

1. Download `theme.css` and `manifest.json` from the latest [release](https://github.com/LubrieDev/ordo/releases).
2. Put both files in `<vault>/.obsidian/themes/Ordo/` and restart Obsidian. The folder name must exactly match the `name` in `manifest.json`, including capitalization.

## Usage

Select **Ordo** under **Settings → Appearance → Themes**. It supports both dark and light base color schemes and requires **Obsidian 1.13.0+**.

## Development

Edit `src/theme.css`, which contains the readable source and English comments. The root `theme.css` is generated for distribution.

```sh
npm ci
npm run build
npm run check:build
```

The build removes explanatory comments and formatting whitespace while preserving CSS rules, Style Settings metadata, and required lint directives. Commit both the source and generated CSS after making changes.

## License

MIT — see [LICENSE](https://github.com/LubrieDev/ordo/blob/main/LICENSE).
