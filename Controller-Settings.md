# Controller settings from Home Assistant

What a controller with [Diff-Power telemetry](Diff-Power-Telemetry) lets you change from Home Assistant without
editing the YAML: the lines' telemetry options, the [Diff-Power ports](Diff-Power-Ports)' times, and each receiver's
[board settings](Ultra-Board-Settings).

## How they behave

- **Config entities:** on the controller's device or the port's, in the config category, so they stay off the
  automatic dashboards.
- **Applied at once** to everything they cover.
- **Kept on the ESP32 across reboots.**
- **A changed YAML default wins once.** Each choice is stored with the YAML value it was made against. When you change
  that value in the YAML and install, the new YAML value applies and the stored choice is dropped. The next change in
  Home Assistant is stored again.
- **Compile-time options stay read-only:** `diagnostics` is shown as Telemetry diagnostics.

## The controller's

Made once, with the first `ultra_line` line that has `telemetry:`. Each applies to **every** telemetry line of
the controller, starting from the first line's YAML value (lines whose YAML differs keep theirs until you change it).

| Entity | Type | Range | YAML option it starts from |
|---|---|---|---|
| Telemetry update rate | select | `fast`, `normal`, `slow` | `update_rate` |
| Adaptive reply rate | switch | on / off | `adaptive_rate` |
| Load warning | number | 50-100 %, step 5 | `load_warning` |
| Load problem | number | 50-100 %, step 5 | `load_problem` |
| Load problem time | number | 0-600 s | `load_problem_time` |
| Port limit | number | 0.5-10 A | `port_limit` |
| Dip warning | number | 50-90 % | `dip_warning` |
| Commission min voltage | number | 50-99 % | `commission_min_voltage` |
| Supply rating | number | 0-10000 W (0: not set) | `supply_rating` |
| Telemetry diagnostics | text, diagnostic | `full`, `basic`, `none` (per line when they differ) | `diagnostics` (read-only) |

- **Supply rating:** what the supply feeding the ports can deliver. Nothing in ESPHome uses it: it's for the
  dashboards' headroom.
- **Leaving them out:** `settings: false` under the first line's `telemetry:`.
- **What each one does:** [Diff-Power telemetry](Diff-Power-Telemetry#what-it-needs), [Commissioning](Commissioning).

## The Diff-Power ports'

| Entity | Where | Range | YAML option it starts from |
|---|---|---|---|
| Turn-off period | each port (`<port> turn-off period`, or on its `device_id`) | `min_on_time`-1440 min | `standby_after` |
| Wake timeout | each port | `min_on_time`-1440 min | `wake_timeout` |
| Dark before sunset | the controller (every port) | 0-720 min, step 5 | the first port's `dark_before` |
| Dark after sunrise | the controller (every port) | 0-720 min, step 5 | the first port's `dark_after` |

- **The keys:** `standby_after_number: false` / `wake_timeout_number: false` on a port leave its own out.
- **The dark offsets:** they come with the first port that has a dark window (Home Assistant's sun or `sun_id`).
  `settings: false` on that port leaves them out.
- **Per light:** a light's own `standby_after` stays as in the YAML.
- See [Power modes](Power-Modes).

## Each receiver's

Lean on purpose: one text per receiver and one action for all of them, not an entity per setting and receiver.

### The Settings text

A diagnostic text on each receiver (`<port> R<k> settings` without a `device_id`), shown by default. Its settings as
`key=value` pairs, one space apart:

```
pwm=25k dither=on stagger=adaptive_spread loss=hold loss_timeout=3s limit=2.0A retries=10 retry_interval=1s dtw=on
```

| Key | Values | YAML |
|---|---|---|
| `pwm` | a [preset](Ultra-Board-Settings#pwm-presets) `2.197k` … `100k`, or the exact Hz (`31250`) | `pwm_frequency` |
| `dither` | `on`, `off_at_low_levels`, `off` | `dithering` |
| `stagger` | `off`, `fixed`, `fixed_spread`, `adaptive`, `adaptive_spread` | [`stagger`](Ultra-Board-Settings#stagger) |
| `loss` | `hold`, `off`, `fade_off`, `scene` | [`signal_loss`](Ultra-Board-Settings#signal-loss) |
| `loss_timeout` | `0.5s`-`60s` | `signal_loss_timeout` |
| `limit` | the user current limit, `2.0A`, or `none` | `max_board_current` ([Ultra current](Ultra-Current)) |
| `retries`, `retry_interval` | `0`-`254` or `forever`; `1s`-`255s`. `board`: not sent, the board keeps its own | `trip_retries`, `trip_retry_interval` |
| `dtw` | per light: `on`, `off`, `n/a` (no `dim_to_warm:` in its YAML) | a light's [`dim_to_warm`](Ultra-Lights#dim-to-warm) |

- **Per light:** `dtw` lists one value per light in board order, joined by `|` (`dtw=on|n/a`).
- **Its length:** within 255 characters.

### The action `set_receiver_setting`

With `api:` the controller has one action for every line. Home Assistant shows it as
`esphome.<device>_set_receiver_setting`.

| Argument | |
|---|---|
| `port` | The line: its telemetry `name` (`Port 1`), its `id`, or `all`. |
| `receivers` | Positions from 1 (`[1, 3]`); empty: every board of the line. |
| `key` | A key above, or `reset` (back to the YAML's values). |
| `value` | As in the text; units optional (`25 kHz`, `25k`, `25000`; `3s`, `3`; `2.0A`, `2`). |

```yaml
action: esphome.living_room_controller_set_receiver_setting
data:
  port: Port 1
  receivers: [1, 2]
  key: stagger
  value: adaptive
```

- **A mistake** changes nothing and logs a warning that says what was wrong and what it takes. The Settings text
  shows what is in effect.
  - Covered: an unknown key or line, a value out of range, a receiver position the line doesn't have, `dtw` on a receiver without a `dim_to_warm:` light.
  - For example: `set_receiver_setting on Port 1: loss_timeout '2min' isn't valid: 0.5s-60s`.
  - A bad key or value gives one warning, not one per receiver.
  - A position the line doesn't have is skipped; the other receivers in the list still get the setting.
- **Kept and sent again:** the choices are kept on the ESP32, one record per line, per board position.
  - Board settings are host-managed: the hub sends them at boot and keeps repeating them.
  - So a receiver that restarts, is power-cycled or is replaced gets them again by itself.
- **On the board's flash:** `retries` / `retry_interval` are also stored on the board.
- **In a lambda:** `id(line).set_receiver_setting(board, "key", "value")` (board 1 = the first, as in YAML; -1: every board).
- **Not here:** the warm end and red assist of dim to warm, the fixed power-on and signal-loss levels, the dither
  threshold, `min_pulse`, `dim_floor` and the channel currents stay in the YAML (or [the setters](Ultra-Board-Settings#runtime-changes)).
- **Cost:** about 160 B of the ESP32's RAM per receiver (the configuration check counts it), and some 17 KB of flash
  with the action.

## Descriptor and line settings

Receiver settings use protocol 0.3 scoped CONFIG fields. The hub validates the receiver's
[descriptor](Diff-Power-Telemetry#identity-and-descriptors) and its limits before sending settings;
the applied-value CRC represents accepted values. Unsupported capabilities are not guessed from board IDs.
Fixed [power-on and signal-loss levels](Ultra-Lights#power-on-levels) are separate stored scene selectors,
with fade-in semantics. Analog effects run on the [hub](Ultra-Effects).

The port's **line profile** diagnostic shows the forward data rate and the reason for a blocked or pending change.
CRC thresholds and qualification are YAML [line-rate options](Ultra-Line-Options#per-port-line-step-down);
**Adaptive reply rate** controls only the UART return baud rate.
Digital lights provide [Colour 2 / Colour 3 and custom controls](Diff-Power-UR-Digital-M-Effects#speed-intensity-palette-and-the-other-colours).

## The event log

What the dashboards' event log lists comes from the histories of entities that exist anyway:

| Event | Entity |
|---|---|
| A port woken, in standby, off | its Power state ([Diff-Power ports](Diff-Power-Ports)) |
| A receiver lost or back | its Status (`No answer`) |
| A receiver replaced | its Position and UID (`2 · UID 9C02`, shown by default) |
| A calibration | its Last calibrated, Calibration |
| A commissioning run | `<port> commissioning` |
| A firmware update | the line's update entity |
| A supply dip | its Supply note, Status `Supply dips` |
