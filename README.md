# ECGCam

Battery-friendly ESP32-CAM firmware that captures an image with a single button press and sends it to the patient's account on a cloud server. The device looks up the active patient's ID, so each capture lands in the right account without any manual selection. A live MJPEG preview is available on the local network so a phone or browser can be used to frame the shot before capture.

> Firmware for the AI-Thinker ESP32-CAM with an OV5640 autofocus camera module, written in Arduino C++.

## How it works

```
 Button (GPIO13)            ESP32-CAM                       Cloud server              Phone / browser
      │  press                  │                                │                          │
      ├────────────────────────►│ wake from deep sleep           │                          │
      │                         ├─ connect Wi-Fi                 │                          │
      │                         ├─ init OV5640 + autofocus       │                          │
      │                         ├─ GET patient details ─────────►│                          │
      │                         │◄──── patient ID (JSON) ────────┤                          │
      │                         ├─ POST stream URL ─────────────►│──── stream URL ─────────►│
      │                         │◄────────── MJPEG stream  http://<ip>/mjpeg/1 ─────────────┤
      │  press again            │                                │                          │
      ├────────────────────────►│ capture frame                  │                          │
      │                         ├─ POST JPEG (multipart) ───────►│  stored as <id>.jpg      │
      │                         ├─ POST "upload done" status ───►│                          │
      │                         └─ deep sleep                    │                          │
```

1. **Cold boot:** the device arms itself and goes straight to deep sleep, so a power-on never triggers a stray capture.
2. **First button press** wakes it (EXT0 wakeup on GPIO13). It joins Wi-Fi, initialises the camera and autofocus, and fetches the active patient ID from the server.
3. It then registers its stream URL (`http://<device-ip>/mjpeg/1`) with the server so the companion app can show a live preview. The flash LED (GPIO4) lights while a viewer is connected.
4. **Second button press** (debounced, 100 ms) grabs a frame, uploads it as `multipart/form-data`, reports completion to the server, and returns to deep sleep.
5. If Wi-Fi cannot be joined after about five retries, the device gives up and sleeps to save power.

## Hardware

| Part | Notes |
|---|---|
| ESP32-CAM (AI-Thinker pinout) | PSRAM recommended |
| OV5640 camera module | Autofocus via `ESP32_OV5640_AF` |
| Push button | GPIO13 to GND, internal pull-up, also the wake source |
| Status LED | GPIO12 (blinks while connecting) |
| Flash LED | GPIO4 (on during live streaming) |

Image size is SVGA when PSRAM is detected, otherwise VGA, with JPEG quality set to 3 (high quality).

## Server interface

The firmware talks to three PHP endpoints on the backend:

| Endpoint | Method | Purpose |
|---|---|---|
| `/get-esp.php` | GET | Returns JSON with the active patient; the first field is used as the numeric patient `id` |
| `/post-esp.php` | POST (form-encoded) | Sends `api_key`, `id`, `type`, `value1`. `type=4` carries the stream URL, `type=5` signals that an upload finished |
| `/uploads.php` | POST (multipart) | Receives the JPEG as `imageFile`, named `<id>.jpg` |

The device itself serves:

| Route | Description |
|---|---|
| `GET /mjpeg/1` | Live MJPEG stream (`multipart/x-mixed-replace`) |

## Getting started

### Prerequisites

- Arduino IDE (or `arduino-cli`) with the **esp32** board package installed
- Libraries: `ESP32_OV5640_AF`, `Arduino_JSON`
- Board: **AI Thinker ESP32-CAM**, with PSRAM enabled

### Configure

Open `cameraECG/cameraECG.ino` and set:

```cpp
const char *ssid     = "<your Wi-Fi SSID>";
const char *password = "<your Wi-Fi password>";

String serverName    = "<your server host>";
String apiKeyValue   = "<your API key>";
```

Do not commit real credentials. Keep them in a git-ignored `secrets.h` and `#include` it from the sketch.

### Flash

1. Connect the ESP32-CAM through a USB-serial adapter (hold GPIO0 low while resetting to enter bootloader mode).
2. Select the board and port, then upload `cameraECG.ino`.
3. Open the serial monitor at **115200 baud**. You should see `Press Button`.
4. Press the button once to wake the device; the stream URL is printed once Wi-Fi connects.

## Repository layout

```
ECGCam/
├── cameraECG/
│   └── cameraECG.ino   # complete firmware
└── .gitattributes
```

## Known limitations and roadmap

- Wi-Fi credentials and the API key are hard-coded and need to move out of source, and the existing values should be rotated.
- Traffic uses plain HTTP. Patient-linked images should go over HTTPS.
- Retry logic in `sendStreamLink()` (`for (int i = 2; i > 0; i++)`) never terminates on repeated failure and should be bounded.
- The wait loop in `getPatientDetail()` tests `indexOf(...)` as a boolean, which does not do what it appears to; compare against `-1` and add a retry limit.
- The stream handler blocks the main loop and serves one client at a time.
- Add a Wi-Fi provisioning portal so credentials can be entered without reflashing.

## License

No license specified yet. Add one (for example MIT) before sharing publicly.
