# Common workflows

*English · [Deutsch](DE-Startseite) · [Overview](Home)*

## Common Workflows

### Create a MAX! room

Use `cul_max.create_room_association` to assign a shared MAX! group ID and
write direct link partners between thermostats and shutter contacts. This lets
the devices keep cooperating even when Home Assistant is temporarily down.

### Use a Zigbee or Matter contact as MAX! window contact

1. Create a virtual MAX! shutter contact with
   `cul_max.create_virtual_shutter_contact`.
2. Associate it with the room using `cul_max.create_room_association` or
   `cul_max.associate_devices`.
3. Let the contact follow the external sensor:

   ```yaml
   action: cul_max.set_virtual_contact_source
   data:
     address: A00000
     source_entity_id: binary_sensor.office_window
   ```

   Every open/close then goes to the linked thermostats on its own – no
   automation needed. Quick open/close sequences always end in the state the
   sensor has now, and changes missed while Home Assistant or the CUL was away
   are caught up. `cul_max.send_virtual_shutter_contact_state` still works for
   contacts without a sensor (e.g. driven by a template or several sensors).

### Regulate on a room thermometer

A radiator thermostat measures right next to the hot radiator. It can instead
regulate on any temperature sensor in Home Assistant (Zigbee, Matter, …): in
the week program card tap *Regelung nach* → *ändern*, pick the sensor and press
*Übernehmen* – or call `cul_max.set_external_temperature_sensor`. The
integration then acts as a wall thermostat for that room. Details in the
[extended guide](Home).

### Boost duration per thermostat

Each thermostat has a *Boost duration* (0, 5, 10, 15, 20, 25, 30 or
60 minutes) and a *Boost valve position* (0–100 %) on its device page, e.g.
15 minutes for a large living room and 5 for a small bedroom. A wall
thermostat counts down its own boost duration: set the same value there as on
the radiator thermostats of the room. Decalcification
time and valve limits are set with `cul_max.set_valve_config`. The thermostat
cannot report these values, so they show as unknown until set here; the first
write sends the factory settings for the rest. Details in the
[extended guide](Home).

### A bit warmer for now

In the week program card, `−`/`+` changes the temperature until the next
switching point; afterwards the thermostat follows its program again.
*Zurück zum Plan* undoes it at once.

### Use a scheduler or timer

Schedulers that can only switch presets can use the presets `eco` and
`comfort` (manual at the thermostat's own eco/comfort temperature) and `none`
(back to the week program).

### Lower the heating while you are away

Add the bundled `custom:cul-max-vacation-card` to a dashboard, enter the
return date and time, temperature and preheat and press "Urlaub starten"
(start vacation). The same settings exist as entities on the CUL device
("Vacation mode" switch and friends). Every thermostat
confirms the command and returns to its week program at the return time by
itself; switching it off ends the vacation early. For automations use
`cul_max.start_vacation` / `cul_max.end_vacation`.

Only one room is unused for a while? Tap the airplane in its week program card
and enter return and temperature
([room vacation](Vacation-Mode#room-vacation)).

### Switch the heating off for the summer

When the heating season is over, open *Sommermodus …* at the bottom of the
vacation card (or switch on `switch.…_sommermodus` on the `MAX! CUL` device).
All thermostats go to **Off** (valve closed) or **On** (valve fully open – it
relieves the valve pin, only sensible with the boiler switched off) and stay
there until you end summer mode. Choose the variant in the card or with the
select `Sommermodus Ventil`.

- Ending it puts every thermostat back into its state from before (usually
  its week program); a thermostat you changed by hand during the summer stays
  as it is.
- The thermostats keep their weekly decalcification run.
- The week profile card says *Sommermodus – Wochenprogramm pausiert* instead
  of just "off", so nobody wonders why the program does not run (a vacation
  shows *Urlaub bis …* the same way).
- Room thermometers send nothing to the thermostats meanwhile, and a vacation
  cannot be started (nothing to lower anyway).
- Thermostats that are out of reach get the command again, also after a
  restart.

For automations: `cul_max.start_summer` (optional `valve: closed|open`) and
`cul_max.end_summer`.

### Use the Eco push button in automations

Each paired MAX! push button (Eco Taster) gets an event entity, e.g.
`event.eco_taster_flur_taste`, with the event types `auto` and `eco`. Every
press updates it once – also when the button repeats its telegram because an
ACK got lost. Its battery shows up as the usual battery sensor.

```yaml
triggers:
  - trigger: state
    entity_id: event.eco_taster_flur_taste
    attribute: event_type
    to: eco
actions:
  - action: cul_max.start_vacation
```

For a state trigger on the same button twice in a row, trigger on the entity
without `to:` and check `trigger.to_state.attributes.event_type`. Every press
is also fired as the HA event `cul_max_push_button` with `address`, `name`,
`button` (`auto`/`eco`) and `battery_low`.

A button that is also linked to thermostats keeps switching them by radio on
its own; Home Assistant only gets told about the press.

### Back up the MAX! topology

Use `cul_max.export_topology` after pairing and room setup. Keep the JSON file
somewhere safe. It contains known devices, groups, link partners, week profiles
and virtual contacts.

Use `cul_max.import_topology` to restore that structure later.
