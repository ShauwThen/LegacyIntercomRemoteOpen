You can read [blog article](https://blog.shauwthen.fr/blog/upgrade-legacy-intercom).
# ESP32-C3 Intercom Opener for Home Assistant

Open your building's door from Home Assistant using an ESP32-C3 and two cheap relay modules that "press" the buttons of your existing intercom.

The relays act as dry contacts wired in parallel with the physical buttons of the intercom handset. The ESP32-C3 exposes a tiny HTTP API on your local network, and Home Assistant calls it through a `rest_command`.

## Works with (almost) any intercom

If your intercom is operated by **push buttons**, this project can drive it. The relay simply closes the same circuit your finger would close. It doesn't matter whether the intercom is analog, 2-wire, 4-wire or a proprietary system, as long as the action you want is triggered by pressing a button.

## Why two relays? The "video first, then open" use case

This sketch was written for an intercom that **requires the video to be displayed before the door can be opened**. On this type of handset, pressing "open" alone does nothing: you must first press the *camera / answer* button, wait for the screen to wake up, and only then press the *open* button.

The `/sequence` endpoint automates exactly that:

1. **Relay 1** presses the *camera / answer* button
2. A short pause lets the video start
3. **Relay 2** presses the *open door* button

If your intercom doesn't need a first button press, you only need one relay and the `/b2` endpoint (or adapt the sequence to your needs).

## Features

- Three HTTP endpoints: `/b1`, `/b2` and `/sequence`
- Configurable press duration and pause between the two presses
- IP allow-list: only trusted devices (Home Assistant, your PC) can trigger the relays
- Responds to the HTTP request **before** the relay pulse, so Home Assistant never waits
- Works with any Home Assistant version (no add-on, no MQTT broker, no ESPHome required)
- Flashed from the Arduino IDE

## Hardware

| Part | Notes |
|---|---|
| ESP32-C3 board | Tested on an ESP32-C3 SuperMini |
| 2 x 1-channel relay modules | 5 V coil, active HIGH (e.g. KY-019 / JQC3F-05VDC) |
| Jumper wires | Dupont wires or soldered connections |
| A 5 V USB power supply | Powers the ESP and the relays |

### Wiring

```
 ESP32-C3                Relay module 1          Intercom
┌──────────┐            ┌──────────────┐        ┌───────────────┐
│       5V ├────────────┤ +            │        │               │
│      GND ├────────────┤ -            │        │ "Camera"      │
│    GPIO4 ├────────────┤ S            │        │ button        │
└──────────┘            │ COM ─────────┼────────┤ wire A        │
                        │ NO  ─────────┼────────┤ wire B        │
                        └──────────────┘        └───────────────┘

 ESP32-C3                Relay module 2          Intercom
┌──────────┐            ┌──────────────┐        ┌───────────────┐
│       5V ├────────────┤ +            │        │               │
│      GND ├────────────┤ -            │        │ "Open"        │
│    GPIO3 ├────────────┤ S            │        │ button        │
└──────────┘            │ COM ─────────┼────────┤ wire A        │
                        │ NO  ─────────┼────────┤ wire B        │
                        └──────────────┘        └───────────────┘
```

| ESP32-C3 | Relay 1 | Relay 2 |
|---|---|---|
| 5V | + | + |
| GND | - | - |
| GPIO4 | S | |
| GPIO3 | | S |

- Use **COM** and **NO** (Normally Open) of each relay. Leave **NC** unconnected.
- Each COM/NO pair goes **in parallel with one intercom button** (on the two solder points of the button, or on the two wires reaching it). You don't cut anything.
- The relay is a dry contact: it provides no voltage, it only closes the circuit.
- Avoid GPIO8, GPIO9 (strapping / BOOT button) and GPIO18, GPIO19 (USB) on the ESP32-C3. GPIO2 is a strapping pin and may cause a phantom press at boot.

> **Safety:** only use this on low-voltage intercom button circuits (a few volts up to 24 V). If your intercom is powered from mains and you see mains voltage near the button, stop, cut the power and get help from a qualified person. Test everything on the bench **before** connecting it to the intercom.

## Software setup

### 1. Arduino IDE

1. In **File → Preferences → Additional boards manager URLs**, add:
   `https://espressif.github.io/arduino-esp32/package_esp32_index.json`
2. In **Tools → Board → Boards Manager**, install **esp32 by Espressif Systems**.
3. Select these options in **Tools**:
   - Board: **ESP32C3 Dev Module**
   - **USB CDC On Boot: Enabled** (needed to see the serial monitor)
   - Upload Speed: **115200**

No extra library is needed: `WiFi.h` and `WebServer.h` are included with the ESP32 core.

### 2. Configure the sketch

Edit the top of the sketch:

```cpp
const char* WIFI_SSID = "YourWifiName";
const char* WIFI_PASS = "YourWifiPassword";

IPAddress AUTORISEES[] = {          // allowed client IPs
  IPAddress(192, 168, 1, 58),       // Home Assistant
  IPAddress(192, 168, 1, 83)        // your PC (for curl tests)
};

const int RELAIS_1 = 4;             // GPIO for relay 1 (camera / answer button)
const int RELAIS_2 = 3;             // GPIO for relay 2 (open button)
const int IMPULSION_MS = 2000;      // how long each "press" lasts
const int PAUSE_MS     = 500;       // pause between the two presses
```

> Never commit your real Wi-Fi password to GitHub. Keep placeholders in the repository, or move the credentials to a separate `secrets.h` listed in `.gitignore`.

### 3. Flash

1. Plug in the board. If the port doesn't show up, hold **BOOT**, press **RST**, release **BOOT**.
2. Click **Upload**.
3. Unplug and replug the USB cable (without touching BOOT), open the serial monitor at **115200** baud.
4. You should see `WiFi OK : 192.168.1.xx`. That's the board's IP address.
5. In your router, **reserve this IP** (DHCP reservation) so it never changes.

The ESP32-C3 only supports **2.4 GHz** Wi-Fi.

## API

| Endpoint | Action |
|---|---|
| `GET /b1` | Pulse relay 1 |
| `GET /b2` | Pulse relay 2 |
| `GET /sequence` | Relay 1, pause, then relay 2 |

Requests from an IP that is not in the allow-list get `403 Forbidden`, and the relay does not move.

Test from a computer:

```
curl http://192.168.1.XX/sequence
```

## Home Assistant

Add this to `configuration.yaml` (replace the IP with your board's IP). If you already have `rest_command:` or `template:` blocks, add the entries inside them instead of creating duplicates. A duplicate top-level key will break your configuration.

```yaml
rest_command:
  intercom_sequence:
    url: "http://192.168.1.XX/sequence"
    method: get
  intercom_b1:
    url: "http://192.168.1.XX/b1"
    method: get
  intercom_b2:
    url: "http://192.168.1.XX/b2"
    method: get

template:
  - button:
      - name: "Open building door"
        unique_id: intercom_sequence_btn
        icon: mdi:door-open
        press:
          - action: rest_command.intercom_sequence
      - name: "Intercom camera button"
        unique_id: intercom_b1_btn
        icon: mdi:cctv
        press:
          - action: rest_command.intercom_b1
      - name: "Intercom open button"
        unique_id: intercom_b2_btn
        icon: mdi:gesture-tap-button
        press:
          - action: rest_command.intercom_b2
```

Check the configuration (**Developer tools → YAML → Check configuration**), then restart Home Assistant.

### Dashboard card

```yaml
type: button
entity: button.open_building_door
name: Open the door
icon: mdi:door-open
show_state: false
tap_action:
  action: perform-action
  perform_action: button.press
  target:
    entity_id: button.open_building_door
  confirmation:
    text: "Open the building door?"
```

Combine it with a camera card in a `vertical-stack` if you want the live view above the button.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| USB connects/disconnects in a loop | Bad cable (charge-only), or the board is rebooting. Try BOOT + RST, another cable, a direct USB port |
| Wi-Fi status code `6` / never connects | Wrong password, or the network is 5 GHz only |
| `sta is connecting, cannot set config` | Don't call `WiFi.begin()` repeatedly while a connection is in progress |
| Relay clicks at boot | Use a non-strapping GPIO (3, 4, 5, 6, 7, 10) |
| Relay is inverted (on at rest) | Your module is active LOW: swap `HIGH` and `LOW` in the sketch |
| Home Assistant button does nothing, serial monitor shows `Refus : 192.168.1.x` | Add that IP to the allow-list |
| Hundreds of compile errors such as "In function 'void loop()'" | The code was pasted inside the default `setup()` / `loop()` skeleton. Delete everything first |

## Security notes

- Keep the board on your **local network only**. Never forward its port on your router.
- The IP allow-list stops accidental or casual access, but IP addresses can be spoofed on a local network. Add a secret token if the network isn't fully trusted.
- Use DHCP reservations so that the allow-listed IPs stay valid.

## Ideas for improvement

- Secret token in the URL (`?key=...`) in addition to the IP allow-list
- Non-blocking relay timing (`millis()`) so the web server stays responsive during a press
- Cooldown between triggers to avoid repeated presses
- OTA updates, so you don't need to unplug the board to change the code
- `/status` endpoint and a Wi-Fi watchdog
- mDNS (`intercom.local`)
- Port to ESPHome for native Home Assistant integration

## License

MIT. Use it, adapt it, and share your intercom model if you get it working.
