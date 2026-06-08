# ulanzi-pixel-clock-awtrix

> Everything to turn the **Ulanzi TC001 "Smart Pixel Clock"** into a hackable smart-home display with
> **AWTRIX** firmware — hardware, the firmware options (stock · AWTRIX Light · AWTRIX 3 · ESPHome), the
> MQTT/HTTP API, Home Assistant integrations, and a curated pile of community projects, tools, and
> favorites. A guide + awesome-list. Not affiliated with Ulanzi or AWTRIX.

## What it is
The Ulanzi TC001 is a ~$46 **8×32 RGB LED matrix clock** (256 individually-addressable pixels) built on
an **ESP32**, with onboard temperature/humidity + light sensors, three buttons, a buzzer, and a
4400 mAh battery. Out of the box it shows time/weather — but its real value is **open firmware** that
turns it into a programmable pixel display driven by your smart home.

## TL;DR — the path most people take
1. Get a **TC001** (~$46).
2. Flash **AWTRIX 3** with the browser **web flasher** (plug in over USB-C, click flash — no toolchain).
3. It boots to a rotating loop: time · date · temperature · humidity.
4. Drive it from **Home Assistant** (auto-discovered) or anything via **MQTT/HTTP** — push "custom apps"
   (weather, stocks, transit, Spotify, sensor values…) as pixel pages, plus interrupt notifications.

## Firmware at a glance
| | What | Use it if |
|---|---|---|
| **Stock** | Ulanzi's firmware + phone app | you want plug-and-play, no tinkering |
| **AWTRIX Light** | original community firmware (Blueforcer) | legacy setups — **superseded by AWTRIX 3** |
| **AWTRIX 3** | current community firmware (Blueforcer), ESP32-only | **recommended** — MQTT/HTTP API, HA discovery |
| **ESPHome** | roll-your-own YAML firmware | you already live in ESPHome |

> "AWTRIX **Lite**" = **AWTRIX Light**, the predecessor to AWTRIX 3. Its standalone docs site is offline
> now — **AWTRIX 3 is the maintained path** and what this repo recommends.

## Contents
- **[docs/hardware.md](docs/hardware.md)** — TC001 specs (matrix, ESP32, sensors, battery, buttons)
- **[docs/firmware.md](docs/firmware.md)** — stock vs AWTRIX Light vs AWTRIX 3 vs ESPHome + flashing
- **[docs/api.md](docs/api.md)** — the MQTT + HTTP API, custom apps, notifications, icons
- **[docs/integrations.md](docs/integrations.md)** — Home Assistant, Node-RED, IOBroker, Python
- **[docs/community.md](docs/community.md)** — custom apps, tools, icon galleries, blueprints, 3D cases, favs
- **[docs/resources.md](docs/resources.md)** — every official doc, repo, Discord, and guide in one place

## Key links
- 🕹️ **AWTRIX 3** — firmware + docs: https://github.com/Blueforcer/awtrix3 · https://blueforcer.github.io/awtrix3/
- 🪶 **AWTRIX Light** (predecessor / "Lite"): https://github.com/Blueforcer/awtrix-light
- 🛒 **TC001 product page:** https://www.ulanzi.com/products/ulanzi-pixel-smart-clock-2882
- 💬 **AWTRIX Discord** (5000+): https://discord.gg/cyBCpdx
- 🔌 **Flows / automations hub:** https://flows.blueforcer.de/

## Disclaimer
Community reference; not affiliated with Ulanzi or the AWTRIX project. Flashing custom firmware is at
your own risk. The official docs (linked) are the source of truth — verify before relying on anything here.
