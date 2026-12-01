# Vimflow

[![CI](https://github.com/Async23/obsidian-vimflow/actions/workflows/check.yml/badge.svg)](https://github.com/Async23/obsidian-vimflow/actions/workflows/check.yml)
[![Release](https://img.shields.io/github/v/release/Async23/obsidian-vimflow)](https://github.com/Async23/obsidian-vimflow/releases/latest)
[![Obsidian](https://img.shields.io/badge/Obsidian-1.13%2B-7C3AED?logo=obsidian&logoColor=white)](manifest.json)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue)](LICENSE)

**English** · [简体中文](docs/guide.md)

Vimium-style keyboard navigation for Obsidian, with frame-driven continuous scrolling and letter hints for links and workspace controls.

Works in reading views, editor views, sidebars, and popout windows. Inputs, menus, and dialogs retain their normal keyboard behavior.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/workspace-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="docs/media/workspace-light.svg" />
  <img alt="Obsidian workspace with Vimflow link hints overlay (synthetic demo notes)" src="docs/media/workspace-light.svg" width="100%" />
</picture>

## Walkthrough Demo

![Interactive Vimflow walkthrough showing continuous scrolling, f link hints, and note picker](docs/media/demo.gif)

## Highlights

- **Frame-driven continuous scrolling**: Hold `j/k/h/l` for smooth constant-velocity scrolling independent of OS key-repeat delay; release to stop cleanly, or tap `d/u` for eased half-page movement.
- **Vimium-style link hints (`f` / `F`)**: Collision-aware letter hints over visible links, tabs, buttons, and sidebar items, with live prefix narrowing and new-tab opening (`F`).
- **Fast note & tab switching**: Open the fuzzy note picker with `o` / `O`, move between tabs with `J` / `K`, create or close tabs with `t` / `x`, and search in-note with `/`.
- **Unobtrusive mode boundaries**: Pressing `i` or focusing an input/modal hands keyboard control back to Obsidian immediately; press `Esc` to return to navigation mode.
- **Offline & private**: Reads local Markdown file paths only for the note picker. No network requests, telemetry, accounts, or payments.

## Keybindings

| Key                   | Action                                                       |
| --------------------- | ------------------------------------------------------------ |
| `j` / `k` / `h` / `l` | Scroll continuously while held; quick tap moves a short step |
| `d` / `u`             | Smooth half-page down / up                                   |
| `gg` / `G`            | Jump to top / bottom                                         |
| `f` / `F`             | Follow a link hint / open an internal note link in new tab   |
| `o` / `O`             | Find a note / open in a new tab                              |
| `J` / `K`             | Previous / next tab in the current group                     |
| `t` / `x`             | New / close tab                                              |
| `i` / `Esc`           | Enter edit mode / return to navigation mode                  |
| `/` / `?`             | Find in current note / show shortcut reference               |

## Installation

### Manual install (GitHub Releases)

1. Download `main.js`, `manifest.json`, and `styles.css` from the [latest release](https://github.com/Async23/obsidian-vimflow/releases/latest).
2. Put the three files in `<vault>/.obsidian/plugins/vimflow/`. If you use a custom configuration directory, replace `.obsidian` with that directory.
3. Reload Obsidian and enable **Vimflow** in **Settings → Community plugins**. Disable other global navigation plugins that handle the same keys.

### Install via BRAT

Add `Async23/obsidian-vimflow` in the [BRAT](https://github.com/TfTHacker/obsidian42-brat) community plugin, then enable **Vimflow** in **Settings → Community plugins**.

## Documentation & Links

- [Chinese user guide & full shortcut reference](docs/guide.md)
- [Development and contributing](CONTRIBUTING.md)
- [Report an issue](https://github.com/Async23/obsidian-vimflow/issues)

## License

An independent project, released under the [MIT license](LICENSE).
