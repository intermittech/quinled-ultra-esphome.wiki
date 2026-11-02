# Telemetry dashboards

[Diff-Power telemetry](Diff-Power-Telemetry) in Home Assistant: the energy dashboard, names that stay unique with
several controllers, and dashboards from stock cards (the [entities](Telemetry-Entities) they use).

## Energy dashboard

Settings → Dashboards → Energy:
1. Under **Individual devices**, add each receiver's **Energy** (measured).
2. For a receiver with several lights, add its lights' **Estimated energy** too, each with that receiver's Energy as its
   **Upstream device**: Home Assistant then shows them under the receiver and never counts them twice.

## Names in Home Assistant

With several controllers in one house: Home Assistant names entities after their device
and puts the area in front (`light.living_room_living_cove`). Name things so they stay unique and short:

| | In ESPHome | The device in Home Assistant |
|---|---|---|
| The controller | `friendly_name: Sender 1`: short, unique in the house | Sender 1 (its totals) |
| A port | a device "Sender 1 · Port 4": `device_id` under `telemetry:` and on its [`diffpower` port](Diff-Power-Ports) | Sender 1 · Port 4 (`sensor.sender_1_port_4_load`) |
| A receiver with one light | a device named after the light ("Living cove") with its `area_id`; the light `name: None` (it takes the device's name) | Living cove |
| A receiver with 2-5 lights | a device "Sender 1 · Port 4 · Receiver 2", no area | Sender 1 · Port 4 · Receiver 2 |
| A light of such a receiver | its own device ("Bookshelf 1") in its room, `name: None` | Bookshelf 1 |

No room inside device names ("Counter" in the Kitchen, not "Kitchen counter"). `esphome: project: name:
quinled.<board>` shows manufacturer "quinled" and the board as model. The example
[quinled-diff-power-ultra-sender.yaml](https://github.com/intermittech/quinled-ultra-esphome/blob/main/examples/quinled-diff-power-ultra-sender.yaml)
is laid out this way. An entity's id in Home Assistant comes from the ESP32, its sub-device and its key: moving an
entity to another `device_id`, or a new default name, makes a new entity (its history stays with the old one).

## Dashboards

Stock cards. Home Assistant names the entities after their devices, e.g.
`sensor.port_4_receiver_2_status`, and the hub's after its name, e.g. `sensor.diff_power_hub_port_4_load`: check yours
under Settings → Devices. First the template sensor for the status chip, in `configuration.yaml`:

```yaml
template:
  - sensor:
      # "All OK" / "3 need attention": the receivers' problems, and the ports over their load
      - name: Lighting status
        icon: mdi:lightbulb-group
        state: >
          {% set rx = states.binary_sensor
               | selectattr('entity_id', 'search', '_problem$')
               | selectattr('state', 'eq', 'on')
               | map(attribute='entity_id')
               | reject('is_device_attr', 'via_device_id', none)
               | list | count %}
          {% set ports = states.sensor
               | selectattr('entity_id', 'search', '_port_.*_status$')
               | selectattr('state', 'search', '% load$')
               | map(attribute='entity_id')
               | map('replace', 'sensor.', 'binary_sensor.')
               | map('replace', '_status', '_problem')
               | select('is_state', 'on')
               | list | count %}
          {% set n = rx + ports %}
          {{ 'All OK' if n == 0 else n ~ ' need attention' }}
```

### Rooms

Everyday: the lights by room, one status chip.

```yaml
views:
  - title: Rooms
    path: rooms
    badges:
      - type: entity
        entity: sensor.lighting_status
        tap_action:
          action: navigate
          navigation_path: /lovelace/health
    cards:                                   # one area card per room: its lights, no telemetry
      - type: area
        area: living_room
        display_type: compact
      - type: area
        area: hallway
        display_type: compact
```

### System health

By port: what needs attention first, the load per port, the ports, a port's receivers; never the lights.

```yaml
  - title: System health
    path: health
    cards:
      - type: markdown                       # only what needs attention, each with its plain line
        title: Needs attention
        content: >
          {% set ns = namespace(n=0) %}
          {% for s in states.binary_sensor
               if s.entity_id.endswith('_problem') and s.state == 'on' %}
          {% set base = s.entity_id[:-8] | replace('binary_sensor.', 'sensor.') %}
          {% if device_attr(s.entity_id, 'via_device_id') %}
          {% set ns.n = ns.n + 1 %}
          **{{ device_attr(s.entity_id, 'name_by_user') or device_attr(s.entity_id, 'name') }}** ·
          {{ states(base ~ '_status') }}: {{ states(base ~ '_status_detail') }}
          {% elif states(base ~ '_status').endswith('% load') %}
          {% set ns.n = ns.n + 1 %}
          **{{ state_attr(s.entity_id, 'friendly_name')[:-8] }}** · {{ states(base ~ '_status') }}:
          {{ states(base ~ '_status_detail') }}
          {% endif %}
          {% endfor %}
          {% if ns.n == 0 %}All OK.{% endif %}
      - type: grid                           # load per port: against the port limit, 80 % orange, 90 % red (load_warning / load_problem)
        title: Load per port
        columns: 4
        square: false
        cards:
          - type: gauge
            entity: sensor.diff_power_hub_port_1_load
            name: Port 1
            min: 0
            max: 110
            needle: true
            severity:
              green: 0
              yellow: 80
              red: 90
          # ... one per port
      - type: entities                       # the ports: current, power, cable loss, answering, status
        title: Ports
        entities:
          - type: section
            label: Port 4
          - sensor.diff_power_hub_port_4_current
          - sensor.diff_power_hub_port_4_power
          - sensor.diff_power_hub_port_4_cable_loss
          - sensor.diff_power_hub_port_4_receivers
          - entity: sensor.diff_power_hub_port_4_status
            secondary_info: last-changed
          # ... the other ports
      - type: entities                       # a port's receivers (never their lights): Status and Power
        title: Port 4 · receivers
        entities:
          - entity: sensor.port_4_receiver_1_status
            secondary_info: last-changed
          - sensor.port_4_receiver_1_power
          - entity: sensor.port_4_receiver_2_status
            secondary_info: last-changed
          - sensor.port_4_receiver_2_power
```

The mockup's horizontal bars per port need a custom card (e.g. `bar-card` from HACS, on the `... load` sensors with a
100 % mark); the stock gauges show the same. The voltage along a port's chain: enable its receivers' **Voltage drop**
and list them in an entities card. A receiver's own page (tap its device) shows its diagnostics.
