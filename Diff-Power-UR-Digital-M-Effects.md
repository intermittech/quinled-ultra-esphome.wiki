Boards covered: [QuinLED Diff-Power Ultra Receiver Digital-Medium (Diff-Power-UR-Digital-M)](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M).

# Diff-Power-UR-Digital-M effects

A **QuinLED Diff-Power Ultra Receiver Digital-Medium (Diff-Power-UR-Digital-M)** drives a WS281x pixel strip. Besides passing the controller's pixel
stream through (WLED, an ESPHome addressable light), it can **make the pixels itself**: ESPHome says which effect, its
colours, speed, intensity and palette, with the [transition](#transitions-and-off) length, and the receiver renders the
frames. No pixel stream, no Wi-Fi traffic per pixel, the same picture on every receiver, a stored effect for when the
controller is away. The `ur_digital_m` light platform does it from ESPHome and Home Assistant; the command is
**PIXEL_FX** of the [QuinLED Ultra protocol](https://github.com/intermittech/quinled-ultra-protocol/wiki) (0.3).

Needs a [`ultra_line`](Ultra-Mode) line that is a [digital port](Diff-Power-UR-Digital-M-Port) (`digital:`, one receiver per
port, `num_boards: 1`) or a normal Ultra line with the receiver at any position ([chain mode](Diff-Power-UR-Digital-M-Chain)), on a
[Diff-Power port](Diff-Power-Ports), and a validated [descriptor](Diff-Power-Telemetry#identity-and-descriptors) declaring local pixel effects. The line's
[telemetry](Diff-Power-Telemetry) is optional: with it the light also shows what the receiver runs (see
[What the receiver reports](#what-the-receiver-reports)).

```yaml
external_components:
  - source: github://intermittech/quinled-ultra-esphome@main
    components: [ultra_line, diffpower, ur_digital_m]

ultra_line:
  - id: line1
    pin: GPIO16
    num_boards: 1
    digital:                # the receiver is in the strip's data path
    port: port1

light:
  - platform: ur_digital_m
    name: Garden strip
    board: 1                # the receiver (its place on the line)
    chip: ws2812b
    num_leds: 300
    color_order: GRB        # the chip's own order if left out
    default_transition_length: 1s
```

A full example: [`quinled-diff-power-ur-digital-m.yaml`](https://github.com/intermittech/quinled-ultra-esphome/blob/main/examples/quinled-diff-power-ur-digital-m.yaml).

## The light

| Option | |
|---|---|
| `board_type` | The receiver's MCU, which sets its effect list and its pixel limits (`num_leds`): `v203` (default, the CH32V203) or `v407` (the CH32V407); see [Effects, palettes and the catalogue](#effects-palettes-and-the-catalogue). Lights of one receiver must agree. |
| `chip` | `ws2812b` (V5 / 2020 and later, also WS2811 V2.2+), `ws2812b_classic` (before V5), `sk6812`, `sk6812_rgbw`, `ws2814` (RGBW, 24 V), `ws2805` (RGB + warm + cold white), `ws2815`. The chip sets the timing, the bytes per pixel and the default order. |
| `num_leds` | The strip's pixels per receiver, by `board_type`: `v203` at most **600** for a 3-byte chip, **500** for an RGBW chip and **400** for WS2805; `v407` **800** / **600** / **500** (the configuration is refused above it). |
| `color_order` | The wire order of the channels: `GRB`, `RGBW`, `WRGB`, ... each channel once; WS2805: `RGBWC` (W warm, C cold). |
| `auto_white` | The white of RGBW and RGBCCT strips from the colour: `accurate` (default; W taken out of R G B), `bright`, `off`. WS2805: `cold_white_share`. |
| `segment`, `segment_start`, `segment_length` | Up to four lights share a strip, each a pixel range (a higher segment is drawn over a lower one). Strip settings (chip, pixels, order, limits) must agree between them. |
| `reverse`, `mirror`, `lock` | Direction, mirroring; `lock`: a plain pixel stream from the controller doesn't take the strip back from this light. |
| `pixel_smoothing` | Smooth dimming of the strip's output (pixel smoothing CONFIG): `auto` (default) does the gamma and brightness at 16 bits and dithers the last bits at 50 frames a second or more (`max_fps`), in the channels at wire level 4 and up, so dim fades and sunsets have no visible steps; `round` only rounds; `dither` always dithers; `off` is the plain 8-bit path (an unquoted `off` works). One setting for the receiver: any one light of it may say it, the others leave it out or say the same. The descriptor declares the supported limits. The 50 frames and level 4 are bench items. |
| `max_fps`, `led_current`, `current_limit` | Frame rate cap (the default is 60; 0 = what the line allows); the LED current per channel at full and the strip's limit, for the receiver's [current limit](https://github.com/intermittech/quinled-ultra-firmware/wiki). |
| `virtual_offset`, `virtual_length` | An effect continuing over several strips: this strip starts at that pixel of a virtual strip. |
| `standalone`, `store_after` | What the receiver does without the controller, see [Standalone](#standalone). |
| `mode` | Where the receiver sits (pixel mode CONFIG): `stream` on a digital port, `chain` at any position of a normal Ultra line, `auto` (default) = the line decides; see [Diff-Power-UR-Digital-M chain mode](Diff-Power-UR-Digital-M-Chain#the-modes). |
| `exclusive_with` | Streaming lights on the same strip (a digital port), see [Streaming and local effects](#streaming-and-local-effects). |

## Effects, palettes and the catalogue

The light's effect list is the protocol's **catalogue** (`pixel_fx_catalogue.json`, in the
[protocol repository](https://github.com/intermittech/quinled-ultra-protocol)): Solid, Rainbow, Aurora, ... Each has an
id that is never reused. Every effect takes a [palette](https://github.com/intermittech/quinled-ultra-firmware/wiki/Palettes).
The [pixel effect list](https://github.com/intermittech/quinled-ultra-firmware/wiki/Effects) describes every effect's
**Effect default** look, what the whole palette colours, and the colour slots it still uses with a palette.
The list depends on the light's `board_type`:

| `board_type` | Effects | Palettes |
|---|---|---|
| `v203` (CH32V203) | 36 in the list; the receiver runs 35 of them (Pacifica, id 18, is left out of its firmware) | 31 |
| `v407` (CH32V407) | 114 (the same 36, plus ids 37-114) | 49 |

The list is generated at compile time, so a newer ESPHome component has newer effects; a
receiver whose firmware lacks one shows **Solid** instead and says so in the log. `catalogue_effects: false` leaves the
catalogue out; `effects:` adds your own ids (128-255, receivers with custom firmware):

```yaml
    effects:
      - ur_digital_m_fx:
          name: My effect
          fx: 130
```

ESPHome's own effects (`random:`, `lambda:`) also work: they run on the ESP32, not the receiver. Without an effect the
light shows **Solid**, its colour, with the receiver doing the fades.

## Speed, intensity, palette and the other colours

Each light provides **Speed**, **Intensity** (0–255), **Palette**, **Colour 2** and **Colour 3** by default.
**Effect default** gives each effect its designed look. **Colors 1-2-3** builds a palette from the light's
three colours; a named palette maps its whole 16-step sequence onto the effect. See [Palettes](https://github.com/intermittech/quinled-ultra-firmware/wiki/Palettes)
for the choices and how the selected palette is kept across effect changes.
The Home Assistant card's colour pickers follow the palette mode: Effect default shows the effect's colour
slots, Colors 1-2-3 shows all three, and a named palette shows only the slots it still uses with a palette
(for example, Background or Sparkle). The palette section applies to every pixel effect.
Colour 2 and Colour 3 are
text controls accepting exactly `#RRGGBB` (case-insensitive hex); invalid input changes nothing.
`controls: false` omits those five controls. **Custom 1** and **Custom 2** sliders are also enabled by default;
`custom_controls: false` omits them independently. Values persist across restarts and the existing light/device
naming rules apply. The light's colour is colour 1. Automations can set the same values with the action:

```yaml
on_press:
  - ur_digital_m.effect_params:
      id: garden_strip
      color_2: 0xFF8000
      color_3: [0, 64, 255]
      speed: 200
      palette: Ocean
```

A change keeps the effect running in phase (the receiver ramps the colours over 250 ms); a new effect starts new and
cross-fades from the old one. Choosing the running effect again (in Home Assistant) starts it over, which matters for the time-driven ones (Sunrise,
Sunset); the automatic renewal of the effect's start time every 20 days keeps the phase.

## Transitions and off

ESPHome's transition length goes to the receiver, which ramps brightness and colours **per frame**, whatever the
ESP32's loop is doing. An effect change cross-fades over the same length (the light's `default_transition_length` when the
call has none). **Off** is brightness 0 with the transition; the strip is then held dark (the receiver may save to flash
meanwhile, never visibly) and a Diff-Power port can go to standby after its turn-off period.

## Streaming and local effects

A strip shows one picture at a time. The streaming light of the same strip is an
[`ur_digital_m_stream`](Diff-Power-UR-Digital-M-Port) light (an ESPHome addressable light whose pixels go through the receiver;
all ESPHome effects work). List it in `exclusive_with`: switching one on switches the other off, and this light first
hands the strip back to the stream (the receiver changes inside a latch, only whole frames reach the strip). While a
local effect runs the hub sends no pixels; when it ends the stream restarts after the receiver's last frame. At boot this light wins when both come back on. A stream the controller starts
without telling ESPHome takes the strip only if no local effect is locked (`lock`) and the receiver's policy allows it.

## What the receiver reports

With the line's [telemetry](Diff-Power-Telemetry) the hub reads the receiver's page 0x11 (the same
[polling rules](Diff-Power-Telemetry), nothing extra on the strip): which effects and palettes its firmware has, and its
state. The light's **Local effect status** shows e.g. `Local: Aurora, 30.0 fps, load 12 %`, with the current limiter's
scale and late frames when they happen (on a normal Ultra line `Off` when no effect runs, and a
[Line status](Diff-Power-UR-Digital-M-Chain#what-it-reports) entity besides). Without telemetry the light works the same but doesn't
know which effects the receiver has. Capabilities and limits come from the validated descriptor;
PIXEL_FX addresses its output and segment explicitly. **Pixel count** stays unknown after reconnect until the
descriptor is back. For detected/configured/used counts and the current model, see
[Digital current calibration](Diff-Power-UR-Digital-M-Calibration).

## Standalone

`store_after: 30s` stores the light's effect on the receiver 30 s after the last change (once, never visibly), and
`standalone:` says when it runs without the controller: `power_on` (the strip is quiet for 2 s after power-up),
`on_signal_loss` (with `signal_loss_timeout`), `stream_wins` (a controller's stream takes the strip back). Without
`standalone:`, the stream is all the strip shows.

## Sync

The receiver's effect clock comes from the line's headers: while a local effect runs, the digital port sends a header
(a command, a poll or a NOP) at least once a second, whatever the `refresh_interval`; on a normal Ultra line every frame
has one. Receivers that got the same command render the same picture at the same host time, within about 0.1 ms.

## Not yet / limits

- Not yet verified on real hardware: still to be confirmed on the first boards.
- YAML limits by `board_type`: `v203` 600 RGB, 500 RGBW or 400 five-channel addresses, `v407` 800 / 600 / 500; runtime limits and
  supported features come from the board's descriptor.
- DDP / E1.31 / Art-Net input, audio-reactive effects and 2D matrices stay with WLED or MoonLight streaming.
