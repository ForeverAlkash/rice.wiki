# IPC

Everything below goes through `qs ipc call <target> <function> [args…]` — the shell registers an `IpcHandler` per target (`quickshell/Ipc.qml`). Hotkeys and scripts all call the same thing.

| Target | Functions |
|---|---|
| `launcher` | `toggle`, `open`, `close`, `search <query>` (prefix `>` = clipboard, `:` = emoji, `q ` = local Ollama) |
| `clipboard` | `toggle` |
| `emoji` | `toggle` |
| `dashboard` | `toggle`, `tab <name>` — home, system, screen, network, audio, settings |
| `clock` | `toggle`, `open`, `close` |
| `sidebar` | `toggle` |
| `controls` | `toggle` |
| `edit` | `toggle` — widget edit mode (Home tab + left drawer) |
| `switcher` | `toggle` |
| `focus` | `toggle`, `pause`, `skip` |
|  `theme` `install <url>` | `uninstall <name>` — download a theme file into themes/ / remove one (the active theme falls back to prism) — plus `toggle`, `light`, `dark`, `use <name>`, `cycle`| `toggle`, `light`, `dark`, `use <name>` (a theme file; `prism` = wallpaper palette), `cycle` |
| `overview` | `toggle` |
| `power` | `toggle` |
| `cheatsheet` | `toggle` |
| `wallpaper` | `toggle`, `random`, `set <path>` |
| `screenshot` | `menu`, `region`, `window`, `full` |
| `record` | `menu`, `toggle`, `region`, `window`, `full`, `stop` |
| `osd` | `volumeUp`, `volumeDown`, `mute`, `micMute`, `brightnessUp`, `brightnessDown` |
| `media` | `playPause`, `next`, `previous` |
| `toggle` | `caffeine`, `dnd`, `notes`, `gamemode`, `warm`, `easyeffects`, `sink`, `profile` |
| `lock` | `lock`, `preview` |
| `notify` | `test`, `critical`, `clear` |

Examples:

```bash
qs ipc call dashboard tab settings   # open the dashboard on the Settings tab
qs ipc call theme use system24       # switch to a theme file
qs ipc call wallpaper random         # next random wallpaper
qs ipc call record region            # start a region recording
```
