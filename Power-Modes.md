# Power modes and pre-wake

A QuinLED Diff-Power sender's [port](Diff-Power-Ports) can also be powered for reasons other than its lights: its power mode (`Standby`,
`During dark`, `Always on`) and a pre-wake ahead of a command. The mode `Off` keeps a port unpowered whatever its
lights do (see [Off](#off-working-on-the-strips)).

## The power mode and the dark window

| Mode | |
|---|---|
| `Standby` | Sleep after the turn-off period; wake on a command (~1.7 s) or a pre-wake. |
| `During dark` | Powered from `dark_before` before sunset to `dark_after` after sunrise, so lights react at once in the evening and at night. The rest of the day it behaves like `Standby`. |
| `Always on` | Always powered. Once every light on the port is dark and their turn-off periods are over (when `Standby` would power it off), after a light was lit, the port is switched off for at least 2 s and on again, once per dark period, so the sender checks its load again. |
| `Off` | Never powered, whatever its lights do: for working on the strips. |

**Where the sunrise and sunset come from:**
- **Home Assistant** (with `api:`): its sun entity's `next_rising` and `next_setting` (`sun_entity`, default
  `sun.sun`), one subscription for all ports. Home Assistant sends them on each connection and whenever they move on,
  so the YAML needs no coordinates, only a time (`time:`, for example `platform: homeassistant`).
- **ESPHome's sun** (`sun_id`): computed on the ESP32 from its latitude and longitude. With Home Assistant it is the
  backup; without Home Assistant it is the source.
- **The time now:** `time_id`, else the sun's time source, else the only `time:` component (with several, name one
  with `time_id`).

**How the window works** (once a minute, at a mode change, and when new sun times arrive):
- **From Home Assistant's times:** dark from `dark_before` before the next sunset, and up to `dark_after` after the
  last sunrise. While the next sunrise comes before the next sunset, it's night: dark until that sunrise, and `dark_after` after it.
  By day, the last sunrise is taken as the next one less 24 h. That is off by the sunrise's drift from one day to the
  next, which over a year is at most 1 minute at the equator, 3 at 52° N and 4 at 65° N (checked against the sun's elevation).
  In polar day or night it's simply never or always dark.
- **These times stay in use** while both are there and neither is more than 10 min past: a Home Assistant restart or a Wi-Fi
  drop changes nothing (the times stay right until a sunrise or sunset passes). If they are missing or stale, ESPHome's sun takes
  over when there is a `sun_id`; otherwise `time_unknown` decides. Each change of source is logged once ("During dark: the
  sunrise / sunset from Home Assistant").
- **From ESPHome's sun:** it's dark when the sun is below the horizon at any time from `dark_after` ago to
  `dark_before` ahead (the ends, and the solar midnight between them). There is no midnight boundary, each offset can be up to 12 h,
  and at the poles it is simply always or never dark.
- **Until the ESP32 has a valid time,** `time_unknown` decides (default: powered). The options:
  [Configuration](Diff-Power-Ports#configuration).
- **The power mode select** offers `During dark` when the port has a source: Home Assistant (`api:` and a time) or a
  `sun_id`. If `During dark` is stored but the port has no source any more (the YAML changed), the port uses the YAML's `power_mode`.
- **When the window ends,** the port stays powered through its turn-off period, as after a light.

Without Home Assistant, or as its backup (a sunrise / sunset even while Home Assistant has been away for a day):

```yaml
time:
  - platform: sntp
    id: sntp_time

sun:                                 # ESPHome's sun component: the place
  id: home_sun
  latitude: 52.1
  longitude: 5.1

diffpower:
  - id: port1
    # ...
    power_mode: during_dark
    sun_id: home_sun
```

## Off: working on the strips

Choose `Off` in the port's **power mode** select (on the port's device page in Home Assistant, under Configuration: it
isn't on the dashboards). The port's 55 V goes off and stays off until another mode is chosen:
- **Off now:** a powered port gets its planned power-off notice at once (no `min_on_time` wait) and its enable goes
  off about 200 ms later; a port that is waking has its enable switched off at once (its boards had no frame yet).
  The port's power state shows `Off` (`Off (no board)` without a board), its receivers `Port off`. A `Connection
  lost` stops being a problem.
- **Nothing powers it:** not its lights, a pre-wake (the Wake button, `diffpower.wake`: dropped, not kept for later), a
  current calibration (skipped, logged), a firmware update (refused: "failed: its Diff-Power port's power mode is
  Off"; one that runs stops), or a board plugged in.
- **Light commands still work in Home Assistant:** a light keeps the state it was given (it shows on), but nothing
  reaches the strips. Commands aren't queued: when another mode is chosen, the port follows that mode and the lights as
  they are then, as if a light had been switched on in `Standby`. **Turn its lights off first** if they shouldn't come
  on when the work is done. Nothing from before `Off` carries over: no turn-off period, no pre-wake, no wake asked for.
- **It survives a reboot and a power cut:** the select stores `Off` on the ESP32's flash at once (other modes are
  stored within ESPHome's `flash_write_interval`), and a port restored `Off` gets no power at boot.
- **Automations that set the power mode** (such as the Home Assistant blueprint "power mode by presence") take a port
  out of `Off` like a person would: leave ports you work on out of them, or switch them off for the work.

In the YAML, `power_mode: "off"` starts a port `Off` (a port not in use yet); the select overrides it.

## Pre-wake on motion

`diffpower.wake` powers ports ahead of a command: people are near, the lights aren't on yet. Give it ports, lights
(that is, their ports: each one must be on a port, otherwise the configuration check says so), or both. Without a light turning on,
the port goes back to standby after `timeout` (default 2 min, at least `min_on_time`, at most 24 h). A light that does
turn on keeps it powered through its own turn-off period.

From a motion sensor on the ESP32:

```yaml
binary_sensor:
  - platform: gpio
    pin: GPIO33
    name: Hall motion
    on_press:
      - diffpower.wake:
          lights: [hall_strip]
          timeout: 2min
```

From Home Assistant (any motion sensor): press the port's **Wake** button (each port has one: `wake_timeout`, default
2 min; each press from then on). A template button with `diffpower.wake` still works for another timeout.

```yaml
# Home Assistant: automations.yaml
- alias: Hall motion wakes port 3
  triggers:
    - trigger: state
      entity_id: binary_sensor.hall_motion
      to: "on"
  actions:
    - action: button.press
      target:
        entity_id: button.diff_power_sender_port_3_wake
```
