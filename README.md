# TNA Power Monitor

### See what your server PSU is really doing. Switch it from across the room.

**Version 1.0.0** · HP common-slot server PSUs · Waveshare ESP32-P4 and RP2350 3.5" touch screens · Free

---

A cheap HP server PSU is the best 12 V supply a home miner can buy: 94 % efficient, hot-swap, built for 24/7. But out of the box it's a black box. You can't see what it's drawing, how hot it's running, or what it's costing you, and switching it on means jumping a pin.

**TNA Power Monitor turns it into a smart supply.** A 3.5" touch screen sits on the PSU breakout board, reads the PSU's own sensors over I²C, and puts everything on the screen: AC in, DC out, volts, amps, efficiency, temperatures, fan speed, energy and cost. Tap to switch the 12 V rail on. Hold to switch it off. Alarms sound on the speaker, and a year of energy history is kept. On the ESP32-P4 edition, the same is on your phone or PC over WiFi, with a full web dashboard and a REST API.

No cloud. No account. No app. It runs on the screen itself and answers to nobody but you.

> **⚡ Flash it now → [TNA Flasher](https://lnbits.molonlabe.holdings/tnaflasher/public)**
> · 🔌 [API reference](API.md)

> **🧪 Honest heads-up:** TNA Power Monitor is under active development. The monitoring, rail
> control, web dashboard, alarms and updates below are working and in daily use, on the
> production breakout board and display hat. Anything tagged **🧪** is still being proven.
> Where something's still cooking, it says so.

---

## What it does

**Every reading the PSU has, live.**
AC input volts, amps and watts. DC output volts, amps and watts. Efficiency (DC out ÷ AC in). Intake and internal temperatures. Fan speed. The PSU's own lifetime energy and hours counters. Refreshed every half second, from the PSU's own microcontroller. A reading the PSU didn't give shows a dash, never a made-up zero.

**Rail on and off, from the screen, the web or the API.**
Tap **TURN ON** to switch the 12 V main output on. Hold the button about 2 seconds to switch it off, so a stray touch can't kill your miner. The screen waits for the PSU to actually follow, and tells you if it didn't. The command is saved, so after a power cut the rail comes back the way you left it.

**One PSU or two.**
Run a single PSU and the screen shows nothing about a second one. Fit two on a shared bus and the monitor adds them up: total watts, a box for each PSU, a page each, and a warning when they share the load unevenly.

**Know what it costs.**
Enter your price per kWh, and a cheap rate with its hours if your tariff has one. The monitor adds up the energy and cost as it goes, and shows what a day and a month would cost at the present load.

**🆕 Energy history that survives a power cut.**
Peak, energy and cost are saved to flash every 10 minutes, so a restart or a power cut doesn't wipe them. The ESP32-P4 edition also keeps **one record per hour for 31 days and one per day for a year**: 7-day and 31-day charts, a daily table like an electricity bill, and CSV downloads for a spreadsheet.

**Warnings you can't miss.**
The status goes amber, and the speaker sounds, when:
- the load passes 90 % of what your PSUs can deliver;
- a PSU runs over 85 °C inside;
- the mains drops under 100 V;
- a fan stalls;
- two PSUs share unevenly;
- a PSU stops answering.

**WiFi, a web dashboard and an API** *(ESP32-P4 edition)*.
The monitor joins your WiFi and serves its own web page: dashboard, history, settings, network and system pages, on any phone or PC. A REST/JSON API follows the TNA-OS API, so the same tools read your miners and your PSUs. **Find Me** flashes the screen gold and beeps for 60 s, so you can spot it on a shelf.

**Update in one click** *(ESP32-P4 edition)*.
A newer release shows up on the System page. Press **Install** and the monitor downloads it from the TNA flasher, checks it and restarts into it. Your settings, WiFi and saved history stay. If the new version doesn't start properly, it goes back to the old one by itself.

**Open, local, yours.**
Everything runs on the screen. Nothing is sent anywhere except the update check (which your browser does) and the clock, which is set from the internet.

---

## Supported hardware

### Displays

| | ESP32-P4 edition | RP2350 edition |
|---|---|---|
| Board | Waveshare ESP32-P4-WIFI6-Touch-LCD-3.5 | Waveshare RP2350-Touch-LCD-3.5 |
| Screen | 3.5" 480×320 touch | 3.5" 480×320 touch |
| WiFi, web page, API | ✅ | ❌ (no radio) |
| Speaker alarms | ✅ | ✅ (plug a speaker into the board's speaker socket, J9) |
| Updates from the web page | ✅ | ❌ (flash over USB) |
| Hourly and daily history | ✅ (date from the internet, or set by hand) | ✅ (once the date and clock are set; a battery in the board's RTC socket, J6, keeps them) |
| Saved peak, energy and cost | ✅ | ✅ |
| Flash with the TNA Flasher | ✅ WebSerial | ✅ USB (BOOT mode) |

Both editions are built from the same code and the same version number, and they show the same screen.

### PSUs

Telemetry is the point of this project, so **a PSU we can't read isn't supported**, even if its rail switches.

| PSU | Status |
|---|---|
| HP DPS-1200FB / HSTNS-PL11 (1200 W, common slot) | ✅ Supported |
| HP HSTNS-PL33 (1500 W, common slot) | ✅ Works, all readings shown; amps and watts not yet checked against meters, so marked "uncalibrated". 240 V mains only |

> **There's no fan or temperature control.** The PSU runs its own cooling; the monitor only shows it.

### The breakout board

The screen connects to the PSU through the **TNA PSU breakout board (PSUBB)**, which carries the PSU's I²C and enable lines and powers the screen from the PSU's always-on 12 V standby. The ESP32-P4 screen needs its **display hat**, which fits a level shifter for the PSU bus and the enable transistor.

> From 0.4.32 the firmware expects the production boards, where the PSU's SDA and SCL are wired
> straight. The first prototype boards had them crossed: keep those on 0.4.31 or earlier.

---

# User Manual

Everything below is the practical guide. Skim the headers and jump to what you need.

## Getting started

### 1 · Flash the firmware

**👉 [TNA Flasher: lnbits.molonlabe.holdings/tnaflasher/public](https://lnbits.molonlabe.holdings/tnaflasher/public)**

Use Chrome or Edge on a PC (the flasher talks to the board straight from the browser).

**ESP32-P4 edition** (`TNA-Power-Monitor-ESPP4C6`):
1. Plug a USB-C cable into the board's **USB TO UART** port and your PC. **Nothing else connected** (see the warning below).
2. On the flasher, pick **TNA-Power-Monitor-ESPP4C6** and the newest release, then **Connect** and pick the board's serial port.
3. Let it write the whole image (about a minute). The board restarts by itself.
4. On the very first start after a flash, the screen may show **"Updating WiFi chip..."** for about a minute and restart once. That's normal, and it happens once.

**RP2350 edition:**
1. Hold the board's **BOOT** button while you plug in USB. A drive called **RP2350** appears.
2. On the flasher, pick the **TNA Power Monitor RP2350** entry and the newest release, then **Connect**.
3. It writes the firmware and the board restarts.

> **⚠ Never plug in USB while the screen is powered from the PSU board.** Use one power source
> at a time: flash with the screen off the PSUBB, then put it back. Mixing the two has killed a
> board.

> **After the first install, the ESP32-P4 updates itself** from the System page (see
> *Firmware updates*). You only need the flasher again for recovery.

### 2 · Fit it to the PSU

1. With the PSU **unplugged from the mains**, fit the PSU to the breakout board and the screen (with its hat, for the ESP32-P4) to the breakout board's display connector.
2. For two PSUs, both go on the same bus. The second PSU must be set to the second address on the breakout board.
3. Plug in the mains. The screen powers up from the PSU's standby supply straight away. The 12 V rail stays **off** until you switch it on (unless it was on before a power cut).

> **Two PSUs on one bus: both need mains power.** A PSU sitting in its slot with no AC holds the
> data lines low, and then neither PSU can be read. Unplug a PSU fully, or give it AC.

### 3 · Get it on WiFi *(ESP32-P4)*

With no WiFi saved, the monitor raises its own open hotspot:
1. On your phone or laptop, join the WiFi network **`TNA-Monitor`** (no password).
2. The setup page usually pops up by itself. If not, open **`http://192.168.4.1`**.
3. Pick your WiFi, type the password, and press **Connect**.
4. The monitor saves it and restarts onto your network.
5. Open **`http://tna-monitor.local`**, or the address shown on the screen's Settings → WiFi, or in your router's device list.

The monitor gets its address from your router (DHCP). For a fixed address, set a **DHCP reservation** on your router for the monitor's MAC address.

Don't want WiFi? Tap **Skip (offline)** on the screen's setup message, then **Turn hotspot off** (or turn the setup hotspot off later in Settings). The screen works fully without WiFi.

---

## The screen

Swipe left and right between the pages. The dots at the bottom show where you are. The **gear** icon opens Settings.

### Overview
Read it from across the room: **AC in** and **DC out** watts in big digits, with efficiency and load, the output volts, amps and the hottest temperature. With two PSUs, a small box for each sits under the totals.

The **status pill** shows **LIVE** (rail on), **STANDBY** (rail off, PSU powered), **NO PSU**, or the warning in force (**HOT**, **HIGH LOAD**, ...) in amber.

**The rail button:**
- **TURN ON** — a tap switches the rail on. It shows **TURNING ON...** until the PSU follows.
- **Hold to turn off** — hold about 2 seconds. The bar fills while you hold.
- If the PSU doesn't follow within 10 seconds, the button says so. Check the EN wiring.
- **RAIL CONTROL NOT CONNECTED** means the PSU answers, but the enable line isn't wired.

### Details (one page per PSU)
Twelve tiles with every reading: output V, A, W, efficiency; input V, A, W; fan rpm; intake and internal temperature; and the PSU's own lifetime kWh and hours. With two PSUs, each gets its own page.

### History
Peak DC output, energy (kWh from the mains) and cost since the last reset, what a day and a month would cost at this load, and a graph of the watts. **Reset** starts the counting again from now.

Under the graph: the **last 7 and 31 days** (kWh and cost), once the date and clock are set. **Saved** opens a table of the last 31 days or the last 48 hours (kWh, cost, peak watts), newest first.

### Settings (the gear)
| Setting | What it does |
|---|---|
| Size of each PSU | 1200 W or 1500 W. Sets the load % and the high-load warning |
| Mains voltage | 120 V or 240 V. At 120 V these PSUs deliver less |
| Temperature | °C or °F |
| Brightness | 5–100 % |
| Flip screen | For a screen mounted the other way up |
| Screen off after | Never, 1, 5, 15 or 30 minutes; a tap wakes it |
| Sounds | All alerts on or off, Silence, and a ▶ test and a switch for each sound |
| WiFi *(ESP32-P4)* | Network status, change WiFi |
| Clock, Date | Set by hand when not on WiFi; on WiFi they're set from the internet. The RP2350 keeps them through a power cut only with a battery in the board's RTC socket (J6) |
| Currency, prices, cheap hours | For the cost figures |
| Demo data | Made-up readings to try the screen; not counted, off after a restart |

Settings are saved at once and kept through power cuts.

---

## The web dashboard *(ESP32-P4)*

Open **`http://tna-monitor.local`** (or the monitor's IP) in any browser. Every page works on a phone. Look for the small **(i)** icons: hover, or tap on a phone, for a short explanation.

### Dashboard
The same readings as the screen, with **Rail ON / OFF** buttons, a card per PSU, and any warnings spelled out.

### History
- **Peak**, **Energy** and **Cost** since the last reset (with the date and time of that reset). Kept across restarts.
- **The chart:**
  - **10 minutes** (every 5 s), **1 hour** (1-minute averages) and **24 hours** (10-minute averages). These are kept in memory, so they start again after a restart. The **trash icon** clears them.
  - **7 days** and **31 days**: hourly averages from the saved history, with the range's kWh, cost and average watts above the chart.
- **Reset peak, energy and cost** zeroes the running totals (like taking a meter reading). The saved days are kept.
- **Daily:** one line per day with kWh, cost, average watts, peak watts, the hottest temperature and the hours the rail was on. Shows the last 31 days, or **Show the whole year**.
  - **Days CSV** and **Hours CSV** download the saved history for a spreadsheet.
  - **Clear saved history** erases every saved hour and day (it asks first).

> Hours and days are only recorded once the monitor knows the date and time, because each record
> carries its date: from the internet on WiFi, or set by hand in Settings (Date and Clock).
> On the screen, the History page shows the last 7 and 31 days, and **Saved** lists the days and hours.

### Settings
PSU size and mains voltage, temperature unit, screen brightness, flip and screen-off, demo data, your tariff, the time zone and clock, the hostname, and the setup hotspot. Press **Save** to apply.

**Sounds** *(if the speaker is found)*: alarms from the monitor's speaker, as on TNA-OS miners. One switch for all of them, a switch and a **▶ test** for each, and **Silence** to quiet the alarms sounding now (until their problem clears).

| Sound | When |
|---|---|
| Start-up | Morse "BTC" when the monitor starts |
| PSU lost | A PSU stops answering for 10 s; repeats every 5 minutes |
| PSU back | A lost PSU answers again |
| WiFi lost | The saved WiFi is down for 30 s; repeats every 5 minutes |
| High load | Output at 90 % of the load limit or more |
| Hot | A PSU over 85 °C; repeats every 30 s |
| Low AC | Mains under 100 V; repeats every minute |
| Uneven sharing | Two PSUs sharing the load unevenly |
| Fan stalled | A live PSU's fan reads 0 rpm for 10 s; repeats every 30 s |
| Find Me | While Find Me runs; always on |

With the screen off (night), only **Low AC**, **Fan stalled** and **Find Me** sound.

On the screen (both editions, and the only place on the RP2350), the same switches and tests are in Settings → **Sounds**. The RP2350 has no WiFi alert.

### Network
WiFi status, signal, IP and MAC address, and **WiFi Setup** to scan for networks and join a different one (the monitor restarts onto it). **Forget WiFi** brings the setup hotspot back.

### System
- The overview strip: board, firmware, WiFi chip firmware, uptime, address.
- **Find Me:** flashes the screen gold and beeps for 60 s. A tap on the screen stops it.
- **Restart** the monitor. The rail isn't touched.
- **Logs:** the monitor's live log, with download and clear. Handy when asking for help.
- **Firmware updates** (below).

---

## Firmware updates *(ESP32-P4)*

The System page checks the TNA flasher for a newer release when it opens (**Check for updates** checks again).

Press **Install** next to a newer release. The monitor:
1. downloads it from the TNA flasher itself;
2. checks it's newer, free and made for this monitor;
3. installs it into its spare firmware slot (**don't power it off while it says Writing**);
4. restarts into it. The page shows the progress throughout.

- Your **settings, WiFi, rail state and saved history are kept.**
- **Going back** to 0.4.27 or older resets the settings to defaults (rail off too): set them again after a downgrade.
- The new version has to run properly for its first minute. If it doesn't, the monitor **goes back to the previous version** by itself.
- A release that changes the flash layout is refused, with a message to use the web flasher instead.
- A full flash with the web flasher or over USB erases the saved history (the settings in that case depend on the release).

The RP2350 edition is updated with the flasher, as in *Flash the firmware*. Its settings and saved energy are kept; going back to 0.4.27 or older resets the settings.

---

## Automation & integrations *(ESP32-P4)*

The monitor serves a REST/JSON API alongside its web page, following the **TNA-OS API**: the same paths, field names and units wherever TNA-OS has the same thing.

```bash
# Everything the screen shows, every setting, the network
curl http://tna-monitor.local/api/system/info

# Rail on / off
curl -X POST http://tna-monitor.local/api/power/on
curl -X POST http://tna-monitor.local/api/power/off

# The last 7 days, hour by hour
curl "http://tna-monitor.local/api/history/energy?range=hourly&days=7"

# Change a setting
curl -X PATCH http://tna-monitor.local/api/system \
  -H "Content-Type: application/json" -d '{"priceNormal": 0.28}'
```

Good for Home Assistant, Grafana, fleet tools, or switching the rail from a script. Every field and endpoint, with ready-to-paste recipes, is in the **[API reference](API.md)**.

---

## Security — read this

- The web page and API have **no login, by design**, so any app on your network can read and control the monitor. That includes switching the rail.
- ✅ **Run it on a trusted home network.** ⛔ **Never expose it to the internet.** Put it behind your own VPN or firewall.
- Your WiFi password is stored on the monitor and is never returned by the API.
- An update from the web page only installs **newer, free, official** releases from the TNA flasher.

---

## Troubleshooting

| Symptom | What to do |
|---|---|
| Screen says **NO PSU** | Check the PSU is seated and has mains power. With two PSUs, **both** need mains power. The log (System → Logs, or USB) says what the bus check found whenever the PSU state changes. |
| Readings fine, but the rail won't switch | **RAIL CONTROL NOT CONNECTED**, or "no response from the PSU": check the EN line on the breakout board. |
| The rail turned on by itself at power-up | The rail is restored to how you left it before the power cut. If it switches on with the screen saying OFF, check the display hat's enable transistor. |
| Can't find the monitor on the network | Check your router's device list, or the screen's Settings → WiFi. Try `http://tna-monitor.local`. |
| The `TNA-Monitor` hotspot doesn't appear | It's only up when no WiFi is saved, or the saved WiFi can't be joined, and the hotspot is enabled in Settings. |
| 7 days / 31 days / Daily missing or empty | Those need the date and time: on WiFi, or set in Settings → Date and Clock. Records start from then on. On the RP2350 without an RTC battery, set them again after each power-up. |
| Energy or cost went back a little after a power cut | Expected: the totals are saved every 10 minutes, so a sudden power cut loses up to the last 10 minutes. |
| Cost shows `--` | Set a price per kWh in Settings. |
| "Updating WiFi chip..." and one restart after a flash | Normal, once, after a release that carries new WiFi chip firmware. |
| Update says to use the web flasher | That release changes the flash layout; install it with the [TNA Flasher](https://lnbits.molonlabe.holdings/tnaflasher/public). |
| The monitor keeps restarting | On the ESP32-P4, 0.4.30 to 0.4.32 restart a lot with a PSU running: update to 1.0.0 or newer. Otherwise flash the newest release with the TNA Flasher, and send the log (System → Logs → download) with your report. |

---

## What's next 🧪

- **Rust port** — the firmware is planned to move from C to Rust, as TNA-OS did.

---

## Resources

- **⚡ Flash it:** [TNA Flasher](https://lnbits.molonlabe.holdings/tnaflasher/public)
- **🔌 API reference:** [API.md](API.md)

---

## Mission & support

The mission is to liberate Bitcoin infrastructure from corporate dependencies through energy
independence, sovereign communications, and experimental technology.

If you find TNA Power Monitor useful and would like to support continued research and
development, please consider supporting:

**👉 [molonlabe.holdings/#funding](https://www.molonlabe.holdings/#funding)**

Every sat helps. ⚡

---

*Built by the* **$BTC Tech Nerd Army** · *Molon Labe Holdings* · *μολὼν λαβέ*

**TNA Power Monitor — your power, your rules.**
