# Firmware options

The TC001 is an ESP32, so several firmwares run on it. Quick decision guide below; flashing details for
the popular path (AWTRIX 3) at the bottom.

## 1. Stock (Ulanzi) — plug-and-play
Ulanzi's own firmware + the "Smart Pixel Clock" phone app. Time/weather, Pomodoro, stopwatch,
scoreboard, social follower counts, custom icons. No smart-home API. Fine if you just want a clock —
and you can always flash back to it.

## 2. AWTRIX Light — the original community firmware (predecessor)
By **Blueforcer**. The firmware that made the TC001 famous with the smart-home crowd. It's **superseded
by AWTRIX 3** — prefer AWTRIX 3 for new setups — but AWTRIX Light is still out there and documented.
- Repo (docs live in the README / wiki): https://github.com/Blueforcer/awtrix-light
- Heads-up: AWTRIX Light's old standalone docs site is **offline** — it's been superseded by AWTRIX 3, so
  use the AWTRIX 3 docs as your reference even if you stay on Light.

## 3. AWTRIX 3 — the current community firmware (recommended)
By **Blueforcer**. **ESP32-only.** Boots to a rotating "App loop" (time · date · temperature · humidity)
and is driven by a **powerful MQTT + HTTP API**. Auto-discovered by Home Assistant; also works with
IOBroker, FHEM, Node-RED, and anything that can POST JSON / publish MQTT.
- Repo: https://github.com/Blueforcer/awtrix3
- Docs: https://blueforcer.github.io/awtrix3/
- Discord (5000+): https://discord.gg/cyBCpdx

### Flashing AWTRIX 3 (the easy path)
1. Plug the TC001 into your computer via **USB-C**.
2. Open the **web flasher** (linked from the AWTRIX 3 docs) in **Chrome or Edge**, select the device,
   and click flash — it writes the firmware straight from the browser.
3. The clock reboots into a Wi-Fi **setup portal**; join its hotspot and enter your Wi-Fi credentials.
4. Note its IP (or let Home Assistant auto-discover it) and start sending apps/notifications — see
   [api.md](api.md).

> Tip: it's a one-click flash either way, but if you might want to return to stock later, note your
> current firmware version first.

## 4. ESPHome — roll your own
If you already live in **ESPHome**, community YAML configs drive the matrix + sensors directly for
maximum control (at the cost of building the display logic yourself). Pointers in [community.md](community.md).
