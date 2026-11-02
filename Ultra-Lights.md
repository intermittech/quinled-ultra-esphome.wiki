Boards covered: [Dig2Analog-Plus-5ch](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch).

# Ultra lights

The lights of a Dig2Analog-Plus-5ch line in [Ultra mode](Ultra-Mode): their channels and options, dim to
warm, and what a board shows at power-up. The light platform is the board's: `dig2analog_plus` for a
Dig2Analog-Plus-5ch, `ur_analog_m` for a Diff-Power-UR-Analog-M (the same options; its telemetry:
[Diff-Power telemetry](Diff-Power-Telemetry)).

## Channels and options

One light uses 1-5 channels of one board, given by role. The roles decide the ESPHome light type:

| Channels | Light type |
|---|---|
| `channel` (or `white` alone) | monochromatic |
| `cold_white`, `warm_white` | CCT (cwww) |
| `red`, `green`, `blue` | RGB |
| + `white` | RGBW |
| + `cold_white`, `warm_white` | RGBCCT (rgbww) |

- **Board:** `board` is the board's position on the line, counted like `num_boards`: `1` (the default) is the
  first board after the controller, `num_boards` the last. `board: 0` is refused (boards count from 1).
- **Channels:** `1`–`5` are the board terminals CH1–CH5. `ch1`–`ch5` and `r/g/b/w1/w2` also work.
- **Lights per board:** up to 5, each channel used once. A light you remove from the YAML is cleared on its board
  too (its channels go dark, its stored power-on scene is cleared), also when the board stayed powered.
- **Light options:** everything an ESPHome light has works: `gamma_correct` (0: linear), `default_transition_length`,
  `flash_transition_length`, `restore_mode`, `color_interlock`, `constant_brightness`, the color
  temperatures, `effects` (see [Ultra effects](Ultra-Effects)), automations.
- **Transitions** run on the board for up to 4.66 h; a longer one ends after 4.66 h there.
- **Output options:** what usually sits on an output is set on the light, as one value or per channel:
  - `min_power`
  - `max_power`
  - `zero_means_zero`

## Dim to warm

Like a filament bulb: the light gets warmer as it dims. The board computes it every 1 ms from the brightness, so
transitions, fades and effects warm up and cool down smoothly, without anything being sent. For lights with cold and
warm white:

```yaml
light:
  - platform: dig2analog_plus
    name: Living room
    output_id: living_room_out
    board: 1
    red: 1
    green: 2
    blue: 3
    warm_white: 4
    cold_white: 5
    cold_white_color_temperature: 6500 K
    warm_white_color_temperature: 2700 K
    dim_to_warm:                       # or just: dim_to_warm: true
      warm_color_temperature: 2000 K   # at the bottom of the dimming range (default: the warm white LED's)
      red_assist: 25%                  # RGBCCT only: red (+ a little green) below 2700 K
```

- **At full brightness** the light shows the colour temperature you set (in HA as usual). Dimming moves it towards
  `warm_color_temperature`, evenly in mireds.
- **`red_assist`:** a CCT strip can't get warmer than its warm white LED. On an RGBCCT strip the red channel (with a
  quarter of it on green) takes it further, up to `red_assist` × the warm white level at the bottom. This only
  happens while the light's RGB part is off.
- **`constant_brightness`** and the power limit work as without it.

**Set points.** Instead of `warm_color_temperature` you can give the curve yourself: up to 4 points of brightness and
colour temperature, written as anywhere in ESPHome (`2700 K`, `2700K` or `370 mireds`):

```yaml
    dim_to_warm:
      red_assist: 30%                  # needed for points warmer than the warm white LED (RGBCCT only)
      points:
        - brightness: 100%
          color_temperature: 2700 K
        - brightness: 20%
          color_temperature: 2200 K
        - brightness: 1%
          color_temperature: 1800 K
```

- The board goes from point to point evenly in mireds, every 1 ms. Below the lowest point it holds that point's
  temperature.
- **Home Assistant's colour temperature:**
  - Without a 100 % point, it is the temperature at full brightness, and the curve runs from it to your points.
  - With a 100 % point, the points set the whole curve.
  - Either way the light never gets colder than the colour temperature set in HA, so that setting still works as a
    "this warm or warmer" limit.
- **Limits:**
  - Points must lie between `cold_white_color_temperature` and `warm_white_color_temperature`; warmer only with
    `red_assist` on an RGBCCT light.
  - Each brightness can be used once, and it must be above 0 %.
  - Up to 4 points: that's what fits in the board's options next to the rest.

**Why a light option and not an effect.** ESPHome effects stop when the light turns off and aren't active again after
the next turn-on, and each light has one active host effect. Dim to warm behaves like `constant_brightness`: a property of
the fixture. It also works together with the [`ultra_*` effects](Ultra-Effects) (`ultra_candle` + dim to warm makes a nice flame). To
switch it from Home Assistant, add a template switch:

```yaml
switch:
  - platform: template
    name: Living room dim to warm
    optimistic: true
    restore_mode: RESTORE_DEFAULT_ON
    turn_on_action:
      - lambda: id(living_room_out).set_dim_to_warm(true);
    turn_off_action:
      - lambda: id(living_room_out).set_dim_to_warm(false);
```

## Power-on scene

By default a board stays dark after power-up until ESPHome is running and sends its state, which takes a few seconds
with Wi-Fi. With `power_on_scene: true` the board stores the state the light will come back in and shows it about
30 ms after power-up, like a plain dimmer (150 ms after a [firmware update](Ultra-Firmware-Updates), until the boards have confirmed it):

```yaml
light:
  - platform: dig2analog_plus
    name: Kitchen
    board: 1
    cold_white: 1
    warm_white: 2
    restore_mode: RESTORE_DEFAULT_OFF   # the board shows the last state
    power_on_scene: true
```

- **Which state:** the one ESPHome restores, following `restore_mode`:
  - `RESTORE_DEFAULT_OFF` / `RESTORE_DEFAULT_ON`: the last state;
  - `RESTORE_AND_ON`: the last colours, on;
  - `ALWAYS_ON`: the boot state, from `initial_state:` if you give one.
  - `ALWAYS_OFF` (ESPHome's default) and `RESTORE_AND_OFF` are always dark, so they give an error.
- **Take-over:** each light on its own, when ESPHome's first state for it arrives: it fades from the scene to
  ESPHome's restored state. The stored SCENE fade specifies fade-in to the level; normal SET transitions
  control subsequent targets. If both states are the same, nothing changes.
- **Flash:** the board stores the scene in its own flash, 5 s after a change, within a write budget. That is at most
  96 writes a day on average, with bursts written at once: ≥ 36 years even if an automation changes the light all
  day. ESPHome itself saves its state every `flash_write_interval` (1 min by default), so right after a change the
  two can differ; the take-over then fades between them.
- Lights without the option are not part of the scene, and a scene that an earlier configuration stored for their
  channels is cleared. Boards in WS mode can store a scene too, see [QuinLED boards](https://github.com/intermittech/esphome-ws2915-ws2805/wiki/QuinLED-Boards#board-settings-in-ws-mode).

## Power-on levels

`power_on_level` selects a fixed brightness/colour at power-up. `signal_loss_level` selects the separate stored
signal-loss level. Both accept the same brightness/colour fields and `fade` (default 300ms, maximum 1s):

```yaml
    power_on_level:
      brightness: 60%
      color_temperature: 2700 K
      fade: 300ms
    signal_loss_level:
      brightness: 20%
      color_temperature: 2700 K
      fade: 500ms
```

Use `red`, `green`, `blue` for RGB, `white` for RGBW, or `cold_white` / `warm_white` as appropriate for the light.
Colours left out are zero; with no colour fields all channels default to full level. Colour temperature must be
within the light's configured range; `color_interlock` requires either RGB or white values.
A fixed power-on level and the restore-following `power_on_scene` are alternative choices for one light.

Protocol 0.3 sends separate power-on and signal-loss SCENE selectors. `fade` controls fade-in to each
stored level; `signal_loss: scene` uses the signal-loss level. These fixed levels run on the receiver;
[analog animations](Ultra-Effects) require the hub.
