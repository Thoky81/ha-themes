<div align="center">

# Ember — Home Assistant Themes

Dark / light Home Assistant themes built around a warm amber accent.
Three styles, auto light + dark modes, five accent colours, glass & photo
backgrounds, and an optional in-UI colour customizer.

[![hacs][hacs-badge]][hacs-url]
[![validate][validate-badge]][validate-url]
[![release][release-badge]][release-url]
[![license][license-badge]](LICENSE)
[![Buy me a beer](https://img.shields.io/badge/Buy%20me%20a%20beer-Ko--fi-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/T6Y62BTXSZ)

<img src="docs/hero.svg" alt="Ember theme preview" width="900">

**[▶ Try the live preview](https://thoky81.github.io/ha-themes/preview/)**: every style in light and dark, with the accent colours, in your browser.

</div>

---

## Themes

| Style | Vibe |
|---|---|
| **Ember** | Flat & minimal — hairline borders, no shadows, 14 px corners |
| **Ember Glass** | Soft depth — gentle shadows, subtly raised cards, 18 px corners |
| **Midnight Amber** | High contrast — pure-black dark mode, brighter accent, bold edges |
| **Ember Photo** | Your own wallpaper behind translucent "glass" cards (`Ember Photo` / `Ember Photo Light`) |

The first three styles each ship six selectable themes (Profile → Theme):

```
Ember            Ember Glass            Midnight Amber
Ember - Teal     Ember Glass - Teal     Midnight - Teal
Ember - Blue     Ember Glass - Blue     Midnight - Blue
Ember - Purple   Ember Glass - Purple   Midnight - Purple
Ember - Green    Ember Glass - Green    Midnight - Green
Ember - Red      Ember Glass - Red      Midnight - Red
```

Each has `dark` and `light` variants — leave your profile's theme mode on
**Auto** to switch with your system / HA dark mode.

## Preview

- **Quick look:** [`docs/hero.svg`](docs/hero.svg) (above).
- **Interactive:** the [live preview](https://thoky81.github.io/ha-themes/preview/) (or open [`preview/index.html`](preview/index.html) locally) —
  a mock dashboard for all three styles in light and dark, with an accent-colour
  switcher.

## Installation

### HACS (custom repository)

This theme isn't in the default HACS store yet — add it as a custom repository:

1. **HACS → ⋮ (top-right) → Custom repositories**
2. Repository: `https://github.com/Thoky81/ha-themes` · Type: **Theme** → **Add**
3. Open the new **Ember** entry in HACS → **Download**
4. Make sure your `configuration.yaml` loads the themes folder:
   ```yaml
   frontend:
     themes: !include_dir_merge_named themes
   ```
5. Reload themes — **Developer Tools → Actions**, run `frontend.reload_themes`
   (or simply **restart Home Assistant**)
6. **Profile → Theme** → pick any Ember theme

### Manual

Copy [`themes/ember.yaml`](themes/ember.yaml) (it holds every theme) into `<config>/themes/`,
add the `frontend:` block above, reload themes, and select the theme in your
profile.

## Backgrounds

- Every theme draws a faint accent **"sunrise" gradient** behind the cards
  (`lovelace-background`) — subtle, nothing to set up.
- **`Ember Photo` / `Ember Photo Light`** — put an image at
  `<config>/www/backgrounds/ember.jpg` (served as `/local/backgrounds/ember.jpg`)
  and pick the theme; cards become translucent — and frosted, if you have
  [card-mod] — so the photo shows through. Edit the path / transparency at the
  start of the Ember Photo section in [`themes/ember.yaml`](themes/ember.yaml).
- To set your own background in any theme, add e.g.
  `lovelace-background: "center / cover no-repeat fixed url('/local/wall.jpg')"`.
- Or change it live from the UI — see the customizer below.

## Customising

| Level | What you do | Needs |
|---|---|---|
| **Switch variant** | Pick `Ember - Teal`, `Midnight - Blue`, … in your profile | nothing |
| **Edit a few lines** | Change `ember-accent` / `ember-accent-strong` (re-tint) or `ember-bg` / `ember-surface` (contrast) at the top of any theme, reload themes | nothing |
| **Live, from the UI** | Use the package in [`extras/live-customizer/`](extras/live-customizer/) — colour-picker helpers + a dashboard card that re-tint the whole UI on the fly | [browser_mod] |
| **Per-card CSS** | Use theme-scoped [card-mod] styles (every theme sets `card-mod-theme`) | [card-mod] |

## Repository layout

```
themes/
  ember.yaml                           # every theme in one file:
                                       #   Ember          + 5 accent variants
                                       #   Ember Glass    + 5 accent variants
                                       #   Midnight Amber + 5 accent variants
                                       #   Ember Photo + Ember Photo Light (wallpaper)
extras/
  live-customizer/                     # optional in-UI colour customizer
    packages/ember_live_theme.yaml
    dashboard-card.yaml
    README.md
docs/hero.svg                          # preview image used above
preview/index.html                     # interactive preview
hacs.json
```

## Notes

- The theme file uses YAML anchors / merge keys (`<<: *anchor`) so the accent
  variants share one block — HA's YAML loader supports this.
- `graph-fill-color` and the background gradients use CSS `color-mix()`
  (supported by the Chromium-based HA frontend and current browsers).
- All themes live in one file, `themes/ember.yaml`, because the Marketplace /
  HACS installs a single theme file per repository.
- Upgrading from 1.1.0 or older with a manual install: delete the old `ember-glass.yaml`,
  `ember-midnight.yaml` and `ember-photo.yaml` from your themes folder, otherwise
  the same theme names are defined twice. Theme names are unchanged.
- `extras/` is **not** copied by HACS (it ships only `themes/`) — copy the
  live-customizer package manually; see its [README](extras/live-customizer/README.md).

## Contributing

Issues and PRs welcome — colour tweaks, new accent variants, additional styles.
Keep the `--ember-*` variable structure and the `dark`/`light` mode split so
things stay consistent.


## Support
If this saves you time or you just like it, you can buy me a beer 🍺 Thank you!

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/T6Y62BTXSZ)

## License

[MIT](LICENSE) © Thoky81

[hacs-badge]: https://img.shields.io/badge/HACS-Custom-41BDF5.svg?style=flat-square
[hacs-url]: https://hacs.xyz/
[validate-badge]: https://img.shields.io/github/actions/workflow/status/Thoky81/ha-themes/validate.yml?branch=main&label=validate&style=flat-square
[validate-url]: https://github.com/Thoky81/ha-themes/actions/workflows/validate.yml
[release-badge]: https://img.shields.io/github/v/release/Thoky81/ha-themes?style=flat-square
[release-url]: https://github.com/Thoky81/ha-themes/releases
[license-badge]: https://img.shields.io/github/license/Thoky81/ha-themes?style=flat-square
[card-mod]: https://github.com/thomasloven/lovelace-card-mod
[browser_mod]: https://github.com/thomasloven/hass-browser_mod
