# What the tests cover

Run commands and pinned dependencies: [Development](Development#tests).
Tests consume the production protocol 0.3 / ABI-3 header. Host models establish hub behavior;
receiver and hardware checkpoints have separate qualification status.

| Suite | Coverage |
|---|---|
| `run_ultra_host_test.py` | Scheduler, mapping, full-byte targets/flags, LIGHT_DEF base, scoped CONFIG and applied-value CRC, framing/TIME, repeats, refresh and resync |
| `run_analog_effects_test.py` | Production host effect/output code, native endpoint timing, sampled cadence, transitions and stored levels |
| `run_ultra_stream_host_test.py` | Sample glide, pacing, newest-target replacement and delayed interpolation |
| `run_ultra_change_log_test.py` | Light changes in the log: the texts, a line a second per board (a dragged slider), an interrupted transition, the warnings, the boot and idle lines |
| `run_ultra_lifecycle_test.py` | Setup, production RMT/PARLIO update paths, reservation refusal/expiry, retry TIME/CRC restamping, deadline retention, bounded drain, shutdown/ABORT and fresh confirmation |
| `run_ultra_contract_test.py` | Production 0.3 targets, scopes, descriptors, scenes, rate budgets and per-port step-down policy |
| `run_ultra_telemetry_test.py` | Hub return transport, validated identity/descriptor reassembly, capabilities, coherent counters, polling, missing/replaced receivers and calibration/model reads |
| `run_ultra_ledger_test.py` | Lifetime ledger, stored-copy faults and long runs |
| `run_ultra_telemetry_fuzz.py` | Random, malformed and boundary answers; bounded status text |
| `run_diffpower_test.py` | Port standby/wake, timing, power retention and shutdown |
| `diffpower_config_test.py` | Nested partitions and wake targets |
| `run_update_abi3_test.py` | QDU6 descriptors, full targets/layouts, manifest range/overlap rejection, SHA/CRC checks, UID-selected transactions, credits/BUSY, deadlines, abort and FW_UPDATE confirmation |
| `run_ultra_parlio_test.py` | Shared-clock lanes, shared UARTs, drain/restart and release deadlines; 25 negative controls, 16 feature combinations and render benchmark |
| `run_ur_digital_m_test.py` | PIXEL_FX output/segment, scoped pixel CONFIG, page 0x11, descriptor capabilities, catalogue, Colour 2/3 and custom entities, digital transport |
| `run_ultra_chain_reset_test.py` | First-board Digital-M 500 µs floor on RMT/PARLIO and generated timing |
| `run_ultra_power_model_test.py` | Analog Power model v1, digital v2, coherent availability, signed idle current and entity text |

`validate_configs.py` covers 424 schema cases and five entity-codegen cases; CI also validates its 18 compile
configurations. Compilation and host assertions do not establish physical timing or receiver correctness.

## Host effect and level contracts

[Analog effects](Ultra-Effects) run on the hub; the tests execute production generators and output paths.
Sampled targets are capped at 20 SETs/s per light, with per-light `effect_rate` and uniform scaling to the
[30% line budget](Ultra-Line-Options#effect-traffic-budget). Strip/partition effects share pacing;
commissioning retains normal repeats. Native pulse, random and strobe preserve endpoint timing.
Coverage includes sunrise/sunset completion and clock wrap, zero-output power retention, full-interval fades,
both stored SCENE selectors and fade-in, and rejection of reserved opcodes/types.

## ABI-3 update contracts

The Zig 0.16.0 suite checks pinned QDU6 vectors, including the corrected UID16 fingerprint, ANNOUNCE halves,
DATA index 65535, END, SELECT, STATUS, ABORT and PING. Delayed ANNOUNCE/DATA/STATUS and wrong UID/index
negative controls fail. Nonzero confirmation INDEX is covered.
Complete transmission without installation remains unconfirmed. Lost STATUS replies and abort retain busy
deadlines. Retry deferral shifts operation/window/training clocks and stamps actual TIME/CRC on the wire.
Live target/layout mismatch, incomplete physical inventory and unsupported profiles reject admission.

## Receiver and hardware checkpoints

The receiver contracts always run on the pinned firmware's sources: the board engine (host and stream tests), the
wire-3 contract (`run_ultra_contract_test.py`), the telemetry answer path (`run_ultra_telemetry_contract_test.py`)
and the digital port replayed into the receiver's delay line (`run_ur_digital_m_test.py`). A missing or
mismatched firmware fails. Beyond them, receiver rendering/scenes/config CRC/clamps, return relaying, calibration persistence/count/restore and actual
bootloader erase/program/status/reboot behavior require receiver validation. Physical timing, profile/path
distortion, PARLIO group reacquisition/render cost, supply/fuse indications and update power-cut recovery
are not yet verified on real hardware.
