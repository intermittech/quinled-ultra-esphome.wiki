Boards covered: [Dig2Analog-Plus-5ch](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch), [Diff-Power-UR-Analog-M](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Analog-M), [Diff-Power-UR-Digital-M](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Diff-Power-UR-Digital-M).

# Ultra firmware updates

One action per port: **Update all receivers on this port**. The ESP32 reads the channel's signed release, works out
which image every board on the port needs, and sends each image once to the whole port. Every board takes only the
image made for exactly its hardware, so different boards on one port update in the same job. It works on a normal
[Ultra line](Ultra-Mode); a [digital port](Diff-Power-UR-Digital-M-Port) carries no updates over its pixel line.

```yaml
http_request:                     # ESPHome's: HTTPS with the certificate bundle, follows GitHub's redirects
  buffer_size_rx: 2048            # GitHub's answer has about 0.9 KB of headers; the default 512 can't hold them
  timeout: 30s

update:
  - platform: ultra_line
    id: board_fw
    ultra_line_id: ultra
    name: Board firmware
    channel: stable               # stable (default), beta or alpha
    status:                       # optional: what the update does now
      name: Board firmware status
    report:                       # optional: the last job's result per board (kept across restarts)
      name: Board firmware report
    channel_select:               # optional: switch the channel from Home Assistant (stored on the ESP32)
      name: Board firmware channel

button:                           # optional: Install from ESPHome's web page (see "Install from the web page")
  - platform: template
    name: Install board firmware
    on_press:
      - update.perform: board_fw
```

One update entity per line. No signed firmware images are published yet (0.7.2 is a source release), so the default keys have nothing to check: the configuration check warns, and the status says "no signing keys
in this build". For test builds use `public_keys: test` with your own `source` (see [Options](#options)).

## Installing

**The plan.** Before anything is sent, Home Assistant shows the plan in the update card's release notes and in the
report: which board gets which version, which ones are already current, and why a board gets nothing (for example
"needs bootloader 4" or "no image for its PCB revision"). The boards are numbered by their position on the line,
as in the YAML: B1 is the first (`board: 1`).

**Which boards it knows.** QuinLED Diff-Power Ultra Receivers report their own hardware identity over the
[return channel](Diff-Power-Telemetry#identity-and-descriptors). The ESP32 keeps the identity each one last
reported on its flash. A board that can't report it (a QuinLED Dig2Analog-Plus-5ch, or a board behind one) needs
an `inventory:` entry with its boot identity, one of two ways:

```yaml
    inventory:
      - board: 1                  # its position on the line (1 = the first)
        boot_identity: dig2analog_plus_5ch_rev04_bl4   # a shipped bootloader, by name: no file
      - board: 3
        boot_info: boards/d2a-0042.bin                 # or the identity file of any other bootloader
```

`boot_identity` names one exact bootloader: the board, its PCB revision and the bootloader version
(`dig2analog_plus_5ch_rev04_bl4`). The component carries the identity of every bootloader that has shipped, and a
new bootloader is a new name, never a changed one. Check the bootloader version your boards were programmed with
before you pick a name; a name that is not in the list is refused. For a board with any other bootloader,
`tools/export_boot_info.py` in the
[firmware repository](https://github.com/intermittech/quinled-ultra-firmware#boot-identity-file) writes the file from
the board's factory image (one file serves every board programmed with that image). Each item takes exactly one of
the two.

Until every such board has its entry, the port's update stays blocked (the configuration check warns and names the
positions).

**When Install refuses.** The plan blocks the whole port, and the status names every board that blocks it:

| Status (examples) | Meaning |
|---|---|
| `blocked: B1, B3 not answering: check power and cable` | a known receiver doesn't answer: something is wrong (power, cable, a board left in its bootloader). Fix it, or use its [Recover firmware](#a-receiver-that-doesnt-answer) button |
| `blocked: B2 no trusted target` | a board's identity is missing (not reported yet, or no `inventory:` entry) |
| `blocked: more than 8 boards on the port` | more boards than the [port type](#boards-per-port) chains |
| `not installed: its Diff-Power port's power mode is Off` | the port is switched [Off](Power-Modes); nothing is sent |

**Install** runs one job for the port:

1. the line's supply stays on and the line's normal frames pause (light commands wait);
2. each image is downloaded when its turn comes and checked against the signed release;
3. one MCU family after the other, every image is sent **three times in full**, so a board that misses a piece gets
   it in the next pass. Each board applies only the image for its own exact target, and every board passes the
   update on to the boards behind it. The closing frame goes out three times, so one lost frame doesn't leave a
   board waiting;
4. the receivers restart on the new firmware, the job confirms the new firmware to each of them (six times, one
   lost frame never leaves it unconfirmed), they report their identity again, and the job checks the installed
   version on each of them;
5. the line is quiet for 2.1 s, then gets its normal frames back, and the report shows the result per board.

A job takes up to about a minute per MCU family. Reliability comes first: the job never shortens a board's flash
deadlines. While it sends, the status counts `updating image 1 of 1: pass 2 of 3, 40 %, about 20 s left`.

### Install from the web page

Home Assistant's update entity has Install. ESPHome's own web page (`web_server:` with `version: 3`) shows no Install button for this entity, so add the template button from the YAML above
(`update.perform: board_fw` is the same action as Install; it works whatever the entity's state says). It needs no
file and no command line. Without the button, one line does the same (`curl.exe` in Windows PowerShell; the web
server finds an entity by its **name**, `+` is a space, and needs the empty body's length):

```
curl.exe -X POST -H "Content-Length: 0" http://<address>/update/Board+firmware/install
```

| Result | Meaning |
|---|---|
| verified | the board reported the new version after the job |
| current | it had this version; nothing was sent for it |
| skipped | no image fits it, or it runs a newer version (the reason is shown) |
| sent, unverified | sent, but the board can't report back (no return channel) |
| not answering | a receiver that should answer didn't |
| recovery sent | a [recovery](#a-receiver-that-doesnt-answer) was sent, but the board wasn't found again |
| failed | the board reported something else, or the job was aborted |

A board on the release's version is current and one on a newer version is skipped: there is no option to send an
equal or older version.

### Boards per port

A QuinLED Diff-Power port takes up to **8** receivers, a Dig2Analog-Plus-5ch data pin up to **50** boards. The line's
`port_type:` on the `ultra_line:` hub says which (`diff_power` or `d2a_pin`). If it is not given, it is `diff_power` for a
line with telemetry, a Diff-Power `port:`, a `digital:` port or a Diff-Power Ultra Receiver light, and `d2a_pin` otherwise.
The job runs at the line's speed; on a Dig2Analog-Plus-5ch pin that follows its board count (1–20 boards 800, 21–34
600, 35–50 200 kbit/s; see [Ultra line options](Ultra-Line-Options#long-chains)). A job on a pin that runs faster
than its speed table allows is refused.

### Signal loss

After a job the line is quiet for 2.1 s. With an update entity and a [`signal_loss:`](Ultra-Board-Settings#signal-loss)
other than `hold`, `signal_loss_timeout` must be at least **2.1 s**, or every light of the line would switch off after
an update; the configuration check refuses a shorter one.

## A receiver that doesn't answer

With an update entity on the line, every receiver of its [telemetry](Diff-Power-Telemetry) gets a **Recover
firmware** button (on the receiver's device, or "`<port>` R1 recover firmware" without one). It sends that one
receiver its release image **blind**, from the identity it last reported: for a board that no longer answers, for
example one left in its bootloader by an interrupted update. The status shows "recovering B2". The report says
verified when the board is found again with the image, else "recovery sent". Another silent board doesn't block a
recovery; the boards of other images are not part of it.

The button refuses a board that doesn't need it:

| Reason shown | |
|---|---|
| `answers: nothing to recover (Install updates it)` | it answers: use Install |
| `runs this release or a newer one: nothing to recover` | its last known version is already the release's |
| `has no return path: only a known receiver can be recovered` | a board without a return channel (a Dig2Analog-Plus-5ch) |

## What the boards blink

The boards show their update answers on their status LED only, never on the outputs. For the indications, see the
firmware wiki's [Updating over the data line](https://github.com/intermittech/quinled-ultra-firmware/wiki/Updating-Over-The-Data-Line).
Only a fresh identity report counts as verified, never a blink.

## Options

| Option | Default | |
|---|---|---|
| `channel` | stable | stable, beta or alpha; `channel_select:` overrides it from Home Assistant |
| `source` | `intermittech/quinled-ultra-firmware` | `OWNER/REPO` on GitHub (its `channels` branch), or an http(s) URL of a manifest, `{channel}` is replaced (a LAN mirror, your own builds) |
| `public_keys` | production | `test`: the firmware repo's test keys, for test builds |
| `verify_signature` | true | false only with your own `source` |
| `inventory` | none | the boards that can't report their identity: `board` and one of `boot_identity` (a shipped bootloader) or `boot_info` (a file); optional `uid` (24 hex digits; needed with `return_channel: true`), `return_channel` (false), `blackout` (up to 60 s) and the flash layout (`metadata_base`, `metadata_bytes`, `bootloader_bytes`: all three or none; none: the signed manifest's) |
| `status` / `report` / `channel_select` | omitted | the optional entities above |
| `update_interval` | 6h | how often to look for a new release (it never installs by itself) |

## Manifest fields

Each channel's manifest is a JSON file with `name`, `channel`, `version`, `release_url`, `summary`, `images` and
`layouts`. Each image has:

| Field | |
|---|---|
| `target` | the exact 16-byte target, 32 hex digits |
| `rev_min`, `rev_max` | the PCB revisions it fits |
| `min_bootloader` | the oldest bootloader it needs |
| `size`, `sha256` | the complete image's size and SHA-256 |
| `descriptor` | the image's 64-byte descriptor, signed with the manifest |
| `url` | where to download it |
| `version` | optional: its own version, else the manifest's |

`layouts` give the flash layout and entry blackout per exact target (`metadata_base`, `metadata_bytes`,
`bootloader_bytes`, `blackout_ms`, optional `gap_us`) for boards the `inventory:` doesn't describe. Two images that
match one board block it ("two different images match").

## Actions

- `update.perform: board_fw` runs the job ("update all receivers on this port").
- `update.check: board_fw` looks for a release now.
- `ultra_line.abort_update: board_fw` stops the job. Boards that had started erasing wait in their bootloader
  for the next job (or their Recover firmware button).

## Signatures

Each channel's manifest is signed (ECDSA P-256, the signature at the manifest's URL + `.sig`) and holds every image's
SHA-256 and descriptor. The public keys are compiled into the component: a release key for all channels and a CI key
that can only sign beta and alpha. Only the ESP32 checks signatures; the boards check the image's CRC, their hardware
and the version themselves. Your own `source` can skip the check (`verify_signature: false`).
