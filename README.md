# Berlin Uhr 2 (v5.6)

A **Berry Script** application for 32 × 8 RGB LED matrix displays (such as Ulanzi TC001 / ESP32 Berry matrix firmwares) combining a **live weather-reactive Minecraft Creeper** with a **Berlin Uhr (Set Theory Clock)**, automatic **astronomical sunrise/sunset dimming**, **configurable temperature thresholds**, and **3-button hardware controls**.

<img width="3200" height="800" alt="awtrix-20261223143620" src="https://github.com/user-attachments/assets/d837f0f5-1d94-4602-a3f6-47f82349b69d" />


---

## Features

* **Weather-Reactive 8×8 Creeper:** Dynamically shifts skin and shadow palettes across 6 configurable outdoor temperature tiers fetched from the [Open-Meteo Forecast API](https://open-meteo.com).
* **Shuffled Berlin Uhr (Set Theory Clock):** Randomizes active block positions across all four time rows at the start of every minute using a Fisher–Yates shuffle, while preserving left-to-right quarter-hour red markers.
* **Configurable Temperature Cutoffs:** Customize all 5 threshold temperatures (`t_violet`, `t_ice`, `t_blue`, `t_green`, `t_orange`) directly in the web UI without modifying code.
* **Astronomical Night Dimming:** Uses Open-Meteo's solar `is_day` flag alongside local `sunrise` and `sunset` timestamps (`timezone=auto`) to dim the display automatically after sunset.
* **3-Button On-Device Controls + Chord Combo:** Preview temperature color tiers, switch brightness/auto-dimming modes, inspect live temperature, sunrise, sunset, and battery percentage (`sensor.battery()`), or toggle the blinking seconds mouth with **Left + Right**.
* **Persistent Flash Caching & Watchdog:** Caches temperature, solar state, sun times, and seconds-blink preference in non-volatile `store` memory, with a 30-second HTTP timeout watchdog and 15-second error retry loop.

---

## 1. Display Layout (`32 × 8` LED Matrix)

The matrix is split into an **8×8 Creeper sprite** on the left (`x = 0..7`) and the **4-row Berlin Uhr** on the right (`x = 9..31`), separated by a 1-pixel blank column (`x = 8`).

    x: 0 1 2 3 4 5 6 7 | 8 | 9 10 11 12 13 | 14 | 15 16 17 18 19 | 20 | 21 22 23 24 25 | 26 | 27 28 29 30 31
    y0 [G G G G G G G G] .   .  .  .  .  .    .    .  .  .  .  .    .    .  .  .  .  .    .    .  .  .  .  .
    y1 [G D D G G D D G] .  [R  R  R  R  R]   .   [R  R  R  R  R]   .   [K  K  K  K  K]   .   [K  K  K  K  K]   <- 5-Hour Blocks (2 x 5h = 10h)
    y2 [G B B G G B B G] .   .  .  .  .  .    .    .  .  .  .  .    .    .  .  .  .  .    .    .  .  .  .  .
    y3 [G B B D D B B G] .  [O  O  O  O  O]   .   [K  K  K  K  K]   .   [O  O  O  O  O]   .   [K  K  K  K  K]   <- 1-Hour Blocks (2 x 1h = 2h)
    y4 [G G D Y Y D G G] .   .  .  .  .  .    .    .  .  .  .  .    .    .  .  .  .  .    .    .  .  .  .  .
    y5 [G G Y Y Y Y G G] .   . [Y] . [Y] .   [R]   . [Y] . [K] .   [Y]   . [R] . [K] .   [K]   . [K] . [K] .   <- 5-Min LEDs (6 lit = 30m)
    y6 [G G Y G G Y G G] .   .  .  .  .  .    .    .  .  .  .  .    .    .  .  .  .  .    .    .  .  .  .  .
    y7 [G G G G G G G G] .  [J  J  J  J  J]   .   [K  K  K  K  K]   .   [J  J  J  J  J]   .   [J  J  J  J  J]   <- 1-Min Blocks (3 x 1m = 3m)

**Pixel Legend (Example showing `12:33`):**
* `G` — Creeper primary skin color (`skin_col`)
* `D` — Creeper shadow/detail color (`shadow_col`)
* `B` — Creeper eyes (`0x000000`)
* `Y` — Yellow (`0xFFCC11`, seconds mouth pulse & standard 5-minute LEDs)
* `R` — Red (`0xFF2211`, 5-hour blocks & quarter-hour 5-minute LEDs)
* `O` — Orange-Red (`0xFF441A`, 1-hour blocks)
* `J` — Yellow-Red / RAL 2000 (`0xFF5500`, 1-minute blocks)
* `K` — Unlit background block (`0x282828`)

---

## 2. Reading the Clock

1. **Seconds Indicator (Creeper Mouth):** When enabled (`SEC1`), toggles yellow (`0xFFCC11`) on even seconds (`sc % 2 == 0`) and black (`0x000000`) on odd seconds. When disabled (`SEC0`), remains steady black (`0x000000`).
2. **Shuffled Time Rows:** Every time `minute()` increments, the active positions in each row are randomly shuffled. Read the time by counting the **total number of lit segments** per row:
   * **Row `y1` (`5h` blocks):** 4 × 5-pixel red segments (`5 hours` each).
   * **Row `y3` (`1h` blocks):** 4 × 5-pixel orange-red segments (`1 hour` each).
   * **Row `y5` (`5m` LEDs):** 11 single-pixel LEDs (`5 minutes` each) at even columns `x = 10, 12, ..., 30`. Scanning **left-to-right across lit LEDs only**, every **3rd, 6th, and 9th lit LED** is colored **red (`0xFF2211`)** to indicate 15, 30, and 45 minutes; all other lit LEDs are **yellow (`0xFFCC11`)**.
   * **Row `y7` (`1m` blocks):** 4 × 5-pixel yellow-red segments (`1 minute` each).
3. **API Error Indicator:** Pixel `(0, 0)` in the top-left corner of the Creeper turns dim red (`0x660000`) if the last Open-Meteo HTTP request failed or returned invalid JSON, and clears automatically once a valid reading succeeds.

---

## 3. Temperature Color Palettes

Each color tier is bounded by the 5 configurable cutoff parameters (`t_violet` < `t_ice` < `t_blue` < `t_green` < `t_orange`):

| Condition | Default Range | Tier Name | Skin Hex (`skin_col`) | Shadow Hex (`shadow_col`) |
| :--- | :--- | :--- | :--- | :--- |
| `deg < t_violet` | `< -5.0°C` | Deep Freeze Violet | `0x9933FF` | `0x3A0D66` |
| `deg < t_ice` | `-5.0°C` to `-0.1°C` | Frost White / Ice | `0xC8F4FF` | `0x3A6B88` |
| `deg < t_blue` | `0.0°C` to `9.9°C` | Deep Cobalt Blue | `0x2844FF` | `0x0B1566` |
| `deg < t_green` | `10.0°C` to `17.9°C` | Mild Creeper Green | `0x22CC44` | `0x0B5E22` |
| `deg < t_orange` | `18.0°C` to `24.9°C` | Warm Amber Orange | `0xFF9911` | `0x663300` |
| `deg >= t_orange` | `≥ 25.0°C` | Hot Crimson Red | `0xFF2211` | `0x660805` |
| `deg == nil` | No Data | Default Green | `0x22CC44` | `0x0B5E22` |

---

## 4. Physical Button Controls

Pressing any button temporarily hides the Berlin Uhr bars on the right (`x = 9..31`) to display a status readout before returning to the clock:

    [Creeper] |   < 0          <-- Left Button: Color Preset Preview (5s)
    [Creeper] |   AUTO         <-- Middle Button: Dimming Mode (5s)
    [Creeper] |    85%         <-- Right Button: Live Temp / Sun / Battery (5s, +1px right)
    [Creeper] |   SEC1         <-- Left + Right Combo: Toggle Seconds Blink (3s)

* **Left Button — Color Preset Preview (5s):**
  Cycles through all 6 dynamic threshold ranges (e.g., `<-5` → `<0` → `<10` → `<18` → `<25` → `25+`) and **`LIVE`** (`999`). Selected test presets persist in `store("test_temp")` until cycled back to `LIVE`.
* **Middle Button — Brightness & Night Dimming (5s):**
  Cycles through **`AUTO`** → **`100%`** → **`75%`** → **`50%`** → **`25%`** → **`10%`**.
* **Right Button — Live Telemetry Cycle (5s, shifted +1px right):**
  Cycles through:
  1. **Live Outdoor Temperature** (rounded to nearest integer, e.g., `-2C` in `skin_col`)
  2. **Local Sunrise** (`HH:MM` in dawn gold `0xFFCC11`)
  3. **Local Sunset** (`HH:MM` in dusk orange `0xFF5511`)
  4. **Battery State** (`sensor.battery()` formatted as `0–100%`, color-coded green `≥ 50%`, amber `20–49%`, red `< 20%`)
* **Left + Right Buttons Together (within 1s) — Seconds Blink Toggle (3s):**
  Toggles the Creeper's blinking yellow seconds mouth on (**`SEC1`**) or off (**`SEC0`**) and persists the setting in `store("sec_blink")`.

---

## 5. Configuration Parameters (`# @config`)

| Key | UI Label | Type | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `lat` | `Latitude` | `text` | `"51.79"` | Decimal latitude for Open-Meteo weather & solar calculations. |
| `lon` | `Longitude` | `text` | `"11.14"` | Decimal longitude for Open-Meteo weather & solar calculations. |
| `night_pct` | `Auto Night Brightness %` | `number` | `25` | Target brightness (`5–100%`) applied when `AUTO` dimming is active and `is_day == 0`. |
| `t_violet` | `Cutoff 1: Violet below (C)` | `number` | `-5` | Upper temperature bound (`°C`) for Deep Freeze Violet. |
| `t_ice` | `Cutoff 2: Ice below (C)` | `number` | `0` | Upper temperature bound (`°C`) for Frost White / Ice. |
| `t_blue` | `Cutoff 3: Blue below (C)` | `number` | `10` | Upper temperature bound (`°C`) for Deep Cobalt Blue. |
| `t_green` | `Cutoff 4: Green below (C)` | `number` | `18` | Upper temperature bound (`°C`) for Mild Creeper Green. |
| `t_orange` | `Cutoff 5: Orange below (C)` | `number` | `25` | Upper temperature bound (`°C`) for Warm Amber Orange (`>=` triggers Hot Red). |
| `test_temp` | `Test Temp C (999 = live)` | `number` | `999` | Set to `999` for live API temperatures, or any integer in `°C` to lock a palette tier. |

---

## 6. Technical Architecture & Internals

### Open-Meteo API Integration
* **Endpoint:**
  ```text
  https://open-meteo.com{lat}&longitude={lon}&current=temperature_2m,is_day&daily=sunrise,sunset&timezone=auto&forecast_days=1
  ```
* **Polling & Retry Strategy:**
  * Normal refresh interval: **900 seconds** (`15 minutes`) driven by the 1 Hz `loop()` tick counter (`wait_sec`).
  * Error/timeout retry interval: **15 seconds** whenever HTTP status `>= 400`, JSON parsing fails, or `busy_sec >= 30` (HTTP request watchdog).
* **Persistent Storage Keys (`store`):**
  * `cached_c`: Last valid `temperature_2m` reading.
  * `cached_night`: `1` if `current.is_day == 0`, else `0`.
  * `cached_sr` / `cached_ss`: Extracted `HH:MM` sunrise and sunset strings from ISO-8601 `daily.sunrise[0]` and `daily.sunset[0]`.
  * `sec_blink`: `1` if seconds mouth blinking is enabled, else `0`.

### Rendering, PRNG & Hardware Hooks
* **32-bit LCG PRNG (`next_rand`):** Uses parameters `a = 1103515245`, `c = 12345`, masked to `0x7FFFFFFF` and seeded with `(hr * 3600) + (mn * 60) + sc + 9973` once per minute to perform an in-place **Fisher–Yates shuffle** on `order_h5`, `order_h1`, `order_m5`, and `order_m1`.
* **Per-Channel RGB Dimming (`dim(col)`):** Scales 24-bit RGB hex colors (`0xRRGGBB`) linearly in integer math:
  ```berry
  var r = ((col >> 16) & 0xFF) * pct / 100
  var g = ((col >> 8) & 0xFF) * pct / 100
  var b = (col & 0xFF) * pct / 100
  return (r << 16) | (g << 8) | b
  ```
* **Hardware Telemetry & Button Compatibility:**
  * Queries battery state via `sensor.battery()` (clamped to `0–100%`).
  * Exposes `button(id)`, `on_button(id)`, and `on_press(id)` entry points, normalizing both string identifiers (`"left"`, `"right"`) and 0- or 1-indexed numeric button IDs, with a 1-second `combo_sec` window to detect simultaneous `Left + Right` presses.
