# Services and examples

*English · [Deutsch](DE-Startseite) · [Overview](Home)*

## Services

All services have descriptions and selectors in *Developer tools > Actions*.
Most people only need the cards; the services are for automations and repairs.

| Area | Services |
| --- | --- |
| Pairing and devices | `start_pairing`, `set_device_name`, `cleanup_superseded_devices` |
| Temperature | `set_desired_temperature` (auto/manual/boost/until), `set_temperature_config` (comfort, eco, window open), `set_valve_config` (boost duration and valve, decalcification, valve limits) |
| Week program | `set_week_profile`, `set_week_profile_days` |
| Rooms and links | `create_room_association`, `delete_room_association`, `rebuild_room_association`, `associate_devices`, `deassociate_devices`, `set_group_id`, `remove_group_id`, `add_link_partner`, `remove_link_partner` |
| Room sensor | `set_external_temperature_sensor` |
| Virtual window contacts | `create_virtual_shutter_contact`, `set_virtual_contact_source`, `send_virtual_shutter_contact_state`, `delete_virtual_device` |
| Vacation and summer | `start_vacation`, `end_vacation`, `start_room_vacation`, `end_room_vacation`, `start_summer`, `end_summer` |
| Maintenance | `sync_time`, `wake_thermostats`, `export_topology`, `import_topology` |

All services live in the `cul_max` domain (e.g. `cul_max.start_vacation`).


## Services

Services are available in Home Assistant. See [services.yaml](https://github.com/thnow/MAX-via-Cul/blob/main/custom_components/cul_max/services.yaml)
for their complete field definitions. Many operational services return a
response directly in Developer Tools, including topology import, room
association, time synchronisation and cleanup dry runs.

| Purpose | Services in the `cul_max` domain |
| --- | --- |
| Pairing and naming | `start_pairing`, `set_device_name` |
| Temperature and schedules | `set_temperature_config`, `set_valve_config`, `set_desired_temperature`, `set_week_profile`, `set_week_profile_days` |
| Vacation | `start_vacation`, `end_vacation`, `start_room_vacation`, `end_room_vacation` |
| Time and wake-up | `sync_time`, `wake_thermostats` |
| Device associations | `set_group_id`, `remove_group_id`, `add_link_partner`, `remove_link_partner`, `associate_devices`, `deassociate_devices` |
| Virtual contacts | `create_virtual_shutter_contact`, `set_virtual_contact_source`, `delete_virtual_device`, `send_virtual_shutter_contact_state` |
| Rooms | `create_room_association`, `delete_room_association`, `rebuild_room_association` |
| Backup and cleanup | `export_topology`, `import_topology`, `cleanup_superseded_devices` |

For everyday room setup, use the room services. The lower-level group and
link services are useful for migration, repairs and debugging.

`set_desired_temperature` supports explicit MAX! modes such as `auto`,
`manual`, `boost` and temporary settings ending at an `until` time. This is
useful when investigating the difference between a weekly schedule and a
temporary override.

`wake_thermostats` is intended for occasional manual use. Frequent wake-up
commands increase battery consumption and radio traffic.


## Start pairing from a phone

Easiest with the [pairing card](Dashboard-Cards#pairing-card) or the "Pairing" switch on the
CUL device page (also usable as a dashboard tile). For automations or a
button of your own:

```yaml
type: button
name: MAX Pairing
icon: mdi:link-variant-plus
tap_action:
  action: perform-action
  perform_action: cul_max.start_pairing
  data:
    duration: 60
```


## Check and synchronise device clocks

Weekly schedules run on the devices. An incorrect device clock can make a
correct schedule appear shifted. Check `Last Time Sync` and
`last_reported_time` before changing the schedule.

Synchronise one thermostat:

```yaml
action: cul_max.sync_time
data:
  entity_id: climate.bedroom_thermostat
```

Synchronise all paired radiator and wall thermostats:

```yaml
action: cul_max.sync_time
data: {}
```

The integration already attempts time synchronisation after pairing. It also
assigns climate devices to 12 hourly time slots for periodic background clock
updates. An explicit sync is still useful after migration or when schedule
behaviour looks wrong.


## Configure comfort, eco and window-open settings

These are actual device configuration values, also known in FHEM and
Homegear as `comfortTemperature`, `ecoTemperature`, `windowOpenTemperature`
and `windowOpenDuration`.

```yaml
action: cul_max.set_temperature_config
data:
  entity_id: climate.bathroom_thermostat
  comfort_temperature: 21.0
  eco_temperature: 17.0
  window_open_temperature: 12.0
  window_open_duration: 15
```

### Unknown values

A MAX! thermostat cannot report its settings, and the telegram
(ConfigTemperatures) always carries all seven values: comfort, eco,
window-open temperature and duration, temperature offset, minimum and maximum
temperature. So changing one value also writes the others.

- Values this integration has not written yet show as *unknown*, e.g. after
  pairing. Nothing is ever sent as a guess.
- A change on the device page waits while other values are unknown; a notice
  under *Settings > System > Repairs* lists them. **Fix** in that notice sends
  the change with the factory settings for the unknown values (after a
  confirmation that lists them) – fine for devices that still run the factory
  settings. Or set them yourself; then the change goes out and the notice
  disappears. *Discard draft* drops the change.
- The service refuses a call that leaves unknown values out and names them:
  give all of them the first time, later single values are enough.

```yaml
action: cul_max.set_temperature_config
data:
  entity_id: climate.bathroom_thermostat
  comfort_temperature: 21.0
  eco_temperature: 17.0
  window_open_temperature: 12.0
  window_open_duration: 15
  measurement_offset: 0.0
  minimum_temperature: 4.5
  maximum_temperature: 30.5
```

> **Moved from a MAX! Cube?** Devices paired before version 0.6.20 keep the
> values stored so far as known – usually the factory settings after the reset
> (as above), or what you set here. If you changed settings in the Cube software
> and did not reset the device, set all values of each thermostat once.


## Boost duration and valve settings

As in the original MAX! software, each thermostat can be told what its
boost button does, plus decalcification and valve limits of radiator thermostats (FHEM:
`boostDuration`, `boostValveposition`, `decalcification`, `maxValveSetting`,
`valveOffset`). The thermostat gets:

- `select` **Boost duration**: 0 (off), 5, 10, 15, 20, 25, 30 or 60 minutes.
  The MAX! protocol has no other values (e.g. 3 minutes).
- `number` **Boost valve position**: 0–100 % in steps of 5.
- Radiator thermostats only: `select` **Decalcification day**, `number`
  **Decalcification hour**, **Maximum valve opening** and **Valve offset**.

The same with the service:

```yaml
action: cul_max.set_valve_config
data:
  entity_id: climate.living_room_thermostat
  boost_duration: 15
  boost_valve_position: 80
  decalcification_day: saturday
  decalcification_hour: 12
  max_valve_setting: 100
  valve_offset: 0
```

Good to know:

- All six values travel in *one* telegram (ConfigValve) and are always
  written together. The thermostat cannot report them. Values never set here
  show as *unknown*, and as with the temperatures a change waits until they are
  given (see [Unknown values](#unknown-values)). The factory settings are
  boost 5 min / 80 %, decalcification Saturday 12:00, maximum 100 %, offset 0 %.
- A wall thermostat only has the two boost values, and they set its own
  countdown. Each linked radiator thermostat uses its own boost duration, so
  set the same duration on all thermostats of a room. Otherwise the wall
  thermostat leaves boost earlier or later than the radiators.
- Several changes in a row (e.g. duration and valve position) go out after
  5 s as one telegram. They are stored only after the thermostat confirmed.
- The values are also attributes of the climate entity
  (`boost_duration_min`, `boost_valve_position`, `decalcification_day`, …).


## Set a weekly schedule

Each line contains a day followed by alternating temperatures and end times.
The final temperature applies until midnight:

```yaml
action: cul_max.set_week_profile
data:
  entity_id: climate.bathroom_thermostat
  profile: "Mon 18,07:05,23,15:30,18"
```

This means 18 °C until 07:05, 23 °C until 15:30 and 18 °C until midnight.
Times must use five-minute steps and increase strictly. Each day supports
up to 13 temperature segments. Empty fields, duplicate days and intermediate
`24:00` transitions are rejected; midnight is implied by the final temperature.

Weekly schedules require multiple radio packets per day and can take longer
to deliver than individual temperature commands. `Config Pending` may remain
active while delivery proceeds. Radio traffic and transmission limits can
increase the time needed.

In a room with a wall thermostat, normally write the schedule to the wall
thermostat. MAX! distributes control to the associated radiator thermostats;
you generally do not need to write the same schedule to each radiator.


## Set up a complete room

```yaml
action: cul_max.create_room_association
data:
  room_name: Kitchen
  climate_device_names:
    - Kitchen wall thermostat
    - Kitchen left radiator
    - Kitchen right radiator
  create_virtual_shutter_contact: true
  virtual_shutter_contact_name: Kitchen virtual window contact
  bidirectional: true
```

Room associations can take time to become fully effective, especially with
several contacts and thermostats. If you previously configured a specific
`group_id` manually, pass it explicitly when creating the room; otherwise a
different free group ID may be selected.

Open and close physical window contacts a few times to help deliver pending
configuration to sleeping devices. Check `Config Pending` and peer diagnostics.
Finish by testing window opening, closing and temperature changes on the
actual devices.
