Boards covered: [Dig2Analog-Plus-5ch](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch).

# Installation

Add the components to your ESPHome YAML:

```yaml
external_components:
  - source: github://intermittech/quinled-ultra-esphome@main
    components: [ultra_line, dig2analog_plus]          # the Analog-M: ur_analog_m; + ultra_analog_strip for strip effects
```

- **Pin a version:** replace `@main` with a release tag or a commit hash for reproducible builds.
- **Updates:** ESPHome re-downloads the components at most once a day. Add `refresh: always` next to `components:`
  to fetch the latest on every build.
- **Requirements:** ESPHome 2026.x, an ESP32 with RMT (ESP-IDF ≥ 5.3, which ESPHome brings along). Tested on the
  ESP32 classic; see [Development](Development) for other chips.
- **Boards:** QuinLED Dig2Analog-Plus-5ch boards switch to Ultra by themselves when they see Ultra frames (their
  default protocol mode is auto). Boards forced to WS2805 / WS2915 come back with
  [`switch_boards_to_ultra`](Ultra-Board-Settings#boards-forced-to-ws2805--ws2915).

## The examples' basics

The [examples](https://github.com/intermittech/quinled-ultra-esphome/tree/main/examples) set these, and a lighting
controller should have them too, with their values in `secrets.yaml` (see `secrets.example.yaml`):

```yaml
api:
  encryption:
    key: !secret api_encryption_key
  reboot_timeout: 0s          # never reboot the lights for a missing Home Assistant (the default: after 15 min)
ota:
  - platform: esphome
    encryption:                # uploads use the api encryption key
wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password
  ap:                         # the fallback hotspot, with a password
    password: !secret fallback_ap_password
time:                         # (a controller with Diff-Power ports' During dark)
  - platform: homeassistant
  - platform: sntp            # the time also after a reboot while Home Assistant is down
```

**Once the gear is installed:** press each port's **Commission** button (on the line's device in Home Assistant,
under Configuration) to check its board, its 55 V, its receivers and its cable. When the installation is final, press
**Finalize** (see [Commissioning](Commissioning)).

## WS2805 / WS2915 lines in the same configuration

The `ws2915` component for WS2805 / WS2915 boards (and the Dig2Analog-Plus-5ch in WS mode) lives in
[esphome-ws2915-ws2805](https://github.com/intermittech/esphome-ws2915-ws2805). Both can be used side by side:

```yaml
external_components:
  - source: github://intermittech/quinled-ultra-esphome@main
    components: [ultra_line, dig2analog_plus]
  - source: github://intermittech/esphome-ws2915-ws2805@main
    components: [ws2915]
```

Each data line takes RMT memory; see "Several data lines" in [Ultra line options](Ultra-Line-Options).

## Local copy

To work on the components, clone the repository and point ESPHome at the folder:

```yaml
external_components:
  - source:
      type: local
      path: ../components     # relative to your YAML file
    components: [ultra_line, dig2analog_plus]
```
