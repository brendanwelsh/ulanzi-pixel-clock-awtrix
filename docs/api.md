# The AWTRIX API (MQTT + HTTP)

AWTRIX 3 is **content-driven**: the clock doesn't run app logic itself — you push content to it over
**HTTP** or **MQTT**, and it renders it as pages in its rotating "App loop," plus one-off
notifications. That's why it pairs so well with Home Assistant / Node-RED / any script.

> This is a high-level map. The **authoritative reference is the official docs**:
> AWTRIX 3 → https://blueforcer.github.io/awtrix3/ (AWTRIX Light's docs site is offline; AWTRIX 3 supersedes it).
> Concrete files: **[docs/api.md](https://github.com/Blueforcer/awtrix3/blob/main/docs/api.md)** ·
> **[docs/apps.md](https://github.com/Blueforcer/awtrix3/blob/main/docs/apps.md)** · auto-docs at
> **[DeepWiki](https://deepwiki.com/Blueforcer/awtrix3)**.

## Two channels, same JSON
- **HTTP** — POST JSON to `http://<clock-ip>/api/...` (e.g. `/api/custom`, `/api/notify`, `/api/settings`).
  Example: `curl -X POST -d '{"text":"21°C","icon":"2422"}' http://<ip>/api/custom?name=weather`
- **MQTT** — publish JSON to `awtrix_<id>/custom/<appname>`, `awtrix_<id>/notify`, etc. The clock also
  **publishes its state back** (battery, lux, temperature, humidity, button presses) on `awtrix_<id>/stats/...`.

## Core concepts
- **Custom Apps** — a named page you own (e.g. `weather`, `stocks`). Send something like
  `{ "text": "21°C", "icon": "2422", "color": "#00FF00" }` and it joins the loop; send again to update;
  send an empty payload to remove it.
- **Notifications** — interrupt the loop *right now* (alerts, doorbell, timers) with text/icon/sound.
- **Settings** — brightness, app rotation/cycle time, colors, transitions, time format, and the
  **temperature offset** — all over the API.
- **Icons** — 8×8 icons & animations referenced **by ID from the LaMetric Icon Gallery**
  (https://developer.lametric.com/icons), the de-facto icon source for AWTRIX. You can also upload your own.
- **Drawing & effects** — draw text/primitives/progress bars, and trigger built-in effects/moods.
- **Indicators, buzzer & buttons** — the corner indicator LEDs, melodies via the buzzer, and the three
  buttons (which publish **button events over MQTT** so you can use the clock as a controller, too).

For exact endpoints, JSON fields, and payload examples, follow the official docs above — they're thorough
and versioned with the firmware.
