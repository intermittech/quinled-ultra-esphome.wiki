Boards covered: [Dig2Analog-Plus-5ch](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch), [Diff-Power-UR-Analog-M](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Analog-M), [Diff-Power-UR-Digital-M](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M).

# quinled-ultra-esphome wiki

ESPHome external components for boards on the [QuinLED Ultra protocol](https://github.com/intermittech/quinled-ultra-protocol/wiki),
such as the QuinLED Dig2Analog-Plus-5ch and the Diff-Power receivers, in Ultra mode. The
board works as a co-processor: ESPHome sends **what** should happen (a colour with a transition length, a host-generated effect target, a
setting), and the board computes **how**, every millisecond, in 16 bit, in step with every other board on the line.

## Getting started

- [Installation](Installation): adding the components to ESPHome, pinning a version.
- [Ultra mode](Ultra-Mode): what it is, a quick start, and the map of its pages. Up to 50 boards per data pin.
- [FAQ](FAQ): speed compared to WS2805 / WS2915, the signal, host effects and receiver interpolation.

## Ultra mode

| Page | |
|---|---|
| [Ultra lights](Ultra-Lights) | Channels and light types, dim to warm, restore-following scenes and fixed power-on/signal-loss levels |
| [Ultra effects](Ultra-Effects) | The `ultra_*` host effects, ESPHome's own effects |
| [Ultra strip](Ultra-Strip) | ESPHome's addressable effects across Ultra lights (`ultra_analog_strip`) |
| [Ultra board settings](Ultra-Board-Settings) | PWM frequency and the [PWM presets](Ultra-Board-Settings#pwm-presets), stagger, signal loss, boot protocol, camera mode |
| [Ultra current](Ultra-Current) | `power_limit`, the boards' current sense, the current calibration |
| [Ultra line options](Ultra-Line-Options) | Long chains, several data lines, start delay, `power_supply`, diagnostics sensors |
| [Ultra firmware updates](Ultra-Firmware-Updates) | The boards' firmware over the data line, from Home Assistant |
| [Ultra: how it works](Ultra-How-It-Works) | Frames, addressing, recovery, the clock, start-up |
| [PARLIO lanes](PARLIO) | Up to 16 data lines on an ESP32-P4 (`ultra_parlio`), several telemetry lines on one UART |

## QuinLED Diff-Power

| Page | |
|---|---|
| [Diff-Power ports](Diff-Power-Ports) | A Diff-Power sender's ports in standby and waking (`diffpower`) |
| [Power modes and pre-wake](Power-Modes) | Standby, During dark (the sunrise / sunset from Home Assistant), Always on, Off; pre-wake on motion |
| [Setup](Setup) | A pre-flashed controller: the receivers per port, a layout per receiver, the YAML block for your lights |
| [Diff-Power telemetry](Diff-Power-Telemetry) | The receivers reporting back: what it needs, the polling, several ports |
| [Telemetry entities](Telemetry-Entities) | The entities per receiver, light, port and controller |
| [Telemetry dashboards](Telemetry-Dashboards) | The energy dashboard, names in Home Assistant, dashboard examples |
| [Lifetime ledger](Lifetime-Ledger) | The receivers' lifetime counts kept on the ESP32; replacing a board or the controller |
| [Commissioning](Commissioning) | Commission and Finalize a port: the board, the 55 V, the receivers, the cable under load, the final checks |

## Diff-Power-UR-Digital-M

| Page | |
|---|---|
| [Diff-Power-UR-Digital-M effects](Diff-Power-UR-Digital-M-Effects) | A pixel strip whose effects the receiver makes itself: the effect list, Speed / Intensity / Palette, transitions, streaming and local effects (`ur_digital_m`) |
| [Diff-Power-UR-Digital-M port](Diff-Power-UR-Digital-M-Port) | The receiver in a pixel strip's data path: frames behind markers, the stream light (`ur_digital_m_stream`), polls, the back-off and its retry |
| [Diff-Power-UR-Digital-M chain mode](Diff-Power-UR-Digital-M-Chain) | The receiver at any position of a normal Ultra line, mixed with the other receivers: `mode:`, where it sits, the Line status |

## More

- [Development](Development): layout, the protocol header, running the tests; [what the tests cover](Development-Tests).

## Related

- [quinled-ultra-firmware](https://github.com/intermittech/quinled-ultra-firmware) ([wiki](https://github.com/intermittech/quinled-ultra-firmware/wiki)): the board firmware: building, flashing, the
  [console](https://github.com/intermittech/quinled-ultra-firmware/wiki/Console), updates over the data line.
- [quinled-ultra-protocol](https://github.com/intermittech/quinled-ultra-protocol) ([wiki](https://github.com/intermittech/quinled-ultra-protocol/wiki)): the protocol specification, for other controllers too.
- [esphome-ws2915-ws2805](https://github.com/intermittech/esphome-ws2915-ws2805) ([wiki](https://github.com/intermittech/esphome-ws2915-ws2805/wiki)): WS2805 / WS2915 boards, and the Dig2Analog-Plus-5ch in
  WS mode (`ws2915.send_config`).
