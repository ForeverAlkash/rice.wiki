# Theme list

Install any theme below without touching the filesystem:

```bash
prism theme install <raw url>
```

The file lands in `~/.config/quickshell/themes/`, gets checked to be a real
theme, and shows up in dashboard → Settings → Theme (a notification
confirms). Pick it there, or `qs ipc call theme use <name>` directly.
Re-running the command with the same URL updates the file.

| Theme | Style | Install |
|---|---|---|
| **[system24](https://github.com/ForeverAlkash/system24)** | TUI: neutral greys, one accent, DM Mono, square corners, 2px borders, flat opaque panels, card labels; the accent follows the wallpaper — the theme carries its own matugen | `git clone https://github.com/ForeverAlkash/system24 ~/.config/quickshell/themes/system24` |
| **[midnight](https://github.com/ForeverAlkash/midnight)** | deep blue glass: translucent panels over the frosted wallpaper (compositor blur), big radii, blue outlines, blue→purple gradient, Figtree | `prism theme install https://raw.githubusercontent.com/ForeverAlkash/midnight/main/midnight.json` |
| **[catppuccin-mocha](https://github.com/ForeverAlkash/catppuccin-mocha)** | soft pastel: flat opaque rounded panels, lavender→blue→mauve gradient, official Catppuccin Mocha palette | `prism theme install https://raw.githubusercontent.com/ForeverAlkash/catppuccin-mocha/main/catppuccin-mocha.json` |
| **[aquablue](https://github.com/ForeverAlkash/rice)** | dark blue-grey glass over heavy blur, capsule corners, muted blue accent, no title bars | `prism theme install https://raw.githubusercontent.com/ForeverAlkash/rice/main/quickshell/themes/aquablue/aquablue.json` |
| **prism** (default) | no file at all — the wallpaper palette, matugen repaints on every wallpaper change | `qs ipc call theme use prism` |

system24 is a folder theme: it brings its own matugen, which a flat install can't. Cloned as above, its accent follows the wallpaper; installed by URL, the accent stays purple.

## Share a theme

It's one JSON file (+ font files if you ship any) — the format is on
[[Themes]]. Two ways to publish:

- PR it into [`quickshell/themes/`](https://github.com/ForeverAlkash/rice/tree/main/quickshell/themes) in the rice repo, or
- put it in any public repo and add a row to this page — then anyone can install it with the one command above.
