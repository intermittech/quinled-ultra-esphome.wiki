Boards covered: [Dig2Analog-Plus-5ch](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch), [Diff-Power-UR-Digital-M](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M).

# Development

## Layout

| Path | |
|---|---|
| `components/ultra_line/` | [Ultra mode](Ultra-Mode): `__init__.py` (the line hub), `analog_light.py` (the analog lights' schema and code, [`ultra_*` effects](Ultra-Effects)), `ultra_line.h/.cpp` (RMT, settings, power supply, calibration), `ultra_light.h/.cpp` (light output, board-run transition), `ultra_effects.h`, `ultra_core.h` (scheduler and value mapping, no ESP-IDF dependency), `ultra_stream.h` (glide of streamed steps), `update.py` / `fw_*` / `update_session.h` ([board firmware updates](Ultra-Firmware-Updates)), `ultra_protocol.h` and `ultra_update.h` (copies, see below), `ultra_parlio.h` (the PARLIO lanes: the bit grid, the stream's clock and its render deadline, a lane's mailbox, the renderer; no ESP-IDF dependency), `parlio_timing.py` (the sample grid, for the configuration check and the code generation) |
| `components/dig2analog_plus/`, `components/ur_analog_m/` | the light platforms of the Dig2Analog-Plus-5ch and the Diff-Power-UR-Analog-M (`light.py`: the analog lights of `ultra_line`) |
| `components/ultra_parlio/` | [PARLIO lanes](PARLIO): the bus (the PARLIO TX unit, its two DMA buffers, the render task, the timer for the direction pins and the render deadline) |
| `components/ultra_analog_strip/` | [Ultra strip](Ultra-Strip): a virtual addressable strip of Ultra lights |
| `components/ur_digital_m/` | [Diff-Power-UR-Digital-M effects](Diff-Power-UR-Digital-M-Effects) and [chain mode](Diff-Power-UR-Digital-M-Chain): segment lights (`light.py`, `ur_digital_m.h/.cpp`) and the protocol catalogue (`pixel_fx_catalogue.json`, `catalogue.py`); pixel page 0x11 and LINK_STATS logic in `ultra_line/ultra_pixel_fx.h` |
| `components/ur_digital_m_stream/` | [Diff-Power-UR-Digital-M port](Diff-Power-UR-Digital-M-Port): the addressable light on the strip behind a receiver (`light.py`, `ur_digital_m_stream.h/.cpp`); the port itself is the hub's digital mode (`ultra_line`: `ultra_dport.h`, a copy of the sender library's planner, and `loop_digital_` / `transmit_digital_`) |
| `examples/` | Configurations for the Dig2Analog-Plus-5ch |
| `tests/` | Host tests, schema tests, compile helpers |

## The shared headers

- **`ultra_protocol.h`** is the reference header of [quinled-ultra-protocol](https://github.com/intermittech/quinled-ultra-protocol), copied **unchanged** from a
  release tag. Every copy (this one, the board firmware's) must be byte-identical to the header of one tag;
  `.gitattributes` keeps it LF.
- **`ultra_update.h`** (the firmware-update frames) is a copy of the board firmware's `src/core/ultra_update.h`
  ([quinled-ultra-firmware](https://github.com/intermittech/quinled-ultra-firmware)), also kept identical.

## Tests

```bash
python tests/run_all.py                      # every host step below, as CI's host job runs them (read from ci.yml)
python tests/check_pins.py                   # the pins: PROTOCOL_REF, FIRMWARE_REF, the firmware's protocol pin, header copies, vendored sender
python tests/run_ultra_host_test.py          # scheduler / mapping / frames, on the board engine
python tests/run_ultra_stream_host_test.py   # glide of streamed steps (strip pixels, host-side effects)
python tests/run_ultra_change_log_test.py    # light changes in the log (texts, rate limits, warnings)
python tests/run_analog_effects_test.py      # production generators, SET cadence and both stored levels
python tests/run_ultra_lifecycle_test.py     # the light's setup, the update entity, the hub's loop / transmit (stand-ins for ESPHome)
python tests/run_ultra_contract_test.py      # production 0.3 targets, scopes, descriptors, scenes and rate policy
python tests/run_ultra_telemetry_test.py     # return-channel hub logic against a modelled receiver chain
python tests/run_ultra_telemetry_contract_test.py # the hub's polls through the receiver firmware's answer path
python tests/run_ultra_ledger_test.py        # lifetime ledger against a frozen reference, stored-copy faults and long runs
python tests/run_ultra_telemetry_fuzz.py     # random, malformed and boundary answers; bounded status texts
python tests/run_diffpower_test.py          # port power manager: standby, wake, timing and shutdown
python tests/diffpower_config_test.py        # nested partitions and wake targets
python tests/run_update_abi3_test.py         # QDU6 images, manifests, UID transactions, deadlines and confirmation
python tests/run_ultra_parlio_test.py        # PARLIO lanes, shared UARTs; its negative controls and the render's cost
python tests/run_ur_digital_m_test.py        # pixel effects, CONFIG, page 0x11, light logic, catalogue, digital transport and receiver delay line
python tests/run_ultra_chain_reset_test.py   # first-receiver reset floor on RMT / PARLIO, including generated timing
python tests/run_ultra_power_model_test.py   # analog v1 / digital v2 model entities and formats
python tests/validate_configs.py             # schema cases via `esphome config` (optional name filters: ... dim_to_warm)
python tests/make_ultra_compile_config.py    # generate the ten Ultra compile configurations below
python tests/local_examples.py               # the examples with the local components
esphome compile tests/build/ultra/ultra-example.yaml          # (PowerShell or cmd, see below)
esphome compile tests/build/examples-local/quinled-dig2analog-plus-downlights.yaml
```

- **Dependencies (required):** the host tests run against `quinled-ultra-protocol` and the receiver firmware
  `quinled-ultra-firmware`, pinned in `ci.yml` (`PROTOCOL_REF`, `FIRMWARE_REF`): checkouts next to this repository,
  or `ULTRA_PROTOCOL` / `ULTRA_FIRMWARE`. A missing one fails, never skips. `tests/check_pins.py` fails when one pin
  moves alone (the firmware must pin the same protocol commit; one header in three copies).
- **Receiver contracts (always on):** the board engine, the wire-3 contract, the telemetry answer path and the digital
  port's delay line run on the pinned firmware's own sources; its header must equal the component's.
- **CI** (`.github/workflows/ci.yml`): the pin check, every host suite with the receiver contracts, schema/entity
  checks, and the 18 compile targets below. The tested schema set contains 424 cases and five
  entity-codegen cases. PARLIO covers 25 negative controls, 16 feature combinations and the render benchmark.
- **Toolchain:** Python 3.13, ESPHome 2026.9.1 and **Zig 0.16.0** (`ziglang==0.16.0`), with C++17,
  warnings-as-errors and UBSan in the ABI-3 suite. CI ESP-IDF is 5.5.5; validated local builds use 5.5.1.
  Install with `pip install esphome==2026.9.1 ziglang==0.16.0`.
- **Local ABI-3 toolchain:** when using the exported test toolchain, set `PYTHONPATH` to
  `tests/build/update_abi3/toolchain` before invoking runners; use its Zig 0.16.0 wrapper.
- **Coverage:** [What the tests cover](Development-Tests), including ABI-3 update negative controls and
  [line step-down](Ultra-Line-Options#per-port-line-step-down).
- **Schema tests:** good and bad configurations, checked for the right errors and warnings (also the RAM warning and
  the update's hardware per line), receiver frame-rate settings and the generated group-command budget.
- **Windows:** run `esphome compile` from PowerShell or cmd. ESP-IDF doesn't support Git Bash ("MSys/Mingw is not
  supported"): there a compile can end with "Successfully compiled program" and exit code 0 without building
  anything, so a local check must look for the image (`.esphome/build/<name>/build/firmware.ota.bin`, made by that
  run), not the message.

### CI compile matrix

Run `python tests/local_examples.py` and `python tests/make_ultra_compile_config.py` first. Each command below
compiles the local components with ESPHome. CI runs each target separately and records its RAM / flash usage
from the compile log; locally, `esphome compile` prints those figures.

```bash
esphome compile tests/build/ultra/ultra-example.yaml # RGBCCT hub, effects, settings, diagnostics and updates
esphome compile tests/build/ultra/ultra-strip.yaml # virtual addressable strip with test additions
esphome compile tests/build/ultra/ultra-telemetry.yaml # classic ESP32 receiver telemetry and entities
esphome compile tests/build/ultra/ultra-p4-telemetry.yaml # ESP32-P4, four telemetry lines on ports
esphome compile tests/build/ultra/ultra-diffpower.yaml # classic ESP32, four Diff-Power ports
esphome compile tests/build/ultra/ur-digital-m.yaml # digital receiver effects and streaming
esphome compile tests/build/ultra/ultra-chain.yaml # digital receiver chain mode
esphome compile tests/build/ultra/ultra-p4-parlio.yaml # 16 PARLIO lanes, shared UART telemetry and an RMT line
esphome compile tests/build/ultra/ultra-p4-parlio-lights.yaml # eight PARLIO lanes at 10 MHz, lights only
esphome compile tests/build/ultra/ultra-p4-parlio-ports.yaml # 16 PARLIO lanes on Diff-Power ports
esphome compile tests/build/examples-local/quinled-dig2analog-plus-rgbcct.yaml # RGBCCT example
esphome compile tests/build/examples-local/quinled-dig2analog-plus-downlights.yaml # downlights example
esphome compile tests/build/examples-local/quinled-dig2analog-plus-candle-niche.yaml # candle and niche effects example
esphome compile tests/build/examples-local/quinled-dig2analog-plus-strip.yaml # virtual strip example
esphome compile tests/build/examples-local/quinled-dig2analog-plus-strip-partition.yaml # partitioned strip example
esphome compile tests/build/examples-local/quinled-diff-power-ultra-sender.yaml # Diff-Power sender example
esphome compile tests/build/examples-local/quinled-diff-power-ur-digital-m.yaml # digital receiver example
esphome compile tests/build/examples-local/quinled-diff-power-ultra-chain.yaml # receiver chain example
```

## PARLIO and shared UARTs (built, not on the bench yet)

Up to 16 lines on an ESP32-P4 (`ultra_parlio`) and several lines on one telemetry UART
(`receiver_enable_pin`): see [PARLIO lanes](PARLIO). Still open:
- the bench: the PARLIO stream on a scope (the timing, the direction pins' timer, a buffer switch, a stop and
  restart), the render task's real cost on a P4;
- the ESP32-S31 (16-bit PARLIO in its preliminary datasheet) once ESP-IDF supports it;
- the P4's BitScrambler could expand the bits into the waveform in hardware (a fraction of the CPU and of the
  buffers);
- `CONFIG_SPI_FLASH_AUTO_SUSPEND` (flash writes that let code from flash run on) would let the render task go on
  through flash writes instead of the stream stopping; ESP-IDF supports it on specific flash chips only (and an OTA
  to it needs a bootloader with it), so it isn't set;
- shared select-line firmware scheduling: see [Later: shared select lines](PARLIO#later-shared-select-lines).

## Status

- **ESP32 classic:** compiles (ESP-IDF 5.5); host and schema tests pass.
- **ESP32-P4:** compiles with 4 lines and [telemetry](Diff-Power-Telemetry) on all 4, each line on a [Diff-Power port](Diff-Power-Ports)
  (`tests/build/ultra/ultra-p4-telemetry.yaml`, in CI).
- **Diff-Power ports:** a 4-port classic ESP32 example compiles (`tests/build/ultra/ultra-diffpower.yaml`, in CI).
- **ESP32-P4, PARLIO:** compiles with 16 lanes and telemetry on 4 shared UARTs, also with each lane on a Diff-Power
  port, and with 8 lanes at 10 MHz without telemetry (`tests/build/ultra/ultra-p4-parlio*.yaml`, in CI);
  host-tested; not on hardware yet.
- **ESP32-S3:** the schema accepts it (`use_dma`); not compiled yet.
- **ESP32-S31:** ESPHome lists it; its ESP-IDF (5.5) doesn't support it yet.
- **ESP32-C2 / C61:** not supported (no RMT).
- **Hardware:** Dig2Analog-Plus-5ch rev 0.4 prototypes run firmware 0.7.2; hardware qualification is not finished. The Diff-Power receivers are in development.

## License

GPL-3.0, the same as the ESPHome C++ core these components compile into.

## Host effect compile recipe

Run from PowerShell with the ESPHome environment active and `MSYSTEM` unset. The validated local toolchain uses
ESPHome 2026.9.1 and ESP-IDF 5.5.1 at `C:/Espressif/frameworks/esp-idf-v5.5.1` with its Python environment/tools.

```powershell
Remove-Item Env:MSYSTEM -ErrorAction SilentlyContinue
$env:IDF_PATH = 'C:/Espressif/frameworks/esp-idf-v5.5.1'
python tests/make_ultra_compile_config.py
python tests/local_examples.py
esphome compile tests/build/ultra/ultra-example.yaml
esphome compile tests/build/ultra/ultra-diffpower.yaml
esphome compile tests/build/ultra/ultra-strip.yaml
```

Verify each generated `firmware.ota.bin` is fresh. Tests consume the production protocol 0.3 header;
the ABI-3 suite checks pinned corrected UID16 vectors. Host success does not qualify the receiver engine,
bootloader, physical profile timing, calibration persistence or power-cut recovery.
