# Themes

The shell has a small theme engine (`quickshell/common/Themes.qml`). Two kinds of themes:

- **`prism`** (default) — no file at all: every colour comes from the wallpaper palette that matugen writes, so the shell repaints itself on every wallpaper change. The old spelling `"Dynamic"` still works.
- **A JSON file** in `quickshell/themes/<name>.json` — fixed colours, shape and fonts. Nothing depends on the wallpaper: switching wallpapers never recolours the shell. Contrast fixes are a prism-only thing — a theme's colours are used verbatim.

Switch themes in dashboard → **Settings → Theme** (the row opens a slide-down list), or:

```bash
qs ipc call theme use system24   # a theme file
qs ipc call theme cycle          # prism -> file -> ... -> prism
```

The selected file is watched: edits apply live (editor rename-saves settle after ~250 ms). A broken or missing file logs a warning in `qs log` and falls back to the wallpaper palette.

## Minimal example

```json
{
    "colors": {
        "bg": "#1a1b26",
        "fg": "#a9b1d6",
        "accent": "#7aa2f7"
    },
    "map": {
        "surfaceContainer": "bg",
        "fg": "fg",
        "primary": "accent"
    }
}
```

That's enough — every token you don't provide falls back to the prism (matugen) value. A theme can override as little as one accent or as much as everything.

## Format

```jsonc
{
    "colors": { ... },     // named colours, any format below
    "map":     { ... },    // shell token -> a name from colors (or a colour)
    "accents": [ ... ],    // ordered spectrum behind Theme.accent(n)
    "font":    { "text": "...", "display": "...", "mono": "..." },
    "fonts":   [ "fonts/SomeFont-Regular.ttf", ... ],   // shipped font files, relative to themes/
    "shape":   { "rounding": 8, "border": 1, "flat": false, "labels": false }
}
```

### colors

Values may be:

- `"#rgb"`, `"#rrggbb"`, `"#rrggbb[aa]"` — hex
- `"oklch(L% C H [/ A])"` — e.g. `"oklch(70% 0.12 310)"`, alpha `"oklch(54% 0 0 / 0.2)"`
- `"hsl(H S% L%[, A])"`
- `"var(--other-name)"` — chains into `colors` (up to 8 deep)

Everything is converted as written: no recomputation, no contrast fixes. Out-of-gamut oklch is clamped in chroma (like browsers), not in RGB.

### map

`map` keys are the shell's token roles; values name an entry of `colors` (or are a colour themselves). Groups:

| Group | Tokens |
|---|---|
| Surfaces | `background`, `surface`, `surfaceDim`, `surfaceBright`, `surfaceLowest`, `surfaceLow`, `surfaceContainer`, `surfaceHigh`, `surfaceHighest`, `surfaceVariant` |
| Text | `fg`, `fgDim`, `fgAurora` (text over the wallpaper itself), `outline`, `outlineVariant`, `inverseSurface` |
| On-accent text | `fgPrimary`, `fgSecondary`, `fgTertiary`, `fgPrimaryContainer`, `fgSecondaryContainer`, `fgTertiaryContainer`, `fgError`, `fgErrorContainer` |
| Accent | `primary`, `primaryContainer`, `primaryFixed`, `primaryFixedDim`, `secondary`, `secondaryContainer`, `tertiary`, `tertiaryContainer`, `error`, `errorContainer`, `inversePrimary`, `grad1`, `grad2`, `grad3`, `sourceColor`, `shadow` |
| Status | `ok`, `warn`, `danger`, `dangerDeep`, `dangerSoft` |
| Borders | `border`, `borderHover` (weight comes from `shape.border`) |

`onAccent` picks the text colour on top of `primary` (prism computes it from contrast; in a theme file just name a readable value).

### accents

The ordered spectrum behind `Theme.accent(n)` — island track peek, slider accents, notification highlights etc. Ten entries in a fixed order works best; entries name `colors` (or are colours). If empty, the spectrum is just `primary`.

### shape

- `rounding` — a **multiplier** on every radius in the shell (`0` = square everywhere; progress rings stay round regardless)
- `border` — px weight of card/panel borders (prism's hairline is 1)
- `flat` — `true` makes tinted surfaces opaque and hides the glow borders/aurora
- `labels` — `true` draws fieldset-style labels on dashboard cards and drawer sections ("toggles", "player", …)

### font

`text`, `display` and `mono` family names. Files listed in `fonts` are loaded at startup before any text renders — put the TTFs in `themes/fonts/` and list paths relative to `themes/`.

### hyprland — window decorations

A theme may restyle Hyprland itself: a top-level `hyprland` object with any config keys (Hyprland 0.55+ paths), plus `"hyprlandEval"` — raw Lua strings for things the keys can't say (layerrules, window rules):

```json
"hyprland": {
    "decoration:rounding": 14,
    "general:border_size": 1,
    "general:col.active_border": "rgba(46aec5ff) rgba(58bed5ff) 45deg",
    "general:col.inactive_border": "rgba(16181dff)",
    "decoration:shadow:enabled": false,
    "plugin:hyprbars:bar_height": 22,
    "plugin:hyprbars:bar_text_font": "DM Mono",
    "plugin:hyprbars:col.text": "rgba(b589d6ff)"
}
```

Keys the theme leaves out stay as the user's own config has them; switching back to `prism` reloads that config and reapplies the palette-derived borders. The `plugin:hyprbars:*` keys style the title bars of the [hyprbars](https://github.com/hyprwm/hyprland-plugins) plugin when loaded — a theme that sets any of them turns the bars on, the others turn them off; without the plugin the keys are skipped and the theme keeps working.

**prism's own profile**: the wallpaper palette owns the borders (`primary + tertiary` active, `surface + outline` inactive) — they refresh on every wallpaper switch. With a theme active, wallpapers leave Hyprland alone — except the `token:` values of an `accentFromWallpaper` theme.

### accentFromWallpaper — a fixed theme with a living accent

`"accentFromWallpaper": true` keeps everything fixed except the main accent. On every wallpaper switch the theme's matugen (below) runs as usual and writes the wallpaper's dominant colour into the palette as `source_color`; the engine then rebuilds the theme's `accent-1..5` ladder after it. The hue comes from the wallpaper, the lightness steps stay the theme's own, and the colour is at least as vivid as the theme's accent.

matugen ranks a wallpaper's colours, most dominant first — and the first one is often a near-black or a grey. The ladder takes the first that is clearly neither (grey: OKLCH chroma under 0.06, black: lightness under 0.30); when the dominant one doesn't qualify, the shell asks matugen for the others (`scripts/matugen-rank.sh`). A wallpaper with no such colour at all leaves the theme's own accent in place.

Values in the `hyprland` section can follow the accent with `"token:<name>"` references — the name of a `map` token, or one of `accent-1..5`:

```json
"accentFromWallpaper": true,
"hyprland": {
    "general:col.active_border": "token:accent-2",
    "plugin:hyprbars:col.text": "token:accent-2"
}
```

system24 uses this: the TUI look, with an accent that follows the wallpaper. Such a theme needs a `matugen/` folder whose palette template writes `M.source_color` (copy system24's) — so it is a folder theme: the flat file `prism theme install <url>` downloads carries no matugen folder and keeps the theme's own accent.

The GTK apps are styled by the theme too: libadwaita 1.6+ ignores the named colours a matugen template writes, so after every matugen run the engine republishes the palette as CSS variables (a `:root` block of `--window-bg-color`-style entries, newer variables derived, accents patched with the wallpaper ladder where one is active), and a theme whose `shape.rounding` differs from the stock one rescales the GTK corner radii — system24's GTK apps come out square, flat and grey like the shell. GTK3's adw-gtk-theme reads the named colours directly and needs no help.

The folder icons follow the accent too: a user-local Papirus-Dark overlay (`scripts/papirus-folders.sh`) is re-pointed at the folder colour closest to the accent's hue (violet for system24, wallpaper-coloured with a wallpaper accent, grey for a near-grey accent); the file manager picks it up the next time it opens. The icon theme must also be set in gsettings (`org.gnome.desktop.interface icon-theme`) — GTK3 reads that source in preference to `gtk-3.0/settings.ini`; install.sh seeds it. And the Matugen switch in Settings (or `prism matugen set false`) gates the whole thing: off, shell and GTK both keep the theme's own accent.

The user keeps the last word: the Settings tab shows a **Matugen** switch under the theme row while such a theme is on, and `prism matugen set false` (`set true`, `toggle`) does the same from a keybind or a script. Off, the theme keeps its own accent; the choice is `user.matugen` in `config.json`.

### matugen — per theme

`themes/<name>/matugen/config.toml` is the theme's own matugen config: on every wallpaper switch the shell runs `matugen -c <that config>`, so a theme decides what its palette drives (prism generates `.state/colors.lua` for the shell and the GTK colours). The shell runs it again when the theme is switched on, so its files always match the active theme; a theme with `accentFromWallpaper` always starts from matugen's most dominant colour (index 0). A theme without a `matugen/` folder gets none — wallpaper switches then recolour nothing, and GTK/kitty stay in the last prism activation's colours. Themes are folders under `themes/` (`theme.json` or `<name>.json` inside), fonts live in the theme's own `fonts/`; flat `<name>.json` files still work — that's what `prism theme install <url>` downloads.

> [!WARNING]
> A theme's hyprland part can say anything to the compositor (up to running commands through `hyprlandEval`) — only install themes you trust.

### metrics — optional layout overrides

A theme **may** override layout (px numbers; omitted keys keep the prism values): `pageGap` (dashboard gaps, 14), `columns` (Home tab widths `[left, mid, right]`, `[372, 400, 330]`), `pageWidth` (1260), `drawerWidth` (420), `clockWidth`/`clockHeight` (780/648), `pillWidth`/`pillHeight` (270/60), `notifWidth` (400), `islandPad` (36). The **shipped themes don't use it** — the core owns the geometry, so every theme renders identically and only colours/fonts/shape differ.

## Porting a palette (how system24 was done)

Take the source's `:root` block **verbatim** into `colors` — same names, same values (system24's is oklch with `var(--…)` aliases). Then fill `map`: text tiers, surface tiers, one accent. The only judgement call is the map itself; see the complete [`themes/system24.json`](https://github.com/ForeverAlkash/system24) in the theme's own repo. Pick fonts the same way — system24 ships DM Mono in `fonts/`.

## Gotchas

- Hyprland decorations follow the theme's `hyprland` section, GTK and kitty follow the active theme's matugen config — a theme without either leaves them as the last theme set them.
- While a theme file is active the ColorQuantizer is off; the wallpaper picker still works, colours just don't move (an `accentFromWallpaper` theme takes its accent from matugen instead).
- `rounding` multiplies, so a theme can't be rounder than the base shapes — only squarer.
- `flat: true` wants opaque surface colours; semi-transparent tints are drawn as-is and can look wrong under the panel.
- Lock screen and power menu keep the blurred wallpaper on purpose.
