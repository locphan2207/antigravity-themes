# Antigravity Themes

A multi-theme plugin repository for **Google Antigravity App (`v2.42.0+`)** and **Antigravity CLI (`v1.6.1+`)**.

## Included Themes

| Theme | Mode | Description | App Config | CLI Config |
| --- | --- | --- | --- | --- |
| **Village Ice Rink** | Dark | Vintage TV Frame Christmas aesthetic with an ornate baroque antique gold frame, deep winter spruce-teal sky, warm candlelit windows, frosted ice-rink blues, and painterly oil-on-canvas wallpapers. | [`themes/christmas-village-ice-rink.json`](themes/christmas-village-ice-rink.json) | [`cli-themes/christmas-village-ice-rink.json`](cli-themes/christmas-village-ice-rink.json) |

## Repository Structure

All themes share one root `plugin.json` so installing this repo once gives you every theme in the collection, while each theme keeps its own assets isolated under `assets/<theme-id>/`:

```text
antigravity-themes/
├── plugin.json                        # Root Antigravity plugin manifest
├── README.md
├── themes/                            # Antigravity App UI themes (one JSON per theme)
│   └── <theme-id>.json
├── assets/                            # Shared icon + per-theme wallpaper folders
│   ├── logo.svg
│   └── <theme-id>/
│       ├── home.jpg                   # Home wallpaper (.jpg, .webp, .png, or .svg)
│       ├── chat.jpg                   # Chat wallpaper (calm center reading area)
│       └── column.svg                 # Optional reading-column contrast veil
└── cli-themes/                        # Matching Antigravity CLI native JSON schemes
    └── <theme-id>.json
```

## Installation

### Antigravity App (`v2.42.0+`)

Install the full theme pack in one command:

```bash
agy plugin install https://github.com/locphan2207/antigravity-themes
```

Then open **Plugins > Installed > Custom Theme Collection** and click **Apply** on any theme card (or switch anytime under **Settings > Appearance > Preset**).

### Antigravity CLI (`v1.6.1+`)

Import any theme directly from GitHub inside Antigravity CLI:

```text
/theme import https://github.com/locphan2207/antigravity-themes/blob/main/cli-themes/christmas-village-ice-rink.json
```

## Adding Future Themes

1. Add a new App theme definition at `themes/<new-theme-id>.json` (referencing wallpapers under `assets/<new-theme-id>/...`).
2. Place that theme's wallpapers inside `assets/<new-theme-id>/`.
3. *(Optional)* Add a matching CLI scheme at `cli-themes/<new-theme-id>.json`.
4. Bump `version` in `plugin.json`, validate locally with `agy plugin validate --strict .`, and push to `main`.
