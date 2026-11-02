Boards covered: [Diff-Power-UR-Digital-M](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M).

# Diff-Power-UR-Digital-M port

A **Diff-Power-UR-Digital-M** sits **in the data path of a pixel strip**: the controller's pixel
stream goes through it to the strip, and the same wire carries the receiver's commands and its answers. A line with
`digital:` is such a **digital port**: one receiver per port (`num_boards: 1`). The
[`ur_digital_m`](Diff-Power-UR-Digital-M-Effects) light (effects the receiver makes itself) and the `ur_digital_m_stream` light (an
ESPHome addressable light on the same strip) need it. The same receiver can also sit at any position of a normal Ultra line,
without `digital:`: [chain mode](Diff-Power-UR-Digital-M-Chain) (`mode: chain`; `mode: stream` is this port).

```yaml
external_components:
  - source: github://intermittech/quinled-ultra-esphome@main
    components: [ultra_line, diffpower, ur_digital_m, ur_digital_m_stream]

ultra_line:
  - id: line1
    pin: GPIO16
    num_boards: 1
    digital:
      reset_time: 300us        # the strip chip's latch time; the default 300 us
    port: port1                # the Diff-Power port (its power)
    telemetry:                 # optional: the receiver's answers (Diff-Power telemetry)
      uart_id: rs485_1
      name: Port 1
      direction_pin: GPIO4     # needed with telemetry: the hub lets go of the line for the answer
      receivers:
        - device_id: garden_strip

light:
  - platform: ur_digital_m_stream
    name: Garden strip (stream)
    ultra_line_id: line1
    num_leds: 300
    chipset: ws2812            # ws2811, ws2812, ws2815, sk6812, ws2805; or bit0_high ... bit1_low
    channel_colors: GRB
```

## What the wire carries

Everything goes out in turns, one transmission at a time:

```
pixel frame | LOW | marker + Ultra frame | LOW 300 us | pixel frame | ...
```

- A **pixel frame** is the strip's own data (the stream light's pixels). The receiver passes it on, delayed by a few
  hundred microseconds.
- A **marker frame** is a command, a refresh or a poll for the receiver: a 20 µs HIGH marker, then one
  [Ultra frame](Ultra-How-It-Works). The receiver takes it off the wire: **the strip never sees markers, frames or
  answers**. The hub keeps the wire LOW for 350 µs before a marker and 300 µs after a frame, and sends nothing while it
  waits for an answer.
- A **poll** asks the receiver for a [telemetry](Diff-Power-Telemetry) page. The hub lets go of the data line after the
  frame; the receiver answers within 900 µs; the hub takes the line back at the end of the window (1.4 ms at 1 Mbaud) and
  continues with pixels. This is why `direction_pin` is needed with `telemetry:`.
- The hub sends **no preamble** and takes **no chain lock**: the marker says "for you", there is one receiver.

The sender library of the [protocol](https://github.com/intermittech/quinled-ultra-protocol) and this component share the
planner (`ultra_dport.h`, the same file in both); its tests drive it against the receiver's own delay line.

## Timing rules you may notice

- **No marker for 1 s after the port is powered** (the receiver boots; a marker earlier would reach the strip as pixels).
  Pixel frames go from the start.
- A frame at least every `refresh_interval` (the hub's refresh of the receiver's state), also with nothing to do.
- While the receiver runs a **local effect** (the `ur_digital_m` light), the hub sends **no pixels** and a header (a
  command, a poll or a NOP) at least **once a second**: the receiver's effect clock comes from the headers. Switching the
  light off, or switching the stream light on, hands the strip back: the stream restarts after the receiver has
  finished its frame and a reset, and after one marker frame (a NOP): the receiver goes back to the stream only after a LOW as
  long as its chip's latch, which a stream with a short reset (SK6812 at 80 µs) never gives it, and the marker frame's 350 µs LOW does.
- A **command storm** (many changes at once) does not starve the stream or the polls: a pixel frame that is due goes
  before a second marker frame, a poll before the next command frame.

## When the receiver does not answer

A receiver that does not answer (not connected, cable, no power) is polled 3 times in quick succession, again 3 times
60 s later, and then **not at all**: from then on the hub sends no marker frame to it (every try is a glitch on the strip),
only pixels. The state is **kept across restarts**. One answer in between starts the count again. The log says so:

```
GPIO16: the receiver does not answer: 3 more tries in 60 s
GPIO16: the receiver does not answer: no more markers on the strip until it is retried (ultra_line.retry_receiver, or its Retry button)
```

Poll it again after fixing the cause with the action (a button in the example):

```yaml
button:
  - platform: template
    name: Retry receiver
    on_press:
      - ultra_line.retry_receiver:
          id: line1
```

Commands queued meanwhile go out when it is polled again.

## Descriptor and calibration

Protocol 0.3 uses a validated [descriptor](Diff-Power-Telemetry#identity-and-descriptors) for capabilities and limits.
After reconnect, pixel count is unknown until the descriptor is back. Local-effect lights expose
[colour controls](Diff-Power-UR-Digital-M-Effects#speed-intensity-palette-and-the-other-colours) and the receiver offers
[current calibration and automatic count](Diff-Power-UR-Digital-M-Calibration).
During a digital calibration this chain pauses stream and scene/config traffic; other chains continue.

## Limits

- One receiver per port, RMT line (no PARLIO lane), no [firmware update](Ultra-Firmware-Updates) over this data line.
- The stream light costs two copies of its frame in RAM (3 bytes per pixel, 4 with white) besides its own buffer; the
  newest frame wins while the line is busy.
- `ur_digital_m_stream` has the chips above and up to 4 channels per pixel (RGB, RGBW); five-channel strips (WS2805
  RGBCCT) are driven by the receiver's local effects, not by the stream light.
- Not yet verified on real hardware: still to be confirmed on the first boards.
