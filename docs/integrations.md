# Integrations

## Home Assistant (the most popular path)
AWTRIX 3 advertises itself via **Home Assistant discovery** (over MQTT), so a freshly-flashed clock often
appears automatically. For richer control, add a community integration:

- **MiguelAngelLV/ha-awtrix** — HA custom component to control AWTRIX devices —
  https://github.com/MiguelAngelLV/ha-awtrix
- **10der/homeassistant-custom_components-awtrix** — HASS AWTRIX component —
  https://github.com/10der/homeassistant-custom_components-awtrix
- **10der/new-awtrix3-hass-integration** — newer AWTRIX 3 integration (without MQTT) —
  https://github.com/10der/new-awtrix3-hass-integration
- Or install via **HACS** (search "AWTRIX 3"), then configure in the UI.

> Nice property: with AWTRIX, **apps + data live locally on the ESP32**, so if your internet drops the
> clock keeps showing time, cached weather, and local HA sensor values.

### Blueprints (no-code custom apps)
- **AWTRIX 3 – "Blueprint for creating simple apps for dummies"** (HA Blueprints Exchange) — build custom
  apps with zero YAML — https://community.home-assistant.io/t/awtrix-3-blueprint-for-creating-simple-apps-for-dummies/726235
- **smarthomejunkie/Ulanzi-Awtrix-BluePrints** — a manual + Blueprint set —
  https://github.com/smarthomejunkie/Ulanzi-Awtrix-BluePrints

### Step-by-step guides
- **Matt Zaske** — "Configuring/Using AWTRIX 3 on the Ulanzi TC001 through Home Assistant" —
  https://mattzaskeonline.info/blog/2025-07/configuringusing-awtrix-3-ulanzi-tc001-through-home-assistant
- **Ulanzi** — official "AWTRIX 3 + Home Assistant" setup guide —
  https://www.ulanzi.de/en-it/blogs/news-en/awtrix-3-tc001-home-assistant-einrichten-anleitung
- **HA community** — "First steps with the Ulanzi/Awtrix device (without Blueprints)" —
  https://community.home-assistant.io/t/first-steps-with-the-ulanzi-awtrix-device-without-blueprints/868701

## Other platforms
AWTRIX speaks plain **MQTT/HTTP**, so it works with **IOBroker, FHEM, Node-RED**, and anything that can
POST JSON or publish MQTT. AppDaemon users have shared ready-made app packs (see [community.md](community.md)).

- **Node-RED:** the **[node-red-contrib-awtrix3](https://flows.nodered.org/node/node-red-contrib-awtrix3)**
  node, plus ready-made flows for **[EVCC](https://github.com/larknafets/evcc-awtrix-node-red-flow)**
  (solar / EV charging) and **[TeslaMate](https://github.com/larknafets/teslamate-awtrix-node-red-flow)**.
- **Domoticz:** a Python plugin — **[galadril/Domoticz-AWTRIX3-Plugin](https://github.com/galadril/Domoticz-AWTRIX3-Plugin)**.
- **openHAB:** an MQTT AWTRIX binding (`mqtt.awtrixlight`) in the add-on store.
- **Browse them all:** the **[`awtrix3` GitHub topic](https://github.com/topics/awtrix3)** and the
  **[AWTRIX org](https://github.com/orgs/awtrix/repositories)**.

## DIY / build-your-own
- **adilinden-oss/awtrix3-diy** — AWTRIX 3 fork tuned for **self-built** matrix clocks —
  https://github.com/adilinden-oss/awtrix3-diy
