# Window contacts

*English · [Deutsch](DE-Startseite) · [Overview](Home)*

## Window contacts

Physical and virtual MAX! contacts expose a `binary_sensor` for their
open/closed state.


## Map an external sensor to a virtual MAX! contact

1. Create a virtual contact or choose an existing one.
2. Associate it with the target room.
3. Let the contact follow the external sensor (`set_virtual_contact_source`).

Associate an existing virtual contact at address `A00000`:

```yaml
action: cul_max.create_room_association
data:
  room_name: Office
  climate_entity_ids:
    - climate.office_thermostat
  window_addresses:
    - A00000
  bidirectional: true
```

Let the contact follow the sensor:

```yaml
action: cul_max.set_virtual_contact_source
data:
  address: A00000
  source_entity_id: binary_sensor.office_window
```

The contact now follows the sensor on its own; no automation is needed.
`create_virtual_shutter_contact` also accepts `source_entity_id` directly.
Leave `source_entity_id` empty to stop following.

- Sources: `binary_sensor` and `input_boolean`. `on`/`open` counts as open,
  `off`/`closed` as closed.
- The sensor's state is read only when the previous transmission is done, so
  a quick open/close always ends in the state the sensor has *now*.
- `unavailable`/`unknown` (e.g. a Zigbee sensor during a restart) keep the
  last state.
- Every minute and about 2 minutes after startup the contact is compared
  with the sensor; a change missed while Home Assistant or the CUL was away is
  sent then.
- The contact entity shows the followed sensor as attribute `source_entity`.

If you still want an automation (e.g. one contact for several sensors), use
`mode: queued` and send the sensor's current state, not the trigger's – with
`mode: single` a "closed" arriving while "open" is still being sent (about
1–2 s) is dropped, and the thermostat stays at its window-open temperature:

```yaml
alias: Office external window contact to MAX
mode: queued
triggers:
  - trigger: state
    entity_id: binary_sensor.office_window
conditions:
  - condition: template
    value_template: "{{ states('binary_sensor.office_window') in ['on', 'off'] }}"
actions:
  - action: cul_max.send_virtual_shutter_contact_state
    data:
      address: A00000
      is_open: "{{ is_state('binary_sensor.office_window', 'on') }}"
```

Check that the contact's pairing state is `virtual`, that the thermostat and
contact list each other as peers, and that the thermostat reacts when the
external sensor opens and closes. Virtual contact transmissions receive
priority so they do not wait behind lengthy schedule configuration queues.

A virtual contact behaves like a real MAX! window contact:

- The state is sent directly to every linked thermostat (with that
  thermostat's group ID, like FHEM's `fakeSC`) and must be acknowledged by it;
  missing ACKs are retried. The ACK carries the thermostat's new state, so the
  climate entity shows at once whether it entered or left the window-open
  temperature.
- Quick open/close sequences are delivered in order, each one acknowledged.
- A state is sent until the thermostat confirms it: unconfirmed deliveries
  are retried with growing intervals (60 s up to 50 min), also after a
  restart, so a lost telegram cannot keep a thermostat at its window-open
  temperature. A confirmed state is not repeated: in auto mode a thermostat
  treats every "closed" as "window was closed" and returns to its program,
  which would undo a temporary change.
- These re-sends are background traffic: they leave the reserve for
  interactive commands untouched and use at most 2 repeats. A thermostat that
  stops answering therefore cannot use up the send budget of all other
  devices. A real open/close always goes first and replaces a re-send that is
  still waiting.
- An ACK of the thermostat also ends a communication error shown on the
  thermostat itself.
- The service returns `confirmed: true` when all linked thermostats
  acknowledged.
- Without a linked thermostat the state is broadcast once to the central, as
  before.

Common pitfalls:

- Use `create_virtual_shutter_contact: true` only when creating a new contact;
  an existing address causes an error.
- Add existing contacts through `window_addresses`, `window_entity_ids` or
  `window_device_names`.
- `virtual_shutter_contact_address` only applies together with
  `create_virtual_shutter_contact: true`.
- Writes to physical thermostats marked `discovered` rather than `paired`
  are blocked until pairing is completed.
- For problems, check peers, pairing state, pending configuration and
  communication diagnostics on all involved devices.
