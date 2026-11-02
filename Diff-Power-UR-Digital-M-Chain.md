Boards covered: [Dig2Analog-Plus-5ch](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch), [Diff-Power-UR-Analog-M](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Analog-M), [Diff-Power-UR-Digital-M](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M).

# Diff-Power-UR-Digital-M chain mode

A QuinLED Diff-Power-UR-Digital-M can sit on a normal Ultra line at any position, several on a line, mixed with
[Diff-Power-UR-Analog-M receivers](Diff-Power-Telemetry) and QuinLED [Dig2Analog-Plus-5ch](Ultra-Mode) boards, and run its
[local pixel effects](Diff-Power-UR-Digital-M-Effects) there. The line is an ordinary [Ultra line](Ultra-How-It-Works): the
receiver takes the slot of its position like every board does, with its effect commands (PIXEL_FX) and its settings. It
needs no `digital:` data line, no pixel stream and no markers, so one port can carry lights and pixel strips together. This
page describes the chain mode of the [QuinLED Ultra protocol](https://github.com/intermittech/quinled-ultra-protocol/wiki) (0.3). The other place a receiver can sit, in a strip's data path, is the [digital port](Diff-Power-UR-Digital-M-Port).

```yaml
external_components:
  - source: github://intermittech/quinled-ultra-esphome@main
    components: [ultra_line, diffpower, ur_digital_m]

ultra_line:
  - id: line1
    pin: GPIO16
    num_boards: 3              # boards 1 and 2: Diff-Power-UR-Analog-M receivers; board 3: the Diff-Power-UR-Digital-M
    port: port1
    telemetry:                 # optional: the receivers' answers, the Line status
      uart_id: rs485_1
      name: Port 1
      direction_pin: GPIO4
      receivers:               # in the order of the line
        - device_id: living_cove
        - device_id: bookshelf
        - device_id: garden_strip

light:
  - platform: ur_digital_m
    name: None
    device_id: garden_strip
    ultra_line_id: line1
    board: 3                   # any position, 1 .. num_boards
    mode: chain                # pixel mode CONFIG (auto, the default, lets the line decide)
    chip: ws2812b
    num_leds: 300
```

A full example: [`quinled-diff-power-ultra-chain.yaml`](https://github.com/intermittech/quinled-ultra-esphome/blob/main/examples/quinled-diff-power-ultra-chain.yaml).
The light has every option and entity of the [Diff-Power-UR-Digital-M effects](Diff-Power-UR-Digital-M-Effects) page.

## Where it sits

In chain mode the receiver takes its own slot out of the frame and forwards the rest through its chain port, like
every board, so it can sit anywhere on its line and several can share it, up to the port's limit: a Diff-Power port
takes 8 receivers in any mix ([Ultra line options](Ultra-Line-Options#long-chains)). In each poll window it also
relays the answers of the receivers behind it. The configuration refuses what cannot work, with a message that says so:

| YAML | |
|---|---|
| a ninth board on a Diff-Power port | "a Diff-Power port chains at most 8 boards" |
| `mode: chain` on a line with `digital:` | "mode: chain is for a normal Ultra line" |
| `mode: stream` on a line without `digital:` | "mode: stream needs a digital port" |
| `exclusive_with:` or `stream_wins:` on a chain light | there is no pixel stream to share the strip with |
| a `dig2analog_plus` or `ur_analog_m` light on the receiver's board | "a Diff-Power-UR-Digital-M has pixel lights only" |

The boards around it may be any mix of Diff-Power-UR-Analog-M and Diff-Power-UR-Digital-M receivers and Dig2Analog-Plus-5ch boards. A Dig2Analog-Plus-5ch board does not
pass answers on, so a receiver behind one cannot be heard: it still works (its commands reach it), without
[telemetry](Diff-Power-Telemetry) and without the Line status.

## The modes

`mode:` is one setting of the receiver (pixel mode CONFIG, kept on the receiver): any one of its lights may say it, the others
leave it out or agree. The hub sends it with the receiver's other settings, `auto` too, so a receiver forced earlier returns
to deciding for itself.

| `mode:` | Line | The receiver |
|---|---|---|
| `auto` (default) | a digital port or a normal Ultra line | decides once per power-up from what it sees: two Ultra frames in a row are a chain, a marker or four frames that are no Ultra frames a stream. Silence decides nothing (below). The YAML's line is what the hub expects. |
| `stream` | a digital port (`digital:`) | in the strip's data path; the hub's pixels pass |
| `chain` | a normal Ultra line | on the line; shows only its own effects |

A change takes effect at once, without a restart of the receiver.

**A line that starts late.** `auto` keeps the strip dark while it decides. A line that shows nothing for 2 s (the hub's ESP32
boots slower, the controller is off or restarting while the port already powers the receiver; the 2 s count from the power-up or from the line's last activity, a long HIGH of an
unplugged cable included) is no evidence: the strip is let go (the stored power-on
effect, if there is one, runs), the receiver stays undecided and watches the line. Whenever the hub starts, two Ultra frames make it a chain, and a marker or
four frames that are no Ultra frames make it a stream (with a power-on effect running and `stream_wins` set, the hub's pixels take the strip once it has decided, within half a second). If the strip was dark
meanwhile, the first two frames of the line show once, for about a millisecond, on the first dozen pixels, before the receiver knows; with a power-on effect
running nothing of the line ever reaches the strip. Line status reports descriptor/link availability separately.

## What the line carries

The line is an ordinary Ultra line: the preamble at start-up (4 N + 2 dark frames for N boards), a frame at least every
`refresh_interval`, the [telemetry](Diff-Power-Telemetry) polls in their windows, and the same commands for all boards. The
receiver's commands and settings sit in its own slot, three copies each and repeated by the refresh; when nothing is to be
said the slot holds a NOP. It differs from a [digital port](Diff-Power-UR-Digital-M-Port) in what is not there:

- no markers, no latch gaps, no `ur_digital_m_stream` light and no pixel copies in RAM;
- no hand-back: PIXEL_FX effect 0 does not exist as "back to the stream"; switching the light **off** darkens the strip
  (brightness 0 with the transition), and the Local effect status then reads `Off`;
- the effect clock is the header of every frame (no extra beacon), so receivers that got the same command render the same
  picture at the same host time, within about 0.1 ms.

A receiver that is writing flash (storing an effect) at the moment of a poll misses that window; the hub's normal retry
asks again. In its first second after a power-up the receiver neither answers polls nor relays them: it measures its clock against the hub's
frames (two a second apart) first, and an answer on an unmeasured clock could start outside its slot. The polls of that second count as missed windows
and are reflected in the hub's missed-poll statistics. A window it gives up because the line above it is still driven
counts as BUSY on its PIXEL page.

## The reset time

Every receiver in front of the Diff-Power-UR-Digital-M removes its own slot from the front of the frame,
so the receiver sees the hub's reset time plus 320 us for each of them between two frames. It reads each frame while the next one may already be coming
(its firmware keeps up with a frame that starts 150 us after the last one ended while a light effect runs; a heavy one, such as Pacifica on 300 or more pixels, holds
it longer and loses frames at some phases at 300 us). A Diff-Power-UR-Digital-M that is the first board of its
line sees the bare reset, and the hub then sends at least 500 us between frames, on an RMT line and on a PARLIO lane (`reset_time` is raised from the default
300 us, the log says so while the configuration is built): about 12 % fewer frames a second in a burst of queued commands. A longer `reset_time` is kept.

A frame that asks for answers (a poll) ends differently: it has no reset behind it, the hub drives the line LOW for **80 us** after the frame's last pulse and then lets go (the
protocol allows at least 60 us and at most 150 us), on an RMT line and on a PARLIO lane. A receiver that is the first board of its line ends the frame at that LOW or, when the
LOW is shorter than its own frame-end gap, at the release; a host that let go 2 us after the last pulse would not be answered. Nothing to configure. (On a [digital port](Diff-Power-UR-Digital-M-Port) the poll sits behind a marker and ends with the short LOW as before: a receiver there needs no more.)
A receiver behind a Diff-Power-UR-Analog-M sees the line held LOW by the board in front of it until the answers start, and is not affected.

## Settings that need the receiver's capability

The hub sends pixel mode CONFIG only when the validated
[descriptor](Diff-Power-Telemetry#identity-and-descriptors) declares the requested mode.
Telemetry must complete IDENTITY and descriptor reads; a silent receiver does not bypass the check after a timeout.
One-way operation requires a matching exported descriptor sidecar. Unsupported commands remain NOP.
Capabilities, effect limits and channel counts come from descriptors, without board-ID or version fallbacks.
After reconnect, pixel count stays unknown until the descriptor is back; see
[Digital current calibration](Diff-Power-UR-Digital-M-Calibration).
The [update protocol](Ultra-Firmware-Updates) requires trusted inventory for every physical node.

## What it reports

With the line's [telemetry](Diff-Power-Telemetry) the hub reads pixel state on page 0x11 and the line's
LINK_STATS separately. The receiver gets a **Line status** entity (diagnostic, on its device; once per receiver, on the light with the
lowest segment):

| Line status | |
|---|---|
| `Link locked` | LINK_STATS reports the line locked |
| `Link not locked` | LINK_STATS reports no lock |
| `Waiting for the receiver descriptor` | validated identity/descriptor not available |
| `Chain mode unavailable` | descriptor does not declare chain capability |
| `Waiting for link statistics` | descriptor is available; no line snapshot yet |

The light's **Local effect status** works as on a digital port.

## Limits

- Any position, several per line; the port limit (8 receivers on a Diff-Power port) and the current share are the
  line's, as for any board.
- Not yet verified on real hardware: still to be confirmed on the first boards.
