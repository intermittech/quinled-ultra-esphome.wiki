# PARLIO lanes (ESP32-P4, up to 16 lines)

The RMT gives an ESP32-P4 four data lines of the [QuinLED Ultra protocol](https://github.com/intermittech/quinled-ultra-protocol/wiki). Its PARLIO TX unit drives up to **16 data
pins from one DMA stream**: `ultra_parlio:` is that bus, and a line on it says `parlio_id:` and `lane:`
instead of `pin:`. Everything else stays the line's own: its boards and settings, lights, start delay, preamble,
refresh, [telemetry](Diff-Power-Telemetry), [firmware updates](Ultra-Firmware-Updates) and its [QuinLED Diff-Power port](Diff-Power-Ports). Lanes and RMT lines can be
mixed (the lanes don't use the RMT). The P4 has one PARLIO TX unit: one bus. The ESP32-S31 (16-bit PARLIO in its
preliminary datasheet) follows once ESP-IDF supports it.

```yaml
esp32:
  board: esp32-p4_r3
  cpu_frequency: 360MHz             # ESPHome's 400 MHz default is experimental on the P4 (it may not boot)
  framework:
    type: esp-idf

external_components:
  - source: github://intermittech/quinled-ultra-esphome@main
    components: [ultra_line, ultra_parlio]

ultra_parlio:
  - id: ports
    pins: [GPIO0, GPIO1, GPIO2, GPIO3, GPIO4, GPIO5, GPIO6, GPIO7,
           GPIO8, GPIO9, GPIO10, GPIO11, GPIO12, GPIO13, GPIO14, GPIO15]   # lane 0, 1, ... 15
    # sample_rate: 20MHz            # the defaults
    # buffer_time: 1ms              # (auto: 1 ms, longer where the DMA needs it)
    # psram: false

uart:                               # 4 UARTs, each shared by 4 ports
  - id: rs485_g1
    rx_pin: GPIO16
    baud_rate: 1000000
    rx_buffer_size: 1024
  # rs485_g2 .. g4 on GPIO17 .. 19

ultra_line:
  - id: port1
    parlio_id: ports
    lane: 0
    num_boards: 8
    telemetry:
      uart_id: rs485_g1             # ports 1-4
      name: Port 1
      direction_pin: GPIO20         # the port's RS-485 driver enable
      receiver_enable_pin: GPIO43   # its receiver's output on the shared RX (see below)
      receivers: 8
  - id: port2
    parlio_id: ports
    lane: 1
    num_boards: 8
    telemetry:
      uart_id: rs485_g1
      name: Port 2
      direction_pin: GPIO21
      receiver_enable_pin: GPIO44
      receivers: 8
  # ... port 16 on lane 15
```

| Option | Default | |
|---|---|---|
| `pins` | – | 1-16 data pins, lane 0 first; a line's `lane:` is its index here (`inverted: true` per pin works) |
| `sample_rate` | 20MHz | the sample clock: 20 MHz (50 ns) keeps the default bit timing exact; 10 MHz halves the buffers, the '0' becomes 300 ns (see below) |
| `buffer_time` | auto | one of the two DMA buffers (0.25-10 ms): a frame starts up to ~3 of them after it was queued; a longer one rides out a busier CPU, a shorter one saves RAM. Auto: 1 ms, longer where the DMA's look-ahead needs it (8 pins at 10 MHz: 1.34 ms); the configuration check refuses a shorter one |
| `psram` | false | the two buffers in PSRAM (internal RAM by default; the other one when it has no room) |

## How it works

- **One stream for every line.** Each lane's waveform is one bit of every sample (16-bit samples; 8-bit with up to 8
  pins). Two DMA buffers take turns: while one goes out, a task renders the next ~1 ms into the other, with every
  lane's frames, resets and response windows. No refill interrupts; each line still sends its frames at its own
  times, as on the RMT.
- **Bit timing on the sample grid.** Every bit of the bus takes the same time: the longest bit of its lines (the
  '1''s 1.35 µs by default), so the shorter bit's low time is stretched. The high times, which carry the bits, stay
  each line's own. The configuration check rounds them to the sample clock and refuses what leaves the protocol's
  Physical Layer:

| | '0' high / low | '1' high / low | a bit |
|---|---|---|---|
| YAML defaults (RMT) | 250 / 1050 ns | 700 / 650 ns | 1.30 / 1.35 µs |
| PARLIO, 20 MHz (default) | 250 / **1100** ns | 700 / 650 ns | 1.35 µs |
| PARLIO, 10 MHz | **300** / **1100** ns | 700 / **700** ns | 1.40 µs |
| Physical Layer | 220-380 / 450-10000 ns | 580-2000 / 450-10000 ns | |

  At 20 MHz only the '0''s low changes (+50 ns: frames ~2 % longer than on the RMT). At 10 MHz the '0' is 300 ns: 50
  ns off its centre on the boards' 472 ns decision, which long chains (50 boards) may feel; 20 MHz keeps 250 ns.
- **Frames start on a group of 8 bits** (10.8 µs at 20 MHz) and the reset is rounded up to whole groups (302.4 µs).
- **A few ms ahead.** A line's frame goes into the stream 2-3 buffer times after it is queued (up to 3.2 ms with
  the default buffer). Its TIME is computed from its place in the stream: within ~1.5 µs of its last bit, as on the
  RMT, plus the stream's start uncertainty (below; a few µs). `start_delay: auto` adds that time, and counts every command of a group change at the lane's pace (a lane
  takes a frame every two buffers at most: long buffers with short frames), so group starts stay together, also
  with RMT lines.
- **Telemetry.** A poll frame's lane stays low for its response window while the other lanes keep sending. The
  line's `direction_pin` drops ~3-6 µs after the poll frame's last bit (2 µs after it, + the timer's 1 µs steps, its
  interrupt and the start's uncertainty; modelled, to be confirmed on the bench): a timer alarm (GPTimer) set from
  the stream's timing, not the RMT's interrupt. The interrupt writes the pin itself (the GPIO number from the line,
  in internal RAM), so it works with the cache off too.
- **Firmware updates** run on a lane as on an RMT line: each page's pause is the lane's quiet after that frame.
- **[Diff-Power ports](Diff-Power-Ports)** work on lanes as on RMT lines (`port:` on the line). A lane's frame goes
  out a few ms after it is queued, so each copy of the power-off notice counts as sent once it is out on the wire,
  whole: the copies stay 50 ms apart and the enable drops 100 ms after the third, as on an RMT line. A copy the
  stream refused or cut (a restart, below) didn't reach the boards: it goes again. After each wake the
  preamble goes first and poll frames wait for the lock interval after its last frame; at the controller's shutdown
  the notices go through the stream.
- **When the CPU is late.** The DMA would play the last buffer again if the next one isn't there in time, and a
  buffer played twice puts whole, valid slots in the wrong boards' places. So it never gets that far: each buffer
  must be handed over a margin before the one playing ends (the DMA reads two descriptors ahead: 0.25 ms at 20 MHz
  with 16 pins), and both the render task and a timer hold to it: the task's handover counts only if its transmit
  call returned before that deadline, and at the deadline the timer stops a stream whose next buffer isn't there. A
  buffer that misses it (the render task stalled, e.g. a long flash write with the cache off) stops the stream there:
  every pin goes to its idle level at once, so the frames on the wire are cut short and the boards drop them, as a
  disturbed frame (a poll frame that was out whole still gets its direction pin released). The replay could start
  only when the playing buffer ends, a margin after the deadline: the timer's interrupt has that long. The render task
  then restarts the stream (idle buffers first) and the lines send again, their frames with new starts and TIMEs;
  nothing queued before is sent from the old timeline.
- **The stream's start.** The PARLIO starts within the first transmit call, which says nothing about when. So the
  stream's time is taken on both sides of that call: the deadlines count from the earlier (never too late), the TIMEs
  and releases from the later (a release never before its frame's last bit). A start whose call took more than 50 µs
  (the task was preempted) is stopped and tried again; after three tries the next one is taken as it is (still safe:
  only the releases come later). Lost frames count in the line's `rmt_underruns` ([Diagnostics](Ultra-Line-Options#diagnostics)), the bus
  logs the restarts. The timer's interrupt and what it calls are in IRAM and run with the cache off (ESP-IDF's
  `CONFIG_GPTIMER_ISR_CACHE_SAFE`, set by the component), so this check holds during flash writes too.
- **The render task** runs on core 1 at priority 20. Core 1 is ESPHome's loop core (priority 1): the render takes
  ~0.1 ms of every buffer from it, while core 0 keeps Wi-Fi / Ethernet, lwIP, esp_timer and IPC at their own (higher)
  priorities, untouched. Being late only costs a restart (above), never a wrong frame.

**Costs** (16 lanes, 20 MHz, 1 ms buffers):

| | |
|---|---|
| RAM | the two DMA buffers 2 x 41.5 KB (8 lanes: 2 x 20.7 KB; 10 MHz: 2 x 21.5 KB), 2.7 KB of render state, a 4 KB task stack, per line a copy of its frame (8 boards: 264 B, 50 boards: 1.6 KB); ~8 KB static (the bus, its drivers, the timer's interrupt path in IRAM) |
| CPU | the render task: ~50,000 instructions per ms with all 16 lines sending back to back (~13 % of one of the P4's two cores at 400 MHz: counted from the RISC-V code, the render measured on a PC), ~1 % at rest (a refresh every 200 ms per line); no refill interrupts (the RMT: one every ~32 µs per busy line) |
| Flash | ~28 KB (~12 KB of it ESP-IDF's PARLIO, GDMA and GPTimer drivers); a build without PARLIO grows 0.5 KB (the shared-UART turns) |

## Several lines on one UART

A port answers on its own RS-485 receiver. Several ports can share one UART when each port's receiver can be
switched off: give each line a `receiver_enable_pin` (high = the receiver drives the UART's RX; `inverted: true` for
a /RE input). The hub turns it on for its own poll frame and off once its window is read, and the lines on one UART
take turns: **one window per UART at a time**. Lines on different UARTs still answer at the same time.

- **Hardware:** every port's receiver output (RO) on the one RX pin; RO must go high-impedance while its receiver is
  off (/RE high; most transceivers do, check the part). A 1-of-N decoder or an I/O expander can drive the enables:
  any output pin will do (it switches before the poll frame's last bit, not in an interrupt).
- **The configuration check** allows a shared UART only when every line on it has a `receiver_enable_pin`.
- **Turns:** when a window ends, the line that has waited longest goes next, so a busy line (a long chain with short
  intervals) can't keep the UART from the others; each line waits at most about one window of every other line.
  Works for RMT lines and PARLIO lanes alike.
- **The capacity** is shared. A window holds the UART for its poll frame, the answers and the read after them: ~5 ms
  for 3 receivers at 1 Mbaud on an RMT line, ~9 ms on a lane (its frame goes out a few ms after it is built), up to
  ~200 ms on a long chain at 250 kbaud with slow bits. Each window brings one page from every receiver of its line.
  For example, 16 ports on 4 UARTs with 50 receivers (about 3 per port): with the default intervals each receiver
  needs ~0.8 pages a second, ~3 % of each UART's time; at the shortest intervals (status and power every second,
  energy / supply / health every 10 s, lifetime / diag every 30 s) ~3.4 pages a second, ~14 %. Lines that need more
  than their UART can give (many receivers, short intervals, slow rates) get fewer windows each: give them a UART of
  their own.

### Later: shared select lines

The 16-port QuinLED Diff-Power sender's design selects a receiver with 2 select lines shared by all 4 groups and a
1-of-4 decoder per group: setting the select lines to k enables port k of **every** group at once. The per-line
`receiver_enable_pin` can express that later without changing a line's configuration much: the select lines become one
`receiver_select` (the pins, given once), and a line names its index on it instead of its own enable pin. The
turn-taking then has a second rule next to "one window per UART": while a window is open the select lines hold its
index, so lines of other groups may only open windows on the same index (port k of every group answering at once is
fine: different UARTs), and a line with another index waits. The ordering (longest waiting first) stays; lines with
the same index are served together, which keeps the 4 groups answering in parallel.
