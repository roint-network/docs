# 6. Firmware (`roint-firmware`, version 0.4.1-node)

PlatformIO envs: `esp32-node` (classic ESP32, `huge_app.csv`: 3 MB app + 896 KB LittleFS)
and `esp32-s3-node` (8 MB, `default_8MB.csv`). NVS stays at `0x9000` in both, so updates
from 0.2 keep the key. The dashboard serves the images from `public/firmware/node/<board>/`
(`npm run build:firmware` rebuilds them; the browser installer flashes bootloader,
partitions, boot_app0, app with `eraseAll: false` for updates).

## Behaviour

- Samples every 2 s over USB for the browser test; uploads every 10 s (`interval_s`).
- Uploads: JSON body signed with the device key; per-boot random `boot_id`, increasing
  `seq`, `reset_reason` (brownout, panic, …), `rssi`, and `measured_at` once NTP has synced.
- **Offline buffer:** if an upload can't get through (no Wi-Fi, network error, 429, 5xx)
  and the clock is set, the signed upload is appended to `/queue-new.txt`; while offline a
  reading is taken every 30 s. Files rotate at 300 KB (`queue-new` → `queue-old`); when both
  are full the oldest file is dropped (`buffer_full`). When online, the backlog is sent
  oldest first every 300 ms, **before** any new reading (new ones are appended behind it),
  so the server sees `seq` in order. A sent position is persisted every 10 records; a
  resend after a crash is harmless (server answers 409, the node moves on).
- **Setup hotspot:** opens `ROInt-<first 6 of node ID>` (open network, captive page via
  DNSServer + WebServer) when BOOT (GPIO 0) is held 3 s, after 5 min without Wi-Fi, or at
  boot with no Wi-Fi configured. The page lists nearby networks; only Wi-Fi (and the server
  URL if never set) can be changed. Closes after 10 min or after saving.

- **Sample sessions (0.4):** see [11](11-sample-validation.md). The session arrives in the
  ingest reply; the node acknowledges, records 1 point/s into RAM (≤ 300 per channel), and
  delivers the signed recording; environment uploads pause meanwhile.

## USB protocol (JSON lines, 115200 baud)

| Command | Reply |
|---|---|
| `{"command":"identity"}` | `identity` with `node_id`, `public_key`, `chip`, `firmware`, `channel_count`, `network_configured`, `reset_reason`, `uptime_ms`, `time_synced`, `buffered_bytes`, `hotspot` |
| `{"command":"sign","challenge":"…"}` | `signature` (signs `roint-node-challenge:<challenge>`) |
| `{"command":"configure_sensors","channels":[{"sensor":"MQ-135","pin":34}],"persist":true}` | `sensor_configured` |
| `{"command":"configure_network","ssid","password","server","interval_s"}` | `network_configured`, then `wifi_connected`, `upload_ok` / `upload_error` |
| `{"command":"forget_network"}` | `network_forgotten` |

Other statuses: `ready`, `wifi_retrying`, `buffering`, `backlog_sent`, `buffer_full`,
`hotspot_open` (`ssid`, `reason`), `hotspot_closed`, `key_error`, `session_started`,
`session_recorded`, `session_delivered`, `session_error`.

Pins: classic ESP32 ADC1 GPIO 32–36, 39; ESP32-S3 GPIO 1–10. Sensors: MQ-135, MQ-3 through a
12 kΩ / 20 kΩ divider. Values are raw and uncalibrated.

## Known issues and fixes

- **Crash after each upload (fixed in 0.4.1).** `postSigned` declared `HTTPClient` before
  the `WiFiClient` it used, so the client was destroyed first and `~HTTPClient()` called
  `stop()` on freed memory whenever the connection wasn't cleared (kept alive, or closed by
  the server). Nodes reset with `panic`/`wdt` right after the first upload of every boot and
  restarted about every 11 s. 0.4.1 declares the client first and turns reuse off. The
  server also replies `Connection: close` on `/api/ingest`, which already stopped the
  crash on 0.2 boards (verified on `mq135-valley-breath`); 0.4.0 still crashes, so update it.
- **First start after a full install takes 10–20 s** (LittleFS formats the buffer
  partition). The browser installer waits up to ~40 s before asking the board to answer.
- **Full installs wipe identity on purpose.** The installer asks first; "start as a new
  node" also overwrites NVS and the buffer explicitly (the stub's chip erase can report
  done in milliseconds without erasing).
- The browser reads USB with a 16 KB buffer; Chrome's 255-byte default dropped bytes in
  bursts and filled the device log with fragments.

**Still to test on hardware:** 0.4.1 itself, the offline buffer, and the setup hotspot.
