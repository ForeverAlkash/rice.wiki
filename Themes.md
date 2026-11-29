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

A top-level `hyprland` object restyles Hyprland's windows: rounding, borders, the shadow. Keys are Hyprland 0.55+ option paths from a fixed whitelist — `decoration:rounding`, `general:border_size`, `general:col.active_border`, `general:col.inactive_border`, `decoration:shadow:enabled` / `:color` / `:range` / `:render_power`. With the [hyprbars](https://github.com/hyprwm/hyprland-plugins) plugin loaded, its title bars too: `plugin:hyprbars:enabled`, `bar_height`, `bar_color`, `bar_text_font`, `bar_text_size`, `bar_text_weight`, `bar_text_align`, `bar_padding`, `bar_precedence_over_border`, `col.text` — a theme that sets any of them turns the bars on, the others turn them off; without the plugin the keys are skipped. Colours are `rgba(rrggbbaa)` (or `#rrggbbaa` / `rrggbbaa`); several with `45deg` make a gradient. Keys the theme leaves out stay as the user's config has them; switching back to `prism` reloads that config. Nothing else gets through — a downloaded theme can't reach `exec` or binds. `shape.blur: true` additionally blurs the shell's dashboard layer.

### metrics — optional layout overrides

A theme **may** override layout (px numbers; omitted keys keep the prism values): `pageGap` (dashboard gaps, 14), `columns` (Home tab widths `[left, mid, right]`, `[372, 400, 330]`), `pageWidth` (1260), `drawerWidth` (420), `clockWidth`/`clockHeight` (780/648), `pillWidth`/`pillHeight` (270/60), `notifWidth` (400), `islandPad` (36). The **shipped themes don't use it** — the core owns the geometry, so every theme renders identically and only colours/fonts/shape differ.

## Porting a palette (how system24 was done)

Take the source's `:root` block **verbatim** into `colors` — same names, same values (system24's is oklch with `var(--…)` aliases). Then fill `map`: text tiers, surface tiers, one accent. The only judgement call is the map itself; see the complete [`themes/system24.json`](https://github.com/ForeverAlkash/system24) in the theme's own repo. Pick fonts the same way — system24 ships DM Mono in `fonts/`.

## Gotchas

- GTK, kitty and Hyprland keep following matugen regardless of the shell theme — a JSON theme is shell-only.
- While a theme file is active the ColorQuantizer is off; the wallpaper picker still works, colours just don't move.
- `rounding` multiplies, so a theme can't be rounder than the base shapes — only squarer.
- `flat: true` wants opaque surface colours; semi-transparent tints are drawn as-is and can look wrong under the panel.
- Lock screen and power menu keep the blurred wallpaper on purpose.
