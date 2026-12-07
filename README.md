# Project X UI

Pure front-end UI prototype for **Project X** — featuring **5 distinct Hallmark zero-scroll Founder Cockpit directions** (`V1`–`V5`), an interactive **Version Comparison Lab** ([`cockpit_versions.html`](cockpit_versions.html)), and the baseline full multi-view prototype ([`project_x_cockpit.html`](project_x_cockpit.html)).

## 5 Cockpit Explorations

- **Chooser Gallery:** [`cockpit_versions.html`](cockpit_versions.html) (side-by-side descriptions + live interactive switcher)
- **Goal & Prime Directive:** [`cockpit-goal.html`](cockpit-goal.html) — 2026 annual business goal horizon (`$1.2M ARR` pacing & quarterly milestones) paired with an interactive **Prime Directive** rule engine featuring live collision detection against earlier enforced directives
- **V1 · Spatial LiDAR HUD:** [`cockpit-v1-lidar.html`](cockpit-v1-lidar.html) — Steel-blue cockpit with live draggable 3D point-cloud topology, emerald radar sweep, 17-department grid, and corner ticks
- **V2 · Zero-Radius Flight Deck:** [`cockpit-v2-orbital.html`](cockpit-v2-orbital.html) — Warm obsidian 0px-radius avionics grid, UTC/Goa chronometer, horizontal flight envelope trace, and two-stage arming toggles
- **V3 · Daylight Instrument Deck:** [`cockpit-v3-daylight.html`](cockpit-v3-daylight.html) — Stone-aluminum industrial instrument deck pairing obsidian pill tray, live analog dial clock, vector stem histogram, and 360 Morpheus compass
- **V4 · Blueprint Schematic:** [`cockpit-v4-lumen.html`](cockpit-v4-lumen.html) — Twilight violet-black workbench mixing Instrument Serif typography with animated brass CAD circuit routing
- **V5 · Phosphor Terminal:** [`cockpit-v5-terminal.html`](cockpit-v5-terminal.html) — Deep emerald CRT console featuring cursor-reactive ASCII glyph matrix, unified `+/-` diff ledger, and command macros

## Run Locally

Serve this directory with any static HTTP server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000/` (opens [`cockpit_versions.html`](cockpit_versions.html)).
