Boards covered: [Dig2Analog-Plus-5ch](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch).

# Ultra: how it works

How ESPHome and the QuinLED Dig2Analog-Plus-5ch boards talk in [Ultra mode](Ultra-Mode). The full QuinLED Ultra
protocol: [quinled-ultra-protocol](https://github.com/intermittech/quinled-ultra-protocol) (the specification is in
[its wiki](https://github.com/intermittech/quinled-ultra-protocol/wiki)).

- **Frames.** Each frame is one 32-byte command slot per board, then an 8-byte header with ESPHome's µs clock at
  the moment the frame ends (protocol 0.3, wire VERSION 3: the header is a trailer).
- **Addressing.** Each board takes the first slot of what it sees and forwards the rest: the slots of the boards
  after it and the header. So the position in the chain is the address, as with the WS chips, and every board sees
  its own slot at the start of the frame and the header at the end.
- **Commands.** Each command carries a sequence number. ESPHome sends it 3 times, and boards without new
  commands get their current state repeated. Steps of an effect running in ESPHome (and pixels of a strip) are sent
  once: the next step replaces a lost one.
- **Host effects.** Analog generators run on the hub and send paced SET targets with transitions. Receivers
  interpolate in 16 bit; the next sample repairs a lost sample. Effects require the hub to keep running.
- **Resync / power-on replay.** Normal transitions restart; host effects continue on the hub and their next SET
  target brings a returning receiver back to the current output.
- **Recovery.** A board that missed a command or rebooted is back in step within one refresh cycle. In the
  host test this holds for 4 chained boards with 20 % of the slots lost.
  - The refresh repeats one command per board per frame, so a cycle takes a few seconds at rest (longer with five
    lights and strobes).
  - The clearing commands for a board's unused light indices (an empty definition and scene) are part of
    every refresh cycle for the first three cycles after its start, a resync or a change of its lights, and after that of
    every fourth cycle. A board with one light then gets its state again about every 1.2 s at rest instead of 3.6 s. The QuinLED
    Ultra sender library uses the same rule.
  - While an effect or strip streams to a board, every 16th slot is still a refresh: a board that rebooted gets its
    settings and lights back without the effect stopping. Lights that all change every frame take turns.
  - A transition longer than 32 s that a board missed the start of still ends at the same moment as on the others;
    its curve until then can differ.
- **Clock.** The boards follow ESPHome's clock to within about 0.1 ms, with ±2 % RC-oscillator error
  corrected. Receiver transitions use that clock; host effects follow the paced SET cadence.
- **Unknown values.** A board ignores what it doesn't know: a command, setting, option or light number. ESPHome sends analog effects as SETs and never sends EFFECT (0x03), STEP (0x04) or SCENE_EFFECT (0x0A).
  It only sends values the protocol defines (its host test checks
  every frame).
- **Start-up.** A board is ready about 30 ms after power-up (150 ms after a [firmware update](Ultra-Firmware-Updates), until it is confirmed)
  and remembers the protocol it used last, so it forwards and shows from the first frame. A board without one
  (a new board) locks onto Ultra after one complete frame, and forwards only once it is locked. At boot and after a
  power-supply switch-on, the hub therefore sends a preamble first: 4 frames per board plus 2, with dark (all-zero)
  slots. That is about 30 ms for 4 boards, 160 ms for 10 and 3.5 s for 50. The boards lock on the headers of these
  frames, one after the other.
  - After a [`power_supply`](Ultra-Line-Options#power-supply) switch-on it is 10 frames: the boards remember Ultra and need only one. Until a full
    preamble has reached the boards that have power (after the ESP's boot), the full preamble is sent instead.
  - With a firmware `update:` on the line, short PING frames follow (5 per board + 4, then 3 dark frames, ~55 ms
    for 10 boards): a board that just installed new firmware confirms it there.
  - A board that last ran on a WS controller drops that protocol without passing anything wrong to the next board.
  - Boards still locked to WS2805 / WS2915 when ESPHome switches the line to Ultra show dark for these frames, never
    wrong colours, until they lock.
