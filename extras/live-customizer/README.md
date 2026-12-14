# Ember — live customizer (optional)

Adjust the Ember theme colours **from the Home Assistant UI**, live, without
editing YAML. Useful if you (or housemates) want to tweak the accent / contrast
on the fly.

This is **optional** — the themes work fine on their own, and you can always
just edit the `--ember-*` variables in the theme files. Use this if you want
in-UI control.

## How it works

The Ember themes map every colour onto `--ember-*` CSS variables. This package
adds `input_text` helpers holding colour values; an automation pushes them to the
browser via `browser_mod.javascript`, which injects a small `<style>` overriding
`:root { --ember-* }` with `!important`. So whichever Ember theme is selected,
your custom colours win on top of it.

## Requirements

- One of the **Ember / Ember Glass / Midnight Amber** themes selected in your profile.
- **browser_mod** — install from HACS (Frontend → search "browser mod"), then
  add `browser_mod:` to `configuration.yaml` (or set it up via the integration).

## Install

1. Copy `packages/ember_live_theme.yaml` into your config, e.g. to
   `<config>/packages/ember_live_theme.yaml`.
2. Make sure packages are loaded — in `configuration.yaml`:
   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```
3. **Developer Tools → YAML → Check Configuration**, then **Restart**.
4. Add the dashboard card from `dashboard-card.yaml` to any Lovelace view.
5. Pick a preset or type hex colours — the UI re-tints immediately.

### Background / wallpaper

The card also exposes `input_select.ember_background_preset` and
`input_text.ember_background`:

- **Theme default** — don't override; keep the selected theme's background
  (the built-in accent gradient).
- **Sunrise gradient** / **Deep gradient** — accent-tinted gradients that follow
  your live accent colour.
- **Photo (/local/backgrounds/ember.jpg)** — put an image at
  `<config>/www/backgrounds/ember.jpg` (served at `/local/backgrounds/ember.jpg`).
  Tip: pair with the **Ember Photo** theme for translucent/blurred cards over the
  image — see the Ember Photo section of [`themes/ember.yaml`](../../themes/ember.yaml).
- **(custom)** — type any CSS `background` value into `input_text.ember_background`,
  e.g. `linear-gradient(160deg,#14131a,#0c0c0e)` or
  `center / cover no-repeat fixed url('/local/my-wall.jpg')`.

### Nicer colour pickers (optional)

Install **lovelace-color-picker** (HACS) and replace the `input_text` rows in
`dashboard-card.yaml` with:
```yaml
- type: custom:color-picker
  entity: input_text.ember_accent
```
for an actual colour wheel instead of a text field.

## Notes / limitations

- Applies **per browser session**; re-applied automatically on HA start and
  whenever a helper changes. If a browser ever shows the un-customised theme,
  run `script.ember_push_theme` (there's a button on the example card).
- Only `--ember-*` variables are overridden. A few hardcoded values in the
  themes (code-editor syntax colours, error/success colours) stay as-is.
- `text-primary-color` (text drawn *on* the accent, e.g. button labels) is fixed
  per theme — if you pick a very light accent, that text may need adjusting in
  the theme file.
- Want it global for every browser/user instead of per-session? That needs a
  custom integration that rewrites the theme file — out of scope here.
