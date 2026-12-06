# HAven dashboard (local assets)

This folder holds local HAven customizations staged by `scripts/install_haven_remote.sh`
when present.

- `themes/home-assistant.css`: Home Assistant-inspired theme for HAven (dark
  surfaces, HA blue accent, rounded cards). Enable it in a device config with:

```json
"theme": {
  "style": "home-assistant",
  "colors": {
    "background": "#111418",
    "surface": "#1c1f24",
    "surface2": "#2a2f36",
    "primary": "#4fc3f7",
    "warning": "#ffb74d",
    "danger": "#ef5350",
    "text": "#e1e1e1",
    "text_dim": "#c7c7c7",
    "text_muted": "#9b9b9b",
    "icon_inactive": "#6f6f6f"
  }
}
```

The installer also generates new device configs with this theme by default.

## Example dashboard configs

Ready-to-edit HAven dashboard configs (no token, placeholder entities):

- `dashboard.example.tsw760.json` (1024×600)
- `dashboard.example.tsw1060.json` (1280×800)

Use them as a starting point: copy/rename, set `device.ha_url`, replace entity IDs with your Home Assistant entities, then upload with `../scripts/upload_haven_config.sh` (or import in `haven-manager`).
