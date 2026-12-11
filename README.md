<!--
  Name     : README.md
  Purpose  : DroneRX overview — passive drone detection and identification (English)
  Author   : Eric PERRET
  Date     : 2026-12-11
  Version  : 3.8.0
  Code     : drone_rx_v3.ino V3.8 — drone_page.h V3.7
  License  : CC BY-NC 4.0 — commercial use forbidden without the author's written permission (eperret@azs.fr)
-->
# DroneRX — Passive Drone Detection & Identification

🇫🇷 Version française : [LISEZMOI.md](LISEZMOI.md)

**M5Stack CoreS3 (ESP32-S3) — Autonomous passive RF scanner — firmware V3.8 / page V3.7**

DroneRX detects and identifies drones in real time by passively listening to regulatory WiFi beacons — no cloud, no external dependency.

<p align="center">
  <img src="page_ble_carte.jpg" alt="DroneRX page — BLE mode, OpenStreetMap" width="300">
  &nbsp;&nbsp;
  <img src="page_wifi_sans_internet.jpg" alt="DroneRX page — WiFi AP, no Internet" width="300">
</p>
<p align="center"><sub>
Left: BLE + mobile data, OpenStreetMap, 2 FR drones (« Simu » mode). Right: page served over WiFi AP, no Internet — no map, drone list still available.
</sub></p>

---

## Links

![WiFi AP / BLE + mobile data links](liaisons.svg)

The box offers two links to the phone:

1. **WiFi AP `drone.local`**: the phone joins the box's WiFi. That network has no Internet access, so there are no OpenStreetMap tiles, no weather and no ADS-B. This mode is used to load the page and save it on the phone (**Sauver** button). Drone data flows over WebSocket (`ws://drone.local:81`).
2. **BLE + mobile data**: the saved page is opened off the box's WiFi. The phone's 4G/5G loads Leaflet, the OpenStreetMap tiles, Open-Meteo and AirLabs. Bluetooth LE (Web Bluetooth, Nordic UART) carries the drone frames. In return it sends the phone's position and time to the box, which uses them to timestamp the beacons it transmits.

> Web Bluetooth: Chrome / Edge on Android and desktop. Not available on iOS Safari.

---

## Features

### Passive RF Scanner
- **4 protocols**: FR (SGDSN 6A:5C:35), ASTM F3411 ODID (FA:0B:BC), DJI DroneID (26:37:12), Parrot (90:3A:E6)
- **DJI decoder** matching the WiFi DroneID format: lat/lon in radians×1e7, Home position, serial number (sub-command 0x11)
- **ODID**: ASTM F3411 aircraft type (0..15), geometric altitude (barometric fallback), vertical speed
- **Drones without position** are listed and displayed; missing fields are kept from the previous frame
- **3 scan modes**: Detection (channels 1–14), Classic (1, 6, 11), Tracking (active channels only), 1 s dwell per channel
- **Real-time SDR waterfall** on screen — RSSI per channel, colour-coded by protocol
- **Melodic beep** on each newly detected drone

### Connectivity
- **WiFi Access Point**: SSID `drone.local`, captive portal, custom DHCP (client hostname), DNS (NODATA reply except A/IN), mDNS
- **BLE (Web Bluetooth)**: bidirectional link over Nordic UART Service, notifications split at MTU-3, 1024-byte buffer (no truncated message)
- **RF scan between BLE bursts**: no detection loss
- **Zero pairing**: direct BLE connection, no PIN, no bonding

### Standalone HTML Page
- Served by the ESP32 through the captive portal, can be saved locally for offline use
- **Leaflet map** (OpenStreetMap) with drone position, track and altitude
- **Trajectory prediction** and anti-collision alert (200 m threshold around the operator)
- **Conn / Info / Weather / Drones tabs**: per-drone details, real-time weather and wind aloft (Open-Meteo), ADS-B aircraft (AirLabs)
- **« myself » tag**: operator position marker (automatic GPS + manual placement)
- **Simu mode**: two simulated FR drones, to test the page without the box
- Phone position + time sent to the box every 2 s

### Beacon TX
- Simultaneous **FR + ODID** beacons on channel 6
- Operator ID entered with the **touch keyboard** or from the page (**TX Config**)
- Broadcast ID: public part only (without the secret « -xxx » suffix)
- FR: 2-byte course (0–359°), height / take-off; ODID System and Location timestamped with the phone's time
- ID stored persistently in NVS

### Display & UI
- Touch screen with state navigation: Splash → WiFi Scan → Portal → Help → Mode Select → Sniff
- Portal screen: touch = go to modes even with no client
- Battery, active transport (BLE connected / WiFi AP / BLE waiting), per-protocol counters
- Automatic sleep after 5 min of BLE inactivity, wake on touch
- Touch buttons: Power Off, Reboot, Mode

---

## Architecture

```
M5Stack CoreS3
├── WiFi AP (drone.local)        → serves the HTML page + captive portal
│   ├── Custom DHCP              → IP + client hostname
│   ├── Catch-all DNS            → captive portal redirect
│   └── HTTP :80 / WebSocket :81 → Leaflet page + real-time data
│
├── BLE (Nordic UART)            → drone frames to browser (Web Bluetooth)
│   ├── ← phone position + time  → TX beacon timestamps
│   └── RF scan between bursts   → no detection loss
│
├── Promiscuous mode             → passive WiFi channel listening
│   ├── 4-protocol OUI parsing   → drone identification
│   └── RSSI waterfall           → real-time spectrum view
│
└── Beacon TX (FR+ODID)          → identification beacon transmission
```

## Files

| File | Role |
|---|---|
| `drone_rx_v3.ino` | Firmware V3.8 — scanner, AP, BLE, captive portal, waterfall, TX |
| `drone_page.h` | Embedded HTML/JS/CSS page V3.7 (PROGMEM) — Leaflet map, weather, ADS-B, Simu |
| `liaisons.svg` | WiFi AP / BLE + mobile data link diagram |
| `page_*.jpg` | Page screenshots (Simu mode) |
| `obd_can_bridge.ino`, `obd_build.sh` | Side project: OBD/CAN bridge (Seeed XIAO ESP32-S3 + MCP2515), independent from DroneRX |

## Hardware

- **M5Stack CoreS3** (ESP32-S3, 320×240 touch screen, battery, speaker)
- No additional hardware required

## Build

- **Core**: arduino-esp32 **3.x** (required) — tested 3.3.12 + M5Unified 0.2.25
- **Board**: ESP32S3 Dev Module
- **USB CDC**: Enabled
- **PSRAM**: OPI
- **Flash**: 16MB QIO
- **Partition**: **16M Flash (3MB APP/9.9MB FATFS) — mandatory** (binary ~1.5 MB > 1.2 MB of the default scheme)
- **Libraries**: M5Unified, ESPmDNS, BLE (built into Arduino ESP32)
- `drone_rx_v3.ino` and `drone_page.h` in the same sketch folder

## Usage

1. Flash the firmware on the M5Stack CoreS3
2. The device boots on the splash screen — touch to continue
3. Join the `drone.local` WiFi (password: `drone.local`)
4. The captive portal opens the detection page
5. Save the page on the phone (**Sauver** button or browser menu)
6. Leave the box's WiFi (mobile data on), open the saved page, **BLE Connect** → OpenStreetMap + live drones
7. Pick the scan mode on the screen: Detection, Classic or Tracking

---

**AH & EPERRET** — [eperret@azs.fr](mailto:eperret@azs.fr)

## License

**Free for non-commercial use** — [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/), with mandatory credit of the source and the author:

> DroneRX — Eric PERRET — https://github.com/ericperret/DroneRX

Any commercial use is forbidden without the author's written permission, requested by e-mail: **eperret@azs.fr**.
Full terms (French / English): [LICENSE](LICENSE).
