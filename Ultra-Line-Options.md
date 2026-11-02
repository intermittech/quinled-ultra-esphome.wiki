Boards covered: [Dig2Analog-Plus-5ch](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch).

# Ultra line options

The options of a `ultra_line:` line (one data pin and its Dig2Analog-Plus-5ch boards): its timing, long
chains, several lines, a power supply and its diagnostics sensors.

## Options

| Option | Default | |
|---|---|---|
| `refresh_interval` | 200ms | a frame at least this often: keeps the boards' clocks in step and repeats the current state |
| `effect_rate` | 20 | sampled SET targets/s per light, 1–20; each light may override it ([effects](Ultra-Effects)) |
| `start_delay` | auto | how far ahead commands start, so every board and every copy starts together; see [Start delay](#start-delay) |
| `repeats` | 3 | copies of every command, so a corrupted frame loses nothing |
| `power_supply` / `power_on_delay` | — / 100ms | see [Power supply](#power-supply) |
| `port_type` | from the line | `diff_power` (a Diff-Power port, at most 8 receivers) or `d2a_pin` (a Dig2Analog-Plus-5ch data pin, at most 50 boards); see [Long chains](#long-chains) |
| `line_rate` | — | the line's speed and its step-down, see [Per-port line step-down](#per-port-line-step-down) |
| `bit0_high` / `bit0_low` | 300 / 950 ns | the '0' at 800 kbit/s |
| `bit1_high` / `bit1_low` | 950 / 300 ns | the '1' at 800 kbit/s |
| `reset_time` | 500 µs | the processing gap after each frame (at least 500 µs, at most 800 µs; the boards' descriptors may need more) |
| `rmt_symbols` | 192 (ESP32, S2, S3, P4), 96 (C3, C5, C6, H2) | RMT memory per line, see [Several data lines](#several-data-lines) |
| `use_dma` | – | ESP32-S3 / P4 only |

## Long chains

Each board passes the data on without re-timing, so the small change in pulse width at every board adds up. The
number of boards a line may chain therefore depends on its port, the line's `port_type:`:

| Port | `port_type` | Boards | Speed |
|---|---|---|---|
| QuinLED Diff-Power port (RS-485) | `diff_power` | up to **8** receivers | 800 kbit/s; slower only by [step-down](#per-port-line-step-down) |
| Dig2Analog-Plus-5ch data pin | `d2a_pin` | up to **50** boards | by board count: 1–20 boards 800, 21–34 600, 35–50 200 kbit/s |

- **In WS mode** (the [`ws2915:` component](https://github.com/intermittech/esphome-ws2915-ws2805), not Ultra) a
  Dig2Analog-Plus-5ch data pin takes up to 10 boards: [chain length in WS mode](https://github.com/intermittech/quinled-ultra-firmware/wiki/WS-Modes-And-Config-Frames#chain-length-in-ws-mode).
- **Where a board may sit:** anywhere in a chain. The receivers mix freely on a Diff-Power port: Analog-Medium and
  Digital-Medium ([chain mode](Diff-Power-UR-Digital-M-Chain#where-it-sits)), several of each, up to 8; a ninth is
  refused. A [digital port](Diff-Power-UR-Digital-M-Port) keeps one receiver.
- **Not given:** `diff_power` for a line with telemetry, a Diff-Power `port:`, a `digital:` port or a Diff-Power
  Ultra Receiver light; otherwise `d2a_pin`. The configuration check refuses more boards than the port takes.
- **A pin above 20 boards** needs a complete all-Ultra inventory: `line_rate: inventory_complete: true` (only QuinLED
  Ultra boards on the pin, no pixels after them), `bootloader_profile_mask` with that speed's profile, and a
  `descriptors:` file for every board, or `every_board_descriptor:` (one file for every board of a pin of one model).
- A pin never steps down on its own; `line_rate: initial_profile:` can only make it slower than the table. If a
  board's firmware lacks the speed, the line stays at 800 kbit/s, logs an error and shows why in the optional
  `line_speed` text sensor:

```yaml
text_sensor:
  - platform: ultra_line
    ultra_line_id: ultra
    line_speed:
      name: Ultra line speed
```

| Boards / speed | 10 / 800 | 20 / 800 | 34 / 600 | 50 / 200 |
|---|---|---|---|---|
| Frame (with the 500 µs gap) / frames per second | 3.8 ms / ~265 | 7.0 ms / ~140 | 15 ms / ~65 | 65 ms / ~15 |

- **Commands per board:** one per frame. The host effect budget also limits each light to at most 20 new targets/s;
  see [effect traffic budget](#effect-traffic-budget).
- **Cables:** keep the cables between Dig2Analog-Plus-5ch boards short (a few metres); long runs add to the pulse-width
  change. A Diff-Power segment may be 1–100 m.
- **An ESP32 (classic)** carries one or two 50-board lines next to Wi-Fi; for more, an ESP32-S3 / P4.
- The speed table comes from the forwarding path's worst-case figures; a bench check of the real per-board change on
  prototypes is pending.

## Several data lines

- Each line takes `rmt_symbols` of the RMT's memory: 8 × 64 symbols on an ESP32, 4 × 48 on an ESP32-S3 / P4,
  2 × 48 on a C3 / C6.
- The default 192 fits 2 lines on an ESP32. For 3-4 lines use `rmt_symbols: 128`, for more `64` (or `use_dma: true`
  on one line of an S3 / P4: only the RMT's last channel has DMA).
- The configuration check adds up all lines (and other RMT transmitters) and says when they don't fit.

With [Diff-Power telemetry](Diff-Power-Telemetry) on several lines (a UART each, or shared):
[Several lines with telemetry](Diff-Power-Telemetry#several-lines-with-telemetry). Up to 16 lines on an ESP32-P4:
[PARLIO lanes](PARLIO).

## Start delay

A board gets one command per frame, so a change to several lights of one board reaches it over
several frames. With `start_delay: auto` (the default) ESPHome starts every command far enough ahead for that: the
frame that may be on the wire, a frame for each command one change can give the fullest board, the commands still
waiting, and a little slack. A change gives each light its state; effects send paced SET targets, and a light with [`power_on_scene`](Ultra-Lights#power-on-scene) its scene. Commands that come close together (a
Home Assistant light group, a scene, an automation: one call per light) share one start, also across data lines, so
they all start at the same moment, and an effect stops exactly when its light's fade begins. A fixed `start_delay`
(up to 1 s) replaces this; then lights of one board can start a few frames apart.

## Power supply

With `power_supply:`, the supply is requested while any light is on or still fading out. Active host effects also hold a
Diff-Power port powered during zero-output samples.
After it really switched on, the boards' state is sent again after `power_on_delay`, so fade-ins that ran in
the dark are replayed. Give the supply `enable_time: 0ms`, as with `ws2915:`. On a QuinLED Diff-Power sender, put
the line on its port instead (`port:`): standby at 4.5 V, the board detection, pre-wake, the [dark window](Power-Modes). See
[Diff-Power ports](Diff-Power-Ports).

## Diagnostics

Optional sensors per line, to check a large installation (nothing is measured or shown unless configured):

```yaml
sensor:
  - platform: ultra_line
    ultra_line_id: ultra
    update_interval: 60s            # the default
    frame_rate:
      name: Ultra frames per second
    queue_peak:
      name: Ultra queue peak
    memory_peak:
      name: Ultra memory peak
    frame_build_time:
      name: Ultra frame build time
    rmt_underruns:
      name: Ultra RMT underruns
  - platform: debug                 # ESPHome's own: the ESP32's lowest free heap
    min_free:
      name: Heap free (lowest)

debug:
```

| Sensor | |
|---|---|
| `frame_rate` | frames per second: 1000 / `refresh_interval` at rest, ~15 on a busy 50-board pin (200 kbit/s) |
| `queue_peak` | the most commands waiting for one board since the last update; if it keeps growing, the line can't keep up |
| `memory_peak` | the line's heap at its highest since the last update: boards, lights, effect steps and the queues |
| `frame_build_time` | the longest frame build since the last update (µs); small next to a frame (65 ms at 50 boards) |
| `rmt_underruns` | frames the RMT ran out of data in, since boot (the boards drop them; also logged as a warning). Counting costs ~1 µs per RMT refill. If it rises: `use_dma: true` (S3 / P4) or a larger `rmt_symbols` |

## Light changes in the log

Each line logs what a light change sends (`ultra_line`, nothing per frame). A board gets at most one line a second:
the changes of a dragged slider are merged into one line, with the latest values. A group or scene (changes a few ms
apart) also gives one line per board.

| Level | Line | When |
|---|---|---|
| INFO | `board 1 (dig2analog_plus): R 100 % G 0 % B 0 % W1 0 % W2 0 %, transition 1.0 s -> GPIO16, 800 kHz` | a change goes out: the board's channels as it weighs them (brightness x colour, before its gamma), the transition, the pin and line speed; `; the board's power_limit may lower them` with a [`power_limit`](Ultra-Current); `; 12 changes coalesced` |
| INFO | `board 1 on GPIO16: target reached, 202 frames in 1.0 s` | the change was sent and its transition is over (or `superseded by an effect`); a change that replaced it first says `; the previous change superseded after 0.4 s, ...` in its own line |
| WARN | `GPIO16: changes can't go out yet: <reason>` | once per reason, until a change gets through: an update session holds the line, the port's power mode is Off, a current calibration, the receiver stopped answering, the port still waking or the power supply not on (after 3 s), the receivers not ready, a line speed change |
| WARN | `GPIO16: board 2 has no descriptor: ...`, `no board 8 on this line ...`, `the change is kept while a strip is shown` | a change that can't go out for one board, or is dropped |
| INFO | `GPIO16: boards 1-3 have no return channel: the log shows what is sent; delivery can't be confirmed` | once at boot, on a pin whose boards don't answer (a Dig2Analog-Plus-5ch pin, a port without [telemetry](Diff-Power-Telemetry)) |
| DEBUG | `GPIO16: no change for 60 s; 300 frames in the last 60 s (5.0/s), last frame 0.2 s ago, 800 kHz` | every 60 s while nothing changes, so a silent line shows |

ESPHome's own `[light]` lines stay as they are. Steps of ESPHome's own effects are not logged one by one.

## Effect traffic budget

The hub paces [analog effects](Ultra-Effects), strip pixels and partition effects per light.
`effect_rate` is 1–20 SETs/s, default 20 on the hub; a light may override that default.
Sampled effects reserve at most **30% of the line's SET capacity**, computed from the board count and actual
frame duration at the current profile. All configured analog lights contribute to demand, even when idle.
When demand exceeds capacity, all requested rates scale by the same factor; mixed rates retain their proportions.
This is a scheduling budget, not a guarantee that every requested sample is transmitted.

| Profile (kbit/s) | 30% capacity: 1 board | 3 boards | 8 boards |
|---|---:|---:|---:|
| 800 | 333.33 SETs/s | 584.42 | 764.33 |
| 600 | 289.58 | 475.18 | 594.35 |
| 400 | 230.77 | 348.84 | 415.22 |
| 200 | 142.86 | 193.13 | 217.00 |

For 40 configured lights on eight boards requesting 20 Hz, the sample intervals are 53 / 68 / 97 / 185 ms
at those profiles. The newest pending target wins. Each streamed sample goes out once without refresh;
the next repairs loss. Fades span the actual sample interval. Startup, replay, configuration and ordinary
commands have their own traffic; commissioning commands retain normal repeats.

## Per-port line step-down

The forward data profile is independent of the [telemetry reply baud rate](Diff-Power-Telemetry#how-it-works).
Each port observes coherent interval `LINK_STATS` CRC counters. Profiles are 800 / 600 / 400 / 200 kbit/s
(IDs 0 / 1 / 2 / 3). Automatic changes take **one step down** and **never step up automatically**.

| `line_rate:` key | Default | Meaning |
|---|---|---|
| `automatic_step_down` | true | enable CRC-driven requests |
| `window` | 5s | evaluation window, 1–60s |
| `minimum_frames` | 32 | minimum valid + CRC-bad frames in a window, 1–65535 |
| `error_ratio` | 1% | bad / (valid + bad) must be strictly above this ratio |
| `bad_windows` | 3 | consecutive bad windows before requesting a slower profile, 1–255 |
| `inventory_complete` | false | explicit assurance that every physical node is inventoried |
| `bootloader_profile_mask` | 1 | common qualified bootloader profiles (bits 0–3) |
| `path_distortion_ns` | 65535 | measured/qualified path bound; unknown blocks slower profiles |
| `initial_profile` | 0 | configured profile ID; still subject to admission |

Stale snapshots or gaps over 2 s, duplicate epochs, overflow, unlocked/wrong-profile reports and mixed-boot
data cannot justify a change. A good or insufficiently populated window clears the consecutive-bad count.
A receiver can also ask for a lower rate (its fresh, coherent `LINK_STATS` report's RATE_REQUEST flag): the hub
decides and takes the same one step. Each receiver has a `rate_request` diagnostic, disabled by default.

On a Diff-Power port slower profiles require a complete physical inventory, descriptors for every board,
common application and bootloader profile support, and a qualified `path_distortion_ns`. One-way boards need exported
descriptor sidecars (`descriptors: [{board: 1, file: receiver-descriptor.bin}]`); without a validated descriptor
their command slots remain NOP. Do not infer capability from a board name or firmware version.

The hub drains transmissions and return windows before changing profile, drops reservations for the previous
profile, then reacquires and resynchronizes. Calibration and updates hold profile changes.
[PARLIO](PARLIO) lanes sharing a clock step down together: every lane must admit the candidate and drain;
the group requires a qualified 40 MHz clock. Per-lane PARLIO rates are not available.
The optional [`line_speed`](#long-chains) text sensor reports the rate and the admission/reacquisition reason. Manual requests
(`id(line).request_line_profile(profile_id)`) remain subject to the same admission checks.
