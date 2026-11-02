Boards covered: [Dig2Analog-Plus-5ch](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch).

# Commissioning

Two steps for a QuinLED [Diff-Power port](Diff-Power-Ports) with Ultra receivers and
[telemetry](Diff-Power-Telemetry), run from Home Assistant once the gear is installed:
- **Commission** checks the port, the receivers and the cable. Run it as often as you like while setting up.
- **Finalize** is for when the installation is final. It runs the [current calibration](Ultra-Current#current-calibration)
  of every board and the final checks, then stores the result.

Both are buttons on the line's device (under Configuration), with two texts and a binary sensor (under Diagnostic).
They are not on the dashboards.

| Entity (key) | |
|---|---|
| `<name> commission` (`port_commission`) | Button: run the commissioning checks. |
| `<name> finalize` (`port_finalize`) | Button: calibrate every board, run the final checks, store the result. |
| `<name> commissioning` (`port_commissioning`) | Where it is: `Not commissioned`, `Running: 3/5 answering`, `Commission passed`, `Commission failed: R3 doesn't answer`, `Commissioned 2026-10-16`, `Commissioned 2026-10-16, changed since`, `Finalize failed 2026-10-16`. |
| `<name> commissioning report` (`port_commissioning_report`) | The last run's result: the verdict, then one fact per line (see [The report](#the-report)). |
| `<name> commissioned` (`port_commissioned`) | On while the stored Finalize passed and its receivers are still the ones it saw. |

## Commission: what each step checks

| Step | Passes when | Fails with |
|---|---|---|
| 1. Board | The port detects a board (with [`detect_pin`](Diff-Power-Ports#configuration); without it this step is skipped). | `no board on the port`; `the port's power mode is Off`. |
| 2. 55 V | The port powers up and the wake is over within 10 s (the commissioning holds it powered while it runs). | `the port didn't power up`; `the port lost its board (connection lost)`. |
| 3. Answering | Every receiver in `receivers:` answers within 20 s of the power-up. The report lists each one's position, chip id (UID16) and firmware. | `R3 doesn't answer` (check the cable or power between R2 and R3); `no receiver answers` (check the RS-485 wiring). |
| 4. Cable | Under a test load, the voltage at each receiver stays where it should. Details below. | `at full load (2.25 A) R4 would get 43.1 V (78 %, needs 80 %)`; `R2 tripped or had a supply dip during the load test`. |
| 5. Result | Every step passed. | The first step that failed. |

**The load test** (step 4):
- **The load:** the line's lights are driven at a test level, every channel at once, stepping their brightness 30,
  50, 70, 85 and 100 % (about 3, 14, 37, 63 and 100 % of full power). It stops at the first step where the port
  carries 40 % of `port_limit` or more, so the port stays below its configured limit. A receiver that trips or dips
  fails the test.
- **The measurement:** each step holds until every receiver has answered once (about 2 s). The step without load is
  compared with the last step.
- **The report:** the port's current at the test load, and the resistance of each cable segment (the one before each
  receiver), in mΩ, which is the change in that segment's voltage drop divided by the change in its current. A segment whose
  current changed by less than 0.2 A shows `n/a`.
- **The extrapolation:** each receiver's drop from the sender is scaled to the port's full load (`port_limit`); the
  report names the one that would get the lowest voltage. It fails when that is less than 80 % of the sender's voltage
  (`commission_min_voltage`, default 80 %: a 20 % drop at full load is still fine).
- **Afterwards** the lights go back to their state. A port without enough load to measure passes, with "too little
  load to measure the cable" in the report.

## Finalize

1. Steps 1-3 of Commission.
2. The current calibration of every board (the line goes dark, ~1.4 s per board).
3. A full read of every receiver (every page it has), up to 90 s.
4. **It passes when** every receiver answers, none has a problem (the Status problems, `Calibration suggested`
   included), none tripped or dipped during the run, and each receiver's calibration test completed (its
   [Calibration](Telemetry-Entities#per-receiver) `OK`).
5. **It stores** on the ESP32 (kept across reboots): the date (from the ESP32's time; without a valid one, "date
   unknown"), the result, the receivers' chip ids and their firmware.

**`commissioned`** is on while the stored result passed and the same receivers answer at the same positions. A
receiver replaced or added later turns it off: the commissioning text then says `Commissioned 2026-10-16, changed
since` (the receivers' Position and UID against the report's chip ids show which).

## The report

The verdict first, then one fact per line (Home Assistant keeps the line breaks; the dashboards show them as lines),
at most 250 characters. A commission that passed:

```
Passed.
3 of 3 receivers answer: R1 9C01, R2 9C02, R3 9C03 (firmware 0.7.2).
Cable test at 0.92 A: 180, 185 and 176 mΩ per segment.
At full load (2.25 A) the furthest receiver (R3) still gets 52.6 V (96 %).
```

A failed one names the cause and what to do, followed by the facts gathered up to that point:

```
Failed: at full load (2.25 A) R3 would get 43.1 V (78 %, needs 80 %). The cable is too long or too thin.
3 of 3 receivers answer: R1 9C01, R2 9C02, R3 9C03 (firmware 0.7.2).
Cable test at 0.92 A: 180, 1450 and 2080 mΩ per segment.
```

```
Failed: R2 doesn't answer. Check the cable or power between R1 and R2.
1 of 3 receivers answer: R1 9C01 (firmware 0.7.2).
```

- **Other causes:** `the port's power mode is Off` (choose another power mode, then run it again), `no board on the
  port`, `R2 tripped or had a supply dip during the load test` (check its outputs' wiring and the supply); for
  Finalize `R2 reports Supply dips` (see its Status detail), `R2's calibration test stopped (a trip)` and `R2's
  calibration test was not taken (no output drew 20 mA)`.
- **Mixed firmware:** each receiver's version, `R1 9C01 (0.7.2), R2 9C02 (0.7.1)`.
- **Finalize that passed:** `Current calibration: OK on all 3; no problems, trips or dips.` after the receivers.
- **A long line** gets shorter forms so it fits: the segments as a range (`88 to 117 mΩ per segment`), the
  receivers without their chip ids (`All 16 receivers answer (firmware 0.7.2).`, `R1-R30 answer`), then no
  segments. The verdict and the lowest voltage always stay.

## What it doesn't do

- **No firmware updates.** The report lists each receiver's firmware; update them with the line's
  [update entity](Ultra-Firmware-Updates), then commission again.
- **Lines without telemetry** (QuinLED Dig2Analog-Plus-5ch boards or receivers operating in WS mode) have no commissioning: nothing reports
  back, so check their lights by eye.

**The whole controller:** the actions `ultra_line.commission` and `ultra_line.finalize` run every line with
telemetry when given no `id`. A template button or a Home Assistant script can call them. Lines run one after the
other, never two at once (two load tests at once could overload the sender's supply); a line waiting shows `Queued`.
- **It never runs by itself, and stops when needed.** A run stops (and says so) when:
  - the port's power mode is set to [Off](Power-Modes#off-working-on-the-strips);
  - a firmware update starts;
  - the ESP32 restarts.
