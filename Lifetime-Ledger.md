Boards covered: [Diff-Power-UR-Analog-M](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Analog-M), [Diff-Power-UR-Digital-M](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M).

# Lifetime ledger

With [Diff-Power telemetry](Diff-Power-Telemetry) (the [QuinLED Ultra
protocol](https://github.com/intermittech/quinled-ultra-protocol/wiki)'s lifetime sync), the ESP32 keeps every QuinLED
Diff-Power Ultra receiver's lifetime counts (powered and lit hours, power-ups, trips, supply dips, energy to the mWh) by its chip
id, and counts them itself. A receiver stores its counts on its own flash only now and then, and loses the rest at a power
cut (after a short wake of a port in standby, all of them). The ledger keeps them.
- **Counted by the hub**, to the ms, so short wakes add up: powered time from the port's power-on to its cut (a
  [Diff-Power port](Diff-Power-Ports); else from the board's uptime), lit time from the receiver's own lights, one power-up per wake, energy
  from the board's own readings (and, when it was read while dark, its last power up to a cut). The board's rounded
  counts are never copied into these, and a power-up is new only when the board's uptime shows one. Energy stays a
  little below the true value (at most about 1 mWh a cut), never above it.
- **The board's own counts** are used only for what the hub didn't see, and only at first contact (the hub starts from them) and
  at the start of each of the board's sessions. Where the board is ahead by more than one unit (0.1 h, 1 Wh), the hub
  adds what lies beyond that unit and keeps its own remainder. Power-ups: the hub counts this power-up first, then takes
  the board's count if it is higher. Trips and supply dips (only the board sees them): the highest it has shown. So
  the ledger never runs ahead of the true value; after time the hub didn't see (another controller) it may stay a
  little below it.
- **Given back:** after a receiver's power-up (and once a day on a long run) the hub reads its counts and, where the
  ledger is ahead, gives them back in one poll. The receiver takes at most one step per power-up (for example 30 days of
  powered hours), so a board whose flash was erased is whole again after a few power-ups (the log says so once).
  If the receiver refuses twice (another board at that position, its record written meanwhile), the log says it needs
  attention, and its entities keep showing the ledger.
- **Shown:** Lit hours, Power-ups, Trips and Supply dips are the ledger's counts, also while the receiver holds its
  record (its Status detail says so).
- **Before a planned power-off** of a Diff-Power port the hub reads them once more (and gives them back if it hasn't done so
  during this power-up), then sends the notice; nothing is polled from the notice to the cut.
- **Stored** on the ESP32: at most every 15 min while the counts change, and at a reboot or an update (not at each
  planned power-off: at most 96 writes a day, however often the ports wake). Two copies are written in turn: a new one is written
  completely before it counts, so a cut or a failed write keeps the other. Only the boards and positions in use are
  stored (~2.5 KB for 20 receivers on 8 ports, ~6 KB for 50 on 16; the room in RAM stays as reserved). A board not
  seen for 90 days that no position holds is dropped. The positions, the ports' and the lights' energies are kept under the line's (or light's) `id`, not its
  pin: a line moved to another pin, renamed or put on another device keeps them.

## Replacing a board or controller

Each receiver's entities, Energy included, belong to its position (`Port 4 ·
Receiver 2`), not to the board.
- **A receiver replaced** at the same position: nothing to do. Its Energy goes on from where it was (never down, and
  never the new board's own lifetime added); the log says `New board at Port 4 · Receiver 2 (UID …)`. The new board
  gets its own ledger entry (its own counts), the old one is kept for 90 days. The update entity updates it like any
  other.
- **A receiver moved** to another position or port of the same ESP32: its counts go with it. Each position goes on from
  its own Energy with whatever board is there (a position that never had a board starts at the board's energy).
- **A board from another controller:** at first contact the hub takes the board's own lifetime counts.
- **The controller replaced** (a new ESP32, the same YAML, so the same entities in Home Assistant): its empty ledger
  takes each board's own lifetime counts. Without replaced boards that is what the old one showed, less at most the Wh
  fraction a board hadn't stored. There is nothing to fix (Home Assistant takes a drop under 10 % as a dip and gives it back as
  the value rises). Where the old controller had continued a replaced board, that position's Energy jumps to the
  board's own lifetime: Home Assistant counts a rise as used energy, and a drop of 10 % or more as a new meter cycle (it
  counts the new value from 0). Correct that once: Developer tools → Statistics → the receiver's Energy → adjust the
  sum at the hour of the swap.
- **After a restart or a crash** of the ESP32 its ledger is the last stored one (after a crash up to 15 min old), never
  mixed with the boards' counts: a board that kept its power goes on from where it was last counted (by its own uptime
  and energy count), the others by the rules above at their next power-up, and nothing is counted twice. Only if a
  board was also replaced while the ESP32 was down does that position's Energy step back by what was shown since that
  store (a dip under 10 %: given back).
