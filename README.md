# ESP32-C3 Firebase LCD Message Display

[![CI](https://github.com/ArseniAliakseichyk/esp32c3-firebase-lcd-display/actions/workflows/ci.yml/badge.svg)](https://github.com/ArseniAliakseichyk/esp32c3-firebase-lcd-display/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![ESP-IDF](https://img.shields.io/badge/ESP--IDF-v5.4-blue.svg)](https://docs.espressif.com/projects/esp-idf/en/v5.4/)

An **ESP32-C3** that shows a message from a **Firebase Realtime Database** on an
**ST7735S SPI LCD**. It joins Wi-Fi, syncs time over **NTP**, then polls the
database over **HTTPS** every 10 seconds and redraws the screen whenever the
message changes.

The HTTP layer uses the ESP-IDF certificate bundle for TLS (no hard-coded
certificates), with a streaming response handler that guards against buffer
overflow. The display is driven by a small from-scratch ST7735S driver.

---

## How it works

```mermaid
flowchart TD
    A[Boot] --> B[Wi-Fi STA connect]
    B --> C[NTP time sync]
    C --> D{every 10 s}
    D --> E[HTTPS GET Firebase REST]
    E --> F[Unquote JSON string]
    F --> G{message changed?}
    G -- yes --> H[Redraw LCD]
    G -- no --> D
    H --> D
```

---

## Highlights

- **Wi-Fi STA** with event-driven auto-reconnect.
- **SNTP** time sync from `pool.ntp.org`.
- **HTTPS REST** via `esp_http_client` + the ESP-IDF certificate bundle (TLS).
- **Safe response handling** — streaming buffer with an overflow guard and JSON
  string unquoting.
- **Partial redraw** — the LCD is updated only when the message actually changes.

---

## Hardware

| Signal | ESP32-C3 GPIO |
| ------ | ------------- |
| MOSI   | 4             |
| SCLK   | 5             |
| CS     | 6             |
| DC     | 7             |
| RST    | 8             |

- MCU: ESP32-C3
- Display: ST7735S SPI LCD, 160×128

---

## Configure

Set your Wi-Fi in `main/main.c`:

```c
#define WIFI_SSID "Your_WiFi_Name"
#define WIFI_PASS "Your_WiFi_Password"
```

Set your database URL in `main/rest_client/rest_client.c` (point it at a single
string value, e.g. the `/latest` key):

```c
#define FIREBASE_URL "https://YOUR-PROJECT.firebaseio.com/latest.json"
```

## Build & flash

Requires [ESP-IDF v5.4](https://docs.espressif.com/projects/esp-idf/en/v5.4/).

```bash
idf.py set-target esp32c3
idf.py build
idf.py -p /dev/ttyUSB0 flash monitor
```

## Send a message

In the Firebase Realtime Database, set the key your URL points to:

```json
{ "latest": "Hello from Firebase!" }
```

The ESP32 picks it up within 10 seconds and shows it on the LCD.

---

## Project layout

```text
.
├── main/
│   ├── main.c                 # Wi-Fi, NTP, 10 s poll loop, LCD update
│   ├── rest_client/           # HTTPS GET + JSON unquoting
│   ├── lcd/                   # ST7735S driver
│   └── CMakeLists.txt
├── partitions.csv             # custom single-factory partition table
├── CMakeLists.txt
└── sdkconfig
```

## License

MIT — see [LICENSE](LICENSE).
