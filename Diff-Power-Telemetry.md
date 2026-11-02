Boards covered: [Dig2Analog-Plus-5ch](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch), [Diff-Power-UR-Analog-M](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Analog-M), [Diff-Power-UR-Digital-M](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M).

# Diff-Power telemetry

**Diff-Power receivers** answer over their RS-485 pair: power, energy, supply voltage, temperature,
power events and why a light is dim or off; their odometer (lit hours, power-ups, lifetime trips and dips), the fault
memory (the last trip, dip and abnormal reset, kept across power cuts), the LED supply at its output, their current
peaks and the supply impedance. The hub asks them every few seconds (the QuinLED Ultra protocol's
[return channel](https://github.com/intermittech/quinled-ultra-protocol/wiki/Return-Channel)) and adds up each sender
port's load. The Dig2Analog-Plus-5ch never
answers: it shows a current limit or a trip only on its own status LED.

**Two layers in Home Assistant:**
- **The lights** live in rooms. A receiver drives one light (e.g. RGBCCT) or up to five separate ones, each with its own
  name and room (four shelves in the living room, a spot in the hallway).
- **The receivers** are the hardware: one Home Assistant device each ("Port 4 · Receiver 2"), with a few entities shown
  and the rest kept as diagnostics. Each port's load and problems sit on the hub's device. The everyday dashboard shows
  lights only; a system view shows ports and receivers, problems first.

## What it needs

- **On the hub:** an RS-485 receiver on the sender's line, its output on an ESP32 UART RX pin; and the hub must let go
  of the line right after each poll frame, so the receivers can answer. Either a `direction_pin` (the hub's RS-485
  driver enable), or hardware that lets go by itself.
- **The receivers first:** they are the first boards of the line. A Dig2Analog-Plus-5ch board doesn't pass answers on, so
  receivers behind one can't be heard.
- **A device per receiver** (`esphome:` `devices:`, in an area if you like), and for a receiver with several lights a
  device per light, in that light's room.

```yaml
esphome:
  name: diff-power-hub
  areas:
    - id: living_room
      name: Living room
    - id: hallway
      name: Hallway
  devices:
    - id: p4_r1                        # receiver 1: one RGBCCT light, on this device
      name: Port 4 · Receiver 1
      area_id: living_room
    - id: p4_r2                        # receiver 2: the hardware; its five lights get their own devices
      name: Port 4 · Receiver 2
    - id: bookshelf_1
      name: Bookshelf 1
      area_id: living_room
    # ... bookshelf_2 to bookshelf_4
    - id: hall_spot
      name: Hall spot
      area_id: hallway

uart:
  - id: rs485_rx
    rx_pin: GPIO17                     # the hub's RS-485 receiver output
    baud_rate: 1000000                 # the receivers' answer rate: 500000 for segments over ~50 m, 250000 beyond ~100 m
    rx_buffer_size: 2048               # at least 1024

ultra_line:
  - id: port4
    pin: GPIO16
    num_boards: 2
    telemetry:
      uart_id: rs485_rx
      name: Port 4                     # its entities on the hub's device: "Port 4 load", "Port 4 problem", ...
      direction_pin: GPIO4             # the hub's RS-485 driver enable; leave it out if the hardware lets go by itself
      supply_voltage: 55V              # the sender's voltage (without it: learned, receiver 1's highest)
      receivers:                       # from the start of the chain
        - device_id: p4_r1
        - device_id: p4_r2
      # port_limit: 2.25A              # configured port current limit
      # load_warning: 80%              # ... "80 % load" from here
      # load_problem: 90%              # ... a problem when it lasts load_problem_time, at 100 % at once
      # load_problem_time: 30s
      # diagnostics: full              # full / basic / none: see Telemetry entities
      # update_rate: fast              # fast 1 s / normal 2 s / slow 5 s: STATUS and the live values
      # adaptive_rate: true            # slower answers on a cable that breaks them; false: always baud_rate
      # dip_warning: 80%               # a supply dip below this is a problem; shallower: only its Supply note
      # settings: true                 # the controller's settings entities (the first line decides): see
                                       # Controller settings; false: YAML only
      # supply_rating: 0W              # what the supply feeding the ports delivers (the dashboards' headroom)
      # commissioning: true            # Commission / Finalize buttons (see Commissioning)
      # commission_min_voltage: 80%    # ... its load test: each receiver keeps this much at the port's full load
      # time_id: ha_time               # the dates (Finalize's, Last calibrated); default: the only time component
      # poll_intervals:                # the defaults
      #   status: 1s                   # power, voltage, current, temperature, the power state (the update rate)
      #   power: 5s                    # limit, trips; OUTPUTS for receivers with several lights
      #   energy: 60s
      #   supply: 60s
      #   health: 60s
      #   lifetime: 5min                # the odometer
      #   diag: 5min                    # the running board, the fault memory, the current calibration (and
                                        # after a restart; the calibration right after a run)

light:
  - platform: ur_analog_m
    ultra_line_id: port4
    board: 1
    device_id: p4_r1                   # one light: on its receiver's device
    name: Living cove
    red: 1
    green: 2
    blue: 3
    cold_white: 4
    warm_white: 5
  - platform: ur_analog_m
    ultra_line_id: port4
    board: 2
    device_id: bookshelf_1             # several lights: each on its own device, in its own room
    name: Bookshelf 1
    channel: 1
  # ... Bookshelf 2 to 4 on channel 2 to 4
  - platform: ur_analog_m
    ultra_line_id: port4
    board: 2
    device_id: hall_spot
    name: Hall spot
    channel: 5
```

## Entities

Each receiver gets a device with Power, Live power, Energy, Status, Status detail and Problem shown, the rest as
diagnostics (`diagnostics: full / basic / none`); a receiver with several lights gets estimated power and energy per
light; each port its current, load, power and status; the controller its totals. All of them, and how often they are
sent: [Telemetry entities](Telemetry-Entities). Their counts over the receivers' lifetime:
[Lifetime ledger](Lifetime-Ledger). Dashboards: [Telemetry dashboards](Telemetry-Dashboards).

## How it works

- **Commands always go first.** A poll waits while commands are queued. One poll frame asks every receiver on the port
  at once (up to 16; with more, the 16 most overdue), each for its next page; they answer one after the other, ~1 ms +
  0.46 ms per receiver at 1 Mbaud (4.7 ms for 8). Meanwhile the line sends nothing; the hub starts commands that much
  later, so group starts stay together.
- **The polling budget per port:** STATUS at the update rate (`update_rate: fast` every second, `normal` 2 s, `slow`
  5 s) and POWER every 5 s from every receiver; OUTPUTS every 5 s only from receivers with several lights; ENERGY,
  SUPPLY and HEALTH once a minute, in turns; LIFETIME and DIAG's two parts every 5 min. Each only from the receivers
  whose features list it (a Diff-Power-UR-Digital-M on the CH32V203 has no POWER, SUPPLY or DIAG).
  Receivers' schedules line up, so that is about one poll frame a second: with 8 receivers ~0.5 % of the line's time.
- **The first poll** comes 1 s after the start-up preamble, and after every resync or supply switch-on. Nothing is
  polled during a [firmware update](Ultra-Firmware-Updates) or while the boards'
  [`power_supply`](Ultra-Line-Options#power-supply) is off (then every receiver is unavailable).
- **A slower reply rate on a bad cable** (`adaptive_rate`, on by default). The UART's `baud_rate` is the fastest rate
  the receivers answer at. When 4 of a line's last 32 windows have a broken answer (one whose check fails), the
  receivers are asked to answer one rate slower: 1 Mbaud, then 500 kbaud, then 250 kbaud. After an hour of windows
  without a broken answer, the line tries one rate faster. A try that breaks again within its hour doubles the next
  wait (2 h, 4 h, up to a day); a try that holds for an hour resets it.
  - **What counts:** only windows in which something was heard. A receiver that is gone, or a port in standby, never
    slows a line (missing answers alone don't count), and standby time doesn't count toward the hour.
  - **Several lines on one UART:** each line keeps its own rate, and the UART is set to it before each window.
  - **Slower answers take longer:** the windows grow (0.46 → 0.79 → 1.45 ms per receiver), and the hub starts
    commands that much later.
  - **The log** says each change. `adaptive_rate: false` keeps the receivers at `baud_rate`.
- **A missing answer is normal** (a receiver busy with its flash, a disturbed line): the page is asked again a little
  later. After 3 missed polls in a row the receiver shows `No answer`. A receiver that doesn't answer also cuts off the
  ones behind it: they aren't polled until it answers again, and their Status detail says which one to check.
  Meanwhile it is asked at least every 2 s (a port's only receiver every 10 s), so a receiver plugged in again is seen
  within about 2 s, its status and identity read at once.
- **Power events** are read, shown (Status, the counters, a warning in the log), then acknowledged automatically: the hub
  clears exactly the events it read, never across a receiver's restart, so a newer one stays flagged on the board. A
  trip stays in the Status for 10 min, supply dips for 24 h.
- **A restart or a replaced receiver** (its uptime fell, or a new chip id at that position): its complete identity, descriptor and every
  page are read again (its Last reset then says what the run before left: how long it was up, an exception and
  where); since-power-up counters start over with the board's. Its Energy never goes down (the board
  loses the Wh it hadn't stored; the ledger keeps them, and another board at that position adds only its own use from
  then on): see [Replacing a board or controller](Lifetime-Ledger#replacing-a-board-or-controller).
- **Several ports:** one line (hub) per port, each with a UART of its own: see [Several lines with telemetry](#several-lines-with-telemetry).
- **RAM:** receiver diagnostics, light state, UART buffers and the ledger all contribute. Use `basic` on larger
  installations; the configuration check estimates memory for all lines and warns on a classic ESP32 above ~60 KB.
- **The ESP32's loop** runs fast only while a response window is open (its bytes are read on time), not for a quarter
  of a second after every poll: other components get their usual pace between the polls.
- **Bench:** the hub's RS-485 hardware, the release after a poll frame (80 us of LOW after its last pulse, then the line is let go of; the log warns when it was let go of
  more than 150 us after the frame: no answers in that window), and the rate per cable length are still to be measured.
## Identity and descriptors

Protocol 0.3 validates and reassembles every IDENTITY part and descriptor TLV before using capabilities,
channel counts, limits, pixel/effect support or line profiles. Board IDs and firmware versions do not supply fallback
capabilities. One-way nodes require exported [descriptor sidecars](Ultra-Line-Options#per-port-line-step-down).
On reconnect/replacement, descriptor-dependent values, including **pixel count**, stay unknown until the descriptor
is back. [Digital calibration](Diff-Power-UR-Digital-M-Calibration) then requires coherent matching model/count reads.
Forward [CRC-driven step-down](Ultra-Line-Options#per-port-line-step-down) uses interval LINK_STATS independently
of adaptive reply baud. The port's **line profile** text shows the current forward rate.
Return transport reserves W plus 80 µs, with descriptor-processing LOW of at least 500 µs where required;
RMT uses a 40 MHz timing grid and stamps actual frame TIME. PARLIO retains its release deadline across DMA stop.
Dashboards consume [Power model v2](Diff-Power-UR-Digital-M-Calibration#dashboard-power-model-contract) for digital
receivers and Setup S1 (voltages in mV, descriptor channel count); see [Setup](Setup).

## Several lines with telemetry

A larger sender has several ports: one `ultra_line:` hub per data line, each with its own `telemetry:` on a UART
of its own (that port's RS-485 receiver on the UART's RX pin). Each line polls its own receivers in its own windows,
at the same time as the others. Nothing is shared between the lines but the start of a group change (lights on
several lines still change together).

- **A UART per line, or one shared by several lines** that each have a `receiver_enable_pin` (see
  [Several lines on one UART](PARLIO#several-lines-on-one-uart)): then they take turns, one window at a time. Without
  those pins the configuration check refuses a shared UART (both receivers would drive the same RX pin). The ports
  also need names (and, if given, devices) of their own: their entities are named after them.
- **DE and /RE tied** (one GPIO for the RS-485 transceiver's driver and receiver enable): `receiver_enable_pin:
  direction_pin`. The direction pin is then the receiver enable too: low only during the line's own window (its
  receiver on), and the hub drives the line again as soon as the window is read (its receiver off). Such lines share a
  UART the same way.
- **How many lines a chip allows** (its RMT transmit channels and hardware UARTs, ESP-IDF 5.5):

| Chip | Data lines | UARTs | Lines with telemetry |
|---|---|---|---|
| ESP32 | 8 | 3; UART0 carries the log by default | 2, or 3 with the log's UART off (`logger:` `baud_rate: 0`) |
| ESP32-S3 | 4 | 3 (the log on USB Serial/JTAG) | 3 |
| ESP32-P4 | 4 (RMT), up to 16 more with [PARLIO](PARLIO) | 5, plus a low-power UART (not for this); the log on USB Serial/JTAG | 4, more with shared UARTs |
| ESP32-C3 / C6 | 2 | 2 (the C6 plus a low-power UART) | 2 |

- **The RMT for 4 lines on an ESP32-P4 (or S3):** 4 × 48 symbols, so `rmt_symbols: 48` on three lines and
  `use_dma: true` on the fourth (only the RMT's last channel has DMA; the configuration check counts the DMA line as
  one channel and the others by their blocks, and says when they don't fit).
  - With 48 symbols a busy line needs a refill interrupt about every 32 µs: a real risk of running dry. Put the
    busiest line (the most boards, the most effects) on DMA, and watch the lines' `rmt_underruns` on the bench
    ([Diagnostics](Ultra-Line-Options#diagnostics)).
  - The log goes over USB Serial/JTAG (the P4's default), so all 5 of its UARTs are free.
- **RAM:** each UART's `rx_buffer_size` (at least 1024 bytes) plus each line's receivers (see "How many" in [How it works](#how-it-works)).
- **More than 4 lines:** the ESP32-P4's PARLIO, up to 16 lines from one DMA stream (see [PARLIO lanes](PARLIO)).

Two ports, each with its receivers on its own devices:

```yaml
uart:
  - id: rs485_port1
    rx_pin: GPIO17
    baud_rate: 1000000
    rx_buffer_size: 1024
  - id: rs485_port2
    rx_pin: GPIO19
    baud_rate: 1000000
    rx_buffer_size: 1024

ultra_line:
  - id: port1
    pin: GPIO16
    num_boards: 3
    telemetry:
      uart_id: rs485_port1
      name: Port 1
      direction_pin: GPIO4
      receivers: [p1_r1, p1_r2, p1_r3]   # devices under esphome: devices:
  - id: port2
    pin: GPIO18
    num_boards: 2
    telemetry:
      uart_id: rs485_port2
      name: Port 2
      direction_pin: GPIO27
      receivers: [p2_r1, p2_r2]
```
