Boards covered: [Dig2Analog-Plus-5ch](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch).

# Effects across lights: the Ultra strip (Dig2Analog-Plus-5ch)

`ultra_analog_strip` makes a virtual addressable LED strip of [Ultra mode](Ultra-Mode) lights: each light is one
pixel.

- ESPHome's addressable effects run on it unchanged: `addressable_rainbow`, `addressable_color_wipe`,
  `addressable_scan`, `addressable_twinkle`, `addressable_fireworks`, `addressable_flicker`, `addressable_lambda`, …
- A rainbow over four garden posts, or a chase over five downlights on one Dig2Analog-Plus-5ch, is a strip
  with an effect.
- The lights can be on any boards and any data lines of the controller, in any order.

Each pixel goes to its board as one command:

- The strip's brightness stays 16-bit.
- The board applies the light's own gamma, min / max power and [dim to warm](Ultra-Lights#dim-to-warm).
- Between the effect's steps the board glides, so even a slow effect moves smoothly.

```yaml
external_components:
  - source: github://intermittech/quinled-ultra-esphome@main
    components: [ultra_line, dig2analog_plus, ultra_analog_strip]
```

## Quick start: one strip over four boards

```yaml
ultra_line:
  id: ultra
  pin: GPIO16
  num_boards: 4

light:
  - platform: dig2analog_plus
    id: post_1
    name: Post 1
    internal: true          # leave out to see the posts in Home Assistant too
    board: 1
    red: 1
    green: 2
    blue: 3
  # post_2, post_3, post_4 the same on board 2, 3, 4

  - platform: ultra_analog_strip
    name: Garden posts
    lights: [post_1, post_2, post_3, post_4]   # pixel 0, 1, 2, 3
    effects:
      - addressable_rainbow:
          width: 4          # one full rainbow over the four posts
      - addressable_scan:
          move_interval: 300ms
      - addressable_twinkle:
```

Full examples: `examples/quinled-dig2analog-plus-strip.yaml` (this one),
`quinled-dig2analog-plus-strip-partition.yaml` (two data lines) and `quinled-dig2analog-plus-downlights.yaml`
(below).

| Option | Default | |
|---|---|---|
| `lights` | required | the pixels in order: `dig2analog_plus` / `ur_analog_m` lights, each once |
| `effect_glide` | `auto` | how the board moves between the effect's steps, see below |
| `gamma_correct` | 1.0 | must stay 1.0: each board applies its light's own gamma |

Everything else is a normal ESPHome light (`name`, `effects`, `default_transition_length`, `restore_mode`, …).

## Pixels on different lights

Effects draw 8-bit RGB(W) pixels. Each light takes what it can show:

| Light | Shows |
|---|---|
| RGB | the colour; a white pixel channel adds to R, G and B |
| RGBW | the colour, white on W |
| RGBCCT | the colour, white on cold / warm white in the light's own colour temperature |
| CCT | the pixel's brightness (its brightest channel) in the light's own colour temperature |
| single channel (`channel:` / `white:`) | the pixel's brightness (its brightest channel) |

- A strip of only single-channel or CCT lights is a brightness-only light in Home Assistant: any colour an effect
  draws comes out as white at that level.
- With RGB lights it is an RGB strip, or RGBW when some light has white channels.

## The strip and its lights

While the strip is on, it is a layer over its lights:

- the strip is shown;
- the lights' own state stays underneath. Changes you make to them meanwhile are kept, and their host effects
  keep advancing under the strip layer.

When the strip turns off, the lights fade back to their own state (over the strip's transition length). If another
strip over the same light is still on, that strip shows on it again. So a strip never loses what the lights were
doing; it only covers it while it is on.

## effect_glide

The board can move between an effect's steps instead of jumping:

- **`auto` (default):**
  - small steps (a rainbow moving on, a flicker) glide over the measured step interval, so the light never stops;
  - a light that jumps up (a chase arriving, a sparkle) is on at once;
  - a light that drops fades out over 50 ms;
  - a chase stays crisp with a short trail, and strobe stays hard.
- **`true`:** every step glides over the whole interval.
  - Smooth for slow colour effects.
  - For a chase, two lights crossing over dip in brightness halfway: the board fades before gamma, so two lights at
    50 % give about 29 % of one at 100 %.
- **`false`:** hard steps.

The same option exists on a single `dig2analog_plus` / `ur_analog_m` light, for ESPHome's own effects on it (`flicker`, `lambda`,
…; see [Ultra mode](Ultra-Effects#esphomes-own-effects)).

## Example: five downlights with a notification chase

Five single-channel white downlights on one board (CH1-CH5): each its own light in Home Assistant, plus a hidden
strip over the five for a chase as a notification. When it ends, the downlights go back to exactly what they were,
so there is nothing to save or restore.

```yaml
api:
  actions:
    - action: notify_chase            # Home Assistant: esphome.<device>_notify_chase, runs: 3
      variables:
        runs: int
      then:
        - script.execute:
            id: notify_chase
            runs: !lambda "return runs;"

light:
  - platform: dig2analog_plus
    id: down_1
    name: Downlight 1
    board: 1
    channel: 1
  # down_2 ... down_5 on channel 2 ... 5

  - platform: ultra_analog_strip
    id: notify_strip
    name: Downlight notification
    internal: true
    lights: [down_1, down_2, down_3, down_4, down_5]
    default_transition_length: 400ms  # the fade back to the downlights' own state
    effects:
      - addressable_lambda:
          name: Chase
          update_interval: 150ms      # one light per 150 ms: 0.75 s per run over five lights
          lambda: |-
            static int pos = 0;
            if (initial_run)
              pos = 0;
            it.all() = Color::BLACK;
            it[pos % it.size()] = Color::WHITE;
            pos++;

script:
  - id: notify_chase
    mode: restart
    parameters:
      runs: int
    then:
      - light.turn_on:
          id: notify_strip
          brightness: 100%
          effect: Chase
      - delay: !lambda "return runs * 750;"   # runs x 5 lights x 150 ms
      - light.turn_off: notify_strip          # the downlights fade back to their own state
```

- `addressable_scan` (back and forth) works as well.
- An HA `scene.create` snapshot + `scene.turn_on` would also restore the lights, but it takes two more steps and
  can clash with changes made during the notification.

## Several data lines, partition

One strip can list lights from several `ultra_line:` lines; they all run on the controller's one clock. ESPHome's
`partition` also works:

- to join strips into one;
- or to show part of a strip as its own light, reversed if needed.

Set `gamma_correct: 1.0` on the partition (the configuration check asks for it).

```yaml
  - platform: partition
    name: Facade
    gamma_correct: 1.0
    segments:
      - id: front_strip
        from: 0
        to: 2
      - id: side_strip
        from: 0
        to: 3
        reversed: true
```

A strip can't see which effect a partition runs. For hard steps (strobe) on a partition, set `effect_glide: false`
on the strips under it.

## Update rates and limits

Each changed effect pixel becomes one SET target, sent once. The next sample repairs a lost sample.
Static colours and normal transitions retain the usual command repeats. Each board gets one slot per frame,
shared by its lights, and all analog lights also share the host's pacing budget:

- Up to 20 new SET targets/s/light, including partitions, with per-light `effect_rate` (1–20).
- The [30% line budget](Ultra-Line-Options#effect-traffic-budget) scales configured rates uniformly when needed.
- Only the newest pending target is retained; queueing stretches a glide to the actual interval.
- Receiver fades interpolate between targets in 16 bit; effect colours originate as ESPHome's 8-bit pixels.
- A strip layer keeps the underlying host effect advancing. Home Assistant shows each light's own state.
- Active effects keep a Diff-Power port powered even during zero-output samples.

For example, 50 configured analog lights use at least 500ms per sample per light (2 targets/s each).
Fast chase steps can be sampled out; select timings that fit this cadence.
See [effect traffic budget](Ultra-Line-Options#effect-traffic-budget).
