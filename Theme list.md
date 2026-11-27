# Theme list

Install any theme below without touching the filesystem:

```bash
qs ipc call theme install <raw url>
```

The file lands in `~/.config/quickshell/themes/`, gets checked to be a real
theme, and shows up in dashboard → Settings → Theme (a notification
confirms). Pick it there, or `qs ipc call theme use <name>` directly.
Re-running the command with the same URL updates the file.

| Theme | Style | Install |
|---|---|---|
| **[system24](https://github.com/ForeverAlkash/system24)** | TUI: neutral greys, one purple accent, DM Mono, square corners, 2px borders, flat opaque panels, card labels | `qs ipc call theme install https://raw.githubusercontent.com/ForeverAlkash/system24/main/system24.json` |
| **prism** (default) | no file at all — the wallpaper palette, matugen repaints on every wallpaper change | `qs ipc call theme use prism` |

## Share a theme

It's one JSON file (+ font files if you ship any) — the format is on
[[Themes]]. Two ways to publish:

- PR it into [`quickshell/themes/`](https://github.com/ForeverAlkash/rice/tree/main/quickshell/themes) in the rice repo, or
- put it in any public repo and add a row to this page — then anyone can install it with the one command above.
