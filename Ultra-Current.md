Boards covered: [Dig2Analog-Plus-5ch](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch), [Diff-Power-UR-Analog-M](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Analog-M), [Diff-Power-UR-Digital-M](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M).

# Ultra current: sense, calibration, limits

What the QuinLED Dig2Analog-Plus-5ch boards do with their current: the `power_limit:` and trip settings (in the
[board settings](Ultra-Board-Settings) YAML), the input current sense, the current calibration, and PWM frequency under
load.

## Board current sense

Boards with the input current sense measure their own input current and use it on
the board for protection, the limit and automatic dimming. The board [console](https://github.com/intermittech/quinled-ultra-firmware/wiki/Console)'s `status` shows it. They can't report it
to ESPHome or Home Assistant (the data line is one-way). Reporting back is for Diff-Power receivers
(see [Diff-Power telemetry](Diff-Power-Telemetry)).
- `max_board_current` then holds the **measured** current: every channel of the board is dimmed by the same factor,
  so colours stay the same. `channel_current` can be left out (only `max_board_current` under `power_limit:`); the
  board's own rating (8 A) is the default and the maximum.
- A short on a channel switches the board's outputs off within ~0.2 ms, an overload a little later; then the board
  retries `trip_retries` times (default 10, `0` never, `forever`), `trip_retry_interval` apart (default 1 s). After
  the last retry the outputs stay off until the light changes (a new command) or the board's power is cycled, and 60 s
  without a trip starts the count again. The boards store the policy (written only when it changes); leave both out
  to keep theirs.
- **The board limit in effect** is the lowest of:
  - the board's rating (8 A);
  - `max_board_current`;
  - the PWM frequency's own limit (none at the moment, see [PWM frequency and load](#pwm-frequency-and-load));
  - the fuse.
- **Each channel's own ceiling**, separate from the board limit: on the Dig2Analog-Plus-5ch rev 0.4, R, G and B are 3 A,
  W1 and W2 are 5 A (the board as a whole: 8 A); on the Diff-Power-UR-Analog-M, 3 A or 5 A depending on its assembly. With `channel_current`
  given, `max_channel_current` holds each channel; leave a channel out (or 0) for its ceiling. A value above a
  channel's ceiling is a config error (`esphome config` names the channel); the board would cut it to the ceiling.
- **"No limit needed":** when everything connected at 100 % can't reach that limit (known after a calibration, or
  learned), the limiter never engages. The board's console `status` shows the limit, where it comes from, and the
  connected load.
- Boards without current sense ignore the calibration and keep estimating from `channel_current`.

## Digital current calibration

[Diff-Power-UR-Digital-M calibration](Diff-Power-UR-Digital-M-Calibration) is an explicit receiver-button test,
with descriptor/feature checks, automatic address count and coherent model reads. It does not use an entered
strip rating. Analog scheduled calibration and discovery do not start digital tests. Counts refer to addressable
pixels/groups; geometry stays configured. Digital Power model JSON is v2, with signed aggregate bus-input idle
current counted once. Unavailable/default models require a labelled fallback, never a zero-watt prediction.

## Current calibration

Each board measures what is connected to every channel. **Run it after installing the
boards or changing what is connected** (a strip added, removed or swapped); nothing runs it by itself.
- **The test, per board:** all its channels off (the zero), then each channel alone at 25, 50, 75 and 100 %.
  - Each level waits 15 ms for the supply to settle, then averages 30 ms, so it reads within 1 % even behind a slow
    supply.
  - The four points per channel capture supply / cable sag at full power and strips with their own regulators.
  - The board stores them (they survive power cuts and [firmware updates](Ultra-Firmware-Updates)) and uses them for its limit, its
    per-channel current estimate and its [stagger](Ultra-Board-Settings#stagger).
- **What you see, per pin** (one `ultra_line:` line):
  1. The whole pin fades to dark (0.3 s). Receiver transitions and host effects keep
     advancing underneath, just not shown.
  2. One board after the other, in chain order, flashes its channels: 25 → 100 %, about 1.3 s each, ~1.4 s per
     board. Only one board's test channel is ever on.
  3. The pin fades back (0.3 s) to what it would show now, host effects still advancing.
- **How long** (per pin, ~1.4 s per board):

  | Boards | 1 | 4 | 10 | 25 | 50 |
  |---|---|---|---|---|---|
  | Time | ~2 s | ~6 s | ~15 s | ~36 s | ~72 s |

- **Other pins keep running normally.**
  - Each pin calibrates on its own; two pins may run at the same time.
  - Pressing the button again while its pin runs does nothing (logged). A receiver's own button joins the run instead
    (see [From Home Assistant](#from-home-assistant)).
- **The extra load on the supply:** one channel of one board at up to 100 %, while the rest of the pin is dark.
  - That is less than the pin's normal load whenever its lights were on.
  - With a [`power_supply:`](Ultra-Line-Options#power-supply) the hub switches it on for the run.

```yaml
button:
  - platform: template
    name: Calibrate current
    entity_category: config
    on_press:
      - ultra_line.calibrate_current:
          id: ultra
          # boards: [1, 3]      # test only these (1 = the first board; the whole pin still goes dark)
          # level: 25%          # one level only (~0.35 s per board); default all = 25/50/75/100 %
  - platform: template
    name: Cancel calibration    # the pin fades back at once
    entity_category: config
    on_press:
      - ultra_line.cancel_calibration: ultra
```

**The ESPHome log** shows the progress. The data line is one-way, so the hub knows its commands went out, not what
each board measured: "commands sent", not a confirmed result (Diff-Power Ultra receivers report theirs: see
[From Home Assistant](#from-home-assistant)).

```
[I][ultra_line]: Current calibration on GPIO16: 4 of 4 board(s), 25/50/75/100 %, ~5 s; the pin goes dark, other pins run on
[I][ultra_line]: Current calibration on GPIO16: test sent to board 1 (1 of 4)
...
[I][ultra_line]: Current calibration on GPIO16: commands sent to 4 board(s) in 4.8 s (not confirmed: the boards keep their results); the pin fades back
```

For a progress sensor: `id(ultra).calibration_running()`, `calibration_board()` (1 = the first board; 0 while none runs), `calibration_step()` (1-based) and
`calibration_count()`.

- **If something goes wrong:**
  - **A board misses its command** (a disturbed data line): it simply isn't tested and the next board starts on
    time. Run it again for that board with `boards: [k]`.
  - **The ESP restarts mid-run:** the boards fade back by themselves after the run's length + 10 s.
  - **Cancel:** the pin fades back at once; a board in the middle of its test finishes it (≤ 1 s).
- **Between tests** the boards keep refining their model from what they show (invisible). Without any test they learn
  it all that way, given some variety in colours.
- **The hub can also run it by itself** with `current_calibration:` under `ultra_line:`. It is off unless
  configured, and it isn't needed: the connected load only changes when you change it.
  - Options: `on_boot`, `interval` (10 min - 30 days), `only_when_off` (default true), `boards`.

### From Home Assistant

- **The Dig2Analog-Plus-5ch** can't send anything back (its data line is one-way): Home Assistant sees no
  calibration results, only that a run was started and how far its commands got. Use a button as above.
- **Diff-Power receivers** (with [Diff-Power telemetry](Diff-Power-Telemetry)) have buttons of their own,
  in the config category (off the automatic dashboards), enabled:
  - **`<port> calibrate current`:** the whole line, every receiver (as `calibrate_current` without `boards`).
  - **A receiver's Calibrate current:** that receiver only, all its channels. The whole line still goes dark
    (~2 s): one test channel on at a time. Pressed while its line runs, the receiver joins the run (tested after
    the others; up to 4 receivers, and not into a one-level run).
  - Refused while the port's power mode is `Off` (logged). In standby the port wakes for the run.
- **What the receiver shows** (see [Telemetry entities](Telemetry-Entities#per-receiver)):
  - its Status `Calibrating` from the press until the run is over;
  - then its result, read right after the run: Calibration (`OK`, `Stopped: a trip`, `Stopped: the current limit`,
    `Stopped: a supply dip`, `Not taken: no load`, `Not taken: no change`), Current model (`Calibrated`, `Learned`, `No model`: what its currents and estimates
    come from) and Last calibrated (when its last complete test ended).
  - A stopped test stores nothing. Neither does a complete test without a load (no output drew 20 mA) or without a
    change of the current. The calibration before it stays in use, and Last calibrated keeps its date.
  - The hub keeps the date on the ESP32 (a receiver has no clock, and forgets its test's age at a power cut). Tests
    started another way (the `calibrate_current` action, `current_calibration:`) show up the same way, at the latest
    with the next read (every 5 min).

## Supply diagnostics

The receiver's **Output voltage low / fuse** diagnostic uses debounced valid output-voltage observations.
Unknown, interrupted or stale readings reset the debounce. A low output can indicate an open fuse, a short or
overload, or supply current limiting; the diagnostic does not identify the cause. Calibration/standby gaps must
not become faults. Check the output fuse and wiring when the diagnostic persists.

## PWM frequency and load

The default PWM frequency is 25 kHz. No PWM-frequency-dependent current limit is currently applied.
Lower presets give more native bit depth, but frequencies below about 20 kHz can be audible on some strips.
Use [PWM presets](Ultra-Board-Settings#pwm-presets) to choose a frequency for the installation.

Thermal behaviour under representative loads and cable lengths is still to be confirmed on the first boards.
How firmware measures and limits current: [Current sense](https://github.com/intermittech/quinled-ultra-firmware/wiki/Current-Sense).
