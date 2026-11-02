# Setup

Setting up a pre-flashed [QuinLED Diff-Power](Diff-Power-Ports) controller: it arrives with its pins, ports and
[telemetry](Diff-Power-Telemetry) set, and with one marked spot in its configuration for your lights. The QuinLED Setup page
(the setup card of the Home Assistant dashboards, or the standalone page) lists the receivers per port in cable order with the
outputs that draw current, lets you pick a layout per receiver (RGBCCT, RGBW, RGB, RGB + W, RGB + CCT, CCT, 2 × CCT,
2 × CCT + W, 1-5 × single) and choose names and rooms, and writes the YAML block for the marked spot: areas, devices, receivers and
lights, named as in [Names in Home Assistant](Telemetry-Dashboards#names-in-home-assistant).

1. Add the controller in Home Assistant (ESPHome integration) and open **QuinLED Setup**.
2. Run **Calibrate line** once per port ([current calibration](Ultra-Current#from-home-assistant)), so the page knows which outputs
   draw current; without it you pick the layout yourself.
3. Pick layouts, name the lights, choose rooms, then press **Copy configuration**.
4. In the ESPHome Device Builder replace everything between the two `QuinLED Setup` comment lines with the block, then press **Install**.
   The example with the marked spot:
   [quinled-diff-power-ultra-sender-preflashed.yaml](https://github.com/intermittech/quinled-ultra-esphome/blob/main/examples/quinled-diff-power-ultra-sender-preflashed.yaml).
5. After a hardware change the page lists what changed (a receiver added, replaced, moved; the outputs in use); copy the new
   block and install again.

The page reads each port's **Setup info** text ([Telemetry entities](Telemetry-Entities#per-port)). The block is a
`packages:` entry; it extends the controller's lines (`id: !extend line1`) with `num_boards` and the receivers, and adds the
devices, areas and lights. Commission the ports afterwards ([Commissioning](Commissioning)).
