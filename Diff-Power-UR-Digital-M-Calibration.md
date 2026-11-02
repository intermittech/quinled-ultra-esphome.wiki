# [Diff-Power-UR-Digital-M](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M) current calibration and automatic count

See [digital port](Diff-Power-UR-Digital-M-Port), [chain mode](Diff-Power-UR-Digital-M-Chain) and
[telemetry](Diff-Power-Telemetry) for setup.

Press the receiver's **Calibrate current** button with telemetry connected. A standby port wakes for the request;
the hub allows up to 30 seconds for power, fresh identity and startup commands to settle. The hub checks the descriptor calibration capability and the
PIXEL_CALIBRATION feature (protocol 0.3). No strip rating is entered. Discovery, reconnect, scheduled analog
calibration and commissioning do not start a digital test. The receiver briefly turns the strip black, probes its address
boundary, measures channels and mixtures, then restores the output. Its measurement deadline is the receiver's own
(6 s on the CH32V203 Digital-M, 6.5 s on the CH32V407 Digital-M: the `cal_ms` of its descriptor); the hub waits for restoration for 50 ms plus
one and a half times that: 9.05 s or 9.8 s from sending the request. A silent receiver therefore ends in
`Stopped: timed out or no answer` after that time. **Cancel calibration** requests restoration.

Streaming and scene/config keep-alives on that chain pause during the job. Other chains continue. Progress is
polled at most once per second; sparse NOP clock frames leave quiet measurement gaps. The newest queued stream
frame and scene/config state resume after DONE/FAILED or the restore deadline. Calibration frames are not polled
for normal consumption averages. The configured scene geometry is never changed.

On the receiver device, basic/full diagnostics provide **Calibration** (phase, last error, pending save, quality),
**Current model**, **Power model**, **Configured pixel count**, **Detected pixel count**, and **Pixel count**.
Full diagnostics also creates **Used pixel count**, disabled by default. Counts have no statistics state class.
Explicit YAML entity overrides work with diagnostics none. Counts mean addressable pixels/groups, not LED packages.

Pixel count shows configured/detected/used together. If fewer pixels are found than configured, Problem turns on and explains:
"fewer pixels found than configured: short strip, wrong LED type or a data break at pixel N", where N is the first
missing address. At the search cap (the board's own pixel limit), it says "at least N". The caps are 600 RGB, 500 RGBW and 400 RGBWW on
the CH32V203, and 800 / 600 / 500 on the CH32V407. Count alone cannot identify the cause. Used is min(configured, detected). Commissioning reports existing digital results/counts; it does not
start these tests. Quality is K tested addresses, noise guard mA, maximum residual permille and inferred bound
mA/channel/address. A failed replacement can retain a matching prior calibrated model.

## Dashboard Power model contract

For entity naming and availability, see [Telemetry entities](Telemetry-Entities) and [dashboards](Telemetry-Dashboards).

Analog Power model uses v1 `{v:1,src,idle_ma,ch_ma[5]}`. Digital uses **v2**, with a distinct normalization:

```json
{"v":2,"src":"calibrated","n":93,"chip":1,"bpp":3,"order":136,"vb":55000,"vl":12000,"gen":9,"q":27,"idle_ma":-12,"ip_ma":-0.129,"cp_ma":[10.000,11.000,12.000,0.000,0.000]}
```

All v2 currents are **bus input mA**. `n` is the whole model's used address count. `chip`, `bpp`, `order` are the
applied chip ID, bytes/address and resolved 3-bit-per-channel wire order; logical coefficient order is R,G,B,W/WW,CW.
`vb` and `vl` are calibration bus/LED mV, `gen` is the receiver epoch and `q` is the wire validity flags.
`idle_ma` is signed aggregate powered receiver/strip idle: count it **once**, including black/off pixels.
`ip_ma = idle_ma/n` is only an apparent per-address intercept, including receiver consumption and measurement offset;
it is not a separately measured pixel quiescent current. `cp_ma[5]` are whole-count coefficients divided by n,
incremental mA per address at full wire duty, rounded to 0.001 mA. Unused channels are known zero.

Prediction: `P_bus(W) = V_bus(V) * (idle_ma + sum(cp_ma[ch] * sum(wire_duty[ch][0:n]))) / 1000`.
Apply actual packing/order, brightness, gamma, white extraction/split, smoothing and limiter once. Geometry still
uses configured count; sum only the first n addresses. These currents already include conversion losses: efficiency=1.
A valid calibrated model overrides learned fits. Exclude the test interval from learned fits and normal averages.

`src` is `calibrated` only after a coherent 1->0->2->1 read. Otherwise it is `default`, with n=0 and zero current
placeholders: the dashboard must use its explicitly labelled nominal fallback or measured power, **not** a zero-watt
prediction from those placeholders. No-answer, restart/replacement, power-off/standby, chip/count/order/config-CRC
changes, invalidation and >5% voltage deviation drop usable coefficients until a coherent matching reread.
Pending-save flag 0x02 is usable in RAM; it is not durable. Valid 0x01 plus stale 0x04 is unusable; 0x80 means clear
pending, not a completed durable reset. Other q bits: 0x08 aggregate idle, 0x10 fewer, 0x20 at least, 0x40 reserved.
Clear dashboard fits/caches on source, availability, fingerprint or gen changes. Reject unknown versions and malformed
or truncated JSON. Bind by receiver device and entity name, preserving the existing prefix rules without device_id.
