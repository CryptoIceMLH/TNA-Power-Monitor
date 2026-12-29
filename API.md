# TNA Power Monitor — HTTP API Reference

**Firmware:** v1.0.0 · **Updated:** 2026-12-29 · **Applies to:** TNA Power Monitor, ESP32-P4 edition (Waveshare ESP32-P4-WIFI6-Touch-LCD-3.5)

This is the REST/JSON API of the TNA Power Monitor. Use it to build dashboards, home automation and fleet tools that read the monitor or control it.

> **Same format as TNA-OS.** The layout, paths, field names, units and error shapes follow the
> [TNA-OS API reference](../../TNA-OS/tools/API.md). Where TNA-OS has a matching field (`power`,
> `powerState`, the `hp*` HP-PSU block, the network fields, `PATCH /api/system`, `/api/history/*`,
> `/api/power/*`, Find Me, `/api/system/ota`, sounds), the monitor uses the same name, unit and meaning. A client written for
> TNA-OS can read the monitor's power data without changes. Fields that are the monitor's own,
> such as tariff, cost and warnings, use the same camelCase style.

**The RP2350 edition has no radio, so it has no API.** Everything below applies to the ESP32-P4 edition only.

- **Base URL:** `http://<monitor-ip>` or `http://<hostname>.local` (default `http://tna-monitor.local`), port **80**.
- **Setup hotspot:** `http://192.168.4.1`, while the monitor runs its **TNA-Monitor** hotspot.
- **Content type:** `application/json`, for request bodies and responses.
- **Running version:** `version` in `GET /api/system/info`.
- **Web UI:** the same server serves the dashboard at `/`.

---

## 0. Security model

The API needs no login or token, the same as TNA-OS. Anyone who can reach the monitor on the network can read every reading and change every setting. They can also turn the PSU rail on or off, restart the monitor, and change or forget its WiFi.

Treat these endpoints with care in your own tools:
- `POST /api/power/off` cuts the rail. Everything powered from the PSU loses power.
- `POST /api/wifi/forget` drops the monitor off your network and back into its setup hotspot.

The API never returns the WiFi password (`wifiPass` is always `""`) and never writes it to the log. A settings change logs only the field names, never their values.

There is no HTTPS. Keep the monitor on a trusted LAN.

---

## 1. Getting started

```bash
# Read everything (the main endpoint)
curl http://tna-monitor.local/api/system/info

# Change a setting
curl -X PATCH http://tna-monitor.local/api/system \
  -H "Content-Type: application/json" \
  -d '{"screenBrightness": 80, "priceNormal": 0.245}'
```

```python
import requests
BASE = "http://tna-monitor.local"

s = requests.get(f"{BASE}/api/system/info").json()
print(f"AC {s['power']} W  DC {s['powerOut']} W  {s['efficiencyPct']}%  {s['statusText']}")
```

### 1.1 Authentication
None. See §0.

### 1.2 CORS
CORS is fully open. Every JSON response carries `Access-Control-Allow-Origin: *`. `OPTIONS` preflight returns `204 No Content` with `Access-Control-Allow-Methods: GET,POST,PATCH,OPTIONS` and `Access-Control-Allow-Headers: *`.

### 1.3 Status codes and errors
- **Success:** the requested data, or `{"ok": true}` for a write.
- **Failure:** `{"ok": false, "err": "<reason>"}`, with status `400` (bad input), `409` (not possible now, e.g. no PSU), `413` (body over 1 KB) or `500`.
- **Unknown `/api/*` path:** `404` with `{"ok": false, "error": "unknown endpoint", "path": "…"}`, as on TNA-OS.
- **Any other unknown page:** while the setup hotspot is up, it redirects to the setup page (captive portal). Otherwise it returns `404`.

A write is fire-and-forget. Read `GET /api/system/info` again to confirm the change.

### 1.4 Polling rate
The monitor reads the PSUs about twice a second. Polling every **1–5 s** is enough; the web UI polls every 2 s.

### 1.5 Units

| Quantity | On the wire |
|---|---|
| Power | **Watts** |
| `voltage` (top level, DC out) | **millivolts**, integer, as TNA-OS |
| `hpVin`, `hpVout` | **Volts** |
| Current | **Amps** |
| Temperature | **°C**, always. The `tempUnit` setting changes only the screen and the web page. |
| Energy | `hpEnergyWs` in **watt-seconds**, as TNA-OS; `kwh` in **kWh** |
| Time of day | `"HH:MM"`, 24-hour |
| Prices | currency units per kWh, e.g. `0.245` |

**Missing readings.** The `hp*` fields read `-1`, as TNA-OS's do; `hpFanRpm` and `hpUptimeS` read `0`. Every other number reads `null` when there is no reading (rail off, no PSU, or no price set).

### Quick reference

| Method | Path | Purpose | § |
|---|---|---|---|
| GET | `/api/system/info` | Full live state: everything the screen shows, every setting, network | 2.1 |
| GET | `/api/system/logs` | Last 100 lines of the saved log | 2.2 |
| GET | `/api/system/logs/download` | The whole saved log, as text | 2.2 |
| GET | `/api/history/len`, `/api/history/data` | Chart series | 2.3 |
| GET | `/api` | List of endpoints | 2.4 |
| PATCH | `/api/system` | Change settings | 3.1 |
| POST / GET | `/api/power/on` · `/api/power/off` · `/api/power/state` | Rail ON / OFF | 3.2 |
| POST | `/api/psu/hp/reset-peaks` | Reset peak, energy, cost and the chart | 3.3 |
| POST | `/api/history/clear` | Clear the chart only | 3.3 |
| GET | `/api/history/energy` | Saved hourly (31 days) or daily (1 year) energy and cost | 2.5 |
| GET | `/api/history/energy.csv` | The same, as a CSV file | 2.5 |
| POST | `/api/history/energy/clear` | Erase the saved hours and days | 2.5 |
| POST | `/api/system/restart` · `/reboot` | Restart the monitor | 3.4 |
| POST | `/api/system/logs/clear` | Erase the saved log | 3.4 |
| POST | `/api/system/locate` | Find Me | 3.5 |
| POST | `/api/wifi/configure` | Save WiFi, restart onto it | 3.6 |
| GET | `/api/wifi/scan` | Nearby networks | 3.6 |
| POST | `/api/wifi/forget` | Forget WiFi, restart into the setup hotspot | 3.6 |
| POST / GET | `/api/system/ota` | Install a newer release from the TNA flasher; progress | 3.7 |
| POST | `/api/sound/test` · `/api/sound/silence` | Play a sound; quiet the alarms sounding now | 3.8 |

Not on the monitor, because it has no such hardware or feature: ASIC, board, pool, preset, thermal, ping, Ethernet and the TNA-OS stub endpoints. They return the `404` above.

---

## 2. Monitoring endpoints (read)

### 2.1 `GET /api/system/info`
The main snapshot. It holds everything the screen shows, every setting, and the network state.

#### Identity
```jsonc
"deviceModel": "TNA Power Monitor",
"minerModel": "TNA Power Monitor",       // alias, as TNA-OS
"edition": "esp32p4",
"board": "Waveshare ESP32-P4-WIFI6-Touch-LCD-3.5",
"chipRevision": 3.02,
"version": "1.0.0",
"hostname": "tna-monitor",
"hostip": "192.168.1.50",                // the setup hotspot's 192.168.4.1 while in AP mode
"macAddr": "30:ED:A0:12:34:56",
"uptimeSeconds": 3605,
"systemUptimeSecs": 3605,                // the same; the monitor has one uptime
"lastResetReason": "PowerOn",            // PowerOn | Restart | Crash | Watchdog | Brownout | ResetPin | Other
"freeHeap": 30512000, "minFreeHeap": 30100000, "freeInternal": 210000   // bytes
```

#### Power: the totals across the live PSUs
```jsonc
"power": 412.6,          // W, AC in. null while the rail is off.
"powerOut": 371.2,       // W, DC out. null while the rail is off.
"powerMeasured": true,   // always: read from the PSU's own meters
"minPower": 0,
"maxPower": 2400,        // W, the load limit (= outputLimitW)
"voltage": 12210,        // mV, DC out. 0 while the rail is off.
"current": 30.4,         // A, DC out
"temp": 41.0,            // °C, the hottest PSU's internal sensor (the screen's big temperature)

"psuModel": "HP-PIC",    // "" when no PSU answers
"psuKind": "hp_pic",
"psuProbe": "",
"psuEnabled": true,      // the rail EN line is asserted
"psuBypass": false,
"powerState": "running", // "running" (rail live) | "idle"
"autoPowerOn": true,     // read-only: the rail comes back at power-up as it was last left
"powerError": ""         // "" or why the last rail command failed, e.g.
                         //   "no response from the PSU - check the EN wiring"
```

**HP PSU block** (TNA-OS's names; totals when two PSUs are live, volts averaged):
```jsonc
"hpVin": 241.3,  "hpIin": 1.75,  "hpPin": 412.6,     // AC in: V, A, W
"hpVout": 12.21, "hpIout": 30.4, "hpPout": 371.2,    // DC out: V, A, W
"hpTemp1": 27.0,                                     // °C intake
"hpTemp2": 41.0,                                     // °C internal
"hpFanRpm": 5280,
"hpFlags": 0,
"hpEnergyWs": 1.29e9,    // the PSU's own AC energy counter, W·s (since AC was applied)
"hpUptimeS": 15840,      // the PSU's own on-time counter, s
"hpStatus": "live",      // "live" | "standby" | "absent"
"hpModel": "498152-001"  // EEPROM identity
```

#### Load, efficiency and warnings: exactly what the screen shows
```jsonc
"demoMode": false,         // made-up readings (Settings > Demo data). Off after a restart.
"railControl": true,       // the EN line is wired, so the rail can be switched
"unitsPresent": 1, "unitsLive": 1,
"outputLimitW": 1200,      // W: live PSUs × outputLimitEachW
"outputLimitEachW": 1200,  // W per PSU, from psuWatts and mainsVolts (1200 W on 120 V → 900)
"loadPct": 30.9,           // % of outputLimitW (DC out)
"efficiencyPct": 90.0,     // % DC out / AC in
"statusText": "LIVE",      // the screen's status pill: LIVE | 2x LIVE | Standby | No PSU |
                           //   LOW AC | HOT | HIGH LOAD | UNEVEN
"warnings": {
  "any": false,
  "highLoad": false,       // DC out ≥ 90% of outputLimitW
  "highTemp": false,       // internal > 85 °C
  "lowAc": false,          // AC in < 100 V
  "uneven": false,         // two live PSUs' DC currents differ by > 20% of their average (above 10 A total)
  "unevenPsu": -1          // the busier PSU (0/1), or -1
},
"warnThresholds": { "loadPct": 90, "tempC": 85, "acVolts": 100, "unevenPct": 20, "unevenMinAmps": 10 }
```
When `warnings.any` is true, the screen turns amber, wakes if it is dark, and its status pill shows `statusText`.

#### Each PSU: `psus[]`
There are always **two entries**, like TNA-OS's `boards[]`: slot 0 is the PSU at `0x5F`, slot 1 the PSU at `0x5B` (pin 27 grounded). An empty slot reads `state: "empty"` and its values read `-1`.
```jsonc
{
  "id": 0,
  "address": "0x5F",
  "present": true,
  "calibrated": true,        // false: a model not fully benched; values are shown but some use borrowed figures
  "state": "live",           // "empty" | "standby" | "live"
  "hpVin": 241.3, "hpIin": 1.75, "hpPin": 412.6,
  "hpVout": 12.21, "hpIout": 30.4, "hpPout": 371.2,
  "hpTemp1": 27.0, "hpTemp2": 41.0, "hpFanRpm": 5280, "hpFlags": 0,
  "hpEnergyWs": 1.29e9, "hpUptimeS": 15840,
  "hpStatus": "live", "hpModel": "498152-001",
  "efficiencyPct": 90.0,
  "loadPct": 30.9,           // % of one PSU's limit
  "busier": false,           // this PSU is the one carrying more (warnings.uneven)
  "hot": false,              // this PSU is over 85 °C inside
  "raw": { "energy": 2554000000, "uptime": 31366, "wattsIn": 415, "iin": 512, "iout": 1759 }
                             // the PSU's raw register values, for checking calibration
}
```

#### History page
```jsonc
"peakWatts": 1003.0,     // W, highest DC output since the last reset
"kwh": 2.41,             // kWh AC (from the mains) since the last reset (worked out by the monitor)
"kwhOut": 2.20,          // kWh DC out over the same time
"statsSince": 1796555400,// Unix time of the last reset; 0 if the clock wasn't set then
"historyAvailable": true,// saved hours and days are kept (§2.5)
"costTotal": 0.59,       // cost of that energy, at the rate in force at the time; null with no price
"costPerDay": 2.43,      // what a day would cost at the present AC load, across both rates
"costPerMonth": 72.9,    // costPerDay × 30
"cheapRateNow": false,   // the clock is inside the cheap hours
"currency": "GBP"
```
Peak, energy and cost are kept across restarts and power cuts: saved every 10 minutes, and straight away on a reset or before a planned restart. Demo readings aren't counted.

#### Settings (all writable, §3.1)
```jsonc
"tempUnit": "C",                 // "C" | "F": screen and web page only; the API is always °C
"flipscreen": 1,                 // 0 | 1, as TNA-OS
"screenBrightness": 80,          // % 5–100
"autoscreenoff": 5,              // minutes: one of autoscreenoffOptions; 0 = never
"autoscreenoffOptions": [0, 1, 5, 15, 30],
"psuWatts": 1200,                // size of each PSU: 1200 | 1500
"mainsVolts": 240,               // 120 | 240 (the 1500 W is 240 V only)
"currencyOptions": ["GBP", "EUR", "USD", …],
"priceNormal": 0.245,            // per kWh; 0 = not set
"priceCheap": 0.075,
"cheapStart": "00:30",           // equal start and end = no cheap hours
"cheapEnd": "04:30",
"clock": "14:05",                // null until the time is known
"date": "2026-12-06",            // "" until the date is known (internet, or set by hand)
"timezone": "GMT0BST,M3.5.0/1,M10.5.0",   // POSIX TZ
"timeSynced": true,              // set from the internet (SNTP) since start-up
"hotspotEnabled": true           // raise the TNA-Monitor hotspot when not on WiFi
```

#### Network (TNA-OS's fields)
| Field | Type | Notes |
|---|---|---|
| `networkMode` | string | `"wifi"` \| `"ap"` \| `""` (offline). There is no Ethernet. |
| `ssid` | string | The saved WiFi network, also while it can't be reached |
| `wifiStatus` | string | `"connected"` \| `"connecting"` \| `"ap"` \| `""` |
| `wifiSignalPct` | int | 0–100. Use this rather than `wifiRSSI`. |
| `wifiRSSI` | int | dBm, or `0` when not connected |
| `wifiPass` | string | Always `""` |
| `wifiChipset` | string | `"ESP32-C6"`, the board's WiFi chip |
| `wifiFirmware` | string | The WiFi chip's ESP-Hosted firmware version, e.g. `"2.13.1"`. `"unknown"` if it couldn't be read |
| `apMode` | bool | `true` while running the setup hotspot |
| `apSsid` / `apIp` | string | `"TNA-Monitor"` / `"192.168.4.1"` in AP mode, else `""` |

#### Find Me and sounds
- `locateActive` (bool) and `locateSecondsLeft` (int). See §3.5.
- `soundAvailable` (bool): `true` when the monitor found its speaker.
- `sound` (object): the sound settings, as TNA-OS Canaan's. It has `enabled` (all alerts) and one bool per alert: `boot`, `psuLost`, `psuRestored`, `netLost`, `highLoad`, `hot`, `lowAc`, `uneven`, `fanStall`. All are on by default. See §3.8.

### 2.2 `GET /api/system/logs` and `GET /api/system/logs/download`
The saved log is a rolling 256 KB area of flash, about the last 20 minutes. Each line starts with `[seconds since boot]`, and each boot starts with a `===== BOOT =====` line.

`/api/system/logs` returns the last 100 lines, in the TNA-OS format:
```json
{ "logs": "[1234] psu: 0x5F live vin=241.3 ...\n..." }
```
`/api/system/logs/download` returns the whole log as `text/plain`, oldest first, as a download (`tna-monitor-log.txt`).

### 2.3 `GET /api/history/len` and `GET /api/history/data`
The monitor keeps these series in memory from start-up, so a chart is full when the page opens. A restart clears them. A reset (§3.3) doesn't touch them.

```json
{ "len": 120 }
```
`len` counts the samples in the 10-minute series.

`data` returns parallel arrays. The layout matches TNA-OS's, with `power_*` in place of `hashrate_*`:
```jsonc
{
  "power_1m":  [ … ],   // W AC in: the last minute of the 5 s series
  "power_10m": [ … ],   // W AC in: one sample every 5 s, the last 10 minutes (120)
  "power_1h":  [ … ],   // W AC in: 1-minute averages, the last hour (60)
  "power_1d":  [ … ],   // W AC in: 10-minute averages, the last 24 hours (144)
  "powerOut_1m": [ … ], "powerOut_10m": [ … ], "powerOut_1h": [ … ], "powerOut_1d": [ … ],  // W DC out
  "temp_10m":  [ … ],   // °C hottest internal, 1:1 with power_10m
  "fan_10m":   [ … ],   // fan RPM, 1:1 with power_10m
  "timestamps": [ … ], "timestamps_1m": [ … ], "timestamps_1h": [ … ], "timestamps_1d": [ … ],
                        // ms since start-up, one per sample
  "timestampBase": 1796551200000   // epoch ms of start-up, once the date and time are known
                                   //   (internet, or set by hand); 0 before that
}
```
A sample with no reading (rail off, no PSU) is `null`, so a chart shows a gap rather than a false zero. To get the absolute time of a sample, add its timestamp to `timestampBase`.

### 2.4 `GET /api`
The monitor's own index of endpoints: `{ "name", "version", "endpoints": [{ "method", "path", "about" }] }`.

### 2.5 Saved energy history: `GET /api/history/energy`, `/api/history/energy.csv`
Unlike §2.3, this is kept in flash across restarts and power cuts. The monitor keeps one record per hour for the last 31 days and one per day for the last 366 days. Records start once the date and time are known, because they're dated: set from the internet (`timeSynced`), or by hand (`date` and `clock`; a hand-set date is lost on a power cut). Rows are oldest first by time; if the clock was set back, an hour or day saved twice comes as one row, added up. The hour or day in progress is the last row, still being added up.

```bash
curl "http://tna-monitor.local/api/history/energy?range=hourly&days=7"
curl "http://tna-monitor.local/api/history/energy?range=daily&days=31"
```
- `range`: `hourly` (default) or `daily`.
- `days`: how far back. Hourly 1–31 (default 7); daily 1–366 (default 31).

```jsonc
{
  "range": "daily", "days": 31, "available": true,
  "now": 1796560000,       // the monitor's time, Unix seconds (0 if not set)
  "currency": "GBP", "since": 1796555400,
  "fields": ["t","kwhIn","kwhOut","cost","peakW","avgW","maxTempC","liveMin","seenMin"],
  "rows": [
    [1796515200, 5.812, 5.301, 1.4530, 512, 242.3, 41, 1440, 1440],
    ...
  ]
}
```

| Field | Meaning |
|---|---|
| `t` | Unix time of the local start of the hour or day |
| `kwhIn` | AC energy from the mains |
| `kwhOut` | DC energy out |
| `cost` | Cost of `kwhIn`, at the rate in force at the time |
| `peakW` | Highest AC draw; `null` if no reading |
| `avgW` | Average AC draw while there was a reading; `null` if none |
| `maxTempC` | Hottest PSU reading, °C; `null` if none |
| `liveMin` | Minutes with the rail live |
| `seenMin` | Minutes with an AC reading |

`/api/history/energy.csv?range=hourly|daily` returns every saved record as a CSV file (local dates and times, the same figures), for a spreadsheet.

`POST /api/history/energy/clear` erases every saved hour and day. Peak, energy and cost since the last reset are kept.

An update from the System page keeps the saved history. A full flash over USB or the web flasher erases it.

---

## 3. Control endpoints (write)

### 3.1 `PATCH /api/system`
The main control endpoint. Send only the fields to change. It returns `{"ok": true}`.

Every field is checked before anything is applied, so one bad field changes nothing and returns `400` with the reason. Changes apply at once, show on the monitor's screen straight away, and are saved to flash. Fields the monitor doesn't know are ignored, as on TNA-OS.

```bash
curl -X PATCH http://tna-monitor.local/api/system \
  -H "Content-Type: application/json" \
  -d '{"psuWatts": 1500, "mainsVolts": 240, "currency": "EUR", "priceNormal": 0.31}'
```

| Field | Type | Values | Effect |
|---|---|---|---|
| `tempUnit` | string | `"C"` \| `"F"` | Screen and web page unit |
| `flipscreen` | int/bool | `0`/`1` | Turn the screen upside down |
| `screenBrightness` | int | 5–100 | % |
| `autoscreenoff` | int | 0, 1, 5, 15, 30 | Minutes until the screen goes dark; 0 = never |
| `psuWatts` | int | 1200 \| 1500 | Size of each PSU |
| `mainsVolts` | int | 120 \| 240 | The 1500 W runs on 240 V only |
| `currency` | string | one of `currencyOptions` | |
| `priceNormal`, `priceCheap` | number | 0–999 | Price per kWh; 0 = not set |
| `cheapStart`, `cheapEnd` | string | `"HH:MM"` | Cheap hours; equal = none |
| `clock` | string | `"HH:MM"` | Set the clock by hand (needed only when not on WiFi) |
| `date` | string | `"YYYY-MM-DD"`, 2024–2099 | Set the date by hand (needed only when not on WiFi). Applied before `clock` |
| `timezone` | string | POSIX TZ, under 64 chars | e.g. `"CET-1CEST,M3.5.0,M10.5.0/3"` |
| `hostname` | string | letters, digits, `-` | The `.local` name; restart to apply |
| `hotspotEnabled` | bool | | Raise the TNA-Monitor hotspot when not on WiFi |
| `demoMode` | bool | | Made-up readings, for trying out the screen. Not saved, so it's off after a restart. |
| `sound` | object | any of `enabled`, `boot`, `psuLost`, ... (bools) | Sound alert switches; only the keys sent change. Saved. |

The rail is not a setting. Use §3.2.

### 3.2 Power ON / OFF: `POST /api/power/on`, `POST /api/power/off`, `GET /api/power/state`
These switch the PSU's main rail through the EN line, exactly as the screen's button does: the screen shows "TURNING ON..." and checks that the PSU follows. The command is saved, so a power cut brings the rail back the way it was left.
```bash
curl -X POST http://tna-monitor.local/api/power/on
curl -X POST http://tna-monitor.local/api/power/off
curl http://tna-monitor.local/api/power/state
```
```json
{ "powerState": "running", "autoPowerOn": true, "psuKind": "hp_pic",
  "powerError": "", "psuEnabled": true,
  "railControl": true, "hpStatus": "live", "demoMode": false }
```
The first five fields are TNA-OS's; the last three are the monitor's.
- `409 {"ok":false,"err":"no PSU found"}` means no PSU answered on the bus.
- `409 {"ok":false,"err":"rail control not connected"}` means the EN line isn't wired.
- If the PSU doesn't follow within 10 s, `powerError` says so until the next command.

### 3.3 `POST /api/psu/hp/reset-peaks`
This is the History page's **Reset**. It sets peak watts, kWh and cost back to zero (saved at once, and `statsSince` becomes now), and clears the screen's graph and the chart series in §2.3. The saved hours and days (§2.5) and the PSU's own counters (`hpEnergyWs`, `hpUptimeS`) are not touched.

`POST /api/history/clear` is the chart's trash icon: it clears the series in §2.3 only, and keeps peak, energy and cost.

### 3.4 `POST /api/system/restart` · `/reboot` · `/logs/clear`
- `restart` and `reboot` do the same thing: they restart the monitor about 1 s after replying. The screen and WiFi are off for a few seconds. The rail is not touched.
- `logs/clear` erases the saved log.

### 3.5 Find Me: `POST /api/system/locate`
This flashes the monitor's whole screen gold and beeps (if it has its speaker) for 60 s, waking it if it's dark. A tap on the screen stops it early. Send `{"on": true}` (the default) to start it, or `{"on": false}` to stop it.
```json
{ "ok": true, "locateActive": true, "locateSeconds": 60 }
```

### 3.6 WiFi: `POST /api/wifi/configure`, `GET /api/wifi/scan`, `POST /api/wifi/forget`
`configure` saves the WiFi and restarts onto it, as on TNA-OS:
```bash
curl -X POST http://192.168.4.1/api/wifi/configure \
  -H "Content-Type: application/json" -d '{"ssid":"MyNet","password":"MyPassword"}'
```
- The `ssid` must not be empty.
- The `password` must be at least 8 characters, or empty for an open network.
- It returns `{"ok":true,"msg":"credentials saved, rebooting"}`.

`scan` returns the networks nearby after a few seconds:
```json
[ { "ssid": "MyNet", "rssi": -52, "signalPct": 96, "secure": true, "channel": 6 } ]
```

`forget` erases the saved WiFi and restarts into the setup hotspot.

> **Setup flow:** with no WiFi saved, the monitor raises the open **TNA-Monitor** hotspot at
> `192.168.4.1` with a captive portal. It also shows a splash on its screen with the same steps,
> and WiFi can be set up there instead. A saved network is **never deleted** when it can't be
> joined: the monitor raises the hotspot, if it's enabled, and retries every 2 minutes. It skips a
> retry while a phone is on the hotspot.

---

### 3.7 `POST /api/system/ota` and `GET /api/system/ota`: firmware update over the network
Installs a newer release straight from the TNA web flasher, as TNA-OS does. The monitor fetches the release itself; only free releases can be installed this way.

```bash
curl -X POST http://tna-monitor.local/api/system/ota \
  -H "Content-Type: application/json" -d '{"version":"0.4.26"}'
```
`version` is the release name as the flasher lists it under `TNA-Power-Monitor-ESPP4C6` (`0.4.26` or `v0.4.26`). The response is `{"ok":true}` when the update has started, or `400 {"ok":false,"err":"..."}`, for example when an update is already running or the release isn't newer.

Then poll `GET /api/system/ota` about once a second:
```json
{ "state": "downloading", "version": "0.4.26", "message": "Downloading 0.4.26",
  "received": 6291456, "total": 15061504, "current": "0.4.25", "slot": "ota_0" }
```

| `state` | Meaning |
|---|---|
| `idle` | No update since start-up |
| `checking` | Looking the release up on the flasher |
| `downloading` | Downloading the release; `received` / `total` in bytes |
| `verifying` | Checking the release fits this monitor |
| `writing` | Installing. **Do not power off** |
| `rebooting` | Installed; restarting into the new version |
| `error` | Not installed; `message` says why |

**What it checks:**
- that the release is free and newer than the running version;
- that its flash layout (partition table) is the same as this monitor's. A release that changes it stops with `error` and says to use the web flasher.

**What it installs:**
- the monitor firmware, into the spare firmware slot;
- the WiFi chip firmware too, if the release carries a different one.

Settings, WiFi and the saved log are never touched.

**Safety:**
- A failure before `writing` changes nothing.
- The new firmware is checked before the monitor switches to it.
- If the new firmware doesn't run properly for its first minute, the monitor goes back to the previous one by itself.

> Like every other endpoint this needs no login (see §0), so anyone on your network can start an update, but only to a newer, free, official release.

### 3.8 Sounds: `POST /api/sound/test`, `POST /api/sound/silence`
The monitor's speaker plays alerts, as TNA-OS Canaan's buzzer does:

| Alert | When |
|---|---|
| `boot` | Morse "BTC" at start-up |
| `psuLost` | A PSU stops answering for 10 s; repeats every 5 min |
| `psuRestored` | A lost PSU answers again |
| `netLost` | The saved WiFi has been down 30 s; repeats every 5 min |
| `highLoad` | Output at 90 % of the load limit or more |
| `hot` | A PSU over 85 °C; repeats every 30 s |
| `lowAc` | Mains under 100 V; repeats every minute |
| `uneven` | Two PSUs sharing unevenly |
| `fanStall` | A live PSU's fan reads 0 rpm for 10 s; repeats every 30 s |
| `findMe` | While Find Me runs; always on |

- Turn alerts on or off with `PATCH /api/system {"sound": {"hot": false}}`.
- With the screen off, only `lowAc`, `fanStall` and `findMe` sound.
- `POST /api/sound/test {"sound":"hot"}` plays one now, whatever the settings, and returns `{"ok":true,"sound":"hot"}`.
- `POST /api/sound/silence` quiets the alarms sounding now until their problem clears.

## 4. Integration recipes

### Home Assistant
```yaml
sensor:
  - platform: rest
    name: "PSU AC power"
    resource: http://tna-monitor.local/api/system/info
    value_template: "{{ value_json.power }}"
    unit_of_measurement: "W"
    device_class: power
    scan_interval: 10
  - platform: rest
    name: "PSU status"
    resource: http://tna-monitor.local/api/system/info
    value_template: "{{ value_json.statusText }}"
    scan_interval: 10
```

### curl cookbook
```bash
I=http://tna-monitor.local/api/system/info
curl -s $I | jq '{ac:.power, dc:.powerOut, eff:.efficiencyPct, load:.loadPct, status:.statusText}'
curl -s $I | jq '.psus[] | {id, state, hpModel, hpPout, hpTemp2, busier}'
curl -s $I | jq '.warnings'
curl -s $I | jq '{kwh, costTotal, costPerDay, currency}'
curl -s -X POST http://tna-monitor.local/api/power/off      # cut the rail
curl -s -X POST http://tna-monitor.local/api/power/on       # bring it back
curl -s http://tna-monitor.local/api/system/logs | jq -r .logs
```

---

## 5. Gotchas
- **Two PSU slots.** `psus[]` always has two entries; an empty slot reads `"empty"`.
- **The `hp*` fields use `-1` for "no reading"** (TNA-OS's convention); the other numbers use `null`.
- **Temperatures are always °C** in the API, whatever `tempUnit` says.
- **`voltage` is mV; `hpVout` is V.** Both are the DC output.
- **`power` is AC in** (what the wall supplies), as on TNA-OS; `powerOut` is DC out.
- **Totals:** with two live PSUs, watts and amps add up and volts are averaged.
- **`costPerDay`** is a projection from the present load. `costTotal` is what has actually been used.
- **Writes are fire-and-forget.** Read `/api/system/info` again to confirm.
- **AP mode:** when `apMode` is `true`, set the WiFi with `/api/wifi/configure` first.
