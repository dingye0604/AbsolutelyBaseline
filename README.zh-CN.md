# AbsolutelyBaseline

[English](./README.md) | **中文**

给 Obsidian 换一张写字的纸。AbsolutelyBaseline 在 [Baseline](https://github.com/aaaaalexis/obsidian-baseline) 的布局上加入暖色底、衬线正文和陶土色点缀。默认是一张没有花的暖灰书纸，喜欢留白也可以关掉纸纹，只在页角留一枝花。

| 泛黄旧纸 × 桂花 | 无纸张 × 樱花 | 青蓝纤维 × 鸢尾花 | 原色棉纸 × 梅花 |
| :---: | :---: | :---: | :---: |
| [![桂花落在书里](./paper-osmanthus.jpg)](./paper-osmanthus.jpg) | [![春日来信](./paper-cherry.jpg)](./paper-cherry.jpg) | [![雨后的鸢尾](./paper-iris.jpg)](./paper-iris.jpg) | [![小寒记事](./paper-plum.jpg)](./paper-plum.jpg) |

*点击查看大图。四篇短笺由浏览器加载主题样式渲染，示例文字和页脚用于展示搭配。*

## 安装 1.1.1

需要 Obsidian 1.13.4 或更高版本。

1. 从 [1.1.1 发布页](https://github.com/dingye0604/AbsolutelyBaseline/releases/tag/1.1.1) 下载 [theme.css](https://github.com/dingye0604/AbsolutelyBaseline/releases/download/1.1.1/theme.css) 和 [manifest.json](https://github.com/dingye0604/AbsolutelyBaseline/releases/download/1.1.1/manifest.json)。
2. 在笔记库中创建 `.obsidian/themes/AbsolutelyBaseline/`，把两个文件放在这一层。更新时先备份本地改动，再替换同名文件。
3. 重新加载 Obsidian，在 **设置 → 外观 → 主题** 中选择 **AbsolutelyBaseline**。

默认样式无需插件。要换纸或选花，请安装并启用 [Style Settings](https://github.com/mgmeyers/obsidian-style-settings)，打开 **Style Settings → AbsolutelyBaseline · Paper Surface**。

## 纸张与花饰

| 想要的效果 | 设置方法 |
| --- | --- |
| 换一张纸 | 在「纸张类型」中选暖灰书纸、原色棉纸、细腻素纸、青蓝纤维、泛黄旧纸或桂花笺。用「纸纹强度」调节深浅，默认 0.72。 |
| 只留花枝 | 纸张选「无纸张」，花饰选桂花、樱花、鸢尾花或梅花。 |
| 只留纸纹 | 花饰选「不加花」。默认的「跟随纸张」仅在桂花笺上自动显示桂花。 |
| 翻页时仍看得见花 | 花枝布局选「对角固定」或「右上固定」。希望花枝随文字移出画面时，选「随文滚动」。 |
| 恢复纯色 | 纸张选「无纸张」，花饰选「不加花」。 |

如果换纸后看不到纹理，先检查「关闭类纸质感」是否开启。这个开关优先于纸张选择，手动指定的花饰仍可显示。

## 工作区

纸纹从当前 Markdown 标签延伸到页头和正文，阅读与编辑模式都能看到。侧栏和状态栏保持纯色。切换纸张或花饰不改变字体、行距和配色。打印和强制颜色模式下会隐藏纸纹与花饰。

| 浅色 | 深色 |
| :---: | :---: |
| [![浅色工作区](./screenshot-light.jpg)](./Fig1.jpg) | [![深色工作区](./screenshot-dark.jpg)](./Fig2.jpg) |

浅色以米白为底，深色以炭灰为底。正文和标题优先使用系统衬线字体，界面使用无衬线字体，代码使用等宽字体。通过 Style Settings 还可切换 Baseline、Fusion、Cupertino、macOS、Classic 和 Minimal 等布局。

喜欢半透明面板，也可以看看独立主题 [AbsolutelyGlass](https://github.com/dingye0604/AbsolutelyGlass)。

## 致谢

- **[Baseline](https://github.com/aaaaalexis/obsidian-baseline)** 由 [aaaaalexis](https://github.com/aaaaalexis) 开发，采用 MIT 许可，提供工作区布局、组件与动画。
- **Instrument Serif**——Copyright 2022 The Instrument Serif Project Authors，设计者 Rodrigo Fuenzalida 与 Jordan Egstad。SIL Open Font License 1.1，内嵌于 `theme.css`。
- **Inter**——作者 Rasmus Andersson，SIL Open Font License 1.1。仅按名称引用，随 Obsidian 分发。

配色与排版方向受 **Claude** 启发。

AbsolutelyBaseline 是独立的社区主题，**与 Anthropic 无隶属、赞助或背书关系**。「Claude」是 Anthropic PBC 的商标，此处仅用于描述本主题所借鉴的视觉风格。

<details>
<summary>Baseline 内已致谢的配色方案</summary>

Baseline 打包了改编自其他开源主题的配色预设。这些预设随 `theme.css` 一同分发，Baseline 在其源码中已致谢其作者：

- **Catppuccin**（Latte、Frappe、Macchiato、Mocha）— Catppuccin
- **Dracula** — Dracula
- **Nord** — Sven Greb（[svengreb](https://github.com/svengreb)）
- **Gruvbox** — Pavel Pertsev（[morhetz](https://github.com/morhetz)）
- **Solarized** — Ethan Schoonover（[altercation](https://github.com/altercation)）
- **Rosé Pine** — Rosé Pine
- **Everforest** — Sainnhe Park（[sainnhe](https://github.com/sainnhe)）
- **Flexoki** — Steph Ango（[kepano](https://github.com/kepano)）
- **Melange** — Sergio A. Vargas（[savq](https://github.com/savq)）
- **Sanctum** — José Daniel Mourão（[jdanielmourao](https://github.com/jdanielmourao)）
- **Tiniri** — Vlad Gerasimov（[vladstudio](https://github.com/vladstudio)）
- **Admin** — Konstantin Pschera（[k15a](https://github.com/k15a)）
- **Border** — [Akifyss](https://github.com/Akifyss)
- **Iridium** — [kyffa](https://github.com/kyffa)
- **Customization extras** — Bradley Wyatt（[bwya77](https://github.com/bwya77)）

Baseline 自己的 README 还致谢了作为借鉴来源的社区主题 **Minimal**（[kepano](https://github.com/kepano)）、**AnuPpuccin**（[AnubisNekhet](https://github.com/AnubisNekhet)）、**Sanctum**、**Tiniri**、**Border**、**Iridium**，作为附加内容的 **Chill Jinshu Song**（Warren2060）与 **Obsidian Baseline Theme Customization**（bwya77），以及作为工作区灵感的 **Craft Docs**。权威名单以 [Baseline 仓库](https://github.com/aaaaalexis/obsidian-baseline) 为准。

</details>

## 许可

[MIT](./LICENSE) © 2026 dingye0604，包含 Baseline © 2025 aaaa​alexis。内嵌与引用的字体另有 SIL Open Font License 1.1 授权。
