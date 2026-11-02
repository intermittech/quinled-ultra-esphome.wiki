Boards covered: [Dig2Analog-Plus-5ch](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch), [Diff-Power-UR-Analog-M](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Analog-M), [Diff-Power-UR-Digital-M](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M).

# Ultra board settings

The settings of a Dig2Analog-Plus-5ch line's boards in [Ultra mode](Ultra-Mode). They are host-managed:
ESPHome sends them to every board at boot and keeps repeating them. The boards hold them in RAM only (except
[`boot_protocol`](#boot-protocol)). In the WS2915 / WS2805 modes, a board's own stored settings apply again.

```yaml
ultra_line:
  id: ultra
  pin: GPIO16
  num_boards: 2
  pwm_frequency: 25kHz          # 2.2 kHz - 100 kHz; the presets (below) give the cleanest bit depth
  dithering: "on"               # on, off_at_low_levels, off
  dither_threshold: 1.0%        # where off_at_low_levels switches
  dim_floor: skip               # skip, clamp, off: what happens below the shortest clean pulse
  # min_pulse: 100ns            # 50 ns - 1 us; not given: each board's own (see below)
  pulse_skip_rate: 2kHz         # 2kHz (default) or 1kHz: see below
  stagger: adaptive_spread      # off, fixed, fixed_spread, adaptive, adaptive_spread (default; see below)
  signal_loss: hold             # hold (last output target), off, fade_off, scene
  signal_loss_timeout: 3s
  feedback_channel: red         # identify blinks on: red, all, off
  # boot_protocol: ultra        # stored on the boards, see below
  # trip_retries: 10            # after a trip: retries (0 never, forever), stored on the boards, see below
  # trip_retry_interval: 1s     # 1 s - 255 s apart
  power_limit:
    channel_current:            # what the strips draw per channel at 100 %
      default: 2A
      ch4: 4A
      ch5: 4A
    max_channel_current:        # per channel, at most its own ceiling (Dig2Analog-Plus-5ch: R / G / B 3 A, W 5 A)
      red: 3A
      green: 3A
      blue: 3A
      white1: 5A
      white2: 5A
    max_board_current: 8A       # per board (below its fuse)
```

The current settings (`power_limit:`, `trip_retries`, `trip_retry_interval`), the boards' current sense and the
[current calibration](Ultra-Current#current-calibration): [Ultra current](Ultra-Current).

## PWM presets

A `pwm_frequency` within 0.5 % of a board preset uses that preset; any other value uses the
exact period.
| kHz | 2.197 | 3.107 | 4.395 | 6.215 | 8.789 | 12.43 | 17.58 | 20 | 25 | 30 | 35.16 | 40 | 50 | 70.31 | 100 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| native bits | 16.0 | 15.5 | 15.0 | 14.5 | 14.0 | 13.5 | 13.0 | 12.8 | 12.5 | 12.2 | 12.0 | 11.8 | 11.5 | 11.0 | 10.5 |

Dithering adds the missing bits at the higher frequencies.

- **Which one:** 25 kHz (the default) is above the audible range; lower presets give more native bits.
  See [PWM frequency and load](Ultra-Current#pwm-frequency-and-load).
- **From Home Assistant:** a select with the presets and a camera mode:
  [below](#home-assistant-camera-mode-pwm-frequency-and-stagger).

## Minimum pulse and pulse-skip rate

- **`min_pulse`:** the shortest pulse / off-time a board makes. Not given: each board keeps its own, the firmware's
  default (Dig2Analog-Plus-5ch rev 0.4: 100 ns, can be set down to 50 ns; the other boards 200 ns) or what it stored.
- **`pulse_skip_rate`:** below the minimum pulse (`dim_floor: skip`) a board sends fewer full-size pulses; this is how
  slow their pattern may repeat. `1kHz` reaches about half the lowest level of `2kHz` (25 kHz, 100 ns: 0.010 % vs
  0.024 %). From 64 kHz PWM up the slowest rate is the PWM frequency / 64 (100 kHz: 1.56 kHz). Below 4.39 kHz the
  16-bit dither needs 2 periods, so `2kHz` plays the PWM frequency / 2 below 4 kHz (3.1 kHz preset: 1.55 kHz).
  ESPHome logs each board's slowest rate (`pulse skipping 2000 Hz (slowest 1554 Hz)`). A board whose descriptor lacks the SKIP_RATE flag (firmware before 0.7.2) stays at 2 kHz.

## Stagger

The channels never switch on at the same moment.
- **`fixed`:** the three PWM timers run a third of a period apart.
- **`adaptive`:** the board moves the second and third timer to the phases with the least supply ripple
  current for the colour mix it is showing. It does this gradually, so nothing is visible.
  - With `power_limit:` the `channel_current` values are the weights; otherwise the board assumes 3 A for R/G/B
    and 5 A for the whites. Boards with current sense use their measured channel currents.
- **`fixed_spread` / `adaptive_spread` (default)** (`spread` also works): `fixed` / `adaptive`, and every PWM
  period also gets its own length, within ±6 % of the set frequency, in a pseudo-random order.
  - Each PWM harmonic spreads over several receiver bandwidths, which lowers conducted emissions above ~1 MHz.
  - Brightness stays exact, because every period gets its own duty.
  - The average frequency is unchanged.
  - `adaptive_spread` is the default. The other modes stay available, for example to compare on the bench.

## Signal loss

With `"off"` or `fade_off`, a board switches its lights off when no frame reached it for
`signal_loss_timeout` (a cut cable, the ESP32 without power). With `scene` it fades each light to its
[stored signal-loss level](Ultra-Lights#power-on-levels) instead, with its fade-in; a light without one holds.
Protocol 0.3 sends separate stored power-on and signal-loss selectors. Wi-Fi or Home Assistant
going away doesn't count by itself: the ESP32 keeps sending.
- ESPHome's own restarts do count: an OTA upload, and the reboot after api / wifi `reboot_timeout` (15 min without
  Home Assistant by default). Where the lights must stay on, set `reboot_timeout: 0s` under `api:` and `wifi:`, or
  keep `signal_loss: hold`.
- With a [firmware `update:`](Ultra-Firmware-Updates#signal-loss) entity the line is quiet for 2.1 s after each port update: the
  timeout must then be at least 2.1 s (the configuration check says so).
- When frames return, normal targets and host effect samples resume. A receiver holds or fades on signal loss;
  it does not continue generating analog effects without the hub.
- At rest the hub sends a frame every `refresh_interval`; it must be at most half the timeout, so one lost frame
  doesn't switch the lights off. The configuration check says when it isn't.

## Boot protocol

The one setting the boards store (in flash, written only when it differs). Not given: the boards
keep what they have; new boards are on `auto`.
- `auto`: the board recognises WS2805, WS2915 and Ultra, and starts with the protocol it used last.
- `ultra`: Ultra only; WS data is ignored.
- `ws2805` / `ws2915`: for boards you move to a WS controller. They take effect from the board's next power-up and
  the board then ignores Ultra frames. On an Ultra line it shows the first bits of every frame as colours, and the
  boards after it get nothing usable. To switch it back, see
  [Boards forced to WS2805 / WS2915](#boards-forced-to-ws2805--ws2915).

## Boards forced to WS2805 / WS2915

A board set to `ws2805` / `ws2915` (with `boot_protocol`, a config frame or its [console](https://github.com/intermittech/quinled-ultra-firmware/wiki/Console)) ignores Ultra frames, so
the hub can't change its settings. `ultra_line.switch_boards_to_ultra` reaches it with the board's own WS
config frame "protocol = Ultra".
- It sends that frame in both formats, WS2805 and then WS2915, because the hub can't know which one the boards use.
- Then it sends the start-up preamble and everything again.
- Afterwards the boards store `boot_protocol`: `auto` (the default) or `ultra`.

```yaml
button:
  - platform: template
    name: Switch boards to Ultra
    icon: mdi:swap-horizontal
    entity_category: config
    on_press:
      - ultra_line.switch_boards_to_ultra:
          id: ultra
          boot_protocol: auto   # what the boards store afterwards: auto (the default) or ultra
```

- It takes 10 short WS frames, then the preamble: about 30 ms for 4 boards, 160 ms for 10.
- Every board that takes it blinks its acknowledge pattern.
- Boards set to WS2915 first flash for a few milliseconds: they show the WS2805 frames as colours.
- Boards already in Ultra mode ignore it. It never makes a board in `auto` lock to a WS protocol.
- It is never sent by itself (at boot, for example). Use it once, after moving boards from a WS controller.
- **Limit:** a board in Ultra mode takes the first 256 bits of every frame for itself, so the WS boards behind it get
  the frames cut at the wrong place and stay as they are. The same goes for boards behind a board of the other WS
  format. Pressing again doesn't help, and neither does a power cycle. Switch such a board on its own: put it first
  on the pin, or use a WS controller (`ws2915.send_config`, see
  [QuinLED boards](https://github.com/intermittech/esphome-ws2915-ws2805/wiki/QuinLED-Boards#board-settings-in-ws-mode)) or its console.

## Runtime changes
With `api:`, Home Assistant can change the main ones per board, kept across reboots: the action
`set_receiver_setting` (on any line), and on Diff-Power receivers their Settings text shows them
([Controller settings](Controller-Settings)).
Settings can be changed at runtime per board (`board` as in YAML: 1 = the first board after the controller;
`-1` = all boards; `0` or a board the line doesn't have changes nothing and logs a warning). They are sent at once, and
nothing is written to the boards' flash:

```yaml
button:
  - platform: template
    name: Identify board 1
    on_press:
      - lambda: id(ultra).identify(1);    # blinks the identify pattern (id(ultra).identify(1, false) stops it)
select:
  - platform: template
    name: PWM frequency
    options: ["4.4 kHz", "25 kHz", "100 kHz"]
    optimistic: true
    set_action:
      - lambda: |-
          static const float hz[] = {4394.5f, 25000.0f, 100000.0f};
          auto i = id(pwm).index_of(x);
          if (i.has_value()) id(ultra).set_pwm_frequency(-1, hz[*i]);
    id: pwm
```
Setters: `set_pwm_frequency(board, hz)`, `set_dithering(board, 0|1|2)`, `set_dither_threshold(board, fraction)`,
`set_boot_protocol(board, 0..3)` (0 auto, 1 WS2915, 2 WS2805, 3 Ultra; stored on the board),
`set_dim_floor(board, 0|1|2)`, `set_min_pulse(board, ns)`,
`set_stagger(board, 0..4)` (0 off, 1 fixed, 2 fixed_spread, 3 adaptive, 4 adaptive_spread),
`set_signal_loss(board, 0..3)` (3 scene), `set_signal_loss_timeout(board, ms)`, `set_feedback_channel(board, 0|1|2)`,
`set_trip_retries(board, count, interval s)` (count 255 = forever; stored on the board),
`set_channel_current(board, channel 0-4, A)`, `set_max_channel_current(board, channel, A)`,
`set_max_board_current(board, A)`. Others: `identify(board, on)`, `show_version(board)` (below),
`calibrate_current(board, duty %)` (boards with current sense; duty 0 = the 25/50/75/100 % test),
`calibrate_boards({boards}, duty %)`, `resync()` (sends everything again, e.g. after swapping a board).

## Firmware version

Each board can blink its firmware version on its feedback channel (red at 25 %):

```yaml
button:
  - platform: template
    name: Show board firmware versions
    entity_category: diagnostic
    on_press:
      - ultra_line.show_version: ultra     # every board; or with  board: 2  just one
```
How to read it:
- **3 fast;**
- **then major, minor and patch,** each as a value code: n + 1 blinks, long = 5, short = 1, 1.2 s apart;
- **then the pre-release:** alpha 1 short, beta 2 short, rc 3 short.

Example: 0.6.0-beta.1 = 3 fast · 1 short · 1 long 2 short · 1 short · 2 short.

With several boards, one at a time is easier to read. The board's console also prints its version (`version`, `status`).

## Home Assistant: camera mode, PWM frequency and stagger

Most people set `pwm_frequency`, `dithering` and `stagger` once in the YAML and never touch them again. To switch them
from Home Assistant (for example while filming), a template switch and template selects calling the setters are
enough; `-1` means every board on the line:

```yaml
globals:
  - id: pwm_hz                              # the PWM frequency select's value (camera mode goes back to it)
    type: float
    initial_value: "25000.0f"
switch:
  - platform: template
    id: camera_mode
    name: Camera mode
    icon: mdi:camera
    entity_category: config
    optimistic: true
    restore_mode: RESTORE_DEFAULT_OFF       # after a reboot of the ESP the last choice is sent again
    turn_on_action:
      - lambda: |-
          id(ultra).set_pwm_frequency(-1, 50000.0f);   // preset 50 kHz: banding <= 0.24 % at 1/120 s
          id(ultra).set_dithering(-1, 1);              // off at low levels ...
          id(ultra).set_dither_threshold(-1, 0.03f);   // ... below 3 %: no dither ripple there
    turn_off_action:
      - lambda: |-
          id(ultra).set_pwm_frequency(-1, id(pwm_hz)); // back to the PWM frequency select
          id(ultra).set_dithering(-1, 0);              // and the values in ultra_line:
          id(ultra).set_dither_threshold(-1, 0.01f);
select:
  - platform: template
    name: PWM frequency
    icon: mdi:pulse
    entity_category: config
    options: ["2.197 kHz", "3.107 kHz", "4.395 kHz", "6.215 kHz", "8.789 kHz", "12.43 kHz", "17.58 kHz", "20 kHz",
              "25 kHz", "30 kHz", "35.16 kHz", "40 kHz", "50 kHz", "70.31 kHz", "100 kHz"]   # the board presets
    initial_option: "25 kHz"                # as pwm_frequency in ultra_line:
    optimistic: true
    restore_value: true
    on_value:                               # also runs at boot with the restored option
      - lambda: |-
          id(pwm_hz) = atof(x.c_str()) * 1000.0f;      // "12.43 kHz" -> 12430 Hz: that board preset
          if (!id(camera_mode).state)
            id(ultra).set_pwm_frequency(-1, id(pwm_hz));
  - platform: template
    name: Stagger
    icon: mdi:sine-wave
    entity_category: config
    options: ["off", "fixed", "fixed_spread", "adaptive", "adaptive_spread"]   # index = stagger mode 0-4
    initial_option: "adaptive_spread"
    optimistic: true
    restore_value: true
    on_value:                               # also runs at boot with the restored option
      - lambda: id(ultra).set_stagger(-1, i);
```

- **Camera mode** raises the PWM frequency to 50 kHz and turns dithering off below 3 %, where its slow ripple
  (~2 kHz) can show up as faint banding on video. The price is coarser native steps at the very low end (one step is
  ~0.7 % of the light at 5 % brightness), so very slow fades down there can show small steps; switch it off again
  afterwards. Switched off, it goes back to the PWM frequency select's value.
- **PWM frequency:** the board's 15 presets (the [preset table](#pwm-presets)). The setter takes the
  frequency from the option's label. While camera mode is on, the select only remembers the choice.
- **Stagger:** the option's index is the stagger mode (0 off ... 4 adaptive_spread, see [Stagger](#stagger)).
- The setters change the boards' RAM only. After the ESP reboots, `restore_mode` / `restore_value` send your last
  choice again; without them the YAML values apply.
