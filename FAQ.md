Boards covered: [Dig2Analog-Plus-5ch](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch), [Diff-Power-UR-Analog-M](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Analog-M), [Diff-Power-UR-Digital-M](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M).

# FAQ

Questions about Ultra mode on the QuinLED Dig2Analog-Plus-5ch (and the Diff-Power Ultra receiver), with
ESPHome examples. The QuinLED Ultra protocol has its own FAQ, for other controllers: [protocol wiki: FAQ](https://github.com/intermittech/quinled-ultra-protocol/wiki/FAQ).

- [How fast is the Ultra protocol compared to WS2805 / WS2915?](#how-fast-is-the-ultra-protocol-compared-to-ws2805--ws2915)
- [WS2805 and WS2915 use 800 kHz signalling. What does Ultra use?](#ws2805-and-ws2915-use-800-khz-signalling-what-does-ultra-use)
- [Can ESPHome (or another controller) send effects that the board runs itself?](#can-esphome-or-another-controller-send-effects-that-the-board-runs-itself)
- [Do my ESPHome `random` effects work in Ultra mode?](#do-my-esphome-random-effects-work-in-ultra-mode)
- [Which effects can the board run, and how do they compare to ESPHome's?](#which-effects-can-the-board-run-and-how-do-they-compare-to-esphomes)

---

## How fast is the Ultra protocol compared to WS2805 / WS2915?

In raw frames per second, Ultra is the slowest of the three, on purpose: it sends commands that the boards carry
out, not a stream of output values.

| | WS2805 | WS2915 | Ultra |
|---|---|---|---|
| Bits per board per frame | 40 (5 × 8 bit) | 80 (5 × 16 bit) | 256 (one command slot) |
| Bit time | ~1.25 µs | ~1.25 µs | 1.25 µs (800 kbit/s) |
| Frames per second, 1 board | ~2,800 | ~2,300 | ~1,100 |
| Frames per second, 10 boards | ~1,250 | ~750 | ~265 |
| Frames per second, 50 boards | ~350 | ~190 | **~15** (a 50-board pin runs at 200 kbit/s) |

**What a frame carries is different:**
- **WS2805 / WS2915:** a frame is the output level right now. The controller sends every step of every fade.
  Controllers such as WLED typically send 40-60 frames per second, and at 8 bit a slow fade at low brightness
  steps visibly.
- **Ultra:** a frame carries commands, for example "go to this colour over 2 s with this curve".
  The board computes the result itself, 1,000 times a second in 16 bit, on a clock shared by every board. A 2-second
  fade is one command, but the board renders 2,000 smooth steps. Analog effects need new targets from the hub.

**How quickly a change shows:**
- **WS:** with the next frame, typically ~17-25 ms, board by board as the data passes.
- **Ultra:** with 10 boards a change shows under ~40 ms after a Home Assistant action (the command on the wire plus a
  deliberate start delay), and every board on every data pin starts on the same millisecond. A 50-board pin runs at
  200 kbit/s (65 ms frames), so there it takes a few frames longer.

**Where Ultra is limited:** effects that ESPHome renders itself, such as its own effects or
[Ultra strip](Ultra-Strip) pixels. These share the host budget of up to 20 SETs/s/light within the [30% line budget](Ultra-Line-Options#effect-traffic-budget). The board glides between updates, so motion stays
smooth. Fast pixel animations across many boards are the one case where raw WS2805 streaming does better.

**What Ultra gets for its extra bits:**
- normal commands have repeats and refresh; effect samples go out once, and the next sample repairs loss;
- 16-bit levels;
- [host effects with receiver interpolation](Ultra-Effects) and [power-on scenes](Ultra-Lights#power-on-scene);
- [firmware updates](Ultra-Firmware-Updates) over the same data line;
- [telemetry](Diff-Power-Telemetry) back from Diff-Power receivers.

## WS2805 and WS2915 use 800 kHz signalling. What does Ultra use?

The same kind of signal at the same speed: 800 kbit/s (ESPHome's default), with slower profiles of 600, 400 and
200 kbit/s for long [Dig2Analog-Plus-5ch chains](Ultra-Line-Options#long-chains) and for the
[step-down](Ultra-Line-Options#per-port-line-step-down).

**What it shares with WS2805 / WS2915:**
- one data wire plus GND, idle LOW;
- every bit starts with a rising edge, and **the length of the high pulse is the bit value**;
- a gap between frames: at least 500 µs for Ultra.

So the same cables, level shifters and the QuinLED Diff-Power RS-485 transport work unchanged, and the board tells
all three protocols apart on the same input.

| | High | Low | Bit |
|---|---|---|---|
| '0' | 300 ns | 950 ns | 1.25 µs |
| '1' | 950 ns | 300 ns | 1.25 µs |

**Why chains have a limit:** each board passes the signal on without re-timing it, so pulse-width errors add up
along a chain. A QuinLED Diff-Power port therefore takes up to 8 receivers, and a Dig2Analog-Plus-5ch data pin up to 50
boards, at a speed set by its board count (1–20 boards 800, 21–34 600, 35–50 200 kbit/s). In WS mode (the `ws2915:`
component) a Dig2Analog-Plus-5ch data pin takes up to 10 boards: [chain length in WS mode](https://github.com/intermittech/quinled-ultra-firmware/wiki/WS-Modes-And-Config-Frames#chain-length-in-ws-mode).

Ultra's lower frame rate comes from its 256 bits per board, not from the bit speed.

Details: [protocol wiki: Physical layer](https://github.com/intermittech/quinled-ultra-protocol/wiki/Physical-Layer).

## Can ESPHome (or another controller) send effects that the board runs itself?

Analog effects are generated on the hub. ESPHome sends SET targets with transitions, and receivers interpolate
them in 16 bit. `ultra_color_loop`, for example, generates an HSV hue wheel; `ultra_strobe` generates the configured
colour steps and transitions at the bus cadence. These effects require the ESP32 to keep running.

The hub never sends analog EFFECT (0x03), STEP (0x04), or SCENE_EFFECT (0x0A), including during stop, replay or
unused-light clearing. Digital pixel receivers have their own [local pixel effects](Diff-Power-UR-Digital-M-Effects).
See [host effect generators](Ultra-Effects#host-effect-generators).

## Do my ESPHome `random` effects work in Ultra mode?

Yes. Both `random` and `ultra_random` use the ESPHome random generator on the hub:

```yaml
default_transition_length: 2s
effects:
  - random:
      name: "My Slow Random Effect"
      transition_length: 60s
      update_interval: 60s
```

The hub picks brightness/colour targets and sends SET transitions. The receiver renders the fade in 16 bit.
If the hub stops, the receiver finishes the current target or applies its signal-loss policy.
Wi-Fi or Home Assistant loss alone does not stop the hub's generator.
See [power-on levels](Ultra-Lights#power-on-levels) for fixed output before the hub takes over.

## Which effects can the board run, and how do they compare to ESPHome's?

The nine `ultra_*` analog effects run on the hub: pulse, strobe, flicker, random, candle, breathe, colour loop,
sunrise and sunset. Their options and generators are listed under [host effect generators](Ultra-Effects#host-effect-generators).
The receiver handles transitions, gamma and output mapping between SET targets.

The same light can also use ESPHome's effects or custom lambdas. For patterns across lights, use an
[Ultra strip](Ultra-Strip) with addressable effects. All analog effect output, including strips and partitions,
shares a cap of 20 SETs/s/light and the [30% line budget](Ultra-Line-Options#effect-traffic-budget); interpolation keeps slower changes smooth.
Fast strobes and chases are constrained by that cadence. Analog effects require a running hub.
