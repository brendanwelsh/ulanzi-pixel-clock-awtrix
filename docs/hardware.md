# Hardware — Ulanzi TC001 Smart Pixel Clock

## At a glance
| | |
|---|---|
| Display | 8×32 RGB LED matrix — **256 WS2812B pixels** |
| MCU | **ESP32** (Wi-Fi used by AWTRIX; BT present but unused) |
| Onboard sensors | **temperature + humidity**, **ambient light** (LDR → auto-brightness) |
| Inputs | **3 buttons** (left / select / right) |
| Audio | buzzer / small speaker (beeps + melodies via firmware) |
| Battery | **4400 mAh** (~5 h portable); designed to stay powered over USB-C |
| Power / flashing | USB-C |
| Dimensions | 200.6 × 70.3 × 31.9 mm |
| Price | ~$45.99 |

## Why it's so hackable
It's a **stock ESP32 + WS2812B matrix** with a couple of I²C sensors — nothing exotic — which is exactly
why open firmware (AWTRIX, ESPHome) runs on it so cleanly. You flash over USB-C from a browser; no
soldering, no toolchain.

## Things worth knowing
- **The temperature reads a few degrees high** — the sensor sits near the warm ESP32. Every firmware
  exposes a **temperature offset** to correct it; set it once.
- **Auto-brightness** comes from the light sensor; you can override brightness via the API.
- Stock firmware ships with time/weather, a **Pomodoro** timer, **stopwatch**, **scoreboard**, and live
  **social follower counts** (YouTube/TikTok/Instagram) — most people reflash to AWTRIX anyway.
- "**TC001**" is the model number; Ulanzi sells it as the "Pixel / Smart Pixel Clock."
- AWTRIX 3 is **ESP32-only** — the TC001 qualifies; so do many DIY matrix builds (see
  [community.md](community.md)).
