# AbsolutelyBaseline

**English** | [中文](./README.zh-CN.md)

A warm Obsidian theme for reading and writing, built on [Baseline](https://github.com/aaaaalexis/obsidian-baseline). Start with a quiet sheet of warm grey paper, or turn off the grain and keep a single flowering branch in the corner.

| Antique × Osmanthus | Plain × Cherry blossom | Blue fleck × Iris | Cotton × Plum blossom |
| :---: | :---: | :---: | :---: |
| [![osmanthus](./paper-osmanthus.jpg)](./paper-osmanthus.jpg) | [![cherry](./paper-cherry.jpg)](./paper-cherry.jpg) | [![iris](./paper-iris.jpg)](./paper-iris.jpg) | [![plum](./paper-plum.jpg)](./paper-plum.jpg) |

*Open any image for a closer look. These sample notes were rendered in a browser with the theme stylesheet. The text and footer labels are part of the examples.*

## Install 1.1.0 from main

Requires Obsidian 1.13.4 or later.

1. Download [theme.css](https://raw.githubusercontent.com/dingye0604/AbsolutelyBaseline/main/theme.css) and [manifest.json](https://raw.githubusercontent.com/dingye0604/AbsolutelyBaseline/main/manifest.json) from the main branch. If the browser shows the source, save each file under its original name.
2. Place both files directly in `.obsidian/themes/AbsolutelyBaseline/` inside your vault. Back up any local edits before replacing existing files.
3. Reload Obsidian and select **AbsolutelyBaseline** under **Settings → Appearance → Themes**.

The defaults work without a plugin. To customise the paper and flowers, install and enable [Style Settings](https://github.com/mgmeyers/obsidian-style-settings), then open **Style Settings → AbsolutelyBaseline · Paper Surface**.

## Paper and flowers

| To get this look | Choose these settings |
| --- | --- |
| Change the paper | Pick Book, Cotton, Vellum, Blue fleck, Antique or Osmanthus under **Paper stock**. Grain intensity defaults to 0.72. |
| Flowers on a plain background | Choose Plain, then select Osmanthus, Cherry blossom, Iris or Plum blossom. |
| Paper without flowers | Set **Flower decoration** to Off. Automatic adds flowers only to the Osmanthus stock. |
| Keep flowers visible as you scroll | Choose Fixed corners or Fixed top right. Choose Scroll with note to let the branch move out of view. |
| A plain page | Choose Plain and set **Flower decoration** to Off. |

If changing stocks has no effect, check **Disable paper texture**. It overrides the stock selection but leaves explicitly selected flowers visible.

## Workspace

The active Markdown tab, header and note share a continuous paper surface in reading and editing views. Sidebars and the status bar stay plain. Changing paper or flowers preserves fonts, line spacing and colours. Print and forced colours hide both the grain and the flowers.

| Light | Dark |
| :---: | :---: |
| [![Light workspace](./screenshot-light.jpg)](./Fig1.jpg) | [![Dark workspace](./screenshot-dark.jpg)](./Fig2.jpg) |

Off-white and charcoal surfaces share a terracotta accent. Notes and headings use a system serif stack, the interface uses sans-serif type, and code uses monospace. Style Settings also offers Baseline, Fusion, Cupertino, macOS, Classic and Minimal layouts.

For translucent panels, see the separate [AbsolutelyGlass](https://github.com/dingye0604/AbsolutelyGlass) theme.

## Credits

- **[Baseline](https://github.com/aaaaalexis/obsidian-baseline)** by [aaaaalexis](https://github.com/aaaaalexis) provides the workspace layouts, components and animations under the MIT licence.
- **Instrument Serif** — Copyright 2022 The Instrument Serif Project Authors, by Rodrigo Fuenzalida and Jordan Egstad. SIL Open Font License 1.1, bundled inside `theme.css`.
- **Inter** — by Rasmus Andersson, SIL Open Font License 1.1. Referenced by name; it ships with Obsidian.

The palette and typography take their direction from **Claude**, Anthropic's AI assistant.

AbsolutelyBaseline is an independent community theme. It is **not affiliated with, sponsored by, or endorsed by Anthropic**. "Claude" is a trademark of Anthropic PBC, referenced here only to describe the visual style this theme draws on.

<details>
<summary>Colour schemes credited inside Baseline</summary>

Baseline bundles colour-scheme presets adapted from other open-source themes. Those presets ship inside `theme.css`, and Baseline credits their authors in its own source:

- **Catppuccin** (Latte, Frappe, Macchiato, Mocha) — Catppuccin
- **Dracula** — Dracula
- **Nord** — Sven Greb ([svengreb](https://github.com/svengreb))
- **Gruvbox** — Pavel Pertsev ([morhetz](https://github.com/morhetz))
- **Solarized** — Ethan Schoonover ([altercation](https://github.com/altercation))
- **Rosé Pine** — Rosé Pine
- **Everforest** — Sainnhe Park ([sainnhe](https://github.com/sainnhe))
- **Flexoki** — Steph Ango ([kepano](https://github.com/kepano))
- **Melange** — Sergio A. Vargas ([savq](https://github.com/savq))
- **Sanctum** — José Daniel Mourão ([jdanielmourao](https://github.com/jdanielmourao))
- **Tiniri** — Vlad Gerasimov ([vladstudio](https://github.com/vladstudio))
- **Admin** — Konstantin Pschera ([k15a](https://github.com/k15a))
- **Border** — [Akifyss](https://github.com/Akifyss)
- **Iridium** — [kyffa](https://github.com/kyffa)
- **Customization extras** — Bradley Wyatt ([bwya77](https://github.com/bwya77))

Baseline's own README additionally credits **Minimal** ([kepano](https://github.com/kepano)), **AnuPpuccin** ([AnubisNekhet](https://github.com/AnubisNekhet)), **Sanctum**, **Tiniri**, **Border** and **Iridium** as community themes it drew from, **Chill Jinshu Song** by Warren2060 and **Obsidian Baseline Theme Customization** by bwya77 as extras, and **Craft Docs** as workspace inspiration. The authoritative list is [Baseline's repository](https://github.com/aaaaalexis/obsidian-baseline).

</details>

## License

[MIT](./LICENSE) © 2026 dingye0604, incorporating Baseline © 2025 aaaa​alexis. Bundled and referenced fonts are licensed separately under the SIL Open Font License 1.1.
