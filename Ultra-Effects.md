Boards covered: [Dig2Analog-Plus-5ch](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch).

# Ultra effects

The effects of a [QuinLED Dig2Analog-Plus-5ch](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch)
light in [Ultra mode](Ultra-Mode): the `ultra_*` effects and ESPHome's own effects run on the hub.

## Host effect generators

All analog effects run on the ESPHome hub and have no palettes. The hub sends SET targets with transitions; the receiver
interpolates them in 16 bit. Effects need the hub running; a receiver can store a fixed
[power-on or signal-loss level](Ultra-Lights#power-on-levels), but cannot generate analog effects on its own.

| Effect | Options (defaults) | Generator |
|---|---|---|
| `ultra_pulse` | `transition_length` (1s, or `on_length` / `off_length`), `update_interval` (1s), `min_brightness` (0%), `max_brightness` (100%) | ESPHome pulse, min/max targets and on/off transitions |
| `ultra_strobe` | `colors:` 2-8 steps, `duration` ≤ 65s, `transition_length` | ESPHome strobe, preserving step endpoints |
| `ultra_flicker` | `alpha` (95%), `intensity` (1.5%), `update_interval` (16ms) | ESPHome flicker, paced before generation and output |
| `ultra_random` | `transition_length` (7.5s), `update_interval` (10s) | ESPHome random colour/brightness targets |
| `ultra_candle` | `intensity` (40%), `speed` (100%) | Random downward dips, exponentially filtered by speed |
| `ultra_breathe` | `period` (4s), `min_brightness` (0%), `max_brightness` (100%) | Sine between min/max brightness |
| `ultra_color_loop` | `period` (30s), `saturation` (100%) | HSV hue wheel; saturation preserved, white channels off |
| `ultra_sunrise` | `duration` (15min, up to 4.6h) | Brightness/colour-temperature ramp; finishes with effect None |
| `ultra_sunset` | `duration` (15min) | Reverse ramp; finishes off |

Slow component effects look ahead one sample interval and send full-interval fades; candle interpolates over one
sample interval. Receiver interpolation fills the gaps between samples. Flicker and candle timing follows
the bus cadence, so short sampled changes can be lost. Native pulse, random and strobe retain their configured
endpoint timing. Brightness and colour still apply to the light, and normal
light transitions use SET with the usual smooth/via-off behaviour.

Sampled effects default to **20 SETs/s per light**, with a hard cap of 20. Set `effect_rate: 1` through
`effect_rate: 20` on `ultra_line:` as the default, or on an individual analog light to override it.
The hub scales all configured lights' requested rates uniformly to fit the
[30% line budget](Ultra-Line-Options#effect-traffic-budget), preserving their rate proportions.
Only the newest pending target is kept. Samples are sent once without refresh; the next sample repairs loss.
Sampled fades span the actual sample interval, including scheduler delays.

## ESPHome's own effects

ESPHome's own effects (`pulse`, `strobe`, `flicker`, `random`, `lambda`, …) run in ESPHome as usual (the
[FAQ](FAQ#do-my-esphome-random-effects-work-in-ultra-mode) compares them):

- **Transitions** (pulse, random) go to the board as fades.
- **Instant steps** (flicker, a lambda) are streamed: each step goes out once (the next replaces a lost one), and the
  board glides to it.

`effect_glide` on the light sets how the board glides:

| `effect_glide` | Small steps | Jumps |
|---|---|---|
| `auto` (default) | glide over the measured step interval: the light never stops | up: at once; down: fade over 50 ms. Strobe stays hard |
| `true` | glide over the interval | glide over the interval |
| `false` | hard | hard |

## Effects across several lights

To run an effect over many lights (a rainbow over garden posts, a chase over five downlights), make them pixels of a
virtual addressable strip: see [Effects across lights: the Ultra strip](Ultra-Strip).
