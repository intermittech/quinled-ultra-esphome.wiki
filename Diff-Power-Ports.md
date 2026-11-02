Boards covered: [Dig2Analog-Plus-5ch](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch), [Diff-Power-UR-Analog-M](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Analog-M), [Diff-Power-UR-Digital-M](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M).

# Diff-Power ports

A QuinLED Diff-Power sender carries power and data to its receivers. Each port can sit in standby, at about
4.5 V / 100 mA, which is just enough to see whether a board is plugged in. A port switches its 55 V on only while something
on it needs light. The `diffpower` component manages each port from ESPHome. A port can carry any ESPHome light:

- Diff-Power receivers, through `ultra_line` ([Ultra mode](Ultra-Mode), on an RMT line or a
  [PARLIO lane](PARLIO));
- receivers operating in WS2805 mode, through the [WS2805 / WS2915 component](https://github.com/intermittech/esphome-ws2915-ws2805);
- other strips.

## How a port works

**Port control.** A port supplies 55 V while its enable (`ChannelEnable_n`, from the ESP32) is active
and a board is detected. The 55 V arrives about 1.5 s after both are there (the
sender's hot-plug protection); any dropout of either cuts it and starts that delay again. The ESP32 can also read the
detection: `detect_pin`, from the sender's Detect output (3.3 V, on Sender-1 revisions that have it). It's optional:
without it a board is assumed, and you lose only the `No board` state and the plug-in time on an enabled port (for a
board plugged into a port that is already on, the Diff-Power receivers' 1.5 s grace covers that).

**The states** (the port's **power state** entity):

| State | |
|---|---|
| `No board` | Nothing plugged in (with `detect_pin` only). If a light on the port is on, the enable is on (a board plugged in gets its power) and it's the port's **power problem**. |
| `Standby` | Enable off, a board is there (4.5 V). |
| `Waking` | Enable on: 55 V after `hotplug_delay`, then the boards boot. The hub's frames start once enable and detect have both been there for `hotplug_delay` + `boot_margin` (1.7 s) without a dropout. |
| `On` | Powered. The lights' data reaches the boards. On for at least `min_on_time` (2 min). A detect dropout, however short, cut the 55 V: a **detect drop** is counted and the port is `Waking` again (everything is sent again once powered). |
| `Powering off` | The planned power-off: the notice, the enable off, then off for at least `min_off_time` (1 s). |
| `Connection lost (N drops)` | The board went away while powered: unplugged, a cable fault, or the sender's supply gone. This is the port's **power problem** until it comes back; then the port wakes again. |
| `Off`, `Off (no board)` | The power mode `Off`: no 55 V, whatever its lights do ([Off](Power-Modes#off-working-on-the-strips)). |

**When a port is powered:**
- a light on it is on, or went off less than its **turn-off period** ago (`standby_after`, default 10 min, per light
  if you like, at least `min_on_time`). Lights switched again soon react at once, and the port doesn't switch for every
  on / off;
- its [power mode](Power-Modes) is `Always on`, or `During dark` within the
  [dark window](Power-Modes#the-power-mode-and-the-dark-window), and for its turn-off period after that ends;
- a [pre-wake](Power-Modes#pre-wake-on-motion) runs (motion).

**Waking takes about 1.7 s.** A light switched on while its port sleeps comes on as soon as the port is powered. Lights
on powered ports react at once; nothing waits for the others. A Diff-Power receiver stays dark at every power-up until the hub's first frame, or shows its [power-on scene](Ultra-Lights#power-on-scene) after 1.5 s without one (a wall switch, no hub).

**Lights using WS streaming** (receivers operating in WS2805 mode, WS2812 strips, ...) lose the data sent before the 55 V came. Once the port is
powered, it sends their state again: at once, and twice more while the boards boot.

**Going to standby.** On an Ultra line the hub first sends the receivers a **planned power-off notice** (IDENTIFY 7
in each receiver's slot, 3 copies). Each copy is asked for 50 ms after the previous one actually went
out, and the enable goes off 100 ms after the third: at 0, 50, 100 and 200 ms when the line keeps up, later when it is
busy, and after 1 s at the latest if the transmitter can't send. A copy goes ahead of anything queued and of a
preamble. Then the enable stays off for at least `min_off_time` (1 s at least), so the bus falls below the receivers'
undervoltage limit before any new wake:
- there are no take-backs: a light switched on during the notice wakes the port again after `min_off_time` (about 3 s
  from the switch to light);
- Dig2Analog-Plus-5ch boards ignore the notice: they show their power-on scene briefly at each wake.

**Ultra receivers' telemetry** ([Diff-Power telemetry](Diff-Power-Telemetry)). Outside `On` they show `Standby`
(`Port off` in the power mode `Off`) and aren't polled; Power and Current show 0, the other
values are unknown, Energy keeps its total. Nothing is a problem there. After a wake each one shows `Waking` (no
problem) until it answers, misses 3 polls, or can't be heard behind one that is gone. Only then is a receiver that
doesn't answer a problem again. The first poll comes 1 s after the end of the wake's preamble. A receiver's "Power-ups" counts every boot, standby wakes included;
the port counts its standby cycles itself.

**The port's counters** (kept on the ESP32 across reboots, under the port's `id`: a new `name` keeps them, a new `id`
starts again): **standby cycles** (planned power-offs), **hours in standby** (saved every 10 min and at a reboot),
**detect drops** (power cuts while on).

**The wake timeline.** Every wake is timed from its start (the enable going high, or a board showing up behind an enable
that is already high) to the first frame that carries a lit light. Three diagnostic entities: **wake duration** (ms, the
last wake), **wake timeline** (one line, the figures in ms after the start) and **wake warning**:

```
Wake 1705 ms: ready 1700 ms, first light 1705 ms, first reply 2810 ms.
```

`detect` is the sender's detect input rising during the wake (only a sender whose detect input rises then has this figure),
`ready` the end of the wake (the hub's frames start), `first light` the first frame that turns a light on (a lit setting or a running pixel effect; a light's definition,
configuration or identify frame doesn't count) and `first reply` the
first answer of a receiver after the power-up (a line with [telemetry](Diff-Power-Telemetry): its first poll follows about a
second after the wake, so the reply is shown but doesn't lengthen the wake). The warning turns on after any of these: a wake of more than 2.5 s
(`slow, over 2500 ms`), a fall of the detect input more than 100 ms after the start (`detect N ms lost`), a wake that is not
ready after 10 s, or receivers that never answered within 5 s of ready where a light was wanted (`no receiver answered`).
The next wake without any of them clears it. A wake cut short
(`Wake interrupted at N ms`) is never a warning. The wake timeline only observes: the port behaves the same with or without it.

**Strips and partitions.** A port listing a strip also powers the `partition` lights cut from it, and a port listing a
partition also powers its strip (their pixels are the same).

## Configuration

Add `diffpower` to the components you load (`external_components:` ... `components: [ultra_line, diffpower, ur_analog_m]`; `ur_analog_m` is the Analog-M's light platform).

```yaml
time:
  - platform: homeassistant          # the time now: "During dark" needs it (the sunrise / sunset come from Home
    id: ha_time                      # Assistant's sun.sun, no coordinates needed)

diffpower:
  - id: port1
    name: Port 1                     # its entities: "Port 1 power state", "Port 1 power mode", ... (on its own
                                     # device_id without the prefix: "Power state", "Power mode", "Wake")
    enable_pin: GPIO25               # ChannelEnable_n
    detect_pin: GPIO35               # the sender's Detect output, if your sender has it (else leave it out)
    power_mode: during_dark          # standby (default), during_dark, always_on: the select's default
    dark_before: 45min               # the dark window: from 45 min before sunset ...
    dark_after: 30min                # ... to 30 min after sunrise
  - id: port3
    name: Port 3
    enable_pin: GPIO27
    detect_pin: GPIO39
    standby_after: 30min             # powered 30 min after its last light went off
    lights:                          # plain lights on this port (any ESPHome light)
      - hall_strip
      - id: garden_strip
        standby_after: 1h            # this one keeps the port powered longer

ultra_line:
  - id: line1
    pin: GPIO16
    num_boards: 2
    port: port1                      # an Ultra line on a port: its lights are the port's (instead of power_supply)

light:
  - platform: ur_analog_m
    ultra_line_id: line1
    name: Shelf 1
    board: 2
    channel: 1
    standby_after: 1h                # its own turn-off period on the port
```

| Option | Default | |
|---|---|---|
| `name` | — | The port's entities are named after it. |
| `enable_pin` | — | The sender's enable for this port. |
| `detect_pin` | — | The sender's Detect output for this port (3.3 V, on Sender-1 revisions that have it; debounced 100 ms). Optional: without it a board is assumed (no `No board` state, no plug-in time on an enabled port). A GPIO34-39 input-only pin suits it. Read every 5 ms (an I2C expander's pin too). |
| `power_mode` | `standby` | `standby`, `during_dark`, `always_on`, `"off"` (never powered); the **power mode** select overrides it (restored on the ESP32). |
| `standby_after` | 10min | The turn-off period of the port's lights (each light may set its own, 24 h at most) and of its power mode. |
| `min_on_time` | 2min | Powered at least this long once on; the floor of every turn-off period and pre-wake (no wake storms). |
| `hotplug_delay`, `boot_margin` | 1500ms, 200ms | The sender's hot-plug delay, then the boards' boot: the hub's frames start after both. |
| `notice_time`, `min_off_time` | 200ms, 1s | The planned power-off: the enable off this long after the notice (when the line keeps up), then off at least this long (1 s at least). |
| `dark_before`, `dark_after` | 60min, 60min | The dark window: from `dark_before` before sunset to `dark_after` after sunrise (12 h at most each). |
| `sun_entity` | `sun.sun` | Home Assistant's sun entity: its `next_rising` / `next_setting` are the sunrise and sunset (with `api:`; one for all ports). |
| `sun_id` | — | ESPHome's `sun` component (latitude, longitude): the backup of Home Assistant's sun times, or the source without Home Assistant. |
| `time_id` | — | The time now for `During dark`. Without it: the sun's time source, else the only `time:` component. |
| `time_unknown` | `always_on` | `During dark` without sun times (no valid time yet; Home Assistant's missing or stale and no `sun_id`): `always_on` or `standby`. |
| `lights` | — | Plain lights on this port (an Ultra line with `port:` adds its own). |
| `device_id` | — | The device for the port's entities: there they drop the port's name ("Power state", "Power problem", "Standby cycles", "Hours in standby", "Detect drops", "Wake duration", "Wake timeline", "Wake warning", "Power mode", "Wake"; the device's name is in front). Without it: "Port 1 power state", ... on the controller's device. |
| `wake_timeout` | 2min | The **Wake** button: powered this long after a press if no light turns on (at least `min_on_time`, 24 h at most). |
| `status`, `problem`, `standby_cycles`, `standby_hours`, `detect_drops`, `wake_duration`, `wake_timeline`, `wake_warning`, `power_mode_select`, `wake`, `standby_after_number`, `wake_timeout_number` | created | The entities; `false` leaves one out, or give it a name / options. The last two are its Turn-off period and Wake timeout from Home Assistant ([Controller settings](Controller-Settings)). |
| `settings` | `true` | With the first port that has a dark window: the controller's Dark before sunset / Dark after sunrise numbers (every port); `false` leaves them out. |

An `ultra_line` line with `port:`:
- **calibration and updates:** a [current calibration](Ultra-Current#current-calibration) or a
  [firmware update](Ultra-Firmware-Updates) keeps the port powered while it runs;
- **one line per port**, and [`power_supply:`](Ultra-Line-Options#power-supply) is refused alongside `port:`.

## Power modes and pre-wake

A port can also be powered by its **power mode** (`Standby`, `During dark` with the sunrise / sunset from Home
Assistant, `Always on`) and by a **pre-wake** on motion (see [Power modes and pre-wake](Power-Modes)). The mode `Off` keeps
it unpowered for work on the strips (see [Off](Power-Modes#off-working-on-the-strips)).

## OTA updates and reboots

- **Before the ESP32 restarts** (an OTA update, a reboot), every port that is on gets its notice; a port already in
  its notice finishes its own. All ports are served together (no line waits for another): each copy goes out as soon
  as its line is free, and each port's enable goes off 100 ms after its third copy (about 200 ms; 1 s at most). The
  counters, standby time included, are saved.
- **After the boot,** every port starts in `Standby`; each light gets its state from its own `restore_mode`. A port
  wakes only if one of its lights is restored on, or its power mode says so.
- **A crash or a watchdog reset** sends no notice. The receivers stay dark until ESPHome's first frames (well under a
  second) as at any wake, then show the restored states.

## Why not ESPHome's `power_supply`

ESPHome's `power_supply` provides request counting and keep-on timing. Diff-Power needs a separate component:
- its `PowerSupply` class is final, and its requests aren't virtual: a port can't stand in for one;
- its `enable_time` blocks the main loop (1.7 s here);
- it has no board detection, standby state, per-light turn-off period, pre-wake, or notice before power-off.

Plain lights go on a port through its `lights:` instead. The `power_supply:` of an `ultra_line` line stays for
supplies without these.

## What it costs

On a classic ESP32 (ESP-IDF, the 4-port example `tests/build/ultra/ultra-diffpower.yaml` against the same with one
port and without ports): about 0.6 KB of RAM and 1.45 KB of flash per port with its 6
entities, plus about 21 KB of flash once (the component, ESPHome's select, the sun's elevation). Its loop reads two
pins and the lights' states (not measured on hardware yet). `During dark` from Home Assistant's sun times adds about
3.3 KB of flash and 56 B of RAM once (half of it ESPHome's own code for Home Assistant states); ESPHome's sun as the
backup about 10 KB more (the sun component and the elevation).

**Firmware updates.** A [port update](Ultra-Firmware-Updates) (or a receiver's Recover firmware button) keeps the
port's supply on for the whole job. With the power mode Off nothing is installed or recovered.
