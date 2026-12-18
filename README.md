# ESP32 CO2 Monitor

[ESPHome](https://esphome.io/) firmware for a CO2, temperature and humidity monitor. It shows readings on a 2.9" three-color e-paper display and sends them to Home Assistant.

![CO2 monitor](docs/device.jpg)

## Features

- Large CO2 reading, shown in red at 800 ppm and above
- Temperature and humidity in a side column
- Current date and Wi-Fi signal bars in the top bar
- E-paper redraws every 5 minutes, or sooner if CO2 changes by 100 ppm or more (no more often than every 2 minutes)
- Home Assistant entities: CO2, temperature, humidity, Wi-Fi signal, IP address, and a calibration button
- Built-in web UI on port 80, and a fallback Wi-Fi hotspot if the configured network can't be reached

## How it works

### Readings

- The SCD41 reports CO2, temperature and humidity every **30 s**. Home Assistant gets every reading.
- Wi-Fi signal strength is sampled every **30 s** for the signal bars.
- The date comes from NTP (SNTP). There's no clock on screen on purpose: with refreshes up to 5 minutes apart, it would usually be stale.

### When the screen redraws

A three-color e-paper refresh takes several seconds and flashes the panel, so the display redraws only when one of these triggers fires:

| Trigger | When | Condition |
|---|---|---|
| Boot | Once, right after startup | Always - shows `---` until the first reading arrives |
| Boot poll | Every 5 s | Until both a CO2 value and the date have been drawn, then it does nothing |
| First NTP sync | When the time is first received | Only if the date isn't on screen yet |
| Periodic | Every 5 min | After the first CO2 value has been drawn |
| CO2 jump | On each new CO2 reading | CO2 differs by **>= 100 ppm** from the value on screen **and** >= 2 min since the last draw |

```mermaid
flowchart TD
    BOOT([Power on]) --> D1[Draw: --- placeholder]
    D1 --> POLL{"Every 5 s:<br/>CO2 or date ready<br/>but not drawn?"}
    POLL -- yes --> DRAW
    POLL -- no --> POLL
    NTP([First NTP sync]) --> DATE{Date already drawn?}
    DATE -- no --> DRAW
    DATE -- yes --> SKIP([Skip])
    T5([Every 5 min]) --> DRAW
    SCD([New CO2 reading every 30 s]) --> JUMP{"CO2 moved >= 100 ppm from shown value<br/>and >= 2 min since last draw?"}
    JUMP -- yes --> DRAW
    JUMP -- no --> SKIP
    DRAW[[Redraw e-paper]]
```

### What gets drawn

The layout is 296x128 in landscape: a top bar with the date and Wi-Fi bars, a large CO2 value on the left, and temperature over humidity on the right.

| CO2 (ppm) | Color | Font |
|---|---|---|
| < 800 | Black | Large (84 px) |
| 800 - 999 | **Red** | Large (84 px) |
| >= 1000 | **Red** | Smaller (70 px), so 4 digits fit |

| Normal (632 ppm) | High (1306 ppm) |
|---|---|
| ![Normal CO2: black, large font](docs/device.jpg) | ![High CO2: red, smaller font](docs/device-high-co2.jpg) |

| Wi-Fi signal (dBm) | Bars |
|---|---|
| > -60 | 4 |
| -60 to -70 | 3 |
| -70 to -80 | 2 |
| <= -80 | 1 |

```mermaid
flowchart LR
    V[CO2 reading] --> A{"< 800 ppm?"}
    A -- yes --> B[Black, large font]
    A -- no --> C{"< 1000 ppm?"}
    C -- yes --> R1[Red, large font]
    C -- no --> R2[Red, smaller font]
```

## Parts

| Part | Notes |
|---|---|
| ESP32 dev board (ESP32-WROOM-32, `esp32dev`) | Any classic ESP32 DevKit |
| [Sensirion SCD41](https://sensirion.com/products/catalog/SCD41) breakout | Photoacoustic NDIR CO2 sensor, also measures temperature and humidity. I2C address `0x62` |
| WeAct Studio 2.9" e-paper module, black/white/red | 296x128, SSD1683 controller, SPI |
| Jumper wires, USB cable, enclosure | |

## Wiring

```mermaid
flowchart LR
    subgraph SCD41["SCD41 (I2C)"]
        S_VCC[VCC]
        S_GND[GND]
        S_SDA[SDA]
        S_SCL[SCL]
    end
    subgraph ESP["ESP32 DevKit"]
        V33[3V3]
        GND[GND]
        G18[GPIO18]
        G19[GPIO19]
        G13[GPIO13 / MOSI]
        G14[GPIO14 / CLK]
        G5[GPIO5]
        G17[GPIO17]
        G16[GPIO16]
        G4[GPIO4]
    end
    subgraph EPD["WeAct 2.9in e-paper (SPI)"]
        E_VCC[VCC]
        E_GND[GND]
        E_SDA[SDA / DIN]
        E_SCL[SCL / CLK]
        E_CS[CS]
        E_DC[D/C]
        E_RES[RES]
        E_BUSY[BUSY]
    end
    S_VCC --- V33
    S_GND --- GND
    S_SDA --- G18
    S_SCL --- G19
    V33 --- E_VCC
    GND --- E_GND
    G13 --- E_SDA
    G14 --- E_SCL
    G5 --- E_CS
    G17 --- E_DC
    G16 --- E_RES
    G4 --- E_BUSY
```

| Module | Module pin | ESP32 pin |
|---|---|---|
| SCD41 | VCC | 3V3 |
| SCD41 | GND | GND |
| SCD41 | SDA | GPIO18 |
| SCD41 | SCL | GPIO19 |
| E-paper | VCC | 3V3 |
| E-paper | GND | GND |
| E-paper | SDA (DIN / MOSI) | GPIO13 |
| E-paper | SCL (CLK) | GPIO14 |
| E-paper | CS | GPIO5 |
| E-paper | D/C | GPIO17 |
| E-paper | RES | GPIO16 |
| E-paper | BUSY | GPIO4 |

Both modules run on 3.3 V. The e-paper's "SDA/SCL" labels are SPI data and clock, not I2C.

## Setup

1. Install ESPHome:

   ```sh
   pip install esphome    # or: brew install esphome
   ```

2. Clone the repo and download the fonts. Font files aren't included in the repo for licensing reasons: third-party fonts stay with their authors and their own licenses. See [fonts/README.md](fonts/README.md).

   ```sh
   git clone https://github.com/yuriipolishchuk/esp32-co2-monitor.git
   cd esp32-co2-monitor
   curl -L -o fonts/DSEG7Classic-Bold.ttf \
     https://github.com/keshikan/DSEG/raw/master/fonts/DSEG7-Classic/DSEG7Classic-Bold.ttf
   ```

3. Create your secrets file:

   ```sh
   cp secrets.yaml.example secrets.yaml
   openssl rand -base64 32   # paste the output as api_encryption_key
   ```

   Then fill in your Wi-Fi credentials and passwords. `secrets.yaml` is gitignored, so your values stay out of the repo. See [Secrets](#secrets) for what each one does.

4. Set `altitude_compensation` in `co2mon01.yaml` to your altitude. It's set to `1300m`, and CO2 readings drift if this is wrong.

## Secrets

| Secret | Purpose | If left out |
|---|---|---|
| `wifi_ssid`, `wifi_password` | Joins your Wi-Fi network | Required. Without them the device can't reach Home Assistant or get the time |
| `api_encryption_key` | Encrypts traffic to Home Assistant. Only clients with the key can connect | Anyone on your network can read the sensors and press the calibration button |
| `ota_password` | Required to flash firmware over Wi-Fi | Anyone on your network can install their own firmware |
| `ap_password` | Protects the fallback hotspot | Anyone nearby can join it and change the Wi-Fi settings |

The web UI on port 80 has no login. Add `auth:` under `web_server:` if you want one.

## Flashing

### First flash (USB)

1. Connect the ESP32 over USB. If no serial port shows up, install the USB-to-serial driver for your board (CP210x or CH340).
2. Find the port:

   ```sh
   ls /dev/cu.usb*      # macOS
   ls /dev/ttyUSB*      # Linux
   ```

3. Build and flash:

   ```sh
   esphome run co2mon01.yaml --device /dev/cu.usbserial-0001
   ```

   If upload fails with "Failed to connect", hold the **BOOT** button on the board until it starts writing.

The first build takes a few minutes, because it downloads the toolchain and fonts.

### Later updates (over Wi-Fi)

Once the device is on your network, flash over the air:

```sh
esphome run co2mon01.yaml --device co2mon01.local
```

If mDNS doesn't resolve, use the device's IP address instead.

### Logs

```sh
esphome logs co2mon01.yaml --device co2mon01.local
```

### Browser alternative

To flash without installing ESPHome locally, build a binary with `esphome compile co2mon01.yaml`. Then flash `.esphome/build/co2mon01/.pioenvs/co2mon01/firmware.factory.bin` from Chrome or Edge using [web.esphome.io](https://web.esphome.io/).

## Home Assistant

Home Assistant usually discovers the device on its own. If it doesn't, go to **Settings → Devices & services → Add integration → ESPHome**, enter `co2mon01.local`, and use the `api_encryption_key` from `secrets.yaml`.

## Calibration

The SCD41 runs automatic self-calibration, which assumes the sensor sees fresh air (about 400 ppm) at least once a week. To calibrate manually, put the device outdoors or by a wide-open window for 10 minutes or more. Then press **SCD41 Calibrate to fresh air (400ppm)** in Home Assistant.

## Fallback hotspot

If the device can't join Wi-Fi, it starts an access point called `Co2Mon01 Fallback Hotspot`. The password is `ap_password` from `secrets.yaml`. Connect to it and enter new Wi-Fi credentials on the captive portal page.

## License

[MIT](LICENSE). Fonts are not covered - they're distributed by their authors under their own licenses (see [fonts/README.md](fonts/README.md)).
