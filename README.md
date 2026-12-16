# Spectra

A dark charcoal and periwinkle theme with frosted-glass surfaces for
**Omarchy 4**. Based on
[abhijeet-swami's Spectra](https://github.com/abhijeet-swami/omarchy-spectra-theme).

## Install

On its own:

```bash
omarchy theme install https://github.com/henningmyhrvold/omarchy-spectra-theme
```

Together with the companion `omarchy-dotfiles`, checked out next to this repo:

```bash
bash ~/src/omarchy-dotfiles/scripts/omarchy-mods-desktop.sh
```

That links this checkout as the `spectra` theme, adds the window blur, gaps and
borders, and applies it. After editing the theme, apply it again with:

```bash
omarchy theme set spectra
```

## Files

| File | What it does |
|---|---|
| `colors.toml` | The palette and window border colors. Omarchy generates the colors for every other app from it. |
| `shell.toml` | Colors, transparency and borders for the bar, menus, popups, notifications, password prompt, lock screen and image picker. |
| `btop.theme` | btop's own colors, with a see-through background. |
| `chromium.theme` | Pure black browser frame. |
| `ghostty.conf` | All Ghostty settings: colors, font size, padding, opacity, blur and shell. These win over `~/.config/ghostty/config`, which stays Omarchy's own. `omarchy theme install` skips this file and generates a colors-only one. |
| `ghostty-blur.css` | Turns on the blur behind Ghostty. Loaded by `ghostty.conf`. |
| `backgrounds/` | The original Spectra wallpapers. |
| `preview.png` | The picture in the theme picker. |

A file here replaces the one Omarchy would generate, so only add one to
override the generated colors.

`preview.png` and `screenshots/` show the original theme on Omarchy 3, not how
it looks now.

## Glass

Set the background transparency with `background-alpha` in `shell.toml`: 0.4 for
the bar, menus, popups, tooltips and password prompt, 0.85 for the lock screen
and 0.9 for notifications. Text is always opaque. Keep `bar.transparent` **false** in
`~/.config/omarchy/shell.json`, because true hides the bar background completely.

Blur, shadows, gaps and corners are not part of the theme. They come from
`hypr/looknfeel.lua` and `hypr/blur.lua` in `omarchy-dotfiles`. Without those,
the theme keeps its colors and transparency but uses your own window settings.
