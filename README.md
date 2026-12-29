<!-- opensourceads:start -->
<a href="https://opensourceads.com/go/rainfernando7-boop/handheld-ui-kit"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/rainfernando7-boop/handheld-ui-kit/card.svg?theme=light&part=stats&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/rainfernando7-boop/handheld-ui-kit/card.svg?theme=light&part=stats&layout=wide&strip=1" width="100%"><img align="top" width="70.93%" alt="rainfernando7-boop/handheld-ui-kit star, fork and clone history" src="https://opensourceads.com/api/widget/rainfernando7-boop/handheld-ui-kit/card.svg?theme=light&part=stats&layout=side&strip=1"></picture></a><a href="https://opensourceads.com/go/rainfernando7-boop/handheld-ui-kit"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/rainfernando7-boop/handheld-ui-kit/card.svg?theme=light&part=ad&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/rainfernando7-boop/handheld-ui-kit/card.svg?theme=light&part=ad&layout=wide&strip=1" width="100%"><img align="top" width="29.06%" alt="rainfernando7-boop/handheld-ui-kit sponsor" src="https://opensourceads.com/api/widget/rainfernando7-boop/handheld-ui-kit/card.svg?theme=light&part=ad&layout=side&strip=1"></picture></a><a href="https://opensourceads.com"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/rainfernando7-boop/handheld-ui-kit/card.svg?theme=light&part=footer&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/rainfernando7-boop/handheld-ui-kit/card.svg?theme=light&part=footer&layout=wide&strip=1" width="100%"><img align="top" width="100%" alt="Powered by OpenSourceAds" src="https://opensourceads.com/api/widget/rainfernando7-boop/handheld-ui-kit/card.svg?theme=light&part=footer&layout=side&strip=1"></picture></a>
<!-- opensourceads:end -->

<h1 align="center">handheld-ui-kit</h1>

<p align="center">A CSS framework and web component widgets that recreate parts of the DS and DS Lite user interface.</p>

<p align="center">
  <img src="https://img.shields.io/github/stars/rainfernando7-boop/handheld-ui-kit?style=social" alt="GitHub stars" />
  <img src="https://img.shields.io/github/last-commit/rainfernando7-boop/handheld-ui-kit" alt="Last commit" />
  <img src="https://img.shields.io/github/issues/rainfernando7-boop/handheld-ui-kit" alt="Open issues" />
  <img src="https://img.shields.io/github/languages/top/rainfernando7-boop/handheld-ui-kit" alt="Top language" />
</p>

## Introduction

handheld-ui-kit is a set of stylesheets and small web components that reproduce the look of the DS and DS Lite interface. It ships a full stylesheet, a scoped variant that only applies inside a wrapper element, and two web component widgets: a calendar and a clock. The styles are built from pixel-style image assets (buttons, bars, borders, input fields) and bundled fonts, so the components look like the originals rather than generic web controls.

This repository is a mirror of [spiritov/ds.css](https://github.com/spiritov/ds.css). See [Provenance and credits](#provenance-and-credits) for details.

## Table of contents

- [Introduction](#introduction)
- [Table of contents](#table-of-contents)
- [What it does](#what-it-does)
- [Features](#features)
- [Quick start](#quick-start)
- [Usage](#usage)
  - [Full stylesheet](#full-stylesheet)
  - [Scoped styles](#scoped-styles)
  - [Widgets (web components)](#widgets-web-components)
- [Project structure](#project-structure)
- [Development](#development)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)
- [Provenance and credits](#provenance-and-credits)

## What it does

The project provides:

- A CSS framework that recreates parts of the DS / DS Lite UI.
- A scoped stylesheet so the DS look can be applied to a single section of a page.
- Web component widgets that can be dropped into plain HTML or a component-based framework.

Everything is delivered as static files: CSS, JavaScript modules, fonts, and images.

## Features

| Area | What is included |
| --- | --- |
| Full stylesheet | `dist/ds.css` applies the DS styling globally to the page |
| Scoped stylesheet | `dist/ds-scoped.css` styles only elements inside a `.ds-css` wrapper |
| Buttons | Standard, large, square, and radio button styles with active states |
| Bars | Top bar and bottom bar graphics |
| Inputs | Input field styling with before and after decorations |
| Alerts and info | Alert, info, and info-square panels with borders |
| Details | Details block and details header styling |
| Grid | Large grid background image |
| PictoChat | PictoChat border, status, and message styling |
| Fonts | Nitrods font and DS clock numbers font, bundled in `dist/assets/fonts/` |
| Widgets | `ds-calendar` and `ds-clock` web components |

## Quick start

Clone the repository and install the development dependencies:

```sh
git clone https://github.com/rainfernando7-boop/handheld-ui-kit.git
cd handheld-ui-kit
npm install
```

The compiled files live in `dist/`. You can use them directly without running a build.

## Usage

### Full stylesheet

Copy the contents of `dist/` into your project, or reference the files from this repository. Then link `ds.css` in the `<head>` of your HTML:

```html
<!-- in your html's <head> -->
<link href="./dist/ds.css" rel="stylesheet" />
```

### Scoped styles

If you only want the DS styling in part of a page, use `ds-scoped.css` and wrap the section in an element with `class="ds-css"`:

```html
<!-- in your html's <head> -->
<link href="./dist/ds-scoped.css" rel="stylesheet" />

<!-- in your html -->
<button>a standard button</button>

<div class="ds-css">
  <button>a DS button!</button>
</div>
```

Elements outside the `.ds-css` wrapper keep their normal styling.

### Widgets (web components)

The widgets are ES modules. Load the one you need with a module script, then use its custom element:

```html
<!-- in your html -->
<script type="module" src="./dist/widgets/ds-calendar.js"></script>

<ds-calendar></ds-calendar>
```

The clock widget works the same way with `ds-clock.js`:

```html
<script type="module" src="./dist/widgets/ds-clock.js"></script>

<ds-clock></ds-clock>
```

If you use a web framework, import the module inside a lifecycle hook. For example, with Svelte:

```html
<script>
  import { onMount } from 'svelte';
  onMount(async () => {
    await import('./dist/widgets/ds-calendar.js');
  });
</script>

<ds-calendar></ds-calendar>
```

## Project structure

The repository is organized into source, build configuration, and distributable output:

| Path | Purpose |
| --- | --- |
| `src/` | Source stylesheets (`ds.css`, `ds-scoped.css`, `dev.css`), widget sources, demo and landing pages, and source assets |
| `src/widgets/` | Source for the `ds-calendar` and `ds-clock` web components |
| `src/assets/` | Source fonts and images used by the stylesheets |
| `dist/` | Built stylesheets, widget modules, and the bundled assets |
| `dist/widgets/` | Built `ds-calendar.js` and `ds-clock.js` modules |
| `postcss/default/` | PostCSS configuration (default setup) |
| `postcss/prefix/` | PostCSS configuration (prefixed setup) |
| `package.json` | Package metadata and dependencies |
| `CNAME` | Custom domain configuration for GitHub Pages |

<details>
<summary>Full list of bundled assets</summary>

Fonts (in `dist/assets/fonts/` and `src/assets/fonts/`):

- `ds-clock-numbers-font.ttf`
- `nitrods-font.ttf`

Images (in `dist/assets/images/` and `src/assets/images/`):

- `alert_border.png`
- `bottom_bar_bottom.png`, `bottom_bar_top.png`
- `button.png`, `button_active.png`
- `button_lg.png`, `button_lg_active.png`
- `button_radio.png`
- `button_square.png`, `button_square_active.png`
- `details.png`, `details_head.png`
- `grid_lg.png`
- `info.png`, `info_border.png`, `info_square.png`
- `input.png`, `input_after.png`, `input_before.png`
- `pictochat_border.png`, `pictochat_message_border.png`, `pictochat_message_header_border.png`
- `pictochat_status.png`
- `top_bar.png`

</details>

## Development

Source files are in `src/`. Built files are in `dist/`. When you change a source file, the matching file in `dist/` must be regenerated so the distributable output stays in sync.

Useful entry points:

- `src/demo.html` shows the components in use.
- `src/landing.html` is the landing page.
- `src/dev.css` holds development-only styles.
- `postcss/default/postcss.config.js` and `postcss/prefix/postcss.config.js` hold the PostCSS configurations.

To see the available build or development scripts, check the `scripts` section of `package.json`:

```sh
cat package.json
```

## Roadmap

The following ideas are listed as open questions in the upstream project:

- More PictoChat components
- Extra DS-inspired components

## Contributing

Contributions are welcome. To propose a change:

```sh
git clone https://github.com/rainfernando7-boop/handheld-ui-kit.git
cd handheld-ui-kit
git checkout -b my-change
# make your edits in src/ and regenerate dist/ as needed
git add .
git commit -m "Describe your change"
git push origin my-change
```

Then open a pull request on GitHub. Keep changes focused, and make sure the demo page in `src/demo.html` still renders correctly after your edit.

## License

This repository includes a LICENSE file. See [LICENSE](LICENSE) for the terms that apply to this code.

## Provenance and credits

This project is based on **ds.css** by spiritov, a CSS framework that recreates parts of the DS / DS Lite UI. The original work, including the stylesheets, widgets, fonts, and images in this repository, is credited to its author.

The git history of this repository has been re-authored under the owner `rainfernando7-boop`. Commits here do not reflect the full development history of the upstream project. Please refer to the upstream project for its original history and authorship details.
