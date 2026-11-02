Boards covered: [Diff-Power-UR-Analog-M](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Analog-M), [Diff-Power-UR-Digital-M](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M).

# Telemetry entities

The Home Assistant entities of [Diff-Power telemetry](Diff-Power-Telemetry): per QuinLED Diff-Power Ultra receiver,
per light, per port and for the controller, and how often they are sent.

## Per receiver

On its device. Any of them can be renamed, given filters, or set `internal: true` under its key in the receiver's
entry, e.g. `power: {name: Power in}`:

| Entity | | |
|---|---|---|
| Power | shown | What the receiver draws, measured (W): the mean of each 10 s, sent when it moved by 0.5 W or 2 %. Recorded: history, statistics, the energy dashboard's power. |
| Live power | shown | The same measurement at the [update rate](Diff-Power-Telemetry#how-it-works) (1 s with `update_rate: fast`), only while it changes (0.2 W or 1 %, the larger). No state class: Home Assistant keeps no statistics of it, and one recorder line keeps it out of the database (see [Home Assistant's database](#home-assistants-database)). For dashboards. |
| Energy | shown | Its position's energy (Wh, counting up): the energy dashboard. It starts at the board's lifetime and only grows, through the hub's [lifetime ledger](Lifetime-Ledger): a restart, a port's wake, a replaced board or a restart of the ESP32 never lowers it (Home Assistant would count a lower value as a reset). |
| Status | shown | `OK`, or the worst of: `No answer`, `Tripped`, `Channel fault`, `Too hot`, `Signal loss`, `Supply dips`, `Output voltage low`, `Calibration suggested` (these are problems), `Limiting`, `Calibrating`, `Soft start`, `Held dark`, `Blinking`. While its [Diff-Power port](Diff-Power-Ports) isn't on: `Standby`, `Waking`, or `Port off` (the port's [power mode `Off`](Power-Modes#off-working-on-the-strips)); none is a problem. |
| Status detail | shown | The Status in one plain line (ESPHome entities have no attributes, so it is its own entity), e.g. "The board limit (2.0 A, user limit) is reducing the outputs by about 10 %." or "No answer. Receivers 1 and 2 before it answer, so check its cable or power." A note can follow that is no problem: "Lifetime record held: the receiver saves less often to protect its flash." (its lifetime record's flash-wear allowance is used up). |
| Problem | shown | On when the Status is a problem (see above): one place for automations and dashboards. |
| Port | diagnostic, shown (receivers with a `device_id`) | "Port 4 · receiver 2": its port and position, once after boot. Home Assistant groups receivers by it. |
| Identify | config | A button: the receiver blinks its identify pattern for 10 s, to find it on the ceiling (a line's boards: `identify()`, see [Runtime changes](Ultra-Board-Settings#runtime-changes)). |
| Calibrate current | config | A button: this receiver's [current calibration](Ultra-Current#from-home-assistant) (all its channels). The whole line goes dark for ~2 s, its other receivers too. |
| Bus voltage, LED supply, MCU temperature, Firmware | diagnostic | The Diff-Power line's voltage at the receiver, and its LED supply at the receiver output; its chip's temperature (a trend: its offset varies by up to ~20 °C per chip); the version it runs. |
| Supply note | diagnostic | Its supply dips in the last 24 h, for its page: "No supply dips in the last 24 h.", "Supply dips in the last 24 h, the lowest to 46.1 V (84 %): fine down to 80 %.", or below `dip_warning`: "…: below 80 %, the supply or its cable may be too weak." A dip the cable alone explains (see [Cable drop](#cable-drop-and-the-36-v-rules)) says so: "…(87 %): cable drop (expected), fine down to 80 %." |
| Cable drop, Full-load voltage, Full-load drop | diagnostic, shown | What the supply impedance (below) says about the receiver at full load: its bus voltage then (V) and the share lost (%), and the line "At full load (2.1 A, calibrated) about 51 V at the receiver (7 % drop): fine." A note when it would fall below the line (`dip_warning`: more than 20 % lost) or, on a 36 V strip, below the 40 V it needs. See [Cable drop and the 36 V rules](#cable-drop-and-the-36-v-rules). |
| Settings | diagnostic | Its board settings as `key=value` pairs, `pwm=25k dither=on stagger=adaptive_spread … dtw=on`; changed with the action `set_receiver_setting` (see [Controller settings](Controller-Settings#each-receivers)). |
| Position and UID | diagnostic | "2 · UID 9C02": its position on the port and its chip's id. Its history shows when a receiver was replaced. |
| Calibration, Current model, Last calibrated | diagnostic | How its last calibration test ended: `OK`, `Stopped: a trip`, `Stopped: the current limit`, `Stopped: a supply dip`, `Not taken: no load`, `Not taken: no change`, `Not tested`. What its channel currents, its lights' estimates and its connected load come from: `Calibrated`, `Learned` (from what it shows), `No model`. When its last complete test ended (a timestamp; kept on the ESP32; needs a time source: `time_id`, else the only `time:` component). |
| Input current, Uptime, Last reset, Last trip, Last dip, Trips, Supply dips, Limit events, Missed polls, Channel health, Voltage drop, Cable resistance | diagnostic, disabled until you enable them | Trips and Supply dips: the receiver's lifetime counts; Limit events: since its power-up. Missed polls: the hub's own statistic (polls without an answer, %). Voltage drop: from the sender to here; Cable resistance: the segment before it (from 0.3 A on, smoothed). Last trip / dip / reset: this power-up's, else what the receiver keeps across power cuts. Channel health: the last calibration test's findings, the channels grouped by finding ("CH1, CH2 abnormal (far below its test, or no load)"), then the calibration trend; within Home Assistant's 255 characters, as every text. |
| Input current peak, Supply impedance, Lit hours, Power-ups | diagnostic, disabled until you enable them | Its highest input current (~100 ms) between two reads, about a minute; the supply / cable impedance it measured (both from its ENERGY page); its lifetime lit hours and power-ups. The lifetime counts (these two, Trips, Supply dips) are the hub's [ledger](Lifetime-Ledger). |
| Connected load | diagnostic, disabled until you enable them | Its channels together at 100 % (A), from its model: the most it can draw. |

A Diff-Power-UR-Digital-M on the CH32V203 has no power events, supply dip log or diagnostics page (for its flash; its
features say so and the hub doesn't ask): its Limit events, Last trip and Last dip stay unknown. Its Trips and Supply
dips (the lifetime counts), Last reset (this start's cause) and Supply impedance work as on every receiver. Its Status
knows a supply dip only as STATUS's reason (a dip in the last 30 s, no depth): that is a note in its Supply note, and
`Supply dips` only when its bus voltage itself fell below `dip_warning` of its highest reading in that dip (a normal
drop of the cable under a strip going full is no problem). The CH32V407 one has them all.

`diagnostics: full` (the default) creates them all, `basic` the shown ones and the ten shown diagnostics, `none` only
the shown ones and the buttons; `basic` and `none` also leave the fault texts' code out (about 3 KB of flash) and save RAM per receiver
(the configuration check warns when a classic ESP32 would run short: see "How many" in
[Diff-Power telemetry](Diff-Power-Telemetry#how-it-works)). The Status detail changes only when its meaning does (Home Assistant records every change): no countdowns
or running durations, its numbers rounded (10 %, 0.1 A).

### Where the Status comes from

Every STATUS answer (every few seconds) carries the receiver's own reason why its light isn't as set. `Too hot`:
the receiver's own warning (its chip over 95 °C, until 85 °C). `Supply dips`: a dip in the last 24 h below
`dip_warning` (default 80 %) of the supply's reference; the receivers log every dip below 90 %, and one between 80 and
90 % shows only in the Supply note (no problem, nothing on the port). `Channel fault`: the last calibration test found a
channel abnormal, or current flows with every output off. `Calibration suggested`: the currents are far off the last
test, or a new load is connected. `Calibrating`: the hub's current calibration includes it, from the button press
until the run is over (a problem shows instead: No answer, Tripped, Channel fault, Too hot, Signal loss, Supply
dips); `Held dark`: the hub's calibration of other receivers on the line; `Blinking`: an identify, update or version
pattern. What a receiver doesn't measure, or hasn't been read yet, is **unavailable, never 0**; while it doesn't
answer, its values are unavailable and its texts keep what they last said.

## Per light

On a receiver with several lights (on the light's device; not for a receiver with one light, whose measured Power is
the light's):

| Entity | |
|---|---|
| Estimated power | The receiver's measured power, split by the channel currents of its model (OUTPUTS): the lights of a receiver add up to its measured power. The mean of each 10 s, as the receiver's Power. |
| Estimated energy | Counted up from it (Wh), kept on the ESP32 across restarts (the [lifetime ledger](Lifetime-Ledger), by the light's `id`), never down. |
| Port | (on the light's own device) its receiver: "Port 4 · receiver 2". The energy dashboard's upstream, and which port a motion automation wakes. |
| Status | Why this light is dimmer than set, as far as its receiver dims it: `OK`, `Limiting`, `Tripped`, `Channel fault` (one of its own channels, or current with every output off), `Signal loss`, `Soft start`, `Calibrating`, `Held dark`, `Blinking`, `No answer`. Supply dips, the temperature and a suggested calibration stay on the receiver. |

`light_entities: false` under `telemetry:` leaves them out.

## Per port

On the hub's device, named after `name:`; or on the `device_id` under `telemetry:`:

| Entity | | |
|---|---|---|
| `<name> current` | shown | The receivers' input currents together (A): what the sender port supplies. |
| `<name> load` | shown | That current against `port_limit` (%); `load_warning` (80 %) and `load_problem` (90 %) in the [`telemetry:` options](Diff-Power-Telemetry#what-it-needs). |
| `<name> power` | shown | At the sender: its voltage × the port current (W), the mean of each 10 s. |
| `<name> live power` | shown | The same at the update rate, while it changes (not recorded: see [Home Assistant's database](#home-assistants-database)). |
| `<name> energy` | shown | The port's energy at the sender (Wh, kept on the ESP32 across restarts, never down): its receivers' upstream in the energy dashboard; the rest is the cable loss. |
| `<name> status`, `<name> status detail` | shown | `OK`, `90 % load` (from `load_warning`, in 5 % steps), `No answer`, a receiver's problem, `Peaks 105 %`, `2 limiting`; and a plain line, e.g. "2.2 A of 2.25 A (95 %). The port's protection may trip: lower the brightness or move a receiver to a quieter port." (rounded, no running time: it changes with its meaning only) |
| `<name> problem` | shown | On when a receiver has a problem, or the load is at 100 %, or at `load_problem` for `load_problem_time`. |
| `<name> load rules`, `<name> load rules problem` | shown | The port's [36 V rules](#cable-drop-and-the-36-v-rules): "OK.", or what is broken; and on when one is. The port's own `problem` keeps its meaning. |
| `<name> receivers` | shown | "2 of 3 answering". |
| `<name> setup info` | diagnostic, shown | The receivers in cable order for the [QuinLED Setup](Setup) page: `S1 1:9C02:2:5:12 2:A41F:2:5:? 3:?`. `S1` is the format; each receiver is `position:UID16:hardware:outputs:in use`. Hardware `2` is the Diff-Power-UR-Analog-M (5 outputs), `3` the Diff-Power-UR-Digital-M one (no lights). *In use* are the outputs that drew current in the last [calibration test](Ultra-Current#from-home-assistant) (`12` = CH1 and CH2, `-` none, `?` not tested yet). `3:?` is a position nothing has answered at; trailing positions never heard are left out; `+N` ends a text that would pass 255 characters. It changes only when a receiver is found, replaced or tested, never with the lights. |
| `<name> cable loss`, `<name> cable loss share` | diagnostic | The cable along the chain: W, and % of the port's power. Segment k carries the currents of receivers k..N, so loss = Σ (voltage before it − voltage after it) × that current. |
| `<name> peak load` | diagnostic | The receivers' highest input currents between two reads (about a minute), added up, against `port_limit` (%). At most what the port carried (the peaks needn't coincide). Over 100 % the status shows `Peaks …`: short peaks are fine, long ones may trip port protection. |
| `<name> calibrate current` | config | A button: the line's [current calibration](Ultra-Current#from-home-assistant), every receiver (the whole line dark ~1.4 s per board). |
| `<name> show firmware version` | config, disabled until you enable it | A button: the line's boards blink their firmware version. |

**The line's telemetry health** (with `diagnostics: full`, or listed in the YAML; diagnostic, disabled until you enable
them; updated once a minute while the port is on). For a cable or a receiver that keeps dropping answers:

| Entity (key) | |
|---|---|
| `<name> poll windows` (`port_poll_windows`) | Poll frames since the ESP32 started. |
| `<name> missing answers` (`port_missing_answers`) | % of the answers asked for in the last minute that didn't come (only the first missing one of each window counts: the ones behind it can't be heard). |
| `<name> broken answers` (`port_broken_answers`) | Answers whose check failed (a disturbed cable, a rate too fast for it). |
| `<name> answer contention` (`port_answer_contention`) | Answers a receiver flagged as contended (two answering at once). |
| `<name> receiver restarts` (`port_receiver_restarts`) | Receivers that restarted or were replaced. |
| `<name> late releases` (`port_late_releases`) | Windows where the hub let go of the line late (no answers in them): with `direction_pin`. |
| `<name> reply rate` (`port_reply_rate`) | The rate the receivers answer at now (kbit/s: 1000, 500, 250): [slower on a bad cable](Diff-Power-Telemetry#how-it-works). |

The counts start at 0 when the ESP32 starts. Home Assistant's statistics turn them into rates per hour.

**The line's commissioning** (`commissioning: true`, the default): the buttons `<name> commission` and `<name> finalize`
(config), the texts `<name> commissioning` and `<name> commissioning report` and the binary sensor `<name>
commissioned` (diagnostic): see [Commissioning](Commissioning).

A receiver that doesn't answer leaves the port's current and power without its share (the status detail says which),
and no cable loss. Without `supply_voltage` the hub learns it: receiver 1's highest bus voltage (with the lights off the
first cable carries almost nothing). There is no automatic limiting: the load is shown, not acted on.

## Cable drop and the 36 V rules

Every receiver measures the supply impedance **Z** (its ENERGY page: the supply's fall over its input current's rise
across settled steps, so the cable and the supply from the sender to it). With its bus voltage and input current now,
the hub knows what the receiver would see at full load: the unloaded voltage (bus + Z × current) less Z × the full-load
current. That current is an analog receiver's connected load (its current model, within the board limit), else the board
limit. Only this receiver's own current counts: the ones in front of it on the cable at full load drop it further.

- **Cable drop** says it in one line; **Full-load voltage** and **Full-load drop** are the numbers. A drop of more than
  20 % (`dip_warning`) is a note; so is a 36 V strip's receiver that would get under 40 V.
- A logged supply dip that follows a load step (the receiver's current at the dip at least 0.1 A above its last
  reading before the dip) and is no deeper than Z × that step is labelled "cable drop (expected)" (Supply note, Last
  dip, Status detail): the cable, not the supply, is what dips. A dip at a steady load, or deeper than that, stays the
  supply's. The label only explains a dip: one below `dip_warning` is still a problem (`Supply dips`).
- Z is unknown until the receiver has seen a settled change of load: "Not measured yet".

**36 V strips.** A receiver whose LED supply is 30 V or more drives a 36 V strip, which needs 40 V at the
receiver also at full load. So per port: **at most 4 receivers on 36 V strips**, and each keeps 40 V at full load (the
full-load cable is up to 50 m on a 48 V supply, 100 m on 55 V). `<name> load rules` says which rule is broken (more than
4 at 36 V; receiver 3 would get 38.4 V; the sender's `supply_voltage` is under 40 V) and `<name> load rules problem`
turns on, 0.5 V above the limit it clears again. Not checked while the port is in standby, or before a receiver's LED
supply has been read.

## The controller's totals

On the controller's own device, once, with any line that has telemetry: **Total power** (every
port's power at its sender together, the mean of each 10 s), **Total live power** (the same at the update rate, not
recorded), **Total energy** (the ports' energies together, never down). Home Assistant follows these few values instead
of every port.

Its settings (Telemetry update rate, Adaptive reply rate, Load warning / problem / problem time, Port limit, Dip
warning, Commission min voltage, Supply rating; config) and Telemetry diagnostics: see
[Controller settings](Controller-Settings).

## Home Assistant's database

Home Assistant writes a row for every change and keeps them 10 days; its statistics
(the energy dashboard, long-term graphs) come from those rows. So every number here is paced at the source: it goes
out when it moved by its step and its interval has passed (a fade's end is never dropped: the next reading sends it):

| Entities | Step | At most every |
|---|---|---|
| Power, Estimated power, `<port> power`, Total power | 0.5 W or 2 % | 10 s (the mean of those 10 s) |
| Live power, `<port> live power`, Total live power | 0.2 W or 1 %, the larger | the [update rate](Diff-Power-Telemetry#how-it-works) (`update_rate: fast` 1 s, `normal` 2 s, `slow` 5 s) |
| `<port> current`, `load`, `peak load` | 0.02 A, 1 %, 1 % | 10 s |
| Bus voltage, LED supply, Full-load voltage | 0.2 V | 10 s |
| Full-load drop | 1 % | 1 min |
| MCU temperature | 0.5 °C | 1 min |
| `<port> cable loss`, `cable loss share` | 0.2 W, 0.5 % | 10 s |
| Voltage drop, Cable resistance, Input current, Input current peak | 0.1 V, 5 mΩ, 0.02 A, 0.02 A | 30 s |
| Energy, Estimated energy, `<port> energy`, Total energy | any growth | 5 min (and at a reboot) |
| Missed polls | 0.5 % | 10 min |
| Uptime | | hourly (and at a restart) |
| Lit hours, the counters, Last calibrated, Connected load | every change | |

Unavailable, the first value, a restart and standby go out at once. Your own `filters:` on an entity replace its
pacing (it then sends every change into your filters). The live twins have no state class, so keep them out of the
database with one block in Home Assistant's `configuration.yaml` (their statistics aren't lost: they have none):

```yaml
recorder:
  exclude:
    entity_globs:
      - sensor.*_live_power
```
