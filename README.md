# Ember Themes — Home Assistant

Dark/light Home Assistant themes built around a warm amber accent. Three styles,
each with **auto light + dark modes** (follows your HA / OS dark-mode setting)
**and 5 extra accent colours** — plus an optional package to change colours live
from the UI.

| Style | Vibe |
|---|---|
| **Ember** | Flat & minimal — hairline borders, no shadows, 14px corners |
| **Ember Glass** | Soft depth — gentle shadows, subtly raised cards, 18px corners |
| **Midnight Amber** | High contrast — pure-black dark mode, brighter accent, bold edges |
| **Ember Photo** | Your own wallpaper behind translucent "glass" cards (`Ember Photo` / `Ember Photo Light`) |

Each of the first three styles ships these selectable themes (Profile → Theme):

```
Ember            Ember Glass            Midnight Amber
Ember - Teal     Ember Glass - Teal     Midnight - Teal
Ember - Blue     Ember Glass - Blue     Midnight - Blue
Ember - Purple   Ember Glass - Purple   Midnight - Purple
Ember - Green    Ember Glass - Green    Midnight - Green
Ember - Red      Ember Glass - Red      Midnight - Red
```

Leave your profile's light/dark toggle on **Auto** for automatic mode switching.

### Backgrounds

- All themes draw a **faint accent "sunrise" gradient** behind the cards
  (`lovelace-background`) — subtle, no setup.
- **`Ember Photo` / `Ember Photo Light`** — put an image at
  `<config>/www/backgrounds/ember.jpg` and select the theme; cards become
  translucent (and frosted, if you have [card-mod](https://github.com/thomasloven/lovelace-card-mod))
  so the photo shows through. See [`themes/ember-photo/ember-photo.yaml`](themes/ember-photo/ember-photo.yaml)
  to change the path or transparency.
- To set a background yourself in any theme, add e.g.
  `lovelace-background: "center / cover no-repeat fixed url('/local/wall.jpg')"`.
- Or change it live from the UI — see the live customiser below.

## 👀 Preview

Open [`preview/index.html`](preview/index.html) in a browser — it renders a mock
HA dashboard for all three styles in light and dark, with an accent-colour
switcher.

## Install via HACS (custom repository — not in the default store)

1. **HACS → ⋮ → Custom repositories**
2. Repository: `https://github.com/Thoky81/ha-themes` · Type: **Theme**
3. **Add**, then find **Ember Themes** in HACS → **Download**
4. Ensure `configuration.yaml` loads the themes folder:
   ```yaml
   frontend:
     themes: !include_dir_merge_named themes
   ```
5. **Developer Tools → YAML → Reload Themes** (or restart HA)
6. **Profile → Theme** → pick any of the themes above

## Manual install

Copy the folder(s) you want from [`themes/`](themes/) into your
`<config>/themes/` directory, add the `frontend:` block above, reload themes,
select in your profile.

## Make it user-modifiable

Three levels, pick what suits you:

1. **Accent variants (built in)** — just switch theme in your profile, no setup.
2. **Edit a few lines** — every colour is a `--ember-*` variable at the top of
   each YAML file (and per `modes:` block). Change `ember-accent` /
   `ember-accent-strong` to re-tint, or `ember-bg` / `ember-surface` for
   contrast, then reload themes.
3. **Live, from the UI** — see [`extras/live-customizer/`](extras/live-customizer/):
   an optional package (needs [browser_mod](https://github.com/thomasloven/hass-browser_mod))
   that adds colour-picker helpers + a dashboard card so you can re-tint the
   whole UI on the fly.

Card-level tweaks (per-card CSS): install
[card-mod](https://github.com/thomasloven/lovelace-card-mod) — each theme sets
`card-mod-theme` so theme-scoped card-mod styles apply automatically.

## Repo layout

```
themes/
  ember/ember.yaml                     # Ember + 5 accent variants
  ember-glass/ember-glass.yaml         # Ember Glass + 5 accent variants
  midnight-amber/midnight-amber.yaml   # Midnight Amber + 5 accent variants
  ember-photo/ember-photo.yaml         # Ember Photo + Ember Photo Light (wallpaper)
extras/
  live-customizer/                     # optional in-UI colour customiser
    packages/ember_live_theme.yaml
    dashboard-card.yaml
    README.md
preview/index.html
hacs.json
```

## Notes

- The theme YAML uses YAML anchors/merge keys (`<<: *anchor`) so the variants
  share one block — HA's YAML loader supports this.
- `graph-fill-color` uses CSS `color-mix()` (supported by the Chromium-based HA
  frontend / modern browsers).
