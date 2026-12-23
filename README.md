# Ordo

Ordo is a quiet, minimal [Obsidian](https://obsidian.md) theme with dark and light color schemes: neutral gray surfaces, hairline borders, soft radii, and very little color.

![Ordo in dark mode, with two notes side by side](assets/screenshots/ordo-dark-00-hero.png)

- A flat sidebar column, tabs as a segmented selector, and settings as grouped cards.
- Continuous hairline dividers between the title bar, the ribbon, the sidebars, and the notes.
- Round window controls on Linux and Windows; macOS keeps its native ones.
- A terracotta accent for links, tags, checkboxes, focus, and active controls. Change it under **Settings → Appearance**.
- Callouts as quiet cards with color only on the icon; code blocks on a flat, soft panel.
- On phones: a serif note title, round controls, and a pill-shaped navigation bar.
- Icon gestures: the gear turns, the terminal cursor blinks, and a checked task is stamped.
- Through the Style Settings plugin: tint the grays, adjust radii, fonts, and reading width, and turn on block lift on hover, alternating table rows, still icons, and more.

[Inter](https://rsms.me/inter/) and [JetBrains Mono](https://www.jetbrains.com/lp/mono/) are used when installed.

## Screenshots

| Dark | Light |
| --- | --- |
| ![Home note, dark](assets/screenshots/ordo-dark-01-home.png) | ![Home note, light](assets/screenshots/ordo-light-01-home.png) |
| ![Callouts, dark](assets/screenshots/ordo-dark-05-callouts.png) | ![Callouts, light](assets/screenshots/ordo-light-05-callouts.png) |
| ![Code blocks, dark](assets/screenshots/ordo-dark-06-code.png) | ![Code blocks, light](assets/screenshots/ordo-light-06-code.png) |
| ![Appearance settings, dark](assets/screenshots/ordo-dark-11-settings.png) | ![Appearance settings, light](assets/screenshots/ordo-light-11-settings.png) |

On Android:

<img src="assets/screenshots/ordo-mobile-dark-home.png" alt="Home note on an Android phone, dark" width="300">

More views — typography, lists and tasks, tables, math, the editor, and the graph — are in [`assets/screenshots`](assets/screenshots).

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
